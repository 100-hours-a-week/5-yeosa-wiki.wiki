# **프로젝트 인프라 기술 도입 보고서**

## **1. 문서 개요**

- **작성자**: aaron.lee(이유성)/클라우드
- **작성일**: 2025-06-22
- **목적**
    - 본 문서는 GCP 환경에서 Cloud Function, Cloud Build, Cloud Scheduler, Discord Webhook을 연계하여 자원 제어를 자동화한 구성 사례를 공유함으로써, 운영 편의성과 비용 절감 효과를 도출하고, 향후 확장 방향 수립에 참고 자료로 활용되도록 작성되었습니다.

## **2. 도입 배경**

- **기존 환경 및 이슈**
    - 개발 환경 리소스(VM, MIG, Cloud SQL 등)를 수동으로 시작·종료하는 작업 반복
    - 인스턴스 상태 관리 누락으로 불필요한 비용 발생
    - 시간 기반 스케줄링이 필요하나 cron 수준을 벗어난 GCP 자원 제어는 어려움
- **비즈니스 요구사항**
    - 개발 리소스의 자동 시작/종료
    - 운영팀 대상 상태 알림 자동화
    - 서버리스 기반으로 관리 리소스 최소화
- **목표**
    1. Cloud Function 기반 자원 제어 자동화 구현
    2. Cloud Build를 통한 안정적인 gcloud 명령 실행
    3. Discord Webhook을 통한 상태 알림 자동화
    4. Cloud Scheduler를 통한 주기적 실행

## **3. 기술 선정 기준 및 비교**

- **평가 항목**
    1. 기능 적합성
    2. 확장성
    3. 안정성
    4. 비용 효율성
    5. 운영 편의성
- **대안 비교 표**

| **대안** | **장점** | **단점** |
| --- | --- | --- |
| Cloud Function + subprocess | 서버리스, 코드로 직접 실행 가능 | 보안/권한 관리 어려움, 로그 관리 한계 |
| Compute Engine + cron | 자유도 높음 | 관리 리소스 증가, 비용 증가 |
| **Cloud Function + Cloud Build** | gcloud 실행 안정성, IAM 관리 용이 | 복잡한 빌드 구성 필요 |

## **4. 도입 기술 개요**

- **기술명**: Cloud Function, Cloud Build, Cloud Scheduler
- **버전 / 제품**:
    - Cloud Functions (Python 3.10)
    - Cloud Build (gcloud SDK Container)
    - Cloud Scheduler (시간 기반 HTTP 트리거)
- **주요 기능**
    - HTTP 요청 수신 후 Cloud Build로 자원 제어 명령 실행
    - Discord Webhook으로 실행 알림 전송
    - Cloud Scheduler로 자원 주기적 시작/종료
- **아키텍처 구성요소**
    - Cloud Function: 엔드포인트 정의 (/start, /stop)
    - Cloud Build: gcloud 명령 실행
    - Cloud Scheduler: HTTP 호출 트리거링
    - Discord Webhook: 상태 전송

## **5. 도입 이유 및 기대 효과**

- **핵심 필요성**
    - 인프라 자원의 상태를 스케줄 및 이벤트 기반으로 자동 제어할 수 있어야 함
- **기대 효과**
    1. 운영 반복 작업 제거 → 운영 생산성 향상
    2. 사용 시간 외 자원 종료 → 비용 절감
    3. 알림 통합 → 운영팀과 실시간 공유
- **비용 분석**
    - 초기 투자: 없음 (기존 리소스 활용)
    - 운영 비용: Cloud Scheduler/Function/Build 사용량 기준 (서버리스 기반)
    - ROI 예측: 비사용 시간대 자원 종료를 통해 월간 수십~수백 달러 절감 예상

## **6. 구현 및 운영 계획**

- **아키텍처 다이어그램**

```
사용자/스케줄러 → Cloud Function (/start, /stop)
                  → Cloud Build (gcloud 명령 실행)
                      → GCP 자원 제어
                  → Discord Webhook 알림
```

- **구현 단계**
    1. Cloud Function 배포 (Python 기반)
        
        ```python
        import functions_framework
        import google.auth
        import google.auth.transport.requests
        from googleapiclient.discovery import build
        import threading
        import requests
        import time
        from datetime import datetime, timedelta, timezone
        
        DISCORD_WEBHOOK = "https://discord.com/api/webhooks/1386209545092726825/Yl6xPso7E0L4O6LP1xkGOViVtxo7epOZJoFRTHXA3G-Cqd_vhJFFLry5NQ-I3VZs2omF"
        KST = timezone(timedelta(hours=9))  # 한국 시간대
        
        def run_cloudbuild(command, project_id, title):
            now_kst = datetime.now(KST).strftime('%Y-%m-%d %H:%M:%S KST')
            try:
                requests.post(DISCORD_WEBHOOK, json={
                    "username": "⚙️ GCP 오토매틱 DEV",
                    "content": f"**{title} 요청됨**\n🕓 실행 시각: `{now_kst}`"
                })
            except:
                pass
        
            credentials, _ = google.auth.default()
            auth_req = google.auth.transport.requests.Request()
            credentials.refresh(auth_req)
            cloudbuild = build("cloudbuild", "v1", credentials=credentials)
        
            build_body = {
                "steps": [
                    {
                        "name": "gcr.io/google.com/cloudsdktool/cloud-sdk",
                        "entrypoint": "bash",
                        "args": ["-c", command]
                    }
                ]
            }
        
            try:
                operation = cloudbuild.projects().builds().create(
                    projectId=project_id,
                    body=build_body
                ).execute()
                build_id = operation["metadata"]["build"]["id"]
            except Exception as e:
                status = f"🔴 Cloud Build 트리거 실패: {str(e)}"
                requests.post(DISCORD_WEBHOOK, json={
                    "username": "⚙️ GCP 오토매틱 DEV",
                    "content": f"**{title} 실패**\n{status}"
                })
                return
        
            # Cloud Build 상태 모니터링
            max_wait = 300
            interval = 5
            waited = 0
            build_status = "WORKING"
        
            while waited < max_wait:
                build_result = cloudbuild.projects().builds().get(
                    projectId=project_id,
                    id=build_id
                ).execute()
        
                build_status = build_result["status"]
                if build_status in ["SUCCESS", "FAILURE", "CANCELLED"]:
                    break
                time.sleep(interval)
                waited += interval
        
            finished_kst = datetime.now(KST).strftime('%Y-%m-%d %H:%M:%S KST')
            if build_status == "SUCCESS":
                msg = f"✅ Cloud Build 성공\n[Build ID] `{build_id}`\n🕓 완료 시각: `{finished_kst}`"
            else:
                msg = f"❌ Cloud Build 실패: 상태 = {build_status}\n[Build ID] `{build_id}`\n🕓 시각: `{finished_kst}`"
        
            try:
                requests.post(DISCORD_WEBHOOK, json={
                    "username": "⚙️ GCP 오토매틱 DEV",
                    "content": f"**{title} 결과**\n{msg}"
                })
            except:
                pass
        
        @functions_framework.http
        def dev(request):
            project_id = "dev-ongi-3-tier"
            path = request.path.lower()
        
            if "/start" in path:
                title = "🌅 [DEV] 자원 시작"
                command = """
                gcloud compute instances start dev-vm-ai-cpu --zone=asia-northeast3-a &&
                gcloud compute instances start dev-vm-redis --zone=asia-northeast3-c &&
                gcloud compute instances start dev-vm-wireguard --zone=asia-northeast3-c &&
                gcloud compute instances start dev-cloudsql-proxy --zone=asia-northeast3-c &&
                gcloud compute instance-groups managed resize dev-ongi-backend-mig --region=asia-northeast3 --size=1 &&
                gcloud sql instances patch dev-ongi-cloudsql --activation-policy=ALWAYS
                """
            elif "/stop" in path:
                title = "🌙 [DEV] 자원 종료"
                command = """
                RUNNING=$$(gcloud compute instances list --filter="status=RUNNING" --format="value(name)")
                if [[ -z "$$RUNNING" ]]; then
                  echo "❗ 종료할 인스턴스가 없습니다."
                else
                  gcloud compute instances stop dev-vm-ai-cpu --zone=asia-northeast3-a &&
                  gcloud compute instances stop dev-vm-redis --zone=asia-northeast3-c &&
                  gcloud compute instances stop dev-vm-wireguard --zone=asia-northeast3-c &&
                  gcloud compute instances stop dev-cloudsql-proxy --zone=asia-northeast3-c &&
                  gcloud compute instance-groups managed resize dev-ongi-backend-mig --region=asia-northeast3 --size=0 &&
                  gcloud sql instances patch dev-ongi-cloudsql --activation-policy=NEVER
                fi
                """
            else:
                return "❌ Invalid path. Use /start or /stop", 400
        
            # 백그라운드로 실행
            threading.Thread(target=run_cloudbuild, args=(command, project_id, title)).start()
        
            return f"✅ {title} 요청 수신 완료. 백그라운드 실행 중입니다.", 200
        ```
        
    2. Cloud Build 권한 부여 및 빌드 구성
    3. Cloud Scheduler에서 주기적 HTTP 요청 구성
    4. Discord Webhook 연동 (결과 알림)
- **운영 절차**
    - /start: 매일 오전 10시 Cloud Scheduler → Function 호출 → GCP 자원 시작
    - /stop: 매일 오후 10시 Cloud Scheduler → Function 호출 → GCP 자원 종료
    - 수동 테스트: curl 또는 브라우저 URL 호출
    - 알림 확인: Discord Webhook 메시지 수신

## **7. 결과 및 평가**

- **도입 후 주요 지표**

| **지표** | **도입 전** | **도입 후** |
| --- | --- | --- |
| 반복 수동 작업 | 매일 2회 수동 조작 | Cloud Scheduler 자동화 |
| Discord 알림 | 수동 전파 | 자동 전송 (KST 기준) |
| 자원 실행 시간 제어 | 없음 | 명확한 통제 가능 |
- **학습 및 개선 사항**
    - Cloud Build substitution 변수 오류 해결 (쉘 escape 처리 필요)
    - Function 권한 관리에서 필요한 IAM 역할 정리 (Cloud Build Editor 등)
    - 알림 시간대 통일(KST)

## **8. 결론 및 향후 계획**

- **요약**
    - Cloud Function + Cloud Build + Scheduler 조합으로 자원 상태 자동화 성공적으로 구현
    - Discord 알림 연동을 통해 운영 상태 실시간 공유 가능
- **향후 과제**
    1. 자원 상태 모니터링 후 조건부 시작/종료 (예: MIG, Cloud SQL Health check)
    2. GitOps 기반으로 Cloud Function 배포 자동화 (ArgoCD 등)
    3. IAM 최소 권한 설계로 보안 최적화

## **9. 부록**

- **용어 정의**
    - Cloud Build: GCP에서 gcloud 명령을 실행하는 빌드 서비스
    - Discord Webhook: 외부 애플리케이션에서 Discord 채널로 메시지를 전송할 수 있는 API
    - Cloud Scheduler: GCP의 cron-like 작업 예약 서비스