# Request Header

### 로그인 이후 공통

```json
{
"Authorization" : "Bearer [accesstoken]",
"Content-Type": "application/json"
}
```


# TODO

### TODO 작성

```js
POST /todo
```
- Request
```json
{
    "done": "false",
    "title":"API명세서 작성하기"
}
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "todo 작성이 완료되었습니다.",
    "data": {
        "regDate": "2023-12-13T10:00:31.251911",
        "modDate": "2023-12-13T10:00:31.251911",
        "id": 13,
        "title": "API 명세서작성하기",
        "done": false,
        "privacy": null,
        "day": 2023-12-13
     }
}
```
```json
FAIL {
    "timestamp": "2023-12-13T10:02:18.129+00:00",
    "status": 500,
    "error": "Fail"
}
```

### TODO 전체 조회

```js
GET /todo
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "todo 조회가 완료되었습니다.",
    "data": [{
        "regDate": "2023-12-13T10:00:31.251911",
        "modDate": "2023-12-13T10:00:31.251911",
        "id": 13,
        "title": "API 명세서작성하기",
        "done": false,
        "privacy": null,
        "day": 2023-12-13
     },
     {
        "regDate": "2023-12-13T10:00:31.251911",
        "modDate": "2023-12-13T10:00:31.251911",
        "id": 12,
        "title": "테스트",
        "done": false,
        "privacy": null,
        "day": 2023-12-13
     }
    ...
   ]
}
```
```json
FAIL {
    "timestamp": "2023-12-13T10:02:18.129+00:00",
    "status": 500,
    "error": "Fail"
}
```

### TODO 날짜 별 조회

```js
GET /todo/{2023-12-13}
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "todo 조회가 완료되었습니다.",
    "data": [{
        "regDate": "2023-12-13T10:00:31.251911",
        "modDate": "2023-12-13T10:00:31.251911",
        "id": 13,
        "title": "API 명세서작성하기",
        "done": false,
        "privacy": null,
        "day": 2023-12-13
     },
     {
        "regDate": "2023-12-13T10:00:31.251911",
        "modDate": "2023-12-13T10:00:31.251911",
        "id": 12,
        "title": "테스트",
        "done": false,
        "privacy": null,
        "day": 2023-12-13
     }
    ...
   ]
}
```
```json
FAIL {
    "timestamp": "2023-12-13T10:02:18.129+00:00",
    "status": 500,
    "error": "Fail"
}
```

### TODO 수정

```js
PUT /todo/{id}
```
- Request
```json
{
    "id": "13",
    "done": "false",
    "title":"수정하기"
}
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "todo 수정이 완료되었습니다.",
    "data": {
        "regDate": "2023-12-13T10:00:31.251911",
        "modDate": "2023-12-14T10:00:31.251911",
        "id": 13,
        "title": "수정하기",
        "done": false,
        "privacy": null,
        "day": 2023-12-13
     }
}
```
```json
FAIL {
    "timestamp": "2023-12-13T10:02:18.129+00:00",
    "status": 500,
    "error": "Fail"
}
```

### TODO 삭제

```js
DELETE /todo/{id}
```
- Request
```json
{
    "id": "13"
}
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "todo 삭제가 완료되었습니다.",
    "data": {
        "id": 13
     }
}
```
```json
FAIL {
    "timestamp": "2023-12-13T10:02:18.129+00:00",
    "status": 500,
    "error": "Fail"
}
```

# 반려일지

### 반려일지 작성

```js
POST /petdiary
```
- Request
```json
{
    "water" : "1L",
    "poop" : "대변 2번",
    "snack" : "개껌 1개",
    "food" : "200g 2번",
    "walk" : "1시간",
    "diary": "오늘 너무 귀엽다다",
    "day" : "2023-10-14"
}
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "펫 다이어리 등록에 성공했습니다.",
    "data": 4
}
```
```json
FAIL {
    "statusCode": 409,
    "message": "이미 해당 날짜의 펫 다이어리가 존재합니다.",
    "data": null
}
```

### 반려일지 전체 조회

```js
GET /petdiary
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "펫 다이어리 조회에 성공했습니다.",
    "data": [
        {
            "diaryId": 1,
            "water": "1L",
            "poop": "대변 2번",
            "snack": "개껌 1개",
            "food": "200g 2번",
            "walk": "1시간",
            "diary": "오늘 너무 귀엽다다",
            "day": "2023-10-14",
            "regdate": "2023-11-01T14:38:36.055964"
        },
        {
            "diaryId": 4,
            "water": "1L",
            "poop": "대변 2번",
            "snack": "개껌 1개",
            "food": "200g 2번",
            "walk": "1시간",
            "diary": "오늘 너무 귀엽다다",
            "day": "2023-12-10",
            "regdate": "2023-12-13T11:50:01.986457"
        }
    ]
}
```
```json
FAIL {
    "timestamp": "2023-12-13T10:02:18.129+00:00",
    "status": 500,
    "error": "Fail"
}
```

### 반려일지 날짜 별 조회

```js
GET /petdiary/{day}
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "펫 다이어리 조회에 성공했습니다.",
    "data":
        {
            "diaryId": 1,
            "water": "1L",
            "poop": "대변 2번",
            "snack": "개껌 1개",
            "food": "200g 2번",
            "walk": "1시간",
            "diary": "오늘 너무 귀엽다다",
            "day": "2023-10-14",
            "regdate": "2023-11-01T14:38:36.055964",
            "moddate": null
        }
}
```
```json
FAIL {
    "timestamp": "2023-12-13T10:02:18.129+00:00",
    "status": 500,
    "error": "Fail"
}
```

### 반려일지 수정

```js
PUT /petdiary/{petdiaryid}
```
- Request
```json
{
    "water" : "1L",
    "poop" : "대변 2번",
    "snack" : "개껌 1개",
    "food" : "200g 2번",
    "walk" : "1시간",
    "diary": "오늘 너무 귀엽다",
    "day" : "2023-10-14"
}
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "펫 다이어리 수정에 성공했습니다.",
    "data": 4
}
```
```json
FAIL {
    "timestamp": "2023-12-13T10:02:18.129+00:00",
    "status": 500,
    "error": "Fail"
}
```

### 반려일지 삭제

```js
DELETE /petdiary/{petdiaryid}
```
- Response
```json
SUCCESS {
    "statusCode": 200,
    "message": "펫 다이어리 삭제가 완료되었습니다.",
    "data": {
        "id": 13
     }
}
```
```json
FAIL {
    "timestamp": "2023-12-13T10:02:18.129+00:00",
    "status": 500,
    "error": "Fail"
}
```
- Request Header (로그인 이후 공통)

```java
{
"Authorization" : "Bearer [accesstoken]",
"Content-Type": "application/json"
}
```

# 회원 (/member)

## 가입

```js
POST /signup
```

- Request

```json
{
"email" : "test@naver.com",
"password" : "[비밀번호]",
"memberName" : "홍길동",
"nickname" : "닉네임",
"phoneNumber" : "01012345678",
"address" : "[주소]",
"bcode" : "[법정동코드]"
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "회원가입이 성공했습니다.", "data" : [멤버 아이디]}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 이메일 중복체크

```js
GET /checkEmail?email=[입력한 이메일]
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "사용 가능한 이메일입니다.", "data" : "[입력한 이메일]"}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 닉네임 중복체크

```js
GET /checkNick?nickname=[입력한 닉네임]
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "사용 가능한 닉네임입니다.", "data" : "[입력한 닉네임]"}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

```json
CONFLICT { "statusCode" : 409, "message" : "이미 존재하는 닉네임입니다.", "data" : null}
```

## 로그인

```js
POST /login
```

- Request

```json
{
"email" : "test@naver.com",
"password" : "[비밀번호]"
}
```

- Response

```java
SUCCESS { "statusCode" : 200, "message" : "로그인에 성공했습니다.", 
	  "data" : {
		    "grantType" : "Bearer",
		    "accessToken" : " ",
		    "refreshToken" : " ",
		    "refreshTokenExpirationTime" : 604800000,
		    }
	}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 토큰 재발급

```js
POST /reissue
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "Token 정보가 갱신되었습니다.", "data" : "[accessToken]" }
```

```json
FAIL { "statusCode" : 5002, "message" : "Refresh token has expired", "data" : null }
```

## 로그아웃

```js
POST /logout
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "로그아웃 성공했습니다.", "data" : "[accessToken]" }
```

```json
FAIL { "statusCode" : 400, "message" : "잘못된 요청입니다.", "data" : null }
```

## 비밀번호 변경

```js
PATCH /editpw
```

- Request

```json
{
"nowPW" : "[현재 비밀번호]",
"updatePW" : "[바꿀 비밀번호]"
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "비밀번호 변경에 성공했습니다.", "data" : [멤버 아이디] }
```

```json
FAIL { "statusCode" : 500, "message" : "비밀번호가 올바르지 않습니다", "data" : null }
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 닉네임 변경

```js
PATCH /editnick
```

- Request

```json
{
"nickname" : "[변경할 닉네임]",
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "닉네임 변경에 성공했습니다.", "data" : [멤버 아이디] }
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 탈퇴

```js
DELETE /remove
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "회원 탈퇴에 성공했습니다.", "data" : [멤버 아이디] }
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 개인정보 조회

```js
GET /myInfo
```

- Response

```java
SUCCESS { "statusCode" : 200, "message" : "멤버 정보 반환에 성공했습니다.",
	  "data" : {
		    "email" : "test@naver.com",
		    "password" : "[비밀번호]",
		    "memberName" : "홍길동",
	            "nickname" : "닉네임",
		    "phoneNumber" : "01012345678",
		    "address" : "[주소]",
		    "bcode" : "[법정동코드]"					
                   }
        }
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 개인정보 수정

```js
PATCH /updateInfo
```

- Request

```json
{
"memberName" : "홍길동",
"phoneNumber" : "01012345678",
"address" : "[주소]",
"bcode" : "[법정동코드]"
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "회원 정보 수정에 성공했습니다.", "data" : [멤버 아이디]}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

# 펫(/pet)

## 등록

```js
POST /petform
```

- Request

```json
{
"petname" : "흰둥이",
"age" : 3,
"petUrl" : "[펫 이미지 업로드한 s3 주소]",
"firstmet" : "2023-08-11",
"type" : "진돗개",
"weight" : 3
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "펫 등록에 성공했습니다.", "data" : [펫 id]}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 펫정보 조회

```js
GET /petinfo
```

- Response

```java
SUCCESS { "statusCode" : 200, "message" : "펫 정보 조회에 성공했습니다.",
	  "data" : {
		    "petId" : 1,
		    "petname" : "흰둥이",
		    "age" : 3,
		    "petUrl" : "[펫 이미지 업로드한 s3 주소]",
		    "firstmet" : "2023-08-11",
		    "type" : "진돗개",
		    "weight" : 3
		   }
        }
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 펫정보 수정

```js
PUT /edit/{petId}
```

- Request

```json
{
"petname" : "흰둥이",
"age" : 3,
"petUrl" : "[펫 이미지 업로드한 s3 주소]",
"firstmet" : "2023-08-11",
"type" : "진돗개",
"weight" : 3
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "펫 수정에 성공했습니다.", "data" : [펫 id]}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 펫 삭제

```js
DELETE /remove/{petId}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "펫 삭제에 성공했습니다.", "data" : [펫 id]}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

# 게시판
## 게시물 작성

```jsx
POST /api/board/create
```

- Request

```json
{
	title: "제목",
  content: "내용",
  category: "카테고리",
  image: "이미지 s3 경로" // 선택
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "게시물 작성이 완료되었습니다.", boardId }
```

```json
FAIL { 
"statusCode" : 500, "message" : "서버에 오류가 발생했습니다." }
```

## 게시물 수정

```jsx
PUT /api/edit/{boardId}
```

- Request

```json
{
	title: "수정될 제목",
  content: "수정될 내용",
  category: "수정될 카테고리",
  image: "수정될 이미지의 s3 경로" // 선택
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "게시물이 수정되었습니다.", boardId }
```

```json
FAIL { "statusCode" : 500, "message" : "서버에 오류가 발생했습니다." }

FORBIDDEN { "statusCode" : 403, "message" : "게시물 수정 권한이 없습니다." }
```

## 게시물 리스트 조회 (depth 1. 주소 기반)

// 법정동 주소인 bcode를 기반으로, 접속하는 회원의 bcode와 일치하는 bcode 정보를 가진 모든 게시물을 조회 (DESC)

```jsx
GET /api/board/list
```

- Response

```json
SUCCESS {
    "statusCode": 200,
    "message": null,
    "data": [
        {
            "boardId": 3,
            "title": "제목",
            "content": "내용",
            "category": "카테고리",
            "image": "이미지 s3 경로",
            "writerNickname": "작성자 닉네임",
            "regdate": "2023-12-13T11:37:19.054839",
            "moddate": "2023-12-13T11:37:19.054839",
            "clickCnt": 1,
            "bcode": "4113510800"
        },
        {
            "boardId": 2,
            "title": "제목",
            "content": "내용",
            "category": "카테고리",
            "image": "이미지 s3 경로",
            "writerNickname": "작성자 닉네임",
            "regdate": "2023-12-13T11:28:22.10792",
            "moddate": "2023-12-13T11:36:30.081199",
            "clickCnt": 1,
            "bcode": "4113510800"
        },
        {
            "boardId": 1,
                        "title": "제목",
            "content": "내용",
            "category": "카테고리",
            "image": "이미지 s3 경로",
            "writerNickname": "작성자 닉네임",
            "regdate": "2023-11-19T04:45:10.859067",
            "moddate": "2023-11-19T04:45:10.859067",
            "clickCnt": 4,
            "bcode": "4113510800"
        }
    ]
}
```

```json
FAIL { "statusCode": 200 : 500, "message" : "예기치 못한 에러가 발생했습니다." }
NO_CONTENT { "statusCode": 200 : 204, "message" : "게시물이 없습니다." }
```

## 게시물 리스트 조회 (depth 2. 카테고리 기반)

주소별 게시물 리스트 조회한 결과를, 카테고리별로 조회. 여기선 페이징을 쓴다.

```jsx
GET /api/board/page?page={pageNumber}&category={category}
```

- Response

```json
SUCCESS {
    "statusCode": 200,
    "message": null,
    "data": {
        "content": [
                    {
            "boardId": 2,
            "title": "제목",
            "content": "내용",
            "category": "카테고리",
            "image": "이미지 s3 경로",
            "writerNickname": "작성자 닉네임",
            "regdate": "2023-12-13T11:28:22.10792",
            "moddate": "2023-12-13T11:36:30.081199",
            "clickCnt": 1,
            "bcode": "4113510800"
        },
        {
            "boardId": 1,
                        "title": "제목",
            "content": "내용",
            "category": "카테고리",
            "image": "이미지 s3 경로",
            "writerNickname": "작성자 닉네임",
            "regdate": "2023-11-19T04:45:10.859067",
            "moddate": "2023-11-19T04:45:10.859067",
            "clickCnt": 4,
            "bcode": "4113510800"
        }
    ]
        ],
        "pageable": {
            "sort": {
                "empty": true,
                "sorted": false,
                "unsorted": true
            },
            "offset": 0,
            "pageSize": 5,
            "pageNumber": 0,
            "paged": true,
            "unpaged": false
        },
        "totalPages": 1,
        "totalElements": 2,
        "last": true,
        "number": 0,
        "sort": {
            "empty": true,
            "sorted": false,
            "unsorted": true
        },
        "size": 5,
        "numberOfElements": 2,
        "first": true,
        "empty": false
    }
}
```

```json
FAIL { "statusCode": 200 : 500, "message" : "서버에 오류가 발생했습니다." }
NO_CONTENT { "statusCode": 200 : 204, "message" : "게시물이 없습니다." }
```

## 게시물 검색 - 제목으로 검색

파라미터로 페이지 번호, 카테고리, 검색 키워드, 검색 구분 플래그(검색 키워드와 동일) 을 받는다.

```jsx
GET /api/board/page?page={pageNumber}&category={category}&keyword={search_keyword}&search={search_keyword}
```

- Response

```json

SUCCESS {
    "statusCode": 200,
    "message": null,
    "data": {
        "content": [
            {
                "boardId": 39,
                "title": "제목",
                "content": "내용",
                "category": "walk-with",
                "image": "",
                "writerNickname": "만도",
                "regdate": "2023-12-13T11:37:19.054839",
                "moddate": "2023-12-13T14:35:37.873177",
                "clickCnt": 1,
                "bcode": "4113510800"
            },
            {
                "boardId": 38,
                "title": "제목",
                "content": "123",
                "category": "show-off",
                "image": "https://petgoorm-upload-images.s3.amazonaws.com/pet-profile/202312132028_3yjzfplnp.png",
                "writerNickname": "만도",
                "regdate": "2023-12-13T11:28:22.10792",
                "moddate": "2023-12-13T11:36:30.081199",
                "clickCnt": 1,
                "bcode": "4113510800"
            }
        ],
        "pageable": {
            "sort": {
                "empty": true,
                "sorted": false,
                "unsorted": true
            },
            "offset": 0,
            "pageSize": 5,
            "pageNumber": 0,
            "paged": true,
            "unpaged": false
        },
        "totalPages": 1,
        "totalElements": 2,
        "last": true,
        "number": 0,
        "sort": {
            "empty": true,
            "sorted": false,
            "unsorted": true
        },
        "size": 5,
        "numberOfElements": 2,
        "first": true,
        "empty": false
    }
}
```

```json
FAIL { "statusCode": 200 : 500, "message" : "서버에 오류가 발생했습니다." }
NO_CONTENT { "statusCode": 200 : 204, "message" : "게시물이 없습니다." }
```

## 게시물 검색 - 제목 + 내용으로 검색

파라미터로 페이지 번호, 카테고리, 검색 키워드, 검색 구분 플래그(plus)를 받는다.

```jsx
GET /api/board/page?page={pageNumber}&category={category}&keyword={search_keyword}&search=plus
```

- Response

```json

//푸바오로 검색했을 시 
SUCCESS {
    "statusCode": 200,
    "message": null,
    "data": {
        "content": [
            {
                "boardId": 35,
                "title": "오늘 저녁 8시 화랑 공원 산책하실 분!",
                "content": "눈을 좋아하는 푸바오와 산책할 친구들을 구해요~!",
                "category": "walk-with",
                "image": "https://petgoorm-upload-images.s3.amazonaws.com/pet-profile/202311191341_pksskj6o1.jpeg",
                "writerNickname": "만도",
                "regdate": "2023-11-19T04:41:39.948354",
                "moddate": "2023-12-13T11:16:48.476832",
                "clickCnt": 2,
                "bcode": "4113510800"
            }
        ],
        "pageable": {
            "sort": {
                "empty": true,
                "sorted": false,
                "unsorted": true
            },
            "offset": 0,
            "pageSize": 5,
            "pageNumber": 0,
            "paged": true,
            "unpaged": false
        },
        "totalPages": 1,
        "totalElements": 1,
        "last": true,
        "number": 0,
        "sort": {
            "empty": true,
            "sorted": false,
            "unsorted": true
        },
        "size": 5,
        "numberOfElements": 1,
        "first": true,
        "empty": false
    }
}
```

```json
FAIL { "statusCode": 200 : 500, "message" : "서버에 오류가 발생했습니다." }
NO_CONTENT { "statusCode": 200 : 204, "message" : "게시물이 없습니다." }
```

## 게시물 상세

```jsx
GET /api/board/{boardId}
```

- Response

```json
SUCCESS{
    "statusCode": 200,
    "message": null,
    "data": {
        "boardId": 38,
        "title": "제목",
        "content": "123",
        "category": "show-off",
        "image": "https://petgoorm-upload-images.s3.amazonaws.com/pet-profile/202312132028_3yjzfplnp.png",
        "writerNickname": "만도",
        "regdate": "2023-12-13T11:28:22.10792",
        "moddate": "2023-12-13T11:36:30.081199",
        "clickCnt": 1,
        "bcode": "4113510800"
    }
}
```

```json
FAIL { "statusCode": 200, "message" : "서버에 오류가 발생했습니다." }
NO_CONTENT { "statusCode": 200 : 204, "message" : "게시물이 없습니다." }
```

## 게시물 삭제

```jsx
DELETE /board/study/{board_seq}
```

- Response

```
SUCCESS {
    "statusCode": 200,
    "message": "게시물이 삭제되었습니다.",
}
```

```
FAIL { "code" : 500, "message" : "Fail" }

FORBIDDEN {
    "statusCode": 403,
    "message": "게시물 삭제 권한이 없습니다.",
}
```

## 최신 5개 게시물 조회

```jsx
GET /api/board/recently
```

- Response


# 댓글(/reply)

## 등록

```js
POST /create
```

- Request

```java
{
"content" : "댓글입니다.",
"boardId" : [게시판 글 id],
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "댓글 등록에 성공했습니다.", "data" : [댓글 id]}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 수정

```js
PUT /update/{rId}
```

- Request

```java
{
"content" : "수정한 댓글입니다.",
"boardId" : [게시판 글 id],
}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "댓글 수정에 성공했습니다.", "data" : [댓글 id] }
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 삭제

```js
DELETE /remove/{petId}
```

- Response

```json
SUCCESS { "statusCode" : 200, "message" : "댓글 삭제에 성공했습니다.", "data" : [댓글 id] }
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```

## 댓글 목록 조회

```js
GET /list/{boardId}
```

- Response

```java
SUCCESS { "statusCode" : 200, "message" : "댓글 조회에 성공했습니다.", 
	  "data":[
		 {
		   "content" : "댓글1",
		   "regdate" : "2023-10-17T02:02:40.748636",
		   "moddate" : "2023-10-18T03:52:56.83777",
		   "writerNickname" : "[작성자 닉네임]",
		   "mine" : true,
		   "rid" : 86
		  },
		  {
		   "content" : "댓글2",
		   "regdate" : "2023-10-18T03:01:09.75094",
		   "moddate" : "2023-10-18T03:01:09.75094",
		   "writerNickname" : "[작성자 닉네임]",
		   "mine" : true,
		   "rid" : 88
		  }
		  ]
	}
```

```json
NOT FOUND { "statusCode" : 2001, "message" : "Post not found", "data" : null}
```

```json
FAIL { "statusCode" : 500, "message" : "예기치 못한 에러가 발생했습니다.", "data" : null}
```



