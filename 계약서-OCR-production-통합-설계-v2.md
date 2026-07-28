# 계약서 OCR production 통합 설계 v2

> 기준일: 2026-07-28<br>
> 이 문서는 현재 구현된 구조를 기준으로 한다. 기존
> [[계약서 OCR production 통합 설계]]는 CLOVA 기반 v1 설계 기록으로 보존한다.

## 개요

Landy 앱에서 계약서 이미지를 업로드하고, LlamaParse와 OpenAI Structured
Outputs를 거쳐 검토용 draft를 생성한 뒤 Tenant로 등록하는 구조다.

v2의 핵심 변경은 다음과 같다.

- OCR provider를 CLOVA General OCR에서 LlamaParse V2로 변경했다.
- 계약 한 건의 이미지를 worker에서 하나의 multi-page PDF로 조립하고,
  LlamaParse Parse Job 한 건으로 처리한다.
- 계약 내부 페이지는 순서를 보존하고, 서로 다른 계약은 최대 5건까지 병렬
  처리한다.
- LlamaParse가 반환한 페이지별 Markdown을 결합해 LLM 입력으로 사용한다.
- 앱 polling은 foreground에서 정상 응답 시 1초, 오류 시 5초 간격으로 수행한다.
- Tenant 등록용 idempotency key는 앱이 별도 UUID를 저장하지 않고
  `jobId + documentId`로 결정적으로 만든다.

별도 Node.js HTTP coordinator, SQS, EventBridge와 Step Functions는 추가하지
않는다. 인증, Redis Job 상태, S3 upload, Lambda dispatch, Tenant 등록과 문서
보관은 기존 Spring backend가 소유한다.

## 제품 범위와 입력 한도

- Job 하나당 최대 10계약
- 계약당 JPEG 또는 PNG 1~6장
- Job 전체 최대 60장
- source 하나당 최대 20 MiB
- Job 전체 source 합계 최대 1,200 MiB
- v2 앱 입력은 이미지 전용
- PDF 입력은 향후 확장 대상으로 두되, 현재는 worker 내부의 LlamaParse 전달
  형식으로만 사용

사용자는 다른 계약의 처리가 끝날 때까지 기다리지 않고, 먼저 분석된 계약부터
검토하고 Tenant로 등록하거나 삭제할 수 있다. Job의 모든 계약을 등록 또는
삭제해야 전체 등록 flow를 끝낼 수 있다.

## 구성 요소별 책임

| 구성 요소 | 책임 |
| --- | --- |
| Landy 앱 | 계약별 이미지 선택·순서 관리, S3 직접 upload, 진행 상태 표시, draft 검토·수정, Tenant 등록 또는 계약 삭제 |
| Spring backend | JWT 인증과 owner 검증, upload descriptor 발급, commit 검증, Redis orchestration, Lambda dispatch, callback 검증, draft 저장, Tenant·Payment transaction, 완료 문서 보관 |
| Redis | 처리 중 Job·document 상태, stage, attempt, queue, deadline, 오류, S3 reference, draft revision, active/recent Job index |
| S3 | 원본 이미지와 version, normalized JPEG, LlamaParse Markdown, LLM draft, 사용자 수정 revision |
| OCR Lambda | 이미지 검증·정규화, 계약별 PDF 조립, LlamaParse 실행, Markdown artifact 생성 |
| LLM Lambda | Markdown을 `gpt-5.6-luna` Structured Output으로 변환하고 Zod로 재검증 |
| PostgreSQL | User·Property·Tenant·Payment, 완료 문서 metadata, Tenant 등록 idempotency receipt |

### PostgreSQL에 저장하는 것

- 기존 User와 Property
- Tenant
- Tenant 등록 시 서버가 생성하는 과거 납부월의 `INITIALIZED` Payment
- Tenant 등록 idempotency receipt
  - `userId`
  - 완료 문서 ID
  - idempotency key hash
  - 요청 payload hash
  - 생성된 `tenantId`
- 완료 계약서 metadata
  - 소유자와 Property
  - S3 prefix
  - `STORING | ACTIVE | DELETING`

계약서 이미지, LlamaParse Markdown과 draft 본문은 PostgreSQL에 넣지 않는다.

### Redis에 저장하는 것

- Job과 document 진행 상태
- 원본별 고정된 `S3 key + versionId + checksum`
- 현재 분석 stage와 `attemptId`
- OCR, LLM, STORAGE queue와 active set
- stage deadline과 비식별 오류 type
- draft의 S3 reference, payload hash와 `clientRevision`
- 사용자별 active/recent Job index
- 사용자 결정 `PENDING | REGISTERED | DISCARDED`

모든 key는 `contract-ocr:` namespace를 사용한다. Redis에는 이미지, Markdown과
draft JSON 본문을 저장하지 않는다. 기존 인증용 Redis를 함께 사용하되, OCR
queue와 metadata에는 TTL과 전역 admission 상한을 적용한다.

Redis 상태가 유실되면 진행 중 분석을 PostgreSQL에서 복원하지 않는다. 계약서
분석은 핵심 금융 transaction이 아니므로, 사용자에게 실패를 알리고 새 Job으로
다시 시작하게 한다.

### S3에 저장하는 것

- 앱이 올린 JPEG/PNG 원본과 object version
- OCR용 normalized JPEG
- 페이지 순서를 보존한 LlamaParse Markdown
- OpenAI Structured Output draft
- 사용자가 수정한 draft revision
- 실패한 attempt의 임시 artifact

처리 중 artifact에는 `retention=temporary`, 완료 문서에는
`retention=stored` tag를 사용한다. Bucket은 private, versioning, SSE-KMS와
public access block을 적용한다.

## 전체 처리 흐름

```mermaid
sequenceDiagram
    autonumber

    actor App as Landy 앱
    participant Spring as Spring Backend
    participant Redis
    participant S3
    participant OCR as OCR Lambda
    participant Llama as LlamaParse V2
    participant LLM as LLM Lambda
    participant OpenAI
    participant PG as PostgreSQL

    App->>Spring: Job 생성<br/>propertyId, 계약·source 구성
    Spring->>PG: 사용자와 Property 소유권 확인
    Spring->>Redis: Job과 upload metadata 저장
    Spring-->>App: jobId, sourceId

    loop 최대 10계약 × 계약당 최대 6장
        App->>Spring: source upload descriptor 요청
        Spring-->>App: Presigned upload descriptor
        App->>S3: 원본 이미지 직접 upload
    end

    App->>Spring: Job commit
    Spring->>S3: version, checksum, 크기, MIME 검증
    Spring->>Redis: 고정 source 저장, OCR queue 등록

    par 서로 다른 계약 최대 5건
        Spring->>OCR: OCR task 비동기 invoke
        OCR->>Spring: attempt claim
        Spring->>Redis: attemptId CAS
        Spring-->>OCR: PROCEED 또는 STOP, deadline

        OCR->>S3: 고정된 원본 version을 순서대로 읽기
        OCR->>OCR: 검증·회전 보정·JPEG 정규화
        OCR->>OCR: 계약별 multi-page PDF 조립
        OCR->>Llama: PDF upload, Parse Job 생성

        loop Parse Job 완료까지
            OCR->>Llama: 결과 polling
            Llama-->>OCR: 상태와 페이지별 Markdown
        end

        OCR->>OCR: 페이지 수·순서·성공 여부 검증
        OCR->>S3: normalized image와 결합 Markdown 저장
        OCR->>Spring: OCR artifact reference callback
        Spring->>Redis: LLM queue 등록
    end

    par 서로 다른 계약 최대 5건
        Spring->>LLM: LLM task 비동기 invoke
        LLM->>Spring: attempt claim
        LLM->>S3: 결합 Markdown 읽기
        LLM->>OpenAI: gpt-5.6-luna Structured Output
        OpenAI-->>LLM: 검토용 DTO
        LLM->>LLM: Zod 재검증
        LLM->>S3: draft 저장
        LLM->>Spring: draft reference callback
    end

    Spring->>S3: draft 읽기 및 Java DTO 재검증
    Spring->>PG: stored document STORING 생성
    Spring->>S3: 채택 artifact를 stored retention으로 전환
    Spring->>PG: stored document ACTIVE 전환
    Spring->>Redis: REVIEW_REQUIRED 전환

    loop 앱 foreground
        App->>Spring: Job 상태 조회<br/>정상 1초, 오류 5초
        Spring->>Redis: 계약별 상태와 stage 조회
        Spring-->>App: 진행 상태와 먼저 완료된 계약
    end

    App->>Spring: 수정 draft autosave
    Spring->>S3: 새 draft revision 저장
    Spring->>Redis: reference, hash, revision 갱신

    App->>Spring: Tenant 등록<br/>결정적 Idempotency-Key
    Spring->>PG: Tenant + Payment + receipt transaction
    PG-->>Spring: tenantId
    Spring->>Redis: REGISTERED 전환
```

## OCR Lambda 상세

계약 한 건을 한 invocation에서 처리한다.

1. `sourceIndex` 순서로 source를 정렬한다.
2. backend가 commit 때 고정한 S3 key, version ID와 checksum으로 원본을 읽는다.
3. magic signature, 실제 decode 결과, 크기와 pixel 제한을 검증한다.
4. EXIF orientation을 적용하고 metadata를 제거한다.
5. sRGB로 변환하고 투명 영역은 흰색 배경으로 flatten한다.
6. 작은 이미지는 키우지 않고 긴 변 최대 3,000px로 축소한다.
7. JPEG quality 85로 normalized image를 만들고 S3에 저장한다.
8. 최대 6장의 normalized image를 페이지 순서대로 in-memory PDF로 조립한다.
9. PDF 한 개를 LlamaParse V2 `/api/v2/parse/upload`에 보낸다.
10. Parse Job 완료까지 `/api/v2/parse/{jobId}`를 polling한다.
11. 모든 페이지가 성공했고 페이지 수와 번호가 입력과 일치하는지 검증한다.
12. 페이지별 Markdown을 `---` 구분자로 결합한다.
13. 결합 Markdown을 S3에 저장하고 reference만 backend callback으로 보낸다.

LlamaParse 설정은 다음과 같다.

| 설정 | 값 |
| --- | --- |
| tier | `cost_effective` |
| version | `2026-06-26` |
| cache | 비활성화 |
| OCR language | 한국어, 영어 |
| 결과 형식 | 페이지별 Markdown |
| 계약당 Parse Job | 1개 |
| provider timeout | 240초 |
| OCR Lambda timeout | 300초 |

PDF는 사용자 보관 원본이 아니라 LlamaParse 전달을 위해 메모리에서 조립하는
중간 형식이다. 현재 worker는 이 PDF를 별도 영구 artifact로 저장하지 않는다.

## LLM Lambda 상세

1. 현재 attempt를 backend에 claim한다.
2. S3에서 LlamaParse Markdown을 읽는다.
3. `gpt-5.6-luna`에 Structured Output을 요청한다.
4. `reasoning.effort=low`, `store=false`를 사용한다.
5. 모델 응답을 Zod schema와 business rule로 재검증한다.
6. 검증된 draft를 현재 attempt의 S3 output prefix에 저장한다.
7. callback에는 draft 본문이 아니라 key, version, checksum과 fingerprint만
   보낸다.
8. backend가 artifact를 다시 읽고 Java DTO로 검증한다.

검토용 값은 실제 Tenant 등록 입력과 동일한 필드를 사용한다.

- 호실
- 세입자 이름
- 연락처
- 월세
- 월세 납부일
- 보증금
- 계약 시작일
- 계약 종료일

월세와 보증금은 0원 이상을 허용한다. LLM이 확정하지 못한 값은 `null`일 수
있지만, Tenant 등록에 필요한 필수값이 비어 있으면 앱과 서버가 등록을 막는다.
LLM warning의 reason은 사용자에게 직접 표시하므로 개발 용어 대신 계약서를
확인하는 사용자가 이해할 수 있는 문장으로 생성한다.

## 상태 모델

Job aggregate와 계약별 분석 상태, 사용자 결정을 분리한다.

- Job: `UPLOADING | PROCESSING | COMPLETED`
- 분석 stage: `OCR | LLM | STORAGE`
- attempt: `QUEUED | DISPATCHED | PROCESSING`
- 사용자 결정: `PENDING | REGISTERED | DISCARDED`

```mermaid
flowchart LR
    U["UPLOADING"] --> QO["QUEUED<br/>stage=OCR"]
    QO --> O["OCR_PROCESSING"]
    O --> QL["QUEUED<br/>stage=LLM"]
    QL --> L["LLM_PROCESSING"]
    L --> QS["QUEUED<br/>stage=STORAGE"]
    QS --> S["STORING"]
    S --> R["REVIEW_REQUIRED"]
    R --> T["REGISTERED"]
    R --> D["DISCARDED"]

    O --> F["RETRYABLE_FAILED"]
    L --> F
    S --> F
    F -->|사용자 재시도| QO
    F -->|LLM 결과 재사용 가능| QL
    F -->|draft 재사용 가능| QS

    O --> X["FINAL_FAILED"]
    L --> X
    S --> X
```

`QUEUED`만으로 진행률을 판단하지 않고 `analysisStage`를 함께 사용한다. 예를
들어 OCR 완료 후 LLM dispatch를 기다리는 상태는 `QUEUED + LLM`으로 표현한다.
이 조합을 사용해야 여러 계약의 처리 순서가 달라도 전체 진행률이 뒤로 가지
않는다.

## dispatch, claim과 retry

Spring scheduler는 기본 500ms 간격으로 Redis queue를 확인한다.

- OCR active 최대 5
- LLM active 최대 5
- STORAGE active 최대 2
- 사용자당 active Job 최대 1
- 전체 queued/processing 계약 최대 100

Lambda invoke 전에 새 `attemptId`를 발급하고 `DISPATCHED`로 전이한다. Worker는
provider를 호출하기 전에 `/claim` callback을 보내며, backend는 현재
`attemptId + DISPATCHED`가 일치할 때만 `PROCEED`를 반환한다.

- 현재 attempt가 아니거나 이미 종료된 작업은 `STOP`
- 중복 invocation은 하나만 `PROCEED`
- 늦게 도착한 이전 attempt callback은 CAS에서 무시
- artifact는 attempt별 output prefix에 저장

Lambda async retry와 provider SDK retry는 0회다. 비용이 드는 외부 호출을
backend가 자동 반복하지 않는다.

- 명시적인 실패 callback: 즉시 `RETRYABLE_FAILED`
- callback 없이 deadline 초과: scheduler가 `RETRYABLE_FAILED`
- 사용자가 `다시 분석`을 선택하면 새 attempt로 재실행
- OCR 실패: 계약 전체 PDF와 LlamaParse Parse Job을 다시 실행
- LLM 실패: 저장된 Markdown을 재사용
- STORAGE 실패: 저장된 draft를 재사용

## 앱 polling과 복구

- foreground 정상 상태: 1초 간격
- polling 오류 발생 중: 5초 간격
- background: polling 중단
- foreground 복귀: 즉시 refetch
- terminal Job: polling 중단

앱에는 현재 Job ID를 durable local storage에 보관하고, backend의 active/recent
Job 조회를 함께 사용한다. 앱이 종료되거나 다른 화면으로 이동해도 Redis 보관
기간 안에서는 진행 중 Job으로 복귀할 수 있다.

분석 화면의 진행률은 provider가 전달하는 실제 백분율이 아니다. 계약별
`analysisStatus + analysisStage`에 stage 가중치를 적용하고, 모든 계약의
진행률을 평균해 전체 진행률로 표시한다.

## draft 저장과 Tenant 등록

사용자가 입력값을 바꾸면 700ms debounce 후 draft를 자동 저장한다. 등록 버튼을
누를 때는 남아 있는 변경을 먼저 flush하고 검증된 revision으로 등록한다.

Tenant 등록 key는 다음처럼 결정적으로 만든다.

```text
register:{jobId}:{documentId}
```

앱이 별도 UUID를 생성하거나 저장할 필요가 없다.

1. backend는 key와 payload를 hash한다.
2. 같은 `userId + storedDocumentId`의 receipt가 있으면 비교한다.
3. 같은 key와 같은 payload면 기존 `tenantId`를 반환한다.
4. 같은 문서에 다른 payload로 다시 등록하려 하면 conflict를 반환한다.
5. 최초 요청이면 Tenant, 과거 납부월의 `INITIALIZED` Payment와 receipt를 같은
   PostgreSQL transaction에서 저장한다.

완료 계약서 record와 Tenant 사이에는 v2에서도 사용자에게 노출되는 product
relation을 만들지 않는다. Receipt의 document ID는 중복 등록을 막기 위한 기술적
operation identity다.

## 문서 보관과 삭제

LLM draft 검증이 끝나면 backend가 다음 순서로 보관을 확정한다.

1. PostgreSQL에 stored document를 `STORING`으로 생성
2. S3의 채택 artifact를 `retention=stored`로 전환
3. stored document를 `ACTIVE`로 전환
4. Redis 분석 상태를 `REVIEW_REQUIRED`로 전환

Backend에는 완료 문서 목록, 상세 조회와 삭제 API가 구현되어 있다. 문서 보관
목록을 관리하는 앱 UI는 후속 범위다.

처리 중 Job 자체의 임의 삭제는 지원하지 않는다. 분석이 끝난 계약은 현재 등록
flow 안에서 `계약 삭제`로 제외할 수 있고, 보관 문서 삭제는 stored document를
`DELETING`으로 바꾼 뒤 S3 object version과 delete marker를 제거하고 DB record를
soft delete한다.

## 권한과 개인정보 보호

- public API의 `userId`는 인증된 JWT에서만 가져온다.
- 모든 Job, document, draft, retry, discard, register operation은 owner를
  확인한다.
- Job 생성과 Tenant 등록에서 Property 소유권을 확인한다.
- Presigned upload의 bucket과 exact key는 backend가 발급한다.
- commit 후 worker는 backend가 고정한 source version과 checksum만 읽는다.
- callback은 HMAC signature, timestamp와 nonce를 검증한다.
- callback의 S3 reference는 현재 attempt에 예약된 prefix만 허용한다.
- 이미지, Markdown과 draft 본문은 callback과 application log에 넣지 않는다.
- OpenAI 호출은 `store=false`를 사용한다.

## 로컬, staging과 production

### 로컬

Backend의 `deploy/app-local/docker-compose.contract-ocr.yml`을 기본 local
compose와 함께 실행한다. Spring, PostgreSQL, Redis와 worker proxy는 로컬
container로 실행하고, S3/KMS, LlamaParse와 OpenAI는 실제 외부 서비스를
사용한다.

Worker proxy는 Lambda async invoke와 같은 빈 `202`를 먼저 반환하고 OCR/LLM
handler를 background에서 실행한다.

### staging과 production

- private versioned S3 bucket
- customer managed KMS key
- worker secret을 보관하는 Secrets Manager secret
- OCR/LLM Lambda가 공유하는 immutable ECR image
- OCR/LLM별 Lambda command와 reserved concurrency
- Spring의 feature, callback, dispatch, admission kill switch

현재 backend 기본값은 다음 기능이 모두 꺼진 상태다.

- `CONTRACT_OCR_ENABLED`
- `CONTRACT_OCR_CALLBACK_ENABLED`
- `CONTRACT_OCR_DISPATCH_ENABLED`
- `CONTRACT_OCR_ADMISSION_ENABLED`

환경별 infrastructure와 secret을 준비하고 smoke test를 통과한 뒤 순서대로
활성화한다.

## 현재 구현 상태와 남은 작업

### 구현됨

- 앱의 계약별 이미지 upload, 분석 현황, draft 검토·자동 저장, Tenant 등록·삭제
  flow
- 1초 foreground polling과 background 중단
- Spring의 Redis Job orchestration, dispatch, deadline 처리와 callback claim
- S3 upload/commit, artifact 검증과 완료 문서 finalization
- PostgreSQL stored document와 Tenant registration receipt
- Node.js OCR/LLM Lambda
- 이미지 정규화, 계약별 PDF 조립과 LlamaParse V2 adapter
- `gpt-5.6-luna`, `reasoning.effort=low` Structured Output adapter
- AWS foundation/template과 hybrid-local Docker 실행 구성

### production 전 확인 필요

- canonical `api.json`에 Contract OCR public/internal API 계약 반영
- staging/prod infrastructure 생성과 secret 주입
- LlamaParse/OpenAI 계정별 quota와 예상 비용 확인
- 실제 계약서 dataset으로 정확도·지연·실패율 확인
- 10계약 × 6장 부하와 Redis/S3/Lambda 경계 검증
- session replay, log와 trace에 계약서 개인정보가 남지 않는지 검증
- 앱의 완료 계약서 보관 목록·상세·삭제 UI

## v2에서 의도적으로 제외하는 구조

- PostgreSQL OCR Job/task queue와 attempt history
- SQS, EventBridge와 Step Functions
- 페이지별 Lambda와 실패 페이지만 retry
- heartbeat lease와 fencing token
- provider invocation의 물리적 exactly-once 보장
- 자동 provider retry
- OCR 전용 Redis server
- DynamoDB distributed rate limiter
- mixed-version 무중단 rollout
- 처리 중 Job 삭제를 위한 복잡한 purge saga

## v1 대비 변경 요약

| 항목 | v1 문서 | v2 현재 구현 |
| --- | --- | --- |
| OCR provider | CLOVA General OCR | LlamaParse V2 |
| provider 호출 단위 | 페이지별 요청 | 계약별 multi-page PDF 한 건 |
| OCR 병렬성 | 전체 계약 1건 | 서로 다른 계약 최대 5건 |
| OCR 결과 | plain text transcript | 페이지 순서가 보존된 Markdown |
| worker 시작 확인 | `STARTED` callback | `/claim`의 `PROCEED | STOP` |
| 앱 polling | 처음 30초 2초, 이후 5초 | 정상 1초, 오류 5초 |
| 등록 요청 key | 앱에서 UUID 생성·보관 | `register:{jobId}:{documentId}` |
| 로컬 실행 | Lambda 중심 설명 | hybrid-local worker proxy 제공 |
| 문서 보관 API | 설계 중심 | backend 목록·상세·삭제 구현 |
