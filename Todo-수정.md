# Path
` PUT : api/v1/todos/{id}`
# Request

## Header

| Header        | Value                     | Description  |
|---------------|---------------------------|--------------|
| Authorization | accessToken={accessToken} | Access Token |

## Path Parameter

| Key | Type | Description                 |
|-----|------|-----------------------------|
| id  | Long | 수정할 Todo의 식별자 <br> required |

## Body

| Key         | Type               | Description       |
|-------------|--------------------|-------------------|
| status      | String(TodoStatus) | 상태 <br> required  |
| title       | String             | 제목 <br> required  |
| description | String             | 이메일 <br> required |

# Response

## Body

| Key     | Type         | Description |
|---------|--------------|-------------|
| status  | String       | HTTP 상태 코드  |
| message | String       | 응답 메시지      |
| data    | Object(Todo) | 응답 데이터      |

### Todo

| Key         | Type               | Description |
|-------------|--------------------|-------------|
| id          | Long               | 식별자         |
| status      | String(TodoStatus) | 상태          |
| title       | String             | 제목          |
| description | String             | 내용          |
| createdAt   | String             | 생성 일시       |

### TodoStatus

| Value       | 설명     |
|-------------|--------|
| READY       | 대기     |
| IN_PROGRESS | 진행 중   |
| DONE        | 완료     |

# Example

## HTTP 200

성공

```json
{
  "status": 200,
  "message": "Success",
  "data": {
    "id": 26,
    "status": "DONE",
    "title": "운동하기",
    "description": "저녁 7시 운동장",
    "createdAt": "2026-11-10T13:42:31.545332464"
  }
}
```

## HTTP 401

인증 실패

```json
{
  "status": 401,
  "code": "UNAUTHORIZED",
  "message": "Unauthorized"
}
```

Access Token 만료

```json
{
  "status": 401,
  "code": "ACCESS_TOKEN_EXPIRED",
  "message": "Access token expired"
}
```

## HTTP 403

작성자가 아닌 사용자가 요청

```json
{
  "status": 403,
  "code": "FORBIDDEN",
  "message": "Forbidden"
}
```

## HTTP 404

존재하지 않는 사용자

```json
{
  "status": 404,
  "code": "MEMBER_NOT_FOUND",
  "message": "Member not found"
}
```

존재하지 않는 Todo

```json
{
  "status": 404,
  "code": "TODO_NOT_FOUND",
  "message": "Todo not found"
}
```
