# 🌩️ AI Wiki

이 위키는 프로젝트에서 사용될 AI 모델과 서버 구축에 관한 전반적인 내용을 문서화한 공간입니다. 각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.

---

## 📐 01. 개발 일정
- 스프린트 백로그에서 가져올게요

## 🧪 02. 필요 기능
- 카테고리별 이미지 분류
- 중복 이미지 필터링

## 🚀 03. 사용 모델 검토
- 카테고리 분류(CLIP vs RAM++)
  - [모델 개요 및 비교](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%B2%98%EB%A6%AC-%EB%AA%A8%EB%8D%B8-%EA%B0%9C%EC%9A%94(CLIP,-RAM-))
  - [성능 테스트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%B2%98%EB%A6%AC-%EB%AA%A8%EB%8D%B8-%EC%84%B1%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8(CLIP,-RAM))
  - [병목 요소 식별](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%B2%98%EB%A6%AC-%EB%AA%A8%EB%8D%B8-%EB%B3%91%EB%AA%A9-%EC%9A%94%EC%86%8C-%EC%8B%9D%EB%B3%84)
  - [최적화 전략](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%B2%98%EB%A6%AC-%EB%AA%A8%EB%8D%B8-%EC%B5%9C%EC%A0%81%ED%99%94-%EC%A0%84%EB%9E%B5)

- 하이라이트 사진 추천
  - [CLIP 모델 활용 근거](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%ED%95%98%EC%9D%B4%EB%9D%BC%EC%9D%B4%ED%8A%B8-%EC%8A%A4%EC%BD%94%EC%96%B4%EC%97%90-CLIP%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%A0-%EC%88%98-%EC%9E%88%EB%8B%A4%3F)

- 얼굴 인식
  - [모델 개요 및 비교](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B8%EB%AC%BC-%EB%B6%84%EB%A5%98-%EB%AA%A8%EB%8D%B8-%EC%84%B1%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8(face%E2%80%90recognition,-insightFace,-clip))
  - [리소스 사용량]()

- 스타일 변환
  - [리소스 사용량]()

## 📦 04. API 설계
- [API 명세 - 구글 시트](https://docs.google.com/spreadsheets/d/1spP9P88Rj7WwetS3SQaXliyv_WitiE8YSmn95qWlQ6A/edit?gid=1878554884#gid=1878554884)
- [모델 API 설계 - 1단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/API-%EC%84%A4%EA%B3%84-%E2%80%90-1%EB%8B%A8%EA%B3%84-%EA%B3%BC%EC%A0%9C)

## ⚙️ 05. 아키텍처
- [이미지 처리(임베딩, 분류, 중복 필터링) 컨테이너](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%B2%98%EB%A6%AC-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88(%EC%9E%84%EB%B2%A0%EB%94%A9,-%ED%83%9C%EA%B9%85,-%EC%A4%91%EB%B3%B5-%ED%95%84%ED%84%B0%EB%A7%81))
- [Fast API 아키텍쳐](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Fast-API-Server-Architecture)
- [서비스 아키텍처 모듈화 - 3단계 과제](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%84%A4%EA%B3%84-%EC%A2%85%ED%95%A9-%E2%80%90-3%EB%8B%A8%EA%B3%84-%EA%B3%BC%EC%A0%9C)

## 👨‍⚖️ 06. 컨벤션
- [AI 컨벤션 상세 페이지]()