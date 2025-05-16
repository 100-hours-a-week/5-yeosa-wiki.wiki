<h3>(Test) GCS + Presigned URL vs Multipart</h3>
<h2>이미지 업로드 성능 비교 – Multipart vs Presigned URL + GCS</h2>
<h3>개요</h3>
<p>기존 Spring Boot의 Multipart 업로드 방식과</p>
<p>Presigned URL + GCS 방식의 성능 차이를 k6 부하 테스트로 비교한 결과입니다.</p>
<hr>
<h3>테스트 조건</h3>
<ul>
<li>도구: k6</li>
<li>사용자 수: 200</li>
<li>테스트 시간: 10분</li>
<li>공통 조건: 동일한 sleep(1) 및 stages 설정 사용</li>
</ul>
<hr>
<ul>
<li>사용자 수 : 30</li>
<li>테스트 시간 : 10분</li>
<li>사진 수 : 30 - 50장</li>
<li>공통 조건: 동일한 sleep(1) 및 stages 설정 사용</li>
</ul>
<hr>
<h3>평균 응답 시간 비교</h3>

Metric | Multipart 방식 | Presigned + GCS | 개선율
-- | -- | -- | --
http_req_blocked | 821µs | 546µs | 33.5% 감소
http_req_connecting | 814µs | 373µs | 54.2% 감소
http_req_duration | 2000ms | 381ms | 81% 감소


<p>같은 부하 조건에서도 <strong>약 7배 많은 요청 처리 - script가 같아도 응답 시간이 길어지면 요청 수의 차이가 생김</strong></p>
<hr>
<h3>report 그래프 비교</h3>
<ul>
<li>
<p>Multipart    vs    Presigned+GCS</p>
<img width="1501" alt="1" src="https://github.com/user-attachments/assets/65d220dd-82fd-4b3c-8419-5745e9669f8a" />
<img width="1505" alt="2" src="https://github.com/user-attachments/assets/80cad535-4e21-45d1-903d-ba3a784feb61" />
<img width="1508" alt="3" src="https://github.com/user-attachments/assets/a8bbbf5e-0257-4571-9c76-c7b61f4b6bec" />
<img width="1507" alt="4" src="https://github.com/user-attachments/assets/e69a556d-a0ac-41f5-8dbe-795d62ec4228" />

---

### Metric 설명

- `http_req_blocked`: 요청 대기 시간
- `http_req_connecting`: TCP 연결 시간
- `http_req_duration`: 전체 응답 시간 (사용자 체감 속도)
- `http_reqs`: 총 요청 수

---

### 결론

- Presigned 방식을 활용하여 요청을 백엔드를 거치지 않게 하였기 때문에 효율
- 응답 시간 **81% 감소**
- 처리 요청 수 **7배 증가**
- 서버 부하 분산 + 확장성 확보
- 서버를 추가하는 형식이 아닌 GCS를 활용하여

---

<h3>(Test) 유저벌 S3 용량 제한</h3>
<h2>Presigned URL 방식 + 컨트롤 서버 로직 적용</h2>
<h2>1. 전체 개요</h2>
<h3>목표</h3>
<ul>
<li>모든 유저의 사진은 <strong>하나의 S3 버킷</strong>에 저장</li>
<li>각 유저의 파일은 <code>userId/파일명</code> 형태의 <strong>prefix</strong>로 구분</li>
<li>유저마다 저장 용량 제한 (예: 10MB)</li>
<li>파일 업로드는 <strong>presigned URL</strong>을 통해 직접 S3에 수행</li>
<li>서버가 presigned URL을 발급할 때 유저의 현재 사용량을 체</li>
</ul>
<h2>2. 아키텍처 구조</h2>
<pre><code class="language-bash">[Client]
   │
   │ (1) 업로드 요청 (/upload-url)
   ▼
[Backend Server] ────→ [Database]
   │                       ▲
   │                       │ (사용량 저장/조회)
   ▼
(2) Presigned URL 발급
   ▼
[Client] ─────(3) PUT Object────→ [S3 Bucket]
                                   │
                                   └── Prefix: user123/file.jpg

</code></pre>
<h2>3. AWS 리소스 설계</h2>
<h3>✅ S3 버킷</h3>
<ul>
<li>이름 예시: <code>your-app-user-files</code></li>
<li>퍼블릭 액세스 차단 설정 유지</li>
<li>버킷 정책은 별도 구성하지 않아도 됨 (서버에서 presigned URL로 통제)</li>
</ul>
<h3>✅ IAM 정책 (서버용)</h3>
<p>서버가 presigned URL을 발급하려면 다음 권한 필요:</p>
<pre><code class="language-bash">{
  &quot;Version&quot;: &quot;2012-10-17&quot;,
  &quot;Statement&quot;: [
    {
      &quot;Effect&quot;: &quot;Allow&quot;,
      &quot;Action&quot;: [
        &quot;s3:PutObject&quot;,
        &quot;s3:GetObject&quot;,
        &quot;s3:DeleteObject&quot;,
        &quot;s3:ListBucket&quot;,
        &quot;s3:HeadObject&quot;
      ],
      &quot;Resource&quot;: [
        &quot;arn:aws:s3:::your-app-user-files&quot;,
        &quot;arn:aws:s3:::your-app-user-files/*&quot;
      ]
    }
  ]
}
</code></pre>
<h2>4. 유저별 저장 용량 관리 방식</h2>
<h3>추천 방식: 서버가 DB를 통해 용량 관리</h3>
<ul>
<li>각 유저의 파일 업로드 시 서버가 <code>fileSize</code>를 받아 저장</li>
<li>삭제 시에도 해당 크기만큼 차감</li>
<li>S3 자체로는 실시간 용량 제한이 불가하므로 DB로 보완</li>
</ul>
<h3>DB 테이블 예시 (MySQL 기준)</h3>
<pre><code class="language-sql">CREATE TABLE user_files (
  id INT PRIMARY KEY AUTO_INCREMENT,
  user_id VARCHAR(255),
  s3_key VARCHAR(512),
  file_size BIGINT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE user_storage (
  user_id VARCHAR(255) PRIMARY KEY,
  total_size BIGINT
);
</code></pre>
<h2>5. 백엔드 구현 예시 (Node.js/Express)</h2>
<h3>1) 의존성 설치</h3>
<pre><code class="language-bash">bash
복사편집
npm install aws-sdk express uuid
</code></pre>
<h3>2) presigned URL 발급 서버 코드</h3>
<pre><code class="language-jsx">const AWS = require('aws-sdk');
const express = require('express');
const { v4: uuidv4 } = require('uuid');

const s3 = new AWS.S3({ region: 'ap-northeast-2' });
const app = express();
const MAX_SIZE_MB = 10;

const getUserUsedSize = async (userId) =&gt; {
  // DB에서 사용량 조회 (예시)
  // SELECT total_size FROM user_storage WHERE user_id = ?
  return 6 * 1024 * 1024; // 예: 6MB 사용 중
};

const updateUserUsedSize = async (userId, size, key) =&gt; {
  // INSERT INTO user_files, UPDATE user_storage SET total_size += size
};

app.get('/upload-url', async (req, res) =&gt; {
  const userId = req.query.userId;
  const fileSize = parseInt(req.query.fileSize);
  const fileType = req.query.fileType;

  const usedSize = await getUserUsedSize(userId);
  if (usedSize + fileSize &gt; MAX_SIZE_MB * 1024 * 1024) {
    return res.status(403).json({ error: '용량 초과' });
  }

  const fileKey = `${userId}/${uuidv4()}.jpg`;

  const url = s3.getSignedUrl('putObject', {
    Bucket: 'your-app-user-files',
    Key: fileKey,
    ContentType: fileType,
    Expires: 60
  });

  await updateUserUsedSize(userId, fileSize, fileKey);

  return res.json({ url, fileKey });
});

app.listen(3000, () =&gt; console.log('Server on 3000'));

</code></pre>
<hr>
<h2>6. 클라이언트 예시 (JavaScript)</h2>
<pre><code class="language-jsx">async function uploadFile(file, userId) {
  const res = await fetch(`/upload-url?userId=${userId}&amp;fileSize=${file.size}&amp;fileType=${file.type}`);
  const { url, fileKey } = await res.json();

  await fetch(url, {
    method: 'PUT',
    headers: { 'Content-Type': file.type },
    body: file
  });

  console.log(&quot;파일 업로드 완료:&quot;, fileKey);
}
</code></pre>
<hr>
<h2>7. 파일 삭제 시 처리</h2>
<h3>서버에서 삭제 API 예시</h3>
<pre><code class="language-jsx">app.delete('/file', async (req, res) =&gt; {
  const { userId, fileKey } = req.body;

  await s3.deleteObject({
    Bucket: 'your-app-user-files',
    Key: fileKey
  }).promise();

  // DB에서 삭제하고 사용량 차감
  // DELETE FROM user_files WHERE key = ? AND user_id = ?
  // UPDATE user_storage SET total_size -= file_size
});
</code></pre>
<h2>8. 보안 고려 사항</h2>

항목 | 설명
-- | --
presigned URL 만료시간 제한 | 보통 1분~5분 권장
유저 ID 검증 필수 | 서버단에서 userId 검증해야 함
Content-Type 검증 | 유저가 업로드 가능한 파일 제한
파일명 무작위화 | UUID로 생성하여 충돌 방지
직접 삭제 방지 | 클라이언트가 직접 삭제 못 하게 presigned URL은 PUT만 허용


<!-- notionvc: 0b1dab8b-2663-4bed-827c-af3fea7e2511 -->