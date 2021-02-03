Listed below are the high priority DS API routes with details on success and error response documents

***

**GET /rent_avg/<city_code>**

_Fetch a city's average monthly rent_

Example: `/rent_avg/New_York`

Success Response:

```json
{
  "msg": "average rent",
  "score": 4,
  "avg_rent": 2100
}
```

Error Response:

```json
{
  "msg": "missing city",
  "score": null,
  "avg_rent": null
}
```
***

**GET /walk_scr/<city_code>**

_Fetch a city's walk score_

Example: `/walk_scr/Chicago`

Success Response:

```json
{
  "msg": "city walk score",
  "score": 4,
  "raw_score": 75
}
```

Error Response:

```json
{
  "msg": "missing city",
  "score": null,
  "raw_score": null
}
```


