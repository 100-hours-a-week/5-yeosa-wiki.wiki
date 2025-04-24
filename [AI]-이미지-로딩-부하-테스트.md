# 첫번째 테스트

## 테스트 세팅

### VM 인프라 구성

| 역할 | 인스턴스 스펙 | 설명 |
| --- | --- | --- |
| **FastAPI 서버** | `e2-medium` (vCPU 1~2 (공유 코어 1개), RAM 4GB) | GCS에서 이미지 70~100개 다운로드 처리 |
| **K6 서버** | `n2-standard-4` (vCPU 4, RAM 16GB) | 테스트 트래픽 생성기 |

---

### Cloud Storage 구성

- **버킷 이름**: `my-bucket1008`
- **경로**: `test-images/image_001.jpg ~ image_100.jpg`
- **스펙**: Standard Tier (전송 성능 최적화됨)

---

### FastAPI 서버 코드 요약

```python
@app.get("/images")
def get_images(file_names: List[str] = Query(...)):
    for file_name in file_names:
        blob = bucket.blob(f"test-images/{file_name}")
        _ = blob.download_as_bytes()  # GCS에서 이미지 다운로드
    return JSONResponse(status_code=200, content={"message": f"이미지 {len(file_names)}장 로딩 완료"})
```

- 요청당 **70~100장의 이미지 다운로드**
- 실패 시 즉시 500 응답 반환

---

### K6 부하 테스트 스크립트

```jsx
export const options = {
  vus: 30,             // 동시 가상 유저 수
  duration: '10m',     // 테스트 시간
};

function getRandomImageList() {
  const total = Math.floor(Math.random() * 31) + 70; // 70~100개
  ...
}

export default function () {
  const query = getRandomImageList();
  const res = http.get(`${BASE_URL}/images?${query}`);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(Math.random() * 2 + 3);
}
```

---

## 테스트 결과 요약

- 평균 응답 시간(P95): 약 `4.9초`
- 요청 성공률: `100%`

---

## 분석

### 분석 요약

| 지표 | 수치 |
| --- | --- |
| P95 응답 시간 | 약 4.9초 |
| 실패율 | 0% |

---

### 부하테스트 회고

- 사진 처리량이 우리 서비스의 예상 요청 규모에 비해 커서 현실성 있는 예측이 어려움
- 부하 테스트 이후, 테스크별 cpu, gpu 리소스 사용량 테스트 결과 부하 테스트에 사용한 fast api 인스턴스는 충분치 않다는 판단을 하게 되어 적정 인스턴스로 교체 후, 재테스트 요함
- **처리 속도가 너무 느리기 때문에** 요청 규모와 인스턴스 유형을 변경하고 처리 속도 재확인한 후, 여전히 지연 시간이 길면 병목 개선 방안 탐색 요함
- k6 서버는 인스턴스 스펙이 과했음을 알게 되어 vCPU2, mem 4gb의 인스턴스로 교체 요함

---
# 두번째 테스트 - 부하 용량 변경 및 인스턴스 유형 변경

## 테스트 세팅 변경 사항

- 인스턴스 유형 변경
- 부하량 감소 (서비스 규모에 맞춰)

### VM 인프라 구성

| 역할 | 인스턴스 스펙 | 설명 |
| --- | --- | --- |
| **FastAPI 서버** | `n2d-standard-4` (vCPU 4개, 메모리 16GB) | GCS에서 이미지 30~50개 다운로드 처리 |
| **K6 서버** | `e2-medium` (vCPU 2개, 메모리 4GB) | 테스트 트래픽 생성기 |

### FastAPI 서버 코드 요약

```python
@app.get("/images")
def get_images(file_names: List[str] = Query(...)):
    for file_name in file_names:
        blob = bucket.blob(f"test-images/{file_name}")
        _ = blob.download_as_bytes()  # GCS에서 이미지 다운로드
    return JSONResponse(status_code=200, content={"message": f"이미지 {len(file_names)}장 로딩 완료"})
```

- 요청당 3**0~50장의 이미지 다운로드**
- 실패 시 즉시 500 응답 반환

---

### K6 부하 테스트 스크립트

```jsx
export const options = {
  vus: 30,             // 동시 가상 유저 수
  duration: '10m',     // 테스트 시간
};

function getRandomImageList() {
  const total = Math.floor(Math.random() * 21) + 30; // 30~50개
  ...
}

export default function () {
  const query = getRandomImageList();
  const res = http.get(`${BASE_URL}/images?${query}`);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(Math.random() * 2 + 3);
}
```

---

## 테스트 결과 요약

- 평균 응답 시간(P95): 약 `3.3초`
- 요청 성공률: `100%`

---

## 분석

### 분석 요약

| 지표 | 수치 |
| --- | --- |
| P95 응답 시간 | 약 3.3초 |
| 실패율 | 0% |

---

### 부하테스트 회고

- 이미지를 한 장씩 다운로드하기 때문에 순차 진행으로 인한 지연 시간이 길다. → 병렬 다운로드로 속도 개선하자
- 버킷과 연결하는 세션 객체를 매 연결마다 생성하고 있어 지연이 발생한다(인증 및 연결 과정) → 클라이언트 세션 객체를 통해 GCS 버킷 객체를 서버에서 미래 만들어두고 재사용하는 방식으로 속도 개선하자

---
# 세번째 테스트 - 병렬로딩 및 버킷 인증&연결 사전 처리

## 테스트 세팅 변경 사항

- 사진 로딩 병렬 처리 (멀티 스레드)
- 버킷 인증 및 연결 사전 처리

### VM 인프라 구성

| 역할 | 인스턴스 스펙 | 설명 |
| --- | --- | --- |
| **FastAPI 서버** | `n2d-standard-4` (vCPU 4개, 메모리 16GB) | GCS에서 이미지 30~50개 다운로드 처리 |
| **K6 서버** | `e2-medium` (vCPU 2개, 메모리 4GB) | 테스트 트래픽 생성기 |

### FastAPI 서버 코드 요약

```python
from fastapi import FastAPI, Query
from typing import List
from fastapi.responses import JSONResponse
from concurrent.futures import ThreadPoolExecutor
from google.cloud import storage

app = FastAPI()

# GCS 버킷 초기화 (앱 시작 시 1회)
client = storage.Client.from_service_account_json("team5-457107-91e3baf044af.json")
bucket = client.bucket("my-bucket1008")

# ThreadPoolExecutor 전역 재사용
executor = ThreadPoolExecutor(max_workers=10)
print("서버 준비 완료")

@app.get("/")
def ping():
    return {"message": "FastAPI is running"}

@app.get("/images")
def get_images(file_names: List[str] = Query(...)):
    def download(file_name):
        # 객체 생성은 빠른 편이며 내부적으로 재사용
        blob = bucket.blob(f"test-images/{file_name}")
        _ = blob.download_as_bytes()  # 다운로드 자체가 주요 I/O 비용
        return file_name

    # 병렬 다운로드
    result = list(executor.map(download, file_names))

    return JSONResponse(
        status_code=200,
        content={"message": f"이미지 {len(result)}장 로딩 완료"}
    )
```

- 요청당 3**0~50장의 이미지 다운로드**
- 실패 시 즉시 500 응답 반환

---

### K6 부하 테스트 스크립트

```jsx
export const options = {
  vus: 30,             // 동시 가상 유저 수
  duration: '10m',     // 테스트 시간
};

function getRandomImageList() {
  const total = Math.floor(Math.random() * 21) + 30; // 30~50개
  ...
}

export default function () {
  const query = getRandomImageList();
  const res = http.get(`${BASE_URL}/images?${query}`);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(Math.random() * 2 + 3);
}
```

---

## 테스트 결과 요약

- 평균 응답 시간(P95): 약 `1초`
- 요청 성공률: `100%`

---

## 분석
![image (1)](https://github.com/user-attachments/assets/23cddc14-4160-4bad-a6f9-1861a40b7f4c)

### 분석 요약

| 지표 | 수치 |
| --- | --- |
| P95 응답 시간 | 약 1초 |
| 실패율 | 0% |

---

### 부하테스트 회고

- 주된 병목 지점들은 해결한 듯하다. 추가적으로 시간 단축할 수 있는 방안이 있는지 더 알아볼 예정.
- 실수로 def 라우터로 구축했었다(요청들 직렬 처리됐었음) → async def 라우터로 변경하여 변경 처리하기

---
# 네번째 테스트 - 요청 병렬 처리

진행 상태: 완료
상위 작업: 간이 부하 테스트 또는 시뮬레이션 결과 (https://www.notion.so/1dd54217ba3f80c4ba2dc9169857f4c9?pvs=21)

## 테스트 세팅 변경 사항

- def → async def : 요청 병렬 처리

### VM 인프라 구성

| 역할 | 인스턴스 스펙 | 설명 |
| --- | --- | --- |
| **FastAPI 서버** | `n2d-standard-4` (vCPU 4개, 메모리 16GB) | GCS에서 이미지 30~50개 다운로드 처리 |
| **K6 서버** | `e2-medium` (vCPU 2개, 메모리 4GB) | 테스트 트래픽 생성기 |

### FastAPI 서버 코드 요약

```python
from fastapi import FastAPI, Query
from typing import List
from fastapi.responses import JSONResponse
from concurrent.futures import ThreadPoolExecutor
from google.cloud import storage
from starlette.concurrency import run_in_threadpool

app = FastAPI()

# GCS 버킷 초기화 (앱 시작 시 1회)
client = storage.Client.from_service_account_json("team5-457107-91e3baf044af.json")
bucket = client.bucket("my-bucket1008")

# ThreadPoolExecutor 전역 재사용
executor = ThreadPoolExecutor(max_workers=10)
print("서버 준비 완료")

@app.get("/")
async def ping():
    return {"message": "FastAPI is running"}

@app.get("/images")
async def get_images(file_names: List[str] = Query(...)):
    def download(file_name):
        # 객체 생성은 빠른 편이며 내부적으로 재사용
        blob = bucket.blob(f"test-images/{file_name}")
        _ = blob.download_as_bytes()  # 다운로드 자체가 주요 I/O 비용
        return file_name

    # 병렬 다운로드
    result = await run_in_threadpool(lambda: list(executor.map(download, file_names)))

    return JSONResponse(
        status_code=200,
        content={"message": f"이미지 {len(result)}장 로딩 완료"}
    )                                                                             6,51          Top
```

- 요청당 3**0~50장의 이미지 다운로드**
- 실패 시 즉시 500 응답 반환

---

### K6 부하 테스트 스크립트

```jsx
export const options = {
  vus: 30,             // 동시 가상 유저 수
  duration: '10m',     // 테스트 시간
};

function getRandomImageList() {
  const total = Math.floor(Math.random() * 21) + 30; // 30~50개
  ...
}

export default function () {
  const query = getRandomImageList();
  const res = http.get(`${BASE_URL}/images?${query}`);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(Math.random() * 2 + 3);
}
```

---

## 테스트 결과 요약

- 평균 응답 시간(P95): 약 `1초`
- 요청 성공률: `100%`

---

## 분석

    
![image (2)](https://github.com/user-attachments/assets/db59a7df-4fc5-4594-b0cc-faa43a9d8ffd)

- 이전 결과 참고용
    
![image (1)](https://github.com/user-attachments/assets/1d23fcca-ba9f-4b49-8f58-80c883ad3c90)    

### 분석 요약

| 지표 | 수치 |
| --- | --- |
| P95 응답 시간 | 약 1초 |
| 실패율 | 0% |

---

### 부하테스트 회고

- p95는 동일하지만 내부 수치 확인했을 때, 개선된 것을 볼 수 있다.