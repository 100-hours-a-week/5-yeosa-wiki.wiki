## 개발 환경 설정

node 22.11.0

npm 10.9.0

### Node.js 및 npm 설치

```bash
# Node.js 저장소 추가
curl -fsSL <https://deb.nodesource.com/setup_20.x> | sudo -E bash -

# Node.js 및 npm 설치
sudo apt-get install -y nodejs

# 버전 확인
node --version
npm --version

```

### 프로젝트 설정

```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm run dev

# 프로덕션 빌드
npm run build

```