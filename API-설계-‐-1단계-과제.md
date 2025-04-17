# API 설계(1단계 과제)

진행 상태: 진행 중
태그: 설계

### API 명세 페이지

[구글 스프레드 시트](https://docs.google.com/spreadsheets/d/1spP9P88Rj7WwetS3SQaXliyv_WitiE8YSmn95qWlQ6A/edit?gid=1878554884#gid=1878554884)

# 1. 엔드포인트 목록 및 기능 설명

| 기능 | Method | Endpoint | 설명 |
| --- | --- | --- | --- |
| 앨범 생성 (임베딩) | `POST` | `/api/v1/albums/embeddings` | 입력 이미지들을 받아 CLIP 기반 임베딩을 생성하고 캐싱 |
| 앨범 생성 (중복 판별) | `POST` | `/api/v1/albums/duplicates` | 입력 이미지들의 임베딩을 바탕으로 유사도를 계산하고 중복 이미지 그룹화 |
| 앨범 생성 (품질 측정) | `POST` | `/api/v1/albums/quality` | 이미지 품질(흐림 등)을 평가하고 낮은 품질 이미지를 필터링 |
| 앨범 생성 (카테고리 분류) | `POST` | `/api/v1/albums/categories` | 입력 이미지들을 사전에 정의된 카테고리로 분류 |
| 앨범 생성 (하이라이트 점수) | `POST` | `/api/v1/albums/scores` | 카테고리 내 이미지들의 대표성/품질 기반 하이라이트 점수 계산 |
| 앨범 생성 (인물 클러스터링) | `POST` | `/api/v1/albums/people` | 얼굴 임베딩을 통해 인물별로 이미지 클러스터링 수행 |
| **사진 스타일 변환** | `POST` | `/api/v1/style` | 지정한 스타일(e.g., ghibli, pixel, comic 등)로 이미지 변환 요청 |

---

# 2. API 요청/응답 예시

### ▸ `/api/v1/albums/embeddings`

- Request
    
    ```json
    {
      "images": ["http://server:8000/img1.jpg", "http://server:8000/img2.jpg"]
    }
    ```
    
- Response
    
    ```json
    {
      "message": "success",
      "data": null
    }
    ```
    

### ▸ `/api/v1/albums/duplicates`

- Request
    
    ```json
    {
      "images": ["http://server:8000/img1.jpg", "http://server:8000/img2.jpg", "http://server:8000/img3.jpg", "http://server:8000/img4.jpg"]
    }
    ```
    
- Response
    
    ```json
    {
      "message": "success",
      "data": {
        "duplicates": [
          ["http://server:8000/img1.jpg", "http://server:8000/img3.jpg"],
          ["http://server:8000/img2.jpg", "http://server:8000/img4.jpg"]
        ]
      }
    }
    ```
    

### ▸ `/api/v1/albums/quality`

- Request
    
    ```json
    {
      "images": ["http://server:8000/img1.jpg", "http://server:8000/img2.jpg", "http://server:8000/img3.jpg", "http://server:8000/img4.jpg"]
    }
    ```
    
- Response
    
    ```json
    {
      "message": "success",
      "data": {
        "low-quality": [
          "http://server:8000/img2.jpg",
          "http://server:8000/img3.jpg"
        ]
      }
    }
    ```
    

### ▸ `/api/v1/albums/categories`

- Request
    
    ```json
    {
      "images": ["http://server:8000/img1.jpg", "http://server:8000/img2.jpg", "http://server:8000/img3.jpg", "http://server:8000/img4.jpg"]
    }
    ```
    
- Response
    
    ```json
    {
      "message": "success",
      "data": {
        "categories": {
          "food": ["http://server:8000/img1.jpg"],
          "beach": ["http://server:8000/img2.jpg"],
          "others": ["http://server:8000/img3.jpg", "http://server:8000/img4.jpg"]
        }
      }
    }
    ```
    

### ▸ `/api/v1/albums/scores`

- Request
    
    ```json
    {
      "categories": [
        {
          "category": "food",
          "images": ["http://server:8000/img1.jpg"]
        },
        {
          "category": "beach",
          "images": ["http://server:8000/img2.jpg"]
        }
      ]
    }
    ```
    
- Response
    
    ```json
    {
      "message": "success",
      "data": {
        "food": [
          { "image": "http://server:8000/img1.jpg", "score": 0.91 }
        ],
        "beach": [
          { "image": "http://server:8000/img2.jpg", "score": 0.86 }
        ]
      }
    }
    ```
    

### ▸ `/api/v1/albums/people`

- Request
    
    ```json
    {
      "images": ["http://server:8000/img1.jpg", "http://server:8000/img2.jpg", "http://server:8000/img3.jpg", "http://server:8000/img4.jpg"]
    }
    ```
    
- Response
    
    ```json
    {
      "message": "success",
      "data": {
        "people_clusters": {
          "person1": [
            "http://server:8000/img1.jpg",
            "http://server:8000/img3.jpg"
          ],
          "person2": [
            "http://server:8000/img2.jpg"
          ]
        }
      }
    }
    ```
    

---

### ▸ `/api/v1/style`

- Request
    
    ```json
    {
      "images": "http://server:8000/img1.jpg",
      "style": "ghibli"
    }
    ```
    
- Response
    
    ```json
    {
        "message" : "success",
        "data" : {
            "image" : "http://server:8000/img1.jpg"
        }
    }
    ```
    

### ▸ 실패 응답 예시

- **400 Bad Request** – 필드 누락 등 잘못된 요청 형식
    
    ```json
    {
      "message": "invalid_request",
      "data": null
    }
    ```
    
- **422 Unprocessable Entity** – URL 유효성 실패
    
    ```json
    {
        "message" : "invalid_image_url",
        "data" : {
            "images": ["invalid_url1", "invalid_url2", "invalid_url3"]
        }
    }
    ```
    
- **428 Precondition Required** – 이미지 임베딩이 캐시되어 있지 않음
    
    ```json
    {
      "message": "embedding_required",
      "data": {
        "images": [
          "http://server:8000/img1.jpg"
        ]
      }
    }
    ```
    
- **500 Internal Server Error** – 서버 처리 중 예기치 못한 오류
    
    ```json
    {
      "message": "internal_server_error",
      "data": null
    }
    ```
    

---

# 3. 입력/출력 스키마

### ▸ 공통 입력 스키마

```python
from pydantic import BaseModel, HttpUrl
from typing import List, Dict, Optional

class ImageListRequest(BaseModel):
    images: List[HttpUrl]

class ImageCategoryGroup(BaseModel):
    category: str
    images: List[HttpUrl]

class CategoryScoreRequest(BaseModel):
    categories: List[ImageCategoryGroup]
    
class StyleRequest(BaseModel):
    image: HttpUrl
    style: constr(strip_whitespace=True, min_length=1)
```

### ▸ 공통 출력 스키마

```python
class BaseResponse(BaseModel):
    message: str
    data: dict | None = None

class UrlListResponse(BaseResponse):
    data: List[HttpUrl]

class CategorizedImageResponse(BaseResponse):
    data: Dict[str, List[HttpUrl]]  # 예: { "food": [...], "beach": [...] }

class ScoredImage(BaseModel):
    image: HttpUrl
    score: float

class CategoryScoreResponse(BaseResponse):
    data: Dict[str, List[ScoredImage]]

class PeopleClusterResponse(BaseResponse):
    data: Dict[str, List[HttpUrl]]  # person1, person2 등
    
class StyleResponse(BaseModel):
    message: Literal["success"]
    data: dict
```

### ▸ 예외 응답 스키마

```python
class ErrorResponse(BaseModel):
    message: str
    data: dict | None = None

class InvalidRequestResponse(BaseModel):
    message: Literal["invalid_request"]
    data: Optional[dict] = None

class InvalidImageUrlResponse(ErrorResponse):
    data: Dict[str, List[str]]  # 예: {"images": ["invalid_url1", ...]}

class EmbeddingRequiredResponse(ErrorResponse):
    message: Literal["embedding_required"]
    data: Dict[str, List[HttpUrl]]  # 예: { "missing": [ ... ] }
    
class InternalServerErrorResponse(BaseModel):
    message: Literal["internal_server_error"]
    data: Optional[dict] = None
```

### ▸ 각 API와 연결 예시

| API Endpoint | Request Model | Success Response | Error Response |
| --- | --- | --- | --- |
| `/albums/embeddings` | `ImageListRequest` | `BaseResponse(data=None)` | `InvalidImageUrlResponse`, `ErrorResponse` |
| `/albums/duplicates` | `ImageListRequest` | `BaseResponse(data={"duplicates": List[List[HttpUrl]]})` | `InvalidImageUrlResponse`, `EmbeddingRequiredResponse`, `ErrorResponse` |
| `/albums/quality` | `ImageListRequest` | `CategorizedImageResponse` (data key: `"low-quality"`) | `InvalidImageUrlResponse`, `ErrorResponse` |
| `/albums/categories` | `ImageListRequest` | `CategorizedImageResponse` (data key: `"categories"`) | `InvalidImageUrlResponse`, `EmbeddingRequiredResponse`, `ErrorResponse` |
| `/albums/scores` | `CategoryScoreRequest` | `CategoryScoreResponse` | `InvalidImageUrlResponse`, `ErrorResponse` |
| `/albums/people` | `ImageListRequest` | `PeopleClusterResponse` | `InvalidImageUrlResponse`, `EmbeddingRequiredResponse`, `ErrorResponse` |

---

# 4. 서비스 구조에서의 역할 및 연동 관계

### 아키텍처 요약

```
(Client)
   │
   ▼
[FastAPI Endpoint] ──> [Controller] ──> [Service Logic]
                                      │
                                      ├─> Embedding
                                      ├─> Duplicate Detection
                                      ├─> Quality Assessment
                                      ├─> Category Classification
                                      ├─> Highlight Scoring
                                      └─> People Clustering

                      ↕               ↕
               [core/cache]    [core/image_loader]

```

- **공통 데이터 흐름**:
    1. 사용자로부터 이미지 URL 리스트 수신
    2. 서비스에 해당하는 `controller`로 전달
    3. 임베딩 → 캐싱 → 후속 연산 등 수행
    4. 각 서비스는 `services/` 내 모듈 호출
    5. `services/` 내 모듈은 필요시 `core/`, `utils/` 내 모듈 호출
    6. 결과는 `controller`를 통해 응답 JSON으로 변환
- 공통 에러 응답
    
    
    | Status | message | data 예시 |
    | --- | --- | --- |
    | 400 | "invalid_request" | null |
    | 422 | "invalid_image_url" | `{ "images": ["invalid_url1", "url2"] }` |
    | 428 | "embedding_required" | `{ "missing": ["url1", "url2", ...] }` |
    | 500 | "internal_server_error" | null |

---