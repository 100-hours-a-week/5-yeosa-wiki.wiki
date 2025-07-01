# 🌅 프로젝트 릴리즈 기록 및 위키 메인 페이지

이 문서는 프로젝트의 각 스프린트 릴리즈 기록을 정리한 메인 페이지입니다.  
아래 릴리즈 링크를 통해 각 단계에서 어떤 작업이 진행되었고, 어떤 인프라/보안/운영 요소가 도입되었는지를 확인할 수 있습니다.


## 목차 (Table of Contents)

- [1차 릴리즈 - 단일 인스턴스 기반 MVP](#1차-릴리즈---단일-인스턴스-기반-mvp)
- [2차 릴리즈 - Docker 기반 3-Tier](#2차-릴리즈---Docker-기반-3-Tier)
- [3차 릴리즈 - EKS 전환 및 Helm 기반 배포](#3차-릴리즈---EKS-전환-및-Helm-기반-배포)
- [4차 릴리즈 - 운영 최적화 및 리소스 보호](#4차-릴리즈---운영-최적화-및-리소스-보호)

## 단계별 작업
- [[1단계 - Big Bang 방식 수작업 배포]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC)  
- [[2단계 - CI(지속적 통합) 파이프라인 구축]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)<br>
- [[3단계 - CD(지속적 배포) 파이프라인 구축]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-3%EB%8B%A8%EA%B3%84:-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)<br>
- [[4단계 - Docker 컨테이너화 배포]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-4%EB%8B%A8%EA%B3%84:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)  
- [[5단계 - Kubeadm 오케스트레이션]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-5%EB%8B%A8%EA%B3%84-:-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)  
- [[6단계 - Kubernetes(AWS ECS or EKS)기반 배포 자동화]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-6%EB%8B%A8%EA%B3%84-:-Kubernetes(AWS-ECS-or-EKS)%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)

## 기술 도입 이유
### 관련 문서
---
단일 인스턴스

[Proxy Server?](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-Proxy-Serve%3F)<br>

[VPN? IPsec VPN?](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-VPN-%EB%8F%84%EC%9E%85-%EB%B0%8F-IPsec-VPN-%EC%84%A0%ED%83%9D%3F)<br>

[Sentry 연동 및 Discord 알림 설정 보고서](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-Sentry-%EC%97%B0%EB%8F%99-%EB%B0%8F-Discord-%EC%95%8C%EB%A6%BC-%EC%84%A4%EC%A0%95-%EB%B3%B4%EA%B3%A0%EC%84%9C)<br>

[버전 관리 정책 (Semantic Versioning)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-%EB%B2%84%EC%A0%84-%EA%B4%80%EB%A6%AC-%EC%A0%95%EC%B1%85-(Semantic-Versioning)) <br>

[APM 도입 ‐ SigNoz](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-APM-%EB%8F%84%EC%9E%85-%E2%80%90-SigNoz) <br>

[GCP Cloud Armor 보안 정책 구성 보고서](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-GCP-Cloud-Armor-%EB%B3%B4%EC%95%88-%EC%A0%95%EC%B1%85-%EA%B5%AC%EC%84%B1-%EB%B3%B4%EA%B3%A0%EC%84%9C)<br>

[Self‐Hosted Runner & Flyway Migration Documentation](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-Self%E2%80%90Hosted-Runner-&-Flyway-Migration-Documentation)<br>

[GCP서버 자원 자동화 시스템 구축 (with Cloud Function Cloud Build)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-GCP%EC%84%9C%EB%B2%84-%EC%9E%90%EC%9B%90-%EC%9E%90%EB%8F%99%ED%99%94-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95-(with-Cloud-Function---Cloud-Build))<br>

---
3tier

[CDN?](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/CDN%3F)<br>

[Spring Boot 로그 S3 자동 저장 및 Discord 알림 시스템](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-Spring-Boot-%EB%A1%9C%EA%B7%B8-S3-%EC%9E%90%EB%8F%99-%EC%A0%80%EC%9E%A5-%EB%B0%8F-Discord-%EC%95%8C%EB%A6%BC-%EC%8B%9C%EC%8A%A4%ED%85%9C)<br>

[MySQL 재해복구 전략 (Disaster Recovery Strategy)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-DB-%EC%9E%AC%ED%95%B4-%EB%B3%B5%EA%B5%AC-%EC%A0%84%EB%9E%B5)<br>

[MySQL, Bind Mount → Docker Named Volume](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-MySQL,-Bind-Mount-%E2%86%92-Docker-Named-Volume)<br>

[CloudFront S3를 통한 커스텀 도메인 이미지 제공 구성 가이드](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-CloudFront---S3%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%BB%A4%EC%8A%A4%ED%85%80-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%A0%9C%EA%B3%B5-%EA%B5%AC%EC%84%B1-%EA%B0%80%EC%9D%B4%EB%93%9C)<br>

[Fail2Ban 기반 침입 차단 및 Discord 실시간 알림 대응 보고서](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-Fail2Ban-%EA%B8%B0%EB%B0%98-%EC%B9%A8%EC%9E%85-%EC%B0%A8%EB%8B%A8-%EB%B0%8F-Discord-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%95%8C%EB%A6%BC-%EB%8C%80%EC%9D%91-%EB%B3%B4%EA%B3%A0%EC%84%9C)<br>

---
### TroubleShooting

단일 인스턴스

[Sentry set‐commits 오류 트러블슈팅](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud-%E2%80%90-troubleshooting%5D-Sentry-set%E2%80%90commits-%EC%98%A4%EB%A5%98-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)<br>

[GitHub Actions Runner 환경 오동작 트러블슈팅 보고서](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud-%E2%80%90-troubleshooting%5D-GitHub-Actions-Runner-%ED%99%98%EA%B2%BD-%EC%98%A4%EB%8F%99%EC%9E%91-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%B3%B4%EA%B3%A0%EC%84%9C)<br>

---
3tier

[Docker Named Volume 마이그레이션 트러블 슈팅 보고서](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud-%E2%80%90-troubleshooting%5D-Docker-Named-Volume-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-%EB%B3%B4%EA%B3%A0%EC%84%9C)<br>

[Nginx Certbot (Docker 기반) 설정 트러블슈팅](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud-%E2%80%90-trobuleshooting%5D-Nginx---Certbot-(Docker-%EA%B8%B0%EB%B0%98)-%EC%84%A4%EC%A0%95-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)<br>

---
## Test

[GCS Presigned URL vs Multipart](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-GCS---Presigned-URL-vs-Multipart)<br>

[3Tier Max User Load Test](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-3Tier-Max-User-Load-Test)<br>

## 릴리즈 요약

| 릴리즈 | 주요 목표 | 핵심 작업 | 완료일 |
|--------|-----------|-----------|--------|
| **1차 릴리즈** | MVP 기초 기능 배포 | 단일 인스턴스, 기본 모니터링, 로그 수집 | Sprint 3 완료 시점 |
| **2차 릴리즈** | Kubernetes 전환 | EKS 클러스터 도입, 서비스 이전, Helm 배포 | Sprint 6 완료 시점 |
| **3차 릴리즈** | 장애 대응 및 운영 자동화 | 장애 테스트, 복구 시나리오, 운영 문서화 | Sprint 8 완료 시점 |
| **4차 릴리즈** | 운영 최적화 및 보호 | 비용/성능 최적화, 태깅, 기술 부채 해소 | Sprint 9 완료 시점 |

---
# 🙌🏻 릴리즈 상세

### **1차 릴리즈 - 단일 인스턴스 기반 MVP**

- **작업 스프린트 범위:** Sprint 1 ~ Sprint 3
- **릴리즈 시점:** Sprint 4
- **주요 작업:**
    - Big Bang 배포 구조 설계 및 구현
        - VM instance (nginx + springboot + mysql)
        - VM instance (GPU, ai model)
        - VM instance (CPU, ai model)
        - Google Cloud Storage
        - 단일 인스턴스 CI/CD 설계
    - Cloud Monitoring(GCP)을 통한 트래픽 모니터링
    - k6를 활용한 병목 지점 분석 및 최적화
- **아키텍처:** GCE + GCS

➡️ [[1차 릴리즈 상세 페이지](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-1%EC%B0%A8-%EB%A6%B4%EB%A6%AC%EC%A6%88-%E2%80%90-%EB%8B%A8%EC%9D%BC-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EA%B8%B0%EB%B0%98-MVP)]

---

### **2차 릴리즈 - Docker 기반 3-Tier**

- **작업 스프린트 범위:** Sprint 4 ~ Sprint 6
- **릴리즈 시점:** Sprint 7
- **주요 작업:**
    - Docker 기반 3-Tier 아키텍처 설계 및 구성
    - GitHub Actions 또는 CodePipeline을 통한 CI/CD 파이프라인 구축
    - HTTPS 인증서(ACM), 도메인 연결(Route53)
    - S3 정적 파일 저장 및 Life Cycle 구성
    - VPC / Subnet 네트워크 구성
    - SQL Injection 테스트, 보안 그룹 및 IAM 권한 최적화
    - 로그 수집, 장애 감지 알람 설정 (Discord Webhook)
- **도입 기술:** Docker, GitHub Actions, ACM, Route53, S3, IAM

➡️ [[2차 릴리즈 상세 페이지](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-2%EC%B0%A8-%EB%A6%B4%EB%A6%AC%EC%A6%88-%E2%80%90-Docker-%EA%B8%B0%EB%B0%98-3%E2%80%90Tier)]

---

### **3차 릴리즈 - EKS 전환 및 Helm 기반 배포**

- **작업 스프린트 범위:** Sprint 7 ~ Sprint 8
- **릴리즈 시점:** Sprint 9
- **주요 작업:**
    - 단일 VPC 기반 Amazon EKS 클러스터 구축
    - 기존 서비스 Kubernetes로 이전
    - Helm Chart 기반 배포 자동화
    - Transit Gateway 구성, EKS 다중 VPC 확장
- **도입 기술:** EKS, Helm, Ingress-Nginx, ECR, ServiceAccount, TGW

➡️ [[3차 릴리즈 상세 페이지](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/3.md)]

---

### **4차 릴리즈 - 운영 최적화 및 리소스 보호**

- **작업 스프린트 범위:** Sprint 9
- **릴리즈 시점:** Sprint 10
- **주요 작업:**
    - 비용 최적화를 위한 S3 Lifecycle, EC2 예약 인스턴스 적용
    - 태그 기반 비용 분석 체계화
    - 리소스 잠금(Locking), 기술 부채 정리

➡️ [[4차 릴리즈 상세 페이지](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/4.md)]

---

### 🗓️ 스프린트
- [스프린트 10단계 로드맵](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-10%EB%8B%A8%EA%B3%84-%EB%A1%9C%EB%93%9C%EB%A7%B5)
