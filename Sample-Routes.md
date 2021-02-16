Listed below are the high priority DS API routes with details on success and error response documents

**Assumptions**

* City codes should be the proper city name (e.g. `New York`) but with these adjustments"
  * replace whitespace with an underscore (`_`)
  * remove characters that are not alphabetic or underscore characters (e.g. remove periods `.`)
* Score values range from `1` (worst score) to `5` (best score).  For example, a crime score of `5` means the best or least reported crime for that city
* Temporarily, please use this URL to generate mock request responses: `https://cityspire.dananderson.dev/...`

***

**GET /cities**

_Fetch a JSON array of officially supported cities.  Currently numbers 100 cities but could increase as we develop the project_

Example: `/cities`

Success Response:

```json
[
  {
    "city": "New York City",
    "city_code": "New_York_City",
    "id": "1",
    "state": "NY"
  },
  {
    "city": "Los Angeles",
    "city_code": "Los_Angeles",
    "id": "2",
    "state": "CA"
  },
  {
    "city": "Chicago",
    "city_code": "Chicago",
    "id": "3",
    "state": "IL"
  },
  {
    "city": "Houston",
    "city_code": "Houston",
    "id": "4",
    "state": "TX"
  },
  ...
]
```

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

Example: `/air_qual_scr/San_Francisco`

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

***

**GET /city_scr/<city_code>**

Query String Parameters

NOTE: all scores should sum up to 10

* crime: number 0-10
* walk:  number 0-10
* air:   number 0-10
* rent:  number 0-10

_Fetch a city's overall quality of life score_

Example: `/city_scr/Seattle?crime=4&rent=3&walk=2&air=1`

Success Response:

```json
{
  "msg": "overall quality of life score",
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




