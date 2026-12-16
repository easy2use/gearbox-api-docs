# Vehicle Reminders

- [Get vehicle reminders](#get-vehicle-reminders)
- [Create vehicle reminders](#create-vehicle-reminders)
- [Update vehicle reminders](#update-vehicle-reminders)
- [Create vehicle reminder documents](#create-vehicle-reminder-documents)

## Get vehicle reminders

`GET /public/v1/vehicle_reminders` retrieves a [paginated list](../readme.md/#pagination) of vehicle reminders.

Please note:

- Optional [filtering](../readme.md/#filtering) is available for this endpoint if needed.

<details>
<summary>Filter attributes names</summary>
<br>

- id
- vehicle_reminder_number
- fleet_number
- registration
- description
- date_due
- odometer_due
- odometer_interval
- hours_due
- hours_interval
- date_scheduled
- date_scheduled_end
- closed
- created_at
- updated_at
- linked_repairs.id
- linked_repairs.repair_number
- linked_tyres.id
- linked_tyres.tyre_number
</details>

### Request

```
URL: https://api.gearbox.com.au/public/v1/vehicle_reminders
Method: GET
Authorization: Bearer $ACCESS_TOKEN
```

### 200 - Successful response

```JSON
{
  "vehicle_reminders": [
    {
      "id": 123,
      "fleet_number": "PM05",
      "registration": "PM005",
      "description": "Replace engine oil",
      "date_due": "2020-01-14",
      "odometer_due": 100000,
      "odometer_interval": 10000,
      "hours_due": 500,
      "hours_interval": 250,
      "date_scheduled": "2020-01-22T06:00:00.000+11:00",
      "date_scheduled_end": "2020-01-22T07:30:00.000+11:00",
      "closed": false,
      "vehicle_reminder_number": 12,
      "created_at": "2020-01-22T07:30:00.000+11:00",
      "updated_at": "2020-01-22T07:30:00.000+11:00",
      "linked_repairs": [
        {
          "id": 456,
          "repair_number": 34
        }
      ],
      "linked_tyres": [
        {
          "id": 789,
          "tyre_number": 56
        }
      ]
    }
  ]
}
```

###### Example

```
curl --location --request GET 'https://api.gearbox.com.au/public/v1/vehicle_reminders' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN'
```

## Create vehicle reminders

`POST /public/v1/vehicle_reminders` creates a new vehicle reminder with the provided information.

Please note:

- Content-Type header `Content-Type: application/json` is required when POSTing vehicle reminders into Gearbox.
- Snake case object keys are required.
- `date_scheduled` is required when `date_scheduled_end` is provided, and must be before `date_scheduled_end`.

### Request

```
URL: https://api.gearbox.com.au/public/v1/vehicle_reminders
Method: POST
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  fleet_number: "",         // string, required if registration is blank, must match existing fleet number in the system
  registration: "",         // string, required if fleet_number is blank, must match existing registration in the system
  description: "",          // string, optional, maximum 255 characters
  date_due: "",             // date, optional, format: 'yyyy-mm-dd'
  odometer_due: "",         // integer, optional
  odometer_interval: "",    // integer, optional
  hours_due: "",            // integer, optional
  hours_interval: "",       // integer, optional
  date_scheduled: "",       // datetime, optional, format: `yyyy-mm-dd hh:mm:ss +0000` - if timezone is not included it will be inferred from the businesses timezone
  date_scheduled_end: "",   // datetime, optional, format: `yyyy-mm-dd hh:mm:ss +0000` - if timezone is not included it will be inferred from the businesses timezone
  closed: ""                // boolean, optional, true or false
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

```
curl --location --request POST 'https://api.gearbox.com.au/public/v1/vehicle_reminders' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN' \
--data-raw '{
    "fleet_number": "PM01",
    "registration": "ABC123",
    "description": "Replace engine oil",
    "date_due": "2021-01-01",
    "odometer_due": 100000,
    "odometer_interval": 10000,
    "hours_due": 500,
    "hours_interval": 250,
    "date_scheduled": "2021-01-02 13:00",
    "date_scheduled_end": "2021-01-02 15:00",
    "closed": false
}'
```

## Update vehicle reminders

`PATCH /public/v1/vehicle_reminders/:id` updates the vehicle reminder with the provided `:id`.

Please note:

- Content-Type header `Content-Type: application/json` is required when PATCHing vehicle reminders into Gearbox.
- Snake case object keys are required.
- All fields are optional; fields not provided are left unchanged.
- Providing `fleet_number` or `registration` moves the reminder to that vehicle.
- `date_scheduled` is required when `date_scheduled_end` is set, and must be before `date_scheduled_end`.

### Request

```
URL: https://api.gearbox.com.au/public/v1/vehicle_reminders/123
Method: PATCH
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  fleet_number: "",         // string, optional, must match existing fleet number in the system
  registration: "",         // string, optional, must match existing registration in the system
  description: "",          // string, optional, maximum 255 characters
  date_due: "",             // date, optional, format: 'yyyy-mm-dd'
  odometer_due: "",         // integer, optional
  odometer_interval: "",    // integer, optional
  hours_due: "",            // integer, optional
  hours_interval: "",       // integer, optional
  date_scheduled: "",       // datetime, optional, format: `yyyy-mm-dd hh:mm:ss +0000` - if timezone is not included it will be inferred from the businesses timezone
  date_scheduled_end: "",   // datetime, optional, format: `yyyy-mm-dd hh:mm:ss +0000` - if timezone is not included it will be inferred from the businesses timezone
  closed: ""                // boolean, optional, true or false
}
```

### Response status codes:

- 200: OK
- 400: Bad Request
- 401: Unauthorised
- 403: Forbidden
- 404: Not Found
- 413: Request Entity Too Large
- 415: Unsupported media type
- 422: Unprocessable Entity

### 200 - Successful response

```JSON
{
  "id": 123
}
```

###### Example

```
curl --location --request PATCH 'https://api.gearbox.com.au/public/v1/vehicle_reminders/123' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN' \
--data-raw '{
    "description": "Replace engine oil and filters",
    "odometer_due": 110000,
    "closed": true
}'
```

## Create vehicle reminder documents

`POST /public/v1/vehicle_reminder/:id/documents` creates a document attaching it to a provided vehicle reminder `:id`.

Please note:

- The request body should be the file's raw binary data.
- Content-Type and Content-Length of the file must be provided in the header.
- The name of the file must be provided as a URI query parameter.
- The file attached must be less than or equal to 5 megabytes.

See [Documents](documents.md) for supported media types and retrieving documents.

### Request

```
URL: https://api.gearbox.com.au/public/v1/vehicle_reminder/1/documents?name=image.png
Method: POST
Content-Type: image/png
Content-Length: 123
Authorization: Bearer $ACCESS_TOKEN
```

### Response status codes:

- 201: Created
- 400: Bad Request
- 401: Unauthorised
- 403: Forbidden
- 411: Length Required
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

```
curl --location --request POST 'https://api.gearbox.com.au/public/v1/vehicle_reminder/1/documents?name=image.png' \
--header 'Content-Type: image/png' \
--header 'Content-Length: 123' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN' \
--data-binary '@image.png'
```
