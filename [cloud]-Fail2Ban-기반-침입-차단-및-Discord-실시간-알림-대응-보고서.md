## **1. 문서 개요**

- **작성자**: aaron.lee(이유성)/클라우드
- **작성일**: 2025-06-28
- **목적**
    - MVP 서비스 출시 직후 발생한 외부 공격 시도에 대응한 기술적 조치를 문서화하고, Fail2Ban 기반의 초기 탐지 체계에서 Cloud Armor 및 네트워크 구조 개선에 이르는 대응 및 개선 과정을 공유함으로써 향후 인프라 보안 전략 수립에 기여합니다.

---

## **2. 사건 개요**

- **시기**: 2025년 5월 말, MVP 서비스 출시 직후
- **현상**: Nginx 로그 급증 및 의심스러운 접근 시도 탐지
- **대상 인스턴스**: GCP asia-northeast3 리전, 단일 퍼블릭 서브넷 인스턴스

![image](https://github.com/user-attachments/assets/57147b21-f174-4b16-ac0b-22bcd3b6c035)

### **핵심 문제**

- .env, .git/config, wp-admin 등 민감 경로 요청 다수
- Shodan 등록을 통한 외부 노출
- SSH, HTTP 포트 대상으로 무차별 대입 및 스캐닝 시도

![image](https://github.com/user-attachments/assets/b649c073-19ab-431b-9e4a-94adb9824c1d)

<hr>
<h2><strong>3. 주요 정황 요약</strong></h2>

항목 | 내용
-- | --
도메인 | ongi.today, www.ongi.today
IP 주소 | 34.64.124.42 (Shodan 등록됨)
오픈 포트 | 22 (SSH), 443 (HTTPS)
공격 유형 | .env, .git/config 등 민감 경로 요청SSH 포트 대상 무차별 대입악성 User-Agent 사용 (sqlmap, nikto)RCE 시도 URL 요청 등


<hr>
<!-- notionvc: 1070b9e2-aedb-46a9-a6aa-e6e0ce73d60e -->

## **4. 초기 대응: Nginx 기반 기본 방어**

### **4.1 HTTPS 강제화**

```
server {
    listen 80;
    server_name ongi.today www.ongi.today;
    return 301 https://$host$request_uri;
}
```

- 모든 HTTP 요청을 HTTPS로 리디렉션하여 MITM 방지

### **4.2 도메인 통일 (www 제거)**

```
server {
    server_name www.ongi.today;
    return 301 https://ongi.today$request_uri;
}
```

- 세션 및 인증 쿠키 일관성 유지

### **4.3 Reverse Proxy 구조 분리**

```
location /api/ {
    proxy_pass http://spring_backend;
    ...
}
upstream spring_backend {
    server localhost:8080;
}
```

- Spring Boot는 외부 직접 접근 불가 (로컬 프록시 처리)

### **4.4 SPA 대응**

```
location / {
    try_files $uri /index.html;
}
```

- 경로 요청 시 SPA index.html로 대응, 정보 노출 방지

---

<h2><strong>5. Fail2Ban 도입 배경 및 구성</strong></h2>
<h3><strong>도입 배경</strong></h3>
<ul>
<li>정적 규칙 기반 Nginx 설정만으로는 악성 요청 탐지 및 대응에 한계</li>
<li>로그 기반 실시간 IP 차단 필요성 대두</li>
</ul>
<h3><strong>커스텀 필터 목록</strong></h3>

필터 이름 | 탐지 목적
-- | --
nginx-sensitive-paths | .env, .git, URL 인코딩 요청 감지
nginx-malformed | 인코딩된 비정상 요청 (\x...) 탐지
nginx-rce-attack | eval, auto_prepend_file 등 RCE 시도 탐지
nginx-scan-attack | WordPress, 백오피스 경로 스캔 탐지
phpinfo-scan | phpinfo() 접근 탐지
nginx-badbots | sqlmap, nikto 등 스캐너 탐지
nginx-4xx | 4xx 과다 요청 감지 (DoS 전조 대응)


<hr>
<!-- notionvc: c7ed1514-b93d-46df-bc66-69c606834ed9 -->

## **6. Fail2Ban 필터 예시**

### **nginx-sensitive-paths.conf**

```
[Definition]
failregex = ^<HOST> -.*"(GET|POST|HEAD).* (/\.env|/\.git/config|/%%[0-9a-fA-F]{2,}).*" [23]0[01] .*
ignoreregex =
```

### **nginx-malformed.conf**

```
[Definition]
failregex = ^<HOST> -.*"[^"]*\\x[0-9a-fA-F]{2,}[^"]*" (200|301|400|403|404|499|500|502|503)
ignoreregex =
```

![image](https://github.com/user-attachments/assets/5261ad04-1764-44e0-bb4b-076f8e1f12c0)


<h2><strong>7. Fail2Ban의 한계와 보완 전략</strong></h2>
<h3><strong>한계</strong></h3>
<ul>
<li>정규표현식 기반 필터는 우회 가능</li>
<li>L7 보안 미지원 (Payload 분석 불가)</li>
<li>인스턴스 단위 차단에 그침 (VPC 네트워크 레벨 방어 부족)</li>
</ul>
<h3><strong>보완책</strong></h3>
<ul>
<li><strong>3-Tier 구조로 전환</strong>: 프론트, 백엔드, DB 분리 → 보안 도메인 구분</li>
<li><strong>Cloud Armor 도입</strong>:
<ul>
<li>L7 기반 보안 룰 (User-Agent, URI, 국가 등)</li>
<li>Bot 차단, RCE 탐지 룰 설정 가능</li>
</ul>
</li>
<li><strong>네트워크 재설계</strong>:
<ul>
<li>퍼블릭 → 프라이빗 서브넷으로 전환</li>
<li>VPN/Bastion을 통한 제한적 접속 허용</li>
<li>외부 서비스는 GCS+CDN 조합으로만 노출</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>8. 보안 아키텍처 요약</strong></h2>

항목 | 내용
-- | --
Reverse Proxy | Nginx (HTTPS 강제, SPA 대응, Backend 프록시 분리)
실시간 차단 | Fail2Ban + Discord Webhook 연동
고급 보안 | GCP Cloud Armor (L7 기반 필터링, GeoIP 정책 등)
네트워크 구조 | 3-Tier (Frontend: Nginx, Backend: Spring Boot, DB: CloudSQL)
외부 노출 최소화 | GCS 정적 콘텐츠 + HTTPS CDN 만 노출, 나머지는 Private Subnet
관측성 구성 | Cloud Logging + Monitoring, 향후 Loki/Grafana 도입 예정

<h2><strong>9. 향후 계획</strong></h2>

항목 | 개선 방향
-- | --
인프라 아키텍처 | 단일 → 3-Tier 분산 구조
보안 방어체계 | Cloud Armor 도입, Fail2Ban 지속 유지
네트워크 정책 | Private Subnet + NAT + Bastion/VPN 구조 완비
Rate Limit | 인증 요청에 대한 limit_req 설정으로 DoS 대응
APM 도입 | 클라우드 네이티브 APM(Grafana Cloud, Datadog 등) 검토 중


<!-- notionvc: 78429ee1-a418-41cf-a251-c77f9de66518 -->

<hr>
<h2><strong>10. 결론</strong></h2>
<ul>
<li>본 보안 대응은 Fail2Ban 기반의 빠른 1차 대응과 함께, 구조적 보안 전환을 통해 실질적인 방어 체계를 갖추는 전환점이 되었습니다.</li>
<li>MVP 단계에서의 취약점 노출을 교훈 삼아, GCP Cloud Armor 및 네트워크 구조 개선을 통해 보안 내성을 강화하였습니다.</li>
<li>추후 운영 단계에선 APM/로그 통합, CDN 캐시 튜닝, Bot Traffic 분석 등으로 더 높은 수준의 관측성과 방어 체계를 마련할 계획입니다.</li>
</ul>
<!-- notionvc: 597e1a05-25d8-4473-a36b-e1d676280625 -->