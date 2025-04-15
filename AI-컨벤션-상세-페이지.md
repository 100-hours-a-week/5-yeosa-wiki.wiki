# ai 파트 개발 컨벤션
<br>

## PEP8의 주요 규칙 요약

| 항목 | 규칙 예시 |
| --- | --- |
| **들여쓰기** | 4칸 공백 사용 (`탭` 말고 `스페이스`) |
| **최대 줄 길이** | 79자 이하 (주석은 72자 이하 권장) |
| **줄 간격** | 함수/클래스 사이 2줄, 함수 내부에서는 논리 단위마다 1줄 |
| **임포트 정렬** | 표준 라이브러리 → 서드파티 → 로컬 모듈 (줄바꿈) |
| **공백 사용** | 연산자 앞뒤에는 공백, 괄호 안쪽은 공백 ❌ |
| **이름 규칙** | `함수, 변수: snake_case`, `클래스: PascalCase` |
| **docstring** | 함수/클래스에는 설명용 주석 (트리플 따옴표) 추가 |
<br>

### 줄 간격 예시

```python
def fetch_data():
    # Step 1: API 호출
    response = requests.get("https://example.com")

    # Step 2: 응답 파싱
    data = response.json()

    return data

def save_to_file(data):
    with open("data.json", "w") as f:
        json.dump(data, f)
```
<br>

### **임포트 정렬 예시**

```python
# isort 기준
import os
import sys

import requests

from app.models import User
```
<br>

### **공백 사용 예시**

```python
# ✅ 올바른 예
if a == b
func(x, y)

# ❌ 잘못된 예
if(a==b)
func( x , y )
```
<br>

## 네이밍 컨벤션

| 항목 | 컨벤션 예시 | 규칙 |
| --- | --- | --- |
| 변수/함수 | `snake_case` | `get_user_info()` |
| 클래스 | `PascalCase` | `UserService` |
| 상수 | `UPPER_SNAKE_CASE` | `DEFAULT_TIMEOUT` |
| 모듈/파일명 | `snake_case.py` | `user_service.py` |
<br>

### **코딩 규칙, 함수/클래스 명명 규칙 정의**

- 함수는 동사형: `get_user_info`, `send_email`
- 클래스는 명사형: `UserService`, `EmailSender`
<br>

## ✍️ Type hint는 필수

```python
def get_user(user_id: int) -> Optional[User]:
    ...
```

- **함수 인자, 반환값에 모두 명시**
- 타입 모호할 경우 → `Any` 또는 `Union`, `Literal` 등 사용
- `None` 반환 가능 시 → `Optional[Type]` 또는 `-> None`
<br>

## 📝 주석 & Docstring 스타일

| 종류 | 용도 | 예시 |
| --- | --- | --- |
| **Docstring (`"""`)** | 함수/클래스/모듈의 **기능, 입력, 출력 설명** | `def func(): """..."""` |
| **일반 주석 (`#`)** | 코드 내부의 **구현 설명, 예외 처리 이유 등** | `# 예외 처리 로직` |
<br>

### ▶️ Docstring 규칙

- `"""` 트리플 쿼트 사용
- 함수/클래스 시작 부분에만 작성
- 구현 설명은 일반 `#` 주석으로
- Docstring은 Google 스타일 이용

```python
def add(a: int, b: int) -> int:
    """
    두 수를 더합니다.

    Args:
        a (int): 첫 번째 숫자
        b (int): 두 번째 숫자

    Returns:
        int: 두 수의 합
    """
```
<br>

### ▶️ 주석 규칙

| TAG | 의미 | 예시 |
| --- | --- | --- |
| `# NOTE:` | 중요한 참고사항 (특이점, 의도 등) | `# NOTE: API에서 status가 문자열로 옴` |
| `# TODO:` | 해야 할 작업 (아직 구현 안된 부분) | `# TODO: 에러 처리 추가 필요` |
| `# FIX:` | 버그 관련 정보, 수정 예정 또는 필요 | `# FIX: 간헐적으로 None 반환됨` |
| `# HACK:` | 임시 코드, 추후 개선 필요 | `# HACK: 간단한 우회로 처리함` |
| `# WARN:` | 경고, 주의 사항 (비용 큼, 느림 등) | `# WARN: 이 함수는 매우 느립니다.` |
| 일반 주석 | 구현 설명, 흐름 설명, 예외 처리 이유 등 | `# 파일이 없으면 기본값으로 생성` |
<br>

## ⛏️ PEP8 적용 도구

- `black` → 코드 자동 정리
    - 들여쓰기, 괄호 배치, 줄바꿈, 따옴표 종류 등 자동 수정
    
    ```python
    # 원래 코드
    def foo(a,b=1): return(a+b)
    
    # black 적용 후
    def foo(a, b = 1):
        return a + b
    ```
    
- `ruff` → 스타일 검사
    - 들여쓰기, 공백, 줄 길이, 괄호 사용 등 스타일 오류 잡기
    - **미사용 변수, import, 중복 변수 선언** 등 불필요한 코드 제거 유도
    - 함수, 변수, 클래스가 올바른 네이밍 패턴(`snake_case`, `PascalCase`)을 따르는지 검사
    - import 순서 정렬