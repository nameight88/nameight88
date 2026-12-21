# 남다윗 · Nam David

Java/Spring으로 업무 시스템을 만드는 웹 개발자입니다.<br>
금융 규제·공시 문서를 다루는 AI를 만들고, LLM이 만든 보안 패치를 믿고 써도 되는지 연구합니다.

[이메일](mailto:david0108@naver.com) · [개발 블로그](https://nameight88.github.io/github_page/)

## 연구

### LLM 보안 패치의 기능 부작용

2026 · [KCI에서 논문 보기](https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003394251)

> LLM이 취약점을 고치면서 멀쩡하던 기능을 깨뜨리지는 않을까?

- **실험**: 전자정부 표준프레임워크 웹 앱에 OWASP 기반 취약점을 넣고, 여러 LLM의 패치를 비교
- **평가**: 취약점이 막혔는지와 기존 기능이 동작하는지를 따로 채점
- **다음 주제**: 자동 프로그램 수정(APR)과 정적 분석의 결합

## 금융 AI 프로젝트

### [RAG_eight](https://github.com/nameight88/RAG_eight)

금융감독원 제재·경영유의사항을 찾아 답하는 질의응답 챗봇

- **데이터**: 2014~2026년 공시 문서 4,395건 (PDF·HWP)
- **검색**: BM25와 벡터 검색을 RRF로 합친 뒤 리랭커로 재정렬
- **답변**: 근거가 된 참고 문서를 함께 표시
- **구현**: Python, FastAPI, LangChain, FAISS, React

## 업무

| 분야 | 내용 |
|:--|:--|
| **스마트오피스 예약** | Spring MVC·전자정부프레임워크로 개발, JSP 화면을 React SPA로 전환 중 |
| **무인 판매 키오스크** | PLC 사물함 제어, 결제 단말기, 영수증 프린터 연동 (C# WinForms) |
| **IoT 사물함 서버** | C++/MFC 서버 유지보수 |

## 기술

| 분야 | 기술 |
|:--|:--|
| **Backend** | ![Java](https://img.shields.io/badge/Java-2d333b?style=flat-square&logo=openjdk&logoColor=white) ![Spring](https://img.shields.io/badge/Spring-2d333b?style=flat-square&logo=spring&logoColor=white) ![eGovFrame](https://img.shields.io/badge/eGovFrame-2d333b?style=flat-square) ![Node.js](https://img.shields.io/badge/Node.js-2d333b?style=flat-square&logo=nodedotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-2d333b?style=flat-square&logo=fastapi&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-2d333b?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-2d333b?style=flat-square&logo=typescript&logoColor=white) ![JSP](https://img.shields.io/badge/JSP-2d333b?style=flat-square) ![jQuery](https://img.shields.io/badge/jQuery-2d333b?style=flat-square&logo=jquery&logoColor=white) |
| **Database** | ![Oracle](https://img.shields.io/badge/Oracle-2d333b?style=flat-square) ![SQL Server](https://img.shields.io/badge/SQL_Server-2d333b?style=flat-square) ![MySQL](https://img.shields.io/badge/MySQL-2d333b?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2d333b?style=flat-square&logo=postgresql&logoColor=white) |
| **AI** | ![Python](https://img.shields.io/badge/Python-2d333b?style=flat-square&logo=python&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-2d333b?style=flat-square&logo=langchain&logoColor=white) ![FAISS](https://img.shields.io/badge/FAISS-2d333b?style=flat-square) |
| **운영** | ![Linux](https://img.shields.io/badge/Linux-2d333b?style=flat-square&logo=linux&logoColor=white) ![Apache](https://img.shields.io/badge/Apache-2d333b?style=flat-square&logo=apache&logoColor=white) ![Tomcat](https://img.shields.io/badge/Tomcat-2d333b?style=flat-square&logo=apachetomcat&logoColor=white) ![AWS EC2](https://img.shields.io/badge/AWS_EC2-2d333b?style=flat-square) |

## 공부

- 한국방송통신대학교 컴퓨터과학과 재학
- 자바용 정적 분석(SAST) 도구를 직접 만들기 위해 CodeQL과 Semgrep 공부 중
