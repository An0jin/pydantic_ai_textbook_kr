# [교재 목차 & 커리큘럼] 인공지능 일반: Pydantic · Pydantic AI · pgvector RAG · Graph · Evals

> **Pydantic · Pydantic AI · PostgreSQL(pgvector) RAG · Pydantic Graph · Pydantic Evals (Jupyter Notebook 기반)**

- **대상**: 파이썬 기초 문법 수강 완료자 (학생·입문자·실무자 누구나 활용 가능한 범용 교재)
- **분량**: 한 학기 정규 교과 — **16주 / 총 64차시** (주 4차시 기준, 1차시 = 50분)
- **실습 환경**: **Jupyter Notebook** (VS Code Jupyter 또는 JupyterLab) + Python 3.10+ + **PostgreSQL (`pgvector` 확장)**
  - DB 실행은 `docker-compose.yml`(`pgvector/pgvector:pg17`) 또는 원격 PostgreSQL(Supabase·Neon 등) 연결 모두 지원
- **사용 LLM**: Google Gemini API (무료 티어 활용, `pydantic-ai` 연동)
- **수업 목표**: 데이터 검증(`pydantic`), AI 에이전트(`pydantic-ai`), 벡터 DB 문서 검색(`PostgreSQL + pgvector`), 상태 기반 워크플로우(`pydantic-graph`), 자동 평가(`pydantic-evals`)를 단계별 실습으로 익혀 **정확하고 검증된 AI 챗봇**을 구현한다.

---

## 설계 원칙

1. **빠른 AI 진입**: Part 1(Pydantic 3주) 직후 **4주차부터 바로 Pydantic AI 챗봇**을 만들기 시작해 학생들의 학습 몰입도를 높입니다.
2. **목적 중심 SQL**: 별도 DB 과목처럼 CRUD·`UPDATE`·`JOIN`을 길게 다루지 않고, **벡터 DB(`pgvector`) 적재·초기화(`TRUNCATE`/`DELETE`)·필터링·유사도 정렬에 꼭 필요한 필수 SQL**만 Part 3 첫 주에 압축해 다룹니다.
3. **Jupyter Notebook 완결형**: 별도 웹 프레임워크 없이 노트북 셀에서 실행·Mermaid 시각화·평가 리포트 출력을 모두 해결합니다.
4. **누구나 공감하는 범용 예제**: 일상·학교·문서 검색 등 친숙한 공통 예제를 사용해 어떤 분야의 학습자도 쉽게 따라올 수 있습니다.
5. **주간 2+2 운영 리듬**: 매주 `1~2차시 핵심 개념 및 예제 실행` → `3~4차시 응용 연습 및 실습 과제`로 구성합니다.

---

## 전체 로드맵 한눈에 보기

| 파트                                            |  주차  |   차시   | 핵심 주제                                                                                                    | 핵심 실습 내용 (`.ipynb`)                    |
| :---------------------------------------------- | :-----: | :-------: | :----------------------------------------------------------------------------------------------------------- | :--------------------------------------------- |
| **Part 1. Pydantic 핵심**                 |  1~3주  | 1~12차시 | `BaseModel`, `Field`, 검증기, 중첩 모델, JSON, `pydantic-settings`                                     | 데이터 검증 모델 & `.env` 설정 모듈          |
| **Part 2. Pydantic AI 에이전트**          |  4~7주  | 13~28차시 | `Agent`, 멀티턴, `output_type`, Tool/`deps`, 스트리밍·멀티 에이전트                                   | 도구와 기억을 갖춘 Jupyter 대화형 챗봇         |
| **Part 3. PostgreSQL & `pgvector` RAG** | 8~11주 | 29~44차시 | 필수 SQL(`CREATE`/`INSERT`/`TRUNCATE`/`SELECT`), 임베딩, `pgvector`(`<=>`·HNSW), 청킹, RAG 챗봇 | `pgvector` 벡터 DB 기반 문서 검색 챗봇       |
| **Part 4. Pydantic Graph**                | 12~14주 | 45~56차시 | `GraphBuilder`, `@g.step`, Mermaid 시각화, 조건 분기·검수 루프                                          | 의도 분류 → RAG/일반 분기 → 검수 그래프 챗봇 |
| **Part 5. 테스트 & Pydantic Evals**       | 15~16주 | 57~64차시 | `TestModel`, `Dataset`, `Case`, 결정론적 평가기, `LLMJudge`                                          | 챗봇 자동 채점 & 성능 개선 실습                |

---

## 주차별 상세 커리큘럼 및 교재 목차

### Part 1. 견고한 데이터 모델링: Pydantic (1~3주 / 12차시)

> AI 챗봇의 입출력·설정·문서 청크를 안전하게 다루기 위한 데이터 스키마와 검증 기술을 익힙니다.

- **1주 (1~4차시) — 환경 세팅 & `BaseModel` 핵심**
  - 1~2차시: 오리엔테이션, 가상환경(`uv`/`venv`) 및 Jupyter Notebook 세팅, `BaseModel` 기본·자동 타입 변환(Coercion)·`ValidationError` 읽기
  - 3~4차시: 선택 필드(`T | None`), 기본값(`default_factory`), `Literal`·`Enum` 실습
- **2주 (5~8차시) — 제약 조건(`Field`)과 커스텀 검증기**
  - 5~6차시: `Field` 제약 조건(`gt`, `ge`, `lt`, `le`, `min_length`, `max_length`)
  - 7~8차시: `@field_validator`, `@model_validator`로 복합 규칙 검증 실습
- **3주 (9~12차시) — 중첩 모델, `TypeAdapter` & JSON 직렬화**
  - 9~10차시: 중첩 모델, `TypeAdapter`로 리스트 데이터 검증하기
  - 11~12차시: `model_dump()` / `model_dump_json()` / `model_validate_json()`으로 JSON 파일 저장·불러오기 종합 실습

---

### Part 2. 똑똑한 에이전트 만들기: Pydantic AI (4~7주 / 16차시)

> Google Gemini API와 Pydantic AI를 결합해 대화 기억, 구조화 출력, 도구 호출, 멀티 에이전트를 구현합니다.

- **4주 (13~16차시) — 첫 번째 `Agent`와 멀티턴 대화**
  - 13~14차시: Google AI Studio API 키 발급 & `pydantic-settings`(`BaseSettings`)로 `.env` 안전 로드, `Provider → Model → Agent` 구조, `await agent.run(...)`, `ModelSettings(temperature=...)` 실험
  - 15~16차시: `result.all_messages()`와 `message_history`로 대화 문맥 유지 — Jupyter에서 대화하는 페르소나 챗봇 만들기
- **5주 (17~20차시) — 구조화된 출력(`output_type`)과 출력 검증**
  - 17~18차시: `output_type=MyPydanticModel`, `Field(description=...)`로 AI 안내하기, Union 타입 분기
  - 19~20차시: `@agent.output_validator`와 `ModelRetry`로 조건 미달 시 AI가 스스로 수정하게 만들기 (예: 4지선다 퀴즈 자동 출제기)
- **6주 (21~24차시) — 도구(Tool)와 의존성 주입(`deps_type`, `RunContext`)**
  - 21~22차시: `@agent.tool_plain`으로 AI에게 기능 부여하기 (정확한 계산, 로컬 JSON 데이터 조회)
  - 23~24차시: `deps_type`, `RunContext`, `@agent.tool`, `@agent.instructions`로 사용자 정보·외부 리소스를 안전하게 주입하기
- **7주 (25~28차시) — 스트리밍, 멀티모달 & 멀티 에이전트 위임**
  - 25~26차시: `run_stream()` 실시간 응답 출력 + 이미지 입력(`BinaryContent`)으로 사진·도표 이해하기
  - 27~28차시: 에이전트 위임(Agent Delegation) — 총괄 에이전트가 도구 안에서 전문 에이전트 호출하기 + **중간 점검**

---

### Part 3. 벡터 DB와 지식 검색: PostgreSQL & `pgvector` RAG (8~11주 / 16차시)

> 벡터 DB 활용에 꼭 필요한 PostgreSQL SQL 핵심을 익힌 뒤, `pgvector`로 문서 검색 기반 RAG 챗봇을 완성합니다.

- **8주 (29~32차시) — Docker로 PostgreSQL 띄우기 & Jupyter `%%sql` 필수 SQL**
  - 29~30차시: Docker 5분 개념 & 설치(`docker compose up -d`, 또는 Supabase/Neon 클라우드 대안), Jupyter `%%sql`(`jupysql`)로 `CREATE TABLE`, `TRUNCATE`/`DELETE`, `INSERT INTO` 실행
  - 31~32차시: `%%sql` 검색 핵심 문법 — `SELECT`, `WHERE`(조건·`ILIKE`), `ORDER BY`, `LIMIT`으로 원하는 데이터만 표로 빠르게 뽑아내기
- **9주 (33~36차시) — 텍스트 임베딩과 `pgvector` 유사도 검색**
  - 33~34차시: LLM 환각(Hallucination)의 원인과 임베딩(Embedding) 원리, `pydantic_ai.Embedder`로 문장을 숫자 벡터로 변환하기
  - 35~36차시: `CREATE EXTENSION IF NOT EXISTS vector`, `vector(N)` 컬럼 테이블 생성, 코사인 거리 연산자(`<=>`)와 `HNSW` 인덱스로 유사도 검색 실행하기
- **10주 (37~40차시) — 문서 청킹(Chunking) & 메타데이터 필터 벡터 검색**
  - 37~38차시: 긴 텍스트/마크다운 문서 청킹(Chunking) 전략과 Pydantic 모델(`DocumentChunk`, `SearchResult`)로 `pgvector`에 적재하기 (변경 시 `TRUNCATE`/`DELETE` 후 재적재)
  - 39~40차시: **SQL `WHERE` 메타데이터 필터 + `ORDER BY embedding <=> %s LIMIT k`** 결합 검색 실습 (카테고리·출처별 정밀 검색)
- **11주 (41~44차시) — `pgvector` 기반 RAG 챗봇 완성**
  - 41~42차시: `deps_type`으로 PostgreSQL 연결을 주입하고, `pgvector` 검색 함수를 `@agent.tool`로 연결하기
  - 43~44차시: 검색된 문서를 근거로 출처를 밝히며 답하고, 문서에 없는 내용은 모른다고 답하는 **환각 방지 RAG 챗봇** 완성

---

### Part 4. 다단계 워크플로우 제어: Pydantic Graph (12~14주 / 12차시)

> 단일 에이전트의 한계를 넘어, 상태 머신과 그래프 구조로 의도 분류·RAG 검색·답변 검수를 통합 제어합니다.

- **12주 (45~48차시) — `pydantic_graph` 입문과 시각화**
  - 45~46차시: 단일 에이전트 루프 vs 그래프 워크플로우 — `GraphBuilder`, `@g.step`, `StepContext`, `start_node`, `end_node`
  - 47~48차시: 순차 파이프라인 그래프 실행(`await graph.run(...)`) 및 Jupyter에서 Mermaid 다이어그램으로 흐름 시각화하기
- **13주 (49~52차시) — 조건 분기(라우팅)와 공유 상태(State)**
  - 49~50차시: 공유 상태(State) 관리와 조건부 분기 — 질문 의도에 따라 `일반 대화` / `pgvector RAG 문서 검색` / `도구 실행` 노드로 자동 라우팅
  - 51~52차시: 분기별 결과 통합 및 예외 처리 실습
- **14주 (53~56차시) — 검수 루프 & 다단계 RAG 챗봇 완성**
  - 53~54차시: 답변 근거·품질 기준 미달 시 재생성하는 **검수 루프**(최대 반복 횟수 제한으로 무한 루프 방지) 구현
  - 55~56차시: "의도 분류 → RAG/전담 에이전트 → 답변 검수" 전체 그래프 챗봇 통합 및 디버깅

---

### Part 5. 신뢰성 검증과 자동 채점: 테스트 & Pydantic Evals (15~16주 / 8차시)

> 챗봇의 정확도와 안전성을 데이터셋과 평가 지표로 수치화하고, 리포트를 보며 개선하는 방법을 익힙니다.

- **15주 (57~60차시) — 에이전트 단위 테스트 & `pydantic_evals` 기초**
  - 57~58차시: `TestModel`, `FunctionModel`, `agent.override()`로 API 비용 없이 핵심 로직 단위 테스트하기
  - 59~60차시: `pydantic_evals` 구조(`Case`, `Dataset`, `await dataset.evaluate(...)`, `report.print()`)와 결정론적 평가기(`EqualsExpected`, `Contains`, `IsInstance`, `MaxDuration`)
- **16주 (61~64차시) — 커스텀 평가기, `LLMJudge` & 챗봇 품질 개선**
  - 61~62차시: 커스텀 `Evaluator` 작성 및 `LLMJudge`로 RAG/그래프 챗봇의 정확성·출처 일치·환각 여부 자동 채점하기 (스모크 테스트 우선 실행)
  - 63~64차시: 평가 리포트 분석 → 프롬프트·청킹·검색·그래프 개선 → 재평가로 점수 변화 확인 및 한 학기 총정리

---

## 교재 & 실습 노트북 저장소 구성 (파트별 독립 가상환경)

```text
pydantic_ai_textbook_kr/
├── README.md                    # 실행 가이드
├── CURRICULUM.md                # 전체 커리큘럼 및 목차 (현재 파일)
├── .env.example                 # GEMINI_API_KEY, DATABASE_URL 템플릿
├── .gitignore
├── part1_pydantic/              # 01~03주 (.venv, pyproject.toml, week01~03.ipynb)
├── part2_pydantic_ai/           # 04~07주 (.venv, pyproject.toml, week04~07.ipynb)
├── part3_pgvector_rag/          # 08~11주 (.venv, pyproject.toml, docker-compose.yml, data/, week08~11.ipynb)
├── part4_pydantic_graph/        # 12~14주 (.venv, pyproject.toml, week12~14.ipynb)
└── part5_pydantic_evals/        # 15~16주 (.venv, pyproject.toml, week15~16.ipynb)
```
