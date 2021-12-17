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
    <td>사용자 단건 조회</td>
    <td>GET</td>
    <td>/api/users?id</td>
    <td>Authorization : Bearer {Token}</td>
    <td></td>
    <td>id (Long)</td>
  </tr>
  <tr>
    <td colspan="6">

Response
----

```json
{
    "code": "OK001",
    "message": "OK",
    "timestamp": "2021-11-28T18:38:00",
    "data": {
        "id": 1,
        "kakaoCode": "FAKE_CODE1",
        "kakaoImagePath": "FAKE_IMG1",
        "kakaoEmail": "FAKE_EMAIL1"
    }

}
```

</td>
  </tr>
  

<tr>
    <td>사용자 리스트 조회</td>
    <td>GET</td>
    <td>/api/users/all</td>
    <td>Authorization : Bearer {Token}</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="6">

Response
----

```json
{
    "code": "OK001",
    "message": "OK",
    "timestamp": "2021-11-28T18:43:21",
    "data": [
        {
            "id": 1,
            "kakaoCode": "FAKE_CODE1",
            "kakaoImagePath": "FAKE_IMG1",
            "kakaoEmail": "FAKE_EMAIL1"
        },
        {
            "id": 2,
            "kakaoCode": "FAKE_CODE2",
            "kakaoImagePath": "FAKE_IMG2",
            "kakaoEmail": "FAKE_EMAIL2"
        },
        {
            "id": 3,
            "kakaoCode": "FAKE_CODE3",
            "kakaoImagePath": "FAKE_IMG3",
            "kakaoEmail": "FAKE_EMAIL3"
        }
    ]
}
```

</td>
    
  </tr>



  
</table>
