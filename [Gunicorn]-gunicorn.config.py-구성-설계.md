# 1. `gunicorn.conf.py` 구성 예시

```python
# gunicorn.conf.py

import multiprocessing # 이건 multiprocessing.cpu_count()를 통해 워커 개수 설정할 때 유의미한 옵션

# 워커 수 제한: 3~4개
workers = 3

# 워커 클래스는 Uvicorn
worker_class = "uvicorn.workers.UvicornWorker"

# 타임아웃 제거 (무제한)
timeout = 0

# 취소할 옵션 (스레드풀)
# 스레드풀: 스레드 경쟁 최소화
threads = 4  # 워커당 4~8 스레드 테스트 중이라면 먼저 4개로 설정

max_requests = 10000
max_requests_jitter = 100

# 클라이언트가 다음 요청을 보낼 때까지 연결 유지 시간 (초)
keepalive = 3

# 워커 임시 파일 RAM 내 파일 시스템에 저장
worker_tmp_dir = "/dev/shm"

# preload로 COW 기반 메모리 최적화
preload_app = True

# 기타 권장 설정
loglevel = "info"
bind = "0.0.0.0:8000" # 모든 외부 IP 포함하는 것으로 모든 네트워크 인터페이스에서 오는 요청을 수신한다는 의미
```

- 명령줄 인자로 Gunicorn 설정을 줄 수 있지만 많은 옵션을 선택해야 할때, conf.py로 정리하는 것이 가독성&유지보수 측면 유리
- graceful_timeout은 기본적으로 30초로 설정되어 있음

## a.  `/dev/shm` 이란?

- **Linux의 공유 메모리 디렉토리**
- RAM에 위치하며, **디스크 I/O 없이 매우 빠름**
- 제한된 용량 (일반적으로 전체 메모리의 50%) 내에서만 사용 가능

## b. 설정 효과

- `worker_tmp_dir = "/dev/shm"`로 설정 시:
    - 워커의 임시 파일이 **RAM 내 파일 시스템**에 저장됨
    - 이미지 파일, 대용량 데이터 처리 시 **속도 대폭 향상**

<aside>

맥OS에는 해당 메모리 디렉토리가 없어서 로컬 환경에서는 적용하지 않고
개발, 프로덕션 환경에만 적용하는 방안 고민

</aside>

## c. `max_requests_jitter`란?

- max_requests_jitter를 설정하여 일정 횟수의 요청 처리하면 워커 재시작하도록 함(메모리 누수 방지)
- jitter는 max_requests에 랜덤 값(100)을 더해서 모든 워커가 동시에 재시작하는 것을 방지
    - 워커가 1000~1100개 요청 처리 후 재시작

## d. `keep-alive`란?

- keep-alive 옵션은 서버가 응답을 하고 나서 클라이언트의 추가적인 재요청이 오는지 얼마나 기다릴지를 설정하는 것
    - Java 서버(클라이언트)가 요청마다 새 커넥션을 만들고 있는지 확인해서 만약 커넥션 풀을 만들어 이용하고 있다면 FastAPI 서버(서버)에서도 keep-alive를 적절히 늘려줘야 할 것 같다.

<aside>

Java 서버에서 만들 수 있는 최대 커넥션 개수를 크게 설정해서 keep-alive를 길게 설정하면 부하가 될 것으로 예상. 3초로 설정하기로 그레이와 합의.

</aside>

## e. threads 설정이 무의미한 이유

- 이때 threads는 워커인 uvicorn의 executor 수를 제한하지 않는다. executor는 파이썬의 ThreadPoolExecutor를 통해 이용되며 디폴트는 CPU 코어 수 x 5
- 또한 외부 라이브러리에서 별도 executor 생성하는 것도 Gunicorn의 제어 범위에 속하지 않는다.

### 가. threads 옵션은 필요 없음

### 나. 참고자료 (Gunicorn 문서)

> This setting only affects the Gthread worker type.
> 
- `threads=N` 설정은 **Gthread**라는 worker type에서만 동작한다.
- Gthread는 Gunicorn의 기본 `sync` worker의 변형으로, **스레드를 이용해 동시성**을 확보하려는 목적
- 그러나 **`uvicorn.workers.UvicornWorker`는 자체적으로 asyncio 기반이기 때문에 `threads` 설정은 적용되지 않음**

### 다. threads 제한 방안: 파이썬 코드 내 스레드풀 사이즈 제한

- FastAPI에서 이용하는 스레드풀 사이즈는 아래와 같이 제한하기

```python
import asyncio
import concurrent.futures

executor = concurrent.futures.ThreadPoolExecutor(max_workers=8)
asyncio.get_event_loop().set_default_executor(executor)
```