<h2>1. 단계 개요</h2>
<p>이 단계는 기존 Docker, kubeadm 기반 단일 클러스터 운영 모델에서 발생하는 한계를 해결하기 위해,</p>
<p><strong>AWS ECS 혹은 EKS</strong>를 활용하여 <strong>완전한 Kubernetes 기반 멀티노드 오케스트레이션 환경</strong>을 구축하고,</p>
<p>서비스의 <strong>확장성, 안정성, 자동화 수준을 한 단계 업그레이드</strong>하는 것을 목표로 한다.</p>
<p>특히,</p>
<p><strong>온기 서비스는 한 명의 사용자로부터 발생할 수 있는 대량 사진 업로드 트래픽과 장애 상황에 신속히 대응해야</strong> 하므로, 수작업 관리에 한계가 있는 kubeadm 기반 운영을 넘어, EKS의 <strong>자동화된 확장성과 고가용성</strong>을 적극 활용해야 한다.</p>
<hr>
<h2>2. 기술 선택 배경</h2>
<h3>2.1 kubeadm만으로는 부족한 이유</h3>

항목 | kubeadm 한계 | Kubernetes(EKS/ECS) 도입 효과
-- | -- | --
운영 자동화 | 설치, 업그레이드, 인증서 갱신 모두 수작업 | 관리형 Control Plane, 자동 헬스체크, 운영 간소화
고가용성 | Master 장애 시 전체 서비스 영향 | EKS Control Plane은 다중 AZ 분산, 자동 복구
확장성 | 노드 추가/삭제 수작업, 복잡한 스케일링 | HPA, Cluster Autoscaler 통한 즉각적 확장
보안 통합 | IAM, VPC 통합 직접 설정 | AWS IAM Roles, VPC 네이티브 연동 지원
운영 인력 부담 | 수작업 유지보수, 문제 발생 시 빠른 대응 어려움 | 자동화 기반 운영, 소규모 팀에 최적화


<hr>
<h1>최종 정리 문장</h1>
<blockquote>
<p>온기 서비스는 소규모 팀이 한 명의 사용자로부터 발생할 수 있는 대량의 사진 업로드 트래픽과 장애 상황을 효율적으로 대응해야 하므로, 직접 운영 부담이 큰 kubeadm을 넘어서 EKS의 자동화와 고가용성 기능을 통해 서비스를 안정적으로 운영해야 한다.</p>
</blockquote>
<!-- notionvc: 1dd7de18-7ce6-4157-b137-699867001921 -->