<h2>OpenVPN 라우팅 문제 트러블슈팅 가이드</h2>
<hr>
<h3>문제 요약</h3>
<p>OpenVPN을 통해 Mac에서 GCP 내부 애플리케이션 서버에 접속하려 했지만, 통신이 되지 않음. 다음과 같은 상황 발생:</p>

경로 | 상태
-- | --
Mac → OpenVPN 서버 | ✅ 성공 (ping 됨)
OpenVPN 서버 → App 서버 (10.0.x.x) | ✅ 성공 (ping 됨)
Mac → App 서버 (10.0.x.x) | ❌ 실패 (Request timeout)


<hr>
<h3>[2] OpenVPN 서버에서 NAT 방식 사용 설정</h3>
<p>OpenVPN Admin UI &gt; VPN Settings &gt; Routing</p>
<ul>
<li><code>Should VPN clients have access to private subnets?</code> → <strong>Yes, using NAT</strong></li>
<li><code>Private subnets</code> → <strong>10.0.0.0/16</strong> 입력</li>
<li><code>Save Settings</code> → <code>Update Running Server</code></li>
</ul>
<hr>
<h3>대안: 클라이언트 라우팅이 아닌 서버에서 응답 NAT 처리</h3>
<p><code>NAT</code> 방식을 사용하면 App 서버는 응답을 OpenVPN 서버로 보내게 되고,</p>
<p>OpenVPN 서버가 다시 Mac 클라이언트로 응답을 전달하기 때문에 <strong>경로 문제를 우회</strong>할 수 있음.</p>
<hr>
<h3>테스트 방법</h3>
<h3>1. 클라이언트(Mac)에서</h3>
<pre><code class="language-bash">ping 10.0.20.5      # GCP App 서버
ssh user@10.0.20.5  # SSH 접속

</code></pre>
<h3>2. App 서버에서 응답 확인</h3>
<pre><code class="language-bash">sudo tcpdump -i eth0 icmp

</code></pre>
<hr>
<h3>✅ 결론</h3>
<ul>
<li>GCP VPC 내부의 인스턴스가 OpenVPN 클라이언트의 IP 대역(172.27.x.x)을 모르면 <strong>응답 경로가 없어 통신이 실패</strong></li>
<li>해결 방법:
<ul>
<li>GCP 라우팅 테이블에 <code>172.27.0.0/16</code> 경로 추가 + 다음 홉을 OpenVPN 서버로 지정</li>
<li>또는 OpenVPN NAT 설정으로 GCP 내부 서버가 응답을 OpenVPN 서버로만 보내도록 구성</li>
</ul>
</li>
</ul>
<!-- notionvc: cdbda29d-c894-4524-b65e-a6a42caea471 -->