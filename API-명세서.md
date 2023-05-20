<details>
<summary>고객 관리</summary>
</details>

<details>
<summary>결제 관리</summary>
</details>

<details>
<summary>샵 관리</summary>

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
