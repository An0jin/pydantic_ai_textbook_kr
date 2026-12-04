# [교재 목차 & 커리큘럼] Pydantic · Pydantic AI · pgvector RAG · Graph · Evals

> **문제 중심(PBL) 순서로 배우는 실전 AI 챗봇 개발 (Jupyter Notebook 기반)**

- **대상**: 파이썬 기초 문법 수강 완료자 (학생·입문자·실무자 누구나 활용 가능한 범용 교재)
- **분량**: 한 학기 정규 교과 — **16주 / 총 64차시** (주 4차시 기준, 1차시 = 50분)
- **실습 환경**: **Jupyter Notebook** (VS Code Jupyter 또는 JupyterLab) + Python 3.10+ + **PostgreSQL (`pgvector` 확장)**
  - DB 실행은 `docker-compose.yml`(`pgvector/pgvector:pg17`) 또는 원격 PostgreSQL(Supabase·Neon 등) 모두 지원
- **사용 모델**: Google Gemini API (**`gemini-3.1-flash-lite`**, 임베딩 **`gemini-embedding-2`**)
- **수업 목표**: AI 에이전트(`pydantic-ai`), 데이터 검증(`pydantic`), 문서 검색(`PostgreSQL + pgvector`), 워크플로우(`pydantic-graph`), 자동 평가(`pydantic-evals`)를 단계별 실습으로 익혀 **정확하고 검증된 AI 챗봇**을 구현한다.

---

## 설계 원칙

1. **문제 제기 → 해결 도구 → 합체 (PBL 흐름)**:
   - `1.pydantic/`: 먼저 AI(`1.LLM 기초.ipynb`)를 써보며 *"답변이 문자열이라 코드로 못 쓰네!"*를 체감한 뒤 → `OOP`와 `Pydantic`을 배우고 → `4.output.ipynb`에서 합체합니다.
   - `2.Rag/`: 먼저 `DB`·`RAG` 용어 스포일러 없이 **웹 검색과 PDF 통째 업로드의 불편함·한계**(`1.자료가 필요한 이유.ipynb`)를 직접 체감한 뒤 → **DB와 SQL 기초**를 배우고 → **임베딩과 `pgvector`**를 거쳐 **RAG 챗봇**을 완성합니다.
2. **독립 실행 가능한 셀 & `Provider → Model → Agent` 통일**: 모든 코드 셀은 필요한 `import`와 3단계 조립을 포함해 어느 셀만 따로 실행해도 바로 동작합니다.
3. **목적 중심 SQL**: 복잡한 `UPDATE`·`JOIN` 대신 문서 저장·초기화(`TRUNCATE`/`DELETE`)·필터링·유사도 정렬에 꼭 필요한 필수 SQL만 Jupyter `%%sql` 셀로 바로 실습합니다.
4. **불필요한 전문 용어 최소화**: 입문 단계에서 부담스러운 전문 용어나 웹 백엔드 지식 등은 과감히 덜어내고 직관적인 일상·게임·시험지 예제로 설명합니다.

---

## 전체 목차 (폴더 기준 로드맵)

| 폴더 (대단원) | 주차 | 차시 | 핵심 주제 | 노트북 구성 (`.ipynb`) |
| :--- | :---: | :---: | :--- | :--- |
| **[`1.pydantic/`](1.pydantic/)** | 1~6주 | 1~24차시 | 모듈 5가지, LLM 기초, OOP, `BaseModel`·`Field`·`Validator`, `output_type`, `tool` & `RunContext` | `1.LLM 기초` ~ `5. tool&RunContext` (5편 완료) |
| **[`2.Rag/`](2.Rag/)** | 7~11주 | 25~44차시 | 자료의 한계 → DB·Docker(`pgvector/pgvector`) & `%%sql` → 파이썬 DB 연결(`psycopg`) → 임베딩 & `pgvector` → RAG 챗봇 | `1.자료가 필요한 이유` ~ `5.RAG 챗봇` (5편) |
| **`3.Graph/`** | 12~14주 | 45~56차시 | `GraphBuilder`, `@g.step`, Mermaid 시각화, 조건 분기(라우팅), 답변 검수 루프 | `1.Graph기초` ~ `3.검수루프_챗봇` (3편 예정) |
| **`4.Eval/`** | 15~16주 | 57~64차시 | `TestModel`, `Dataset`, `Case`, 결정론적 평가기, `LLMJudge` 자동 채점 & 개선 | `1.TestModel과_Evals` ~ `2.LLMJudge_개선` (2편 예정) |

---

## 폴더별 상세 목차

### 1. [`1.pydantic/`](1.pydantic/) — LLM · OOP · Pydantic · Pydantic AI 핵심 (1~6주 / 24차시)

- **`1.LLM 기초.ipynb`** — 모듈, 라이브러리 & 첫 번째 AI 에이전트
  - 모듈 불러오기 5가지(`import`, `import as`, `from import`, `from import as`, `from import *` + 이름 충돌 주의)
  - 표준 vs 외부 라이브러리(`%pip install`), `.env` API 키 관리(`python-dotenv`)
  - `Provider → Model → Agent` (`gemini-3.1-flash-lite`), 멀티턴 대화(`message_history`), 이미지 이해(`BinaryContent`), `WebSearch`, `@agent.tool_plain` 미니 게임 조작, 문자열 출력의 한계 체험
- **`2.OOP기초.ipynb`** — 클래스, 상속 & 일반 클래스의 한계
  - `class`, `__init__`, `self`, 메서드 기본 (`Human`)
  - 상속(`super()`), 메서드 오버라이딩 (`Teacher`, `Developer`, `Student`)
  - 다형성(`for`), `isinstance()`, 추상 클래스(`ABC`, `@abstractmethod`), 종합 실습(`SchoolManager`) 및 일반 클래스의 타입 검증 한계 체험
- **`3.pydantic이란?.ipynb`** — 4단계 데이터 검문소
  - 1단계: `dict` vs 일반 `class` vs `Pydantic BaseModel`
  - 2단계: `Field` 길이·범위 제한(`min_length`, `max_length`, `ge`, `le`, `gt`, `lt`)
  - 3단계: `typing` (`Literal`, `List[str]`)으로 정해진 보기와 리스트 내부 타입 제한
  - 4단계: `@field_validator` & `@model_validator` (`mode="before"` 자동 보정 / `mode="after"` 복합 검사)
- **`4.output.ipynb`** — 구조화된 출력(`output_type`) 합체!
  - 일반 `str` 출력의 함정(`"강남순은 남자다"` 버그) → `output_type=Human` 해결
  - `Field(description=...)`이 AI 양식지(`model_json_schema()`)로 전달되는 원리
  - `list[str]` + `Field` 범위로 4지선다 퀴즈 생성기, `Union` 분기(`CharacterInfo | NotFound`), `@agent.output_validator` & `ModelRetry`
- **`5. tool&RunContext.ipynb`** — 스탯을 공유하는 RPG 에이전트
  - `@agent.tool_plain` vs `@agent.tool` 비교
  - `deps_type=Player` & `RunContext[Player]` (`ctx.deps`로 `move`, `heal`, `buy_item` 스탯 공유)
  - `@agent.instructions` 동적 스탯 주입 & 에이전트 1개로 플레이어 2명 분리 실행

---

### 2. [`2.Rag/`](2.Rag/) — 자료의 한계 · DB & SQL · `pgvector` RAG (7~11주 / 20차시)

- **`1.자료가 필요한 이유.ipynb`** *(완료)* — 왜 그냥 물어보거나 파일을 통째로 올리면 안 될까?
  - 웹 검색(`WebSearch`)만 썼을 때의 한계(수식 깨짐, 가짜 문제 지어냄, 비공개 문서 검색 불가)
  - `BinaryContent(..., media_type="application/pdf")`로 시험지(`문제지.pdf`, `답지.pdf`) 직접 첨부 + `@field_validator` 수식 검증
  - 직관 실험 3가지: ① 질문할 때마다 매번 파일을 다시 올려야 하는 불편함, ② 40쪽 통째 업로드 vs 필요한 문제 조각만 전달할 때의 용량·속도 차이, ③ 기출 50개 한꺼번에 업로드 시 용량 초과 에러 체험 *(DB·RAG 용어 스포일러 없이 다음 차시 동기 유발)*
- **2단계 *(예정)* — 데이터베이스(DB) 개념 · Docker(`pgvector`) · `%%sql` 기초**
  - **DB 개념 입문**: 파이썬 변수(프로그램 끄면 증발) · 일반 파일/엑셀 vs **데이터베이스(DB)** 비교, 표(`Table`) · 행(`Row`) · 열(`Column`) 구조, **DBMS(`PostgreSQL`)와 주문어(`SQL`)**의 차이 이해
  - **Docker로 1분 만에 DB 켜기**: [`pgvector/pgvector`](https://hub.docker.com/r/pgvector/pgvector) 공식 이미지를 컨테이너로 실행해 복잡한 설치 없이 PostgreSQL 준비하기
  - **`jupysql`(`%%sql`)로 표를 눈으로 보며 배우는 필수 SQL**: `CREATE TABLE`(표 만들기), `INSERT`(데이터 넣기), `SELECT` · `WHERE`(`ILIKE`) · `ORDER BY` · `LIMIT`(조건 검색), `TRUNCATE`/`DELETE`(초기화 및 재적재 패턴)
- **3단계 *(예정)* — 파이썬 코드와 DB 연결하기 (`psycopg`)**
  - 왜 `%%sql`만으로는 부족할까? (파이썬 함수·반복문·AI 도구 안에서는 파이썬 코드로 DB를 다뤄야 함!)
  - `.env`에서 `DATABASE_URL` 불러오기, `psycopg.connect()` · `cursor()` · `cur.execute()` · `fetchall()` · `commit()` 실습 및 `%s`로 파이썬 변수 안전하게 전달하기
- **4단계 *(예정)* — 텍스트 임베딩 & `pgvector` 벡터 검색**
  - 임베딩 원리와 `GoogleEmbeddingModel("gemini-embedding-2")` (`EmbeddingSettings(dimensions=768)`)
  - `CREATE EXTENSION vector`, `vector(768)` 컬럼, `<=>` 코사인 거리 연산자, `HNSW` 인덱스
  - PDF 텍스트 추출·청킹(Chunking) → `pgvector` 적재 + **SQL `WHERE` 메타데이터 필터 + 벡터 유사도 검색** 결합
- **5단계 *(예정)* — `pgvector` 기반 RAG 챗봇 완성**
  - 비로소 등장하는 **`RAG`(검색 증강 생성)** 개념 정리: `deps_type`으로 DB 연결·임베더 주입 + `@agent.tool`로 `pgvector` 검색 연결
  - 출처를 밝히며 답하고, 문서에 없는 내용은 모른다고 답하는 **환각 방지 RAG 챗봇** 완성

---

### 3. `3.Graph/` — 다단계 워크플로우 제어: Pydantic Graph (12~14주 / 12차시)

- **1단계 — `pydantic_graph` 입문과 시각화**
  - `GraphBuilder`, `@g.step`, `StepContext`, `start_node`, `end_node`
  - 순차 파이프라인 실행(`await graph.run(...)`) & `graph.render()` Mermaid 시각화
- **2단계 — 조건 분기(라우팅)와 공유 상태(`State`)**
  - `state_type` 공유 상태 + `g.decision().branch(g.match(...).to(...))`
  - 질문 의도에 따라 `일반 대화` / `pgvector RAG 검색` / `도구 실행` 노드로 자동 분기
- **3단계 — 검수 루프 & 다단계 RAG 챗봇 완성**
  - 답변 품질·근거 기준 미달 시 재생성하는 **검수 루프**(`max_retries`로 무한 루프 방지) 통합 챗봇

---

### 4. `4.Eval/` — 신뢰성 검증과 자동 채점: 테스트 & Pydantic Evals (15~16주 / 8차시)

- **1단계 — `TestModel` 단위 테스트 & `pydantic_evals` 기초**
  - `TestModel`과 `agent.override()`로 API 호출 없이 로직 빠르게 테스트하기
  - `Case`, `Dataset`, `await dataset.evaluate(...)`, `report.print()` & 결정론적 평가기(`EqualsExpected`, `Contains`, `IsInstance`, `MaxDuration`)
- **2단계 — 커스텀 평가기, `LLMJudge` & 챗봇 품질 개선**
  - 커스텀 `Evaluator` 작성 + `LLMJudge`로 정확성·환각 여부 자동 채점
  - 1차 평가 리포트 분석 → 프롬프트·청킹·그래프 개선 → 2차 재평가 점수 비교

---

## 저장소 폴더 구조

```text
pydantic_ai_textbook_kr/
├── README.md                    # 폴더별 목차 및 실행 가이드
├── CURRICULUM.md                # 전체 커리큘럼 상세 로드맵 (현재 파일)
├── .env.example                 # GEMINI_API_KEY, DATABASE_URL 템플릿
├── .gitignore                   # .ipynb, .md, .pdf, docker-compose.yml 등만 추적
├── 1.pydantic/                  # 1단원 완료 (1.LLM 기초 ~ 5. tool&RunContext)
├── 2.Rag/                       # 2단원 진행 중 (1.자료가 필요한 이유 -> DB/SQL -> pgvector -> RAG)
├── 3.Graph/                     # 3단원 예정 (Pydantic Graph)
└── 4.Eval/                      # 4단원 예정 (TestModel & Pydantic Evals)
```
