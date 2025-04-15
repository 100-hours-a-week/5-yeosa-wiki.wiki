# 📸 이미지 업로드 성능 비교 – Multipart vs Presigned URL + GCS

## 📝 개요

기존 Spring Boot 기반의 **Multipart 업로드 방식**과  
**Presigned URL + GCS 업로드 방식**의 성능 차이를 `k6` 부하 테스트를 통해 비교하였습니다.

---

## ⚙️ 테스트 조건

| 항목 | 값 |
|------|----|
| 도구 | k6 |
| 사용자 수 | 200 Virtual Users |
| 테스트 시간 | 10분 |
| 공통 설정 | `sleep(1)`, 동일 stages 조건 |

---

## 📊 평균 응답 시간 비교

| Metric | Multipart 방식 | Presigned + GCS 방식 | 개선율 |
|--------|----------------|----------------------|--------|
| `http_req_blocked` | 821µs | 546µs | **33.5% 감소** |
| `http_req_connecting` | 814µs | 373µs | **54.2% 감소** |
| `http_req_duration` | 2000ms | 381ms | **🟢 81% 감소** |

---

## 📈 요청 처리량 비교

| 항목 | Multipart 방식 | Presigned + GCS 방식 |
|------|----------------|----------------------|
| 총 요청 수 (`http_reqs`) | 17,900 | 84,300 |
| 초당 요청 수 (`req/s`) | 29.56 req/s | 139.82 req/s |

> 💡 같은 테스트 조건에서도 **약 7배 더 많은 요청을 처리**하였으며,  
> 이는 Presigned 방식에서의 응답 시간이 짧아졌기 때문입니다.

---

## 📷 결과 그래프

### 📌 Multipart 방식 결과

![Multipart 1](attachment:3c6db063-e2d4-4346-8fae-e491737e9121:스크린샷_2025-04-15_오후_9.02.47.png)

![Multipart 2](attachment:29b8583e-b4df-4aa8-91bf-07bc86e961cf:스크린샷_2025-04-15_오후_9.01.12.png)

### 📌 Presigned URL + GCS 방식 결과

![Presigned 1](attachment:4266a4e6-cfd8-4d59-b9e2-8ac81360999d:스크린샷_2025-04-15_오후_9.00.40.png)

![Presigned 2](attachment:eb5e4f92-700f-4264-a462-29842e487cb8:스크린샷_2025-04-15_오후_9.01.41.png)

---

## 📌 Metric 설명

| Metric | 의미 |
|--------|------|
| `http_req_blocked` | 요청이 큐에 대기한 시간 |
| `http_req_connecting` | TCP 커넥션 생성에 걸린 시간 |
| `http_req_duration` | 전체 요청-응답에 소요된 시간 (사용자 체감 성능) |
| `http_reqs` | 총 요청 횟수 (처리량 지표) |

---

## ✅ 결론 및 인사이트

- Presigned URL 방식은 서버를 **파일 데이터 중계에서 완전히 분리**시켜줍니다.
- GCS로 직접 업로드하므로 서버의 부하가 줄어들고, **확장성이 극대화**됩니다.
- 성능 테스트 결과:
  - 응답 시간 **81% 감소**
  - 요청 처리량 **7배 증가**
- **서버 스케일링 없이도 높은 동시 업로드 처리 가능**하며,
  서버 자원을 더 중요한 비즈니스 로직에 집중할 수 있습니다.
