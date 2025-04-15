# 서비스 아키텍쳐 모듈화

```json
app/
├── main.py
├── api/
│   └── v1/
│       ├── endpoints/
│       │   ├── album_router.py         # [앨범 생성 요청] 라우터
│       │   └── style_router.py         # [스타일 변환 요청] 라우터
│       └── controllers/
│           ├── album_controller.py     # 앨범 생성 제어
│           └── style_controller.py     # 스타일 변환 제어
├── services/
│   ├── album/
│   │   ├── preprocess.py               # 사진 전처리
│   │   ├── embedding_service.py        # 이미지 임베딩 추출
│   │   ├── person_clustering.py        # 사람 분류 (군집화)
│   │   ├── duplicate_detection.py      # 중복 사진 판별
│   │   └── tagging_service.py          # 태깅 처리 (ex. beach, food)
│   └── style/
│       ├── gemini_service.py           # 제미나이 호출 (스타일 프롬프트 생성)
│       ├── gpu_server_service.py       # GPU 서버 스타일 변환 요청
├── schemas/
│   ├── album_schema.py                 # Pydantic: 앨범 생성 요청/응답
│   └── style_schema.py                 # Pydantic: 스타일 변환 요청/응답
└──  utils/
    └──  image_converter.py              # base64 <-> PIL 변환 등

```

## 흐름 요약

### 1. 앨범 생성 요청 (`POST /api/v1/album/create`)

- `album_router.py` → `album_controller.py` →
    
    `embedding_service.py` → `clustering_service.py`, `tagging_service.py`
    
    → 결과 병합 후 JSON 응답
    

응답 형태 예시:

```json
{
  "people_clusters": {
    "person1": ["img1.jpg", "img3.jpg"],
    "person2": ["img2.jpg"]
  },
  "duplicates": {
    "duplicate_group_1": ["img4.jpg", "img7.jpg"]
  },
  "tags": {
    "food": ["img1.jpg", "img5.jpg"],
    "beach": ["img2.jpg", "img6.jpg"]
  }
}

```

### 2. 스타일 변환 요청 (`POST /api/v1/style/transform`)

- `style_router.py` → `style_controller.py`
    
    → `gemini_service.py` → `gpu_server_service.py`
    
    → `image_conversion.py`로 base64 ↔ image 처리
    

**흐름 요약:**

1. 이미지 + 스타일명 받기
2. 제미나이로 스타일 프롬프트 생성
3. GPU 서버로 스타일 변환 요청
4. 결과 base64를 이미지로 변환 후 리턴