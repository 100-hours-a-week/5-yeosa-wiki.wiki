<p>이 페이지는 프로젝트의 <strong>1차 릴리즈(단일 인스턴스 기반 MVP)에 관한 전반적인 내용을 문서화한 페이지입니다.</strong></p>
<p>각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.</p>
<hr>
<h2><strong>과제</strong></h2>
<p>
## 과제

[[1단계 - Big Bang 방식 수작업 배포]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-%E2%80%90-1%EB%8B%A8%EA%B3%84)  
[2단계 - Docker 기반 3-Tier 구축]  
[3단계 - EKS 기반 마이그레이션]

<hr>
<h2>🐈기술 선정 배경</h2>
<p>S3 도입 - <a href="https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%97%85%EB%A1%9C%EB%93%9C-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90-%E2%80%93-Multipart-vs-Presigned-URL---GCS">이미지 업로드 성능 비교</a>
Nginx 도입 - <a href="https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Proxy-Server-%EC%82%AC%EC%9A%A9-%EC%9D%B4%EC%9C%A0-%EB%B0%8F-Nginx-%EC%84%A0%EC%A0%95-%EC%9D%B4%EC%9C%A0">https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Proxy-Server-사용-이유-및-Nginx-선정-이유</a>)</p>
<h2><strong>📐 01. 아키텍처 개요</strong></h2>
<p><strong>시스템 구성도</strong></p>
<ul>
<li>VM instance (nginx + springboot + mysql)</li>
<li>VM instance (GPU, ai model)</li>
<li>VM instance (CPU, ai model)</li>
<li>Google Cloud Storage</li>
</ul>
<p><img src="attachment:b11cdc37-558e-4cb5-8e52-57f0ef496dda:image.png" alt="image.png"></p>
<p><strong>네트워크 구성</strong></p>
<ul>
<li>단일 VPC</li>
<li>Public Subnet</li>
</ul>
<p><strong>서비스 흐름</strong></p>
<ol>
<li>사용자가 웹 브라우저에서 서비스에 접속하면, <strong>HTTP 요청이 GCP의 CPU 인스턴스에 있는 Nginx로 전달</strong></li>
<li>Nginx는 리버스 프록시 역할을 하며, React로 구성된 <strong>프론트엔드 애플리케이션을 서비스</strong></li>
<li>사용자가 이미지를 업로드하려고 하면, React는 백엔드(Spring Boot)에 <strong>Cloud Storage에 직접 업로드할 수 있는 Presigned URL 요청</strong>을 보냄</li>
<li>백엔드는 해당 요청을 받아 GCP의 Cloud Storage용 <strong>Presigned URL을 생성하여 React에 전달</strong></li>
<li>React는 전달받은 URL을 통해 Cloud Storage에 이미지를 직접 업로드</li>
<li>이미지가 업로드되면, Spring Boot는 그 이미지의 URL, 업로드 시간, 유저 정보 등 <strong>메타데이터를 MySQL DB에 저장</strong></li>
<li><strong>Spring Boot → AI Server 연동</strong></li>
</ol>
<ul>
<li>저장된 이미지 정보가 AI Server로 전달되어,
<ul>
<li>
<p>GPU 인스턴스에서는 <strong>썸네일 생성 AI</strong>가 실행되고</p>
</li>
<li>
<p>CPU 인스턴스에서는 <strong>이미지 분류 AI</strong>가 실행됨</p>
<p>→ 이 분석 결과가 다시 Spring Boot로 전달됨.</p>
</li>
</ul>
</li>
</ul>
<ol>
<li>AI 결과(분류/태그/썸네일 정보 등)는 DB에 <strong>메타데이터로 다시 저장되거나 갱신</strong></li>
</ol>
<hr>
<h2><strong>🧪 02. 환경 구성</strong></h2>
<p><strong>환경 구분</strong></p>

환경 | 목적 | 특징
-- | -- | --
Dev | 개발용 | 개발
Prod | 실제 서비스 | 실제 운영


<hr>
<p><strong>📎 참고 링크</strong></p>
<!-- notionvc: 37fe9435-5242-4e9e-a826-89953e5e60ef -->이 페이지는 프로젝트의 **1차 릴리즈(단일 인스턴스 기반 MVP)에 관한 전반적인 내용을 문서화한 페이지입니다.**

각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.

---

## **과제**

**[[1단계 - Big Bang 방식 수작업 배포](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/1%EC%B0%A8-%EB%A6%B4%EB%A6%AC%EC%A6%88-%E2%80%90-%EB%8B%A8%EC%9D%BC-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EA%B8%B0%EB%B0%98-MVP/**%3Chttps://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-%E2%80%90-1%EB%8B%A8%EA%B3%84%3E)](**https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-%E2%80%90-1%EB%8B%A8%EA%B3%84)

[2단계]

[3단계]

---

## 🐈기술 선정 배경

S3 도입 - [[이미지 업로드 성능 비교](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%97%85%EB%A1%9C%EB%93%9C-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90-%E2%80%93-Multipart-vs-Presigned-URL---GCS)](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%97%85%EB%A1%9C%EB%93%9C-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90-%E2%80%93-Multipart-vs-Presigned-URL---GCS)
Nginx 도입 - https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Proxy-Server-%EC%82%AC%EC%9A%A9-%EC%9D%B4%EC%9C%A0-%EB%B0%8F-Nginx-%EC%84%A0%EC%A0%95-%EC%9D%B4%EC%9C%A0) 

## **📐 01. 아키텍처 개요**

**시스템 구성도**

- VM instance (nginx + springboot + mysql)
- VM instance (GPU, ai model)
- VM instance (CPU, ai model)
- Google Cloud Storage

![image.png](attachment:b11cdc37-558e-4cb5-8e52-57f0ef496dda:image.png)

**네트워크 구성**

- 단일 VPC
- Public Subnet

**서비스 흐름**

1. 사용자가 웹 브라우저에서 서비스에 접속하면, **HTTP 요청이 GCP의 CPU 인스턴스에 있는 Nginx로 전달**
2. Nginx는 리버스 프록시 역할을 하며, React로 구성된 **프론트엔드 애플리케이션을 서비스**
3. 사용자가 이미지를 업로드하려고 하면, React는 백엔드(Spring Boot)에 **Cloud Storage에 직접 업로드할 수 있는 Presigned URL 요청**을 보냄
4. 백엔드는 해당 요청을 받아 GCP의 Cloud Storage용 **Presigned URL을 생성하여 React에 전달**
5. React는 전달받은 URL을 통해 Cloud Storage에 이미지를 직접 업로드
6. 이미지가 업로드되면, Spring Boot는 그 이미지의 URL, 업로드 시간, 유저 정보 등 **메타데이터를 MySQL DB에 저장**
7. **Spring Boot → AI Server 연동** 
- 저장된 이미지 정보가 AI Server로 전달되어,
    - GPU 인스턴스에서는 **썸네일 생성 AI**가 실행되고
    - CPU 인스턴스에서는 **이미지 분류 AI**가 실행됨
        
        → 이 분석 결과가 다시 Spring Boot로 전달됨.
        
1. AI 결과(분류/태그/썸네일 정보 등)는 DB에 **메타데이터로 다시 저장되거나 갱신**

---

## **🧪 02. 환경 구성**

**환경 구분**

| **환경** | **목적** | **특징** |
| --- | --- | --- |
| Dev | 개발용 | 개발 |
| Prod | 실제 서비스 | 실제 운영 |

---

## **🔒 03. 보안 설계**

**IAM 정책**

- 최소 권한 원칙 (Least Privilege)
- Role 기반 접근 제어 (RBAC)
- 외부 요청의 진입점인 Nginx에 대해 접근 제어

---

## **💥 04. 재해 복구 및 백업**

**복구 전략**

- RTO(장애 발생 시 시스템을 **원 상태로 복원**하는데 소요되는 지연 시간)
    - 1시간 내
- RPO(장애 발생 시 **어느 시점으로 백업**할 지 결정하게 될 지표)
    - 5분 내

**백업 구성**

- X

---

## **🛠️ 05. 운영 가이드**

**신규 서비스 배포**

1. GitHub PR 생성
2. 리뷰 및 머지
3. VM 인스턴스 접근 후 git pull
4. 서비스 중단
5. 새로 빌드한 파일로 서버 재빌드

---

## **🧰 06. 사용 도구 및 버전**

| 역할 | 머신 타입 | 사양 | 예상 월 요금 |
| --- | --- | --- | --- |
| Web 서버 (Nginx + React + Spring Boot) | `e2-standard-4` | 4vCPU / 16GB RAM | 약 $106.56 |
| AI CPU 서버 | `e2-medium` | 2vCPU / 4GB RAM | 약 $24.19 |
| AI GPU 서버 | `n1-standard-4 + NVIDIA T4` | 4vCPU / 15GB RAM + 1 GPU | 약 $247.92 |

---

**📎 참고 링크**