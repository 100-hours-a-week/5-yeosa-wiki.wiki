# 🚀 프로젝트 릴리즈 기록 및 위키 메인 페이지

이 문서는 프로젝트의 각 스프린트 릴리즈 기록을 정리한 메인 페이지입니다.  
아래 릴리즈 링크를 통해 각 단계에서 어떤 작업이 진행되었고, 어떤 인프라/보안/운영 요소가 도입되었는지를 확인할 수 있습니다.

---

## 🗂️ 목차 (Table of Contents)

- [1차 릴리즈 - 단일 인스턴스 기반 MVP](#1차-릴리즈---단일-인스턴스-기반-mvp)
- [2차 릴리즈 - EKS 전환 및 Helm 기반 배포](#2차-릴리즈---eks-전환-및-helm-기반-배포)
- [3차 릴리즈 - 장애 대응 자동화 및 문서화](#3차-릴리즈---장애-대응-자동화-및-문서화)
- [4차 릴리즈 - 운영 최적화 및 리소스 보호](#4차-릴리즈---운영-최적화-및-리소스-보호)

---

## ✅ 릴리즈 요약

| 릴리즈 | 주요 목표 | 핵심 작업 | 완료일 | 링크 |
|--------|-----------|-----------|--------|------|
| **1차 릴리즈** | MVP 기초 기능 배포 | 단일 인스턴스, 기본 모니터링, 로그 수집 | Sprint 4 완료 시점 | [문서 보기](#1차-릴리즈---단일-인스턴스-기반-mvp) |
| **2차 릴리즈** | Kubernetes 전환 | EKS 클러스터 도입, 서비스 이전, Helm 배포 | Sprint 7 완료 시점 | [문서 보기](#2차-릴리즈---eks-전환-및-helm-기반-배포) |
| **3차 릴리즈** | 장애 대응 및 운영 자동화 | 장애 테스트, 복구 시나리오, 운영 문서화 | Sprint 9 완료 시점 | [문서 보기](#3차-릴리즈---장애-대응-자동화-및-문서화) |
| **4차 릴리즈** | 운영 최적화 및 보호 | 비용/성능 최적화, 태깅, 기술 부채 해소 | Sprint 10 완료 시점 | [문서 보기](#4차-릴리즈---운영-최적화-및-리소스-보호) |

---
### 스프린트 10단계 로드맵
# 🗓️ 스프린트 계획 및 주요 작업 정리

| 스프린트 | 주요 목표 | 세부 내용 |
|----------|-----------|-----------|
| **Sprint 1** | 기획 | - 요구사항 정리<br>- MVP 정의 |
| **Sprint 2** | 빅뱅 배포 - 단일 인스턴스 아키텍처 설계| - 빅뱅배포 아키텍처 설계 (1차)<br>- Docker 기반 3-Tier 설계 (2차)<br>- EKS 아키텍처 설계 (3차)<br>- IAM 권한 분리<br>- 도메인 구매<br>- k6 활용하여 병목 지점 파악 및 개선점 분석 |
| **Sprint 3** | 단일 인스턴스 환경 구축 | - 단일 인스턴스 기반 구현 |
| **Sprint 4** | ⭐️ **1차 출시**<br>출시 이후 모니터링 & 로깅 | - Cloud Monitoring(gcp) 도입 트래픽 모니터링<br>- 로그 수집 및 지표 확인<br>- 장애 알람 설정 (Discord) |
| **Sprint 5** | Docker 기반 3-Tier 구축 + CI/CD 구축 | - Docker로 3-Tier 구성<br>- GitHub Actions 또는 CodePipeline 적용<br>- HTTPS 인증서(ACM) 및 도메인 연결(Route53)<br>- S3 버킷 클래스 및 Life Cycle 설정<br>- VPC / 서브넷 네트워크 구축<br>- CI/CD 도입 |
| **Sprint 6** | Docker 구축 테스트 + 보안 강화 | - Docker 도입 후 테스트<br>- SQL Injection 대응 테스트<br>- WAF 및 보안 그룹 최적화<br>- IAM 최소 권한 적용 |
| **Sprint 7** | ⭐️ **2차 출시**<br>출시 후 EKS 도입 (단일 VPC) | - 단일 VPC 내 EKS 클러스터 구축<br>- 기존 서비스 이전<br>- Helm 도입 |
| **Sprint 8** | EKS 멀티 VPC 확장 | - EKS 클러스터 다중 VPC 구축<br>- Transit Gateway 구성 |
| **Sprint 9** | ⭐️ **3차 출시**<br>장애 대응 + 문서화 | - 장애 시나리오 테스트<br>- 자동 복구 설정<br>- 운영 및 복구 문서 작성 |
| **Sprint 10** | ⭐️ **4차 출시**<br>AWS 리소스 보호 + 최적화 | - 리소스 Locking 시스템 구축<br>- 비용 모니터링 및 태깅<br>- 성능 최적화 및 기술 부채 정리 |

---
## 📦 릴리즈 상세

---

## **1차 릴리즈 - 단일 인스턴스 기반 MVP**

- **작업 스프린트 범위:** Sprint 1 ~ Sprint 3
- **릴리즈 시점:** Sprint 4
- **주요 작업:**
    - Big Bang 배포 구조 설계 및 구현
        - VM instance (nginx + springboot + mysql)
        - VM instance (GPU, ai model)
        - VM instance (CPU, ai model)
        - Google Cloud Storage
    - Cloud Monitoring(GCP)을 통한 트래픽 모니터링
    - k6를 활용한 병목 지점 분석 및 최적화
- **아키텍처:** GCE + GCS

➡️ [[1차 릴리즈 상세 페이지](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/1.md)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/1.md)

---

## **2차 릴리즈 - Docker 기반 3-Tier + CI/CD 구축 - 수정 필요**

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

➡️ [[2차 릴리즈 상세 페이지](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/2.md)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/2.md)

---

## **3차 릴리즈 - EKS 전환 및 Helm 기반 배포 - 수정 필요**

- **작업 스프린트 범위:** Sprint 7 ~ Sprint 8
- **릴리즈 시점:** Sprint 9
- **주요 작업:**
    - 단일 VPC 기반 Amazon EKS 클러스터 구축
    - 기존 서비스 Kubernetes로 이전
    - Helm Chart 기반 배포 자동화
    - Transit Gateway 구성, EKS 다중 VPC 확장
- **도입 기술:** EKS, Helm, Ingress-Nginx, ECR, ServiceAccount, TGW

➡️ [[3차 릴리즈 상세 페이지](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/3.md)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/3.md)

---

## **4차 릴리즈 - 운영 최적화 및 리소스 보호 - 수정 필요**

- **작업 스프린트 범위:** Sprint 9
- **릴리즈 시점:** Sprint 10
- **주요 작업:**
    - 비용 최적화를 위한 S3 Lifecycle, EC2 예약 인스턴스 적용
    - 태그 기반 비용 분석 체계화
    - 리소스 잠금(Locking), 기술 부채 정리

➡️ [[4차 릴리즈 상세 페이지](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/4.md)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/releases/4.md)

---

## 🧩 관련 링크

- [전체 인프라 아키텍처 위키](./infra-overview.md)
- [CI/CD 파이프라인 구성](./cicd.md)
- [보안 및 인증 체계](./security.md)
- [기술 스택 및 서비스 목록](./tech-stack.md)
