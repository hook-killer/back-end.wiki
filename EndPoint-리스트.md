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


#### Response Body
###### Example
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


