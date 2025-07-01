<html>
<head>

</head>
<body>

<p class="p1"><span class="s1"><h1><b>Proxy Server 사용 이유</b></h1></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><b>로드 밸런싱</b><b></b></p>
</li><li>
<p class="p1"><span class="s1"><b>보안 강화</b></span> – 백엔드 서버 직접 노출 방지</p>
</li><li>
<p class="p1"><span class="s1"><b>SSL 종료</b></span> – HTTPS 요청을 프록시에서 처리 후 내부는 HTTP로 전달</p>
</li><li>
<p class="p1"><span class="s1"><b>정적 파일 처리</b></span> – HTML/CSS/JS/이미지 등을 프록시에서 캐싱 및 서빙</p>
</li><li>
<p class="p1"><span class="s1"><b>서버 장애 대응</b></span> – 헬스체크 기반으로 장애 서버 자동 제외</p>
</li><li>
<p class="p1"><span class="s1"><b>도메인 매핑</b></span> – 여러 도메인을 하나의 프록시에서 라우팅 가능</p>
</li></ul></span></p>
<p class="p2"><br></p>
<blockquote style="margin: 0.0px 0.0px 0.0px 15.0px; font: 14.0px '.AppleSystemUIFont'; color: #0e0e0e"><span class="s2"><b>BigBang 배포</b></span>에서는 <span class="s3">보안 강화</span>, <span class="s3">도메인 매핑</span>, <span class="s3">SSL 종료</span>를 이유로 프록시 서버를 사용했습니다.</blockquote>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><b>Apache vs Nginx</b></h1></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1"><h2><b>Apache</b></h2></span></p>
<p class="p2"><br></p>
<p class="p4">Apache는 <span class="s2"><b>멀티 프로세스/멀티 쓰레드 기반</b></span> 구조로, 3가지 MPM(Multi-Processing Module) 중 하나를 선택해 동작합니다.</p>
<p class="p2"><br></p>
<p class="p1"><span class="s1"><h3><b>1. Prefork 방식</b></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1"><b>구조</b></span>: 멀티 프로세스 기반</p>
</li><li>
<p class="p1"><span class="s1"><b>장점</b></span>: 안정적, 요청 간 간섭 없음</p>
</li><li>
<p class="p1"><span class="s1"><b>단점</b></span>: 메모리 사용량 높음, 동시 처리 성능 떨어짐</p>
</li></ul></span></p>


<pre><code>[클라이언트 요청]
     ↓
Apache Master Process
     ↓
미리 생성된 Child Process 중 하나가 요청 처리
     ↓
요청마다 독립된 프로세스가 응답 생성
     ↓
클라이언트에게 응답 전달</code></pre>


<p class="p1"><span class="s1"><h3><b>2. Worker 방식</b></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1"><b>구조</b></span>: 멀티 쓰레드 기반</p>
</li><li>
<p class="p1"><span class="s1"><b>장점</b></span>: 메모리 절약, 성능 개선</p>
</li><li>
<p class="p1"><span class="s1"><b>단점</b></span>: 쓰레드 충돌 방지 필요 (스레드 안전한 모듈만 사용)</p>
</li></ul></span></p>


<pre><code>[클라이언트 요청]
     ↓
Apache Master Process
     ↓
Child Process 선택 → 내부 쓰레드 풀에서 쓰레드 할당
     ↓
쓰레드가 요청 처리 후 응답 반환</code></pre>


<p class="p1"><span class="s1"><h3><b>3. Event 방식 (Worker 개선판)</b></h3></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1"><b>구조</b></span>: 이벤트 기반 I/O + 스레드</p>
</li><li>
<p class="p1"><span class="s1"><b>장점</b></span>: Keep-Alive 효율 ↑</p>
</li><li>
<p class="p1"><span class="s1"><b>단점</b></span>: 완전한 비동기 아님</p>
</li></ul></span></p>


<pre><code>[클라이언트 요청]
     ↓
Event Dispatcher (non-blocking I/O)
     ↓
쓰레드가 요청 헤더 처리 → Keep-Alive 요청은 이벤트 기반으로 대기
     ↓
필요 시 쓰레드 할당하여 본문 처리 및 응답</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>Nginx</b></h2></span></p>
<p class="p2"><br></p>
<p class="p3">Nginx는 <span class="s2"><b>이벤트 기반, 논블로킹 I/O, 싱글 쓰레드</b></span> 구조로 설계되어, 소수의 worker 프로세스로 수천 개의 요청을 동시에 처리할 수 있습니다.</p>



구성 요소 | 설명
-- | --
Master Process | 설정 파일 관리, worker 생성 및 관리
Worker Process | 클라이언트 요청 처리 (보통 CPU 수 만큼 실행)
Event Loop | 커넥션을 감시 → 이벤트 발생 시 처리
Modules | 정적 파일, 프록시, 로깅 등 다양한 기능 모듈화



<pre><code>[1] 클라이언트 연결 시도 (TCP)
     ↓
[2] OS 커널에서 Nginx Master Process에 전달
     ↓
[3] Master는 Worker 중 하나에 커넥션을 넘김
     ↓
[4] Worker Process의 Event Loop가 커넥션 수신
     ↓
[5] 요청 읽기 → 모듈 처리(proxy_pass, static 등)
     ↓
[6] 응답 생성 후 전송
     ↓
[7] 커넥션 종료 or Keep-Alive 처리</code></pre>


<p class="p1"><span class="s1"><ul><li>
<p class="p1"><span class="s1"><b>핵심 개념</b></span>: 이벤트 루프(epoll, kqueue 등)</p>
<p class="p2"><span class="s2"><ul><li>
<p class="p1">I/O 준비 상태만 감시 → 준비되면 한 번에 여러 요청 처리</p>
</li></ul></span></p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h1><b>결론</b></h1></span></p>
<p class="p2"><br></p>
<p class="p1"><span class="s1"><h2><b>1. Proxy 사용 이유</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><b>주장</b><b></b></p>
<p class="p2">사용자 요청을 직접 백엔드 서버에 전달하지 않고, 프록시 서버를 중간에 두어 시스템의 안정성, 확장성, 보안성을 확보해야 합니다.</p>
</li><li>
<p class="p1"><b>논리</b><b></b></p>
<p class="p2">프록시 서버는 방화벽 역할, 정적 자원 캐싱, SSL 종료 등을 수행하며, 이는 고가용성 시스템 설계의 핵심입니다.</p>
</li><li>
<p class="p1"><b>근거</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">내부 서버 구조를 숨김으로써 직접 공격으로부터 백엔드 보호</p>
</li><li>
<p class="p1">HTTPS 요청을 프록시에서 해석 후 HTTP로 전달하여 SSL 처리 부하 감소</p>
</li><li>
<p class="p1">정적 리소스 프록시 제공으로 백엔드 부하 감소 및 응답 속도 향상</p>
</li><li>
<p class="p1">헬스체크 기반 장애 서버 자동 제외로 서비스 안정성 확보</p>
</li></ul></span></p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>2. Apache 대신 Nginx를 선택한 이유</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><b>주장</b><b></b></p>
<p class="p2">Nginx가 현대 웹 아키텍처(MSA, 컨테이너, 클라우드)에 더 적합하며, 고성능·저자원 운영이 가능하기 때문에 선정했습니다.</p>
</li><li>
<p class="p1"><b>논리</b><b></b></p>
<p class="p2">비동기 이벤트 기반 아키텍처로 다수 동시 요청 처리에 최적화되어 있으며, 정적 파일 서빙·리버스 프록시·로드밸런싱 등 프록시 기능이 기본 내장되어 있어 복잡한 구성 없이 실무 환경에 최적화됩니다.</p>
</li><li>
<p class="p1"><b>근거</b><b></b></p>
<p class="p2"><span class="s1"><ul><li>
<p class="p1">소수의 워커 프로세스로 수만 개 동시 접속 처리 가능</p>
</li><li>
<p class="p1">정적 파일 서빙 성능이 Apache 대비 2~5배 이상 우수 (<span class="s1">sendfile</span>, <span class="s1">zero-copy</span>)</p>
</li><li>
<p class="p1">Helm, Terraform 등의 IaC 도구와 자연스럽게 연계</p>
</li><li>
<p class="p1">Kubernetes Ingress Controller 표준으로 채택</p>
</li><li>
<p class="p1">Docker 공식 이미지 제공, CI/CD 자동화에 용이한 설정 구조</p>
</li></ul></span></p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>

</body>
</html>