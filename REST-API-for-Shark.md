### Authentication
***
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


***

## 로그아웃 요청
* URL: `PUT: /logout`

* 입력 필드 설명
    + 없음

* 출력 필드 설명
    + 성공: status 200, "로그아웃 하였습니다."
    + 기타: 서버 내 session 변수 초기화(로그아웃 처리)

### User

### Post

### Model