<h2><strong>1. 문서 개요</strong></h2>
<ul>
<li><strong>작성자</strong>: 이유성</li>
<li><strong>작성일</strong>: 2025-06-28</li>
<li><strong>목적</strong>: Docker 기반 Nginx + Certbot 설정 전환 과정에서 발생한 주요 이슈 원인 분석 및 해결 방안 공유</li>
</ul>
<hr>
<h2><strong>2. 문제 정의</strong></h2>
<ul>
<li><strong>문제명</strong>: Docker 기반 Nginx &amp; Certbot 설정 오류</li>
<li><strong>발생 일시</strong>: 2025-05-26</li>
<li><strong>환경</strong>
<ul>
<li>플랫폼: Docker Compose</li>
<li>서비스 이미지: nginx:latest, certbot/certbot</li>
<li>네트워크: 커스텀 ongi_network</li>
</ul>
</li>
<li><strong>증상 요약</strong>
<ol>
<li>/.well-known/acme-challenge 인증 요청 실패</li>
<li>컨테이너 내 /etc/letsencrypt 경로 미존재</li>
<li>proxy_pass 대상 호스트명(backend, frontend) 미인식</li>
<li>systemctl reload nginx 명령어 사용 불가</li>
</ol>
</li>
</ul>
<hr>
<h2><strong>3. 영향도 분석</strong></h2>

항목 | 내용
-- | --
영향 범위 | HTTPS 인증 및 리버스 프록시 기능 전체
심각도 | 높음 (SSL 인증 불가 → 서비스 중단, 프록시 미동작)
업무 영향 | 사용자 접속 장애, API 요청 실패, 배포 자동화 중단


<!-- notionvc: 96f8fb29-d1ff-4c2c-a252-c92f61154846 -->

<h2><strong>4. 원인 분석</strong></h2>

문제 항목 | 근본 원인
-- | --
인증 요청 실패 | /.well-known/acme-challenge 디렉토리(/var/www/certbot) 볼륨 미마운트
인증서 파일 경로 없음 | 컨테이너 내 /etc/letsencrypt 호스트 경로 미마운트
proxy_pass 실패 | 서비스들이 동일 Docker 네트워크에 연결되지 않음
설정 반영 실패 | 컨테이너에 systemd 없음 → nginx -s reload 또는 docker kill -s HUP 사용 필요


<!-- notionvc: a056412d-685a-4248-8202-972c9fc0e200 -->

<h2><strong>5. 해결 방안 검토</strong></h2>

대안 | 설명 | 장점 | 단점
-- | -- | -- | --
A. 볼륨 마운트 경로 수정 | docker-compose.yml에 certbot·letsencrypt 경로 추가 | 인증·설정 파일 호스트와 동기화 | 경로 확인 필요
B. 커스텀 네트워크 사용 | 모든 서비스에 동일 네트워크(ongi_network) 지정 | 컨테이너 간 호스트명 해석 정상화 | 네트워크 관리 작업 추가 필요
C. reload 명령어 변경 | systemctl reload → nginx -s reload 또는 docker kill 사용 | 컨테이너 환경에 맞는 방식 적용 | 스크립트 수정 필요


<!-- notionvc: ba9c349a-4a02-4b8a-9779-eb51b4ec2410 -->
## **6. 해결 절차**

1. **볼륨 마운트 설정** (docker-compose.yml)

```
services:
  nginx:
    volumes:
      - ./conf.d:/etc/nginx/conf.d
      - /etc/letsencrypt:/etc/letsencrypt
      - /var/www/certbot:/var/www/certbot
```

2. **Certbot 실행** (Webroot 모드)

```
docker run --rm \
  -v /etc/letsencrypt:/etc/letsencrypt \
  -v /var/www/certbot:/var/www/certbot \
  certbot/certbot certonly \
  --webroot -w /var/www/certbot \
  -d ongi.today -d www.ongi.today \
  --email admin@ongi.today --agree-tos --no-eff-email
```

3. **커스텀 네트워크 생성 및 연결** (docker-compose.yml)

```
networks:
  ongi_network:
    name: ongi_network

services:
  nginx:
    networks:
      - ongi_network
  backend:
    networks:
      - ongi_network
  frontend:
    networks:
      - ongi_network
```

4. **Nginx 설정 반영**

```
# 컨테이너 쉘에서
docker exec <nginx_container> nginx -s reload
# 또는 호스트에서
docker kill -s HUP <nginx_container>
```

5. **재시작 및 검증**

```
docker-compose down && docker-compose up -d
```

---

## **7. 검증 및 결과**

- http://ongi.today/ → HTTPS 리디렉션
- /.well-known/acme-challenge 요청 성공 (200 OK)
- proxy_pass /auth/login/kakao → 백엔드 정상 연결
- 프론트엔드 정적 파일 정상 로드
- nginx -s reload 오류 없음

---

## **8. 예방 대책**

- Docker Compose 템플릿 표준화: 볼륨·네트워크 설정 스니펫화
- 문서화: certbot·nginx 설정 가이드 업데이트
- 모니터링 알림: 인증 실패 시 Slack/Discord 자동 알림

---

## **9. 결론 및 권고 사항**

- Docker 환경에서는 **명시적 볼륨 마운트**와 **커스텀 네트워크** 설정이 필수
- 컨테이너 내부에서 systemd 대신 nginx -s reload 또는 docker kill -s HUP 사용
- 설정 변경 후 **docker-compose down/up** 으로 깨끗하게 재시작 권장

---

## **10. 부록**

- **관련 링크**
    - Docker Compose 볼륨 마운트: https://docs.docker.com/compose/compose-file/volumes/
    - Certbot Webroot Plugin: https://certbot.eff.org/docs/using.html#webroot
    - Nginx Reload in Docker: https://docs.nginx.com/nginx/admin-guide/runtime-control/#reloading
