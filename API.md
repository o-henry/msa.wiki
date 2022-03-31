<samp>
API 우선 설계
</samp>

<br />
<br />

```
IPC 선택
* IPC 선택전 클라이언트/서비스 간 상호작용 스타일 확인
 - 1:1 = 각 클라이언트 요청을 정확히 한 서비스가 처리
 - 1:M = 각 클라이언트 요청을 여러 서비스가 협동하여 처리
 - 동기/비동기 여부
```

## ORDER

```http
POST /v1/orders/{userid}/games/{gameid}
```

<samp>
Request
</samp>

```js
http://localhost:3333/orders/henry/games/lol
```

<samp>
Response
</samp>

```js
SUCCESS 201 CREATED 
{
  'id': 1,
  'user_id': 'henry',
  'order_status': 'SUCCESS',
}
```
---
