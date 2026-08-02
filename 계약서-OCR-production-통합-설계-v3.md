# 계약서 OCR production 통합 설계 v3

> 기준일: 2026-08-02  
> Backend 기준: [`dev-landy/backend` `develop@4434bc1`](https://github.com/dev-landy/backend/commit/4434bc1), [PR #59](https://github.com/dev-landy/backend/pull/59)  
> 이 문서는 DB outbox와 단일 analysis Lambda로 전환된 현재 구현을 기준으로 한다.
> 기존 [[계약서 OCR production 통합 설계 v2]]는 Redis orchestration과 분리
> Lambda를 사용하던 이전 설계 기록으로 보존한다.

## 개요

Landy 앱에서 계약서 이미지를 S3에 직접 업로드하고, 단일 analysis Lambda가
LlamaParse OCR과 OpenAI Structured Outputs를 연속 실행해 검토용 draft를 만든다.
사용자는 draft를 검토·수정한 뒤 Tenant로 등록하거나 해당 계약을 제외할 수 있다.

v3의 핵심 변경은 다음과 같다.

- OCR Job, document, source, attempt와 queue 상태의 source of truth를 Redis에서
  PostgreSQL로 옮겼다.
- Redis stage queue 대신 PostgreSQL transactional outbox로 Lambda 실행 요청을
  전달한다.
- OCR Lambda와 LLM Lambda를 하나의 analysis Lambda로 통합했다.
- worker callback을 OCR/LLM 단계별 callback에서 분석 성공/실패 callback으로
  단순화했다.
- 외부에 노출되는 신규 분석 stage는 `ANALYSIS` 하나다. 기존 `OCR`, `LLM`,
  `STORAGE` enum은 호환을 위해 남아 있지만 통합 경로에서는 사용하지 않는다.
- 앱은 분석 화면에서만 adaptive polling을 수행하고, 관리·업로드·검토 화면의
  불필요한 반복 조회를 제거한다.
- provider가 세부 진행률을 전달하지 않으므로 앱은 `ANALYSIS` 상태에 시간 기반
  진행 곡선을 적용한다.

## v2와 v3 비교

| 항목 | v2 | v3 현재 구현 |
| --- | --- | --- |
| Job 상태 저장소 | Redis | PostgreSQL |
| 작업 전달 | Redis OCR/LLM queue | PostgreSQL transactional outbox |
| worker 구성 | OCR Lambda + LLM Lambda | 단일 analysis Lambda |
| worker 실행 단위 | stage별 invocation | 계약 1건의 OCR부터 LLM까지 1 invocation |
| 분석 stage | `OCR`, `LLM`, `STORAGE` | `ANALYSIS` |
| 성공 callback | OCR/LLM 단계별 | `analysis-completion` 1회 |
| 실패 callback | stage별 | `failure` 1회 |
| OCR 상태 복구 | Redis TTL 안에서만 | DB row를 통해 재조회 가능 |
| dispatch 복구 | Redis queue/deadline | AFTER_COMMIT listener + 30초 outbox sweep |
| 앱 polling | 정상 1초, 오류 5초 | 최초 30초 2초, 이후 5초 |
| 진행률 | stage 가중치 | `ANALYSIS` 시간 기반 곡선 |

## 제품 범위와 입력 한도

- Job 하나당 최대 10계약
- 계약당 JPEG 또는 PNG 1~6장
- Job 전체 최대 60장
- source 하나당 최대 20 MiB
- Job 전체 source 합계는 구조상 최대 1,200 MiB
- 현재 앱 입력은 이미지 전용
- PDF는 worker가 LlamaParse에 전달하기 위해 메모리에서 만드는 중간 형식

앱과 API는 source마다 다음 값을 고정한다.

- `sourceIndex`
- MIME type
- byte length
- Base64 SHA-256 checksum

Job 생성 후 다른 이미지를 같은 source에 대입할 수 없다. Presigned POST policy와
commit 검증이 생성 시 전달한 checksum, 크기와 MIME type을 그대로 요구한다.

## 구성 요소별 책임

| 구성 요소 | 책임 |
| --- | --- |
| Landy 앱 | 계약별 이미지 선택·순서 관리, S3 직접 upload, commit, 분석 진행 표시, draft 검토·수정, Tenant 등록 또는 제외, 로컬 복구 정보 관리 |
| Spring backend | JWT/owner 검증, upload descriptor 발급, S3 commit 검증, DB workflow와 outbox, Lambda invoke, callback 검증, draft·보관 문서·Tenant transaction |
| PostgreSQL | OCR Job/document/source/attempt/outbox, idempotency receipt, stored document, Tenant registration receipt, Tenant와 Payment |
| S3 | 원본 이미지와 version, normalized JPEG, OCR Markdown, LLM draft와 사용자 수정 revision |
| Analysis Lambda | 이미지 정규화, multi-page PDF 조립, LlamaParse OCR, OpenAI 추출, artifact 저장, 최종 callback |
| Redis | OCR workflow에는 사용하지 않음. 인증 refresh token과 전화 인증 등 기존 기능에서만 사용 |

별도 Node.js HTTP coordinator, SQS, EventBridge와 Step Functions는 추가하지
않는다. Spring backend와 PostgreSQL outbox가 orchestration을 소유한다.

## PostgreSQL workflow 모델

v3에서는 진행 중 OCR도 PostgreSQL에 저장한다.

| 테이블 | 역할 |
| --- | --- |
| `contract_ocr_jobs` | 사용자·Property별 Job 상태와 만료 시각 |
| `contract_ocr_documents` | 계약별 분석 상태, 현재 attempt, 사용자 결정, draft revision |
| `contract_ocr_sources` | 원본 metadata, S3 key와 commit된 version ID |
| `contract_ocr_attempts` | worker 실행 단위, deadline, 성공·실패 정보 |
| `contract_ocr_outbox` | Lambda에 전달할 `ANALYZE_CONTRACT` event |
| `contract_ocr_idempotency_receipts` | workflow mutation idempotency를 위해 마련된 구조. 현재 create/commit/retry에는 연결되지 않음 |
| `contract_ocr_stored_documents` | 보관 문서와 현재 draft reference |
| `contract_ocr_tenant_registration_receipts` | 문서별 Tenant 중복 등록 방지 |

JPA entity 간 연관관계는 두지 않고 public UUID로 조회한다. Job과 document에는
optimistic lock용 `row_version`이 있다.

계약서 이미지, OCR Markdown과 draft JSON 본문은 PostgreSQL에 넣지 않는다.
DB에는 S3 key, version ID와 checksum 같은 reference만 저장한다.

## S3 보관 모델

S3에는 다음 content를 저장한다.

- 앱이 올린 JPEG/PNG 원본과 object version
- worker가 만든 normalized JPEG
- LlamaParse 페이지 순서를 보존한 Markdown transcript
- OpenAI Structured Output draft
- 사용자가 수정한 draft revision

모든 object는 private versioned bucket과 SSE-KMS를 사용한다.

- 처리 중 artifact: `retention=temporary`
- 보관 확정 artifact: `retention=stored`
- temporary lifecycle 기본값: 7일
- incomplete multipart upload: 1일 뒤 중단

worker callback에는 본문을 싣지 않고 `key + versionId + checksum`만 전달한다.
성공 callback에서 `stored`로 전환되는 대상은 normalized image, transcript와
draft다. 앱이 올린 원본은 `temporary` tag를 유지해 lifecycle 대상이 된다.

## 전체 처리 흐름

```mermaid
sequenceDiagram
    autonumber

    actor App as Landy 앱
    participant Spring as Spring Backend
    participant PG as PostgreSQL
    participant S3
    participant Lambda as Analysis Lambda
    participant Llama as LlamaParse V2
    participant OpenAI

    App->>Spring: Job 생성<br/>propertyId, 계약·source metadata
    Spring->>PG: Job, document, source 저장<br/>status=UPLOADING
    Spring-->>App: jobId와 source별 upload descriptor

    loop 최대 10계약 × 계약당 최대 6장
        App->>S3: Presigned POST로 원본 upload
    end

    App->>Spring: Job commit<br/>sourceId + versionId
    Spring->>S3: 병렬 HeadObject 검증<br/>version/checksum/크기/MIME/KMS
    Spring->>PG: Job=PROCESSING<br/>attempt + outbox 저장
    Spring-->>App: Job 상태 응답

    PG-->>Spring: transaction commit
    Spring->>Spring: AFTER_COMMIT listener
    Spring->>PG: outbox PENDING→SENDING
    Spring->>Lambda: async Event invoke
    Spring->>PG: outbox SENT

    par 계약별 Lambda, reserved concurrency 5
        Lambda->>S3: 고정된 원본 version 읽기
        Lambda->>Lambda: 검증·회전 보정·JPEG 정규화
        Lambda->>Lambda: multi-page PDF 조립
        Lambda->>Llama: 계약 1건 Parse Job
        Llama-->>Lambda: 페이지별 Markdown
        Lambda->>S3: normalized pages + transcript 저장
        Lambda->>OpenAI: Structured Output
        OpenAI-->>Lambda: 검토용 draft
        Lambda->>S3: draft 저장
        Lambda->>Spring: analysis-completion 또는 failure
    end

    Spring->>S3: artifact reference와 draft 재검증
    Spring->>S3: 채택 artifact를 stored tag로 전환
    Spring->>PG: stored document ACTIVE<br/>document REVIEW_REQUIRED
    Spring-->>App: Job polling에서 완료 결과 노출

    App->>Spring: draft 조회·수정
    Spring->>S3: 새 draft revision 저장
    Spring->>PG: revision과 reference 갱신

    App->>Spring: Tenant 등록
    Spring->>PG: Tenant + registration receipt transaction
    Spring-->>App: tenantId
```

## upload와 commit

### Job 생성

`POST /v1/contract-ocr/jobs`는 Job, document와 source row를 한 transaction에서
생성한다.

- Job: `UPLOADING`
- document: `UPLOADING`
- source: `AWAITING_UPLOAD`
- upload Job 유효시간: 생성 후 45분
- upload descriptor 기본 유효시간: 발급 후 30분, 단 Job 만료 시각을 넘지 않음

생성 응답에는 각 source의 Presigned POST descriptor가 포함된다.

### S3 직접 upload

descriptor는 exact key와 다음 조건을 포함한다.

- content length range는 생성 요청의 정확한 byte length
- `Content-Type`
- SHA-256 checksum
- SSE-KMS와 KMS key
- `retention=temporary` tag

따라서 cold start 복구에서 파일 개수·크기·MIME만 맞는 다른 이미지를 선택하면
policy checksum이 달라 S3 `403`이 발생할 수 있다.

### commit

`POST /v1/contract-ocr/jobs/{jobId}/commit`은 앱이 받은 source별 S3 `versionId`를
전달받는다. backend는 최대 4개 HEAD 작업을 병렬 수행하고, 동시 commit은 기본
2개로 제한한다.

검증 항목은 다음과 같다.

- object version ID
- SHA-256 checksum
- content type과 byte length
- SSE-KMS 적용 여부와 KMS key

검증이 끝나면 같은 transaction에서 다음 상태를 만든다.

- Job `PROCESSING`
- source `COMMITTED`
- document별 새 attempt `QUEUED`, stage `ANALYSIS`
- document별 `ANALYZE_CONTRACT` outbox `PENDING`

## DB outbox dispatch

commit과 retry는 attempt와 outbox를 비즈니스 상태와 같은 transaction에 저장한다.
Lambda invoke는 transaction이 커밋된 뒤 수행한다.

1. `AFTER_COMMIT` async listener가 즉시 ready outbox를 dispatch한다.
2. listener가 실행되지 않거나 실패하면 30초 fixed-delay scheduler가 회수한다.
3. claim transaction에서 outbox를 `SENDING`으로 바꾸고 attempt를
   `DISPATCHED`로 표시한다.
4. DB transaction 밖에서 Lambda를 async Event 방식으로 invoke한다.
5. 성공하면 `SENT`, 실패하면 `FAILED`와 다음 실행 가능 시각을 기록한다.

기본 dispatch 정책은 다음과 같다.

| 항목 | 값 |
| --- | ---: |
| dispatch batch | 10 |
| fallback sweep | 30초 |
| dispatch 최대 시도 | 5회 |
| dispatch 재시도 간격 | 10초 |
| attempt deadline | 15분 |

발송 후 상태 기록 전에 프로세스가 종료돼 `SENDING`으로 남은 row도 재시도 간격이
지나면 회수 대상으로 본다. Lambda async retry는 0회다.

## 단일 analysis Lambda

Lambda invocation 하나가 계약 한 건의 OCR과 LLM을 연속 실행한다.

1. source를 `sourceIndex` 순서로 정렬한다.
2. backend가 commit한 S3 version과 checksum으로 원본을 읽는다.
3. magic signature, decode 결과, 크기·pixel 제한을 검증한다.
4. EXIF orientation을 적용하고 metadata를 제거한다.
5. sRGB JPEG로 정규화한다.
6. 최대 6장을 multi-page PDF 하나로 조립한다.
7. LlamaParse Parse Job 하나를 생성하고 결과를 polling한다.
8. 페이지 수와 순서를 검증해 Markdown transcript를 S3에 저장한다.
9. 같은 invocation 안에서 transcript를 OpenAI Structured Output에 전달한다.
10. Zod로 재검증한 draft를 S3에 저장한다.
11. transcript, normalized pages와 draft reference를 한 번에 callback한다.

| 설정 | 값 |
| --- | --- |
| runtime | Node.js 22 container, `linux/amd64` |
| function | `landy-contract-analysis` |
| memory | 2,048 MiB |
| ephemeral storage | 1,024 MiB |
| reserved concurrency | 5 |
| Lambda timeout | 350초 |
| async retry | 0회 |
| LlamaParse tier/version | `cost_effective` / `2026-06-26` |
| LlamaParse timeout | 240초 |
| OpenAI | `gpt-5.6-luna`, reasoning low, `store=false` |

## callback과 artifact 확정

현재 통합 worker가 호출하는 내부 API는 두 개다.

- `POST /internal/v1/contract-ocr/attempts/{attemptId}/analysis-completion`
- `POST /internal/v1/contract-ocr/attempts/{attemptId}/failure`

callback은 body SHA-256을 포함한 canonical string에 HMAC-SHA256 서명을 적용한다.

```text
timestamp
HTTP method
request path
body SHA-256
```

- timestamp 허용 오차: 기본 5분
- callback body 최대: 1 MiB
- header: `X-Landy-Timestamp`, `X-Landy-Signature`
- 현재 document의 `attemptId`와 다른 늦은 callback은 거부
- artifact는 현재 Job/document/attempt prefix, version, checksum, MIME과 크기를 검증

성공 callback에서 backend는 artifact를 읽고 draft를 Java DTO로 다시 검증한다.
채택 artifact를 `retention=stored`로 바꾸고 stored document를 활성화한 뒤 document를
`REVIEW_REQUIRED`로 전환한다.

## 상태 모델

### Job 상태

```mermaid
flowchart LR
    U[UPLOADING] -->|commit 성공| P[PROCESSING]
    P -->|모든 document 분석 종료| C[COMPLETED]
```

- `UPLOADING`: source upload와 commit을 기다리는 임시 세션
- `PROCESSING`: 하나 이상의 document 분석 결과를 기다림
- `COMPLETED`: 모든 document가 `REVIEW_REQUIRED`, `RETRYABLE_FAILED` 또는
  `FINAL_FAILED` 중 하나가 됨

`COMPLETED`는 모든 Tenant 등록·제외가 끝났다는 뜻이 아니다. 분석이 끝난 뒤
`decisionStatus=PENDING`인 document가 남아 있을 수 있다.

Job에는 upload 45분, processing 7일, completed 30일의 `expiresAt`이 기록된다.
현재 구현에서 이 시각들은 자동 삭제나 상태 전이를 수행하지 않는 수동 metadata다.

### document 상태

통합 경로의 실제 상태 전이는 다음과 같다.

```mermaid
flowchart LR
    U[UPLOADING] --> Q[QUEUED<br/>stage=ANALYSIS]
    Q --> R[REVIEW_REQUIRED]
    Q --> F[RETRYABLE_FAILED]
    Q --> X[FINAL_FAILED]
    F -->|1분 뒤 사용자 retry| Q
    R --> T[REGISTERED]
    R --> D[DISCARDED]
```

DB enum에는 `PROCESSING`, `OCR_PROCESSING`, `LLM_PROCESSING`, `STORING`도 남아
있다. 그러나 현재 analysis Lambda는 중간 callback을 보내지 않으며, 성공 callback
transaction 안에서 `PROCESSING`과 `REVIEW_REQUIRED`가 연속 적용된다. 따라서 앱이
polling으로 관찰하는 정상 처리 상태는 사실상 `QUEUED + ANALYSIS`에서
`REVIEW_REQUIRED`로 바로 바뀐다.

attempt는 다음 상태를 가진다.

```text
QUEUED → DISPATCHED → PROCESSING → SUCCEEDED | FAILED
```

## 앱 polling과 진행률

### polling

- analysis route foreground 최초 30초: 2초 간격
- 이후: 5초 간격
- background: polling 중단
- foreground 복귀: 즉시 refetch 후 빠른 구간 재시작
- terminal Job: polling 중단
- upload/review route: route 진입 시 한 번 조회, 주기 polling 없음
- 관리 화면 ACTIVE 목록: 화면 instance 최초 mount에서 한 번 조회
- 세입자 추가 버튼: mount 때 받은 ACTIVE cache를 사용해 즉시 재개 대상 결정

### 진행률

provider의 실제 백분율은 backend 계약에 포함되지 않는다. 앱은
`QUEUED|PROCESSING + ANALYSIS`에 다음 시간 기반 곡선을 적용한다.

| 경과 시간 | 표시 진행률 |
| ---: | ---: |
| 시작 | 15% |
| 30초 | 75% |
| 40초 이상 | 96%에서 대기 |
| `REVIEW_REQUIRED` | 100% |

서버 상태가 갱신될 때 `updatedAt`이 바뀌어도 앱이 기억한 분석 시작 시각을 유지해
진행률이 뒤로 가지 않게 한다. 여러 계약의 전체 진행률은 계약별 진행률 평균이다.

## 앱 복구 정책

앱은 사용자별로 다음 값을 로컬에 보관한다.

- active `jobId`: secure storage
- S3 upload 완료 후 아직 commit되지 않은 `sourceId + versionId`: AsyncStorage
- create/commit operation ID

복구는 세 경우로 나눈다.

1. **같은 앱 세션에서 upload 실패**  
   메모리에 원본 이미지가 있으므로 descriptor를 갱신해 다시 upload할 수 있다.
2. **S3 upload 완료, commit 응답 전 중단**  
   저장된 source version ID로 commit만 다시 요청할 수 있다.
3. **cold start 후 원본 이미지와 pending commit 정보가 없음**  
   서버 Job이 `UPLOADING`이어도 안전한 재개를 보장할 수 없다. 기존 Job을 종료하고
   새 Job을 만드는 UX가 필요하다.

Job 상세 응답은 source checksum을 반환하지 않는다. 현재 앱의 재첨부 검증은
계약·페이지 수, byte length와 MIME type까지만 확인한다. 그러나 S3 policy는 생성
시 checksum을 요구하므로 크기와 형식만 같은 다른 파일은 실제 upload에서 실패할
수 있다. “같은 이미지를 다시 찾아 첨부”하는 UX를 영구 복구 정책으로 사용하지
않는다.

## draft 저장과 Tenant 등록

분석 완료 draft는 S3 artifact로 보관하고 PostgreSQL stored document가 현재
reference와 revision을 가진다.

- 조회: active stored document의 draft reference로 S3를 읽음
- 수정: client revision 비교 후 새 S3 revision 생성
- 충돌: `CONTRACT_OCR_DRAFT_REVISION_CONFLICT`
- 사용자가 수정한 draft의 warning은 빈 목록으로 재작성

Tenant 등록은 다음 결정적 key를 사용한다.

```text
register:{jobId}:{documentId}
```

backend는 `userId + documentId` 기준 receipt를 먼저 조회한다.

- 같은 key와 같은 payload: 기존 `tenantId` replay
- 같은 문서에 다른 key 또는 payload: idempotency conflict
- 최초 등록: Tenant, document의 `REGISTERED` 결정과 receipt를 같은 transaction에 저장

분석 결과를 사용하지 않을 경우 document를 `DISCARDED`로 표시한다. stored document
목록·상세·삭제 API는 별도로 제공한다.

## 공개 API

| Method | Path | 역할 |
| --- | --- | --- |
| `POST` | `/v1/contract-ocr/jobs` | Job 생성과 upload descriptor 발급 |
| `GET` | `/v1/contract-ocr/jobs` | `ACTIVE|RECENT` Job 목록 |
| `GET` | `/v1/contract-ocr/jobs/{jobId}` | Job/document 상태 조회 |
| `POST` | `/v1/contract-ocr/jobs/{jobId}/sources/{sourceId}/upload-descriptor` | descriptor 갱신 |
| `POST` | `/v1/contract-ocr/jobs/{jobId}/commit` | S3 검증과 분석 시작 |
| `POST` | `/v1/contract-ocr/jobs/{jobId}/documents/{documentId}/retry` | 실패 document 새 attempt 생성 |
| `GET/PUT` | `/v1/contract-ocr/jobs/{jobId}/documents/{documentId}/draft` | draft 조회·수정 |
| `POST` | `/v1/contract-ocr/jobs/{jobId}/documents/{documentId}/discard` | 결과 제외 |
| `POST` | `/v1/contract-ocr/jobs/{jobId}/documents/{documentId}/tenant-registration` | Tenant 등록 |
| `GET` | `/v1/contract-ocr/documents` | 보관 문서 목록 |
| `GET/DELETE` | `/v1/contract-ocr/documents/{documentId}` | 보관 문서 상세·삭제 |

canonical 앱 계약은 mobile 저장소 상위의 `api.json`을 사용한다.

## `UPLOADING` 만료 정책

### 현재 구현

Job 생성 시 `expiresAt=now+45분`이 저장되고 descriptor 만료 시각은 이 값을 넘지
않는다. 하지만 현재 backend는 다음을 수행하지 않는다.

- 시간이 지난 `UPLOADING` Job을 별도 상태로 전환하거나 제외
- descriptor 갱신 시 Job 만료 검증
- commit 시 Job 만료 검증
- `ACTIVE` scope에 상태·만료 조건 적용
- 사용자가 중단된 upload Job을 취소하는 API 제공

따라서 이미 만료된 Job의 descriptor를 다시 요청하면 현재 시각으로 서명하면서
policy expiration은 과거 `job.expiresAt`을 사용하게 된다. 이 descriptor를 S3에
보내면 `403`이 발생하고 Job은 계속 `UPLOADING`으로 남을 수 있다.

### v3 목표 정책

`EXPIRED`를 정합성 확보용 scheduler가 DB에 기록하도록 의존하지 않는다.
`UPLOADING + expiresAt`을 시간에 따라 계산되는 유효 상태로 본다.

```text
status=UPLOADING && expiresAt > now  → 유효한 upload session
status=UPLOADING && expiresAt <= now → 만료된 upload session
```

다음 진입점이 같은 조건을 사용해야 한다.

- ACTIVE 조회
- 사용자별 active Job admission
- upload descriptor 발급·갱신
- commit의 `PROCESSING` 조건부 전환
- 단건 Job 복구 응답

commit은 `status=UPLOADING AND expires_at>now` 조건으로 원자적으로 전환해야
한다. 정리 scheduler가 있다면 오래된 DB row soft-delete 같은 housekeeping만
담당하며, scheduler가 멈춰도 ACTIVE 조회와 commit correctness는 유지돼야 한다.
S3 temporary object는 tag 기반 lifecycle로 정리한다.

cold start UX를 위해 유효한 `UPLOADING` Job도 사용자가 포기할 수 있는 cancel
operation이 필요하다. cancel은 분석을 시작하지 않은 Job만 종료하고 새 Job 생성을
막지 않아야 한다.

## 현재 구현과 목표 계약의 차이

아래 항목은 v3 문서 작성 시점의 backend `develop`에서 확인된 후속 보완 대상이다.

| 우선순위 | 차이 | 영향 |
| --- | --- | --- |
| P0 | Job 목록의 `scope`가 repository query에 반영되지 않음 | `ACTIVE` 요청에도 완료·만료 Job이 섞여 red dot과 복구 대상이 오염됨 |
| P0 | `UPLOADING` 만료를 descriptor/commit에서 검증하지 않음 | 과거 expiration의 S3 policy가 발급되어 `403`, Job 고착 발생 |
| P0 | upload Job cancel API가 없음 | cold start에서 원본 파일이 없으면 친절하게 새로 시작할 수 없음 |
| P1 | attempt deadline 조회 repository는 있으나 sweep service/scheduler가 없음 | callback이 사라지면 `QUEUED/DISPATCHED` 상태가 자동 실패로 바뀌지 않음 |
| P1 | 통합 analysis handler는 worker claim API를 호출하지 않음 | 중복 Lambda invocation의 provider 실행 전 차단이 적용되지 않음 |
| P1 | create/commit/retry가 `Idempotency-Key`를 받지만 현재 service에서 사용하지 않음 | 응답 유실 시 mutation replay 보장이 불완전함 |
| P1 | OpenAPI callback security prefix가 `/tasks/`로 남아 있음 | 실제 `/attempts/` callback 문서에 HMAC security가 정확히 표시되지 않음 |
| P1 | discard operation이 `REVIEW_REQUIRED` 상태를 검사하지 않음 | 분석 전·처리 중 document도 `DISCARDED`로 바뀔 수 있음 |
| P2 | worker client와 enum에 분리 Lambda용 claim/OCR/LLM callback 코드가 남아 있음 | 현재 계약 이해를 어렵게 하고 잘못된 endpoint 사용 가능성을 높임 |

이 표는 설계상 의도와 현재 구현을 구분하기 위한 것이다. 완료된 항목은 코드와
canonical `api.json`이 함께 변경된 뒤 표에서 제거한다.

## 권한과 개인정보 보호

- public API의 `userId`는 인증된 JWT에서만 가져온다.
- 모든 Job, document, source, draft, retry, discard와 register operation은 owner를 확인한다.
- Job 생성에서 Property 소유권을 검증하고, 이후 operation은 소유 Job/document를 기준으로 접근한다.
- Presigned POST의 bucket과 exact key는 backend가 발급한다.
- worker는 backend가 commit한 source version과 checksum만 읽는다.
- callback은 HMAC signature, timestamp와 body size를 검증한다.
- callback과 application log에는 이미지, OCR Markdown과 draft 본문을 넣지 않는다.
- OpenAI 호출은 `store=false`와 비식별 safety identifier를 사용한다.

## 로컬과 AWS 배포

### 로컬

기본 app compose와 `deploy/app-local/docker-compose.contract-ocr.yml`을 함께
실행한다. Spring, PostgreSQL, Redis와 worker proxy는 Docker에서 실행하고,
S3/KMS, LlamaParse와 OpenAI는 실제 외부 서비스를 사용한다.

worker proxy는 Lambda async invoke와 같은 빈 `202`를 먼저 반환하고 analysis
handler를 background에서 실행한다.

### staging/production

- private versioned S3 bucket
- customer managed KMS key
- Secrets Manager worker secret
- immutable ECR image
- 단일 analysis Lambda, reserved concurrency 5
- CloudWatch log retention과 X-Ray tracing
- Spring에서 Lambda async invoke

주요 환경변수는 다음과 같다.

- `CONTRACT_OCR_CALLBACK_SECRET`
- `CONTRACT_OCR_ANALYSIS_FUNCTION_NAME`
- `CONTRACT_OCR_S3_BUCKET`
- `CONTRACT_OCR_S3_KMS_KEY_ID`
- `CONTRACT_OCR_LAMBDA_ENDPOINT`
- `CONTRACT_OCR_S3_ENDPOINT`
- `LLAMA_CLOUD_API_KEY`
- `OPENAI_API_KEY`
- `CONTRACT_OCR_SAFETY_IDENTIFIER_SECRET`

## v3에서 의도적으로 제외하는 구조

- OCR workflow용 Redis queue와 active set
- OCR/LLM 분리 Lambda와 stage별 callback
- SQS, EventBridge와 Step Functions
- 페이지별 Lambda와 실패 페이지만 retry
- heartbeat lease와 fencing token
- provider invocation의 물리적 exactly-once 보장
- 자동 provider retry
- DynamoDB distributed rate limiter
- 처리 중 artifact를 즉시 모두 지우는 purge saga

## 요약

v3는 PostgreSQL이 workflow 상태를, DB outbox가 분석 요청 전달을, 단일 Lambda가
OCR과 LLM 실행을 소유한다. 앱은 `ANALYSIS`라는 거친 상태를 adaptive polling하고
시간 기반 진행률로 표현한다.

이 구조에서 correctness를 위해 가장 먼저 보완할 부분은 worker 분리 여부가 아니라
시간과 중단 경계다. `UPLOADING` 만료, ACTIVE 조회, commit 조건부 전환, upload
cancel과 callback 유실 처리가 서버의 동일한 상태 정책을 따라야 한다.
