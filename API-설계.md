# 스타일변환

서비스 파트: ai
메소드: POST
URL: /ai/gpu/style
완료 여부: 시작전
토큰 인증여부: 미인증

# BaseURL

```
/ai/gpu/style
```

---

# Body

```json
// 설명
{
	"img_id" : 이미지ID
	"img" : 이미지(base64),
	"prompt" : 프롬프트,
}
```

```json
// 예시
{
	"img_id" : "abc.jpg",
	"img" : "/9j/4AAQSkZJRgABA...",
	"prompt" : "ghibli style, 1girl, 1boy, looking at viewer, smiling, close-up, upper body, black hair, parted bangs, white shirt, soft lighting, expressive eyes, friendly atmosphere, simple background, anime style, studio ghibli style, warm color tones, cinematic framing, casual clothing, clean lineart, detailed face, gentle expressions ((masterpiece)), ((best quality)), ((illustration)), <lora:ghibli_style_offset:1.1>",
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
    "httpStatusCode": 응답 코드
    "message": 응답 메시지
    "data": {
			    "img_id": 이미지ID,
			    "result_img": 이미지(base64)
			}
}

```

```json
// 예시
{
    "httpStatusCode": 200
    "message": "스타일변환에 성공했습니다."
    "data": {
			    "img_id": "abc.jpg",
			    "result_img": "/9j/4AAQSkZJRgABA..."
			}
}

```

## `오류 응답`

오류 응답 스키마 예시

```json
{
  "httpStatusCode": 에러코드,
	  "message": 내용,
  "data": null
}

```

오류 리스트를 적어드립니다.

- 프롬프트가 빈 경우

```json
{
  "httpStatusCode": 400,
  "message": "프롬프트가 비어있습니다.",
  "data": null
}
```

- 이미지값이 잘못된 경우

```json
{
  "httpStatusCode": 422,
  "message": "이미지의 base64값이 잘못되었습니다.",
  "data": null
}
```

- 모델(Stable Diffusion)이 스타일 변환 실패

```json
{
  "httpStatusCode": 500,
  "message": "스타일 변환에 실패했습니다.",
  "data": null
}
```

- 스타일 변환이 너무 오래 걸리는 경우

```json
{
  "httpStatusCode": 504,
  "message": "스타일 변환이 너무 오래 걸립니다.",
  "data": null
}
```