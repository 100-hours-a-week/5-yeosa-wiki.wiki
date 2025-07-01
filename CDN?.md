<h1>CloudFront 도입 배경 및 구성</h1>
<h2>도입 배경</h2>
<h3>1. <strong>S3 과금 폭증 이슈</strong></h3>
<ul>
<li>
<p>5월 16일 부하 테스트 당시, 정적 리소스를 대량 요청하면서 <strong>S3에 직접 접근</strong>이 집중되었음</p>
</li>
<li>
<p><strong>CDN 미도입 상태</strong>였기 때문에 요청마다 S3가 응답했고, 결과적으로 <strong>비용 급증</strong> 발생</p>
<p>→ S3 사용량 그래프에서 해당 날짜의 <strong>비정상적 피크</strong> 확인됨</p>

![image](https://github.com/user-attachments/assets/4e6e1532-5b24-4f0c-a8c8-ee743fe782e9)

</ul>
<h3>2. <strong>보안상의 문제</strong></h3>
<ul>
<li>CDN 없이 S3에 직접 접근 시, <strong>버킷 도메인이 그대로 노출</strong></li>
<li>이 방식은 다음과 같은 <strong>보안 리스크</strong>를 가짐:
<ul>
<li>버킷 이름 노출 → <strong>의도치 않은 정보 유출</strong></li>
<li>퍼블릭 접근 버킷 오인 → <strong>악성 봇 크롤링 대상</strong></li>
<li>향후 presigned URL, 정책 기반 제어가 어려워짐</li>
</ul>
</li>
</ul>
<h3>3. <strong>성능 최적화</strong></h3>
<ul>
<li><strong>CloudFront 도입 시 장점:</strong>
<ul>
<li>전 세계 엣지 로케이션을 통한 <strong>지연 시간 단축</strong></li>
<li><strong>요청 캐싱</strong>을 통해 원본(S3)에 대한 부하 감소</li>
<li><strong>HTTPS 리디렉션, 압축, 헤더 관리</strong> 등 실무 필수 기능 제공</li>
<li>향후 <strong>WAF, Lambda@Edge 등 확장성 고려 가능</strong></li>
</ul>
</li>
</ul>
<hr>
<h2>CloudFront 구성</h2>

항목 | 내용
-- | --
CDN 서비스 | Amazon CloudFront
Origin | S3 버킷 (dev-ongi-test.s3.ap-northeast-2.amazonaws.com)
접근 제어 | Origin Access Control (OAC) 사용으로 S3 버킷에 CloudFront만 접근 허용
압축 설정 | CloudFront에서 gzip, Brotli 자동 압축 활성화
HTTPS 설정 | HTTP 요청은 자동으로 HTTPS로 리디렉션 설정
허용 메서드 | GET, HEAD, OPTIONS  → OPTIONS는 브라우저의 CORS Preflight 요청을 처리하기 위해 필요
Cache 정책 | CachingOptimized (AWS 제공 기본 정책) 사용
TTL 설정 | 기본 TTL: 24시간 (확인 필요, 정책 상세 설정에 따라 다름)


<hr>
<h2>추가 포인트</h2>
<ul>
<li><strong>S3 접근을 CloudFront로 제한</strong>하면, S3 퍼블릭 액세스 차단 상태에서도 정적 파일 배포 가능</li>
<li><code>OPTIONS</code> 요청을 허용함으로써, <strong>CORS 문제 없이</strong> API 또는 정적 자원 접근 가능</li>
<li><code>Cache key and origin request policy</code> 설정을 통해, <strong>쿼리 스트링, 헤더, 쿠키 등의 캐시 무효화 조건</strong>을 세밀하게 조정 가능</li>
</ul>
<hr>
<h2>마무리 요약</h2>
<p>CloudFront를 도입함으로써 다음과 같은 <strong>성과와 기대효과</strong>를 얻을 수 있습니다:</p>
<ul>
<li>S3 요청 비용 절감 및 버킷 보호</li>
<li>URL 보안 강화 (S3 주소 숨김)</li>
<li>성능 향상 (캐시, 압축, 엣지 배포)</li>
<li>향후 확장성 고려</li>
</ul>
<!-- notionvc: ed1a6e10-cf05-4e85-a499-01d3870c6ca9 -->