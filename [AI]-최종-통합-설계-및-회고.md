# 🏙️ 아키텍처 다이어그램
![ai_clowd_architecture](https://github.com/user-attachments/assets/32dd0f00-2164-4e6e-9ac5-d9ec57ce3a09)

# 📌 개요

이 아키텍처는 GCP 기반 AI 이미지 처리 서비스의 전체 구성을 나타낸다.

주요 기능:

- 이미지 업로드 수신 및 처리 (FastAPI)
- AI 기반 임베딩, 중복 필터링, 하이라이트 분류
- Stable Diffusion을 통한 스타일 변환
- Gemini API 연동 프롬프트 생성
- Redis 기반 메시지 큐 및 중앙 캐시
- Prometheus-Grafana 기반 모니터링

---

# 세부 내용 및 평가

- [컴포넌트별 도입 이유와 효과](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8%EB%B3%84-%EB%8F%84%EC%9E%85-%EC%9D%B4%EC%9C%A0%EC%99%80-%ED%9A%A8%EA%B3%BC)
- [서비스 구성요소 간 연동 흐름](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B5%AC%EC%84%B1%EC%9A%94%EC%86%8C-%EA%B0%84-%EC%97%B0%EB%8F%99-%ED%9D%90%EB%A6%84)
- [단계별 설계를 통한 아키텍처 진화 요약]()
- [완성된 시스템의 성능/품질 평가]()
- [아키텍처 종합 평가]()
- [개선 아이디어 및 확장 계획]()

# 회고
- [단계별 설계 회고]()
- [전체 프로젝트 설계 회고]()