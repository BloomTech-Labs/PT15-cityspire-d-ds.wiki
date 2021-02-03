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

***

**GET /crime_scr/<city_code>**

_Fetch a city's crime score_

Example: `/crime_scr/St_Louis`

Success Response:

```json
{
  "msg": "crime score",
  "score": 4,
}
```

Error Response:

```json
{
  "msg": "missing city",
  "score": null,
}
```

***

**GET /air_qual_scr/<city_code>**

_Fetch a city's air quality score_

Example: `/crime_scr/San_Francisco`

Success Response:

```json
{
  "msg": "air quality score",
  "score": 5,
}
```

Error Response:

```json
{
  "msg": "missing city",
  "score": null,
}
```


