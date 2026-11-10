# Path
` DELETE : api/v1/todos/{id}`
# Request

## Header

| Header        | Value                     | Description  |
|---------------|---------------------------|--------------|
| Authorization | accessToken={accessToken} | Access Token |

## Path Parameter

| Key | Type | Description                 |
|-----|------|-----------------------------|
| id  | Long | 수정할 Todo의 식별자 <br> required |

# Response

# Example

## HTTP 204 (성공)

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
