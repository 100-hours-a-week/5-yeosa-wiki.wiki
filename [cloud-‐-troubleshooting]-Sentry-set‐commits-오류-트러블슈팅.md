<h1>트러블슈팅 보고서</h1>
<h2>1. 문서 개요</h2>
<ul>
<li><strong>작성자</strong>: 이유성</li>
<li><strong>작성일</strong>: 2025-05-23</li>
<li><strong>목적</strong>: GitHub Actions에서 <code>sentry-cli releases set-commits --auto</code> 실행 시 “Could not find the SHA of the previous release in the git history” 오류 발생 원인 파악 및 해결 방안 공유</li>
</ul>
<h2>2. 문제 정의</h2>
<ul>
<li><strong>문제명</strong>: Sentry 릴리즈 커밋 연결 실패</li>
<li><strong>발생 일시</strong>: 2025-05-23</li>
<li><strong>환경</strong>
<ul>
<li>CI/CD 플랫폼: GitHub Actions</li>
<li>액션 버전: <code>actions/checkout@v4</code> (기본 <code>fetch-depth: 1</code>)</li>
<li>Sentry CLI 버전: (예: <code>sentry-cli 2.10.1</code>)</li>
</ul>
</li>
<li><strong>증상 요약</strong>
<ul>
<li>
<p><code>sentry-cli releases set-commits $SENTRY_RELEASE --auto</code> 실행 중</p>
</li>
<li>
<p>다음 오류 발생:</p>
<pre><code class="language-bash">error: Could not find the SHA of the previous release in the git history.

</code></pre>
</li>
<li>
<p>이전 릴리즈 기준 커밋을 찾지 못해 커밋 연결(Release Tracking) 기능 실패</p>
</li>
</ul>
</li>
</ul>
<h2>3. 영향도 분석</h2>
<ul>
<li><strong>영향 범위</strong>:
<ul>
<li>Sentry 릴리즈에 커밋 내역이 연결되지 않음</li>
<li>배포 회귀 분석 및 배포별 변경 사항 추적 불가</li>
</ul>
</li>
<li><strong>심각도</strong>: 중간</li>
<li><strong>업무 영향</strong>:
<ul>
<li>Sentry 대시보드상의 Release Health, Regression Analysis 기능 제한</li>
<li>롤백 시 어떤 변경이 문제인지 파악 지연</li>
</ul>
</li>
</ul>
<h2>4. 재현 절차</h2>
<ol>
<li>
<p>GitHub Actions 워크플로우</p>
<pre><code class="language-yaml">- name: Checkout code
  uses: actions/checkout@v4       # 기본 fetch-depth: 1
- name: Create Sentry release
  run: sentry-cli releases set-commits $SENTRY_RELEASE --auto
</code></pre>
</li>
<li>
<p>워크플로우 실행</p>
</li>
<li>
<p>로그에서 오류 확인</p>
<pre><code class="language-bash">Created release backend-abc123...
error: Could not find the SHA of the previous release in the git history.
Error: Process completed with exit code 1
</code></pre>
</li>
<li>
<p>로그에서 오류 확인</p>
<pre><code class="language-bash">Created release backend-abc123...
error: Could not find the SHA of the previous release in the git history.
Error: Process completed with exit code 1
</code></pre>
</li>
</ol>
<h2><strong>5. 원인 분석</strong></h2>

원인 | 설명
-- | --
Shallow Clone (기본값) | actions/checkout@v4의 기본 fetch-depth: 1 설정으로 최신 커밋 한 개만 클론
이전 커밋 부재 | 이전 릴리즈 기준 커밋이 로컬에 없으므로 sentry-cli가 비교 기준 SHA를 찾지 못함
강제 Push / Rebase 이력 제거 | 깃 히스토리에서 이전 릴리즈 커밋이 git rebase 또는 git push --force 등으로 사라졌을 가능성


<h2><strong>7. 해결 절차</strong></h2>
<h3><strong>선택 방안: 옵션 A + 옵션 B 병행</strong></h3>
<ol>
<li><strong>GitHub Actions 워크플로우 수정</strong></li>
</ol>
<pre><code class="language-yaml">- name: Checkout code
  uses: actions/checkout@v4
  with:
    fetch-depth: 0            # 전체 커밋 이력 클론
- name: Create Sentry release
  run: |
    sentry-cli releases new $SENTRY_RELEASE
    sentry-cli releases set-commits $SENTRY_RELEASE --auto --ignore-missing
    sentry-cli releases finalize $SENTRY_RELEASE
    sentry-cli releases deploys $SENTRY_RELEASE new -e production
</code></pre>
<ol>
<li><strong>CI 재실행 및 로그 확인</strong>
<ul>
<li>오류 없이 커밋 연결 처리</li>
<li>-ignore-missing 플래그를 조합해 만에 하나 이전 SHA 미탐지 시에도 실패하지 않도록 설정</li>
</ul>
</li>
</ol>
<h2><strong>8. 검증 및 결과</strong></h2>
<ul>
<li><strong>검증 방법</strong>
<ul>
<li>GitHub Actions 로그에 오류 메시지 미발생 확인</li>
<li>Sentry 릴리즈 페이지에서 “Commits” 섹션에 올바른 커밋 내역 표시</li>
</ul>
</li>
<li><strong>검증 결과</strong>
<ul>
<li>이전 릴리즈 대비 변경된 커밋 5건 정상 표시</li>
<li>Regression Analysis 및 Release Health 기능 정상 동작</li>
</ul>
</li>
<li><strong>문제 해결 여부</strong>: 완료</li>
</ul>
<h2><strong>9. 예방 대책</strong></h2>
<ul>
<li>CI 템플릿 표준화: actions/checkout 단계에 항상 fetch-depth: 0 적용</li>
<li>릴리즈 스크립트 표준화: --ignore-missing 플래그 기본 포함</li>
<li>워크플로우 변경 시 Sentry 릴리즈 단계 회귀 테스트 수행</li>
<li>커밋 히스토리 관리 가이드 문서화 (Rebase/Force Push 주의)</li>
</ul>
<h2><strong>10. 결론 및 권고 사항</strong></h2>
<ul>
<li><strong>요약</strong>: GitHub Actions 기본 Shallow Clone 설정으로 인해 Sentry CLI가 이전 릴리즈 SHA를 찾지 못해 오류 발생</li>
<li><strong>권고</strong>:
<ol>
<li>fetch-depth: 0을 통해 전체 Git 이력 확보</li>
<li>-ignore-missing 옵션을 병행하여 오류 방지</li>
<li>CI 템플릿 및 운영 가이드에 해당 설정을 명시하여 재발 방지</li>
</ol>
</li>
</ul>
<h2><strong>11. 부록</strong></h2>
<ul>
<li><strong>참조 로그</strong></li>
</ul>
<pre><code class="language-bash">Created release backend-abc123...
error: Could not find the SHA of the previous release in the git history.
...
Error: Process completed with exit code 1
</code></pre>
<ul>
<li></li>
<li><strong>관련 링크</strong>
<ul>
<li>GitHub Actions Checkout: <a href="https://github.com/actions/checkout">https://github.com/actions/checkout</a></li>
<li>Sentry CLI 문서: <a href="https://docs.sentry.io/cli/releases/">https://docs.sentry.io/cli/releases/</a></li>
</ul>
</li>
</ul>
<!-- notionvc: 5e736829-dde4-4ffa-ba47-45c5b5c1dbb1 -->