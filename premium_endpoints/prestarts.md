# Premium Prestarts

## Create premium prestarts

`POST /public/v1/premium/prestarts` creates a prestart with the provided information and supports signature and image attachments.

Please note:

- Content-Type header `Content-Type: application/json` is required when POSTing prestarts into Gearbox.
- Snake case object keys are required.
- The OAuth application must have Premium API and prestart access enabled.
- [Upload each attachment](attachments.md) first, then use its `attachment_token` for `employee_signature` or `items[].images`. Invalid, expired, or non-image tokens return `422 Unprocessable Entity`.

### Request

```
URL: https://api.gearbox.com.au/public/v1/premium/prestarts
Method: POST
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  fleet_number: "",       // string, required, must match existing fleet number in system
  completed_at: "",       // datetime, required, format: `yyyy-mm-dd hh:mm:ss +0000` - if timezone is not included it will be inferred from the businesses timezone
  employee: "",           // string, required, if a match is not found then it is stored as a string
  employee_number: "",    // integer, optional, if there are multiple employees with the same name you may use this field to specify your search
  odometer: "",           // integer, optional
  hours: "",              // integer, optional
  spare1: "",             // string, optional, maximum 256 characters
  spare2: "",             // string, optional, maximum 256 characters
  spare3: "",             // string, optional, maximum 256 characters
  latitude: "",           // float, optional
  longitude: "",          // float, optional
  notes: "",              // string, optional, maximum 500 characters
  employee_signature: "", // string, optional, image attachment token
  items: [                // array, required, size must be less than or equal to 50
    {
      item_question: "",  // string, required, maximum 256 characters
      passed: "",         // boolean or string, required, must be: true, false, or "not_applicable"
      fail_reason: "",    // string, optional, maximum 256 characters
      images: [""]        // array of image attachment token strings, optional, maximum 5 per item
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

```
curl --location --request POST 'https://api.gearbox.com.au/public/v1/premium/prestarts' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header "Authorization: Bearer $ACCESS_TOKEN" \
--data-raw '{
  "fleet_number": "PM01",
  "completed_at": "2021-10-01 12:00:00",
  "employee": "John Smith",
  "employee_number": "7",
  "notes": "Some notes",
  "odometer": 5000,
  "hours": 1000,
  "employee_signature": "<signature-attachment-token>",
  "items": [
    {
      "item_question": "Check registration label is intact and current",
      "passed": true,
      "fail_reason": "",
      "images": ["<registration-label-attachment-token>"]
    },
    {
      "item_question": "Check all tyres for tread, damage & inflation - including spares",
      "passed": false,
      "fail_reason": "Damage to spare tyre"
    }
  ]
}'
```
