# Pydantic & Pydantic AI 실습 교재 (한국어)

파이썬 기초를 아는 학습자(입문자·학생·개발자 등 누구나)를 위한 **Jupyter Notebook 기반 실습 교재**입니다.
별도의 PPT 없이 각 `.ipynb` 파일 안에 개념 설명, 다이어그램, 실행 예제, 실습 미션이 모두 포함되어 있습니다.

전체 교육과정 로드맵은 [`CURRICULUM.md`](CURRICULUM.md)에서 확인할 수 있습니다.

---

## 목차 (폴더별 구성)

### 1. [`1.pydantic/`](1.pydantic/) — LLM 기초 · OOP · Pydantic · Pydantic AI 핵심

| 순서 | 노트북 | 핵심 내용 |
| :---: | :--- | :--- |
| **1** | [`1.LLM 기초.ipynb`](1.pydantic/1.LLM%20%EA%B8%B0%EC%B4%88.ipynb) | 모듈 불러오기 5가지, 라이브러리 설치, Gemini API (`Provider → Model → Agent`), 멀티턴 대화, 이미지 이해, `WebSearch`, `@tool_plain` |
| **2** | [`2.OOP기초.ipynb`](1.pydantic/2.OOP%EA%B8%B0%EC%B4%88.ipynb) | 클래스(`class`, `__init__`, `self`), 상속(`super`), 오버라이딩, 다형성, `isinstance`, 추상 클래스(`ABC`), 일반 클래스의 한계 |
| **3** | [`3.pydantic이란?.ipynb`](1.pydantic/3.pydantic%EC%9D%B4%EB%9E%80%3F.ipynb) | `dict` vs `class` vs `BaseModel`, `Field` 범위·길이 제한, `typing`(`Literal`, `List[str]`), `@field_validator` & `@model_validator`(`before`/`after`) |
| **4** | [`4.output.ipynb`](1.pydantic/4.output.ipynb) | `output_type`, `Field(description=...)`, 4지선다 퀴즈 생성기, `Union` 분기(`CharacterInfo \| NotFound`), `@agent.output_validator` & `ModelRetry` |
| **5** | [`5. tool&RunContext.ipynb`](1.pydantic/5.%20tool%26RunContext.ipynb) | `@agent.tool_plain` vs `@agent.tool`, `deps_type=Player` & `RunContext`, `@agent.instructions` 동적 스탯 안내, 멀티 플레이어 분리 실험 |

### 2. [`2.Rag/`](2.Rag/) — 문서 활용 · 데이터베이스(DB) & SQL · `pgvector` RAG

| 순서 | 노트북 | 핵심 내용 |
| :---: | :--- | :--- |
| **1** | [`1.자료가 필요한 이유.ipynb`](2.Rag/1.%EC%9E%90%EB%A3%8C%EA%B0%80%20%ED%95%84%EC%9A%94%ED%95%9C%20%EC%9D%B4%EC%9C%A0.ipynb) | 웹 검색(`WebSearch`)만의 한계, `BinaryContent`로 시험지 PDF 직접 첨부(`@field_validator` 수식 검증), 매번 재업로드하는 불편함·속도·용량 한계 체감 |
| **2** | *(제작 예정)* DB · Docker(`pgvector`) & `%%sql` 기초 | 파이썬 변수·엑셀 vs DB 개념(`Table`·`Row`·`Column`), Docker로 `pgvector/pgvector` 실행, `%%sql`로 표를 직접 보며 배우는 필수 SQL |
| **3** | *(제작 예정)* 파이썬과 DB 연결 (`psycopg`) | 파이썬 함수 안에서 DB를 다루는 법 (`psycopg.connect`, `cursor`, `execute`, `fetchall`, `%s` 변수 전달) |
| **4** | *(제작 예정)* 임베딩과 `pgvector` 검색 | `gemini-embedding-2` 임베딩, `vector(768)` 컬럼, `<=>` 코사인 거리 검색, PDF 청킹 및 메타데이터 필터 결합 |
| **5** | *(제작 예정)* `pgvector` RAG 챗봇 완성 | `deps_type` + `@agent.tool`로 DB에서 필요한 조각만 꺼내 답하는 환각 방지 RAG 챗봇 |

### 3. `3.Graph/` *(예정)* — 다단계 워크플로우 제어 (`pydantic-graph`)

- `GraphBuilder`, `@g.step`, Mermaid 시각화, 질문 의도별 조건 분기(라우팅), 답변 품질 검수 루프

### 4. `4.Eval/` *(예정)* — 테스트 & 자동 채점 (`pydantic-evals`)

- `TestModel` 단위 테스트, `Dataset` & `Case`, 결정론적 평가기, `LLMJudge` 자동 채점 및 개선 비교

---

## 시작하기

### 1. API 키 설정

[Google AI Studio](https://aistudio.google.com/apikey)에서 Gemini API 키를 발급받은 뒤, 프로젝트 루트 또는 실습할 폴더(`1.pydantic/.env`, `2.Rag/.env` 등)에 `.env` 파일을 만들고 아래처럼 저장합니다. ([`.env.example`](.env.example) 참고)

```text
GEMINI_API_KEY=여기에_본인의_GEMINI_API_키를_입력하세요
```

### 2. 노트북 실행

VS Code 또는 JupyterLab에서 각 단원 폴더(`1.pydantic/`, `2.Rag/` 등)의 노트북을 순서대로 열어 실행하세요. 필요한 라이브러리는 각 노트북 상단의 `%pip install` 셀에서 바로 설치할 수 있습니다.
