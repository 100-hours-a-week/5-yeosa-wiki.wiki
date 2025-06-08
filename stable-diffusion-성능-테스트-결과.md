## **a. 하드웨어 스펙**

### 가. Colab T4 환경에서의 CPU 스펙 요약

- **vCPU 개수**: 2개 (Hyper-threading 포함)
- **물리 코어 수**: 1개 (또는 2개로 가상 할당)
- **총 논리 코어 기준 200% = 2 vCPU 전체 사용**
- **RAM (시스템 메모리): 12.7GB** 사용 가능 
(기준 시스템 총 13GB 전후)

### 나. GPU: Nvidia T4 tesla

## b. 스타일 변환

### **가. 모델 로딩 리소스 사용률 테스트 결과**

```python
Elapsed Time: 약 60초
CPU Usage - Average: 27.9% | Peak: 74.0%
Memory Usage - Average: 14.7% | Peak: 16.2%
GPU Usage - Average: 0.0% | Peak: 0.0%
GPU Memory - Average: 73.8MB | Peak: 102.0MB
Disk Usage - Increase: 42.24GB → 45.18GB (+2.94GB)
```

| CPU 사용률 | 사용한 코어 수 (추정) |
| --- | --- |
| **27.9% 평균** | ≒ **0.56 개 코어** (2 × 0.279) |
| **74.0% 피크** | ≒ **1.48 개 코어** (2 × 0.740) |

### **나. 요청 1건 수행 시 리소스 사용률 테스트 결과**

```python
Elapsed Time: 약 5초
CPU Usage - Average: 48.4% | Peak: 94.5%
Memory Usage - Average: 22.6% | Peak: 22.9%
GPU Usage - Average: 6.2% | Peak: 32.0%
GPU Memory - Average: 2874.6MB | Peak: 2984.0MB
Disk Usage - Stable (47.85GB / 253.06GB)
```

| CPU 사용률 | 사용한 코어 수 (추정) |
| --- | --- |
| **48.4% 평균** | ≒ **0.97 개 코어** (2 × 0.484) |
| **94.5% 피크** | ≒ **1.89 개 코어** (2 × 0.945) |