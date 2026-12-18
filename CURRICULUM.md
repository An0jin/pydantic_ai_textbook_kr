# [교재 목차 & 커리큘럼] Pydantic · Pydantic AI · SQLite(`sqlite-vec`) RAG · Graph · Evals

> **문제 중심(PBL) 순서로 배우는 실전 AI 챗봇 개발 (Jupyter Notebook 기반)**

- **대상**: 파이썬 기초 문법 수강 완료자 (학생·입문자·실무자 누구나 활용 가능한 범용 교재)
- **분량**: 한 학기 정규 교과 — **16주 / 총 64차시** (주 4차시 기준, 1차시 = 50분)
- **실습 환경**: **Jupyter Notebook** (VS Code Jupyter 또는 JupyterLab) + Python 3.10+ + **SQLite (`sqlite-vec` 확장)** + **DbGate**
  - 별도 DB 서버 설치 없이 파이썬 내장 `sqlite3`로 로컬 파일 DB(`./study.db`) 실행
- **사용 모델**: Google Gemini API (**`gemini-3.1-flash-lite`**, 임베딩 **`gemini-embedding-001` / `gemini-embedding-2`**)
- **수업 목표**: AI 에이전트(`pydantic-ai`), 데이터 검증(`pydantic`), 문서 검색(`SQLite + sqlite-vec`), 워크플로우(`pydantic-graph`), 자동 평가(`pydantic-evals`)를 단계별 실습으로 익혀 **정확하고 검증된 AI 챗봇**을 구현한다.

---

## 설계 원칙

1. **문제 제기 → 해결 도구 → 합체 (PBL 흐름)**:
   - `1.Pydantic/`: 먼저 AI(`1.LLM 기초.ipynb`)를 써보며 *"답변이 문자열이라 코드로 못 쓰네!"*를 체감한 뒤 → `OOP`와 `Pydantic`을 배우고 → `4.output.ipynb`에서 합체합니다.
   - `2.Rag/`: 먼저 `DB`·`RAG` 용어 스포일러 없이 **웹 검색과 PDF 통째 업로드의 불편함·한계**(`1.자료가 필요한 이유.ipynb`)를 직접 체감한 뒤 → **DB 개념 & SQLite(`study.db`) & DbGate** → **SQL 기초** → **파이썬 내장 `sqlite3` 연동** → **SQL 심화(`sqlite-vec`)** → **워드 임베딩** → **PDF 읽기(`pymupdf`)** → **정규표현식(`re`)** 을 하나씩 익히고 마지막에 **기출문제 RAG 챗봇**으로 합체합니다.
2. **독립 실행 가능한 셀 & 3단계 조립 통일**: 모든 코드 셀은 필요한 `import`와 `Provider → Model → Agent / Embedder` 조립을 포함해 어느 셀만 따로 실행해도 바로 동작합니다.
3. **목적 중심 SQL & 직관 도구 (`DbGate`)**: 복잡한 `VIEW`·`DCL`·`JOIN` 대신 `DDL`과 `DML` 핵심만 무료 GUI 클라이언트 **`DbGate`** 에서 눈으로 표를 보며 익히고, 파이썬에서는 내장 **`sqlite3`** + 바인드 변수(`?`)로 그대로 연결합니다.
4. **불필요한 전문 용어 최소화**: 입문 단계에서 부담스러운 전문 용어나 웹 백엔드 지식 등은 과감히 덜어내고 직관적인 일상·게임·동화·시험지 예제로 설명합니다.

---

## 전체 목차 (폴더 기준 로드맵)

| 폴더 (대단원)                                             |  주차  |   차시   | 핵심 주제                                                                                                                                                                     | 노트북 구성 (`.ipynb`)                                        |
| :-------------------------------------------------------- | :-----: | :-------: | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------- |
| **[`1.Pydantic/`](1.Pydantic/)**                   |  1~6주  | 1~24차시 | 모듈 5가지, LLM 기초, OOP, `BaseModel`·`Field`·`Validator`, `output_type`, `tool` & `RunContext`                                                                | `1.LLM 기초` ~ `5.Tool&RunContext` (5편 완료)               |
| **[`2.Rag/`](2.Rag/)**                             | 7~11주 | 25~44차시 | 자료의 한계 → DB·SQLite(`DbGate`) → SQL 기초 → `sqlite3` 연동 → `sqlite-vec` 심화 → 워드 임베딩 → `pymupdf` PDF 읽기 → 정규표현식(`re`) → RAG 챗봇 | `1.자료가 필요한 이유` ~ `9.RAG` (9편 완료)                 |
| **[`3.LLM 심화/`](<3.LLM%20%EC%8B%AC%ED%99%94/>)** | 12~16주 | 45~64차시 | `pydantic-graph` 워크플로우 · `pydantic-evals` 자동 채점 · `Graph&Eval` 융합 *(필수)* + 선택 과정(LLM 서버 · 로봇 조작 · 애플리케이션 만들기)                     | `1.Graph` ~ `3.Graph&Eval` *(필수, 3편 완료)* + 선택 과정 |

---

## 폴더별 상세 목차

### 1. [`1.Pydantic/`](1.Pydantic/) — LLM · OOP · Pydantic · Pydantic AI 핵심 (1~6주 / 24차시)

- **`1.LLM 기초/1.LLM 기초.ipynb`** *(완료)* — 모듈, 라이브러리 & 첫 번째 AI 에이전트
  - 모듈 불러오기 5가지(`import`, `import as`, `from import`, `from import as`, `from import *` + 이름 충돌 주의)
  - 표준 vs 외부 라이브러리(`%pip install`), `.env` API 키 관리(`python-dotenv`), 동기 vs 비동기(`async def`, `await`)
  - `Provider → Model → Agent` (`gemini-3.1-flash-lite`), 지원 모델명 조회(`GoogleModelName`), 멀티턴 대화(`message_history`), 이미지 이해(`BinaryContent`), `WebSearch`, `@agent.tool_plain` 미니 게임 조작, 문자열 출력의 한계 체험
- **`2.OOP기초/2.OOP기초.ipynb`** *(완료)* — 클래스, 상속 & 일반 클래스의 한계
  - `class`, `__init__`, `self`, 메서드 기본 (`Human`)
  - 상속(`super()`), 메서드 오버라이딩 (`Teacher`, `Developer`, `Student`)
  - 다형성(`for`), `isinstance()`, 추상 클래스(`ABC`, `@abstractmethod`), 종합 실습(`SchoolManager`) 및 일반 클래스의 타입 검증 한계 체험
- **`3.Pydantic이란/3.Pydantic이란.ipynb`** *(완료)* — 4단계 데이터 검문소
  - 1단계: `dict` vs 일반 `class` vs `Pydantic BaseModel`
  - 2단계: `Field` 길이·범위 제한(`min_length`, `max_length`, `ge`, `le`, `gt`, `lt`)
  - 3단계: `typing` (`Literal`, `List[str]`)으로 정해진 보기와 리스트 내부 타입 제한
  - 4단계: `@field_validator` & `@model_validator` (`mode="before"` 자동 보정 / `mode="after"` 복합 검사)
- **`4.output/4.output.ipynb`** *(완료)* — 구조화된 출력(`output_type`) 합체!
  - 일반 `str` 출력의 함정(`"강남순은 남자다"` 버그) → `output_type=Human` 해결
  - `Field(description=...)`이 AI 양식지(`model_json_schema()`)로 전달되는 원리
  - `list[str]` + `Field` 범위로 4지선다 퀴즈 생성기, `Union` 분기(`CharacterInfo | NotFound`), `@agent.output_validator` & `ModelRetry`
- **`5.Tool&RunContext/5.Tool&RunContext.ipynb`** *(완료)* — 스탯을 공유하는 RPG 에이전트
  - `@agent.tool_plain` vs `@agent.tool` 비교
  - `deps_type=Player` & `RunContext[Player]` (`ctx.deps`로 `move`, `heal`, `buy_item` 스탯 공유)
  - `@agent.instructions` 동적 스탯 주입 & 에이전트 1개로 플레이어 2명 분리 실행

---

### 2. [`2.Rag/`](2.Rag/) — DB · SQL · `sqlite-vec` · 임베딩 · PDF 읽기 · RAG (7~11주 / 20차시)

- **`1.자료가 필요한 이유/1.자료가 필요한 이유.ipynb`** *(완료)* — 왜 그냥 물어보거나 파일을 통째로 올리면 안 될까?
  - 웹 검색(`WebSearch`)만 썼을 때의 한계(수식 깨짐, 가짜 문제 지어냄, 비공개 문서 검색 불가)
  - `BinaryContent(..., media_type="application/pdf")`로 시험지 직접 첨부 + `@field_validator` 수식 검증 *(저작권 보호를 위해 수능 PDF는 저장소 제외, 공식 사이트 안내)*
  - 직관 실험 3가지: ① 질문할 때마다 매번 파일을 다시 올려야 하는 불편함, ② 40쪽 통째 업로드 vs 필요한 문제 조각만 전달할 때의 용량·속도 차이, ③ 기출 50개 한꺼번에 업로드 시 용량 초과 에러 체험
- **`2.DbGate 설치/2.DbGate 설치.ipynb`** *(완료)* — DB·SQL 개념 · `SQLite` & `DbGate` 설치
  - **DB·SQL 개념 입문**: 파이썬 변수·엑셀 vs DB 비교, `Table` · `Column` · `Row`, `DB` vs `DBMS(SQLite)` vs `SQL`
  - **서버형 DB vs 파일형 DB**: 별도 DB 서버 없이 파일 1개(`study.db`)로 바로 시작하는 이유
  - **`DbGate` 설치 및 연결**: `touch study.db`로 빈 DB 파일 생성 후 무료 GUI 클라이언트 **`DbGate`** 설치 및 SQLite 파일 열기
- **`3.SQL 기초/3.SQL 기초.ipynb`** *(완료)* — `DbGate`에서 배우는 SQLite `DDL`과 `DML`
  - `DDL`: 파이썬 `BaseModel`과 1:1 비교로 배우는 `CREATE TABLE`(`INTEGER PRIMARY KEY AUTOINCREMENT`, `INTEGER`, `REAL`, `TEXT`, `BLOB`, `NOT NULL`, `DEFAULT`), `DROP TABLE`
  - `DML`: `INSERT INTO`, `SELECT` · `WHERE`(`=`, `LIKE`) · `ORDER BY` · `LIMIT`, `UPDATE` · `DELETE` (`WHERE` 누락 대참사 주의)
- **`4.파이썬 SQL연동/4.파이썬 SQL연동.ipynb`** *(완료)* — 파이썬 내장 `sqlite3` 연결 & SQL Injection 방어
  - `connect`, `cursor`, `commit`, `fetchall()`, `fetchone()` 및 `for` 반복문 일괄 저장
  - f-string SQL 조합의 위험성(**SQL Injection** `SELECT`·`DELETE` 해킹 체험) → **`?` 바인드 변수(튜플 전달)** 로 안전하게 방어하기
- **`5.SQL 심화/5.SQL 심화.ipynb`** *(완료)* — `sqlite-vec` 익스텐션 · 거리 함수 3총사 & 파이썬 연동
  - `LIKE` 글자 검색의 한계 → `sqlite_vec.load(conn)` 확장팩 장착 및 `BLOB` (`serialize_float32`) 벡터 저장
  - 2칸 미니 좌표 테이블(`foods`, 2D 평면 그래프 시각화)로 거리 함수 3총사 **`vec_distance_L2`**(직선 거리) · **`vec_distance_cosine`**(코사인 각도 거리) · **`vec_distance_L1`**(격자 거리) 비교, 코사인 거리를 AI 검색에서 1순위로 쓰는 이유, `WHERE` 필터 결합
  - 종합 실습 미션(`math_vectors`)으로 비슷한 성향의 수학 복습 문제 추천받기
- **`6.워드 임베딩/6.워드 임베딩.ipynb`** *(완료)* — 글자를 숫자 좌표(벡터)로 자동 변환하기
  - `GoogleProvider → GoogleEmbeddingModel → Embedder` 3단계 조립, 기본 `3072`차원 확인 및 `EmbeddingSettings(dimensions=768)` 조절
  - 지원 임베딩 모델명 조회(`GoogleEmbeddingModelName`), `embed_documents()` vs `embed_query()` 의미 유사도 검색 체험
- **`7.PDF읽기/7.PDF읽기.ipynb`** *(완료)* — `pymupdf`로 실제 PDF 문서 텍스트 추출하기
  - 퍼블릭 도메인 샘플(`별 헤는 밤.pdf`, `백설공주.pdf`)로 1페이지 / 여러 페이지(`for`, `"\n".join`) 읽기
  - 그림·스캔 PDF의 한계와 `page.get_pixmap().tobytes("png")` PNG 변환 미리보기
- **`8.정규표현식/8.정규표현식.ipynb`** *(완료)* — PDF 텍스트를 문제별로 자르는 `re` 핵심 패턴
  - 필수 기호 11개(`\d`, `\s`, `+`, `{x}`, `{x,y}`, `.`, `\.`, `^`, `$`, `|`, `[a-z]` + `(?m)`, `(...)`, raw string `r"..."`)
  - 핵심 함수 3개: `re.findall()`(괄호 없음 vs `(...)` 캡처 그룹 비교), `re.sub()`(줄바꿈·공백 정리), `re.split()`(줄 시작 문제번호 기준 분리)
  - 미니 시험지 분리 실습, 전화번호·이메일 추출 미션 & AI에게 정규표현식 잘 시키는 프롬프트 팁
- **`9.RAG/9.RAG.ipynb`** *(완료)* — 수능 영어영역 기출문제 RAG 챗봇 완성
  - `pymupdf.get_text()` + `re`로 `영어영역_문제지.pdf` · `영어영역_정답표.pdf` 홀수형 45문항 추출 → `gemini-embedding-001`(768차원) 임베딩 → SQLite `sqlite-vec`(`serialize_float32`)로 `study.db`(`english_exam`) 적재 *(저작권 보호를 위해 기출 PDF는 `.gitignore` 제외)*
  - `RagDeps(BaseModel)` 의존성 주입 + `ExamAnswer(BaseModel)` `output_type` 구조화 + `@rag_agent.tool` (`search_exam` `vec_distance_cosine` 벡터 검색) 연결 → 한 셀=한 역할로 정리된 수능 영어 튜터 완성

---

### 3. [`3.LLM 심화/`](<3.LLM%20%EC%8B%AC%ED%99%94/>) — 워크플로우(`pydantic-graph`) · 자동 채점(`pydantic-evals`) & 실전 응용 (12~16주 / 20차시)

- **`1.Graph/1.Graph.ipynb`** *(필수 · 완료)* — `pydantic-graph` 기초부터 AI 자가 검수 루프까지
  - 그래프 기초(`GraphBuilder`, `@g.step`, `g.edge_from().to()`, `start_node`, `end_node`, `graph.render()` Mermaid 출력)
  - 입출력이 있는 그래프(`input_type`, `output_type`, `ctx.inputs`) & `StepContext[State, Deps, Inputs]` (`state_type` vs `deps_type` 비교)
  - 조건 분기(`g.decision()`, `g.match(..., matches=...)`), 반복 루프(라면 끓이기 2중 루프), Gemini AI 자가 검수 루프(최대 3회 재작성) 및 합격/불합격 미니 미션
- **`2.Eval/2.Eval.ipynb`** *(필수 · 완료)* — `pydantic-evals`로 AI 답변 자동 시험 및 채점하기
  - `Case` · `Dataset` 시험지 구성, `await dataset.evaluate()` · `report.print()` · `report.averages().assertions` 정답률 추출
  - 내장 채점관 핵심 2종(`EqualsExpected`, `Contains`), 커스텀 `Evaluator[입력, 출력]` 상속, `LLMJudge` AI 채점관 실전 및 금지어 검사 미니 미션
- **`3.Graph&Eval/3.Graph&Eval.ipynb`** *(필수 · 완료)* — `Graph` + `Eval` 융합으로 검수 루프 단순화
  - `reviewer` LLM을 제거하고 `review` 노드 안에서 `pydantic-evals` 커스텀 채점관(`NotTooLong`, `IsPolite` · `report.averages().assertions`)으로 0원·초고속 자가 검수 루프 완성



## 저장소 폴더 구조

```text
pydantic_ai_textbook_kr/
├── README.md                    # 폴더별 목차 및 실행 가이드
├── CURRICULUM.md                # 전체 커리큘럼 상세 로드맵 (현재 파일)
├── .env.example                 # GEMINI_API_KEY 템플릿
├── .gitignore                   # .ipynb, .md, 공개 .pdf 등만 추적 (기출 PDF·.db 제외)
├── 1.Pydantic/                  # 1단원 완료 (1.LLM 기초 ~ 5.Tool&RunContext)
├── 2.Rag/                       # 2단원 완료 (1.자료가 필요한 이유 ~ 9.RAG)
└── 3.LLM 심화/                  # 3단원 (1.Graph ~ 3.Graph&Eval 필수 완료 + 서버·로봇·앱 선택 과정)
```
