# EndPoint

## 개요
> [!NOTE]
> 해당 페이지는 이 프로젝트에서 작성된 EndPoint를 기록하였습니다.

## Infra
> [!NOTE]
> Infra를 위한 Endpoint입니다
<table>
    <thead>
        <tr>
            <th>RequestMapping</th>
            <th>Method</th>
            <th>Mapping</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td></td>
            <td><code>GET</code></td>
            <td><code>/health</code></td>
            <td>LB<small>(Load Balancer)</small>에서 서버가 현재 살아있다는 신호를 주기 위한 전용 Endpoint</td>
        </tr>
    </tbody>
</table>


## Auth
> [!NOTE]
> 인증 및 인가, 회원정보와 관련된 EndPoint 입니다

<table>
    <thead>
        <tr>
            <th>RequestMapping</th>
            <th>Method</th>
            <th>Mapping</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=5><code>/auth</code></td>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code>POST</code></td>
            <td><code>/register</code></td>
            <td>사용자 회원가입</td>
        </tr>
        <tr>
            <td><code>POST</code></td>
            <td><code>/login</code></td>
            <td>로그인</td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=5><code>/mypage</code></td>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
    </tbody>
</table>

### 사용자 회원가입
#### Request Example
```shell
curl --location 'http://localhost:8080/auth/register' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email" : "test@test.com",
    "nickName" : "적셔", 
    "password" : "11111111",
    "role" : "USER"
}'
```

#### Response
```shell
{
    "createAt": "2023-10-17 08:55:42",
    "updateAt": "2023-10-17 08:55:42",
    "id": 3,
    "email": "test@test.com",
    "password": "$2a$10$dGUjr0mYEzEl55j8J0eJdeGHtPtIYENiQj04hVrscU37bySJl4Bla",
    "nickName": "적셔",
    "thumbnail": null,
    "role": "USER",
    "oauthInfo": null,
    "status": null,
    "loginType": "DEFAULT"
}
```

### 로그인
#### Request Example
```shell
curl --location 'http://localhost:8080/auth/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email" : "admin@test.com",
    "password" : "11111111"
}'
```

#### Response Example
```json
{
    "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNjk3NTMzMjc2LCJleHAiOjE2OTc1NjkyNzYsImlzcyI6Imhvb2traWxsZXIiLCJ0eXBlIjoiQUNDRVNTX1RPS0VOIiwicm9sZSI6IkFETUlOIn0.ys5w2OBBcScP-yWnHn9-_RDgHlvCuQU5Apkp9gK9J0YfZG2Ckueg4B-4Q5xOQTu3-hjOVtQSHgtCw-54-CU5Rg"
}
```

## Article
> [!NOTE]
> 게시물과 연관된 Endpoint리스트 입니다.

<table>
    <thead>
        <tr>
            <th>RequestMapping</th>
            <th>Method</th>
            <th>Mapping</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=5><code>/article</code></td>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3><code>/reply</code></td>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=3><code>좋아요 넣을 예정</code></td>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
    </tbody>
</table>

## Notice
> [!NOTE]
> 공지사항기능의 EndPoint 입니다.

<table>
    <thead>
        <tr>
            <th>RequestMapping</th>
            <th>Method</th>
            <th>Mapping</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=5><code>/notice</code></td>
            <td><code>GET</code></td>
            <td><code>/</code></td>
            <td>공지사항 게시물 리스트 조회</td>
        </tr>
        <tr>
            <td><code>GET</code></td>
            <td><code>/{noticeArticleId}</code></td>
            <td>공지사항 게시물 상세조회</td>
        </tr>
        <tr>
            <td><code>POST</code></td>
            <td><code>/</code></td>
            <td>공지사항 추가</td>
        </tr>
        <tr>
            <td><code>PUT</code></td>
            <td><code>/</code></td>
            <td>공지사항 게시물 수정</td>
        </tr>
        <tr>
            <td><code>DELETE</code></td>
            <td><code>/{noticeArticleId}</code></td>
            <td>공지사항 게시물 삭제</td>
        </tr>
    </tbody>
</table>

### 공지사항 게시물 리스트 조회
#### Request Example
```shell
curl --location 'http://localhost:8080/notice?page=0&articleLimit=5' \
--header 'language: KO'
```

#### Response Example
```json
[
    {
        "createAt": null,
        "updateAt": null,
        "id": 50,
        "language": "KO",
        "status": "PUBLIC",
        "createdUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "updatedUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "content": null,
        "title": "title50"
    },
    {
        "createAt": null,
        "updateAt": null,
        "id": 49,
        "language": "KO",
        "status": "PUBLIC",
        "createdUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "updatedUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "content": null,
        "title": "title49"
    },
    {
        "createAt": null,
        "updateAt": null,
        "id": 48,
        "language": "KO",
        "status": "PUBLIC",
        "createdUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "updatedUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "content": null,
        "title": "title48"
    },
    {
        "createAt": null,
        "updateAt": null,
        "id": 47,
        "language": "KO",
        "status": "PUBLIC",
        "createdUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "updatedUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "content": null,
        "title": "title47"
    },
    {
        "createAt": null,
        "updateAt": null,
        "id": 46,
        "language": "KO",
        "status": "PUBLIC",
        "createdUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "updatedUser": {
            "createAt": "2023-10-17 08:03:36",
            "updateAt": "2023-10-17 08:03:36",
            "id": 1,
            "email": "admin@test.com",
            "password": "11111111",
            "nickName": "관리자",
            "thumbnail": null,
            "role": "ADMIN",
            "oauthInfo": null,
            "status": null,
            "loginType": null
        },
        "content": null,
        "title": "title46"
    }
]
```

### 공지사항 게시물 상세조회(단건조회)
#### Request Example

```shell
curl --location 'http://localhost:8080/notice/1' \
--header 'language: KO'
```


#### Response Example
```json
{
    "createAt": "2023-09-20 01:00:00",
    "updateAt": "2023-09-21 01:00:00",
    "id": 1,
    "language": "KO",
    "status": "PUBLIC",
    "createdUser": {
        "createAt": "2023-10-17 08:03:36",
        "updateAt": "2023-10-17 08:03:36",
        "id": 1,
        "email": "admin@test.com",
        "password": "11111111",
        "nickName": "관리자",
        "thumbnail": null,
        "role": "ADMIN",
        "oauthInfo": null,
        "status": null,
        "loginType": null
    },
    "updatedUser": {
        "createAt": "2023-10-17 08:03:36",
        "updateAt": "2023-10-17 08:03:36",
        "id": 1,
        "email": "admin@test.com",
        "password": "11111111",
        "nickName": "관리자",
        "thumbnail": null,
        "role": "ADMIN",
        "oauthInfo": null,
        "status": null,
        "loginType": null
    },
    "content": "content1",
    "title": "title1"
}
```

### 공지사항 추가

> [!WARNING] 
> 해당 기능은 관리자 사용자의 JWT토큰이 필수입니다.

#### Request Example
```shell
curl --location 'http://localhost:8080/notice' \
--header 'Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNjk3NTMzMjc2LCJleHAiOjE2OTc1NjkyNzYsImlzcyI6Imhvb2traWxsZXIiLCJ0eXBlIjoiQUNDRVNTX1RPS0VOIiwicm9sZSI6IkFETUlOIn0.ys5w2OBBcScP-yWnHn9-_RDgHlvCuQU5Apkp9gK9J0YfZG2Ckueg4B-4Q5xOQTu3-hjOVtQSHgtCw-54-CU5Rg' \
--header 'Content-Type: application/json' \
--data '{
    "language" : "KO",
    "title" : "응애응애",
    "content" : "<div>응애응애응애 너무 일이 많아요</div>"
}'
```

#### Response Example
```json
```

### 공지사항 수정

> [!WARNING] 
> 해당 기능은 관리자 사용자의 JWT토큰이 필수입니다.

#### Request Example
```shell
curl --location --request PUT 'http://localhost:8080/notice' \
--header 'Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNjk3NTMzMjc2LCJleHAiOjE2OTc1NjkyNzYsImlzcyI6Imhvb2traWxsZXIiLCJ0eXBlIjoiQUNDRVNTX1RPS0VOIiwicm9sZSI6IkFETUlOIn0.ys5w2OBBcScP-yWnHn9-_RDgHlvCuQU5Apkp9gK9J0YfZG2Ckueg4B-4Q5xOQTu3-hjOVtQSHgtCw-54-CU5Rg' \
--header 'Content-Type: application/json' \
--data '{
    "noticeArticleId" : 51,
    "language" : "KO",
    "orgTitle" : "응애응애",
    "newTitle" : "일이 너무 많다고요 ㅠㅠ",
    "orgContent" : "<div>응애응애응애 너무 일이 많아요</div>",
    "newContent" : "<div>제발 엘라스틱서치 쓸수 있게 해주세요</div>"
}'
```

#### Response Example
```json

```

### 공지사항 삭제
> [!WARNING] 
> 해당 기능은 관리자 사용자의 JWT토큰이 필수입니다.

#### Request Example
```shell
curl --location --request DELETE 'http://localhost:8080/notice/50' \
--header 'Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiIxIiwiaWF0IjoxNjk3NTMzMjc2LCJleHAiOjE2OTc1NjkyNzYsImlzcyI6Imhvb2traWxsZXIiLCJ0eXBlIjoiQUNDRVNTX1RPS0VOIiwicm9sZSI6IkFETUlOIn0.ys5w2OBBcScP-yWnHn9-_RDgHlvCuQU5Apkp9gK9J0YfZG2Ckueg4B-4Q5xOQTu3-hjOVtQSHgtCw-54-CU5Rg'
```

#### Response Example
```json
```

## Admin
> [!NOTE]
> 관리자 기능의 EndPoint 입니다.

<table>
    <thead>
        <tr>
            <th>RequestMapping</th>
            <th>Method</th>
            <th>Mapping</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=5><code>/admin</code></td>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
        <tr>
            <td><code></code></td>
            <td><code></code></td>
            <td></td>
        </tr>
    </tbody>
</table>


