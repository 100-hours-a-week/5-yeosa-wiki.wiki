<h2>1. 문서 개요</h2>
<ul>
<li><strong>작성자</strong>:</li>
<li><strong>작성일</strong>: 2025-05-22</li>
<li><strong>목적</strong>
<ul>
<li>기존 <strong>MySQL 바인드 마운트(/var/lib/mysql)</strong> 방식을 종료하고</li>
<li>Docker가 관리하는 <strong>Named Volume (<code>mysql_data</code>)</strong> 방식으로 마이그레이션하여 관리 편의성 및 이식성 확보</li>
</ul>
</li>
</ul>
<h2>2. 문제 정의</h2>
<ul>
<li><strong>문제명</strong>: Docker Named Volume(<code>mysql_data</code>) 마이그레이션 이슈</li>
<li><strong>발생 일시</strong>: 2025-05-22</li>
<li><strong>환경</strong>
<ul>
<li>운영체제(OS): ubuntu 22.04</li>
<li>서비스/애플리케이션: MySQL 컨테이너</li>
<li>인프라: Docker Compose</li>
</ul>
</li>
<li><strong>증상 요약</strong>
<ol>
<li><code>docker-compose.yml</code>에 <code>mysql_data</code> 명시했음에도 자동 생성된 볼륨(<code>ongi_mysql_data</code>, <code>ongi_ongi_mysql_data</code>) 사용</li>
<li>마이그레이션 이후에도 컨테이너가 이전 볼륨을 참조</li>
<li><code>external: true</code> 지정 후에도 이전 볼륨 마운트 지속</li>
</ol>
</li>
</ul>
<h2>3. 영향도 분석</h2>
<ul>
<li><strong>영향 범위</strong>: MySQL 컨테이너 데이터 디렉토리</li>
<li><strong>심각도</strong>: 중간</li>
<li><strong>업무 영향</strong>: 서비스 재시작 시 데이터 불일치 및 다운타임 발생 가능</li>
</ul>
<h2>4. 재현 절차</h2>
<ol>
<li><strong>사전 조건</strong>
<ul>
<li><code>docker volume create mysql_data</code> 실행</li>
<li><code>docker-compose.yml</code>에 <code>mysql_data</code> 설정</li>
</ul>
</li>
<li><strong>재현 단계</strong>
<ol>
<li><code>docker-compose up -d</code> 실행</li>
<li><code>docker volume ls</code>로 생성된 볼륨 확인</li>
<li>컨테이너 데이터 디렉토리(<code>/var/lib/mysql</code>) 확인</li>
</ol>
</li>
<li><strong>예상 결과</strong>
<ul>
<li><code>mysql_data</code> 볼륨이 마운트되어야 함</li>
</ul>
</li>
<li><strong>실제 결과</strong>
<ul>
<li><code>ongi_mysql_data</code>, <code>ongi_ongi_mysql_data</code> 등 자동 생성된 볼륨이 마운트됨</li>
</ul>
</li>
</ol>
<h2>5. 원인 분석</h2>
<ul>
<li><strong>초기 진단</strong>
<ul>
<li><code>docker-compose.yml</code>에 <code>external: true</code> 누락으로 자동 볼륨 생성 확인</li>
<li><code>docker-compose up -d</code>만 실행하여 기존 컨테이너 재사용</li>
</ul>
</li>
<li><strong>심층 분석</strong>
<ul>
<li><code>external: true</code> 지정 후에도 <code>docker-compose down</code> 없이 재생성하여 이전 볼륨 참조 지속</li>
</ul>
</li>
<li><strong>근본 원인</strong>
<ol>
<li><code>external: true</code> 누락</li>
<li>컨테이너 종료(<code>down</code>) 없이 <code>up -d</code>만 수행</li>
</ol>
</li>
</ul>
<h2>6. 해결 방안 검토</h2>

대안 | 설명 | 장점 | 단점
-- | -- | -- | --
옵션 A | docker-compose down --volumes 후 재생성 | 자동 볼륨 정리 | 다운타임 발생
선택된 방안 | 옵션 A + external: true 지정 후 재생성 | 간단·명확 | 수동 명령 필요


<h2>7. 해결 절차</h2>
<ol>
<li><strong>준비 사항</strong>
<ul>
<li>현재 컨테이너 및 자동 볼륨 백업</li>
</ul>
</li>
<li><strong>단계별 수행</strong>
<ol>
<li><code>docker-compose down --volumes</code></li>
<li><code>docker-compose.yml</code> 볼륨에 <code>external: true</code> 설정 확인</li>
<li><code>docker-compose up -d</code></li>
</ol>
</li>
<li><strong>롤백 계획</strong>
<ul>
<li>백업된 데이터 볼륨으로 컨테이너 재배포</li>
</ul>
</li>
</ol>
<h2>8. 검증 및 결과</h2>
<ul>
<li><strong>검증 방법</strong>
<ul>
<li><code>docker inspect &lt;컨테이너명&gt;</code>의 <code>Mounts</code> 확인</li>
</ul>
</li>
<li><strong>검증 결과</strong>
<ul>
<li><code>Source</code>가 <code>/var/lib/docker/volumes/mysql_data/_data</code>로 확인</li>
</ul>
</li>
<li><strong>문제 해결 여부</strong>: 완료</li>
</ul>
<h2>9. 예방 대책</h2>
<ul>
<li><strong>모니터링 추가 항목</strong>
<ul>
<li>볼륨 생성/삭제 이벤트 알림</li>
</ul>
</li>
<li><strong>자동화 알림 설정</strong>
<ul>
<li>외부 볼륨 변경 시 Slack/Discord 알림</li>
</ul>
</li>
<li><strong>운영 가이드 업데이트</strong>
<ul>
<li><code>docker-compose</code> 사용 가이드에 <code>external: true</code> 명시</li>
</ul>
</li>
</ul>
<h2>10. 결론 및 권고 사항</h2>
<ul>
<li><strong>요약</strong>
<ul>
<li><code>external: true</code> 누락 및 컨테이너 재생성 절차 미숙으로 자동 볼륨 참조 발생</li>
<li><code>docker-compose down --volumes</code> 실행 및 <code>external: true</code> 지정으로 문제 해결</li>
</ul>
</li>
<li><strong>향후 과제</strong>
<ol>
<li>볼륨 관리 자동화 스크립트 작성</li>
<li>볼륨 참조 검증 자동화</li>
</ol>
</li>
</ul>
<!-- notionvc: ab260287-a3f0-4f11-a081-62fe6ec12d15 -->