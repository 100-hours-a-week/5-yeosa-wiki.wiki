# face-recognition

진행 상태: 완료
상위 작업: 2. 성능 테스트 (https://www.notion.so/2-1d954217ba3f806d96e2fead70196816?pvs=21)

## 인물 분류

**사진 100장에 대해서 cpu 사용률 테스트 결과**

```python
Elapsed Time: 62.13 seconds
CPU Usage - Average: 100.18% | Peak: 718.70%
Memory Usage - Average: 346.44 MB | Peak: 448.39 MB
```

### 배치 반복 구조의 효과가 없는 이유

- PyTorch의 경우
    - batch로 묶으면 PyTorch가 내부적으로 `torch.matmul`, `conv2d`, `layernorm` 등을 벡터화된 방식으로 실행
- face_recognition의 경우
    - 라이브러리 형태로 사진을 1장씩만 처리
    - batch로 묶어도 사진이 1장씩 처리되는 것은 변함없기 때문에 성능 개선 없음
    - 라이브러이 없이 dlib을 직접 조합하면 배치 처리가 가능한가?
        - dlib 임베딩 모델은 batch inference를 지원하지 않음
        - 배치 처리가 가능하기 위해선 pytorch로 dlib의 임베딩 모델을 구현해서 학습을 시켜야 함