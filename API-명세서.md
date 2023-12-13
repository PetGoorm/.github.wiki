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
- Request
```json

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
- Request
```json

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
- Request
```json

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
- Request
```json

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
- Request
```json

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




