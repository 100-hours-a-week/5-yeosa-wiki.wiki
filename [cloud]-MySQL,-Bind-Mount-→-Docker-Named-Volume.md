<h2>1. 문서 개요</h2>
<ul>
<li><strong>작성자</strong>: aaron.lee(이유성) / 클라우드 인프라 담당</li>
<li><strong>작성일</strong>: 2025-05-22</li>
<li><strong>목적</strong>
<ul>
<li>기존 <code>bind mount</code> 방식의 MySQL 데이터 저장에서 Docker named volume으로 전환하여, 이식성·관리 효율성·안정성을 확보하기 위해 작성</li>
</ul>
</li>
</ul>
<h2>2. 도입 배경</h2>
<ul>
<li><strong>기존 환경 및 이슈</strong>
<ul>
<li>호스트 디렉토리(<code>/var/lib/mysql</code>)를 <code>bind mount</code>로 사용</li>
<li>호스트 파일시스템 구조에 종속되어 이식성 낮음</li>
<li>권한 충돌·버전 불일치 위험 존재</li>
</ul>
</li>
<li><strong>비즈니스 요구사항</strong>
<ul>
<li>컨테이너 재배포·이식성 높은 환경 구축</li>
<li>데이터 관리 일원화 및 안정성 보장</li>
</ul>
</li>
<li><strong>목표</strong>
<ol>
<li>Docker named volume으로 MySQL 데이터 관리</li>
<li>이식성·운영 편의성·안정성 향상</li>
</ol>
</li>
</ul>
<h2>3. 기술 선정 기준 및 비교</h2>
<ul>
<li>
<p><strong>평가 항목</strong></p>
<ol>
<li>기능 적합성</li>
<li>확장성</li>
<li>안정성</li>
<li>비용 효율성</li>
<li>운영 편의성</li>
</ol>
</li>
<li>
<p><strong>대안 비교 표</strong></p>

| 대안                   | 장점                                           | 단점                                     |
|------------------------|-----------------------------------------------|------------------------------------------|
| Host bind mount        | 호스트에서 직접 데이터 접근 용이               | 호스트 구조 종속·이식성 낮음             |
| Docker named volume    | Docker 관리 하에 볼륨 생성·백업·이식 가능     | 초기 데이터 복사 필요·학습 곡선          |
| NFS/CIFS 외부 스토리지 | 중앙집중형 스토리지로 다중 컨테이너 공유 가능  | 추가 스토리지 운영 비용·네트워크 의존    |


</li>
<li>
<p><strong>선정 기술</strong>: Docker named volume (관리 효율성·이식성 우수)</p>
</li>
</ul>
<h2>4. 도입 기술 개요</h2>
<ul>
<li><strong>기술명</strong>: Docker named volume</li>
<li><strong>주요 기능</strong>
<ul>
<li><code>docker volume create</code> 로 볼륨 생성·관리</li>
<li>컨테이너 간 데이터 이식성 보장</li>
<li>백업·복원 스크립트 연동 용이</li>
</ul>
</li>
<li><strong>아키텍처 구성요소</strong>
<ul>
<li><code>mysql_data</code> named volume</li>
<li><code>docker-compose.yml</code> 내 volume 설정</li>
</ul>
</li>
</ul>
<h2>5. 도입 이유 및 기대 효과</h2>
<ul>
<li><strong>핵심 필요성</strong>
<ul>
<li>호스트 종속성 제거 및 데이터 컨테이너화</li>
<li>권한·버전 충돌 방지</li>
</ul>
</li>
<li><strong>기대 효과</strong>
<ol>
<li><strong>이식성</strong>: 다양한 환경 간 컨테이너 이전 시 데이터 자동 포함</li>
<li><strong>관리 편의성</strong>: Docker CLI/Compose로 볼륨 생성·삭제 관리</li>
<li><strong>안정성</strong>: 권한 충돌·데이터 손상 위험 감소</li>
</ol>
</li>
<li><strong>비용 분석</strong>
<ul>
<li>초기 투자: 별도 인프라 비용 없음 (기존 스토리지 활용)</li>
<li>운영 비용: Docker 자체 무료, 추가 스토리지 비용 미발생</li>
<li>ROI 예측: 즉시 관리 효율성 개선</li>
</ul>
</li>
</ul>
<!-- notionvc: 50875a73-7710-40e7-9e37-0706a6a1af29 -->
<h2>6. 구현 및 운영 계획</h2>
<ul>
<li>
<p><strong>구현 단계</strong></p>
<ol>
<li>
<p><strong>컨테이너 중지</strong></p>
<pre><code class="language-bash">docker-compose down

</code></pre>
</li>
<li>
<p><strong>named volume 생성</strong></p>
<pre><code class="language-bash">docker volume create mysql_data

</code></pre>
</li>
<li>
<p><strong>기존 데이터 복사</strong></p>
<pre><code class="language-bash">docker run --rm \\
  -v mysql_data:/new \\
  -v /var/lib/mysql:/old \\
  alpine sh -c &quot;cp -a /old/* /new/&quot;

</code></pre>
</li>
<li>
<p><strong><code>docker-compose.yml</code> 수정</strong></p>
<pre><code class="language-yaml">services:
  mysql:
    …
    volumes:
      - mysql_data:/var/lib/mysql
volumes:
  mysql_data:

</code></pre>
</li>
<li>
<p><strong>컨테이너 재기동</strong></p>
<pre><code class="language-bash">docker-compose up -d

</code></pre>
</li>
<li>
<p><strong>데이터 정상 확인</strong></p>
<pre><code class="language-bash">docker exec -it &lt;mysql_container&gt; mysql -u root -p -e &quot;SHOW DATABASES;&quot;

</code></pre>
</li>
</ol>
</li>
<li>
<p><strong>운영 절차</strong></p>
<ul>
<li><strong>배포 전 체크리스트</strong>:
<ul>
<li><code>mysql_data</code> volume 생성 여부</li>
<li>데이터 복사 성공 여부</li>
</ul>
</li>
<li><strong>장애 대응 흐름도</strong>:
<ol>
<li>컨테이너 → volume 상태 확인</li>
<li>데이터 손상 시 volume 재생성 &amp; 복사 스크립트 재실행</li>
<li>데이터 검증 &amp; 컨테이너 재기동</li>
</ol>
</li>
</ul>
</li>
</ul>
<h2>7. 결과 및 평가</h2>
<ul>
<li>
<p><strong>도입 후 주요 지표</strong></p>

지표 | 이전 (Bind Mount) | 이후 (Named Volume)
-- | -- | --
경로 종속성 | 높음 | 없음
이식성 | 낮음 | 높음
권한 충돌 빈도 | 잦음 | 거의 없음
관리 편의성 | 낮음 | 높음
Docker 관리 여부 | ❌ | ✅


</li>
<li>
<p><strong>학습 및 개선 사항</strong></p>
<ul>
<li>주기적 볼륨 검증 스크립트 도입 검토</li>
<li>볼륨 백업·복원 자동화 파이프라인 연계</li>
</ul>
</li>
</ul>
<h2>8. 결론 및 향후 계획</h2>
<ul>
<li><strong>요약</strong>
<ul>
<li><code>bind mount</code> 방식에서 Docker named volume으로 마이그레이션하여, 이식성·관리 효율성·안정성을 크게 향상</li>
</ul>
</li>
<li><strong>향후 과제</strong>
<ol>
<li><strong>볼륨 백업·복원 자동화</strong>: Cron + S3</li>
<li><strong>볼륨 모니터링 및 알림</strong>: Prometheus + Alertmanager</li>
<li><strong>다중 환경 동기화</strong>: Dev/Prod 간 volume 데이터 동기화 방안 검토</li>
</ol>
</li>
</ul>
<h2>9. 부록</h2>
<ul>
<li><strong>참조 문서 및 링크</strong>
<ul>
<li>Docker Volumes: <a href="https://docs.docker.com/storage/volumes/">https://docs.docker.com/storage/volumes/</a></li>
<li>Docker Compose Volumes: <a href="https://docs.docker.com/compose/compose-file/compose-file-v2/#volumes">https://docs.docker.com/compose/compose-file/compose-file-v2/#volumes</a></li>
</ul>
</li>
<li><strong>용어 정의</strong>
<ul>
<li><strong>Bind Mount</strong>: 호스트 디렉토리를 컨테이너 내부에 직접 마운트하는 방식</li>
<li><strong>Named Volume</strong>: Docker가 관리하는 독립적인 볼륨</li>
<li><strong>이식성</strong>: 동일 설정으로 여러 환경에 배포 가능성</li>
</ul>
</li>
</ul>
<!-- notionvc: c82cd394-58f7-4777-8e83-6d78f1dfc8bf -->