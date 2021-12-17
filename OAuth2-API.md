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
    <td>카카오 로그인 및 회원가입</td>
    <td>GET</td>
    <td>/oauth2/authorization/kakao</td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="6">

Response
---

```json
{
  "code": "OK001",
  "message": "OK",
  "timestamp": 1639729692,
  "data": {
    "accessToken" : "Token Inform"
    "kakaoEmail" : "test@test.com"
    "kakaoImagePath" : "http://k.kakaocdn.net/dn/dpk9l1/btqmGhA2lKL/test/img_110x110.jpg"
    "kakaoName" : "test"
  }
}
```

</td>
</tr>

</table>