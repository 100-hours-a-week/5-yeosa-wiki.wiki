<h1>MySQL 재해복구 전략 (Disaster Recovery Strategy)</h1>
<h2>1. 문서 개요</h2>
<ul>
<li><strong>작성자</strong>: aaron.lee(이유성)/클라우드</li>
<li><strong>작성일</strong>: 2025-05-22</li>
<li><strong>목적</strong>
<ul>
<li>장애 발생 시 데이터 손실을 최소화하고, 빠른 복구를 위해 MySQL 데이터를 정기 백업 및 자동 복원</li>
</ul>
</li>
</ul>
<h2>2. 도입 배경</h2>
<ul>
<li><strong>기존 환경 및 이슈</strong>
<ul>
<li>DB 재해복구 전략 부재로, 장애 발생 시 데이터 복원에 시간이 소요되고 손실 위험이 높음</li>
</ul>
</li>
<li><strong>비즈니스 요구사항</strong>
<ul>
<li>서버 다운·서비스 중단 시 10분 이내 복구 가능</li>
<li>백업 파일 장기 보관 및 이상 발생 시 운영팀 즉시 알림</li>
</ul>
</li>
<li><strong>RTO/RPO 목표</strong>
<ul>
<li><strong>RTO(Recovery Time Objective)</strong>: 10분 이내 서비스 복구</li>
<li><strong>RPO(Recovery Point Objective)</strong>: 최대 24시간 이내 데이터 손실 허용</li>
</ul>
</li>
<li><strong>목표</strong>
<ol>
<li>cron 스케줄러로 매일 DB 백업 파일을 S3에 자동 업로드</li>
<li>백업 및 복구 과정에서 실패·성공 여부를 Discord 알림으로 통보</li>
</ol>
</li>
</ul>
<h2>3. 기술 선정 기준 및 비교</h2>
<ul>
<li>
<p><strong>평가 항목</strong></p>
<ol>
<li>기능 적합성 (전체 데이터 + 트랜잭션 로그 포함 백업)</li>
<li>확장성 (데이터 규모 증가 대응)</li>
<li>안정성 (백업 무결성, 복구 검증)</li>
<li>비용 효율성 (라이선스·스토리지 비용)</li>
<li>운영 편의성 (자동화 스크립트, 모니터링 연계)</li>
</ol>
</li>
<li>
<p><strong>대안 비교 표</strong></p>

대안 | 장점 | 단점
-- | -- | --
Docker cp + tar + S3 + Cron | · 설치 없이 기존 환경 활용· 스크립트 단순·비용 최소 | · 데이터 일관성 확인 필요· 복구 시 컨테이너 정지 필요
Percona XtraBackup + S3 플러그인 | · 온라인 핫백업 지원· 증분 백업 가능 | · 추가 패키지 설치·설정 복잡· 학습 곡선 존재
LVM 스냅샷 + S3 업로드 | · 파일시스템 단위 빠른 스냅샷· 대용량도 신속 처리 | · LVM 환경 제약· 스냅샷 스토리지 오버헤드


</li>
</ul>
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
<li>장애 발생 시 데이터 손실 없이 복구 가능</li>
<li>수동 백업·복구 작업 제거로 운영 효율성 향상</li>
</ul>
</li>
<li><strong>기대 효과</strong>
<ol>
<li>백업 성공률 100% (월 30회 자동백업)</li>
<li>평균 복구 시간 10분 이내 달성</li>
<li>운영팀 수동 개입 시간 월 4시간 → 0시간</li>
</ol>
</li>
<li><strong>비용 분석</strong>
<ul>
<li>S3 표준 스토리지: 약 $0.023/GB·월 → 일일 백업 2 GB 기준 월 $1.38</li>
<li>Discord Webhook: 무료</li>
<li>총 운영 비용 증가: 월 약 $1.5 미만</li>
</ul>
</li>
</ul>
<h2>6. 구현 및 운영 계획</h2>
<ul>
<li><strong>아키텍처 다이어그램</strong></li>

![image](https://github.com/user-attachments/assets/41927337-2f45-41f0-9843-739c3fdb0d88)


</ul>
<!-- notionvc: f4860d1b-0403-4037-9508-e052772d7c83 -->


- **구현 단계**
    1. **S3 버킷 생성 및 정책 설정**
        - 버킷: s3-ongi-log/prod/mysql_backups
        - IAM 정책: PutObject, GetObject만 허용
    2. **스크립트**
        - 덤프 생성 및 S3 업로드 스크립트
        
        ```bash
        #!/bin/bash
        set -e
        
        # === 설정 영역 ===
        CONTAINER_NAME="ongi_mysql_1"
        DATETIME=$(TZ='Asia/Seoul' date '+%Y-%m-%d_%H-%M')
        S3_BUCKET="s3://s3-ongi-log/prod/mysql_backup"
        WEBHOOK_URL="https://discord.com/api/webhooks/1374652596836372511/G-pXYw3y-0pa_EsTykPmpenv-gt9js3OXsYWCeLJmjwojQ4VcqesXRSeM33G8biyjsva"
        
        ARCHIVE_NAME="mysql_volume_${DATETIME}.tar.gz"
        TMP_FILE="/tmp/${ARCHIVE_NAME}"
        WORK_DIR="/tmp/mysql_backup_${DATETIME}"
        ERROR_LOG="/tmp/mysql_volume_backup_error.log"
        
        rm -rf "$WORK_DIR" "$TMP_FILE" "$ERROR_LOG"
        mkdir -p "$WORK_DIR"
        
        echo "[INFO] 컨테이너에서 /var/lib/mysql 복사 중..."
        if docker cp "${CONTAINER_NAME}:/var/lib/mysql" "$WORK_DIR" 2> "$ERROR_LOG"; then
          echo "[INFO] 복사 성공"
        else
          echo "[ERROR] docker cp 실패 - 컨테이너 또는 경로 오류" >> "$ERROR_LOG"
          DUMP_STATUS=1
        fi
        
        # Redo 로그 또는 ib_logfile 존재 여부 확인
        MYSQL_DATA="$WORK_DIR/mysql"
        if [ ! -d "$MYSQL_DATA/#innodb_redo" ] && [ ! -f "$MYSQL_DATA/ib_logfile0" ]; then
          echo "[ERROR] Redo 로그 또는 ib_logfile 이 존재하지 않습니다. 복원 시 MySQL 시작 불가합니다." >> "$ERROR_LOG"
          DUMP_STATUS=1
        fi
        
        # 압축
        if [ -z "$DUMP_STATUS" ]; then
          echo "[INFO] tar.gz 압축 시작..."
          if tar -czf "$TMP_FILE" -C "$MYSQL_DATA" . 2>> "$ERROR_LOG"; then
            echo "[INFO] 압축 성공"
            DUMP_STATUS=0
          else
            echo "[ERROR] 압축 실패" >> "$ERROR_LOG"
            DUMP_STATUS=1
          fi
        fi
        
        # 메시지 구성
        if [ "$DUMP_STATUS" -eq 0 ]; then
          if aws s3 cp "$TMP_FILE" "${S3_BUCKET}/${ARCHIVE_NAME}"; then
            TITLE="✅ PROD_MySQL 볼륨 백업 성공"
            DESCRIPTION="시간: *${DATETIME}*\nS3 경로: \`${S3_BUCKET}/${ARCHIVE_NAME}\`"
          else
            TITLE="❌ PROD MySQL 백업 실패 (S3 업로드 실패)"
            DESCRIPTION="시간: *${DATETIME}*\n압축은 성공했지만 업로드에 실패했습니다."
          fi
        else
          TITLE="❌ PROD MySQL 백업 실패"
          DESCRIPTION="시간: *${DATETIME}*\n\`\`\`\n$(cat "$ERROR_LOG")\n\`\`\`"
        fi
        
        # 정리
        rm -rf "$WORK_DIR" "$TMP_FILE" "$ERROR_LOG"
        
        # Discord Webhook 전송 (jq 이용하여 JSON 안전하게 전송)
        jq -n \
          --arg title "$TITLE" \
          --arg description "$DESCRIPTION" \
          '{
            "embeds": [
              {
                "title": $title,
                "description": $description,
                "color": 5814783
              }
            ]
          }' | curl -s -X POST -H "Content-Type: application/json" -d @- "$WEBHOOK_URL"
        
        ```
        
        - 복구 자동화 스크립트
        
        ```python
        #!/bin/bash
        set -e
        
        # === 환경 변수 설정 ===
        S3_BUCKET="s3://s3-ongi-log/prod/mysql_backups"
        DB_CONTAINER="ongi_mysql_1"
        DB_NAME="ongi"
        MYSQL_USER="root"
        MYSQL_PASSWORD="${MYSQL_ROOT_PASSWORD}"
        WEBHOOK_URL="https://discord.com/api/webhooks/1374652596836372511/..."
        
        # 작업 디렉터리
        TMP_DIR="/tmp/mysql_restore_$(date +%s)"
        SQL_FILE="${TMP_DIR}/restore.sql"
        ERROR_LOG="${TMP_DIR}/restore_error.log"
        
        mkdir -p "$TMP_DIR"
        
        # 1. 최신 백업 파일 검색
        LATEST_OBJECT=$(aws s3 ls "${S3_BUCKET}/" | sort | tail -n1 | awk '{print $4}')
        if [ -z "$LATEST_OBJECT" ]; then
          echo "🔴 백업 파일이 없습니다." | tee -a "$ERROR_LOG"
          exit 1
        fi
        
        # 2. 백업 다운로드
        echo "[INFO] S3에서 다운로드 중: $LATEST_OBJECT"
        aws s3 cp "${S3_BUCKET}/${LATEST_OBJECT}" "${TMP_DIR}/${LATEST_OBJECT}" 2>>"$ERROR_LOG"
        
        # 3. 압축 해제
        case "$LATEST_OBJECT" in
          *.tar.gz)  
            tar -xzf "${TMP_DIR}/${LATEST_OBJECT}" -C "$TMP_DIR" 2>>"$ERROR_LOG" ;;
          *.sql.gz)  
            gunzip -c "${TMP_DIR}/${LATEST_OBJECT}" > "$SQL_FILE" 2>>"$ERROR_LOG" ;;
          *.sql)     
            mv "${TMP_DIR}/${LATEST_OBJECT}" "$SQL_FILE" ;;
          *)         
            echo "🔴 알려지지 않은 파일 형식: $LATEST_OBJECT" >>"$ERROR_LOG" && exit 1 ;;
        esac
        
        # 4. 데이터베이스 복원
        echo "[INFO] MySQL 복원 시작: $DB_NAME"
        docker exec -i "$DB_CONTAINER" mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$DB_NAME" < "$SQL_FILE" 2>>"$ERROR_LOG"
        
        # 5. 결과 알림
        if [ $? -eq 0 ]; then
          PAYLOAD="{\"content\":\"✅ 복구 성공: ${LATEST_OBJECT}\"}"
        else
          PAYLOAD="{\"content\":\"❌ 복구 실패: ${LATEST_OBJECT}\n\`\`\`$(cat "$ERROR_LOG")\`\`\`\"}"
        fi
        curl -s -X POST -H "Content-Type: application/json" -d "$PAYLOAD" "$WEBHOOK_URL"
        
        # 6. 정리
        rm -rf "$TMP_DIR"
        ```
        
    3. **크론탭 등록 및 권한 설정**
        
        ```
        0 22 * * * /bin/bash /opt/app/scripts/backup_mysql.sh >> /var/log/mysql_backup.log 2>&1
        
        ```
        
        - 실행 사용자에게 권한 부여
        
        ```bash
        sudo chown -R mysql:mysql /var/log/mysql_backup.log
        ```
        
- **운영 절차**
    - 배포 전 체크리스트
    - 장애 대응 흐름도

<h2>7. 복구 전략</h2>
<h3>장애 발생 시 복구 절차</h3>
<ol>
<li>
<p>최신 백업 다운로드</p>
<pre><code class="language-python">aws s3 cp s3://s3-ongi-log/dev/mysql/backups/ongi_2025-05-22_22-00.sql.gz /tmp/
</code></pre>
</li>
<li>
<p>압축 해제</p>
<pre><code class="language-python">gunzip /tmp/ongi_2025-05-22_22-00.sql.gz
</code></pre>
</li>
<li>
<p>복원</p>
<pre><code class="language-python">mysql -u root -p ongi &lt; /tmp/ongi_2025-05-22_22-00.sql
</code></pre>
</li>
</ol>
<h2>8. 결과 및 평가</h2>
<ul>
<li>
<p><strong>도입 후 주요 지표</strong></p>

지표 | 도입 전 | 도입 후
-- | -- | --
배포 주기 | 60분 | 5분
가용성 | 99.5% | 99.9%
운영 비용 | XXX원 | YYY원


<p><strong>학습 및 개선 사항</strong></p>
<ul>
<li>Discord 메시지에 오류 코드 추가</li>
<li>S3 라이프사이클 정책 최적화</li>
<li>실시간 스트리밍 로그 수집 방안 검토</li>
</ul>
<h2>8. 결론 및 향후 계획</h2>
<ul>
<li><strong>요약</strong>: Cron 기반 스크립트 + S3 백업으로 MySQL 볼륨 자동 백업·복구 체계 구축 → 장애 시 신속 복구</li>
<li><strong>향후 과제</strong>
<ol>
<li>멀티 리전 S3 복제 설정</li>
<li>온라인 증분 백업 도구(Percona XtraBackup) 도입 검토</li>
<li>자동화된 복원 검증(Test-Restore) 워크플로우 구현</li>
</ol>
</li>
</ul>
<h2><strong>9. 부록</strong></h2>
<ul>
<li><strong>용어 정의</strong>
<ul>
<li><strong>Crontab</strong>: Linux 주기적 작업 예약·실행 구성 파일 및 명령어</li>
<li><strong>Amazon S3</strong>: AWS 객체 스토리지 서비스</li>
<li><strong>Webhook</strong>: 이벤트 발생 시 지정된 URL로 HTTP 요청 전송 메커니즘</li>
<li><strong>Point-in-Time Recovery</strong>: 특정 시점으로 데이터베이스 복원 기법</li>
</ul>
</li>
</ul>
<!-- notionvc: 737b0663-7c8f-45db-855a-171bb1d22d4f -->