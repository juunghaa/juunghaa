<h1 align="center">Hi, I'm Jungha Kim (김정하)</h1>
<p align="center">
<b>끝까지 파고들어 직접 검증하는 AI 개발자</b><br/>
학습데이터를 직접 만들고, 모델 결과가 믿을 만한지 검증해 서비스까지 연결합니다.<br/>
좋은 결과일수록 평가 조건부터 확인합니다.
</p>

<p align="center">
  <a href="mailto:jun8ha@naver.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white"/></a>
  <a href="https://github.com/juunghaa"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/정하-김-668854438/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>
</p>

---

## About Me

- **평가 조건부터 확인합니다** — SMT 불량 예측에서 ROC-AUC 1.0000을 그대로 믿지 않고 추적해, 학습·검증 데이터의 촬영 시점이 겹치는 1,154건을 찾았습니다.
- **목적에 맞는 평가 기준을 세웁니다** — 개인정보 보호 RAG 챗봇에서 재현율 우선 기준을 제안하고, 제가 제안한 KoELECTRA가 최종 탐지기로 선정됐습니다.
- **학습데이터부터 서비스까지 연결합니다** — 식물 잎 이미지를 라벨링해 분류 모델을 학습하고, FastAPI 추론 API로 서비스에 연동했습니다.
- **팀이 같은 기준으로 움직이게 합니다** — 6인 팀 PM으로 평가 기준과 일정을 조율해 평가위원에게 ‘프로젝트 리드’ 역량을 평가받았습니다.

<br/>

## Tech Stack

**AI / ML**
<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow%2FKeras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)
![HuggingFace](https://img.shields.io/badge/KoELECTRA-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![YOLO](https://img.shields.io/badge/YOLOv8-111F68?style=flat-square)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)

**AI Serving / Backend**
<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%20%C2%B7%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**LLM**
<br/>
![LLM API](https://img.shields.io/badge/LLM%20API-Groq%20%C2%B7%20Gemini%20%C2%B7%20CLOVA%20Studio-555555?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-6E40C9?style=flat-square)

**Frontend / Dashboard**
<br/>
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**IoT**
<br/>
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)

**Deployment / Collaboration**
<br/>
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

<br/>

## Featured Projects

### SMT 납땜 불량 예측 — 이미지·센서 멀티모달 AI `2026.07 ~ 2026.09`
> KG ICT 피지컬 AI 제조업 AX 캠퍼스 · 6인 팀 **PM** · EDA·전처리 검증, 결합 모델 설계·학습, Streamlit 대시보드

`Python` `TensorFlow/Keras` `XGBoost` `scikit-learn` `Streamlit`

**트러블슈팅**
- **의견이 갈린 모델 선택을 실험으로 판단** — 팀 안에서 센서 단독과 멀티모달 의견이 나뉘자, 8개 구성을 같은 샘플·검증 데이터·지표로 비교하자고 제안했습니다. 센서 단독 F1 0.9996, 최고 결합 모델 1.0000으로 차이 0.0004를 확인했습니다.
- **ROC-AUC 1.0000, 신뢰성부터 검증** — 타임스탬프 분석으로 학습·검증 촬영 시점이 겹치는 1,154건을 찾고, EDA에서 특정 촬영일 340건이 모두 불량인 점을 발견해 데이터 신뢰도 검증 리포트로 공유했습니다. 수치를 현장 성능으로 일반화하지 않고 한계로 명시했습니다.

- [Repository](https://github.com/juunghaa/streamlit-smt-axbootcamp)

<br/>

### 개인정보 보호형 RAG 챗봇 `2026.10 ~ 2026.12`
> 멋쟁이사자처럼 AI NLP 6기 · **클라비 기업 과제** · 4인 팀 · 탐지기 비교·평가 기준, 답변 후처리, 되묻기 개선

금융 문서의 개인정보를 탐지·가명처리한 뒤 검색하고, 권한이 있는 사용자에게만 실명을 복원하는 RAG 챗봇입니다.

`Python` `KoELECTRA` `Kiwi` `HMAC` `PostgreSQL·pgvector` `FastAPI` `Docker`

**트러블슈팅**
- **놓친 개인정보는 되돌릴 수 없어, 평가 기준부터** — 재현율 우선·정밀도 하한 기준을 제안해 팀과 합의했고, 제가 제안한 KoELECTRA가 최종 탐지기로 선정됐습니다. 줄 단위 후처리로 개발 데이터 F1을 0.908에서 0.933으로 올렸습니다.
- **LLM이 출처 번호를 지어내는 문제** — 프롬프트의 예시 번호를 모델이 따라 쓰는 원인을 찾아, 예시를 지우고 인용 가능한 문서 목록을 넣은 뒤 코드로 교정했습니다. 잘못된 출처 답변이 20개에서 0개가 됐습니다.
- **검색은 맞는데 답하지 않는 챗봇** — 동명이인 판정과 역할 단서 오류를 추적해 수정하고, 바뀐 판정 159건을 전수 확인했습니다.
- **적재 파이프라인 병렬화** — 배치 저장·이어하기와 병렬 처리로 처리 시간을 약 2.1배 줄이고, 결과 해시가 같음을 확인했습니다.

- [Repository](https://github.com/taewoo26/nlp_like_lion_chatbot_03)

<br/>

### 롤러 협착 사고 예방 AI 안전 모니터링 `2026.03 ~ 2026.06`
> 2026-1 파란학기 · **빈공간테크놀러지 기업 과제** · 팀 미소인 · 시나리오 설계, 라벨링, 지연 시간 측정

카메라 한 대로 작업자 손과 롤러 위험 구역의 거리를 계산해 SAFE·WARNING·DANGER로 경보하는 시스템입니다.

`Python` `YOLOv8n` `MediaPipe` `Homography` `LSTM` `PyQt6`

**트러블슈팅**
- **현장 변수를 라벨 기준에** — 산업안전보건기준을 바탕으로 위험 행동 시나리오를 설계하고, 장갑 착용·역광·손 가림 조건을 포함해 손·롤러를 라벨링했습니다.
- **경보 지연이 기준을 넘었을 때** — 240fps 카메라로 위험 진입부터 경보까지를 20회 측정해 평균 220ms로 목표 150ms 초과를 확인했습니다. 멀티스레딩·해상도 축소·LSTM 재학습이 정밀도를 낮추거나 효과가 없어, 근거를 남기고 기존 파이프라인을 유지했습니다.

<br/>

### 팜므파탈 — 스마트팜 관리 플랫폼 `2026.03 ~ 2026.07`
> 2026-1 미디어프로젝트 · 2인 팀 · 기획·백엔드·AI · 🏆 **Ajou SoftCon 개발부문 장려상**

`Python` `FastAPI` `Node.js` `Supabase` `MQTT` `Gemini API`

**트러블슈팅**
- **학습데이터부터 서비스까지** — 식물 잎 이미지를 수집해 건강·질병 분류와 바운딩 박스 라벨링을 하고, 분류 모델을 FastAPI 추론 API로 분리해 Node.js 백엔드와 연동했습니다.
- **센서가 없는 사용자** — 위치 기반 날씨 API를 대체 입력으로 써서 IoT 장비 없이도 서비스를 쓸 수 있게 했습니다.
- **LLM 토큰 한도** — Gemini 토큰 한도에 걸려 교내 LLM API를 함께 연동했습니다.

- [Backend](https://github.com/juunghaa/node-smartfarm-backend) · [AI Server](https://github.com/juunghaa/python-smartfarm-ai-server)

<br/>

### AjouOrder — 교내 카페 주문 서비스 `2025.09 ~ 2025.12`
> 1인 프로젝트 · 기획·프론트·백엔드·배포 · LLM 메뉴 추천 점검 2026.10

`Node.js` `React` `Supabase` `Toss Payments` `Groq LLM` `Render` `Vercel`

**트러블슈팅**
- **LLM 추천이 메뉴를 놓치는 원인** — 질문 15개를 2회씩 물어 응답 30건을 점검하고 오류를 4가지로 분류했습니다. 서버가 메뉴를 앞 40개만 프롬프트에 넣던 것이 원인임을 확인해 개선 과제로 정리했습니다.

- [Web](https://github.com/juunghaa/ajou-order-web) · [Server](https://github.com/juunghaa/ajou-order-server)

<br/>

### Grove — 경력·활동 자산화 플랫폼 `2025.06 ~ 2026.01`
> 25-2 파란학기 Porters팀 · 7인 · **프론트엔드 리드** · 화면 7개 범주, 커밋 285개

`React` `JavaScript` `React Router` `Google OAuth` `Vercel`

**트러블슈팅**
- **확정되지 않은 디자인으로 개발이 시작되는 문제** — 확정된 화면은 Figma에 따로 표시하자고 제안해 팀 기준으로 정했고, 이후 같은 문제가 반복되지 않았습니다.
- **처음 리드를 맡으며 고친 협업 방식** — 팀 회의에서 진행 상황을 공유하자고 제안하고, 담당자·범위·기한을 다시 정리해 기한 안에 배포했습니다.
- **CORS 오류** — 구글 로그인 CORS 오류를 백엔드 팀원과 함께 디버깅했고, 최종 수정은 백엔드에서 했습니다.

- [Repository](https://github.com/juunghaa/react-porters-grove)

<br/>

### Other Projects

- **전기차 충전소 안내 시스템** — 데이터베이스 수업, 테이블 설계와 SQL 기반 웹 서비스
- **노인 돌봄 스마트홈 시스템** — 인공지능입문 수업
- **스마트홈 시뮬레이션 튜토리얼 영상** — 오픈소스SW입문 수업, Home Assistant + MQTT · [Repository](https://github.com/juunghaa/foss-2025-1-final)

<br/>

## Awards

- 🏆 **2026-1 Ajou SoftCon 개발부문 장려상** — 아주대학교 AI융합교육원, 2026.06 · 팜므파탈

## Education & Certifications

**학력**
- 아주대학교 소프트웨어학과 · 디지털미디어학과 복수전공, 휴학 중

**교육**
- 멋쟁이사자처럼 AI NLP 엔지니어 부트캠프 6기 — 2026.10 ~ 2026.12
- KG ICT 피지컬 AI 제조업 AX 캠퍼스 수료 — 420시간, 2026.06 ~ 2026.09
- AJOU-ASU pwn.college Winter Security Workshop — 미국 아리조나주립대, 2026.01
- AWS Security Engineering on AWS 수료 — AWS T&C, 2025.11
- 제4회 CO-Week Academy 수료 — 한국연구재단, 2025.07

**자격증**
- SQLD — SQL 개발자, 한국데이터산업진흥원, 2025.04
- Google 애널리틱스 인증 GA4 — Google, 2025.06
- ACP — Adobe Certified Professional, Premiere Pro, 2025.07
