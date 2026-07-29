## 한눈에 보기

Landy는 임대차계약서 이미지에서 세입자, 월세, 보증금과 계약 기간 등을 추출해
검토용 초안을 만든다. AI 결과를 바로 등록하지 않고, 사용자가 확인·수정한 값만
Tenant로 등록한다.

```mermaid
flowchart LR
    A["계약서 이미지<br/>1~6장"] --> B["이미지 보정<br/>PDF 조립"]
    B --> C["LlamaParse"]
    C --> D["페이지별 Markdown"]
    D --> E["OpenAI<br/>Structured Output"]
    E --> F["규칙 검증"]
    F --> G["사용자 검토·수정"]
    G --> H["Tenant 등록"]
```

현재 제품 범위:

- Job당 최대 10계약
- 계약당 JPEG 또는 PNG 1~6장
- 서로 다른 계약은 최대 5건까지 병렬 처리
- 먼저 분석된 계약부터 검토 가능
- 실패한 계약은 사용자가 다시 분석 가능
- v2의 사용자 입력은 이미지 전용

## 해결하려는 문제

임대인은 계약서를 보면서 세입자 이름, 연락처, 월세, 보증금과 계약 기간을 직접
입력해야 한다. 계약서마다 양식과 표현이 다르고, 정보가 여러 페이지에 나뉘기도
해 단순한 규칙 기반 추출만으로 처리하기 어렵다.

이 기능의 목적은 계약 내용을 자동 확정하는 것이 아니다. 사용자가 빠르게 검토할
수 있는 초안을 만들어 반복 입력을 줄이는 것이 목적이다.

현재 기능은 다음 원칙을 따른다.

- 계약서의 법적 의미를 판단하지 않는다.
- 사용자 확인 없이 Tenant를 자동 등록하지 않는다.
- AI가 읽지 못한 필수값을 임의로 생성하지 않는다.

## 현재 전체 아키텍처

Landy 앱은 Spring backend에서 upload descriptor를 발급받은 뒤 계약서 이미지를
S3에 직접 업로드한다. 이미지 파일이 backend를 통과하지 않기 때문에 서버가
대용량 파일을 직접 전달하지 않는다.

Spring backend는 사용자 인증과 소유권 확인, 처리 상태 관리, Worker 호출과
Tenant 등록을 담당한다. 실제 OCR과 LLM 처리는 각각 별도의 Lambda Worker에서
수행한다.

```mermaid
flowchart TB
    App["Landy 앱"]
    Backend["Spring backend"]
    Redis[("Redis<br/>처리 상태")]
    S3[("S3<br/>원본·AI 결과")]
    PG[("PostgreSQL<br/>Tenant·완료 문서")]
    OCR["OCR Lambda"]
    LLM["LLM Lambda"]
    Llama["LlamaParse"]
    OpenAI["OpenAI"]

    App -->|"Job 생성·상태 조회<br/>검토·Tenant 등록"| Backend
    App -->|"계약서 이미지 직접 upload"| S3

    Backend <--> Redis
    Backend <--> PG
    Backend --> OCR
    Backend --> LLM

    OCR <--> S3
    OCR --> Llama

    LLM <--> S3
    LLM --> OpenAI
```

데이터의 역할은 다음과 같이 나뉜다.

- Redis: 처리 중인 Job과 계약별 진행 상태
- S3: 원본 이미지, OCR 결과와 검토용 초안
- PostgreSQL: Tenant·Payment와 완료된 문서의 metadata

## 현재 AI 처리 구조

### 1. 이미지 전처리

계약서 이미지는 회전 방향, 색상과 크기가 제각각이다. Worker에서 EXIF 회전을
적용하고 metadata를 제거한 뒤 sRGB JPEG로 정규화한다.

### 2. 계약 단위 문서 분석

계약 한 건의 이미지를 페이지 순서대로 하나의 multi-page PDF로 조립하고,
LlamaParse V2 Parse Job 한 건으로 처리한다.

페이지별로 독립 처리하지 않는 이유는 다음과 같다.

- 표와 문맥이 여러 페이지에 이어질 수 있다.
- 계약 전체의 페이지 순서를 하나의 처리 단위에서 보존할 수 있다.
- 계약당 provider 요청 수와 orchestration을 단순하게 유지할 수 있다.

대신 한 페이지만 실패해도 해당 계약 전체를 다시 처리한다.

### 3. 구조화된 필드 추출

LlamaParse가 반환한 페이지별 Markdown을 순서대로 결합하고, OpenAI Structured
Output으로 Tenant 등록 DTO 형태의 초안을 만든다.

현재 추출하는 값:

- 호실
- 세입자 이름
- 연락처
- 월세
- 월세 납부일
- 보증금
- 계약 시작일
- 계약 종료일

응답은 Zod와 Java business rule로 다시 검증한다. 필수값이 없거나 형식이
잘못된 경우에는 Tenant 등록을 막고 사용자가 직접 확인하게 한다.

### 4. Warning과 사용자 검토

LLM은 Markdown에서 값이 없거나 여러 후보가 존재하는 등 모호한 내용을 발견하면
사용자에게 보여줄 warning을 함께 생성한다.

AI 결과는 어디까지나 검토용 초안이다. 사용자가 값을 수정하면 revision을
저장하고, 최종 확정된 revision만 Tenant 등록에 사용한다.

## 현재 확인된 한계

현재 LLM은 원본 이미지가 아니라 LlamaParse Markdown만 입력으로 받는다.

OCR 결과 자체에 값이 없거나 여러 후보가 있는 경우에는 LLM이 모호함을 발견할 수
있다. 반면 원본에는 `100,000,000원`이라고 적혀 있지만 OCR이
`10,000,000원`으로 잘못 읽은 경우, 잘못 읽은 문장이 자연스럽다면 LLM은 이를
사실로 받아들일 수 있다.

즉, 현재 warning은 OCR 결과의 의미가 모호한지는 어느 정도 판단하지만, OCR이
원본 이미지를 정확하게 읽었는지는 판단하지 못한다.

다음은 이 문제를 설명하기 위한 가상 예시다.

```mermaid
flowchart LR
    A["원본 이미지<br/>보증금 100,000,000원"]
    B["OCR Markdown<br/>보증금 10,000,000원"]
    C["LLM 추출 결과<br/>deposit = 10,000,000"]
    D["문장 자체는 자연스러움<br/>warning 없음"]

    A -->|"OCR 오인식"| B
    B -->|"사실로 간주"| C
    C --> D
```

## 멘토님께 받고 싶은 피드백

### 1. OCR 오인식 대응

현재 downstream LLM은 OCR 결과를 사실로 받아들이기 때문에, 자연스럽게 잘못
인식된 문구를 발견하기 어렵습니다. 이를 보완하기 위해 LLM이 원본 이미지를 함께
보게 하는 방식과 여러 OCR 결과를 비교하는 방식을 고려할 수 있는데, MVP
단계에서는 비용과 복잡도를 감안해 어느 수준까지 대응하는 것이 적절할까요?

### 2. MVP 평가 범위

계약서 필드는 정규화 후 exact match로 평가할 수 있지만, 필수값 누락이나 warning
없이 잘못된 값을 반환하는 문제도 중요합니다. MVP 단계에서 최소한 어느 정도의
데이터셋과 지표를 준비해야 할까요? 반대로 초기 단계에서는 생략해도 되는 평가는
무엇일까요?

### 3. 사용자 검토가 있는 제품의 출시 기준

이 기능은 AI 결과를 바로 등록하지 않고 사용자가 검토합니다. 모든 필드가
완벽하지 않더라도 사용할 수 있지만, 보증금·월세·계약 기간처럼 중요한 값이 틀린
상태로 자연스럽게 표시되는 문제는 위험합니다. Human-in-the-loop 제품의
MVP에서는 어느 정도 품질을 출시 가능 기준으로 보는 것이 현실적일까요?

## 현재 구현 상태

- 앱의 이미지 upload부터 초안 검토와 Tenant 등록까지의 흐름
- 계약별 multi-page PDF 조립과 LlamaParse V2 연동
- OpenAI Structured Output과 사용자 수정 revision
- 모호한 추출 결과에 대한 warning
- 실패한 계약의 사용자 재시도

## 관련 문서

- [[계약서 OCR production 통합 설계 v2]]
