# 📰 뉴스 챗봇 에이전트 (News Chatbot Agent)

**뉴스 데이터 기반 자연어 챗봇 시스템 - 교육용 LangGraph 에이전트**

이 프로젝트는 **LangGraph**를 활용한 에이전트 워크플로우 학습을 위한 교육용 자료입니다. 3가지 도구 유형(RAG, Python 함수, 외부 API)과 **Evaluator-Optimizer** 패턴을 실습할 수 있도록 설계되었습니다.

---

## 🚀 주요 기능

| 기능 | 설명 |
| :--- | :--- |
| **🔍 RAG 검색** | FAISS 벡터 스토어 + Upstage Embeddings 기반 뉴스 아카이브 검색 |
| **📅 날짜 계산** | "7일 전", "이번 주" 등 상대적 날짜를 실제 날짜 범위로 변환 |
| **🌐 실시간 뉴스** | SERPER API를 통한 최신 뉴스 데이터 수집 및 필터링 |
| **🧠 의도 분류** | 사용자 메시지를 4가지 의도(Search, Trending, Summary, General)로 분류 |
| **✅ 품질 평가** | LLM 기반 응답 품질 자동 평가 및 루프 개선 (Evaluator-Optimizer) |
| **💬 멀티턴 대화** | 대화 히스토리와 사용자 선호도를 누적 관리하여 맥락 유지 |

---

## 🏗️ 아키텍처 (Architecture)

워크플로우는 사용자의 질문부터 최종 응답 개선까지 총 8개의 노드로 구성됩니다.



### 핵심 컴포넌트
* **State**: `TypedDict`와 `Annotated`를 활용하여 단계별 데이터를 누적 관리합니다.
* **Tools**: RAG(문서), Python(연산), API(외부 데이터) 3종 도구를 지원합니다.
* **Edges**: 평가 점수에 따라 `improve`(개선) 또는 `save_memory`(종료)로 분기하는 조건부 라우팅을 수행합니다.

---

## ⚙️ 설치 및 실행

### 1. 사전 요구사항
* **Python 3.11+**
* **uv** 패키지 매니저 (권장)

### 2. 의존성 설치 및 가상환경 활성화
```bash
# 프로젝트 폴더 이동
cd news_chatbot_agent_student

# uv를 이용한 의존성 설치
uv sync

# 가상환경 활성화 (Mac/Linux)
source .venv/bin/activate
# 가상환경 활성화 (Windows)
.venv\Scripts\activate
