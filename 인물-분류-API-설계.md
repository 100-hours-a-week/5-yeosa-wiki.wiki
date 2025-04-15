# 인물분류

서비스 파트: ai
메소드: POST
URL: ai/cpu/classification
완료 여부: 시작전

# BaseURL

```
ai/cpu/classification
```

---

# Header

```json
// 설명
{
  "Content-Type": "application/json"
}
```

```json
// 예시
{
  "Content-Type": "application/json"
}
```

---

# Body

```json
// 설명
{
	"file_name": zip 파일명,
  "images_zip": zip2base64 인코딩 문자열
}

```

```json
// 예시
{
	"file_name": "pictures.zip",
  "images_zip": "UEsDBBQACAgIAMZ..." // 실제 zip 파일을 base64로 인코딩한 긴 문자열
}
```

---

# Response

- 2xx 응답코드 종류 (참고)
    
    
    | 응답코드 번호 | 이름 | 설명 |
    | --- | --- | --- |
    | 200 | OK | 요청이 성공적으로 처리됨 |
    | 201 | Created | 새로운 리소스가 성공적으로 생성됨 |
    | 202 | Accepted | 요청이 수신되었으며, 이후에 처리할 것임을 나타냄 (아직 처리중) |
    | 203 | Non-Authoritative Information | 요청이 성공적으로 처리되었지만, 반환된 리소스가 다른 출처에서 수집되었음 |
    | 204 | No Content | 요청이 성공적으로 처리되었지만, 반환할 데이터가 없는 경우 |
    | 205 | Reset Content | 요청이 성공적으로 처리됨, 클라이언트의 뷰를 재설정해야 할 때 |
    | 206 | Partial Content | 클라이언트가 리소스의 일부부만을 요처안 경우 |

## `정상 응답`

```json
// 설명
{
  "httpStatusCode": 200,
  "message": "얼굴 분류 성공했습니다.",
  "data": {
    "clusters": [
      {
        "cluster_id": 클러스터 아이디,
        "image_filenames": [파일명, 파일명]
      },
      {
        "cluster_id": 클러스터 아이디,
        "image_filenames": [파일명]
      }
    ],
    "unrecognized": [파일명]
  }
}
```

```json
// 예시
{
  "httpStatusCode": 200,
  "message": "얼굴 분류 성공했습니다.",
  "data": {
    "clusters": [
      {
        "cluster_id": 0,
        "image_filenames": ["img1.jpg", "img4.jpg"]
      },
      {
        "cluster_id": 1,
        "image_filenames": ["img2.jpg"]
      }
    ],
    "unrecognized": ["img5.jpg"]
  }
}
```

## `오류 응답`

오류 상황

- base64 디코딩 실패 (`400 Bad Request`)

```json
// 설명
{
  "httpStatusCode": 400,
  "message": "요청한 images_zip 값이 유효한 base64 문자열이 아닙니다.",
  "data": {
    "invalidField": 문제가 된 필드명,
    "hint": "base64 문자열이 잘렸거나 손상되었을 수 있습니다."
  }
}
```

```json
// 예시
{
  "httpStatusCode": 400,
  "message": "요청한 images_zip 값이 유효한 base64 문자열이 아닙니다.",
  "data": {
    "invalidField": "images_zip",
    "hint": "base64 문자열이 잘렸거나 손상되었을 수 있습니다."
  }
}
```

- 압축 해제 실패 (`400 Bad Request`)

```json
// 설명
{
  "httpStatusCode": 400,
  "message": "압축 해제에 실패했습니다. 올바른 zip 파일이 아닙니다.",
  "data": {
    "filename": zip 파일명,
    "hint": "압축 파일이 손상되었거나 형식이 잘못되었습니다."
  }
}
```

```json
// 예시
{
  "httpStatusCode": 400,
  "message": "압축 해제에 실패했습니다. 올바른 zip 파일이 아닙니다.",
  "data": {
    "filename": "pictures.zip",
    "hint": "압축 파일이 손상되었거나 형식이 잘못되었습니다."
  }
}
```

- 얼굴 인식 실패

```json
//형식
{
  "httpStatusCode": 422,
  "message": "얼굴을 인식할 수 있는 이미지가 없습니다.",
  "data": {
    "unrecognized": [인식 실패 이미지, ...]
  }
}
```

```json
// 예시
{
  "httpStatusCode": 422,
  "message": "얼굴을 인식할 수 있는 이미지가 없습니다.",
  "data": {
    "unrecognized": ["img1.jpg", "img2.jpg", "img3.jpg"]
  }
}
```

- 서버 오류

```json
{
  "httpStatusCode": 500,
  "message": "서버 처리 중 알 수 없는 오류가 발생했습니다.",
  "data": null
}
```