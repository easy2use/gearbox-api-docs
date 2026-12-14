# Prestarts

- [Get prestarts](#get-prestarts)
- [Get prestart items](#get-prestart-items)
- [Create prestarts](#create-prestarts)

## Get prestarts

`GET /public/v1/prestarts` retrieves a [paginated list](../readme.md/#pagination) of prestarts.

Please note:

- The OAuth application must have prestart access enabled and the Maintenance module must be enabled for the account.
- Optional [filtering](../readme.md/#filtering) is available for this endpoint.
- Prestart items are retrieved separately using [Get prestart items](#get-prestart-items).

<details>
<summary>Filter attributes names</summary>
<br>

- id
- fleet_number
- registration
- number
- date
- employee_number
- employee
- completed_at
- completed
- not_completed
- not_used
- odometer
- odometer_visual_reading
- odometer_offset_used
- hours
- hours_visual_reading
- hours_offset_used
- page_number
- created_at
- updated_at
</details>

### Request

```
URL: https://api.gearbox.com.au/public/v1/prestarts
Method: GET
Authorization: Bearer $ACCESS_TOKEN
```

### Response status codes:

- 200: OK
- 400: Bad Request
- 401: Unauthorised
- 403: Forbidden
- 422: Unprocessable Entity

### 200 - Successful response

```JSON
{
  "prestarts": [
    {
      "id": 123,
      "number": 45,
      "fleet_number": "PM01",
      "registration": "ABC123",
      "date": "2026-12-14",
      "completed_at": "2026-12-14T08:05:00.000+11:00",
      "completed": 1,
      "not_completed": 0,
      "employee_number": 7,
      "employee": "John Smith",
      "odometer": 5000,
      "odometer_visual_reading": 5000,
      "odometer_offset_used": 0,
      "hours": 1000,
      "hours_visual_reading": 1000,
      "hours_offset_used": 0,
      "spare1": null,
      "spare2": null,
      "spare3": null,
      "latitude": -33.8688,
      "longitude": 151.2093,
      "notes": "Some notes",
      "page_number": "42",
      "operator_declaration": "I have completed the checks",
      "not_used": false,
      "created_at": "2026-12-14T08:00:00.000+11:00",
      "updated_at": "2026-12-14T08:05:00.000+11:00"
    }
  ]
}
```

###### Example

```shell
curl --location --get 'https://api.gearbox.com.au/public/v1/prestarts' \
--header 'Accept: application/json' \
--header "Authorization: Bearer $ACCESS_TOKEN" \
--data-urlencode "filter=fleet_number eq 'PM01' AND completed_at ge '2026-12-01'"
```

## Get prestart items

`GET /public/v1/prestarts/:prestart_id/items` retrieves a [paginated list](../readme.md/#pagination) of checklist items for a prestart.

Please note:

- The OAuth application must have prestart access enabled and the Maintenance module must be enabled for the account.
- Use the prestart `id` returned when creating or retrieving a prestart.
- Optional [filtering](../readme.md/#filtering) is available for this endpoint. Filters apply only to items belonging to the specified prestart.

<details>
<summary>Filter attributes names</summary>
<br>

- id
- passed
- created_at
- updated_at
</details>

### Request

```
URL: https://api.gearbox.com.au/public/v1/prestarts/123/items
Method: GET
Authorization: Bearer $ACCESS_TOKEN
```

### Response status codes:

- 200: OK
- 400: Bad Request
- 401: Unauthorised
- 403: Forbidden
- 404: Not Found (the prestart cannot be found in the authenticated account)

### 200 - Successful response

```JSON
{
  "prestart_items": [
    {
      "id": 456,
      "section": "Tyres",
      "item_question": "Check all tyres for tread, damage and inflation",
      "fail_reason": "Damage to spare tyre",
      "notes": "Needs attention",
      "passed": false,
      "created_at": "2026-12-14T08:05:00.000+11:00",
      "updated_at": "2026-12-14T08:05:00.000+11:00"
    }
  ]
}
```

## Create prestarts

`POST /public/v1/prestarts` creates a new prestart with the provided information.

Please note:

- Content-Type header `Content-Type: application/json` is required when POSTing prestarts into Gearbox.
- Snake case object keys are required.
- The OAuth application must have prestart access enabled and the Maintenance module must be enabled for the account.
- `completed` and `not_completed` are integer counts of the combined number of prestarts completed and not completed for an asset. Gearbox uses these counts in prestart reporting and totals. They are not booleans, durations, or counts of checklist items that passed or failed.
- `not_used` is supported to indicate that the asset was not used during the prestart. When `not_used` is `true`, `completed` and `not_completed` counts should be omitted or set to `0`, and items should be empty or omitted.
- `created_at` is an optional timestamp when the operator started the prestart so the form can show the correct **Time Taken**, calculated from `completed_at - created_at`. Leaving it out will result in Gearbox using `completed_at` as the start time, giving a zero duration.
- Signature and image attachments are supported by [Create premium prestarts](../premium_endpoints/prestarts.md).

### Request

```
URL: https://api.gearbox.com.au/public/v1/prestarts
Method: POST
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  fleet_number: "",         // string, required if registration is blank
  registration: "",         // string, required if fleet_number is blank
  completed_at: "",         // datetime, required, completion time
  created_at: "",           // datetime, optional, original start time
  employee: "",             // string, required if employee_number is blank
  employee_number: "",      // employee identifier, optional when employee is supplied
  completed: 1,             // integer, optional, number of prestarts completed
  not_completed: 0,         // integer, optional, number of prestarts not completed
  not_used: false,          // boolean, optional, indicates if the asset was not used
  odometer: 0,              // integer, optional, visual reading
  hours: 0,                 // integer, optional, visual reading
  spare1: "",               // string, optional, maximum 256 characters
  spare2: "",               // string, optional, maximum 256 characters
  spare3: "",               // string, optional, maximum 256 characters
  latitude: 0.0,            // number, optional
  longitude: 0.0,           // number, optional
  notes: "",                // string, optional, maximum 500 characters
  page_number: "",          // string, optional, maximum 30 characters
  operator_declaration: "", // string, optional, requires items
  items: [                  // array, required unless not_used is true, maximum 50 items
    {
      section: "",          // string, optional, maximum 256 characters
      item_question: "",    // string, required, maximum 256 characters
      passed: true,         // true, false, or "not_applicable", required
      fail_reason: "",      // string, optional, maximum 256 characters
      notes: ""             // string, optional, maximum 500 characters
    }
  ]
}
```

### Response status codes:

- 201: Created
- 400: Bad Request
- 401: Unauthorised
- 403: Forbidden
- 413: Request Entity Too Large
- 415: Unsupported media type
- 422: Unprocessable Entity

### 201 - Successful response

```JSON
{
  "id": 123
}
```

###### Example

```shell
curl --location --request POST 'https://api.gearbox.com.au/public/v1/prestarts' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header "Authorization: Bearer $ACCESS_TOKEN" \
--data-raw '{
  "fleet_number": "PM01",
  "created_at": "2026-12-14T08:00:00+11:00",
  "completed_at": "2026-12-14T08:05:00+11:00",
  "employee": "John Smith",
  "employee_number": "7",
  "completed": 1,
  "not_completed": 0,
  "notes": "Some notes",
  "page_number": "42",
  "hours": 1000,
  "odometer": 5000,
  "operator_declaration": "I have completed the checks",
  "items": [
    {
      "section": "Registration",
      "item_question": "Check registration label is intact and current",
      "passed": true
    },
    {
      "section": "Tyres",
      "item_question": "Check all tyres for tread, damage and inflation",
      "passed": false,
      "fail_reason": "Damage to spare tyre",
      "notes": "Needs attention"
    }
  ]
}'
```
