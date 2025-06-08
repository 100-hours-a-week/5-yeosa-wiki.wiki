# 🌩️ AI Wiki

이 위키는 ONGI 프로젝트의 AI 파트와 관련된 모든 내용을 문서화한 공간입니다. 각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.

---
## 00. 컨벤션 및 세팅
- [컨벤션](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98)
- [개발 세팅](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EA%B0%9C%EB%B0%9C-%EC%84%B8%ED%8C%85)
- [실행 스크립트 정리](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%8B%A4%ED%96%89-%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%A0%95%EB%A6%AC)
---
## 02. 기능 구현 및 개선
### a. 카테고리 분류
  - 구현 완료 사항
    - [V1 로직](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/V1-%EB%A1%9C%EC%A7%81)
    - [V2 로직(계층 구조 도입)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/V2-%EB%A1%9C%EC%A7%81(%EA%B3%84%EC%B8%B5-%EA%B5%AC%EC%A1%B0-%EB%8F%84%EC%9E%85))
  - [개선 계획](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%B6%94%EA%B0%80%EC%A0%81%EC%9C%BC%EB%A1%9C-%EA%B0%9C%EC%84%A0%ED%95%A0-%EC%82%AC%ED%95%AD)
### b. 중복 사진 판별
  - 구현 완료 사항
    - [V1 로직(CLIP 활용)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/V1-%EB%A1%9C%EC%A7%81(CLIP-%ED%99%9C%EC%9A%A9))
    - [V2 로직(pHash + Hamming Distance 활용)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/V2-%EB%A1%9C%EC%A7%81(OpenCV-%ED%99%9C%EC%9A%A9))
### c. 저품질 사진 필터링
  - 구현 완료 사항
    - [V1 로직(CLIP Prompt Embedding)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/V1-%EB%A1%9C%EC%A7%81(CLIP-Prompt-Embedding))
    - [V2 로직(OpenCV Laplacian Variance)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/V2-%EB%A1%9C%EC%A7%81(OpenCV-Laplacian-Variance))
### d. 하이라이트 사진 추천
  - 구현 완료 사항
    - [V1 로직(Linear Probing)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/V1-%EB%A1%9C%EC%A7%81(Linear-Probing))
  - [개선 계획](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Aesthetic-Score-%EA%B3%A0%EB%8F%84%ED%99%94-%EB%B0%A9%EC%95%88)
### e. 인물 분류
  - 구현 완료 사항
    - [인물 분류 성능 향상 (DBSCAN vs HDBSCAN 비교, 클러스터링 후처리 적용)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B8%EB%AC%BC-%EB%B6%84%EB%A5%98-%EC%84%B1%EB%8A%A5-%ED%96%A5%EC%83%81-(DBSCAN-vs-HDBSCAN-%EB%B9%84%EA%B5%90,-%ED%81%B4%EB%9F%AC%EC%8A%A4%ED%84%B0%EB%A7%81-%ED%9B%84%EC%B2%98%EB%A6%AC-%EC%A0%81%EC%9A%A9))
    - [GPU 서버에서 인물 분류 속도 최적화 시도](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/gpu-%EC%84%9C%EB%B2%84%EC%97%90%EC%84%9C-%EC%9D%B8%EB%AC%BC-%EB%B6%84%EB%A5%98-%EC%86%8D%EB%8F%84-%EC%B5%9C%EC%A0%81%ED%99%94-%EC%8B%9C%EB%8F%84)
### f. 관련 지식
  - [[카테고리 분류] CLIP 이미지 임베딩과 텍스트 임베딩이 따로 군집을 이루는 이유](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5B%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC-%EB%B6%84%EB%A5%98%5D-CLIP-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%9E%84%EB%B2%A0%EB%94%A9%EA%B3%BC-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%9E%84%EB%B2%A0%EB%94%A9%EC%9D%B4-%EB%94%B0%EB%A1%9C-%EA%B5%B0%EC%A7%91%EC%9D%84-%EC%9D%B4%EB%A3%A8%EB%8A%94-%EC%9D%B4%EC%9C%A0)
  - [[저품질 사진 필터링] Quality Assessment 방식](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5B%EC%A0%80%ED%92%88%EC%A7%88-%EC%82%AC%EC%A7%84-%ED%95%84%ED%84%B0%EB%A7%81%5D-Quality-Assessment-%EB%B0%A9%EC%8B%9D)
  - [[하이라이트 사진 추천] CLIP knows image aesthetics 논문 요약](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5B%ED%95%98%EC%9D%B4%EB%9D%BC%EC%9D%B4%ED%8A%B8-%EC%82%AC%EC%A7%84-%EC%B6%94%EC%B2%9C%5D-CLIP-knows-image-aesthetics-%EB%85%BC%EB%AC%B8-%EC%9A%94%EC%95%BD)
---
## 03. 성능 및 아키텍처, 인프라 개선
### a. 완료 사항
  - [CORS 검토](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/CORS-%EA%B2%80%ED%86%A0)
  - [Python 성능 최적화(feat. HYPERCONNECT Tech Blog)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Python-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94(feat.-HYPERCONNECT-Tech-Blog))
  - 이미지 로딩 개선
    - [로딩 방식 개선](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EB%A1%9C%EB%94%A9-%EB%B0%A9%EC%8B%9D-%EA%B0%9C%EC%84%A0)
    - [비동기 구조 개선](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EB%B9%84%EB%8F%99%EA%B8%B0-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%EC%84%A0)
  - CPU 서버 과부하 대응(MVP)
    - [def → async def 변환](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/def-%E2%86%92-async-def-%EB%B3%80%ED%99%98)
    - [FastAPI 동작 원리를 활용한 전략](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/FastAPI-%EB%8F%99%EC%9E%91-%EC%9B%90%EB%A6%AC%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EC%A0%84%EB%9E%B5)
    - [MVP에서의 요청 과부하 대응 방안](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/MVP%EC%97%90%EC%84%9C%EC%9D%98-%EC%9A%94%EC%B2%AD-%EA%B3%BC%EB%B6%80%ED%95%98-%EB%8C%80%EC%9D%91-%EB%B0%A9%EC%95%88)
      - [스레드 분리(run_in_executor)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%8A%A4%EB%A0%88%EB%93%9C-%EB%B6%84%EB%A6%AC(run_in_executor))
      - [[Deprecated] Serial Task Queue 구현](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BDeprecated%5D-Serial-Task-Queue-%EA%B5%AC%ED%98%84)
      - [semaphore 설정](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/semaphore-%EC%84%A4%EC%A0%95)
    - 테스트 결과
      - [CPU-Heavy 코루틴 테스트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/CPU%E2%80%90Heavy-%EC%BD%94%EB%A3%A8%ED%8B%B4-%ED%85%8C%EC%8A%A4%ED%8A%B8)
      - [코루틴에서 CPU-Heavy 태스크를 별도 스레드로 분리 개선 후 테스트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%BD%94%EB%A3%A8%ED%8B%B4%EC%97%90%EC%84%9C-CPU%E2%80%90Heavy-%ED%83%9C%EC%8A%A4%ED%81%AC%EB%A5%BC-%EB%B3%84%EB%8F%84-%EC%8A%A4%EB%A0%88%EB%93%9C%EB%A1%9C-%EB%B6%84%EB%A6%AC-%EA%B0%9C%EC%84%A0-%ED%9B%84-%ED%85%8C%EC%8A%A4%ED%8A%B8)
      - [추론 시간 부하테스트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%B6%94%EB%A1%A0-%EC%8B%9C%EA%B0%84-%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8)
      - [최대 실행 스레드 수 제한(max_workers)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%B5%9C%EB%8C%80-%EC%8B%A4%ED%96%89-%EC%8A%A4%EB%A0%88%EB%93%9C-%EC%88%98-%EC%A0%9C%ED%95%9C(max_workers))
      - [Embedding 세마포어 설정 후 테스트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Embedding-%EC%84%B8%EB%A7%88%ED%8F%AC%EC%96%B4-%EC%84%A4%EC%A0%95-%ED%9B%84-%ED%85%8C%EC%8A%A4%ED%8A%B8)
      - [세마포어 대신 Task Queue 도입 테스트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%84%B8%EB%A7%88%ED%8F%AC%EC%96%B4-%EB%8C%80%EC%8B%A0-Task-Queue-%EB%8F%84%EC%9E%85-%ED%85%8C%EC%8A%A4%ED%8A%B8)
      - [세마포어 위치 테스트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%84%B8%EB%A7%88%ED%8F%AC%EC%96%B4-%EC%9C%84%EC%B9%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)
  - 추론 모델 GPU 서버 이전
    - [구조 요약](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EA%B5%AC%EC%A1%B0-%EC%9A%94%EC%95%BD)
    - [고려 사항](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EA%B3%A0%EB%A0%A4-%EC%82%AC%ED%95%AD)
    - [GPU 사용 최적화를 위해 개선한 코드](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/GPU-%EC%82%AC%EC%9A%A9-%EC%B5%9C%EC%A0%81%ED%99%94%EB%A5%BC-%EC%9C%84%ED%95%B4-%EA%B0%9C%EC%84%A0%ED%95%9C-%EC%BD%94%EB%93%9C)
### b. 향후 계획
  - GPU에서 모델 병렬 처리 계획
    - [Multi Stream 도입 테스트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Multi-Stream-%EB%8F%84%EC%9E%85-%ED%85%8C%EC%8A%A4%ED%8A%B8)
    - [왜 Multi Stream이 효과가 없는가](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%99%9C-Multi-Stream%EC%9D%B4-%ED%9A%A8%EA%B3%BC%EA%B0%80-%EC%97%86%EB%8A%94%EA%B0%80)
    - [병목지점 식별 테스트(Embedding 생략)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EB%B3%91%EB%AA%A9%EC%A7%80%EC%A0%90-%EC%8B%9D%EB%B3%84-%ED%85%8C%EC%8A%A4%ED%8A%B8(Embedding-%EC%83%9D%EB%9E%B5))
  - 멀티 스레드 → 멀테 프로세스 & Redis 구조 변경
    - [[Gunicorn] gunicorn.config.py 구성 설계](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BGunicorn%5D-gunicorn.config.py-%EA%B5%AC%EC%84%B1-%EC%84%A4%EA%B3%84)
    - [[Gunicorn] 멀티 프로세스 아키텍쳐 Docker 활용 관련](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BGunicorn%5D-%EB%A9%80%ED%8B%B0-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90-Docker-%ED%99%9C%EC%9A%A9-%EA%B4%80%EB%A0%A8)
    - [[Gunicorn] 모델 preload 주의 사항 (프로세스 간 리소스 공유 이슈)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BGunicorn%5D-%EB%AA%A8%EB%8D%B8-preload-%EC%A3%BC%EC%9D%98-%EC%82%AC%ED%95%AD-(%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EA%B0%84-%EB%A6%AC%EC%86%8C%EC%8A%A4-%EA%B3%B5%EC%9C%A0-%EC%9D%B4%EC%8A%88))
    - [[Gunicorn] 멀티 프로세스 서버 로그 분석](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BGunicorn%5D-%EB%A9%80%ED%8B%B0-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EC%84%9C%EB%B2%84-%EB%A1%9C%EA%B7%B8-%EB%B6%84%EC%84%9D)
    - [[Redis] 도입 진행](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BRedis%5D-%EB%8F%84%EC%9E%85-%EC%A7%84%ED%96%89)
    - [추후 도입하 사항들](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%B6%94%ED%9B%84-%EB%8F%84%EC%9E%85%ED%95%A0-%EC%82%AC%ED%95%AD%EB%93%A4)
  - 메시지 큐 & Kafka 도입 계획
    - [우리 서비스에 메시지 큐 도입이 적절한 이유](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9A%B0%EB%A6%AC-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%97%90-%EB%A9%94%EC%8B%9C%EC%A7%80-%ED%81%90-%EB%8F%84%EC%9E%85%EC%9D%B4-%EC%A0%81%EC%A0%88%ED%95%9C-%EC%9D%B4%EC%9C%A0)
    - [메시지 큐 도입 시나리오](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EB%A9%94%EC%8B%9C%EC%A7%80-%ED%81%90-%EB%8F%84%EC%9E%85-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)  
### c. 관련 지식
  - [FastAPI + Uvicorn 동작 원리](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/FastAPI---Uvicorn-%EB%8F%99%EC%9E%91-%EC%9B%90%EB%A6%AC)
  - [FastAPI 요청 처리 흐름](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/FastAPI-%EC%9A%94%EC%B2%AD-%EC%B2%98%EB%A6%AC-%ED%9D%90%EB%A6%84)
  - [Python GIL 해제 연산의 병렬 처리 구조](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Python-GIL-%ED%95%B4%EC%A0%9C-%EC%97%B0%EC%82%B0%EC%9D%98-%EB%B3%91%EB%A0%AC-%EC%B2%98%EB%A6%AC-%EA%B5%AC%EC%A1%B0)
  - [[GPU 서버 이전] GPU-Cuda의 이해](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BGPU-%EC%84%9C%EB%B2%84-%EC%9D%B4%EC%A0%84%5D-GPU%E2%80%90Cuda%EC%9D%98-%EC%9D%B4%ED%95%B4)
  - [[GPU 모델 병렬 처리] Single GPU Inference Using GPU to the Max Potential 요약](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BGPU-%EB%AA%A8%EB%8D%B8-%EB%B3%91%EB%A0%AC-%EC%B2%98%EB%A6%AC%5D-Single-GPU-Inference-Using-GPU-to-the-Max-Potential-%EC%9A%94%EC%95%BD)
  - [메시지 큐](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EB%A9%94%EC%8B%9C%EC%A7%80-%ED%81%90%3F)
  - [인프라] 리소스 사용량 제한 및 큐 적용 방안 탐색
    - [도커 없이 멀티프로세스 + cgroup 사용](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EB%8F%84%EC%BB%A4-%EC%97%86%EC%9D%B4-%EB%A9%80%ED%8B%B0%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4---cgroup-%EC%82%AC%EC%9A%A9)
    - [도커 기반 실행](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EB%8F%84%EC%BB%A4-%EA%B8%B0%EB%B0%98-%EC%8B%A4%ED%96%89)
    - [쿠버네티스 환경](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4-%ED%99%98%EA%B2%BD)
---
## 04. 트러블 슈팅 / 리팩토링
### a. 기능 구현 관련
  - [[트러블 슈팅] 멀티프로세스 도입 테스트 Value is not an object: null](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85%5D-%EB%A9%80%ED%8B%B0%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EB%8F%84%EC%9E%85-%ED%85%8C%EC%8A%A4%ED%8A%B8-Value-is-not-an-object:-null)
  - [[트러블 슈팅][하이라이트 사진 추천] Linear Probing 학습 과정](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85%5D%5B%ED%95%98%EC%9D%B4%EB%9D%BC%EC%9D%B4%ED%8A%B8-%EC%82%AC%EC%A7%84-%EC%B6%94%EC%B2%9C%5D-Linear-Probing-%ED%95%99%EC%8A%B5-%EA%B3%BC%EC%A0%95)
### b. 환경 관련
  - [[리팩토링] mypy를 이용한 타입힌트, 서브 클래스 시그니처 불일치, 타입 불일치 리팩토링](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5B%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81%5D-mypy%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%ED%83%80%EC%9E%85%ED%9E%8C%ED%8A%B8,-%EC%84%9C%EB%B8%8C-%ED%81%B4%EB%9E%98%EC%8A%A4-%EC%8B%9C%EA%B7%B8%EB%8B%88%EC%B2%98-%EB%B6%88%EC%9D%BC%EC%B9%98,-%ED%83%80%EC%9E%85-%EB%B6%88%EC%9D%BC%EC%B9%98-%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81)
  - [[트러블 슈팅] torch 2.5.1 버전 설치 문제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85%5D-torch-2.5.1-%EB%B2%84%EC%A0%84-%EC%84%A4%EC%B9%98-%EB%AC%B8%EC%A0%9C)
  - [[트러블 슈팅] 도커로 서버 실행 시 문제점 파악을 위해 로깅 추가](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85%5D-%EB%8F%84%EC%BB%A4%EB%A1%9C-%EC%84%9C%EB%B2%84-%EC%8B%A4%ED%96%89-%EC%8B%9C-%EB%AC%B8%EC%A0%9C%EC%A0%90-%ED%8C%8C%EC%95%85%EC%9D%84-%EC%9C%84%ED%95%B4-%EB%A1%9C%EA%B9%85-%EC%B6%94%EA%B0%80)
### c. 관련 지식
  - [FastAPI 로깅](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/FastAPI-%EB%A1%9C%EA%B9%85)
---
## 04. 기술 선정 이유
  - [Fast API 사용 이유](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Fast-API-%EC%82%AC%EC%9A%A9-%EC%9D%B4%EC%9C%A0)
## 📦 03. API 설계
- [API 명세 - 구글 시트](https://docs.google.com/spreadsheets/d/1spP9P88Rj7WwetS3SQaXliyv_WitiE8YSmn95qWlQ6A/edit?gid=1878554884#gid=1878554884)
- [모델 API 설계 - 1단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/API-%EC%84%A4%EA%B3%84-%E2%80%90-1%EB%8B%A8%EA%B3%84-%EA%B3%BC%EC%A0%9C)

## 🚀 04. 사용 모델 검토
- [모델 검토 및 추론 성능 최적화 - 2단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EA%B2%80%ED%86%A0-%EB%B0%8F-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)

## ⚙️ 05. 아키텍처
- [이미지 처리(임베딩, 분류, 중복 필터링) 컨테이너](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%B2%98%EB%A6%AC-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88(%EC%9E%84%EB%B2%A0%EB%94%A9,-%ED%83%9C%EA%B9%85,-%EC%A4%91%EB%B3%B5-%ED%95%84%ED%84%B0%EB%A7%81))
- [Fast API 아키텍쳐](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Fast-API-Server-Architecture)
- [서비스 아키텍처 모듈화 - 3단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)
- [서비스 인프라 확장성과 모니터링 설계 - 7단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84)
- [최종 통합 설계 및 회고 - 8단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%B5%9C%EC%A2%85-%ED%86%B5%ED%95%A9-%EC%84%A4%EA%B3%84-%EB%B0%8F-%ED%9A%8C%EA%B3%A0)

## 🧐 06. 적용 여부 검토
- [LangChain 기반 멀티스텝 AI 구현 검토 - 4단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/LangChain-%EA%B8%B0%EB%B0%98-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0(4%EB%8B%A8%EA%B3%84-%EA%B3%BC%EC%A0%9C))
- [RAG 적용 여부 검토 - 5단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/RAG-%EC%A0%81%EC%9A%A9-%EC%84%A4%EA%B3%84(5%EB%8B%A8%EA%B3%84-%EA%B3%BC%EC%A0%9C))
- [MCP 활용 여부 검토 - 6단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/MCP-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84)

## 😰 07. 태스크별 리소스 분배 방안
- [태스크별 리소스 사용량 제한 방안 탐색](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%ED%83%9C%EC%8A%A4%ED%81%AC%EB%B3%84-%EB%A6%AC%EC%86%8C%EC%8A%A4-%EC%A0%9C%ED%95%9C-%EB%B0%A9%EC%95%88)
- [CPU SERVER 인스턴스 검토](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/AI-CPU-SERVER-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EA%B2%80%ED%86%A0)
- [GPU SERVER 인스턴스 검토](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/AI-GPU-SERVER-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EA%B2%80%ED%86%A0)

