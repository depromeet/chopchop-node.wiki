## 1-0 개요
다음은 REST API 에서 지원되는 기능입니다. 

| URI | Method | 기능 |
|---|---|---|
| /users | POST | 회원 추가 |
| /users | GET  | 회원 조회 |
| /users/login | POST | 로그인 |
| /users/logout | POST | 로그아웃 |

## 1-1 회원 추가
비회원은 카카오 / 페이스북 / 로컬 회원가입을 한다. 

```
POST /users
```

### Request
```
{
  "tokenid": (string) 카카오, 페이스북 토큰, 
  "name": (string) 이름, 
  ("nickname": (string) 닉네임, )
  "email": (string) 이메일, 
  "password": (string) 비밀번호, 
  "source": (string) 'direct' | 'kakao' | 'facebook'
}
```
### Response
```
200 : OK
{
  "status": "Success", 
  "message": "signed up successfully"
  "values": {
    "user_id": (string) user_id
  }
}
```
```
400 : 필드 값이 맞지 않음
{
  "status": "Failure",
  "message": "",
}
```
```
500 : Internal Server Error
{
  "status": "Error",
  "message": (string)
}
```
