<samp>
API 우선 설계
</samp>

<hr />

```
IPC 선택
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
