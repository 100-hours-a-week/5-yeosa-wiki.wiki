## 아키텍처
![ai_clowd_architecture](https://github.com/user-attachments/assets/8b7a4ac1-7125-440a-bd34-da58fcd0a84f)

## 사용한 인프라 기술 및 컴퓨팅 자원

### ☁️ 클라우드 플랫폼: Google Cloud Platform (GCP)

| 항목 | 설명 |
| --- | --- |
| **VPC** | GCP 내부 프라이빗 네트워크, 모든 인스턴스는 내부 IP로 통신 |
| **Managed Instance Group** | FastAPI 서버 자동 확장을 위한 VM 그룹 |
| **Compute Engine** | 각 서비스(FastAPI, Redis, Nginx, Monitoring 등) 실행 |
| **GPU Compute Engine** | Stable Diffusion 전용 T4 인스턴스 구성 |
| **Cloud Storage (GCS)** | 이미지 저장소 |

### VM 사양 및 컨테이너 구성

| 컴포넌트 | 사양 | 설명 |
| --- | --- | --- |
| **FastAPI 서버 (MIG)** | `n2d-standard-4` (4 vCPU, 16 GB RAM) | 메인 서버, Redis 포함 |
| **Stable Diffusion 서버** | `2 vCPU, 4 GB RAM, 1 x T4 GPU (≥ 4GB VRAM), 50GB SSD` | 이미지 스타일 변환 전용 |
| **Nginx 서버** | `e2-standard-2` (2 vCPU, 8 GB RAM) | 클라이언트 요청을 FastAPI로 리버스 프록시 |
| **Monitoring 서버** | `e2-micro` (1 vCPU, 1 GB) | Prometheus + Grafana + AlertManager 실행 |

### 컨테이너 환경: Docker 기반

- 모든 서비스는 Docker 컨테이너로 배포
- 주요 구성:
    - `fastapi`
    - `redis`
    - `stable-diffusion-webui`
    - `node_exporter`, `redis_exporter`
    - `prometheus`, `grafana`, `alertmanager`

## 네트워크 구조 및 라우팅

| 구성 요소 | 설명 |
| --- | --- |
| **Nginx** | L7 reverse proxy, 클라이언트 요청을 FastAPI로 포워딩 |
| **GCS** | 이미지 업로드/조회 사용 |
| **Internal IP 통신** | GCP VPC 내부 통신으로 보안 + 비용 최적화 |

## 추가 내용

- [오토스케일링 구성 및 정책](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%98%A4%ED%86%A0%EC%8A%A4%EC%BC%80%EC%9D%BC%EB%A7%81-%EA%B5%AC%EC%84%B1)
- [모니터링 및 알림 체계](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%B0%8F-%EC%95%8C%EB%A6%BC-%EC%B2%B4%EA%B3%84)
- [이미지 로딩 부하 테스트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%A1%9C%EB%94%A9-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)
- [이 설계가 팀 서비스의 향후 성장과 안정적 운영에 어떻게 기여하는가?](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%9D%B4-%EC%84%A4%EA%B3%84%EA%B0%80-%ED%8C%80-%EC%84%9C%EB%B9%84%EC%8A%A4%EC%9D%98-%ED%96%A5%ED%9B%84-%EC%84%B1%EC%9E%A5%EA%B3%BC-%EC%95%88%EC%A0%95%EC%A0%81-%EC%9A%B4%EC%98%81%EC%97%90-%EC%96%B4%EB%96%BB%EA%B2%8C-%EA%B8%B0%EC%97%AC%ED%95%98%EB%8A%94%EA%B0%80%3F)

## 주요 검토 사안
- [로드밸런서 도입 검토](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EB%A1%9C%EB%93%9C%EB%B0%B8%EB%9F%B0%EC%84%9C-%EB%8F%84%EC%9E%85-%EA%B2%80%ED%86%A0)
- [여러 인스턴스에서 Gemini API 요청이 동시에 나가면, NAT 게이트웨이에서 병목이 발생하지 않을까?](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%97%AC%EB%9F%AC-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4%EC%97%90%EC%84%9C-Gemini-API-%EC%9A%94%EC%B2%AD%EC%9D%B4-%EB%8F%99%EC%8B%9C%EC%97%90-%EB%82%98%EA%B0%80%EB%A9%B4,-NAT-%EA%B2%8C%EC%9D%B4%ED%8A%B8%EC%9B%A8%EC%9D%B4%EC%97%90%EC%84%9C-%EB%B3%91%EB%AA%A9%EC%9D%B4-%EB%B0%9C%EC%83%9D%ED%95%98%EC%A7%80-%EC%95%8A%EC%9D%84%EA%B9%8C%3F)
- [여러 인스턴스에서 동시에 GPU 스타일 변환 요청이 발생하면, GPU 서버에 과도한 부하가 집중되어 병목이 생기지 않을까?](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EC%97%AC%EB%9F%AC-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4%EC%97%90%EC%84%9C-%EB%8F%99%EC%8B%9C%EC%97%90-GPU-%EC%8A%A4%ED%83%80%EC%9D%BC-%EB%B3%80%ED%99%98-%EC%9A%94%EC%B2%AD%EC%9D%B4-%EB%B0%9C%EC%83%9D%ED%95%98%EB%A9%B4,-GPU-%EC%84%9C%EB%B2%84%EC%97%90-%EA%B3%BC%EB%8F%84%ED%95%9C-%EB%B6%80%ED%95%98%EA%B0%80-%EC%A7%91%EC%A4%91%EB%90%98%EC%96%B4-%EB%B3%91%EB%AA%A9%EC%9D%B4-%EC%83%9D%EA%B8%B0%EC%A7%80-%EC%95%8A%EC%9D%84%EA%B9%8C%3F)
- [FastAPI 서버가 사용하는 임베딩 캐시와 GPU 요청 메시지 큐를 Backend Redis에 함께 올려도 될까?](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-FastAPI-%EC%84%9C%EB%B2%84%EA%B0%80-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EC%9E%84%EB%B2%A0%EB%94%A9-%EC%BA%90%EC%8B%9C%EC%99%80-GPU-%EC%9A%94%EC%B2%AD-%EB%A9%94%EC%8B%9C%EC%A7%80-%ED%81%90%EB%8F%84-Backend-%EC%84%9C%EB%B2%84%EC%99%80-%EA%B0%99%EC%9D%80-Redis%EC%97%90-%ED%95%A8%EA%BB%98-%EC%98%AC%EB%A0%A4%EB%8F%84-%EB%90%A0%EA%B9%8C%3F)