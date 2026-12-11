![header](https://capsule-render.vercel.app/api?type=venom&color=auto&height=300&section=header&text=Hello%20&desc=I'm%20JaehoSon&fontSize=50&animation=fadeIn)
# 🚀 Productive Full-Stack Developer
 
안녕하세요! 사용자 경험 중심의 **Frontend** 기반 위에서 **Backend, DevOps, AI(LLM)** 영역으로 외연을 확장해 나가고 있는 개발자 **손재호**입니다.
 
진화하는 AI 생태계에 맞춰 단순 프론트엔드에 머무르지 않고, **문서 파싱 → 검색(RAG) → API 서버 → 테스트·배포**까지 AI 서비스를 엔드투엔드로 구축하는 풀스택 역량을 다지고 있습니다.
 
---
### 🛠 Tech Stack

| 분야 | 기술 |
|:--|:--|
| **Frontend** | ![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black&style=flat-square) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white&style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square) ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white&style=flat-square) |
| **Backend & Data** | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white&style=flat-square) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white&style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=flat-square) |
| **AI & LLM** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white&style=flat-square) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white&style=flat-square) ![Chroma](https://img.shields.io/badge/Chroma-FF6446?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white&style=flat-square) |
| **Test & DevOps** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white&style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white&style=flat-square) ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white&style=flat-square) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=flat-square) |

---
---
 
### 🌱 Currently Exploring
* **LLM 서비스 백엔드**: FastAPI로 인증(JWT·세션)·ORM·비동기 처리를 갖춘 API 서버 개발
* **검색 품질 고도화**: Dense + BM25 하이브리드 검색, RRF, 리랭킹으로 RAG 검색 정확도 끌어올리기 
---
 
### 📌 Key Projects
 
#### 🏭 [M-Pilot](https://github.com/thswogh/m-pilot) · 물류 설비 장애 대응 RAG
> 물류 설비 4종의 장애 신고를 받아 **고객 셀프 가이드**와 **엔지니어 RAG 채팅**으로 나눠 처리하는 PoC
* **기간**: 2026.10 ~ 2026.11 (팀 프로젝트)
* **역할**: PDF 파서(텍스트 경로) · RDB 설계/구현 · 데이터 생성 · RAG LangGraph 개편 · 성능 평가
* **기술**: LangGraph, LangChain, Chroma, MySQL(Docker), SQLAlchemy, pdfplumber, Gradio, pytest, GitHub Actions
* **결과**: 182문항 평가셋으로 개편 전후 비교 → 엔지니어 정상 답변율 **80.0% → 95.5%**, 인용 검증 실패 **10건 → 5건**
 
#### 🖼️ [Multimodal RAG](https://github.com/thswogh/multimodal-rag) · 표·그림까지 읽는 문서 QA
> PDF의 텍스트·표·이미지를 분리해 각각 요약하고, **요약으로 검색한 뒤 원본으로 답변**하는 멀티모달 RAG
* **기간**: 2026.11 (개인 프로젝트)
* **기술**: LangChain MultiVectorRetriever, Unstructured, Chroma, OpenAI(VLM), Ollama
* **결과**: 텍스트 RAG가 "정보 없음"이라 답한 그림 속 수치 질문에 원본 그림을 근거로 정확히 답변 (Before/After 비교)
 
#### 📚 [세종말싸미](https://github.com/Sejong-Balsamic/Malsami-FE) · 학업증진 플랫폼
> 세종대학교 학생들이 학습 자료를 공유하고 질문·답변을 나누는 웹 서비스 · [서비스 바로가기](https://www.sejong-malsami.co.kr/)
* **기간**: 2024.09 ~ 2025.10 (8인 팀 프로젝트)
* **역할**: Frontend · 질문/자료 게시판, 글 작성 플로우, 필터링·검색, 공통 컴포넌트
* **기술**: React, Next.js, TypeScript, TailwindCSS
* **결과**: 실서비스 배포·운영, 프론트엔드 레포 **커밋 기여 1위 (482 commits)** · PR 100건+
 
<details>
<summary>🧪 More (학습·실습 레포)</summary>
 
| 레포 | 내용 |
| --- | --- |
| [chatbot](https://github.com/thswogh/chatbot) | OpenAI API → LCEL → Tool Calling → RAG → 하이브리드 검색·RRF·리랭킹 → LangGraph 단계별 학습 |
| [fashionRAG-assistant](https://github.com/thswogh/fashionRAG-assistant) | 이미지 임베딩 기반 패션 멀티모달 RAG + Streamlit 앱 |
| [fastapi_memo](https://github.com/thswogh/fastapi_memo) | FastAPI · SQLAlchemy · MySQL 회원가입/로그인/메모 CRUD 앱 |
| [review-thermo](https://github.com/thswogh/review-thermo) | 명세 → 테스트 → 구현 흐름으로 만든 리뷰 감성 분석 API (pytest, CI, Vercel) |
 
</details>
 
---
 
### 🎓 Education & Experience
| 기간 | 내용 |
| --- | --- |
| 2026 | **[HYUNDAI] AI Insight Campus** · AI 서비스 개발과정 |
| 2026 | **UPV (Universidad del País Vasco)** · Software Engineering |
| 2023 | **42 Seoul** · La Piscine |
| 2021 ~ 2026 | **세종대학교** · 소프트웨어학과 |
 
---
 
### 🏆 Certifications
| 자격증 | 상태 |
| --- | --- |
| 리눅스마스터 2급 | ✅ 취득 |
| 정보처리기사 | 📖 준비 중 |
| SQLD | 📖 준비 중 |
 
---
 
### 🔗 Contact & Links
* 📝 **Velog**: [https://velog.io/@wlrmadlwhgdk](https://velog.io/@wlrmadlwhgdk)
* 📧 **Email**: `daymos999@gmail.com`
 
