# Restful-Booker API Testing (Postman)

API test suite for the [Restful-Booker](https://restful-booker.herokuapp.com) practice API, built with Postman. It covers authentication, full CRUD operations, request chaining, automated assertions, negative tests, and a data-driven run.

**Result of the latest run:** 5 iterations, **110 tests passed, 0 failed**.

## What's in this repository

| File | Description |
|---|---|
| `First Project.postman_collection.json` | The Postman collection with all requests and test scripts |
| `QA.postman_environment.json` | Environment with `baseUrl`, `token`, and `bookingId` (token is intentionally blank) |
| `booking_data.csv` | Five sample bookings, usable as iteration data |

## Requests in the collection

Run order matters, because later requests depend on values saved by earlier ones.

| # | Request | Method | Purpose |
|---|---|---|---|
| 1 | Create Token | POST `/auth` | Authenticates and saves the token to the environment |
| 2 | Post data | POST `/booking` | Creates a booking and saves `bookingId` |
| 3 | Get data by ID | GET `/booking/{{bookingId}}` | Verifies the created booking |
| 4 | Put Req | PUT `/booking/{{bookingId}}` | Full update (token required) |
| 5 | Patch Req | PATCH `/booking/{{bookingId}}` | Partial update (token required) |
| 6 | Get filter data | GET `/booking?firstname=...` | Searches bookings by first name |
| 7 | Delete Req | DELETE `/booking/{{bookingId}}` | Deletes the booking (token required) |
| 8 | Get data by ID after DEL | GET `/booking/{{bookingId}}` | Confirms the booking no longer exists |
| 9 | Put Req without token | PUT `/booking/{{bookingId}}` | Negative test: update without authentication |

## What is tested

**Positive tests**
- Status codes (200 for reads and updates, 201 for delete)
- Response time thresholds
- `bookingid` exists and is a number
- Response fields match the data that was sent
- `Content-Type` is JSON
- PUT and PATCH change the expected fields, and PATCH leaves the other fields unchanged
- Search by first name returns an array that includes the created booking

**Negative tests**
- Update request without a valid token returns 403 Forbidden
- GET after DELETE returns 404 Not Found

**Techniques used**
- Request chaining with environment variables (`token`, `bookingId`)
- Post-response test scripts using the `pm.test` and `pm.expect` assertion style
- Data-driven testing: the booking data is read per iteration, and expected values in the tests come from the same data row instead of being hard-coded

## How to run

1. Install [Postman](https://www.postman.com/downloads/).
2. Import `First Project.postman_collection.json` and `QA.postman_environment.json` (File > Import).
3. Select the **QA** environment in the top-right dropdown.
4. Open the collection and click **Run**.
5. Keep the run order as listed above, set **Iterations** to `5`, and start the run.

The token is created automatically by the first request, so no manual setup is needed.

### Notes on the test data
The five bookings used by the data-driven run are defined in the pre-request script of the **Post data** request. The same data is provided in `booking_data.csv`, so it can also be used as an iteration data file where your Postman plan supports it, or with Newman:

```bash
npm install -g newman
newman run "First Project.postman_collection.json" -e QA.postman_environment.json -d booking_data.csv
```

If you run it with the CSV file, make sure the **Post data** request reads its values from the data file instead of the pre-request script.

## API behavior noted during testing

- A successful `DELETE` returns **201 Created** rather than the more common 200 or 204.
- A search that matches nothing returns **200 OK with an empty array** (`[]`), not 404.
- A request to a booking that does not exist returns **404 with a plain-text body**, not JSON, so JSON assertions on that response will fail.
- Requests with a missing or invalid token return **403 Forbidden**.
- The API is shared and its data is reset periodically, so booking IDs from earlier runs may stop working. Always run **Create Token** and **Post data** first.
- Quotation marks in a query parameter value are sent literally, so `firstname="Alina"` finds nothing. Use `firstname=Alina`.

## What I practiced in this project

- Writing and reading API requests across all HTTP methods
- Variable scope in Postman (collection vs. environment) and which one takes precedence
- Chaining requests and passing data between them
- Writing assertions that stay valid across multiple data rows
- Designing negative test cases
- Diagnosing failed tests from the run results
- Version control with Git and GitHub


Feedback and suggestions are welcome.