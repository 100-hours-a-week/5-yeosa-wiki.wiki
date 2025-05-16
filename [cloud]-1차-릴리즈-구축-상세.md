## 환경

- ubuntu 22.04 LTS

## 폴더 구조
```bash
/opt/app/
├── nginx/
│   └── nginx.conf           # Nginx 설정 파일 
├── frontend/
│   ├── build/               # React 빌드 결과물 (npm run build 후 복사됨)
│   └── src/                 # React 소스 (선택적으로 유지)
├── backend/
│   └── app.jar              # Spring Boot 빌드 결과물 (e.g. ./build/libs/app.jar)
└── log/
    └── backend.log
```

## Nignx 설치 스크립트
```bash
sudo apt update
# nginx 설치에 필요한 라이브러리 설치
sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring

# nginx 공식 패키지를 안전하게 설치하기 위한 보안 조치
curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null
gpg --dry-run --quiet --no-keyring --import --import-options import-show /usr/share/keyrings/nginx-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/ubuntu `lsb_release -cs` nginx" \
    | sudo tee /etc/apt/sources.list.d/nginx.list
    
# nginx 설치
sudo apt update
sudo apt install nginx

# vi 설치
sudo apt update
sudo apt install vim -y

```

## Nginx 실행 및 상태 확인
```bash
sudo apt update
# nginx 설치에 필요한 라이브러리 설치
sudo apt install curl gnupg2 ca-certificates lsb-release ubuntu-keyring

# nginx 공식 패키지를 안전하게 설치하기 위한 보안 조치
curl https://nginx.org/keys/nginx_signing.key | gpg --dearmor \
    | sudo tee /usr/share/keyrings/nginx-archive-keyring.gpg >/dev/null
gpg --dry-run --quiet --no-keyring --import --import-options import-show /usr/share/keyrings/nginx-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/ubuntu `lsb_release -cs` nginx" \
    | sudo tee /etc/apt/sources.list.d/nginx.list
    
# nginx 설치
sudo apt update
sudo apt install nginx

# vi 설치
sudo apt update
sudo apt install vim -y

```

## Nignx 로그 확인
```bash
/var/log/nginx/
```
- 위 경로에 `access.log`와 `error.log` 파일이 있다
    - `access.log` - Nginx 서버로 접근한 요청에 대한 정보
    - `error.log` - 파일에는 에러 메시지에 대한 내용
- 실시간 로그 확인
```bash
tail -f access.log
```

## Nginx 설정 파일 수정 시 반영하는 명령어
```bash
# Nginx 설정 파일 중 문법 에러가 있는 지 체크
sudo nginx -t

# Nginx의 설정 파일이 바뀐 경우 아래 명령어를 입력해줘야 설정 파일이 반영된다.
sudo nginx -s reload
```
## Nginx 설정 파일
`/opt/app/nginx/nginx.conf`



설정 | 설명
-- | --
Host $host | 사용자가 요청한 도메인 이름 전달 (www.ongi.p-e.kr)
X-Real-IP $remote_addr | 클라이언트의 실제 IP 주소 전달
X-Forwarded-For $proxy_add_x_forwarded_for | 여러 프록시를 거쳐 온 경우, 전체 경로상의 IP 리스트 전달

### nginx.conf 1.0
### 설명

- 정적 파일 서빙 설정
- fe, be, ai 초기 설정

```bash
# 요청 제한 영역 정의: 클라이언트 IP별 초당 3회 요청 허용, 일단 빼기
# limit_req_zone $binary_remote_addr zone=mylimit:10m rate=3r/s;

# Spring Boot 백엔드 (로드밸런싱)
upstream spring_backend {
    server localhost:8080;
    #server localhost:8081;
}

# FastAPI AI 서버 (다른 VM의 프라이빗 IP)
upstream fastapi_server {
    server 10.0.2.100:8000;
}

server {
    listen 80;
    server_name ongi.today www.ongi.today;  # ✅ 실제 DNS 도메인

    root /opt/app/5-yeosa-ongi-fe/dist;
    index index.html;

    # 요청 제한 적용, 일단 빼기
    #limit_req zone=mylimit burst=10 nodelay;

    # 정적 파일 서빙 (assets 디렉토리)
    location /assets/ {
        alias /opt/app/5-yeosa-ongi-fe/dist/assets/;
        try_files $uri $uri/ =404;
        expires 1y;
        add_header Cache-Control "public, no-transform";
        access_log off;
    }

    # public 폴더의 정적 파일 서빙
    location /public/ {
        alias /opt/app/5-yeosa-ongi-fe/dist/public/;
        try_files $uri $uri/ =404;
        expires 1y;
        add_header Cache-Control "public, no-transform";
        access_log off;
    }

    # Spring Boot API 요청 프록시
    location /api/ {
        proxy_pass http://spring_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # FastAPI AI 요청 프록시
    location /ai/ {
        proxy_pass http://fastapi_server;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # React SPA 라우팅 처리
    location / {
        try_files $uri /index.html;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # 오류 페이지 처리
    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }
}

```
### nginx.conf 1.1
### 수정및 추가한 내용

- [[ongi.today](http://ongi.today/)](http://ongi.today) 리디렉션
- OAuth 요청 분리
- certboot을 활용해 HTTPS 붙임

```bash
# www.ongi.today → ongi.today 로 리디렉션
server {
    server_name www.ongi.today;
    return 301 https://ongi.today$request_uri;
		# www.ongi.today로 온 요청 -> ongi.today로 리다이렉트
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/ongi.today/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/ongi.today/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

# 메인 서비스 도메인
server {
    server_name ongi.today;
		# ongi.today 요청을 처리할 메인 서버 블록.
    root /opt/app/5-yeosa-ongi-fe/dist; # React로 빌드된 정적 파일 경로
    index index.html; # 기본 파일

    # 정적 파일: assets
    location /assets/ { # /assets/로 시작하는 요청 처리
		    # 실제 파일 시스템 경로를 alias로 지정
        alias /opt/app/5-yeosa-ongi-fe/dist/assets/;
        try_files $uri $uri/ =404; # 파일이 없으면 404 에러 반환.
        expires 1y; # 브라우저 캐싱 설정 (1년 동안 캐시).
        add_header Cache-Control "public, no-transform";
        access_log off; # 로그를 남기지 않음.
    }

    # 정적 파일: public
    location /public/ {
        alias /opt/app/5-yeosa-ongi-fe/dist/public/;
        try_files $uri $uri/ =404;
        expires 1y;
        add_header Cache-Control "public, no-transform";
        access_log off;
    }

    # 카카오 로그인은 Spring Boot 백엔드로
    location ~ ^/auth/login/kakao {
		    # /auth/login/kakao 요청을 Spring Boot 서버로 리버스 프록시
		    # 백엔드 서버가 클라이언트 IP 등 원본 요청 정보를 알 수 있도록 헤더 추가.
        proxy_pass http://spring_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 카카오 콜백은 React가 처리
    location = /auth/callback/kakao {
        try_files $uri /index.html;
        add_header Cache-Control "no-cache, no-store, must-revalidate";
        # 정확히 /auth/callback/kakao 요청이 들어오면 
        # React의 SPA 라우팅을 위해 index.html로 반환
    }

    # /auth/ 요청은 Spring Boot 백엔드로
    location /auth/ { # 모든 /auth/ 요청을 백엔드로 프록시.
        proxy_pass http://spring_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Origin $http_origin;
        proxy_set_header Access-Control-Allow-Origin $http_origin;
        proxy_set_header Access-Control-Allow-Credentials true;
        proxy_set_header Access-Control-Allow-Methods "GET, POST, OPTIONS";
        proxy_set_header Access-Control-Allow-Headers "DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Authorization";
    }

    # Spring Boot API
    location /api/ { # /api/로 시작하는 요청도 모두 백엔드로 전달
        proxy_pass http://spring_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # SPA 라우팅 처리
    location / {
        try_files $uri /index.html; # 경로에 실제 파일이 없으면 index.html로 처리.
        add_header Cache-Control "no-cache, no-store, must-revalidate";
    }

    # 오류 페이지 처리
    error_page 500 502 503 504 /50x.html;
    location = /50x.html {
        root /usr/share/nginx/html;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/ongi.today/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/ongi.today/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

# Spring Boot 백엔드 서버 정의
upstream spring_backend {
    server localhost:8080;
}

# FastAPI AI 서버 정의
upstream fastapi_server {
    server 34.22.98.210;
}

# HTTP to HTTPS 리디렉션
server { # HTTP 요청은 무조건 HTTPS로 리디렉션
    listen 80;
    server_name ongi.today www.ongi.today;
    return 301 https://$host$request_uri;
}
```

<h2>역할별 구조</h2>

역할 | 설명
-- | --
SSL 처리 | Let's Encrypt 기반 HTTPS 인증
정적 파일 처리 | React 빌드 결과인 /dist 사용
백엔드 연동 | Spring Boot 서버(8080)
CORS | 직접 헤더 추가하여 해결
SPA 라우팅 | try_files로 index.html fallback
리디렉션 | www → non-www, HTTP → HTTPS
오류 처리 | /usr/share/nginx/html/50x.html

`/etc/nginx/nginx.conf`

```bash
events {
    worker_connections 1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout 65;

    include /opt/app/nginx/nginx.conf;
}
```

## Certbot을 활용하여 HTTPS 적용
- Certbot 설치

```bash
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

- 인증서 발급

```bash
sudo certbot --nginx -d <도메인 주소>
```

## Backend, Frontend, DB
[Backend 스크립트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-1%EC%B0%A8-%EB%A6%B4%EB%A6%AC%EC%A6%88-BE-Script) <br>
[Frontend 스크립트](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5Bcloud%5D-1%EC%B0%A8-%EB%A6%B4%EB%A6%AC%EC%A6%88-FE-Script) <br>