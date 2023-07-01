<details>
<summary>고객 관리</summary>
</details>

<details>
<summary>결제 관리</summary>
</details>

<details>
<summary>샵 관리</summary>


| 기능   | method     | uri     |
| ------- | ------- | ------- |
| [회원가입](#회원가입) | POST | /api/shop/signup |
| 로그인 | POST | /api/shop/signin |
| 아이디 중복 체크 | GET | /api/shop/signup/checkid |
| 샵 정보 조회 | GET | /api/shop/info |
| 샵 정보 수정 | POST | /api/shop/modify |
| 직원 등록 | POST | /api/shop/employee |
| 직원 리스트 조회 | GET | /api/shop/employee/retrieve |
| 직원 상세 정보 조회 | GET | /api/shop/employee/detail |
| 직원 수정 | POST | /api/shop/employee/modify |
| 직원 삭제   | GET | /api/shop/employee/delete   |

</br>
</br>

| 기능   | method     | uri     | request header     |  request body   | response header   |  response body    | 
| ------- | ------- | ------- | ----------- | ------------ | ------------- | ------------ |
| 회원가입 | POST | /api/shop/signup | x | ㅁ | ㅁ | ㅁ
| 로그인 | POST| /api/shop/signin | ㅁ  | `{` <br/> `    "shopLoginId" : "salon05",` <br/> `    "shopPassword" : "aaaa1112"` <br/> `}`  | ㅁ | ㅁ
| 아이디 중복 체크 | GET | /api/shop/signup/checkid | ㅁ  | ㅁ  | ㅁ | ㅁ
| 샵 정보 조회 | GET | /api/shop/info | ㅁ  | ㅁ  | ㅁ | ㅁ
| 샵 정보 수정 | POST | /api/shop/modify | ㅁ  | ㅁ  | ㅁ | ㅁ
| 직원 등록 | POST | /api/shop/employee | ㅁ  | ㅁ  | ㅁ | ㅁ
| 직원 리스트 조회 | GET | /api/shop/employee/retrieve | ㅁ  | ㅁ  | ㅁ | ㅁ
| 직원 상세 정보 조회 | GET | /api/shop/employee/detail | ㅁ  | ㅁ  | ㅁ | ㅁ
| 직원 수정 | POST | /api/shop/employee/modify | ㅁ  | ㅁ  | ㅁ | ㅁ
| 직원 삭제   | GET | /api/shop/employee/delete   | ㅁ | ㅁ | ㅁ   | ㅁ


</br>
</br>

## 회원가입

```
Post - http://localhost:8080/api/shop/signup
{
    "shop_login_id" : "salon12",
    "shop_password" : "qwer1234!",
    "shop_name" : "뷰티살롱",
    "shop_phone" : "01011112222",
    "shop_ceo" : "홍길동",
    "shop_ceo_phone" : "01033334444"
}
```


## 로그인
```
Post - http://localhost:8080/api/shop/signin
{
    "shop_login_id" : "salon12",
    "shop_password" : "qwer1234!"
}
```

## 로그인 아이디 중복 검사
```
get - http://localhost:8080/api/shop/checkid?shop_login_id=로그인 아이디
ex) http://localhost:8080/api/shop/checkid?shop_login_id=salon11
```

return
```
사용 가능한 로그인 아이디입니다.
```

## 샵 정보 조회
```
GET - http://localhost:8080/api/shop/info + Bearer 토큰
```

return
```
{
    "shop_login_id": "salon13",
    "shop_name": "살롱",
    "shop_phone": "01023121323",
    "shop_ceo": "홍길동",
    "shop_ceo_phone": "01023131312",
    "point_accumulation_rate": 0.0,
    "point_accumulation_condition": ""
}
```
</details>

<details>
<summary>예약 관리</summary>
</details>
