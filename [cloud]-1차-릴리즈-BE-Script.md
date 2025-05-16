# 세부 명령어

## JAVA 버전 변경

```bash
sudo update-alternatives --config jav
```

```bash
# 예시 출력 원하는 번호 입력
There are 2 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                            Priority   Status
------------------------------------------------------------
* 0            /usr/lib/jvm/java-11-openjdk-amd64/bin/java      1111      auto mode
  1            /usr/lib/jvm/java-8-openjdk-amd64/bin/java       1081      manual mode
  2            /usr/lib/jvm/java-17-openjdk-amd64/bin/java      1112      manual mode

Press <enter> to keep the current choice[*], or type selection number: 
```
## jdk 21 설치

```bash
sudo apt update && /
sudo apt install openjdk-21-jdk -y
```

## git clone

```bash
cd /opt/app/backend/
git clone https://github.com/JSCODE-COURSE/nginx-backend-springboot.git
```

## build

```bash
sudo ./gradlew clean build -x test
cd build/libs
nohup java -jar nginx-backend-springboot-0.0.1-SNAPSHOT.jar &
```

## 서버 확인

```bash
lsof -i:8080
```

# 최종 스크립트
## 백엔드 설치 및 실행 가이드

`/opt/app/5-yeosa-ongi-be`

## 1. 레포지토리 클론 및 환경 세팅

```bash
# apt 업데이트
sudo apt-get update

# Java 21 설치
sudo apt-get install -y openjdk-21-jdk

# Java 버전 확인
java -version

# MySQL 설치
sudo apt-get update
sudo apt-get install -y mysql-server

# MySQL 보안 설정
sudo mysql_secure_installation

# MySQL 접속
sudo mysql

# 데이터베이스 및 사용자 생성
CREATE DATABASE yeosa_ongi;
CREATE USER 'yeosa_ongi'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON yeosa_ongi.* TO 'yeosa_ongi'@'localhost';
FLUSH PRIVILEGES;

# Redis 설치 및 설정
# Redis 설치
sudo apt-get update
sudo apt-get install -y redis-server

# Redis 서비스 시작
sudo systemctl start redis-server

# Redis 서비스 상태 확인
sudo systemctl status redis-server

# Redis 자동 시작 설정
sudo systemctl enable redis-server

# be repo clone
git clone https://github.com/100-hours-a-week/5-yeosa-ongi-be
cd 5-yeosa-ongi-be

```

## 2. 빌드

`/opt/app/5-yeosa-ongi-be`

```bash
./gradlew clean build -x test
```

## 3. 백엔드 실행 (nohup, 로그 저장)

`/opt/app/5-yeosa-ongi-be/build/libs`

```bash
nohup java -jar 5-yeosa-ongi-be-0.0.1-SNAPSHOT.jar > /opt/app/log/backend.log 2>&1 &

```

## 4. 실행 로그 확인

```bash
tail -f /opt/app/log/backend.log
```

## 5. 프로세스 종료

```bash
lsof -i:8080 # spring boot PID 확인
sudo kill -9 <PID>
```