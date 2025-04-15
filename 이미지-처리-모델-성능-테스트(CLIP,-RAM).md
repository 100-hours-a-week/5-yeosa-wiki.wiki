<h2 data-start="69" data-end="97" class="">🧪 이미지 태깅 성능 비교 테스트 설계 요약</h2>
<h3 data-start="99" data-end="108" class="">📌 목적</h3>
<ul data-start="109" data-end="225">
<li data-start="109" data-end="154" class="">
<p data-start="111" data-end="154" class=""><strong data-start="111" data-end="119">CLIP</strong>과 <strong data-start="121" data-end="130">RAM++</strong> 모델의 실제 이미지 태깅 성능을 비교하여,</p>
</li>
<li data-start="155" data-end="225" class="">
<p data-start="157" data-end="225" class="">모델 종류와 디바이스(CPU vs GPU), 배치 전략(batch size)에 따른 <strong data-start="204" data-end="221">속도와 자원 사용 효율성</strong>을 평가</p>
</li>
</ul>
<hr data-start="227" data-end="230" class="">
<h3 data-start="232" data-end="245" class="">📁 테스트 조건</h3>
<div class="pointer-events-none relative left-[50%]! flex w-[100cqw] translate-x-[-50%] justify-center *:pointer-events-auto"><div class="tableContainer horzScrollShadows">
항목 | 내용
-- | --
데이터 | 이미지 100장 (고정 샘플)
태깅 대상 모델 | CLIP (ViT-B/32) vs RAM++ (Swin-L 기반)
디바이스 환경 | CPU, T4 GPU (CUDA)
배치 전략 | 배치 크기 1, 16, 32

</div></div>
<hr data-start="866" data-end="869" class="">
<h3 data-start="871" data-end="883" class="">🧪 실험 구조</h3>
<ul data-start="885" data-end="1033">
<li data-start="885" data-end="998" class="">
<p data-start="887" data-end="998" class="">총 <strong data-start="889" data-end="899">12개 조합</strong> 테스트 진행:<br data-start="907" data-end="910">
(2 모델) × (2 디바이스) × (3 배치 크기)<br data-start="941" data-end="944">
→ 예: <code data-start="951" data-end="972">clip_cpu_100_single</code>, <code data-start="974" data-end="996">ram_gpu_100_batch_32</code> 등</p>
</li>
<li data-start="1000" data-end="1033" class="">
<p data-start="1002" data-end="1033" class="">모든 테스트는 <strong data-start="1010" data-end="1025">같은 100장 이미지</strong>에 대해 수행됨</p></li></ul>