# Fit For Duties

- [Get fit for duties](#get-fit-for-duties)
- [Get fit for duty items](#get-fit-for-duty-items)
- [Create fit for duties](#create-fit-for-duties)

Getting and creating fit for duties requires **Access to Fit For Duty API** to be enabled for your OAuth application and the Employees module to be enabled for your account.

## Get fit for duties

`GET /public/v1/fit_for_duties` retrieves a [paginated list](../readme.md/#pagination) of fit for duties, newest first.

Please note:

- Optional [filtering](../readme.md/#filtering) is available for this endpoint if needed.
- Items are not included. Use [Get fit for duty items](#get-fit-for-duty-items) to retrieve the items for a fit for duty.

<details>
<summary>Filter attribute names</summary>
<br>

- id
- number
- date
- employee
- employee_number
- completed_at
- completed
- not_completed
- created_at
- updated_at
</details>

### Request

```
URL: https://api.gearbox.com.au/public/v1/fit_for_duties
Method: GET
Authorization: Bearer $ACCESS_TOKEN
```

### 200 - Successful response

```JSON
{
  "fit_for_duties": [
    {
      "id": 5678,
      "number": 321,
      "date": "2026-12-10",
      "completed_at": "2026-12-10T06:45:12.000+10:00",
      "completed": 1,
      "not_completed": null,
      "employee_number": 12345,
      "employee": "John Smith",
      "created_at": "2026-12-10T06:45:20.000+10:00",
      "updated_at": "2026-12-10T06:45:20.000+10:00"
    }
  ]
}
```

###### Example

```
curl --location --request GET 'https://api.gearbox.com.au/public/v1/fit_for_duties' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN'
```

## Get fit for duty items

`GET /public/v1/fit_for_duties/:id/items` retrieves a [paginated list](../readme.md/#pagination) of the items for a fit for duty.

Please note:

- Optional [filtering](../readme.md/#filtering) is available for this endpoint if needed.
- `passed` is `true`, `false` or `"not_applicable"`. When filtering, use `passed eq true`, `passed eq false` or `passed eq 'not_applicable'`.

<details>
<summary>Filter attribute names</summary>
<br>

- id
- passed
- created_at
- updated_at
</details>

### Request

```
URL: https://api.gearbox.com.au/public/v1/fit_for_duties/:id/items
Method: GET
Authorization: Bearer $ACCESS_TOKEN
```

### Response status codes:

- 200: OK
- 400: Bad Request
- 401: Unauthorised
- 403: Forbidden
- 404: Not Found
- 422: Unprocessable Entity

### 200 - Successful response

```JSON
{
  "fit_for_duty_items": [
    {
      "id": 9876,
      "question": "Have you had at least 8 hours of rest?",
      "fail_reason": null,
      "notes": null,
      "created_at": "2026-12-10T06:45:20.000+10:00",
      "updated_at": "2026-12-10T06:45:20.000+10:00",
      "passed": true
    },
    {
      "id": 9877,
      "question": "Are you taking any medication that may affect your ability to work safely?",
      "fail_reason": "Taking cold and flu medication",
      "notes": "Supervisor notified",
      "created_at": "2026-12-10T06:45:20.000+10:00",
      "updated_at": "2026-12-10T06:45:20.000+10:00",
      "passed": false
    }
  ]
}
```

### 404 - Fit for duty not found

```
Cannot find fit for duty with ID 5678
```

###### Example

```
curl --location --request GET 'https://api.gearbox.com.au/public/v1/fit_for_duties/5678/items' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN'
```

## Create fit for duties

`POST /public/v1/fit_for_duties` creates a new fit for duty with the provided information.

Please note:

- Content-Type header `Content-Type: application/json` is required when POSTing fit for duties into Gearbox.
- Snake case object keys are required.
- The employee must already exist. Name matching ignores case and surrounding whitespace. You can supply `employee`, `employee_number` or both; both must match when provided. If multiple employees have the same name, supply `employee_number`.
- The fit for duty date is the date of `completed_at` in your business's time zone.
- Items must be supplied when the fit for duty is created. They can't be added later.
- If this is the employee's most recent fit for duty, it becomes their latest fit for duty status. The employee is marked as passed only if every item is `true` or `"not_applicable"`.

### Request

```
URL: https://api.gearbox.com.au/public/v1/fit_for_duties
Method: POST
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  employee: "",           // string, required unless employee_number is supplied, full employee name, maximum 90 characters
  employee_number: "",    // integer, optional, if there are multiple employees with the same name you may use this field to specify your search
  created_at: "",         // datetime, optional, when the fit for duty was started, used to calculate time taken, defaults to completed_at,
                          // set to completed_at if it is later, format: `yyyy-mm-dd hh:mm:ss +0000` - if timezone is not included it will be
                          // inferred from the businesses timezone
  completed_at: "",       // datetime, required, format: `yyyy-mm-dd hh:mm:ss +0000` - if timezone is not included it will be inferred from the businesses timezone
  completed: "",          // integer, optional, number of fit for duties completed, defaults to 1
  not_completed: "",      // integer, optional, number of fit for duties not completed
  items: [                // array, required, size must be less than or equal to 50
    {
      item_question: "",  // string, required, maximum 256 characters
      passed: "",         // boolean or string, required, must be: true, false, or "not_applicable"
      fail_reason: "",    // string, optional, maximum 256 characters
      notes: ""           // string, optional, maximum 500 characters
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

Validation errors return a plain-text message, for example `Items can't be blank`. Missing or ambiguous employees and invalid field values return 422 without creating a fit for duty.

### 201 - Successful response

```JSON
{
  "id": 123
}
```

###### Example

```
curl --location --request POST 'https://api.gearbox.com.au/public/v1/fit_for_duties' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN' \
--data-raw '{
  "employee": "John Smith",
  "employee_number": 12345,
  "created_at": "2026-12-10 06:43:30 +1000",
  "completed_at": "2026-12-10 06:45:12 +1000",
  "items": [
    {
      "item_question": "Have you had at least 8 hours of rest?",
      "passed": true
    },
    {
      "item_question": "Are you taking any medication that may affect your ability to work safely?",
      "passed": false,
      "fail_reason": "Taking cold and flu medication",
      "notes": "Supervisor notified"
    }
  ]
}'
```
