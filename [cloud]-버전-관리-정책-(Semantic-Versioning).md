<h2><strong>1. 버전 명명 규칙</strong></h2>
<p>모든 릴리즈는 <a href="https://semver.org/">Semantic Versioning 2.0.0</a>을 따릅니다:</p>
<pre><code>MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]
</code></pre>

요소 | 의미 | 예시
-- | -- | --
MAJOR | 호환되지 않는 API 변경 | 1.x.x → 2.0.0
MINOR | 하위 호환 기능 추가 | 1.0.0 → 1.1.0
PATCH | 하위 호환 버그 수정 | 1.0.0 → 1.0.1
PRERELEASE (선택) | -alpha, -rc, -dev 등 | 1.2.0-rc.1
BUILD (선택) | 커밋 해시, CI ID 등 | 1.2.0+abc123


<hr>
<p>📌 <strong>추가 제안</strong></p>
<p>원하시면 <a href="http://version.sh">version.sh</a> 또는 release.yml 자동화 스크립트도 함께 작성해드릴 수 있습니다.</p>
<p>예: main 브랜치 + tag 존재 시 → 자동으로 CHANGELOG 생성 및 릴리즈 업로드 등.</p>
<!-- notionvc: 3f30224b-082a-4f21-b382-6ab985c0ab53 -->## **1. 버전 명명 규칙**

모든 릴리즈는 [[Semantic Versioning 2.0.0](https://semver.org/)](https://semver.org/)을 따릅니다:

```
MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]
```

| **요소** | **의미** | **예시** |
| --- | --- | --- |
| **MAJOR** | 호환되지 않는 API 변경 | 1.x.x → 2.0.0 |
| **MINOR** | 하위 호환 기능 추가 | 1.0.0 → 1.1.0 |
| **PATCH** | 하위 호환 버그 수정 | 1.0.0 → 1.0.1 |
| **PRERELEASE** *(선택)* | -alpha, -rc, -dev 등 | 1.2.0-rc.1 |
| **BUILD** *(선택)* | 커밋 해시, CI ID 등 | 1.2.0+abc123 |

---

## **2. 브랜치 및 태그 전략**

| **브랜치** | **용도** | **태그 규칙** |
| --- | --- | --- |
| main | 운영 반영 | vX.Y.Z, v2.0.0 |
| dev | 기능 통합, QA 테스트 | vX.Y.Z-dev, v1.2.0-dev |
| feature/* | 기능 단위 개발 | 태그 없음 (PR 통해 dev로 병합) |
| hotfix/* | 긴급 패치 | vX.Y.Z-hotfix, 또는 바로 main 반영 |

> Pre-release 용어 예시
> 
- v1.2.0-alpha.1: 실험적 기능, QA 전 초기 테스트
- v1.2.0-rc.1: 운영 직전 테스트 완료 상태(Release Candidate)

---

## **3. 배포 자동화 및 GitHub Actions 연동**

```
[개발]
→ PR → dev 병합
→ 태그: vX.Y.Z-dev
→ CI: Docker 이미지 dev 빌드 → dev 환경 배포

[운영]
→ PR → main 병합
→ GitHub Release 생성 (vX.Y.Z)
→ CI:
    - Docker build/tag/push (:vX.Y.Z)
    - GCR/Artifact Registry 반영
    - Cloud Run, Cloud Build, GCE 자동 배포
```

| **조건** | **작업** |
| --- | --- |
| main + tag 있음 | 배포 트리거 |
| tag: v* | 릴리즈 빌드, 운영 배포 |
| tag: *-dev, *-alpha | 비운영 테스트 배포 |

---

## **4. GitHub Release 작성 규칙**

- 운영 반영 시, **반드시 Release 작성**
- 제목: v1.3.0, v2.0.0-hotfix
- 본문 항목:
    - 🔧 변경 요약
    - ✅ 주요 기능 / 개선사항
    - 🐛 해결된 버그
    - 🔗 관련 이슈, PR 링크

📦 **릴리즈 템플릿 예시**:

```
## 📦 v1.2.0 - 2025-06-28

### ✅ Added
- 사용자 알림 API 추가 (#83)
- 관리 페이지 로그 다운로드 기능

### 🐛 Fixed
- 세션 만료 시 로그아웃 동작 오류 (#90)

### 🔗 Related
- PR #88, #89, #90
```

---

## **5. CHANGELOG 관리 기준**

- CHANGELOG.md는 Git 관리 대상
- 항목은 유형별로 구분: Added, Changed, Fixed, Removed, Deprecated

```
## [1.2.0] - 2025-06-28
### Added
- 알림 API
- 이미지 업로드 제한 정책

### Fixed
- JWT 인증 오류 해결 (#76)

### Changed
- 로그인 API 응답 형식 개선
```

---

## **6. 버전 흐름 예시**

| **시나리오** | **버전** | **예시** |
| --- | --- | --- |
| 로그인 기능 추가 | Minor | v1.1.0 |
| 로그인 오류 수정 | Patch | v1.1.1 |
| 인증 방식 전체 교체 (OAuth2) | Major | v2.0.0 |
| 운영 테스트 배포 | Pre-release | v2.0.0-rc.1 |
| 긴급 장애 복구 | Patch (Hotfix) | v1.1.2 |

---

## **7. 권장 자동화 및 보안 정책**

- main → tag 감지 → **CI/CD 자동 배포**
- git tag = Docker 이미지 태그 (예: v1.3.0)
- :latest 태그는 운영에서 사용하지 않음 ❌ → **명시적 버전만 사용**
- GitHub Actions에서 다음 자동화 연동 권장:
    - 태그 기반 배포
    - Slack/Discord 릴리즈 알림
    - 릴리즈 태그와 이미지 Digest 추적
    - CVE 스캔 포함된 SCA(Security) 단계 추가

---

## **✅ Best Practice 요약**

| **원칙** | **설명** |
| --- | --- |
| 명확한 의미의 버전 부여 | 기능/수정/호환성 변경에 따라 구분 |
| 브랜치 전략 준수 | dev → main 병합 후에만 운영 배포 |
| Release Note 작성 | 모든 운영 버전은 GitHub Release로 문서화 |
| 자동화 연동 | tag → build → 배포까지 자동화 |
| :latest 지양 | 항상 명시적 버전 사용 |

---

📌 **추가 제안**

원하시면 [version.sh](http://version.sh/) 또는 release.yml 자동화 스크립트도 함께 작성해드릴 수 있습니다.

예: main 브랜치 + tag 존재 시 → 자동으로 CHANGELOG 생성 및 릴리즈 업로드 등.