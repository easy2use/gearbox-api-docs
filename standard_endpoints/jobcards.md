# Jobcards

- [Get a jobcard](#get-a-jobcard)

## Get a jobcard

`GET /public/v1/:parent/:id/jobcard` retrieves the jobcard, including its items, associated with the `:parent` and `:id`.

Allowed parents are:

- `service`
- `inspection`

Note:
- `service` jobcards require the application to have service access, and `inspection` jobcards require inspection access
- `items` are ordered by `item_order`
- `status` on an item is one of `Unanswered`, `N/A`, `Incomplete`, `Complete` or `Advisory` (`Advisory` is only used in GB-localised accounts)
- `user` on an item is the full name of the user who last answered the item, or `null` if it hasn't been answered
- documents can be attached to jobcard items through the [documents](documents.md) endpoint using the `service_jobcard_item` or `inspection_jobcard_item` parent and the item `id`. Documents can't be attached once the jobcard has been manager signed
- pagination and filtering are not available for this endpoint

### Request

```
URL: https://api.gearbox.com.au/public/v1/service/1/jobcard
Method: GET
Authorization: Bearer $ACCESS_TOKEN
```

### Response status codes:

- 200: OK
- 400: Bad Request
- 401: Unauthorised
- 403: Forbidden
- 404: Not Found

### 200 - Successful response

```JSON
{
  "jobcard": {
    "id": 123,
    "parent": "service",
    "parent_id": 1,
    "mechanic_signed": true,
    "manager_signed": false,
    "mechanic_signoff_statement": "I certify that the work listed has been completed.",
    "manager_signoff_statement": "I certify that the work listed has been reviewed.",
    "service_brake": "45.5",
    "secondary_brake": "30.0",
    "park_brake": "20.0",
    "items": [
      {
        "id": 456,
        "section": "Engine",
        "description": "Replace engine oil and filter",
        "item_order": 1,
        "status": "Complete",
        "notes": "Used 15W-40",
        "user": "John Smith",
        "updated_at": "2026-11-06T11:42:10.000+11:00"
      },
      {
        "id": 457,
        "section": "Brakes",
        "description": "Inspect brake pads",
        "item_order": 2,
        "status": "Unanswered",
        "notes": null,
        "user": null,
        "updated_at": "2026-11-06T09:15:00.000+11:00"
      }
    ],
    "created_at": "2026-11-06T09:15:00.000+11:00",
    "updated_at": "2026-11-06T11:42:10.000+11:00"
  }
}
```

### 403 - Parent does not have a jobcard

```
repair_item does not have a jobcard
```

### 404 - Parent or jobcard not found

```
Cannot find service with ID 1
```

```
Jobcard for service 1 can't be found
```

###### Example

```
curl --location --request GET 'https://api.gearbox.com.au/public/v1/service/1/jobcard' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN'
```
