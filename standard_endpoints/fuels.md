# Fuels

- [Get fuels](#get-fuels)
- [Create fuels](#create-fuels)
- [Update a fuel](#update-a-fuel)
- [Create fuel documents](#create-fuel-documents)

## Get fuels

`GET /public/v1/fuels` retrieves a [paginated list](../readme.md/#pagination) of fuels.

Please note:

- This endpoint requires Fuel API access for the OAuth application and the Maintenance module to be enabled for your account.
- Optional [filtering](../readme.md/#filtering) is available for this endpoint if needed.
- Fuels are ordered by `date`, then `id`.
- `general_ledger_code` is returned as the code and description, e.g. `5000-05 - Diesel`, but is filtered on the code alone.
- `external_transaction_type` is one of `Credit` or `Invoice`.

<details>
<summary>Filter attributes names</summary>
<br>

- id
- number
- fleet_number
- registration
- date
- fuel_type
- odometer
- odometer_visual_reading
- odometer_offset_used
- hours
- hours_visual_reading
- hours_offset_used
- cost
- tax
- litres
- employee
- employee_number
- general_ledger_code
- invoice
- invoice_date
- notes
- reference_number
- external_document_reference
- external_purchase_order_number
- external_transaction_reference
- external_transaction_type
- created_at
- updated_at
- repairers.name
- repairers.code
</details>

### Request

```
URL: https://api.gearbox.com.au/public/v1/fuels
Method: GET
Authorization: Bearer $ACCESS_TOKEN
```

### 200 - Successful response

```JSON
{
  "fuels": [
    {
      "id": 123,
      "number": 45,
      "fleet_number": "PM01",
      "registration": "ABC123",
      "date": "2021-01-01T00:00:00.000+11:00",
      "fuel_type": "Diesel",
      "odometer": 1000,
      "odometer_visual_reading": 1000,
      "odometer_offset_used": 0,
      "hours": 10,
      "hours_visual_reading": 10,
      "hours_offset_used": 0,
      "cost": "150.5",
      "tax": "13.6818",
      "litres": "80.0",
      "employee": "John Smith",
      "employee_number": 1001,
      "general_ledger_code": "5000-05 - Diesel",
      "invoice": "INV-1",
      "invoice_date": "2021-01-01",
      "notes": "Filled up at depot",
      "reference_number": "REF-1",
      "external_document_reference": "DOC-1",
      "external_purchase_order_number": "PO-1",
      "external_transaction_reference": "TXN-1",
      "external_transaction_type": "Invoice",
      "repairers": [
        {
          "name": "Fuel Supplier",
          "code": "ABC123"
        }
      ],
      "created_at": "2021-01-01T10:00:00.000+11:00",
      "updated_at": "2021-01-01T10:00:00.000+11:00"
    }
  ]
}
```

###### Example

```
curl --location --request GET 'https://api.gearbox.com.au/public/v1/fuels' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN'
```

## Create fuels

`POST /public/v1/fuels` creates a new fuel with the provided information.

Please note:

- Content-Type header `Content-Type: application/json` is required when POSTing fuels into Gearbox.
- Snake case object keys are required.
- `odometer` and `hours` are the visual readings. Any odometer or hours offset set on the vehicle is applied when the fuel is saved.
- `cost` is tax inclusive. `tax` is calculated from `cost` using your account's tax settings, so a supplied `tax` value may be replaced.

### Request

```
URL: https://api.gearbox.com.au/public/v1/fuels
Method: POST
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  fuel: {
    fleet_number: "",                   // string, required if registration is blank, maximum 12 characters, must match existing fleet number in the system
    registration: "",                   // string, required if fleet_number is blank, maximum 12 characters, must match existing registration in the system
    date: "",                           // date, required, format: 'yyyy-mm-dd', can't be in the future
    fuel_type: "",                      // string, required, must match an existing fuel type
    odometer: 0,                        // integer, optional, visual reading of the odometer
    hours: 0,                           // integer, optional, visual reading for hours
    cost: 0.00,                         // float, optional, tax inclusive, format: 100.00
    tax: 0.00,                          // float, optional, format: 10.00
    litres: 0.00,                       // float, optional, format: 80.00
    employee: "",                       // string, optional, must match an existing employee's name
    employee_number: 0,                 // integer, optional, identifies the employee when names are not unique
    general_ledger_code: "",            // string, optional, must match an existing general ledger code
    invoice: "",                        // string, optional, maximum 255 characters
    invoice_date: "",                   // date, optional, format: 'yyyy-mm-dd'
    notes: "",                          // string, optional, maximum 255 characters
    reference_number: "",               // string, optional, maximum 30 characters
    external_document_reference: "",    // string, optional, maximum 50 characters
    external_purchase_order_number: "", // string, optional, maximum 50 characters
    external_transaction_reference: "", // string, optional, maximum 50 characters
    external_transaction_type: "",      // string, optional, must match Credit or Invoice
    repairers: [                        // array, optional, size must be less than or equal to 5
      {
        name: "",                       // string, required if code is blank, must match existing repairers name in the system
        code: ""                        // string, required if name is blank, must match existing repairers code in the system
      }
    ]
  }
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
curl --location --request POST 'https://api.gearbox.com.au/public/v1/fuels' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN' \
--data-raw '{
  "fuel": {
    "fleet_number": "PM01",
    "registration": "ABC123",
    "date": "2021-01-01",
    "fuel_type": "Diesel",
    "odometer": 1000,
    "hours": 10,
    "cost": 150.50,
    "litres": 80,
    "employee": "John Smith",
    "general_ledger_code": "5000-05",
    "invoice": "INV-1",
    "invoice_date": "2021-01-01",
    "notes": "Filled up at depot",
    "reference_number": "REF-1",
    "external_document_reference": "DOC-1",
    "external_purchase_order_number": "PO-1",
    "external_transaction_reference": "TXN-1",
    "external_transaction_type": "Invoice",
    "repairers": [
      {
        "name": "Fuel Supplier",
        "code": ""
      }
    ]
  }
}'
```

## Update a fuel

`PATCH /public/v1/fuels/:id` updates the fuel with the provided `:id`.

Please note:

- Content-Type header `Content-Type: application/json` is required when PATCHing fuels into Gearbox.
- Snake case object keys are required.
- All fields are optional; fields not provided are left unchanged.
- `date` and `fuel_type` can't be cleared once set.
- Providing `repairers` replaces the fuel's existing repairers.

### Request

```
URL: https://api.gearbox.com.au/public/v1/fuels/123
Method: PATCH
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  fuel: {
    fleet_number: "",                   // string, optional, maximum 12 characters, must match an existing fleet number
    registration: "",                   // string, optional, maximum 12 characters, must match an existing registration
    date: "",                           // date, optional, format: 'yyyy-mm-dd', can't be in the future
    fuel_type: "",                      // string, optional, must match an existing fuel type
    odometer: 0,                        // integer, optional, visual reading of the odometer
    hours: 0,                           // integer, optional, visual reading for hours
    cost: 0.00,                         // float, optional, tax inclusive, format: 100.00
    tax: 0.00,                          // float, optional, format: 10.00
    litres: 0.00,                       // float, optional, format: 80.00
    employee: "",                       // string, optional, must match an existing employee's name
    employee_number: 0,                 // integer, optional, identifies the employee when names are not unique
    general_ledger_code: "",            // string, optional, must match an existing general ledger code
    invoice: "",                        // string, optional, maximum 255 characters
    invoice_date: "",                   // date, optional, format: 'yyyy-mm-dd'
    notes: "",                          // string, optional, maximum 255 characters
    reference_number: "",               // string, optional, maximum 30 characters
    external_document_reference: "",    // string, optional, maximum 50 characters
    external_purchase_order_number: "", // string, optional, maximum 50 characters
    external_transaction_reference: "", // string, optional, maximum 50 characters
    external_transaction_type: "",      // string, optional, must match Credit or Invoice
    repairers: [                        // array, optional, up to 5 entries
      {
        name: "",                       // string, required if code is blank, must match an existing repairer
        code: ""                        // string, required if name is blank, must match an existing repairer
      }
    ]
  }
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
curl --location --request PATCH 'https://api.gearbox.com.au/public/v1/fuels/123' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header "Authorization: Bearer $ACCESS_TOKEN" \
--data-raw '{
  "fuel": {
    "date": "2021-01-02",
    "odometer": 1200,
    "cost": 99.00,
    "notes": "Updated notes"
  }
}'
```

## Create fuel documents

`POST /public/v1/fuel/:id/documents` creates a document attaching it to a provided fuel `:id`.

Please note:

- This endpoint requires Documents and Fuel API access for the OAuth application, and the Documents and Maintenance modules to be enabled for your account.
- Use the fuel ID returned when creating or retrieving a fuel.
- The request body should be the file's raw binary data.
- Content-Type and Content-Length of the file must be provided in the header.
- The name of the file must be provided as a URI query parameter.
- The file attached must be less than or equal to 5 megabytes.
- Documents attached to a fuel can be retrieved with the [documents](documents.md) endpoint using the `fuel` parent.

### Request

```
URL: https://api.gearbox.com.au/public/v1/fuel/123/documents?name=receipt.pdf
Method: POST
Content-Type: application/pdf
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
  "id": 456
}
```

The returned ID identifies the created document.

###### Example

```shell
curl --location --request POST 'https://api.gearbox.com.au/public/v1/fuel/123/documents?name=receipt.pdf' \
--header 'Content-Type: application/pdf' \
--header 'Accept: application/json' \
--header "Authorization: Bearer $ACCESS_TOKEN" \
--data-binary '@receipt.pdf'
```

Curl sets the Content-Length header from the file size.
