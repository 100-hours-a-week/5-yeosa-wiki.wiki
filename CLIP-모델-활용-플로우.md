# CLIP 임베딩 활용 카테고리 분류 플로우

### 📌 개요

- 사용자 이미지에 대해 **사전 정의된 카테고리 키워드와의 의미적 유사성**을 기준으로 분류
- 비슷한 이미지들끼리 먼저 그룹화하여 **태깅 일관성 확보** 및 **불필요한 연산 최소화**
- 이후 각 그룹 단위로 대표 임베딩을 추출하여 **카테고리 매칭 효율화**

### 사용 모듈

- **CLIP (image & text encoder)**: 이미지 임베딩 + 카테고리 키워드 임베딩
- **scikit-learn**
    - `cosine_similarity`: 이미지 간 유사도 계산
    - `KMeans` 또는 `NearestNeighbors`: 유사 이미지 KNN 그룹화

## 단계별 상세 플로우

### 1. 카테고리 키워드 임베딩 사전 구축 (1회성)

```python
category_keywords = ["person", "food", "nature", "architecture", "emotion", ...]
text_features = model.encode_text(clip.tokenize(["a photo of " + c for c in category_keywords]))
text_features /= text_features.norm(dim=-1, keepdim=True)
```

→ 사전 정의된 카테고리 키워드 리스트를 CLIP 텍스트 인코딩 후 정규화하여 저장

### 2. 입력 이미지 임베딩

```python
image_features = model.encode_image(preprocessed_image)
image_features /= image_features.norm(dim=-1, keepdim=True)
```

→ 이미지 1장 또는 배치 입력에 대해 임베딩 추출 및 정규화

### 3. 이미지 유사도 기반 KNN 그룹화

- 유사한 이미지들끼리 그룹핑 (클러스터링 또는 근접 이웃 방식)

```python
from sklearn.neighbors import NearestNeighbors

nn = NearestNeighbors(n_neighbors=5, metric='cosine')
nn.fit(image_features)
distances, indices = nn.kneighbors(image_features)
```

→ 또는 `AgglomerativeClustering`, `KMeans`, `DBSCAN`도 대안

### 4. 대표 임베딩과 카테고리 키워드 간 유사도 계산

```python
similarity = cosine_similarity(group_embeds.cpu().numpy(), text_features.cpu().numpy())
topk_indices = similarity.argsort(axis=1)[:, -k:][:, ::-1]
```

### 5. 결과 반환: 카테고리 / 사진 리스트

- category와 images를 연결해서 반환
- 경로는 URL 형태로 반환 (예: `http://server:8000/img3.jpg`)
- 반환 예시:

```python
[
    {
      "category": "food",
      "images": ["http://server:8000/img1.jpg"]
    },
    {
      "category": "beach",
      "images": ["http://server:8000/img2.jpg"]
    },
    {
      "category": "others",
      "images": ["http://server:8000/img3.jpg", "http://server:8000/img4.jpg"]
    }
]
```

→ 유사한 키워드가 없는 사진은 others로 분류

## ✨ 플로우 요약 문장

> 이 파이프라인은 CLIP 임베딩을 기반으로 입력 이미지 간 유사도를 계산하고,
> 
> 
> KNN 기반으로 비슷한 이미지들을 그룹화한 뒤, 각 그룹에 대해 대표 임베딩을 산출하여
> 
> 사전 정의된 카테고리 키워드와의 코사인 유사도를 통해 카테고리를 매핑한다.
> 

---

# CLIP 임베딩 활용 중복 사진 필터링 플로우

### 📌 개요

- 동일한 장소/장면/구도에서 촬영된 이미지 중 **중복 또는 매우 유사한 사진들을 자동으로 그룹핑**
- 사용자 UI에서 **중복 이미지 제거**, **대표 컷 선택**, **앨범 정리 자동화**에 활용

### 사용 모듈

- **CLIP**
    - 이미지 임베딩: `model.encode_image(...)`
- **scikit-learn**
    - 유사도 계산: `cosine_similarity`
    - 클러스터링: `DBSCAN` 또는 `AgglomerativeClustering` (유사도 기반)
    

## 단계별 상세 플로우

### 1. 입력 이미지 임베딩

```python
image_features = model.encode_image(preprocessed_image)
image_features /= image_features.norm(dim=-1, keepdim=True)
```

→ 이미지 1장 또는 배치 입력에 대해 임베딩 추출 및 정규화

### 2. 이미지 간 코사인 유사도 행렬 계산

```python
from sklearn.metrics.pairwise import cosine_similarity

similarity_matrix = cosine_similarity(image_features.cpu().numpy())
```

- `N x N` 행렬 반환 (입력 이미지 N장)

### 3. 유사 이미지 그룹핑 (DBSCAN 기반)

```python
from sklearn.cluster import DBSCAN

# 임계값 기준: cosine distance = 1 - cosine similarity
db = DBSCAN(eps=0.1, metric="cosine", min_samples=2)
labels = db.fit_predict(image_features.cpu().numpy())
```

- `eps=0.1` 정도면 similarity가 0.9 이상인 이미지를 같은 그룹으로 봄
- `label = -1`은 단독 이미지로 간주 (outlier)

### 4. 그룹별 이미지 경로 정리

```python
from collections import defaultdict

grouped_images = defaultdict(list)
for idx, label in enumerate(labels):
    if label != -1:
        grouped_images[label].append(image_urls[idx])

result = list(grouped_images.values())
```

---

### 5. 결과 반환 형식

```python
[
    ["http://server:8000/img1.jpg", "http://server:8000/img3.jpg"],
    ["http://server:8000/img2.jpg", "http://server:8000/img4.jpg"]
]
```

- 각 리스트는 **유사한 이미지로 구성된 그룹**을 의미
- 단독 이미지(`label == -1`)는 반환하지 않음

## ✨ 플로우 요약 문장

> 이 파이프라인은 CLIP 이미지 임베딩을 기반으로 전체 이미지 간의 코사인 유사도를 계산하고,
> 
> 
> DBSCAN 클러스터링 알고리즘을 통해 **유사도가 높은 이미지들을 자동으로 그룹화**한다.
> 
> 결과적으로, 사용자는 **중복되거나 거의 동일한 사진들을 묶어서 정리**할 수 있으며,
> 
> 대표 사진만을 선택하거나 유사한 사진 중 하나만 남겨 앨범을 간결하게 구성할 수 있다.
> 

---

# CLIP 임베딩 활용 하이라이트 스코어링 플로우

### 📌 개요

- 다수의 사진 중 **미적으로 더 뛰어난 사진**을 정량적으로 평가
- 하이라이트 자동 선택, 앨범 대표 컷 지정, 요약 앨범 구성 등에 활용

### 사용 모듈

- **CLIP (image encoder)**
    
    → 미리 학습된 비주얼 임베딩 사용
    
- **scikit-learn** (Prompt 방식 + Linear Probe)
    
    → `cosine_similarity`, `LinearRegression`
    
- **PyTorch** (Linear 방식)
    
    → `torch.nn.Linear`, `torch.nn.functional` `torch.optim.Adam`, `MSELoss`
    
- (선택적으로) **LAION-Aesthetic** or **AVA** dataset

## 단계별 상세 플로우

### 🔁 MVP 방식: Prompt 기반 zero-shot aesthetic scoring

### 1. 이미지 임베딩 추출

```python
image_features = model.encode_image(images)
image_features /= image_features.norm(dim=-1, keepdim=True)
```

### 2. 논문 기반 프롬프트 구성

→ 긍정, 부정적 사진임을 표현하는 프롬프트로 임베딩

```python
# 1. 프롬프트 리스트 생성 (aesthetic 등급을 표현하는 형용사 사용)
adjectives = [
    "terrible", "bad", "poor", "average", "nice",
    "good", "great", "beautiful", "amazing", "outstanding"
]
prompts = [f"a {adj} photo" for adj in adjectives]

# 2. 텍스트 임베딩
text_features = model.encode_text(clip.tokenize(prompts))
text_features /= text_features.norm(dim=-1, keepdim=True)
```

### 3. CLIP 유사도 기반 점수 추정

→ softmax-weighted 평균 방식으로 score 예측

```python
import torch
import torch.nn.functional as F
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

# image_features: torch.Tensor [N, D] (사전 추출된 이미지 임베딩)
# text_features: torch.Tensor [10, D] (aesthetic 프롬프트 임베딩)

# 1. numpy로 변환
image_np = image_features.cpu().numpy()
text_np = text_features.cpu().numpy()

# 2. cosine similarity 계산 → shape [N, 10]
cos_sims = cosine_similarity(image_np, text_np)

# 3. softmax 적용 → aesthetic 점수 분포
cos_sims_tensor = torch.tensor(cos_sims)  # shape: [N, 10]
aesthetic_scores = F.softmax(cos_sims_tensor, dim=-1)
```

- `0~1` 범위의 실수 aesthetic score가 계산됨

### 4. 결과 반환

- 각 카테고리별로, 이미지 - 점수 쌍을 반환
- 반환 예시:

```python
[
    {
      "category": "food",
      "images": [
        { "image": "http://server:8000/img1.jpg", "score": 0.91 }
      ]
    },
    {
      "category": "beach",
      "images": [
        { "image": "http://server:8000/img2.jpg", "score": 0.86 }
      ]
    }
  ]
```

## 🔮 향후 계획: Linear Probing 방식 도입

### 1. 학습용 aesthetic dataset 확보

- **LAION-Aesthetic**, **AVA dataset** 등에서
    
    `(이미지, score)` 쌍으로 구성된 학습 데이터셋 준비
    
- `score`: 보통 1~10 사이의 연속형 또는 정수형 평가 점수

### 2. 학습용 CLIP 임베딩 추출 (오프라인 처리)

```python
# image_features.shape: [num_samples, 512]
train_features = model.encode_image(train_images)
train_features /= train_features.norm(dim=-1, keepdim=True)
```

### 3. Linear 회귀 모델 학습

- scikit-learn 방식

```python
from sklearn.linear_model import LinearRegression

reg = LinearRegression()
reg.fit(train_features.cpu().numpy(), train_scores)
```

- PyTorch 학습 방식

```python
import torch.nn as nn

class AestheticRegressor(nn.Module):
    def __init__(self, dim=512):
        super().__init__()
        self.linear = nn.Linear(dim, 1)

    def forward(self, x):
        return self.linear(x).squeeze(1)  # shape [B]

model = AestheticRegressor()
loss_fn = nn.MSELoss()
optimizer = torch.optim.Adam(model.parameters(), lr=1e-4)

# 학습 루프 생략 가능
```

### 4. 점수 추정 (추론 시)

```python
with torch.no_grad():
    scores = model(image_features).cpu().numpy()
```

### 5. 결과 반환

- 각 카테고리별로, 이미지 - 점수 쌍을 반환
- 반환 예시:

```python
[
    {
      "category": "food",
      "images": [
        { "image": "http://server:8000/img1.jpg", "score": 0.91 }
      ]
    },
    {
      "category": "beach",
      "images": [
        { "image": "http://server:8000/img2.jpg", "score": 0.86 }
      ]
    }
  ]
```

## ✨ 플로우 요약 문장

> 이 파이프라인은 CLIP 이미지 임베딩을 이용하여
> 
> 
> Prompt 기반 또는 Linear Probing 기반의 aesthetic 점수를 추정한다.
> 
> Prompt 기반 방식은 `"This is a photo with aesthetic score N"` 형식의 텍스트와의 유사도를 통해 점수를 추정하며,
> 
> Linear Probing 방식은 LAION-Aesthetic이나 AVA 데이터셋으로 학습된 선형 회귀 모델을 통해 더 정교한 점수 예측이 가능하다.
> 
> 결과 점수는 하이라이트 추천, 자동 앨범 구성, 대표 사진 선정 등에 사용된다.
> 

---

# CLIP 임베딩 활용 저품질 이미지 필터링 플로우

### 📌 개요

- 초점 흐림, 픽셀 깨짐, 과도한 노이즈 등 **저품질 이미지를 자동 탐지**
- aesthetic과는 별개의 **기계적 품질 판단** 기준 제공

### 사용 모듈

- `sklearn.metrics.pairwise.cosine_similarity`
- `torch`
- `numpy`
    
    

## 단계별 상세 플로우

### 1. 텍스트 임베딩 생성 (프롬프트 쌍)

```python
prompts = [
    "a sharp, clear photo",                # good_0
    "a blurry, out-of-focus photo",        # bad_0
    "a high-resolution photo",             # good_1
    "a pixelated, low-resolution photo",   # bad_1
    "a clean photo",
    "a noisy, grainy photo",
    "a well-lit photo",
    "a poorly lit, underexposed photo",
    "a natural-looking photo",
    "a photo with compression artifacts"
]

flat_prompts = [p for pair in prompts for p in pair]  # length = 10
text_features = model.encode_text(clip.tokenize(flat_prompts))
text_features = text_features.cpu().numpy()
```

### 2. 코사인 유사도 계산

```python
from sklearn.metrics.pairwise import cosine_similarity

image_features_np = image_features.cpu().numpy()
similarity = cosine_similarity(image_features_np, text_features)
```

### 3. 프롬프트 쌍별 품질 점수 계산

```python
import numpy as np

num_criteria = len(prompts)
quality_scores = np.stack([
similarity[:, i * 2] - similarity[:, i * 2 + 1]
for i in range(num_criteria)
], axis=1)  # shape: [N, 5]
```

### 4. 저품질 이미지 판별

```python
threshold = 0.2  # 낮은 점수면 저품질로 간주
low_quality_mask = (quality_scores < threshold).any(axis=1)
low_quality_images = [url for i, url in enumerate(image_urls) if low_quality_mask[i]]
```

### 5. 결과 반환

- 퀄리티 점수가 threshold 아래인 이미지만 반환
- 반환 예시

```python
[
  "http://server:8000/img2.jpg",
  "http://server:8000/img3.jpg"
]
```

## ✨ 플로우 요약 문장

> 이 파이프라인은 사전 추출된 CLIP 임베딩을 이용하여
> 
> 
> 품질 관련 프롬프트 쌍(예: `"a sharp photo"` vs `"a blurry photo"`)과의 유사도를 비교하고,
> 
> **초점 흐림, 해상도, 노이즈, 조명, 압축 문제 등 다양한 품질 요소**에 대해
> 
> 개별적으로 점수를 계산한다.
>