<p>이 페이지는 프로젝트의 <strong>1차 릴리즈(단일 인스턴스 기반 MVP)에 관한 전반적인 내용을 문서화한 페이지입니다.</strong></p>
<p>각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.</p>
<hr>
<h2><strong>과제 (설계) </strong></h2>
<p>

[[1단계 - Big Bang 방식 수작업 배포]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC)  
[[2단계 - CI(지속적 통합) 파이프라인 구축]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)<br>
[[3단계 - CD(지속적 배포) 파이프라인 구축]](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Cloud-%EA%B3%BC%EC%A0%9C-3%EB%8B%A8%EA%B3%84:-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)<br>

<hr>
<h2> 🐈 기술 선정 배경 </h2>

- S3 도입: [이미지 업로드 성능 비교](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%97%85%EB%A1%9C%EB%93%9C-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90-%E2%80%93-Multipart-vs-Presigned-URL---GCS)  
- Nginx 도입: [Proxy Server 사용 이유 및 Nginx 선정 이유](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Proxy-Server-%EC%82%AC%EC%9A%A9-%EC%9D%B4%EC%9C%A0-%EB%B0%8F-Nginx-%EC%84%A0%EC%A0%95-%EC%9D%B4%EC%9C%A0)

<h2><strong>📐 01. 아키텍처 개요</strong></h2>
<p><strong>시스템 구성도</strong></p>
<ul>
<li>VM instance (nginx + springboot + mysql)</li>
<li>VM instance (GPU, ai model)</li>
<li>VM instance (CPU, ai model)</li>
<li>Google Cloud Storage</li>
</ul>
<p>

![433805989-31ce0e81-769f-4674-aced-e5ae8c8c1e57](https://github.com/user-attachments/assets/61385f72-3edd-44f5-9eed-983da2630589)

</p>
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

<h2><strong>🧪 02. 환경 구성</strong></h2>
<p><strong>환경 구분</strong></p>

환경 | 목적 | 특징
-- | -- | --
Dev | 개발용 | 개발
Prod | 실제 서비스 | 실제 운영

## **🔒 03. 보안 설계**

**IAM 정책**

- 최소 권한 원칙 (Least Privilege)
- Role 기반 접근 제어 (RBAC)
- 외부 요청의 진입점인 Nginx에 대해 접근 제어

## **💥 04. 재해 복구 및 백업**

**복구 전략**

- RTO(장애 발생 시 시스템을 **원 상태로 복원**하는데 소요되는 지연 시간)
    - 1시간 내
- RPO(장애 발생 시 **어느 시점으로 백업**할 지 결정하게 될 지표)
    - 5분 내

**백업 구성**

- X


## **🛠️ 05. 운영 가이드**

**신규 서비스 배포**

1. GitHub PR 생성
2. 리뷰 및 머지
3. VM 인스턴스 접근 후 git pull
4. 서비스 중단
5. 새로 빌드한 파일로 서버 재빌드

## **🧰 06. 사용 도구 및 버전**

| 역할 | 머신 타입 | 사양 | 예상 월 요금 |
| --- | --- | --- | --- |
| Web 서버 (Nginx + React + Spring Boot) | `e2-standard-4` | 4vCPU / 16GB RAM | 약 $106.56 |
| AI CPU 서버 | `e2-medium` | 2vCPU / 4GB RAM | 약 $24.19 |
| AI GPU 서버 | `n1-standard-4 + NVIDIA T4` | 4vCPU / 15GB RAM + 1 GPU | 약 $247.92 |

## **🧾 07. GCP 비용 정리 (예상 총합: **$249.11** / 약 **34만 원**)**

### FE + BE + DB 인스턴스 (웹/백엔드/DB 서버)

| 자원 항목 | 설명 | 사용량 | 가격 (USD) |
| --- | --- | --- | --- |
| E2 vCPU | 서울 리전에서 vCPU 사용 | 540시간 | $15.13 |
| E2 메모리 | RAM 사용량 (GB-시간 기준) | 2160GB-시간 | $8.08 |
| 영구 디스크 | SSD 디스크 (Balanced PD) 용량 | 50GB | $6.50 |
| **소계** |  |  | **$29.71** |

### AI 서버 (CPU 서버)

| 자원 항목 | 설명 | 사용량 | 가격 (USD) |
| --- | --- | --- | --- |
| E2 vCPU | vCPU 사용 | 1080시간 | $30.27 |
| E2 메모리 | RAM 사용 | 4320GB-시간 | $16.15 |
| 영구 디스크 | SSD 디스크 용량 | 30GB | $3.90 |
| **소계** |  |  | **$50.32** |

### AI 서버 (GPU 서버)

| 자원 항목 | 설명 | 사용량 | 가격 (USD) |
| --- | --- | --- | --- |
| N1 vCPU | vCPU 사용 | 1068시간 | $43.38 |
| N1 메모리 | RAM 사용 | 4005GB-시간 | $21.70 |
| NVIDIA T4 GPU | GPU 사용 | 267시간 | $98.79 |
| 영구 디스크 | HDD 디스크 용량 | 100GB | $5.20 |
| **소계** |  |  | **$169.07** |

총합: **$249.11 (약 34만 원/월)**

**📎 참고 링크**