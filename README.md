# Pydantic & Pydantic AI 실습 교재 (한국어)

파이썬 기초를 아는 학습자(입문자·학생·개발자 등 누구나)를 위한 **Jupyter Notebook 기반 실습 교재**입니다.
별도의 PPT 없이 각 `.ipynb` 파일 안에 개념 설명, 다이어그램, 실행 예제, 실습 미션이 모두 포함되어 있습니다.

## 현재 공개된 목차 (`1.pydantic/`)

|    순서    | 노트북                                                                       | 핵심 내용                                                                                                                                                                    |
| :---------: | :--------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | [`1.LLM 기초.ipynb`](<1.pydantic/1.LLM%20%EA%B8%B0%EC%B4%88.ipynb>)         | 모듈 불러오기 5가지, 라이브러리 설치, Gemini API (`Provider → Model → Agent`), 멀티턴 대화, 이미지 이해, `WebSearch`, `@tool_plain`                                        |
| **2** | [`2.OOP기초.ipynb`](1.pydantic/2.OOP%EA%B8%B0%EC%B4%88.ipynb)               | 클래스(`class`, `__init__`, `self`), 상속(`super`), 오버라이딩, 다형성, `isinstance`, 추상 클래스(`ABC`), 일반 클래스의 한계                                                 |
| **3** | [`3.pydantic이란?.ipynb`](1.pydantic/3.pydantic%EC%9D%B4%EB%9E%80%3F.ipynb) | `dict` vs `class` vs `BaseModel`, `Field` 범위·길이 제한, `typing`(`Literal`, `List[str]`), `@field_validator` & `@model_validator`(`before`/`after`)                        |
| **4** | [`4.output.ipynb`](1.pydantic/4.output.ipynb)                               | `output_type`, `Field(description=...)`, 4지선다 퀴즈 생성기, `Union` 분기(`CharacterInfo \| NotFound`), `@agent.output_validator` & `ModelRetry`                            |
| **5** | [`5. tool&RunContext.ipynb`](<1.pydantic/5.%20tool&RunContext.ipynb>)       | `@agent.tool_plain` vs `@agent.tool`, `deps_type=Player` & `RunContext`, `@agent.instructions` 동적 스탯 안내, 멀티 플레이어 분리 실험                                       |

> 추후 파트(PostgreSQL `pgvector` RAG, Pydantic Graph, Pydantic Evals)도 순차적으로 추가될 예정입니다.
> 전체 교육과정 로드맵은 [`CURRICULUM.md`](CURRICULUM.md)에서 확인할 수 있습니다.

## 시작하기

### 1. API 키 설정

[Google AI Studio](https://aistudio.google.com/apikey)에서 Gemini API 키를 발급받은 뒤, `1.pydantic/.env` 파일에 아래처럼 저장합니다.

```text
GEMINI_API_KEY=여기에_본인의_GEMINI_API_키를_입력하세요
```

### 2. 노트북 실행

VS Code 또는 JupyterLab에서 `1.pydantic/` 폴더의 노트북을 순서대로 열어 실행하세요. (필요한 라이브러리는 각 노트북 상단의 `%pip install` 셀에서 바로 설치할 수 있습니다.)
