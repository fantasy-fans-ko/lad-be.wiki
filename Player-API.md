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
    <td>선수 단건 조회</td>
    <td>GET</td>
    <td>/api/players?id</td>
    <td>Authorization : Bearer {Token}</td>
    <td></td>
    <td>id (Long)</td>
  </tr>
  <tr>
    <td colspan="6">

```json
{
  "code": "OK001",
  "message": "OK",
  "timestamp": "2021-11-28T18:45:49",
  "data": {
    "id": 1,
    "name": "N. Jokic",
    "position": "F,C",
    "threePct": 0.386,
    "ftPct": 0.742,
    "fgPct": 0.593,
    "points": 339,
    "rebounds": 180,
    "assists": 82,
    "steals": 17,
    "blocks": 12,
    "turnOvers": 44,
    "tripleDoubles": 2,
    "teamName": "DEN",
    "status": "HEALTHY",
    "imageUrl": "http://localhost:8080/player/N_Jokic.png",
    "rankPre": 1,
    "rankCurrent": 1
  }
}
```

</td>
  </tr>


  <tr>
    <td>선수 리스트 조회</td>
    <td>GET</td>
    <td>/api/players/all</td>
    <td>Authorization : Bearer {Token}</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="6">

```json
{
  "code": "OK001",
  "message": "OK",
  "timestamp": "2021-11-28T18:52:06",
  "data": [
    {
      "id": 1,
      "name": "N. Jokic",
      "position": "F,C",
      "threePct": 0.386,
      "ftPct": 0.742,
      "fgPct": 0.593,
      "points": 339,
      "rebounds": 180,
      "assists": 82,
      "steals": 17,
      "blocks": 12,
      "turnOvers": 44,
      "tripleDoubles": 2,
      "teamName": "DEN",
      "status": "HEALTHY",
      "imageUrl": "http://localhost:8080/player/N_Jokic.png",
      "rankPre": 1,
      "rankCurrent": 1
    },
    {
      "id": 2,
      "name": "S. Curry",
      "position": "G",
      "threePct": 0.406,
      "ftPct": 0.958,
      "fgPct": 0.454,
      "points": 402,
      "rebounds": 88,
      "assists": 92,
      "steals": 24,
      "blocks": 10,
      "turnOvers": 45,
      "tripleDoubles": 1,
      "teamName": "GSW",
      "status": "HEALTHY",
      "imageUrl": "http://localhost:8080/player/S_Curry_GSW.png",
      "rankPre": 2,
      "rankCurrent": 2
    },
    {
      "id": 3,
      "name": "K. Durant",
      "position": "F",
      "threePct": 0.417,
      "ftPct": 0.84,
      "fgPct": 0.567,
      "points": 434,
      "rebounds": 122,
      "assists": 75,
      "steals": 8,
      "blocks": 8,
      "turnOvers": 47,
      "tripleDoubles": 1,
      "teamName": "BKN",
      "status": "HEALTHY",
      "imageUrl": "http://localhost:8080/player/K_Durant.png",
      "rankPre": 5,
      "rankCurrent": 3
    }
  ]
}
```

</td>
</tr>


<tr>
    <td>선수 페이징 조회</td>
    <td>GET</td>
    <td>/api/players/all</td>
    <td>Authorization : Bearer {Token}</td>
    <td>"pageable" : {
"page" (default = 1)
"size": (default = 25)
"sort": ("정렬 필드" : "ASC/DESC") 
}</td>
    <td></td>
  </tr>
  <tr>
    <td colspan="6">

Request
---

```json
{
  "pageable": {
    "page": 1,
    "size": 2,
    "sort": {
      "id": "DESC",
      "ftPct": "DESC",
      "fgPct": "ASC"
    }
  }
}
```

Response
---

```json
{
  "code": "OK001",
  "message": "OK",
  "timestamp": "2021-11-28T18:58:19",
  "data": {
    "page": 1,
    "content": [
      {
        "id": 600,
        "name": "K. Williams",
        "position": "F",
        "threePct": 0.323,
        "ftPct": 0.667,
        "fgPct": 0.413,
        "points": 88,
        "rebounds": 47,
        "assists": 18,
        "steals": 8,
        "blocks": 3,
        "turnOvers": 13,
        "tripleDoubles": 0,
        "teamName": "OKC",
        "status": "HEALTHY",
        "imageUrl": "http://localhost:8080/player/K_Williams.png",
        "rankPre": 307,
        "rankCurrent": 250
      },
      {
        "id": 599,
        "name": "C. Metu",
        "position": "F",
        "threePct": 0.375,
        "ftPct": 0.833,
        "fgPct": 0.447,
        "points": 48,
        "rebounds": 27,
        "assists": 4,
        "steals": 4,
        "blocks": 2,
        "turnOvers": 6,
        "tripleDoubles": 0,
        "teamName": "SAC",
        "status": "HEALTHY",
        "imageUrl": "http://localhost:8080/player/C_Metu.png",
        "rankPre": 370,
        "rankCurrent": 249
      }
    ],
    "size": 2,
    "numberOfElement": 2,
    "totalElements": 600,
    "totalPages": 300
  }
}
```

</td>
</tr>


</table>
