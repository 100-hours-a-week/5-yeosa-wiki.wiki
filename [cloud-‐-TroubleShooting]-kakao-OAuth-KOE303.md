## 문제 요약 (Issue Summary)

- **문제 발생 일시**: 25/05/10
- **문제 발생 위치**: Kakao Developer
- **문제 증상**: 프론트와 백의 uri가 같아야 한다는 에러가 발생

---

## 현상 (Observed Symptoms)

- OAuth를 활용해 카카오 로그인을 시도하면 KOE303에러 발생

---

## 기대 결과 (Expected Behavior)

- 카카오 로그인 성공

---

## 시도한 해결 방법 (What I Tried)

- front의 redirect URI와 backend의 redirect가 같은 URI를 호출하고 있어야함
- front
    - **`VITE_KAKAO_REDIRECT_URI = https://ongi.today/auth/callback/kakao`**
- backend application.yml
    - `redirect : https://ongi.today/auth/callback/kakao`

---