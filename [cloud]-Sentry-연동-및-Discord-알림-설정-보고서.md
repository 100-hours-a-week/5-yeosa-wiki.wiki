<h2>1. 문서 개요</h2>
<ul>
<li><strong>작성자</strong>: 이유성</li>
<li><strong>작성일</strong>: 2025-06-28</li>
<li><strong>목적</strong>
<ul>
<li>Spring Boot 애플리케이션에서 발생하는 예외를 중앙에서 수집·모니터링하고</li>
<li>Discord 채널로 실시간 알림을 전송하여 운영 대응 효율성 및 가시성 확보</li>
</ul>
</li>
</ul>
<h2>2. 도입 배경</h2>
<ul>
<li><strong>기존 환경 및 이슈</strong>
<ul>
<li>애플리케이션 예외 발생 시 로그 파일에만 기록되어 모니터링 누락 위험</li>
<li>장애 발생 시 대응 팀이 에러 인지를 위해 직접 로그를 확인해야 함</li>
<li>DB 성능 병목, 슬로우 쿼리 등은 로그만으로는 추적이 어렵고, 진단까지 수시간 소요됨</li>
</ul>
</li>
<li><strong>비즈니스 요구사항</strong>
<ul>
<li>예외 발생 즉시 운영팀에게 알림 전송</li>
<li>예외 상세 정보(태그·추가 컨텍스트) 포함</li>
<li><strong>성능 병목(예: DB, 외부 API, JPA N+1 등) 발생 시점을 트랜잭션 단위로 시각화하여 조기 감지</strong></li>
<li><strong>에러 외에도 성능 저하 이슈까지 통합 관리할 수 있는 모니터링 체계 확보</strong></li>
</ul>
</li>
<li><strong>목표</strong>
<ol>
<li>Sentry를 이용한 예외 수집 및 가시성 확보</li>
<li>Discord 채널 연동으로 알림 자동화</li>
<li>MTTD(평균 오류 인지 시간) 단축</li>
<li>DB slow Query 확인 및 병목 지점 확인</li>
<li><strong>트랜잭션 성능 분석을 통해 전체 시스템 응답 속도 개선</strong></li>
</ol>
</li>
</ul>
<h2>3. 기술 선정 기준 및 비교</h2>
<ul>
<li><strong>평가 항목</strong>
<ol>
<li>기능 적합성 (예외 캡처·태그·컨텍스트 전송, APM 기능)</li>
<li>확장성 (다양한 언어·프레임워크 지원)</li>
<li>안정성 (SaaS 안정성, SDK 성능)</li>
<li>비용 효율성 (무료 티어 활용 가능 여부, Self-hosted 전환 옵션)</li>
<li>운영 편의성 (알림·대시보드 설정, APM 대시보드)</li>
</ol>
</li>
</ul>

대안 | 장점 | 단점
-- | -- | --
자체 로그 모니터링 스크립트 | 커스터마이징 자유도 높음 | 개발·유지보수 비용 과다
ELK Stack | 중앙 로그 수집 및 대시보드 제공 | 설치·운영 복잡, 알림 설정 추가 필요
Sentry | SDK 통합 간편 · 다양한 알림 채널 내장 · 무료 티어 | 고급 기능은 유료 플랜 필요


<h2>4. 도입 기술 개요</h2>
<ul>
<li><strong>기술명</strong>: Sentry</li>
<li><strong>버전 / 제품</strong>:
<ul>
<li>SDK: <code>io.sentry:sentry-spring-boot-starter:6.28.0</code></li>
<li>Gradle Plugin: <code>io.sentry.jvm.gradle</code> v5.6.0</li>
</ul>
</li>
<li><strong>주요 기능</strong>
<ul>
<li>예외 캡처 및 전송</li>
<li>태그·Extra 필드 지원</li>
<li>Trace 샘플링 (트랜잭션 성능 모니터링)</li>
<li>DB Slow Query 검출 및 병목 지점 분석 (APM 기능)</li>
<li>다양한 알림 통합 (Discord, Slack 등)</li>
</ul>
</li>
<li><strong>아키텍처 구성요소</strong>
<ol>
<li>Spring Boot 애플리케이션 내부 Sentry SDK</li>
<li>Sentry Ingest API (DSN)</li>
<li>Sentry Alert Rule (Discord Integration)</li>
<li>Sentry APM 대시보드</li>
</ol>
</li>
</ul>
<h2>5. 도입 이유 및 기대 효과</h2>
<ul>
<li><strong>핵심 필요성</strong>
<ul>
<li>예외 발생 시 로그 확인의 수동 작업 제거</li>
<li>운영팀의 실시간 대응 역량 강화</li>
<li>DB 성능 병목 및 Slow Query 자동 감지</li>
<li><strong>복잡한 트랜잭션 흐름 및 성능 문제를 시각화하여 병목 지점 명확화 필요</strong></li>
<li><strong>기존 로그 기반 진단의 한계를 보완하고, 전체 애플리케이션 흐름을 추적할 수단 필요</strong></li>
</ul>
</li>
<li><strong>APM(Application Performance Monitoring) 도입 필요성</strong>
<ul>
<li>단순 예외 감지 외에도 <strong>요청 흐름 전체에서 지연이 발생하는 구간 파악</strong>이 중요
<ul>
<li>DB 커넥션 획득, 외부 API 호출, Redis 접근 등에서의 <strong>처리 지연이 서비스 성능 저하의 핵심 원인</strong></li>
</ul>
</li>
<li>Sentry APM을 통해 <strong>각 트랜잭션의 처리 시간, 슬로우 쿼리, N+1 문제 등을 시각적으로 분석</strong></li>
<li>특히, <strong>Spring Boot + JPA 환경에서 발생하는 Lazy Loading, Join 지연 등</strong>을 직관적으로 확인 가능</li>
<li>운영 단계에서 <strong>장애 발생 이전에 성능 저하를 선제적으로 감지</strong>하는 수단이 됨</li>
</ul>
</li>
<li><strong>기대 효과</strong>
<ol>
<li>예외 인지 자동화 → MTTD 기존 30분 → 5분 이내 단축</li>
<li>태그·컨텍스트 정보 전송으로 원인 분석 시간 단축</li>
<li>운영팀 워크플로우 개선 (Discord 채널에서 바로 이슈 확인)</li>
<li><strong>APM 대시보드로 Query 성능 병목 파악 및 개선</strong></li>
<li><strong>트랜잭션 전체 흐름 시각화 → 병목 발생 구간 명확화</strong></li>
</ol>
</li>
<li><strong>비용 분석</strong>
<ul>
<li>운영 비용: 무료 티어 사용 시 월별 비용 없음</li>
<li>ROI 예측: 장애 대응 시간 단축에 따른 연간 인건비 절감 효과</li>
</ul>
</li>
</ul>
<!-- notionvc: aa11c76c-756c-4bad-838f-a9be6c8024b1 -->
<h2>6. 구현 및 운영 계획</h2>
<ul>
<li>
<p><strong>아키텍처 다이어그램</strong></p>

![image](https://github.com/user-attachments/assets/c2c088a8-3f69-4e78-b9d1-4e305634545c)


</li>
<li>
<p><strong>구현 단계</strong></p>
<ol>
<li>Gradle Plugin 및 의존성 추가</li>
<li><code>application.yml</code> DSN·환경 설정</li>
<li>TokenExceptionHandler, JwtAuthenticationFilter 에러 핸들러 작성</li>
<li>Sentry Web UI에서 Alert Rule 생성 (WHEN: An event is captured → THEN: Discord Integration)</li>
<li>테스트 시뮬레이션 및 알림 동작 검증</li>
</ol>
</li>
<li>
<p><strong>운영 절차</strong></p>
<ul>
<li>신규 예외 발생 시 Sentry 대시보드 우선 확인</li>
<li>APM 대시보드에서 Slow Query 및 병목 지점 분석</li>
<li>Discord 알림 로그와 비교해 근본 원인 분석</li>
<li>필요 시 Alert Rule 및 대시보드 튜닝</li>
</ul>
</li>
</ul>
<h2>7. 결과 및 평가</h2>

지표 | 도입 전 | 도입 후
-- | -- | --
MTTD | 평균 30분 | 평균 3분
예외 캡처율 | 약 70% (로그 기반 누락 발생) | 100%
운영팀 알림 딜레이 | 수동 확인 필요 | 알림 즉시 전송


<ul>
<li><strong>학습 및 개선 사항</strong>
<ul>
<li>Alert Rule 조건을 <code>An event is captured by Sentry</code>로 변경하여 1회성 에러도 알림</li>
<li>동일 이슈 반복 시 5분 간격으로만 알림 전송되도록 Action Interval 설정</li>
</ul>
</li>
</ul>
<h2>8. 결론 및 향후 계획</h2>
<ul>
<li><strong>요약</strong>
<ul>
<li>Sentry 연동으로 예외 모니터링 자동화 및 실시간 알림 체계 구축 완료</li>
<li>운영 효율성과 가시성 크게 향상</li>
<li>APM 기능을 통해 DB 성능 병목 모니터링 및 개선 방향 확보</li>
</ul>
</li>
<li><strong>향후 과제</strong>
<ol>
<li>사용자 컨텍스트(회원 ID, 요청 경로) 태그 추가 연동</li>
<li>트랜잭션 트레이싱(Performance Monitoring) 도입 검토</li>
<li>알림 대상 확대 (Slack, Email) 및 우선순위별 채널 분류</li>
<li>비용 최적화를 위한 Self-hosted Sentry 전환 검토</li>
</ol>
</li>
</ul>
<h2>9. 부록</h2>
<ul>
<li><strong>참조 문서 및 링크</strong>
<ul>
<li>Sentry 공식 가이드: <a href="https://docs.sentry.io/platforms/java/guides/spring-boot/">https://docs.sentry.io/platforms/java/guides/spring-boot/</a></li>
</ul>
</li>
<li><strong>용어 정의</strong>
<ul>
<li>DSN: Data Source Name, Sentry 이벤트 전송 URL</li>
<li>MTTD: Mean Time To Detect, 평균 인지 시간</li>
<li>Trace 샘플링: 성능 트레이스 수집 비율 설정</li>
<li>ROI : 투자 수익률(Return on Investment)의 약자</li>
</ul>
</li>
</ul>
<!-- notionvc: 752b7865-9acf-4384-8c11-31c1d32f2705 -->
