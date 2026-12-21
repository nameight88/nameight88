남다윗 · Nam David

Java/Spring으로 업무 시스템을 만드는 웹 개발자입니다.
금융 규제·공시 문서를 다루는 AI를 만들고, LLM이 만든 보안 패치를 믿고 써도 되는지 연구합니다.

<sub>Web developer in Seoul, working on RAG for financial regulation documents and evaluating LLM-generated security patches.</sub>

연구

LLM 보안 패치의 기능 부작용 · 2026, 논문 투고

전자정부 표준프레임워크로 만든 웹 애플리케이션에 OWASP 기반 취약점을 넣고, 여러 LLM이 만든 패치를 비교 실험했습니다.
취약점이 막혔는지와 기존 기능이 그대로 동작하는지를 따로 채점해, 보안은 통과했지만 서비스를 깨뜨리는 패치를 가려냅니다.
다음 주제로 자동 프로그램 수정(APR)과 정적 분석을 함께 쓰는 방법을 공부하며 관련 논문을 정리하고 있습니다.
금융 AI 프로젝트
https://www.kci.go.kr/kciportal/ci/sereArticleSearch/ciSereArtiView.kci?sereArticleSearchBean.artiId=ART003394251

RAG_eight · 금융감독원 제재·경영유의사항 질의응답

2014년부터 2026년까지의 공시 문서 4,395건(PDF·HWP)을 모아 본문과 메타데이터를 추출하는 파이프라인을 만들었습니다.
BM25와 벡터 검색을 RRF로 합친 뒤 리랭커로 재정렬하고, 답변에 참고 문서를 함께 보여 줍니다.
Python FastAPI LangChain FAISS React

업무
스마트오피스 예약 시스템: Spring MVC·전자정부프레임워크로 개발하고, JSP 화면을 React SPA로 옮기고 있습니다.
키오스크·사물함: 무인 판매 키오스크에 PLC 사물함 제어, 결제 단말기, 영수증 프린터를 연동했고(C# WinForms), IoT 사물함 서버(C++/MFC)를 유지보수했습니다.
기술
Backend: Java, Spring MVC·Boot, 전자정부프레임워크, iBatis, Node.js, FastAPI
Frontend: React, TypeScript, Zustand, JSP, jQuery
Database: Oracle, SQL Server, MySQL, PostgreSQL
AI: LangChain, FAISS, 하이브리드 검색, 리랭킹
운영: Linux, Apache, Tomcat, AWS EC2
공부

한국방송통신대학교 컴퓨터과학과에 재학 중이며, 자바용 정적 분석(SAST) 도구를 직접 만들어 보려고 CodeQL과 Semgrep을 공부하고 있습니다.

연락

david0108@naver.com · 개발 블로그
