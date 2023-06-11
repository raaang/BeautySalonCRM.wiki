# 💈 BeautySalonCRM Project Wiki

미용실 회원관리 프로젝트

Backend - Java, Spring, MySQL<br>
Frontend - React, Javascript, Emotion, ContextAPI

## 프론트엔드 실행

1. frontend 브랜치 PULL 받기
2. frontend 폴더로 이동
   ```
   cd beautysalon-frontend
   ```
3. 코드에디터 에서 설치
   ```
   npm install
   ```
4. 실행
   ```
   npm run dev
   ```
5. localhost:3090 에서 구동

### 프론트엔드 페이지별 url

1. `/auth/account`: 샵 로그인
2. `/auth/account/login`: 샵 로그인
3. `/auth/account/signup`: 샵 회원가입
4. `/shop`: 샵 정보
5. `/family`: 패밀리 생성, 가입, 포인트 이동
6. `/moreInfo`: 회원 상세 정보
7. `/reservation`: 예약


## AWS 접속
1. putty 설치
2. session - Host Name : ec2-52-15-221-50.us-east-2.compute.amazonaws.com
3. SSH - Auth - Credentials - Private key file for authentication에 키 파일 지정 후 open
4. login as : ubuntu