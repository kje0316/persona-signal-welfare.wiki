# 🧑‍💻 팀원 및 역할 (Roles & Responsibilities)

우리 팀은 다음과 같이 역할을 분담하여 프로젝트를 효율적으로 진행합니다.

## 1. 팀원 소개 및 담당 모듈
| 이름 | GitHub ID | 담당 주요 모듈 |
|---|---|---|
| [김정은] | [@kje0316](https://github.com/kje0316) | RAG 기반 AI 페르소나 생성 |
| [박주원] | [@parkjuwon-ai](https://github.com/parkjuwon-ai) | 위기 신호 예측 |
| [김세진] | [@Jojin-gorilla](https://github.com/Jojin-gorilla) | 복지 서비스 추천 |

## 2. 각 팀원별 주요 책임 영역

* **[김정은]**
    * **담당 모듈:** `src/ai_modules/persona_generation/` (RAG 기반 AI 페르소나 생성 핵심 로직 개발)
    * **프로젝트 관리:** 프로젝트 총괄, 일정 관리, 팀원 간 조율 및 의사결정
    * **아키텍처 및 인프라:** 시스템 아키텍처 설계, Docker 환경 설정 (`Dockerfile`, `docker-compose.yml`), GitHub 레포지토리 관리 (브랜치, CI/CD, PR 관리)
    * **백엔드:** `src/backend/` (FastAPI 서버 전체 구조, API 엔드포인트, 워크플로우 오케스트레이션), `requirements.txt`
    * **데이터 관리:** 전체 데이터 관리 전략 수립 및 가이드 (Vector DB, 서비스 DB 연동 등)
    * **문서화:** Wiki 및 `README.md` 총괄

* **[박주원]**
    * **담당 모듈:** `src/ai_modules/crisis_prediction/` (위기 신호 예측 모델 개발 및 테스트)
    * **데이터:** 위기 예측 모델에 필요한 데이터셋 확보 및 전처리

* **[김세진]**
    * **담당 모듈:** `src/ai_modules/recommendation/` (복지 서비스 추천 모델 개발 및 테스트)
    * **데이터:** 복지 서비스 추천에 필요한 DB 구축 및 관리 (`src/data/welfare_service_db/`)
    * **데이터:** crawling 및 api를 통해 외부 데이터 추가 및 DB와 Data Analysis 진행