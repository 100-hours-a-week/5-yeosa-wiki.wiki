<h2>1. 단계 개요</h2>
<p>이 단계는 기존의 Docker, Docker Compose 기반 단일 호스트 운영 모델에서 발생하는 한계를 해결하기 위해, <code>kubeadm</code>을 활용하여 Kubernetes 클러스터를 직접 구성하고, 컨테이너 기반 애플리케이션을 멀티 노드 환경에서 오케스트레이션하는 구조를 구현하는 것을 목표로 한다.</p>
<hr>
<h2>2. 기술 선택 배경</h2>
<h3>2.1 kubeadm 선택 이유</h3>
<p><strong>기존 Docker 기반의 한계</strong></p>
<ul>
<li>단일 호스트에 의존 → 확장 불가, 장애 시 전체 서비스 중단</li>
<li>컨테이너 간 통신은 로컬 네트워크에 한정 → 멀티 노드 간 통신 불가</li>
<li>수동 배포 및 업데이트 → 자동화와 무중단 배포 어려움</li>
<li>서비스 복구, 리소스 제한, 상태 점검 기능 부재</li>
</ul>
<p><strong>kubeadm의 장점</strong></p>
<ul>
<li>멀티 노드 클러스터 구성 → 수평 확장 가능</li>
<li>서비스 상태 감지 및 자동 복구(Self-healing)</li>
<li>Deployment, ReplicaSet 등을 활용한 무중단 롤링 배포</li>
<li>HPA, Resource Quota 등을 통한 자원 기반 자동 제어</li>
<li>Kubernetes의 핵심 컴포넌트(api-server, etcd 등)를 직접 설치/운영하며 구조 학습 가능</li>
</ul>
<hr>
<h3>2.2 Calico 선택 이유</h3>
<p><strong>Flannel의 한계</strong></p>
<ul>
<li>
<p>Flannel은 <strong>Overlay 네트워크 방식(VXLAN)</strong> 을 기본으로 사용하여,</p>
<p>Pod 간 통신 시 <strong>터널링 오버헤드</strong>가 발생함 → 고속 처리에 불리</p>
</li>
<li>
<p><strong>Layer 2 기반의 단순한 네트워크 구성</strong>만 제공하며,</p>
<p>Kubernetes의 <code>NetworkPolicy</code>를 완전하게 지원하지 않음</p>
</li>
<li>
<p><strong>보안 정책 기능이 제한적</strong>이어서, 네임스페이스 간 통신 제어나 서비스 격리에 불리</p>
</li>
<li>
<p>운영 환경 확장 시(BGP, eBPF, 외부 통신 연동 등) 사용 범위가 좁음</p>
</li>
</ul>
<p><strong>Calico의 장점 (Flannel 대비)</strong></p>
<ul>
<li>
<p><strong>Layer 3 기반 Native Routing</strong> 구조 → VXLAN 없이 <strong>직접 라우팅 가능</strong>,</p>
<p>→ <strong>오버헤드가 없고</strong>, <strong>고속 통신</strong>에 적합</p>
</li>
<li>
<p>Kubernetes의 <code>NetworkPolicy</code>를 <strong>100% 지원</strong> →</p>
<p><strong>보안 제어, 서비스 격리, 제로 트러스트 네트워크</strong> 구축 가능</p>
</li>
<li>
<p>Flannel과 달리 <strong>BGP, IPIP, eBPF</strong> 등 고급 네트워크 기능을 지원 →</p>
<p><strong>멀티 노드/멀티 클러스터/클라우드 연동에 유리</strong></p>
</li>
<li>
<p>성능 면에서도 Flannel보다 <strong>낮은 지연 시간과 높은 처리량</strong>을 제공</p>
</li>
</ul>
<hr>
<h3>2.3 서비스 관점 고려사항</h3>
<p><strong>트래픽 폭발성에 대한 대응 필요</strong></p>
<ul>
<li>온기 서비스는 사진 업로드를 기반으로 하며, 이벤트, 친구 초대 등 외부 요인에 의해 사용자 수가 급격히 늘어날 가능성이 있다.</li>
<li>모든 사용자가 사진을 동시에 업로드할 경우, 서버 부하는 순간적으로 폭발할 수 있다.</li>
<li>Kubernetes는 트래픽이 몰리면 Pod 수를 자동으로 확장하여 빠르게 대응할 수 있으므로, <strong>트래픽 급증에도 서비스 가용성을 유지</strong>할 수 있다.</li>
</ul>
<p><strong>소규모 팀의 운영 효율성 확보</strong></p>
<ul>
<li>온기 팀은 소수의 인원으로 서비스를 개발 및 운영하고 있다.</li>
<li>단순한 3-Tier 아키텍처만으로는 장애 발생 시 수동 대응이 필수이며, 소규모 인력으로는 신속하고 지속적인 장애 대응이 어렵다.</li>
<li>Kubernetes는 기본적으로 <strong>Self-healing(자가 복구)</strong>, <strong>Auto-scaling(자동 확장)</strong> 등 자동화 메커니즘을 제공하여, <strong>적은 인원으로도 안정적인 서비스 운영이 가능</strong>하게 한다.</li>
</ul>
<hr>
<h2>3. 클러스터 구성 및 설계</h2>
<h3>클러스터 토폴로지</h3>

노드 역할 | 수량 | 인스턴스 유형 | 설명
-- | -- | -- | --
Control Plane (Master) | 1 | t3.medium | API 서버, etcd, 컨트롤러 관리
Worker Node | 2 | t3.medium | 애플리케이션 Pod 배포 대상


<blockquote>
<p>이러한 부분은 현재 단계에서는 학습과 구조 이해에 초점이 맞춰져 있기 때문에 감내할 수 있지만,</p>
<p>운영 규모가 커지거나 서비스 중요도가 높아질수록 명확한 한계로 작용할 수 있다.</p>
</blockquote>
<hr>
<h1>최종 정리 문장</h1>
<blockquote>
<p>온기 서비스는 순간적인 사진 업로드 트래픽 폭발과 소규모 인력의 운영 부담을 해결하기 위해, 단일 3-Tier 아키텍처를 넘어 kubeadm 기반 Kubernetes 클러스터를 구축하고, 자동 확장성과 자가 복구 기능을 통해 서비스를 안정적으로 운영할 수 있는 기반을 마련했다</p>
</blockquote>
<!-- notionvc: f2d6d3ac-772e-48af-b01d-daa8eff30605 -->