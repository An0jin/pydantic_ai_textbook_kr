# Pydantic & Pydantic AI 실습 교재 (한국어)

파이썬 기초를 아는 학습자(입문자·학생·개발자 등 누구나)를 위한 **Jupyter Notebook 기반 실습 교재**입니다.
별도의 PPT 없이 각 `.ipynb` 파일 안에 개념 설명, 다이어그램, 실행 예제, 실습 미션이 모두 포함되어 있습니다.

전체 교육과정 로드맵은 [`CURRICULUM.md`](CURRICULUM.md)에서 확인할 수 있습니다.

---

## 목차 (폴더별 구성)

### 1. [`1.Pydantic/`](1.Pydantic/) — LLM 기초 · OOP · Pydantic · Pydantic AI 핵심

|    순서    | 노트북                                                                                          | 핵심 내용                                                                                                                                                                    |
| :---------: | :---------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | [`1.LLM 기초.ipynb`](<1.Pydantic/1.LLM%20%EA%B8%B0%EC%B4%88/1.LLM%20%EA%B8%B0%EC%B4%88.ipynb>) | 모듈 불러오기 5가지, 라이브러리 설치, 동기 vs 비동기(`async`/`await`), Gemini API (`Provider → Model → Agent`), 지원 모델명 확인, 멀티턴 대화, 이미지 이해, `WebSearch`, `@tool_plain` |
| **2** | [`2.OOP기초.ipynb`](1.Pydantic/2.OOP%EA%B8%B0%EC%B4%88/2.OOP%EA%B8%B0%EC%B4%88.ipynb)                                  | 클래스(`class`, `__init__`, `self`), 상속(`super`), 오버라이딩, 다형성, `isinstance`, 추상 클래스(`ABC`), 일반 클래스의 한계                                     |
| **3** | [`3.Pydantic이란.ipynb`](1.Pydantic/3.Pydantic%EC%9D%B4%EB%9E%80/3.Pydantic%EC%9D%B4%EB%9E%80.ipynb)                    | `dict` vs `class` vs `BaseModel`, `Field` 범위·길이 제한, `typing`(`Literal`, `List[str]`), `@field_validator` & `@model_validator`(`before`/`after`) |
| **4** | [`4.output.ipynb`](1.Pydantic/4.output/4.output.ipynb)                                                  | `output_type`, `Field(description=...)`, 4지선다 퀴즈 생성기, `Union` 분기(`CharacterInfo \| NotFound`), `@agent.output_validator` & `ModelRetry`                 |
| **5** | [`5.Tool&RunContext.ipynb`](1.Pydantic/5.Tool%26RunContext/5.Tool%26RunContext.ipynb)                        | `@agent.tool_plain` vs `@agent.tool`, `deps_type=Player` & `RunContext`, `@agent.instructions` 동적 스탯 안내, 멀티 플레이어 분리 실험                             |

### 2. [`2.Rag/`](2.Rag/) — DB · SQL · `pgvector` · 임베딩 · PDF 읽기 · RAG

|    순서    | 노트북                                                                                                                                                                                                           | 핵심 내용                                                                                                                                                                        |
| :---------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | [`1.자료가 필요한 이유.ipynb`](<2.Rag/1.%EC%9E%90%EB%A3%8C%EA%B0%80%20%ED%95%84%EC%9A%94%ED%95%9C%20%EC%9D%B4%EC%9C%A0/1.%EC%9E%90%EB%A3%8C%EA%B0%80%20%ED%95%84%EC%9A%94%ED%95%9C%20%EC%9D%B4%EC%9C%A0.ipynb>) | 웹 검색(`WebSearch`)만의 한계, `BinaryContent`로 시험지 PDF 직접 첨부(`@field_validator` 수식 검증), 매번 재업로드하는 불편함·속도·용량 한계 체감                        |
| **2** | [`2.도커 설치 및 SQL설치.ipynb`](<2.Rag/2.%EB%8F%84%EC%BB%A4%20%EC%84%A4%EC%B9%98%20%EB%B0%8F%20SQL%EC%84%A4%EC%B9%98/2.%EB%8F%84%EC%BB%A4%20%EC%84%A4%EC%B9%98%20%EB%B0%8F%20SQL%EC%84%A4%EC%B9%98.ipynb>)     | DB 개념(`Table`·`Row`·`Column`), 서버 이론(`Server`·`Client`·`localhost`·`Port 5432`), Docker(`pgvector/pgvector`) 실행, `DbGate` 클라이언트 접속         |
| **3** | [`3.SQL 기초.ipynb`](<2.Rag/3.SQL%20%EA%B8%B0%EC%B4%88/3.SQL%20%EA%B8%B0%EC%B4%88.ipynb>)                                                                                                                                                  | `DbGate`에서 배우는 `DDL`(`CREATE TABLE`, `TRUNCATE`, `DROP`) & `DML`(`INSERT`, `SELECT`, `WHERE`, `ILIKE`, `ORDER BY`, `LIMIT`, `UPDATE`, `DELETE`) |
| **4** | [`4.파이썬 SQL연동.ipynb`](<2.Rag/4.%ED%8C%8C%EC%9D%B4%EC%8D%AC%20SQL%EC%97%B0%EB%8F%99/4.%ED%8C%8C%EC%9D%B4%EC%8D%AC%20SQL%EC%97%B0%EB%8F%99.ipynb>)                                                                                                                 | 파이썬 `psycopg` 연결(`connect`, `cursor`, `commit`, `fetchall`, `fetchone`), SQL Injection 해킹 체험 & `%s` 바인드 변수 방어                                      |
| **5** | [`5.SQL 심화.ipynb`](<2.Rag/5.SQL%20%EC%8B%AC%ED%99%94/5.SQL%20%EC%8B%AC%ED%99%94.ipynb>)                                                                                                                                                  | `CREATE EXTENSION vector`, `vector(2)` 2차원 좌표 & 그래프 시각화, 거리 연산자 4총사(`<->` · `<=>` · `<#>` · `<+>`) 비교, `WHERE` 필터, 파이썬 `psycopg` + `pgvector`(`register_vector` · `Vector`) 연동 |
| **6** | [`6.워드 임베딩.ipynb`](<2.Rag/6.%EC%9B%8C%EB%93%9C%20%EC%9E%84%EB%B2%A0%EB%94%A9/6.%EC%9B%8C%EB%93%9C%20%EC%9E%84%EB%B2%A0%EB%94%A9.ipynb>)                                                                                                                       | `GoogleProvider → GoogleEmbeddingModel → Embedder`, 벡터 길이(`3072` → `EmbeddingSettings(dimensions=768)`), 지원 모델명 조회, `embed_documents` vs `embed_query`   |
| **7** | [`7.PDF읽기.ipynb`](2.Rag/7.PDF%EC%9D%BD%EA%B8%B0/7.PDF%EC%9D%BD%EA%B8%B0.ipynb)                                                                                                                                | `pymupdf.get_text()`로 한 페이지(`별 헤는 밤.pdf`) · 여러 페이지(`백설공주.pdf`) 텍스트 추출, `get_pixmap()`으로 PNG 이미지 변환                                        |
| **8** | [`8.정규표현식.ipynb`](2.Rag/8.%EC%A0%95%EA%B7%9C%ED%91%9C%ED%98%84%EC%8B%9D/8.%EC%A0%95%EA%B7%9C%ED%91%9C%ED%98%84%EC%8B%9D.ipynb)                                                                                                                            | 파이썬 `re` 필수 기호 11개(`\d`, `\s`, `+`, `{x}`, `{x,y}`, `.`, `\.`, `^`, `$`, `\|`, `[a-z]`), `(...)` 캡처 그룹, `re.findall()` · `re.sub()` · `re.split()`, AI 활용 팁    |
| **9** | [`9.RAG.ipynb`](2.Rag/9.RAG/9.RAG.ipynb)                                                                                                                                                                        | 수능 영어영역 홀수형 45문항 `pymupdf`+`re` 파싱 → `pgvector`(`Vector`) `english_exam` 적재 → `RagDeps(BaseModel)` · `ExamAnswer(output_type)` · `@rag_agent.tool` RAG 챗봇 완성 |

### 3. [`3.LLM 심화/`](<3.LLM%20%EC%8B%AC%ED%99%94/>) — 워크플로우(`pydantic-graph`) · 자동 채점(`pydantic-evals`) & 실전 응용

|    순서    | 노트북 / 트랙                                                                                          | 핵심 내용                                                                                                                                      |
| :---------: | :----------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| **1 (필수)** | [`1.Graph.ipynb`](<3.LLM%20%EC%8B%AC%ED%99%94/1.Graph/1.Graph.ipynb>) | `GraphBuilder`, `@g.step`, `graph.render()`, `input_type`/`output_type`, `state_type` vs `deps_type`, `g.decision()` 조건 분기, 라면 끓이기 루프, AI 자가 검수 루프 |
| **2 (필수)** | [`2.Eval.ipynb`](<3.LLM%20%EC%8B%AC%ED%99%94/2.Eval/2.Eval.ipynb>) | `Case` · `Dataset` 시험지 구성, `await dataset.evaluate()` · `report.print()` · `report.averages().assertions`, 내장 채점관(`EqualsExpected` · `Contains`), 커스텀 `Evaluator`, `LLMJudge` 자동 채점 |
| **3 (필수)** | [`3.Graph&Eval.ipynb`](<3.LLM%20%EC%8B%AC%ED%99%94/3.Graph%26Eval/3.Graph%26Eval.ipynb>) | `Graph` + `Eval` 융합 — `reviewer` LLM 없이 `Eval` 커스텀 채점관(`NotTooLong`, `IsPolite`)으로 `review` 노드를 0원·초고속 검수 루프로 단순화 |
| **선택 과정** | *(향후 확장)* LLM 서버 · 로봇 조작 · 애플리케이션 만들기 | 학습자 관심 분야에 따라 **LLM 서버 만들기**, **LLM 로봇 조작하기**, **LLM 애플리케이션 만들기** 중 선택하여 실전 응용 |

---

## 시작하기

### 1. API 키 설정

[Google AI Studio](https://aistudio.google.com/apikey)에서 Gemini API 키를 발급받은 뒤, 프로젝트 루트 또는 실습할 폴더(`1.Pydantic/.env`, `2.Rag/.env` 등)에 `.env` 파일을 만들고 아래처럼 저장합니다. ([`.env.example`](.env.example) 참고)

```text
GEMINI_API_KEY=여기에_본인의_GEMINI_API_키를_입력하세요
```

### 2. 노트북 실행

VS Code 또는 JupyterLab에서 각 단원 폴더(`1.Pydantic/`, `2.Rag/` 등)의 노트북을 순서대로 열어 실행하세요. 필요한 라이브러리는 각 노트북 상단의 `%pip install` 셀에서 바로 설치할 수 있습니다.
