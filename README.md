# Movie Poster GraphRAG (Neo4j + Local LLM)

영화 포스터 데이터셋(`stzhao/movie_posters_100k_controlnet`)을 활용한 GraphRAG 시스템입니다.
Neo4j에 영화 데이터를 구축하고, 자연어 질문이 들어오면 LLM과 Python 로직을 통해 Cypher 쿼리를 생성하여 답변을 찾아줍니다.

## 주요 특징
* **Local LLM 사용**: 외부 API(OpenAI, Gemini 등) 없이 Colab T4 GPU에서 **TinyLlama-1.1B**를 직접 돌립니다.
* **Rule-Based 쿼리 생성**: 작은 모델이 Cypher 문법을 자꾸 틀려서, LLM은 '키워드 추출'만 하고 실제 쿼리 조립은 Python 코드로 안전하게 처리했습니다.
* **멀티모달 대응**: 텍스트 질문뿐만 아니라 "포스터 분위기가 어때?" 같은 시각적 질문도 DB의 캡션(Caption) 데이터를 조회해서 답변합니다.
* **평가 자동화**: `valid.json` 파일을 읽어서 자동으로 답변을 생성하고 결과 파일을 만들어줍니다.

## 개발 환경 & 사용 모델
* **Environment**: Google Colab (T4 GPU 필수)
* **Database**: Neo4j AuraDB (Free Tier)
* **LLM**: `TinyLlama/TinyLlama-1.1B-Chat-v1.0`
* **Tech Stack**: LangChain, Transformers, Gradio, Python

## 실행 방법

### 1. 환경 설정
Colab에서 실행 시 **런타임 유형을 T4 GPU**로 설정해야 합니다.

### 2. Neo4j 연결 정보 입력
코드 상단에 본인의 Neo4j URI와 비밀번호를 입력해야 합니다.
```python
NEO4J_URI = "neo4j+s://..."
NEO4J_USERNAME = "neo4j"
NEO4J_PASSWORD = "..."

3. 데이터 적재
최초 실행 시 ingest_smart_data() 함수가 돕니다.

전체 데이터를 다 넣으면 너무 오래 걸려서, 질문에 나오는 영화들을 우선적으로 찾아서 넣고 나머지를 채우는 방식으로 최적화했습니다.

# 코드를 실행하면 자동으로 valid.json을 읽어 평가를 수행합니다.
run_batch_evaluation()

### 폴더 구조
├── data/
│   └── valid.json       # 평가용 입력 파일
├── release/
│   └── 20231234.test.json  # (제출용) 생성된 결과 파일
├── main.ipynb           # 메인 소스 코드
└── README.md




NEO4J_URI = "neo4j+s://..."
NEO4J_USERNAME = "neo4j"
NEO4J_PASSWORD = "..."
