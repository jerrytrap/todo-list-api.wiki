# Path
` GET : api/v1/todos`
# Request

## Header

| Header        | Value                     | Description  |
|---------------|---------------------------|--------------|
| Authorization | accessToken={accessToken} | Access Token |

## Query Parameters

| Key    | Type                  | Description                                  |
|--------|-----------------------|----------------------------------------------|
| page   | Integer               | 페이지 번호 <br> default: 1                       |
| limit  | Integer               | 페이지당 항목 수 <br> default: 10                   |
| status | String(TodoStatus)    | 할 일 상태 <br> default: null (전체 상태 조회)         |
| sort   | String(TodoSort)      | 정렬 기준 <br> default: CREATED                  |
| order  | String(SortDirection) | 정렬 방향 <br> default: 생성 일시의 경우 내림차순, 제목은 오름차순 |

### TodoStatus
| Value       | 설명     |
|-------------|--------|
| READY       | 대기     |
| IN_PROGRESS | 진행 중   |
| DONE        | 완료     |

### TodoSort
| Value   | 설명    |
|---------|-------|
| CREATED | 생성 일시 |
| TITLE   | 제목    |

### SortDirection
| Value | 설명   |
|-------|------|
| ASC   | 오름차순 |
| DESC  | 내림차순 |

# Response

| Key     | Type                 | Description |
|---------|----------------------|-------------|
| status  | String               | HTTP 상태 코드  |
| message | String               | 응답 메시지      |
| data    | Object(PageResponse) | 응답 데이터      |

### PageResponse
| Key    | Type        | Description |
|--------|-------------|-------------|
| result | Array(Todo) | Todo 목록     |
| page   | Integer     | 현재 페이지 번호   |
| limit  | Integer     | 페이지당 항목 수   |
| total  | Integer     | 전체 페이지 수    |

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
```json
{
    "status": 200,
    "message": "Success",
    "data": {
        "result": [
            {
                "id": 26,
                "status": "IN_PROGRESS",
                "title": "운동하기",
                "description": "저녁 7시 운동장",
                "createdAt": "2026-11-10T13:42:31.545332"
            },
            {
                "id": 15,
                "status": "DONE",
                "title": "장보기",
                "description": "양파, 마늘",
                "createdAt": "2026-10-28T17:47:42.703642"
            },
            {
                "id": 9,
                "status": "READY",
                "title": "코딩하기",
                "description": "Hello World 출력",
                "createdAt": "2026-10-20T07:41:51.151454"
            }
        ],
        "page": 1,
        "limit": 10,
        "total": 3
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
