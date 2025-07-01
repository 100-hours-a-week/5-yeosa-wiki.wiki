## **1. 문서 개요**

- **작성자**: aaron.lee(이유성)/클라우드
- **작성일**: 2025-05-27
- **목적**
    - S3에 저장된 이미지 파일을 CloudFront를 통해 CDN으로 제공
    - cdn.ongi.today 커스텀 도메인을 사용해 HTTPS로 안전하게 접근

---

## **2. 도입 배경**

- **기존 환경 및 이슈**
    - S3 Presigned URL 방식으로 직접 이미지 제공 → URL 만료 관리 및 응답 지연 발생
    - 대량 이미지 요청 시 S3 직접 호출로 비용·지연 증가
- **비즈니스 요구사항**
    - 빠른 이미지 로드 (낮은 지연)
    - 안전한 HTTPS 전송 및 커스텀 도메인
    - S3 객체는 비공개 유지, CloudFront만 접근 허용
- **목표**
    1. CloudFront CDN을 통한 이미지 캐싱 및 가속화
    2. cdn.ongi.today 도메인의 HTTPS 지원
    3. S3는 비공개 유지, OAC를 통해 안전한 접근 제어

---
<h2><strong>3. 기술 선정 기준 및 비교</strong></h2>
<ul>
<li><strong>평가 항목</strong>
<ol>
<li>성능 (Latency, 캐시 히트율)</li>
<li>보안 (HTTPS, 권한 제어)</li>
<li>확장성 (글로벌 엣지 로케이션)</li>
<li>비용 효율성 (전송·요청 비용)</li>
<li>운영 편의성 (설정·모니터링)</li>
</ol>
</li>
</ul>

대안 | 장점 | 단점
-- | -- | --
A. S3 Presigned URL 직접 제공 | 구현 간단, 별도 인프라 불필요 | URL 만료 관리 필요, 캐싱 없음, 응답 지연
B. S3 Static Website Hosting + CloudFront | HTTPS 가능, 캐싱 제공 | 권한 제어 복잡, OAI/OAC 추가 설정 필요
C. CloudFront with OAC + Custom Domain | S3 비공개 유지, OAC로 안전 제어, 글로벌 캐싱 | 초기 설정 복잡, ACM 인증서 발급 필요


<hr>
<h2><strong>4. 도입 기술 개요</strong></h2>
<ul>
<li><strong>기술명</strong>: Amazon CloudFront CDN</li>
<li><strong>주요 기능</strong>
<ol>
<li>글로벌 엣지 캐싱</li>
<li>HTTPS/TLS 암호화 (Viewer Protocol Policy)</li>
<li>Origin Access Control (OAC)으로 S3 비공개 접근</li>
<li>커스텀 도메인 및 ACM SSL 인증서</li>
</ol>
</li>
<li><strong>아키텍처 구성요소</strong>
<ol>
<li>S3 버킷 (dev-ongi-test, 비공개 + OAC 정책)</li>
<li>CloudFront 배포 (ELX7Y9MXZQOYQ, OAC, CachingOptimized)</li>
<li>ACM 인증서 (us-east-1) – cdn.ongi.today DNS 인증</li>
<li>DNS 레코드 (가비아) – CNAME cdn → <a href="http://dhtlh6qi2tyn8.cloudfront.net">dhtlh6qi2tyn8.cloudfront.net</a>.</li>
</ol>
</li>
</ul>
<!-- notionvc: 0241ff4b-99df-489b-9b39-6f1aa1389437 -->

## **5. 도입 이유 및 기대 효과**

- **핵심 필요성**
    - Presigned URL 복잡도 제거
    - 이미지 로드 성능 개선
    - 보안 강화 및 커스텀 도메인
- **기대 효과**
    1. 평균 응답 시간 200ms → 50ms (캐시 히트 시)
    2. 캐시 히트율 85% 달성
    3. S3 비용 50% 감소 
- **비용 분석**
    - CloudFront 데이터 전송: $0.085/GB (APAC)
    - 요청 비용: $0.0075/10,000 요청
    - 예상 월별 비용 (1TB 트래픽): 약 $85

---

<h2><strong>6. 구현 및 운영 계획</strong></h2>
<p><strong>아키텍처 다이어그램</strong></p>

![image](https://github.com/user-attachments/assets/a76c4ad2-e56a-4f16-91cb-2b6bc69743cd)


<pre><code>사용자 → cdn.ongi.today → CloudFront Edge → OAC → S3 (dev-ongi-test)
</code></pre>
<p><strong>구현 단계</strong></p>
<ol>
<strong>1. S3 버킷 정책 추가 (OAC 권한)</strong>
</ol>
<pre><code>{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Sid&quot;: &quot;AllowCloudFrontOAC&quot;,
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Principal&quot;: { &quot;Service&quot;: &quot;cloudfront.amazonaws.com&quot; },
      &quot;Action&quot;: &quot;s3:GetObject&quot;,
      &quot;Resource&quot;: &quot;arn:aws:s3:::dev-ongi-test/*&quot;,
      &quot;Condition&quot;: {
        &quot;StringEquals&quot;: {
          &quot;AWS:SourceArn&quot;: &quot;arn:aws:cloudfront::&lt;account-id&gt;:distribution/ELX7Y9MXZQOYQ&quot;
        }
      }
    }
  ]
}
</code></pre>
<ol>
<strong>2. CloudFront 배포 생성</strong>
</ol>
<pre><code>Origin: dev-ongi-test.s3.ap-northeast-2.amazonaws.com
OAC: ongi-oac
Viewer Protocol Policy: Redirect HTTP to HTTPS
Caching Policy: CachingOptimized
Security Policy: TLSv1.2_2021
</code></pre>
<ol>
<strong>3. ACM 인증서 발급 (us-east-1)</strong>
<ul>
도메인: cdn.ongi.today
DNS 인증: CNAME 레코드 추가
</ul>

<strong>4. CloudFront 커스텀 도메인 등록</strong>
<ul>
Alternate Domain Names: cdn.ongi.today
SSL 인증서: cdn.ongi.today 선택
</ul>

<strong>5. DNS 레코드 설정</strong><
</ol>

타입 | 호스트 | 값
-- | -- | --
CNAME | cdn.ongi.today | dhtlh6qi2tyn8.cloudfront.net.


<p><strong>운영 절차</strong></p>
<ul>
<li>캐시 무효화:</li>
</ul>
<pre><code>aws cloudfront create-invalidation --distribution-id ELX7Y9MXZQOYQ --paths &quot;/*&quot;
</code></pre>
<ul>
<li>로그 모니터링: CloudFront 로그 → S3, Athena 분석</li>
</ul>
<!-- notionvc: 4dd88659-6fb9-41f0-8e33-d6b13441a6b9 -->


<h2><strong>7. 결과 및 평가</strong></h2>

지표 | 도입 전 | 도입 후
-- | -- | --
평균 응답 시간 | 200ms | 50ms
캐시 히트율 | N/A | 85%
S3 요청 비용 하루 평균 | $0.6 | 월 $0.2 (66% 절감)
SSL 지원 여부 | 미지원 | 100% (HTTPS)


<p><strong>학습 및 개선 사항</strong></p>
<ul>
<li>TTL, 경로별 캐싱 정책 세분화</li>
<li>WAF 연동 검토 (Bot 차단)</li>
<li>실시간 로그 분석 자동화</li>
</ul>
<hr>
<h2><strong>8. 결론 및 향후 계획</strong></h2>
<ul>
<li><strong>요약</strong>
<ul>
<li>CloudFront OAC + 커스텀 도메인으로 S3 이미지 CDN 구축 완료</li>
<li>성능·보안·비용 목표 달성
<ul>
<li>비용 66% 감소</li>
<li>캐시 히트율 85%</li>
<li>HTTPS로 암호화된 통신 지원</li>
</ul>
</li>
</ul>
</li>
<li><strong>향후 과제</strong>
<ol>
<li>멀티 리전 배포 (미국·유럽)</li>
<li>AWS WAF 및 Geo Restriction 도입</li>
<li>실시간 로그 스트리밍 (Kinesis, Lambda)</li>
</ol>
</li>
</ul>
<hr>
<h2><strong>9. 부록</strong></h2>
<ul>
<li><strong>용어 정의</strong>
<ul>
<li><strong>OAC</strong>: Origin Access Control, CloudFront가 S3 객체에 안전하게 접근하도록 권한 관리</li>
<li><strong>ACM</strong>: AWS Certificate Manager, SSL/TLS 인증서 관리</li>
<li><strong>TTL</strong>: Time To Live, 캐시 데이터 유지 기간</li>
</ul>
</li>
</ul>
<!-- notionvc: d4a37b19-96cb-4367-b640-a1a1965531c1 -->