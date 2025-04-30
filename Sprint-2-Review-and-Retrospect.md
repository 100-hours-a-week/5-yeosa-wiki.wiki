## Sprint 2 Review

| **리뷰 항목** | **내용 (시연 결과물)** | **담당자** | **피드백** | **개선 방향** |
|---------------|--------------------------|------------|-------------|----------------|
| [BE] ERD 설계 | [시연 결과 요약](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/ERD-%EC%84%A4%EA%B3%84)| Gray |기획의 부족함으로 설계 중 ERD로 복귀하는 사건 있었음..| 애자일을 적용하지만 한 과정에 대해서는 완벽하게 돌아보는 습관 가지기 |
| [BE] API 설계 | [시연 결과 요약](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C) | Gray |  |  |
| [BE] 기술선정 | [시연 결과 요약](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0-%EB%B0%8F-%EC%84%A0%EC%A0%95) | Gray | | |
| [AI] API 설계 | [API 설계](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/API-%EC%84%A4%EA%B3%84-%E2%80%90-1%EB%8B%A8%EA%B3%84-%EA%B3%BC%EC%A0%9C)| Noah, Simon | AI 서버가 어디까지 처리하고, 백엔드로부터 어떤 데이터를 받아야 하는지 경계가 모호 | 백엔드와 협의하여 이미지 데이터는 Cloud Storage에 저장 → AI 서버는 URL만 전달받는 구조로 정리 |
| [AI] 모델 검토 및 추론 성능 최적화 | [모델 검토 및 추론 성능 최적화](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EB%AA%A8%EB%8D%B8-%EA%B2%80%ED%86%A0-%EB%B0%8F-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)| Noah, Simon | 사용하고자 하는 모델들의 리소스 사용량이 많다는 것을 체감 | 캐시와 병렬 처리, 스레드 제한 등을 도입하여 최적화 진행 |
| [AI] 아키텍처 설계 | [서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94), [서비스 인프라 확장성을 고려한 아키텍처 설계](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9D%B8%ED%94%84%EB%9D%BC-%ED%99%95%EC%9E%A5%EC%84%B1%EA%B3%BC-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%84%A4%EA%B3%84) | Noah, Simon | 아키텍처를 버전별(v1~v3)로 나눠서 계획하면서, "언제까지 무엇을 구현할지", "어떤 기능은 MVP에 포함/제외되는가"를 구조적으로 정리 | 실제 경험을 해보면서 필요에 따라 단계적으로 발전해 나갈 예정 |
|[Cloud] 단일인스턴스 설계|[1차 릴리즈 - 단일 인스턴스 기반 MVP](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-1%EC%B0%A8-%EB%A6%B4%EB%A6%AC%EC%A6%88-%E2%80%90-%EB%8B%A8%EC%9D%BC-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EA%B8%B0%EB%B0%98-MVP)|aaron, zero|로그, 모니터링, 비용 계산 내용을 추가|재해 복구 및 롤백 전략을 확실하게 수립하여 안정적인 운영을 할 예정|
|[Cloud] Docker 컨테이너화 설계|[Docker 컨테이너화 배포](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-4%EB%8B%A8%EA%B3%84:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)|zero|환경별로 DockerFile 작성하여 배포 자동화 적용, Docker 컨테이너를 통해 배포환경 통일|단순 수동배포에서 서비스에 맞게 Docker 컨테이너를 이용한 CI/CD체계를 설계할 예정|
|[Cloud] Kubernetes 배포자동화 설계|[EKS 기반 배포 자동화 설계](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-6%EB%8B%A8%EA%B3%84-:-Kubernetes(AWS-ECS-or-EKS)%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)|arron|kubeadm으로 온프레미스 상에서 구축한 경험을 토대로 조금 더 자동화 기능이 많은 EKS로 마이그레이션|소수의 인원으로도 안정적인 운영을 할 수 있게 자동화 및 재해 복구 전략 등을 잘 수립할 예정||
|[FE] 기획 선정 문서 작성|[기획 선정 문서](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/FE%E2%80%90-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D-%EC%84%A0%EC%A0%95) |zwen|10일 정도 소모, 탑다운 방식으로 접근하여 난항을 겪음.||
|[FE] 테크 스펙|[테크 스펙](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BFE%5D-%ED%85%8C%ED%81%AC-%EC%8A%A4%ED%8E%99) |zwen|주요 도메인, MVP로 범위를 좁힘 |초안 작성 후 빠른 피드백으로 리팩토링하는 방향 추구할 것|

## Sprint 2 Retrospect
---

### Aaron
#### ✅ Keep
- 업무분담은 굉장히 잘 되어가는 것 같다. 1차의 업무분장 문제가 해결된 듯
#### ❗ Problem
- 정확한 목표감이 부족해서 다른 길로 샌 느낌이 좀 있었다.
#### 🔄 Try
- 비동기 커뮤니케이션이 잘 이루어졌으면 좋겠다.

---

### Zero
#### ✅ Keep
- 파트마다 과제 잘 수행하고 있어 그 분위기가 좋다.
#### ❗ Problem
- 없다
#### 🔄 Try
- 디스코드에서 이야기하는걸 많이 했으면 좋겠다.(비동기 커뮤니케이션)

---

### Noah
#### ✅ Keep
- 스터디 형식으로 각자 공부한 내용 공유하는 시간을 가지는데 좋음
- 모의면접 또한 스터디 위주로 진행중인데 좋다.
- 서로 칭찬을 많이 해줘서 좋다.
#### ❗ Problem
- 없
#### 🔄 Try
- 없

---
### Gray
#### ✅ Keep
- 책임감있게, 안던져주셔서 감사합니다.
- MVP때는 개발 위주이기 때문에 정말 던지지 않기
#### ❗ Problem
- 개인이 계획이 잘 안지켜진 것 같다.
- 너무 딥하게 공부하지 않고 필요한 것만 공부하도록 수정하겠습니다~
#### 🔄 Try
- 비동기 커뮤니케이션(디스코드, 깃허브 프로젝트)

---

### Simon
#### ✅ Keep
- 노아랑 업무분담이 잘 되서 좋다.
- BE, Cloud와 소통이 잘되서 좋다.
#### ❗ Problem
- 건강 챙기자..
#### 🔄 Try
- 비동기 커뮤니케이션 내부적으로 룰을 정하자.(포스트잇)

---

### Zwen
#### ✅ Keep
- 다 좋은 것 같아요 X 4
#### ❗ Problem
- 깃허브 프로젝트를 많이 사용 안한 것 같다.(1단계만 열흘동안 해서 ㅠ)
#### 🔄 Try
- 깃허브 프로젝트를 많이 사용하기
- **즈웬** 건강 많이 챙기기(이틀에 한번 비타민 먹기)