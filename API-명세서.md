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
| [로그인](#로그인) | POST | /api/shop/signin |
| [아이디 중복 검사](#아이디-중복-검사) | GET | /api/shop/signup/checkid |
| [샵 정보 조회](#샵-정보-조회) | GET | /api/shop/info |
| [샵 정보 수정](#샵-정보-수정) | POST | /api/shop/modify |
| [직원 등록](#직원-등록) | POST | /api/shop/employee |
| [직원 리스트 조회](#직원-리스트-조회) | GET | /api/shop/employee/retrieve |
| [직원 상세 정보 조회](#직원-상세-정보-조회) | GET | /api/shop/employee/detail |
| [직원 수정](#직원-수정) | POST | /api/shop/employee/modify |
| [직원 삭제](#직원-삭제)   | GET | /api/shop/employee/delete   |
| [메인 스타일 등록](#메인-스타일-등록) | POST | /api/shop/style/main |
| [중간 스타일 등록](#중간-스타일-등록) | POST | /api/shop/style/middle |
| [하위 스타일 등록](#하위-스타일-등록) | POST | /api/shop/style/sub |
| [메인 스타일 조회](#메인-스타일-조회) | GET | /api/shop/style/retrieve/main |
| [중간 스타일 조회](#중간-스타일-조회) | GET | /api/shop/style/retrieve/middle |
| [하위 스타일 조회](#하위-스타일-조회) | GET | /api/shop/style/retrieve/sub |
| [예약 등록](#예약-등록) | POST | /api/reservation/register |

</br> </br> </br>

## 회원가입

```
Post - http://localhost:8080/api/shop/signup
{
    "shopLoginId" : "salon01",
    "shopPassword" : "aaaa1111",
    "shopName" : "살롱",
    "shopPhone" : "01011112222",
    "shopCeo" : "홍길동",
    "shopCeoPhone" : "01033334444"
}
```

shopLoginId : 6-20글자. 글자(a-z), 숫자(0-9), 마침표(.)만 입력 가능 </br>

shopPassword : 8~20글자 </br>

shopName : 최대 50글자 </br>

shopPhone : 최대 20글자 </br>

shopCeo : 최대 20글자 </br>

shopCeoPhone : 최대 20글자

</br>


## 로그인
```
Post - http://localhost:8080/api/shop/signin
{
    "shopLoginId" : "salon01",
    "shopPassword" : "aaaa1111"
}
```

shopLoginId : 6-20글자. 글자(a-z), 숫자(0-9), 마침표(.)만 입력 가능 </br>

shopPassword : 8~20글자 </br> </br>

return
```
200
{
    "shopLoginId": "salon04",
    "accessToken": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJzYWxvbjA0IiwiYXV0aCI6IlJPTEVfVVNFUiIsImlzcyI6IkJlYXV0eSBTYWxvbiIsImlhdCI6MTY4ODU3MzMxMCwiZXhwIjoxNjg4NTczNDkwfQ.J8VSam9nACJiNtGX78HUBA29JNNWiCdPrtXLjfAJloZOxXMCWqVCTNme8rQiai1dzJsQps14egFA2LQAq5crkw"
}
```

</br>

## 아이디 중복 검사
```
Get - http://localhost:8080/api/shop/checkid?shop_login_id=로그인 아이디
ex) http://localhost:8080/api/shop/checkid?shop_login_id=salon11
```

return
```
사용 가능한 로그인 아이디입니다.
```

</br>

## 샵 정보 조회
```
GET - http://localhost:8080/api/shop/info + Bearer 토큰
```

return
```
{
    "shopLoginId": "salon04",
    "shopName": "살롱",
    "shopPhone": "01023121323",
    "shopCeo": "홍길동",
    "shopCeoPhone": "01023131312",
    "pointAccumulationRate": 0.0,
    "pointAccumulationCondition": ""
}
```

</br>

## 샵 정보 수정
```
POST - http://localhost:8080/api/shop/modify + Bearer 토큰
```

</br>

return
```
201
샵 정보 수정에 성공하였습니다.
```

</br>

## 직원 등록

```
Post - http://localhost:8080/api/shop/employee + Bearer 토큰
{
    "employeeWorkStatus" : "w",
    "employeeGender" : "f",
    "employeeName" : "홍길동",
    "employeePhone" : "01023121323",
    "employeeAddress" : "서울특별시 중구",
    "memo" : "메모"
}
```


</br>

## 직원 리스트 조회

```
Get - http://localhost:8080/api/shop/employee/retrieve/list?pagenum=페이지 번호&pagesize=페이지당 직원 수 + Bearer 토큰
ex) http://localhost:8080/api/shop/employee/retrieve/list?pagenum=2&pagesize=3
```

</br>

return
```
200
{
    "employeeList": [
        {
            "employeeId": "d8067294-02df-11ee-a004-0250e547dab4",
            "employeeName": "김길동",
            "employeePhone": "01023121323",
            "employeeWorkStatus": "w"
        },
        {
            "employeeId": "4ca7888f-02e0-11ee-a004-0250e547dab4",
            "employeeName": "홍길동",
            "employeePhone": "01023121323",
            "employeeWorkStatus": "w"
        }
    ],
    "totalPageNum": 1,
    "pageSize": 7
}
```

</br>

## 직원 상세 정보 조회

```
Get - http://localhost:8080/api/shop/employee/retrieve/detail?employeeid=직원id + Bearer 토큰
ex) http://localhost:8080/api/shop/employee/retrieve/detail?employeeid=4ca7888f-02e0-11ee-a004-0250e547dab4
```

</br>

return
```
200
{
    "employeeId": "4ca7888f-02e0-11ee-a004-0250e547dab4",
    "shopId": "c2b58557-fa46-11ed-ada1-0250e547dab4",
    "employeeWorkStatus": "w",
    "employeeGender": "f",
    "employeeName": "홍길동",
    "employeePhone": "01023121323",
    "employeeAddress": "서울특별시 중구",
    "memo": "메모"
}
```

</br>

## 직원 수정
```
Post - http://localhost:8080/api/shop/employee/modify + Bearer 토큰
{
    "employeeId" : "03223c03-fd59-11ed-a004-0250e547dab4",
    "employeeWorkStatus" : "w",
    "employeeGender" : "f",
    "employeeName" : "홍길동",
    "employeePhone" : "01023121323",
    "employeeAddress" : "서울특별시 중구",
    "memo" : "메모"
}
```

</br>

## 직원 삭제
```
Get - http://localhost:8080/api/shop/employee/delete?employeeId=직원id + Bearer 토큰
ex) http://localhost:8080/api/shop/employee/delete?employeeId=4ca7888f-02e0-11ee-a004-0250e547dab4
```
</br>

return
```
201
직원 삭제에 성공하였습니다.
```

</br>

## 메인 스타일 등록
```
Post - http://localhost:8080/api/shop/style/main + Bearer 토큰
{
    "styleName" : "염색"
}
```

## 중간 스타일 등록
```
Post - http://localhost:8080/api/shop/style/middle + Bearer 토큰
{
    "styleName" : "중간 염색",
    "mainStyleId" : "df42b9da-17fc-11ee-bddf-0250e547dab4"
}
```

## 하위 스타일 등록
```
Post - http://localhost:8080/api/shop/style/sub + Bearer 토큰
{
    "styleName" : "하위 염색",
    "middleStyleId" : "01047f6c-1834-11ee-bddf-0250e547dab4"
}
```

## 메인 스타일 조회
```
Get - http://localhost:8080/api/shop/style/retrieve/main + Bearer 토큰
```
</br>

return
```
200
[
    {
        "styleId": "25281315-17f2-11ee-bddf-0250e547dab4",
        "styleName": "파마",
        "styleOrder": 0
    },
    {
        "styleId": "3124d85c-17f2-11ee-bddf-0250e547dab4",
        "styleName": "염색",
        "styleOrder": 1
    },
    {
        "styleId": "ddb4f33c-17f5-11ee-bddf-0250e547dab4",
        "styleName": "커트",
        "styleOrder": 2
    }
]
```

## 중간 스타일 조회
```
Get - http://localhost:8080/api/shop/style/retrieve/middle?mainStyleId=메인스타일id + Bearer 토큰
ex) http://localhost:8080/api/shop/style/retrieve/middle?mainStyleId=df42b9da-17fc-11ee-bddf-0250e547dab4
```
</br>

return
```
200
[
    {
        "styleId": "460e22c5-23c5-11ee-a1f6-0250e547dab4",
        "styleName": "베이직",
        "styleOrder": 1
    },
    {
        "styleId": "4d32bb82-23c5-11ee-a1f6-0250e547dab4",
        "styleName": "볼륨 펌",
        "styleOrder": 2
    }
]
```

## 하위 스타일 조회
```
Get - http://localhost:8080/api/shop/style/retrieve/sub?middleStyleId=중간 스타일id + Bearer 토큰
ex) http://localhost:8080/api/shop/style/retrieve/sub?middleStyleId=01047f6c-1834-11ee-bddf-0250e547dab4
```
</br>

return
```
200
[
    {
        "styleId": "f40daab3-23c6-11ee-a1f6-0250e547dab4",
        "styleName": "파마",
        "styleOrder": 1
    }
]
```

## 예약 등록
```
Post - http://localhost:8080/api/reservation/register + Bearer 토큰
{
    "customerId" : "d188e1f0-1833-11ee-bddf-0250e547dab4",
    "employeeId" : "d188e1f0-1833-11ee-bddf-0250e547dab4",
    "dateTime" : "2023-07-20",
    "reservationStart" : "2022-07-20T11:00:00",
    "reservationEnd" : "2022-07-20T13:00:00",
    "mainStyleId" : "d188e1f0-1833-11ee-bddf-0250e547dab4",
    "middleStyleId" : "d188e1f0-1833-11ee-bddf-0250e547dab4",
    "subStyleId" : "d188e1f0-1833-11ee-bddf-0250e547dab4",
    "price" : 100000,
    "request" : "연보라색으로 염색하고 싶어요"
}
```
</details>

<details>
<summary>예약 관리</summary>
</details>

