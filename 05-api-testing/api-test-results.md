# API Test Results – TheMealDB

**Tool:** Postman | **Date:** 29 November 2026 | **Base URL:** https://www.themealdb.com/api/json/v1/1
**Collection:** [mealplanner-api.postman_collection.json](mealplanner-api.postman_collection.json)

| ID | Endpoint | Type | Check | Result |
|---|---|---|---|---|
| API-01 | search.php?s=Arrabiata | Positive | Status 200, response time < 1000 ms, meals array, name contains "Arrabiata" | Pass |
| API-02 | filter.php?i=chicken_breast | Positive | Status 200, each meal has strMeal and idMeal | Pass |
| API-03 | lookup.php?i=52772 | Positive | One meal with the requested id | Pass |
| API-04 | random.php | Positive | One meal with a name | Pass |
| API-05 | categories.php | Positive | Categories list not empty | Pass |
| API-06 | search.php?s=zzzzxxx | Negative | Unknown meal: status 200, body `{"meals": null}`. No server error, valid JSON | Pass |
| API-07 | search.php?s= | Negative | Empty term: status 200 and a list of 25 meals (not null, not an error). No server error, valid JSON | Pass (observation) |
| API-08 | lookup.php?i=0 | Negative | Invalid id: status 200, body `{"meals": null}`. No server error, valid JSON | Pass |

Collection run: 8 requests, 25 assertions, 0 failed, average response time 94 ms.

![Postman run](../docs/screenshots/postman-run.PNG)

## Observations
- **Inconsistent handling of "no result" cases:** an unknown name or invalid ID returns `"meals": null`, while an empty search term returns a list of meals. A client must handle both `null` and an array.
- **`null` instead of an empty list or 404:** a client that expects an array will fail on `null` unless it checks for it explicitly.
- **Data quality** (from the API-07 response): `strArea` is null for several meals while `strCountry` is filled; the "Firni" meal has a Bing link in `strYoutube`; the "Tamiya" instructions start with "oak the beans" (typo for "soak"); "Migas" lists "1 1/2 L" of olive oil while the instructions say 2 tsp.
- **Relevance for MealPlanner AI:** the API has no dedicated allergen or nutrition fields. Allergens could only be inferred from the ingredient lists, which would be unreliable (e.g. names vary: "Tahini Paste", "Rice wine", "Corn Flour"). A MealPlanner relying on this API alone could not guarantee allergy safety (US-02) or nutrition values (US-05).

## Not covered
Authentication, rate limiting, performance under load, security.