# Authentication
회원 인증과 관련된 REST API

## 로그인 요청
* URL: `PUT: /login`

* 입력 필드 설명
    + username: string, not null. 로그인할 사용자의 아이디
    + password: string, not null. 로그인할 사용자의 비밀번호

* 출력 필드 설명
    + 성공: status 200, "로그인에 성공하였습니다."
    + 기타: 서버 내 session 변수에 회원 정보 추가(로그인 처리)

* 에러 발생시
    + id 및 password 불일치: status 500, "ID 또는 비밀번호가 틀립니다."

## 로그아웃 요청
* URL: `PUT: /logout`

* 입력 필드 설명
    + 없음

* 출력 필드 설명
    + 성공: status 200, "로그아웃 하였습니다."
    + 기타: 서버 내 session 변수 초기화(로그아웃 처리)

***
# User
회원정보 조회, 수정 및 삭제와 관련된 API

## 회원정보 조회
* URL: `GET: /user/:id`

* 입력 필드 설명
    + id: int, not null. user를 식별하는 primary key

* 출력 필드 설명
    + 성공: status 200
    + id: int, user를 식별하는 primary key
    + username: string, 해당하는 유저의 아이디
    + nickname: string, 해당하는 유저의 닉네임
    + address: string, 해당하는 유저의 주소
    + interest: string,해당하는 유저의 관심 품목
    + score:  double, 해당하는 유저의 신뢰도 점수

* 에러 발생시
    + 존재하지 않는 key: status 500, "존재하지 않는 사용자입니다."

# Post
글 작성 및 수정, 삭제와 관련된 API

# ARModel
AR 기능을 위한 모델 정보 조회를 위한 API