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


