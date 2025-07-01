## **1. 문서 개요**

- **작성자**: 이유성
- **작성일**: 2025-06-28
- **프로젝트 ID**: dev-ongi-3-tier
- **적용 대상 도메인**: dev.ongi.today, ongi.today
- **목적**
    - Cloud SQL에 대한 안전한 인증 방식 확보와 GitHub Actions의 비공개 자원 접근을 위해 **Cloud SQL Auth Proxy** 및 **Self-hosted Runner** 환경을 통합 구성함.
    - GCP VM 한 대에서 DB 프록시 기능과 CI/CD 실행 환경을 함께 운영하여 **운영 복잡도를 낮추고 보안을 강화**함.
    - 본 문서는 구축 목적, 절차, 주요 설정, 트러블슈팅 및 개선 사항을 포함한 **운영 사례 보고서**로 활용됨.

---

## **2. 도입 배경**

### **2.1 Cloud SQL Auth Proxy 선택 배경**

| **항목** | **내용** |
| --- | --- |
| 문제 | Cloud SQL에 퍼블릭 IP를 열 경우 보안 위협 증가. 인증 및 IP 화이트리스트 관리 어려움 |
| 필요성 | IAM 기반 인증, 프라이빗 네트워크 내 접근, 인증 키 자동 갱신 구조 필요 |
| 대안 | VPC 피어링은 구성 복잡, 퍼블릭 접근은 위험 부담 존재 |
- **Cloud SQL Auth Proxy**는 Google IAM 기반 인증과 TLS 터널링을 통해 **DB 인스턴스를 외부에 노출하지 않고** 안전하게 접근 가능.
- 프록시가 127.0.0.1 포트에 바인딩되므로 Spring Boot 등 애플리케이션은 **로컬 DB로 간주하고 단순하게 연결 가능**.

### **2.2 GitHub Self-hosted Runner 선택 배경**

| **항목** | **내용** |
| --- | --- |
| 문제 | GitHub Hosted Runner는 GCP VPC 내부 DB에 접근 불가 |
| 필요성 | CloudSQL 접근이 가능한 프라이빗 네트워크 상 Runner 환경 필요 |
| 장점 | 도구 커스터마이징 가능, 비용 절감, VPC 자원 접근 허용 |
- Cloud SQL Proxy와 동일 VM에 Runner 설치 → **비용 최소화 + 프라이빗 접근 가능 + 통합 관리 용이**
- Flyway, Docker, gcloud 등 커맨드라인 도구를 자유롭게 설치 가능

---

## **3. 기술 구성 요약**

| **구성 요소** | **역할** | **설명** |
| --- | --- | --- |
| GCP VM (Ubuntu 22.04) | 실행 환경 | Cloud SQL Proxy + GitHub Runner 통합 |
| Cloud SQL Auth Proxy | DB 보안 연결 | 서비스 계정 + Secret Manager를 통해 IAM 인증 |
| GitHub Self-hosted Runner | CI/CD 실행 | VPC 내부에서 CloudSQL 접근 가능한 환경 제공 |
| Secret Manager | 키 관리 | 서비스 계정 키를 안전하게 보관하고 systemd에서 자동 불러오기 |
| systemd | 데몬 실행 | cloud-sql-proxy.service 및 runner.service 자동 실행 관리 |

---

## **4. 구축 절차 요약**

- 아키텍처
    
    ![스크린샷 2025-06-28 오후 7.31.36.png](attachment:4f3559c6-3580-4ae2-b6ec-58fcb903ce5c:스크린샷_2025-06-28_오후_7.31.36.png)
    

### **4.1 VM 인스턴스 생성**

```
gcloud compute instances create prod-cloudsql-proxy \
  --zone asia-northeast3-c \
  --machine-type e2-medium \
  --tags prod-proxy \
  --scopes https://www.googleapis.com/auth/cloud-platform \
  --image-family ubuntu-2204-lts \
  --image-project ubuntu-os-cloud
```

- 퍼블릭 IP 부여됨 (방화벽은 22번 포트만 허용)
- cloud-platform 범위로 모든 GCP API 접근 가능

### **4.2 Secret Manager 설정**

- 서비스 계정 생성 및 JSON 키 발급
- gcloud secrets create를 통해 Secret Manager에 저장
- Secret에 runner 서비스 계정이 접근 가능하도록 IAM 바인딩

---

## **5. Cloud SQL Auth Proxy 구성**

### **설치 및 systemd 구성**

- 바이너리 설치:

```
sudo curl -Lo /usr/local/bin/cloud_sql_proxy https://dl.google.com/cloudsql/cloud_sql_proxy.linux.amd64
sudo chmod +x /usr/local/bin/cloud_sql_proxy
```

- systemd 유닛파일:

```
[Service]
ExecStartPre=/bin/sh -c 'gcloud secrets versions access latest --secret=sa-key > /etc/cloud-sql-proxy/sa-key.json'
ExecStart=/usr/local/bin/cloud_sql_proxy \
  -instances=dev-ongi-3-tier:asia-northeast3:prod-ongi-cloudsql=tcp:5432 \
  -credential_file=/etc/cloud-sql-proxy/sa-key.json
```

- 서비스 등록 및 실행:

```
sudo systemctl daemon-reload
sudo systemctl enable --now cloud-sql-proxy.service
```

---

## **6. GitHub Actions Runner 구성**

### **Runner 설치 및 등록**

```
mkdir -p ~/actions-runner && cd ~/actions-runner
curl -LO https://github.com/actions/runner/releases/download/v2.325.0/actions-runner-linux-x64-2.325.0.tar.gz
tar xzf actions-runner-linux-x64-2.325.0.tar.gz
```

- Runner 등록:

```
./config.sh --unattended \
  --url https://github.com/100-hours-a-week/5-yeosa-ongi-be \
  --token <PROD_TOKEN> \
  --labels self-hosted,linux,x64,prod
```

- systemd 유닛파일 생성:

```
[Service]
WorkingDirectory=/home/ubuntu/actions-runner
ExecStart=/home/ubuntu/actions-runner/run.sh --startuptype service
```

- 실행:

```
sudo ./svc.sh install
sudo ./svc.sh start
```

---

## **7. 테스트 및 검증**

| **항목** | **방법** | **결과** |
| --- | --- | --- |
| Cloud SQL 연결 | `ss -tln | grep 5432` |
| Runner 정상 동작 | GitHub UI → Settings → Actions → Runners | 등록된 prod-cloudsql-proxy 확인 |
| 워크플로우 테스트 | runs-on: [self-hosted, prod] | 지정된 러너에서 Job 실행됨 |
| 로그 확인 | journalctl -u cloud-sql-proxy.service -f | DB 연결 로그 출력 확인 가능 |

---

## **8. 트러블슈팅 및 해결 사례**

| **증상** | **원인** | **해결 방법** |
| --- | --- | --- |
| 404 Error: Proxy 실행 실패 | 잘못된 인스턴스 경로 | GCP 콘솔에서 CloudSQL 인스턴스 경로 재확인 |
| SecretManager 접근 실패 | IAM 권한 누락 | roles/secretmanager.secretAccessor 바인딩 필요 |
| Runner 실행 실패 | 중복 등록 또는 잘못된 Token | ./config.sh remove 후 재등록 |
| DB 연결 실패 | VPC 경로 누락 | 라우팅 테이블 및 방화벽 규칙 확인 필요 |
| systemd 실패 | run.sh 경로 불일치 | ExecStart 경로 확인 및 퍼미션 설정 재확인 |

---

## **9. 운영 개선 및 권장 사항**

- **레벨별 레이블 지정**: dev / prod 환경에 따라 Runner 레이블 구분
- **SecretManager 연동 유지**: 서비스 계정 키 직접 저장 지양, SecretManager 기반 관리 유지
- **Startup 자동화**: VM 재시작 시 자동 부팅을 위한 systemd enable 필수
- **CI/CD 배포 전략 최적화**:
    - DB 마이그레이션용 Job은 prod Runner에서만 실행
    - 테스트 Job은 dev Runner에서만 실행

---

## **10. 결론**

1. **보안 강화**
    - DB 퍼블릭 IP 미노출, IAM 인증 기반의 Cloud SQL 접속
    - 비인가 접근 및 키 유출 위험 최소화 (Secret Manager 연동)
2. **CI/CD 유연성 확보**
    - VPC 내부 자원(CloudSQL 등)에 접근 가능한 자체 러너 구성
    - Runner 환경을 원하는 대로 구성 가능 (Flyway, Docker, Gcloud 등)
3. **운영 비용 절감**
    - GitHub Hosted Runner 사용량 감소
    - CloudSQL Proxy와 Runner 통합 운영으로 VM 수 최소화
4. **확장성 확보**
    - 레이블 기반 환경 분리(dev/prod)
    - 추후 VM → Kubernetes Pod로 전환 가능성 고려한 구조

---

## **11. 향후 계획**

| **항목** | **계획** |
| --- | --- |
| Runner 자동화 | cloud-init 또는 ansible로 VM 생성시 자동 설치 |
| 키 분리 운영 | dev/prod 서비스 계정 및 Secret 분리로 권한 최소화 |
| 비용 최적화 | 러너 VM 예약 인스턴스 또는 Spot 인스턴스 적용 검토 |
| 보안 강화 | IAM 조건부 액세스, 로그 알림, 내부 HTTPS 통신 적용 검토 |