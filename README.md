# 🌐 LangChain ReAct - 다국어 RAG 시스템

## 📋 프로젝트 개요

LangChain과 ReAct 패턴을 활용한 지능형 다국어 RAG(Retrieval-Augmented Generation) 시스템입니다. 사용자의 언어를 자동으로 감지하고, 번역 및 라우팅을 통해 한국어 문서 기반으로 다국어 질의응답을 지원합니다.

## 🚀 주요 기능

### 1. 다국어 지원
- **언어 감지**: `langdetect` 라이브러리를 사용한 자동 언어 감지
- **지원 언어**: 한국어, 영어, 중국어, 일본어
- **번역 시스템**: DeepL API를 활용한 고품질 번역

### 2. 지능형 RAG 시스템
- **벡터 저장소**: Chroma DB를 사용한 문서 임베딩 저장
- **임베딩 모델**: OpenAI text-embedding-3-small 모델
- **문서 분할**: TikToken 기반 지능형 텍스트 분할 (청크 크기: 300, 중첩: 50)

### 3. ReAct 에이전트
- **LangChain AgentExecutor**: 추론과 행동을 결합한 에이전트 패턴
- **도구 통합**: RAG 체인을 도구로 활용
- **대화형 추론**: 단계별 사고 과정 출력

### 4. 성능 모니터링
- **LangFuse 통합**: 실시간 성능 추적 및 분석
- **콜백 핸들러**: 모든 LLM 호출 및 체인 실행 로깅

## 🛠 기술 스택

### Core Framework
- **LangChain**: 언어 모델 애플리케이션 개발 프레임워크
- **OpenAI GPT-4**: 주요 언어 모델 (gpt-4.1-mini)

### 벡터 데이터베이스
- **Chroma DB**: 벡터 저장 및 유사도 검색
- **OpenAI Embeddings**: text-embedding-3-small 모델

### 번역 & 언어 감지
- **DeepL API**: 고품질 다국어 번역
- **langdetect**: Python 기반 언어 감지 라이브러리

### 개발 환경
- **Python 3.11+**
- **Jupyter Notebook**: 프로토타이핑 및 실험
- **PyCharm**: 통합 개발 환경

## 📊 시스템 아키텍처

```
사용자 질의 (다국어)
    ↓
언어 감지 (langdetect)
    ↓
번역 처리 (DeepL) → 한국어 변환
    ↓
벡터 검색 (Chroma DB)
    ↓
RAG 체인 실행 (LangChain)
    ↓
응답 생성 (OpenAI GPT-4)
    ↓
역번역 (원래 언어로 변환)
    ↓
최종 응답 반환
```

## 🔧 설치 및 설정

### 1. 프로젝트 클론
```bash
git clone https://github.com/yujunglove/LangChain_ReAct.git
cd LangChain_ReAct
```

### 2. 가상환경 설정
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
```

### 3. 의존성 설치
```bash
pip install langchain langchain-openai langchain-community
pip install chromadb langdetect deepl
pip install langfuse python-dotenv
pip install jupyter ipykernel
```

### 4. 환경변수 설정
`.env` 파일 생성:
```env
OPENAI_API_KEY=your_openai_api_key
DEEPL_API_KEY=your_deepl_api_key
LANGFUSE_SECRET_KEY=your_langfuse_secret_key
LANGFUSE_PUBLIC_KEY=your_langfuse_public_key
LANGFUSE_HOST=your_langfuse_host
```

## 📖 사용법

### 1. 문서 로드 및 벡터 저장소 구축
```python
from langchain_community.document_loaders import TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_community.vectorstores import Chroma

# 한국어 문서 로드
korean_data = load_text_files(['data/tesla_KR.md'])

# 문서 분할
text_splitter = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
    chunk_size=300,
    chunk_overlap=50
)
korean_docs = text_splitter.split_documents(korean_data)

# 벡터 저장소 생성
vectorstore = Chroma.from_documents(
    documents=korean_docs,
    embedding=embeddings,
    persist_directory="./chroma_db"
)
```

### 2. 다국어 RAG 체인 실행
```python
# 영어 질의
query_en = "Who is the founder of Tesla?"
result = run_lang_rag_chain.invoke(query_en)

# 중국어 질의
query_zh = "特斯拉的创始人是谁？"
result = run_lang_rag_chain.invoke(query_zh)

# 일본어 질의
query_ja = "テスラの創設者は誰ですか？"
result = run_lang_rag_chain.invoke(query_ja)
```

### 3. ReAct 에이전트 사용
```python
from langchain.agents import initialize_agent, Tool

# 에이전트 초기화
agent = initialize_agent(
    tools=[Tool.from_function(
        name="Korean RAG QA",
        func=run_lang_rag_chain.invoke,
        description="한국어 문서 기반 RAG 질문 응답기"
    )],
    agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION,
    verbose=True,
    llm=llm
)

# 질의 실행
result = agent("테슬라의 창립자는 누구야?")
```

## 📈 성능 특징

### 1. 언어별 정확도
- **한국어**: 원본 문서 기반 직접 검색
- **영어**: 번역 후 검색, 역번역으로 응답
- **중국어/일본어**: DeepL 고품질 번역 활용

### 2. 검색 성능
- **임베딩 모델**: OpenAI text-embedding-3-small
- **검색 방식**: 코사인 유사도 기반 Top-K 검색 (K=4)
- **응답 시간**: 평균 2-3초 (번역 포함)

### 3. 모니터링
- **LangFuse**: 실시간 성능 대시보드
- **추적 가능한 메트릭**: 응답 시간, 정확도, 비용

## 🔍 프로젝트 구조

```
LangChain_ReAct/
├── PRJ03_W1_005_20250705_김유정 (2).ipynb  # 메인 노트북
├── data/                                    # 문서 데이터
│   ├── tesla_KR.md                         # 한국어 문서
│   └── tesla_EN.md                         # 영어 문서
├── chroma_db/                              # 벡터 저장소
├── .venv/                                  # 가상환경
├── .env                                    # 환경변수
└── README.md                               # 프로젝트 문서
```

## 🎯 활용 사례

### 1. 다국어 고객 지원 시스템
- 글로벌 서비스의 고객 문의 자동 응답
- 언어별 문서 기반 정확한 정보 제공

### 2. 교육 및 연구 도구
- 다국어 학술 자료 검색 및 요약
- 언어 장벽 없는 지식 접근

### 3. 기업 내부 지식 관리
- 다국어 직원을 위한 내부 문서 검색
- 번역 비용 절감 및 정보 접근성 향상

## 🚧 향후 개발 계획

### 1. 기능 확장
- [ ] 더 많은 언어 지원 (프랑스어, 독일어, 스페인어 등)
- [ ] 음성 인식 및 TTS 통합
- [ ] 실시간 웹 인터페이스 개발

### 2. 성능 최적화
- [ ] 캐싱 시스템 도입
- [ ] 병렬 처리 최적화
- [ ] 메모리 효율성 개선

### 3. 고급 기능
- [ ] 컨텍스트 윈도우 확장
- [ ] 멀티모달 지원 (이미지, 표 등)
- [ ] 사용자 피드백 학습 시스템

## 📄 라이센스

이 프로젝트는 MIT 라이센스 하에 배포됩니다.

## 👨‍💻 개발자

**김유정**
- 이메일: [your.email@example.com]
- GitHub: [yujunglove](https://github.com/yujunglove)
- LinkedIn: [프로필 링크]

## 🙏 감사의 말

이 프로젝트는 LangChain, OpenAI, DeepL 등의 훌륭한 오픈소스 및 API 서비스를 기반으로 구축되었습니다.

---

⭐ 이 프로젝트가 도움이 되었다면 Star를 눌러주세요!
