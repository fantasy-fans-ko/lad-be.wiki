<table>
  <tr>
    <th>Description</th>
    <th>Method</th>
    <th>URI</th>
    <th>Headers</th>
    <th>Body</th>
    <th>Qurey</th>
  </tr>

  <tr>
    <td>에러 응답 표준</td>
    <td>GET</td>
    <td></td>
    <td>Authorization : Bearer {Token}</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="6">

Response
---

```json
{
    "resultCode": "JWT002",
    "httpStatus": "400 BAD_REQUEST",
    "httpMethod": "GET",
    "message": "유효가 만료된 JWT 입니다.",
    "path": "/error",
    "timestamp": 1639730325
}
```

</td>
</tr>

</table>