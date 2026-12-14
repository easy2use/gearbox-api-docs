# Premium Prestarts

- [Create premium prestarts](#create-premium-prestarts)

## Create premium prestarts

`POST /public/v1/premium/prestarts` creates a prestart with the provided information and supports signature and image attachments.

Please note:

- Content-Type header `Content-Type: application/json` is required when POSTing prestarts into Gearbox.
- Snake case object keys are required.
- The OAuth application must have Premium API and prestart access enabled, and the Maintenance module must be enabled for the account.
- [Upload each attachment](attachments.md) first, then use its `attachment_token` for `employee_signature` or `items[].images`. Invalid, expired, or non-image tokens return `422 Unprocessable Entity`.

### Request

```
URL: https://api.gearbox.com.au/public/v1/premium/prestarts
Method: POST
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  fleet_number: "",        // string, required if registration is blank
  registration: "",        // string, required if fleet_number is blank
  completed_at: "",        // datetime, required, completion time
  created_at: "",          // datetime, optional, original start time
  employee: "",            // string, required if employee_number is blank
  employee_number: "",     // employee identifier, optional when employee is supplied
  completed: 1,            // integer, optional, number of prestarts completed
  not_completed: 0,        // integer, optional, number of prestarts not completed
  not_used: false,         // boolean, optional
  odometer: 0,             // integer, optional, visual reading
  hours: 0,                // integer, optional, visual reading
  spare1: "",              // string, optional, maximum 256 characters
  spare2: "",              // string, optional, maximum 256 characters
  spare3: "",              // string, optional, maximum 256 characters
  latitude: 0.0,           // number, optional
  longitude: 0.0,          // number, optional
  notes: "",               // string, optional, maximum 500 characters
  page_number: "",         // string, optional, maximum 30 characters
  operator_declaration: "", // string, optional, requires items
  employee_signature: "",  // string, optional, image attachment token
  items: [                 // array, required unless not_used is true, maximum 50 items
    {
      section: "",         // string, optional, maximum 256 characters
      item_question: "",   // string, required, maximum 256 characters
      passed: true,        // true, false, or "not_applicable", required
      fail_reason: "",     // string, optional, maximum 256 characters
      notes: "",           // string, optional, maximum 500 characters
      images: [""]         // array of image attachment token strings, optional, maximum 5 per item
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
curl --location --request POST 'https://api.gearbox.com.au/public/v1/premium/prestarts' \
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
  "odometer": 5000,
  "hours": 1000,
  "operator_declaration": "I have completed the checks",
  "employee_signature": "<signature-attachment-token>",
  "items": [
    {
      "section": "Registration",
      "item_question": "Check registration label is intact and current",
      "passed": true,
      "images": ["<registration-label-attachment-token>"]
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
