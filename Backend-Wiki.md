# 온기 Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](https://github.com/100-hours-a-week/5-yeosa-ongi-be)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 04/28 ~ 04/29| 카카오 OAuth 소셜 로그인 구현 |
| 04/30 ~ 05/2| 사진 앨범에 등록 기능 구현 |
| 05/03 ~ 05/07| 마이페이지 상세활동 대시보드 구현 |
| 05/07 ~ 05/12| 최종테스트 및 MVP 배포 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드
> 예시 <br>
1. EditorConfig 설정

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 
end_of_line | lf | 
indent_style | space | 
insert_final_newline | true | 
trim_trailing_whitespace | true | 
max_line_length | 120 | 

### 2. CheckStyle 설정
> 예시 <br>

항목 | 규칙
-- | --
클래스명 | 
변수명 및 메서드명 | 
상수명 | 
패키지명 | 
탭 사용 | 
줄 바꿈 | 
최대 라인 길이 | 
제어문 블록 {} | 
연산자 배치 | 
import 순서 | 
주석 스타일 | 

### 3. 커밋 메시지 컨벤션
> [깃 커밋 컨벤션](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/Git-Convention)

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> [ERD 설계 페이지](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/ERD-%EC%84%A4%EA%B3%84)

<br />

## API
[API 명세서](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/API-%EB%AA%85%EC%84%B8%EC%84%9C)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |