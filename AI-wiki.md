# 🌩️ AI Wiki

이 위키는 프로젝트에서 사용될 AI 모델과 서버 구축에 관한 전반적인 내용을 문서화한 공간입니다. 각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.

---
## 👨‍⚖️ 00. 컨벤션
- [AI 컨벤션 상세 페이지]()

## 📐 01. 개발 일정
- 스프린트 백로그에서 가져올게요

## 🧪 02. 필요 기능
- 중복 이미지 필터링
- 저품질 이미지(초점 나간 이미지 등) 필터링
- 카테고리별 이미지 분류
- 카테고리별 하이라이트 사진 추천
- 인물별 이미지 분류
- 썸네일 사진 생성(사진 스타일 변경)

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

