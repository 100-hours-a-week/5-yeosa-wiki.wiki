# ☁️ Cloud 배포 설계

---

## **1단계: Big Bang 방식 수작업 배포**

 이 문서는 <온기> 서비스의 클라우드 초기 단계에서 적요되는 Bing Bang 방식 수작업 배포 방식을 정리한 것입니다.

## 왜 Big Bang 배포를 도입하였는가?

 <온기>는 프로젝트 초기 단계로 사용자 수가 적고 배포 빈도도 낮아 자동화 도입보다는 수작업이 빠르다고 판단했습니다. 

단일 GCP 인스턴스에서 운영되므로, 단순한 구조에서 빠르게 배포하고 검증할 수 있는 점이 현재 상황에 적합했습니다.

### **배포 방식 분석**

```bash
[GCP Project]
   └── VPC: ongi-mvp-vpc (10.0.0.0/20)
         └── Subnet: asia-northeast3 (10.178.0.0/20)
                └── VM1: Nginx, React, Spring Boot
                └── VM2: AI CPU 인스턴스 
                └── VM3: AI GPU 인스턴스
```

- Google Cloud Platform의 인스턴스를 활용
- 단일 인스턴스 + AI(CPU,GPU서버) 총 3개 인스턴스 사용
- 단일 인스턴스 **nginx(proxy server)-front-back-db** 구축
- AI 모델이 들어갈 GPU 인스턴스
- 정적 파일 **Presigned URL**로 S3에 저장 후 서버에서 호출
- 현재 서비스 웹의 모든 구성 요소(frontend, backend, DB)는 동일 인스턴스 내부에서 동작하고, AI 경량 모델은 CPU서버에서 동작하고, 대형 모델은 GPU서버로 분리되어 처리 

| 역할 | 머신 타입 | 사양 | 예상 월 요금 |
| --- | --- | --- | --- |
| Web 서버 (Nginx + React + Spring Boot) | `e2-medium` | 2vCPU / 4GB RAM | 약 $24.19 |
| AI CPU 서버 | `e2-medium` | 2vCPU / 4GB RAM | 약 $24.19 |
| AI GPU 서버 | `n1-standard-4 + NVIDIA T4` | 4vCPU / 15GB RAM + 1 GPU | 약 $247.92 |

---

### **구성도 및 명세 작성**

![5-ys-MVP-v2](https://github.com/user-attachments/assets/31ce0e81-769f-4674-aced-e5ae8c8c1e57)

간단한 구조도: `단일 GCP VM` → `nginx → frontend → backend → DB` -> `AI`

구성 요약:

- **Frontend**: React (정적 빌드 파일) → Nginx 통해 `/`에서 서비스
- **Backend**: Spring Boot (8080 포트) → MySQL, GCS, AI 서버 연동
- **AI 서버**:
    - 썸네일 생성 인스턴스
    - 이미지 분류 인스턴스
- **Cloud Storage (GCS)**: 이미지 저장
- **MySQL**: 메타데이터 저장

### 배포 프로세스 설명서

| 단계 | 작업 내용 | 담당자 | 도구/명령어 | 예상 시간 |
| --- | --- | --- | --- | --- |
| 1 | 기존 프로세스 중지 | Cloud | `sudo kill -9 <PID>` 또는 `pkill -f jar` | 1분 |
| 2 | jar 파일 빌드 | Backend | `./gradlew clean build` | 1분 |
| 3 | jar 파일 전송 | Backend | `scp build/libs/app.jar ubuntu@<IP>:/home/ubuntu/app` | 1분 |
| 4 | jar 파일 실행 | Cloud | `java -jar /home/ubuntu/app/app.jar &` | 1분 |
| 5 | React 빌드 | Frontend | `npm run build` | 1분 |
| 6 | React build 폴더 전송 | Frontend | `scp -r build/ ubuntu@<IP>:/home/ubuntu/app/front/` | 1분 |
| 7 | Nginx 확인 | Cloud | `sudo systemctl restart nginx` 또는 config 확인 | 1분 |
| 8 | 배포 확인 | All | 브라우저 접속 후 테스트 | 1~2분 |

⏱️ **총 소요 시간 약 7~10분**

⚠️ **Spring Boot 재시작 중 약 2~3분간 API 중단**

---

**배포 전 준비 사항**

- [ ]  GCP 인스턴스에 SSH 접속 가능한 상태인지 확인
- [ ]  기존 애플리케이션의 백업이 있는지 확인 (jar, build 폴더)
- [ ]  MySQL DB, GCS, AI 서버 등 외부 연동 서비스 정상 작동 여부 확인
- [ ]  React 환경변수 (`.env`) 최신 상태로 반영되었는지 확인

**배포 절차**

1. Spring Boot 프로젝트를 빌드해 jar 파일을 생성
2. 생성된 jar 파일을 SCP로 GCP 인스턴스에 전송
3. 인스턴스에서 기존 실행 중인 백엔드 프로세스를 종료
4. 새로운 jar 파일을 실행하여 백엔드를 재시작
5. React 프로젝트를 빌드하여 정적 파일을 생성
6. build 폴더를 SCP로 인스턴스에 전송
7. Nginx를 재시작하여 새로운 프론트엔드를 반영
8. 브라우저에서 서비스가 정상 작동하는지 확인

## Big Bang 배포의 한계점은?

1. **단일 인스턴스 의존**: 한 인스턴스에 컴포넌트가 밀집되어있어서 장애발생시 전체 서비스 중단
2. **레이어 분리가 없음**: Front/Back가 서버에 혼재되어 있어 관리와 확장에 불리
3. **수작업 오류 위험**: 잘못된 파일 복사, 포트 충돌 등
4. **롤백 어려움**: 배포 실패 시 빠르게 되돌릴 수 있는 구조가 없음
5. **확장성 부족**: 멀티 인스턴스 운영 시 복잡도 상승
6. **다운타임**: 약 2~3분


## Big Bang 배포 개선방안은?

1. **계층분리**: 프론트엔드, 백엔드 API 서버, DB 레이어를 분리하여 각각 독립 인스턴스 또는 컨테이너로 운영
2. **무중단 배포 도입**: Blue-Green 또는 Rolling 배포 전략 도입, 예: Nginx 라우팅 분기 또는 EC2 Auto Scaling Group 활용
3. **CI/CD 자동화**: GitHub Actions → jar 빌드 및 서버로 자동 전송, React도 빌드 후 자동 업로드
4. **API 비동기 처리 전환**: GCP Pub/Sub 또는 Kafka 등 메시징 큐 도입으로 이미지 업로드 → 태깅 작업 비동기화
5. **보안강화**: 외부 접근은 Nginx에서만 허용, DB/AI 서버는 내부 통신만 허용 (VPC 설정 개선)

---

### **추가 자료(선택)**
S3 도입배경 성능지표 - [이미지 업로드 성능 비교](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%EC%9D%B4%EB%AF%B8%EC%A7%80-%EC%97%85%EB%A1%9C%EB%93%9C-%EC%84%B1%EB%8A%A5-%EB%B9%84%EA%B5%90-%E2%80%93-Multipart-vs-Presigned-URL---GCS)