# 계약서 OCR production 통합 설계

## 개요

Landy 앱에서 계약서 이미지를 업로드하고, CLOVA OCR과 OpenAI Structured
Outputs를 거쳐 검토용 draft를 생성한 뒤 Tenant로 등록하는 v1 구조다.

핵심 원칙은 다음과 같다.

- OCR 처리 상태는 Redis에서 일시적으로 관리한다.
- Tenant, Payment와 완료 계약서 metadata는 PostgreSQL에 영구 저장한다.
- 원본 이미지, OCR 원문과 draft 같은 실제 content는 S3에 저장한다.
- 별도 Node.js HTTP server, SQS, EventBridge와 Step Functions는 추가하지 않는다.
- OCR은 전체 시스템에서 계약 한 건씩 처리하고, 한 계약의 페이지는 순서대로
  CLOVA에 요청한다.
- LLM은 서로 다른 계약을 초기 concurrency 5까지 병렬 처리한다.
- 자동 provider retry는 사용하지 않고, 실패한 계약은 사용자가 직접 retry한다.

## v1 입력 한도

- Job 하나당 최대 10계약
- 계약당 JPEG 또는 PNG 최대 6페이지
- Job 전체 최대 60페이지
- source 하나당 최대 20 MiB
- Job 전체 최대 1,200 MiB

## 저장소별 책임

| 저장소 | 관리하는 데이터 | 관리하지 않는 데이터 |
| --- | --- | --- |
| PostgreSQL | User, Property, Tenant, Payment, Tenant 등록 idempotency receipt, 완료 계약서의 소유자·S3 위치·보관 상태 | OCR Job, queue, stage, attempt, OCR 원문, draft 내용 |
| Redis | OCR Job 상태, 계약별 stage, `attemptId`, queue, deadline, 오류, retry 가능 시각, S3 reference, draft revision, active/recent Job 목록 | 이미지, OCR 원문, draft JSON, Tenant·Payment |
| S3 | 원본 이미지, normalized image, ordered OCR transcript, LLM draft, 사용자 수정 revision | Job 상태, Tenant 등록 상태 |
| 앱 기기 | 복구할 `jobId`, Tenant 등록용 `registrationRequestId` | 처리 상태의 source of truth |

### PostgreSQL

영구 보관이 필요한 비즈니스 데이터만 저장한다.

- 기존 User와 Property
- Tenant
- 과거 월의 `INITIALIZED` Payment
- Tenant 등록 idempotency receipt
  - `userId`
  - `registrationRequestId`
  - 요청 `payloadHash`
  - 생성된 `tenantId`
- 완료 계약서 metadata
  - 내부 PK와 public document ID
  - `userId`, `propertyId`
  - S3 prefix
  - `STORING | ACTIVE | DELETING`
  - 생성·수정·삭제 시각

계약서 이미지, 이름, 전화번호, 주소, 금액, OCR 원문과 draft 내용은 PostgreSQL에
저장하지 않는다.

### Redis

처리 중이거나 최근 완료된 OCR Job의 일시 상태를 관리한다.

- Job metadata와 Job 안의 계약 목록
- 원본별 pinned `S3 key + versionId + checksum`
- 계약별 현재 stage와 `attemptId`
- OCR/LLM dispatch queue
- OCR active marker와 LLM active set
- stage deadline
- 비식별 오류 type과 retry 가능 시각
- draft의 S3 reference, `payloadHash`, `clientRevision`
- 사용자별 active/recent Job 목록
- 사용자 결정 `PENDING | REGISTERED | DISCARDED`

모든 key는 `contract-ocr:` namespace를 사용한다. Processing/review Job과 terminal
Job은 기준 시각부터 7일 동안 조회할 수 있다. Redis 데이터가 유실되면 진행 중
OCR Job을 PostgreSQL에서 복구하지 않고 사용자가 새 Job을 시작한다.

Redis에는 OCR 이미지, OCR 원문과 draft JSON을 넣지 않는다. 기존 backend의
Redis를 함께 사용하며 OCR 전용 Redis server는 추가하지 않는다.

### S3

개인정보가 포함된 실제 content를 저장한다.

- 업로드한 JPEG/PNG 원본과 object version
- OCR용 normalized JPEG
- 페이지 순서대로 결합한 ordered OCR transcript
- OpenAI Structured Output draft
- 사용자가 수정한 draft revision
- 실패한 attempt의 임시 artifact

처리 중 artifact에는 temporary retention을 적용한다. 완료 계약서로 확정된
artifact는 stored retention으로 전환하고, 채택되지 않은 version과 실패 attempt
artifact는 lifecycle로 정리한다.

## 전체 처리 흐름

```mermaid
sequenceDiagram
    autonumber

    actor App as Landy 앱
    participant Spring as Spring Backend
    participant Redis
    participant S3
    participant OCR as OCR Lambda
    participant CLOVA
    participant LLM as LLM Lambda
    participant OpenAI
    participant PG as PostgreSQL

    App->>Spring: OCR Job 생성 요청<br/>propertyId, 최대 10계약
    Spring->>PG: 사용자와 Property 소유권 확인
    Spring->>Redis: Job, 계약 목록, upload descriptor metadata 저장
    Spring-->>App: jobId와 Presigned upload descriptor

    loop 최대 10계약 × 계약당 최대 6페이지
        App->>S3: 원본 이미지 직접 업로드
    end

    App->>Spring: Job commit
    Spring->>S3: HeadObject<br/>version, checksum, 크기, MIME 검증
    Spring->>Redis: pinned source 저장<br/>계약을 OCR queue에 등록

    loop 전역에서 계약 한 건씩
        Spring->>Redis: OCR queue 조회 및 DISPATCHED 전이
        Spring->>OCR: 계약 한 건 비동기 호출
        OCR->>Spring: STARTED callback
        Spring->>Redis: attemptId CAS claim

        OCR->>S3: pinned 원본 version 읽기
        OCR->>OCR: 회전, metadata 제거, JPEG 정규화

        loop 페이지 순서대로 최대 6회
            OCR->>CLOVA: OCR 요청
            CLOVA-->>OCR: 페이지 OCR 결과
        end

        OCR->>S3: normalized image와 ordered transcript 저장
        OCR->>Spring: transcript reference callback
        Spring->>Redis: OCR 완료 및 LLM queue 등록
    end

    par 서로 다른 계약 최대 5개
        Spring->>LLM: LLM 작업 호출
        LLM->>S3: ordered transcript 읽기
        LLM->>OpenAI: gpt-5.6-luna Structured Output
        OpenAI-->>LLM: 검토용 DTO
        LLM->>LLM: Zod 재검증
        LLM->>S3: draft 저장
        LLM->>Spring: draft reference callback
    end

    Spring->>S3: draft 읽기 및 Java DTO 재검증
    Spring->>PG: stored document를 STORING으로 생성
    Spring->>S3: 채택 artifact를 영구 보관 대상으로 전환
    Spring->>PG: stored document를 ACTIVE로 전환
    Spring->>Redis: 계약을 REVIEW_REQUIRED로 전환

    loop 앱 foreground polling
        App->>Spring: Job 상태 조회<br/>처음 30초 2초, 이후 5초
        Spring->>Redis: 계약별 처리 상태 조회
        Spring-->>App: 먼저 완료된 계약과 draft 반환
    end

    App->>Spring: 사용자가 수정한 draft 저장
    Spring->>S3: 새 draft revision 저장
    Spring->>Redis: reference, hash, revision 갱신

    App->>Spring: Tenant 등록<br/>registrationRequestId 포함
    Spring->>PG: Property 소유권과 Tenant validation
    Spring->>PG: 하나의 transaction<br/>Tenant + INITIALIZED Payment + receipt
    PG-->>Spring: tenantId
    Spring->>Redis: 해당 계약을 REGISTERED로 전환
    Spring-->>App: tenantId 반환
```

앱은 foreground 진입 후 처음 30초 동안 2초 간격으로 상태를 조회하고, 이후에는
5초 간격으로 조회한다. Background에서는 polling을 중단하고 foreground 복귀 즉시
다시 조회한다. 다른 계약이 처리 중이어도 `REVIEW_REQUIRED`가 된 계약부터
확인·수정·등록할 수 있다.

## 상태와 retry

```mermaid
flowchart LR
    Q[QUEUED] --> O[OCR_PROCESSING]
    O --> L[LLM_PROCESSING]
    L --> S[STORING]
    S --> R[REVIEW_REQUIRED]
    R --> T[REGISTERED]
    R --> D[DISCARDED]

    O --> F[RETRYABLE_FAILED]
    L --> F
    S --> F

    F -->|사용자 retry| N[새 attemptId]
    N -->|OCR 실패| O
    N -->|LLM 실패| L
    N -->|보관 실패| S

    O --> X[FINAL_FAILED]
    L --> X
    S --> X
```

- 명시적인 실패 callback을 받으면 즉시 사용자 retry를 허용한다.
- callback이 없으면 Lambda timeout과 짧은 buffer가 지난 뒤 retry를 허용한다.
- OCR retry는 계약 전체 OCR을 다시 실행한다.
- LLM retry는 저장된 ordered transcript를 재사용한다.
- Storage retry는 provider를 다시 호출하지 않고 기존 artifact를 재사용한다.
- Lambda와 provider의 자동 retry는 사용하지 않는다.
- 이전 `attemptId`의 늦은 callback은 Redis CAS에서 무시한다.

## Tenant 등록과 idempotency

`registrationRequestId`는 Tenant 중복 생성을 막는 등록 요청 번호다. HTTP에서는
`Idempotency-Key`로 전달할 수 있다.

1. 앱이 Tenant 등록을 시작할 때 UUID를 생성한다.
2. 서버는 Tenant, 과거 월 `INITIALIZED` Payment와 idempotency receipt를 같은
   PostgreSQL transaction에서 저장한다.
3. 서버 응답이 유실되면 앱은 같은 `registrationRequestId`로 재요청한다.
4. 같은 key와 같은 payload면 기존 `tenantId`를 반환한다.
5. 같은 key와 다른 payload면 conflict를 반환한다.

현재 backend는 앱이 Payment 생성 API를 별도로 호출하는 구조가 아니다.
`TenantService.createTenant()`가 Tenant를 저장한 뒤 과거 납부월의
`INITIALIZED` Payment를 서버에서 자동 생성한다.

완료 계약서 record와 Tenant는 v1에서 product relation을 만들지 않는다.

## 권한 검증

- `userId`는 request body나 query가 아니라 인증된 JWT에서 가져온다.
- 모든 public operation은 `(publicId, userId)`로 owner를 확인한다.
- Job 생성과 Tenant 등록에서 Property 소유권을 각각 검증한다.
- Presigned upload의 bucket과 key는 backend가 생성한다.
- Callback의 S3 reference는 current attempt에 예약된
  bucket/key/prefix/version/checksum 범위에 속할 때만 채택한다.
- 추측하기 어려운 random ID는 identifier일 뿐 authorization 경계로 사용하지
  않는다.

## 완료 문서 삭제

- 처리 중 Job 삭제는 지원하지 않는다.
- Job 전체가 terminal이 된 뒤 완료 문서 삭제 UI를 제공한다.
- 삭제는 stored document를 `DELETING`으로 전이한다.
- S3 prefix의 모든 version과 delete marker를 제거한다.
- PostgreSQL record를 soft delete한다.
- S3 삭제가 일부 실패하면 `DELETING` 상태에서 같은 요청으로 다시 시도한다.

## v1에서 의도적으로 제외하는 구조

- PostgreSQL OCR Job/task queue와 attempt history
- SQS, EventBridge와 Step Functions
- 페이지별 Lambda와 실패 페이지만 retry
- heartbeat lease와 fencing token
- provider invocation의 물리적 exactly-once 보장
- DynamoDB distributed rate limiter
- OCR 전용 Redis server
- 자동 provider retry
- mixed-version 무중단 rollout
- 복잡한 문서 삭제 saga
