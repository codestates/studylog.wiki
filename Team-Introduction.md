# 채희찬 - 팀장

백엔드
* Stack: Node.js, JavaScript, Express, Mysql, Nodemon, AWS(S3, EC2, RDS)
* Contributions:
  * 로그 아웃 API 작성
  * 회원 가입/수정시 인증메일 API
  * 회원정보수정 API
  * 회원탈퇴 API
  * todo 목록보여주기 API
  * todo 생성, 수정, 삭제 API
  * 공부기록 그래프 그릴 데이터 API

# 이승재

백엔드
* Stack: Node.js, JavaScript, Express, Mysql, Nodemon, AWS(S3, EC2, RDS)
* Contributions:
  <details>
    <summary>accesstoken만료시 token 재생성</summary>
      <div markdown="1">
      * Google Oauth나 자체 로그인시 생성한 Access token이 만료되었을때 Refresh token을 확인하여 Access token을 재생성
      <div>
      <div markdown="2">
      * 만약 Refresh token도 만료되었다면, 로그아웃 메세지를 클라이언트에 보냄
      <div>
    <summary>Google Oauth token 생성 기능</summary>
      <div markdown="1">
    * 서버는 클라이언트에서 주어진 인증코드를 Google server로 POST 요청 보냄
    * 서버는 Google server에서 Access token과 Refresh token을 응답으로 받음
    * 서버는 응답으로 받은 token을 클라이이언트로 보냄
      <div>
  </details>
  * 로그인 API 작성
    * 데이터베이스에 등록된 유저 찾기 기능
    * Access token과 Refresh token 생성 기능
  * 회원 가입 API 작성
    * 인증 메일을 통해 데이터베이스에 저장된 인증 내역과 회원가입 페이지에 작성한 유저의 정보를 비교하여 가입
  * 아이디 중복체크 API 작성
    * 데이터베이스에 동일한 아이디를 가진 유저를 찾아보고 없으면 아이디 허용 메세지 응답
  * 아이디 찾기 API 작성
    * 아이디 찾기 페이지에 작성한 이메일과 데이터베이스에 등록된 이메일을 가진 유저를 찾아보고 존재한다면 유저의 아이디를 응답
  * 비밀번호 찾기 API 작성
    * 비밀번호 찾기 페이지에 작성한 아이디와 인증코드를 데이터베이스에 등록된 아이디와 인증코드를 찾아보고 존재한다면 유저의 비밀번호를 응답
  * 비밀번호 찾기 인증메일 API 작성
    * 비밀번호 찾기 페이지에 작성한 이메일로 인증코드를 보내고 데이터베이스에 인증코드를 생성 
  * 공부방 목록 - 페이지네이션 API 작성
    * 데이터베이스에 저장된 공부방의 정보를 클라이언트로 응답
    * 페이지네이션으로 구현하기에 클라이언트에서 요청한 방의 갯수와 보여질 페이지 번호에 따라 공부방의 정보를 응답

# 조희동

프론트엔드
* Stack: Node.js, JavaScript, Nodemon, Redux, HTML, CSS, React
* Contributions:
  * 회원탈퇴 기능
  * 로그아웃 기능
  * 아이디 찾기 기능
  * 인증번호를 받을 수 있는 이메일 인증을 통한 비밀번호 찾기 기능
  * 네비바 구현
  * 공부방 만들기 구현
  * 공부방 목록 구현
  * 페이지네이션 기능 구현


# 최윤석

프론트엔드
* Stack: Node.js, JavaScript, Nodemon, Redux, HTML, CSS, React
* Contributions:
  * 회원가입 
  * 로그인 
  * 마이 페이지 
  * To do list , 칸반 보드
  * Drag & Drop
  * 화상 채팅방 
  * 화상 채팅방 내부 채팅기능 


