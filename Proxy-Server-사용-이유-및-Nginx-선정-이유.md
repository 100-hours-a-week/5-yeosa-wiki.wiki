## Proxy Server 사용 이유

---

- 로드 밸런싱

- 보안 강화 - 백엔드 서버 직접 노출 방지

- SSL 종료 - HTTPS 요청을 프록시에서 처리 후 내부는 HTTP로 전달

- 정적 파일 처리 - HTML/CSS/JS 이미지 등은 프록시에서 캐싱 및 서빙

- 서버 장애 대응 - 헬스체크 기반으로 장애 서버 제외

- 도메인 매핑 - 여러 도메인을 하나의 프록시에서 라우팅 가능

---

- BIgBang 배포에서 `보안강화`, `도메인 매핑`, `SSL 종료`를 이유로 사용
---
<h2>Apache vs Nginx</h2>
<h3>Apache</h3>
<ul>
<li><strong>멀티 프로세스 / 멀티 쓰레드 기반의 구조</strong></li>
<li>요청마다 프로세스 또는 쓰레드를 생성하거나, 풀(pool)에서 꺼내 처리하는 식</li>
<li>Apache는 3가지 <strong>MPM (Multi-Processing Module)</strong> 중 하나를 선택해 동작</li>
</ul>
<hr>
<ul>
<li>
<p>Prefork 방식 - 멀티 프로세스 기반</p>
<ul>
<li>요청이 올 때마다 프로세스를 생성하는 방식</li>
<li>손님이 올 떄마다 새로운 테이블에 앉히고 테이블을 돌아다니면서 업무를 처리하는 방식</li>
<li><strong>장점</strong>: 안정적, 요청 간 간섭 없음</li>
<li><strong>단점</strong>: 메모리 사용량 높음, 동시 처리 성능 떨어짐</li>
</ul>
<pre><code>[클라이언트 요청]
     ↓
Apache Master Process
     ↓
미리 생성된 Child Process 중 하나가 요청 처리
     ↓
요청마다 독립된 프로세스가 응답 생성
     ↓
클라이언트에게 응답 전달
</code></pre>
</li>
<li>
<p>Worker 방식 - 멀티 쓰레드 기반</p>
<ul>
<li>요청이 올 때마다 새로운 스레드를 생성하는 방식</li>
<li>가로로 긴 테이블을 하나 두고, 손님이 올 때마다 해당 테이블에 앉히고 돌아다니면서 업무를 처리하는 방식</li>
<li><strong>장점</strong>: 메모리 절약, 성능 개선</li>
<li><strong>단점</strong>: 쓰레드 충돌 방지 필요 (스레드 안전한 모듈만 사용)</li>
</ul>
<pre><code>[클라이언트 요청]
     ↓
Apache Master Process
     ↓
Child Process 1개 선택 → 내부 쓰레드 풀에서 쓰레드 할당
     ↓
쓰레드가 요청 처리 후 응답 반환
</code></pre>
</li>
<li>
<p>Event 방식 (Worker 개선판)</p>
<ul>
<li><strong>장점</strong>: 커넥션 유지를 이벤트 기반으로 처리 → Keep-Alive 효율 ↑</li>
<li><strong>단점</strong>: 완전한 비동기는 아님, 여전히 쓰레드 기반</li>
</ul>
<pre><code>[클라이언트 요청]
     ↓
Event Dispatcher (non-blocking I/O)
     ↓
쓰레드가 요청 헤더 처리 → Keep-Alive 요청은 이벤트 기반으로 대기
     ↓
필요 시 쓰레드 할당하여 본문 처리 및 응답
</code></pre>
</li>
</ul>
<h3>Nginx</h3>
<ul>
<li><strong>이벤트 기반, 논블로킹 I/O, 싱글 쓰레드</strong> 구조로 설계</li>
<li>수천 개의 요청을 <strong>소수의 worker 프로세스</strong>로 동시에 처리할 수 있음</li>
</ul>
<p><strong>구성 요소</strong></p>

구성 요소 | 설명
-- | --
Master Process | 설정 파일 관리, worker 생성 및 관리
Worker Process | 클라이언트 요청 처리, 일반적으로 CPU 수만큼 실행
Event Loop | 커넥션을 감시하고 이벤트가 발생하면 처리하는 루프
Modules | 정적 파일, 프록시, 로깅 등 다양한 기능 모듈화


<ul>
<li>요청 처리 흐름</li>
</ul>
<pre><code>[1] 클라이언트 연결 시도 (TCP)
     ↓
[2] OS 커널에서 Nginx Master Process에 전달
     ↓
[3] Master는 Worker 중 하나에 커넥션을 넘김
     ↓
[4] Worker Process의 Event Loop가 커넥션 수신
     ↓
[5] 요청(Request) 읽기 → 모듈 처리 (proxy_pass, static, 등)
     ↓
[6] 응답(Response) 생성 후 전송
     ↓
[7] 커넥션 종료 or Keep-Alive 처리
</code></pre>
<ul>
<li>Nginx의 핵심 개념: 이벤트 기반 아키텍처</li>
</ul>
<pre><code>[ 이벤트 루프 (epoll, kqueue 등) ]
- I/O 준비 상태만 감시
- 준비되면 한 번에 여러 요청 처리
</code></pre>
<ul>
<li>1개의 프로세스가 수천 개의 연결을 동시에 핸들링 가능</li>
<li>블로킹 없음, 리소스 사용량 매우 적음</li>
</ul>
<hr>
<h2>결론</h2>
<h3>Proxy 사용 이유</h3>
<ul>
<li>주장
<ul>
<li>사용자 요청을 직접 백엔드 서버에 전달하지 않고, 프록시 서버를 중간에 두어 시스템의 안정성, 확장성, 보안성을 확보해야 한다</li>
</ul>
</li>
<li>논리
<ul>
<li>프록시 서버는 보안 강화를 위한 방화벽 역할, 정적 자원 캐싱, SSL 종료 등을 수행하며, 이는 고가용성 시스템 설계의 핵심</li>
</ul>
</li>
<li>근거
<ul>
<li>프록시 서버를 통해 내부 서버 구조를 숨김으로써 직접적인 공격으로부터 백엔드 보호 가능.</li>
<li>HTTPS 요청을 프록시 서버에서 해석하고 백엔드에는 HTTP로 전달하면, SSL 처리 부하를 줄일 수 있음.</li>
<li>정적 리소스는 프록시에서 직접 제공함으로써 백엔드 부하 감소 및 응답 속도 향상 가능.</li>
<li>장애가 발생한 백엔드 서버를 자동으로 제외시키는 헬스체크 기반 장애 대응 로직 구성 가능.</li>
</ul>
</li>
</ul>
<hr>
<h3>Apache 대신 Nginx를 선택한 이유</h3>
<ul>
<li>주장
<ul>
<li>Apache보다 Nginx가 현대 웹 아키텍처(MSA, 컨테이너, 클라우드)에 더 적합하며, 고성능/저자원으로 운영 가능하므로 선정함</li>
</ul>
</li>
<li>논리
<ul>
<li>Nginx는 비동기 이벤트 기반 아키텍처를 채택해 다수의 동시 요청을 처리하는 데 적합하고, 정적 파일 서빙, 리버스 프록시, 로드밸런싱 등 프록시 기능이 기본 내장되어 있어 복잡한 구성 없이도 실무 환경에 최적화되어 있음</li>
</ul>
</li>
<li>근거
<ul>
<li>수만 개의 동시 접속을 적은 수의 워커 프로세스로 처리할 수 있는 고성능 구조 (이벤트 루프 기반)</li>
<li>정적 파일 처리 성능이 Apache 대비 2~5배 이상 빠름 (<code>sendfile</code>, <code>zero-copy</code> 기반)</li>
<li>설정 구조가 YAML, Helm, Terraform과 연계해 IaC(Infrastructure as Code)에 최적화되어 있음
<ul>
<li>Helm, Terraform 등 IaC 도구들은 모두 Nginx를 <strong>기본 모듈 또는 Chart로 지원</strong></li>
</ul>
</li>
<li>쿠버네티스 환경에서는 Ingress Controller로 사실상 표준처럼 사용됨
<ul>
<li>Kubernetes 공식 문서는 <code>nginx</code>를 <strong>Ingress Controller 예시의 기본값</strong>으로 명시</li>
</ul>
</li>
<li>Docker, CI/CD, 마이크로서비스 등 현대 DevOps 워크플로우에 친화적
<ul>
<li>Nginx 공식 Docker 이미지 제공</li>
<li><code>.nginx.conf</code>만 교체하면 바로 이미지 재빌드 없이 설정 반영 가능하기에 CI/CD 환경에서 <strong>빌드, 테스트, 배포 자동화에 용이한 구조라고 할 수 있음</strong></li>
</ul>
</li>
<li>Apache는 쓰레드 기반으로 자원 소모가 많고, 구성 복잡성도 크며, 정적/동적 혼합 처리 성능이 낮음</li>
</ul>
</li>
</ul>
<!-- notionvc: fc285e3a-b05d-4bc5-907f-823ed4ba8ce0 -->