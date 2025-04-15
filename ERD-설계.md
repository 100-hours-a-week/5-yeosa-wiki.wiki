# 온기 서비스 ERD

---

## User(유저)

| 필드명        | 타입         | 제약조건        | 설명 |
|---------------|--------------|------------------|------|
| id            | bigint       | PK, NOT NULL     | 온기 서비스 유저 아이디 |
| provider      | varchar(50)  | NOT NULL         | OAuth 제공자 이름 (kakao 등) |
| provider_id   | varchar(20)  | NOT NULL         | OAuth 제공자의 고유 유저 ID |
| nickname      | varchar(30)  | NOT NULL         | 사용자 닉네임 (최대 30자) |
| profile_image | varchar(512) | NOT NULL, 기본값: `/default_img` | 기본 프로필 이미지(카톡 프로필이미지가 없을 경우) |
|email|varchar(320)|NOT NULL|OAuth를 통해 제공받는 이메일|
|created_at|timestamp|NOT NULL||
|updated_at|timestamp|NOT NULL||
|status|enum|NOT NULL, 기본값: `ACTIVE`|회원이 탈퇴하면 `RESIGNED`, 기본값은 `ACTIVE`의 enum class|

* 현재 서비스는 kakao OAuth만 구현하지만 향후 다른 OAuth를 적용할 것을 고려(google, github 등)하여  provider 관련 정보를 같은 테이블에 저장

---

## UserAlbum(유저-앨범 관계)

| 필드명     | 타입   | 제약조건        | 설명 |
|------------|--------|------------------|------|
| id         | bigint | PK, NOT NULL     | 유저-앨범 관계 ID |
| user_id    | bigint | FK → User.id     | 유저 ID |
| album_id   | bigint | FK → Album.id    | 앨범 ID |
| role       | enum   | NOT NULL         | 앨범 권한 (OWNER, NORMAL) |

> 앨범 생성자는 OWNER, 초대받은 사용자는 NORMAL 권한을 가집니다.

---

## Album(앨범)

| 필드명      | 타입        | 제약조건    | 설명 |
|-------------|-------------|--------------|------|
| id          | bigint      | PK, NOT NULL | 앨범 ID |
| album_name  | varchar(120)| NOT NULL     | 앨범 이름 |
| created_at  | timestamp   | NOT NULL     | 생성일 |
| deleted_at  | timestamp   | NULL         | 삭제일 |
| is_deleted  | bool        | NULL         | 삭제 여부 |

---

## Picture

| 필드명        | 타입         | 제약조건         | 설명 |
|---------------|--------------|------------------|------|
| id            | bigint       | PK, NOT NULL     | 사진 ID |
| album_id      | bigint       | FK → Album.id    | 앨범 ID |
| image_url     | varchar(512) | NOT NULL         | S3 이미지 저장 URL |
| tag           | varchar(8)   | NULL             | AI 이미지 태그 |
| is_duplicated | bool         | 기본값: false    | 중복 사진 여부 |
| is_shaky      | bool         | 기본값: false    | 흔들린 사진 여부 |
| quality_score | float        | NULL             | 사진 퀄리티 점수 |
| created_at    | datetime     | NOT NULL         | 사진 생성일 |
| latitude      | double       | NULL             | 위도 |
| longitude     | double       | NULL             | 경도 |

---

## Feed(피드)

| 필드명     | 타입       | 제약조건        | 설명 |
|------------|------------|------------------|------|
| id         | bigint     | PK, NOT NULL     | 피드 ID |
| user_id    | bigint     | FK → User.id     | 작성 유저 ID |
| content    | text       | NOT NULL         | 피드 내용 |
| created_at | timestamp  | NOT NULL         | 작성일 |
| updated_at | timestamp  | NOT NULL         | 수정일 |

---

## FeedPicture(피드-사진 관계)

| 필드명     | 타입   | 제약조건              | 설명 |
|------------|--------|------------------------|------|
| id         | bigint | PK, NOT NULL           | 피드-사진 ID |
| picture_id | bigint | FK → Picture.id        | 사진 ID |
| feed_id    | bigint | FK → Feed.id           | 피드 ID |