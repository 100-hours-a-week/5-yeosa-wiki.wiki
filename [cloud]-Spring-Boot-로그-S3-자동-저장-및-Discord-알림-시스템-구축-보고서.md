<h2>1. 문서 개요</h2>
<ul>
<li><strong>작성자</strong>: aaron.lee(이유성)/클라우드</li>
<li><strong>작성일</strong>: 2025-05-21</li>
<li><strong>목적</strong>
<ul>
<li>컨테이너 재기동 시 로그 손실 방지를 위해 Spring Boot 애플리케이션 로그를 S3에 자동 저장</li>
<li>저장 실패 또는 특정 오류 발생 시 Discord 알림 시스템 구현을 통한 즉각 대응 체계 마련</li>
</ul>
</li>
</ul>
<h2>2. 도입 배경</h2>
<ul>
<li><strong>기존 환경 및 이슈</strong>
<ul>
<li>Docker 컨테이너 재기동 시 애플리케이션 로그가 삭제되어 장애 원인 파악이 어려움</li>
</ul>
</li>
<li><strong>비즈니스 요구사항</strong>
<ul>
<li>운영 중 장애 발생 시 로그를 자동으로 수집·보관하여 신속히 분석할 수 있는 시스템 구축</li>
</ul>
</li>
<li><strong>목표</strong>
<ol>
<li>Crontab 기반 스케줄러로 정해진 시간마다 로그 파일을 S3 버킷으로 전송</li>
<li>전송 실패 또는 애플리케이션 오류 시 Discord로 즉각 알림 송출</li>
</ol>
</li>
</ul>
<h2>3. 기술 선정 기준 및 비교</h2>
<ul>
<li><strong>평가 항목</strong>
<ol>
<li>기능 적합성</li>
<li>확장성</li>
<li>안정성</li>
<li>비용 효율성</li>
<li>운영 편의성</li>
</ol>
</li>
<li><strong>대안 비교 표</strong></li>
</ul>

대안 | 장점 | 단점
-- | -- | --
AWS CLI + Crontab | · 별도 도구 설치 불필요 |  
· 사용 방법이 단순 | · 전송 실패 시 재시도 로직 추가 필요 |  
· 실시간 모니터링 불가 |   |  
CloudWatch Logs 에이전트 | · 실시간 로그 수집 및 전송 |  
· 자동 재시도·필터링 기능 | · 에이전트 설치·설정 복잡 |  
· 로그 전송·저장 비용 발생 |   |  


<h2>4. 도입 기술 개요</h2>
<ul>
<li><strong>기술명</strong>: Crontab (Cron)
<ul>
<li><strong>기능</strong>
<ul>
<li>주기적 작업 자동 실행</li>
<li><code>crond</code> 데몬이 <code>crontab</code>에 정의된 작업을 스케줄에 따라 수행</li>
</ul>
</li>
<li><strong>설정 요약</strong>
<ul>
<li><code>/etc/crontab</code> 또는 <code>crontab -e</code>로 스케줄링</li>
<li>작업 변경 시 <code>crond</code> 재시작 없이 자동 반영</li>
</ul>
</li>
</ul>
</li>
<li><strong>기술명</strong>: Amazon S3
<ul>
<li><strong>기능</strong>
<ul>
<li>무제한 객체 저장</li>
<li>데이터 내구성 99.999999999%</li>
<li>버전 관리 및 수명 주기 정책 지원</li>
<li>IAM 기반 세분화된 접근 제어</li>
</ul>
</li>
</ul>
</li>
<li><strong>도구명</strong>: Discord Webhook
<ul>
<li><strong>기능</strong>
<ul>
<li>HTTP POST를 통해 알림 메시지 전송</li>
<li>JSON 포맷으로 내용 커스터마이징 가능</li>
</ul>
</li>
</ul>
</li>
</ul>
<h2>5. 도입 이유 및 기대 효과</h2>
<ul>
<li><strong>핵심 필요성</strong>
<ul>
<li>로그 손실 방지를 통한 장애 원인 추적 정확성 향상</li>
<li>수동 로그 백업 작업 제거로 운영 효율성 증대</li>
</ul>
</li>
<li><strong>기대 효과</strong>
<ol>
<li>장애 대응 시간 단축 (로그 확보 대기 시간 0분)</li>
<li>운영 인력 부담 감소 (수동 백업 작업 제거)</li>
<li>로그 장기 보관으로 감사·컴플라이언스 대응 용이</li>
</ol>
</li>
<li><strong>비용 분석</strong>
<ul>
<li>S3 저장 비용: GB당 $0.023/월 (Standard)</li>
<li>Discord 알림: 무료 (Webhook 기반)</li>
<li>신규 서비스 도입에 따른 운영 비용 증가 미미</li>
</ul>
</li>
</ul>
<!-- notionvc: ce49c721-e727-4b82-9ae6-ac24b737b7ed -->
<h2>6. 구현 및 운영 계획</h2>
<ul>
<li>
<p><strong>아키텍처 다이어그램</strong></p>

![image](https://github.com/user-attachments/assets/fee7cd40-f89a-4a6a-95f6-a73938cde4a8)


</li>
<li>
<p><strong>구현 단계</strong></p>
<ol>
<li>
<p><strong>S3 버킷 생성 및 정책 설정</strong></p>
<ul>
<li>버킷 이름: <code>s3-ongi-log</code></li>
<li>PUT 권한만 허용하는 IAM 역할 생성</li>
</ul>
</li>
<li>
<p><strong>Crontab 스크립트 작성</strong></p>
<pre><code class="language-bash">#!/bin/bash

# === 기본 설정 ===
DATETIME=$(TZ='Asia/Seoul' date '+%Y-%m-%d_%H-%M')
TIME=$(TZ='Asia/Seoul' date '+%H:%M:%S')
LOG_DIR=&quot;/opt/app/log/backend&quot;
FILE_NAME=&quot;spring.log&quot;
ARCHIVE_NAME=&quot;spring.log.${DATETIME}.gz&quot;
LOCAL_FILE=&quot;${LOG_DIR}/${ARCHIVE_NAME}&quot;
S3_BUCKET=&quot;s3://s3-ongi-log/prod/spring-logs&quot;
WEBHOOK_URL=&quot;&lt;https://discord.com/api/webhooks/1374652596836372511/G-pXYw3y-0pa_EsTykPmpenv-gt9js3OXsYWCeLJmjwojQ4VcqesXRSeM33G8biyjsva&gt;&quot;

# === 로그 파일 존재 확인 ===
if [ ! -s &quot;${LOG_DIR}/${FILE_NAME}&quot; ]; then
  echo &quot;[${DATETIME}] 로그가 비어 있어 업로드 생략&quot; &gt;&gt; &quot;${LOG_DIR}/upload.log&quot;
  exit 0
fi

# === 압축 ===
sudo gzip -c &quot;${LOG_DIR}/${FILE_NAME}&quot; &gt; &quot;${LOCAL_FILE}&quot;
sudo chown salamander011017:salamander011017 &quot;${LOCAL_FILE}&quot;

# === 업로드 ===
aws s3 cp &quot;${LOCAL_FILE}&quot; &quot;${S3_BUCKET}/${ARCHIVE_NAME}&quot;
STATUS=$?
FILE_SIZE=$(du -h &quot;${LOCAL_FILE}&quot; | cut -f1)
S3_URI=&quot;${S3_BUCKET}/${ARCHIVE_NAME}&quot;

# === Webhook 메시지 구성 ===
if [ $STATUS -eq 0 ]; then
  COLOR=&quot;#2ECC71&quot;
  TITLE=&quot;✅ PROD Spring 로그 업로드 성공&quot;
  DESCRIPTION=&quot;시간: *${DATETIME}*\\n크기: *${FILE_SIZE}*\\n경로: \\`${S3_URI}\\`&quot;
  
  # === 로그 초기화 (업로드 성공 시에만) ===
  sudo bash -c &quot;echo '' &gt; '${LOG_DIR}/${FILE_NAME}'&quot;
  sudo chown salamander011017:salamander011017 &quot;${LOG_DIR}/${FILE_NAME}&quot;
else
  COLOR=&quot;#E74C3C&quot;
  TITLE=&quot;❌ PROD Spring 로그 업로드 실패&quot;
  DESCRIPTION=&quot;시간: *${DATETIME}*\\n경로: \\`${S3_URI}\\`&quot;
fi

# === Webhook 전송 ===
curl -X POST -H &quot;Content-Type: application/json&quot; \\
  -d &quot;{
    \\&quot;embeds\\&quot;: [{
      \\&quot;title\\&quot;: \\&quot;${TITLE}\\&quot;,
      \\&quot;description\\&quot;: \\&quot;${DESCRIPTION}\\&quot;,
      \\&quot;color\\&quot;: 5814783
    }]
  }&quot; \\
  &quot;${WEBHOOK_URL}&quot;

# === 임시 파일 삭제 ===
rm -f &quot;${LOCAL_FILE}&quot;

</code></pre>
</li>
<li>
<p><strong>크론탭 등록 및 권한 설정</strong></p>
<pre><code>0 22 * * * /bin/bash /opt/app/scripts/backup_mysql.sh &gt;&gt; /var/log/mysql_backup.log 2&gt;&amp;1
</code></pre>
<ul>
<li>실행 사용자에게 로그 디렉토리에 대한 쓰기 권한 부여</li>
</ul>
<pre><code class="language-bash">sudo chown -R $USER:$USER /opt/app/log/backend

</code></pre>
</li>
<li>
<p><strong>테스트 및 모니터링</strong></p>
<ul>
<li>수동 및 자동 실행 검증</li>
<li>실패 시 Discord 알림 수신 확인</li>
<li>테스트 방법</li>
</ul>
<pre><code class="language-python">echo &quot;테스트 로그 $(date)&quot; &gt;&gt; /opt/app/log/backend/spring.log
bash /opt/app/scripts/upload_logs_to_s3.sh
</code></pre>
</li>
<li>
<p><strong>운영 절차 문서화</strong></p>
<ul>
<li>배포 전 체크리스트</li>
<li>장애 대응 매뉴얼</li>
</ul>
</li>
</ol>
</li>
</ul>
<h2>7. 결과 및 평가</h2>
<ul>
<li>
<p><strong>도입 후 주요 지표</strong></p>

지표 | 도입 전 | 도입 후
-- | -- | --
로그 확보 소요 시간 | 10분 | 즉시 (0분)
운영자 수동 작업 시간 | 1일 30분 | 0분


</li>
<li>
<p><strong>학습 및 개선 사항</strong></p>
<ul>
<li>Discord 메시지 포맷 개선 (오류 코드 포함)</li>
<li>S3 수명 주기 정책 적용으로 장기 보관 자동화</li>
<li>실시간 로깅 에이전트 도입 검토</li>
</ul>
</li>
</ul>
<h2>8. 결론 및 향후 계획</h2>
<ul>
<li><strong>요약</strong>
<ul>
<li>Crontab을 활용해 로그 자동 백업 시스템을 구축하여 컨테이너 재기동 시 로그 손실 문제 완전 제거</li>
</ul>
</li>
<li><strong>향후 과제</strong>
<ol>
<li>멀티 리전 S3 복제 설정으로 재해 복구 강화</li>
<li>로그 분석 자동화 기능 추가</li>
</ol>
</li>
</ul>
<h2>9. 부록</h2>
<ul>
<li><strong>참조 문서</strong>
<ul>
<li>AWS CLI S3 CP: <a href="https://docs.aws.amazon.com/cli/latest/reference/s3/cp.html">https://docs.aws.amazon.com/cli/latest/reference/s3/cp.html</a></li>
<li>Crontab 매뉴얼: <a href="https://man7.org/linux/man-pages/man5/crontab.5.html">https://man7.org/linux/man-pages/man5/crontab.5.html</a></li>
<li>Discord Webhook: <a href="https://discord.com/developers/docs/resources/webhook">https://discord.com/developers/docs/resources/webhook</a></li>
</ul>
</li>
<li><strong>용어 정의</strong>
<ul>
<li><strong>Crontab</strong>: Linux에서 주기적 작업을 예약·실행하는 구성 파일 및 명령어</li>
<li><strong>Amazon S3</strong>: AWS의 객체 스토리지 서비스</li>
<li><strong>Webhook</strong>: 이벤트 발생 시 지정된 URL로 HTTP 요청을 보내는 메커니즘</li>
</ul>
</li>
</ul>
<!-- notionvc: e5ad1704-d818-4263-ad6e-c9c4841ab4d3 -->