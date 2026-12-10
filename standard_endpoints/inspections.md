# Inspections

- [Get inspections](#get-inspections)
- [Create inspections](#create-inspections)
- [Update inspections](#update-inspections)
- [Create inspection documents](#create-inspection-documents)

## Get inspections

`GET /public/v1/inspections` retrieves a [paginated list](../readme.md/#pagination) of inspections.

Please note:

- Optional [filtering](../readme.md/#filtering) is available for this endpoint if needed.
- `linked_fault_reports` is a comma-separated list of the fault report numbers linked to the inspection, or `null` if there are none.

<details>
<summary>Filter attributes names</summary>
<br>

- id
- vehicle_id
- fleet_number
- registration
- inspection_type
- inspection_number
- date_open
- repairer
- supplier
- assigned_user
- location
- odometer_scheduled
- hours_scheduled
- site
- certificate_number
- date_scheduled
- date_scheduled_end
- jobcard_notes
- repairer_notes
- invoice
- invoice_date
- general_ledger_code
- external_transaction_reference
- external_document_reference
- cost
- tax
- service_number
- closed
- date_closed
- hours_closed
- odometer_closed
- next_inspection_due
- created_at
- updated_at
</details>

### Request

```
URL: https://api.gearbox.com.au/public/v1/inspections
Method: GET
Authorization: Bearer $ACCESS_TOKEN
```

### 200 - Successful response

```JSON
{
  "inspections": [
    {
      "id": 5678,
      "vehicle_id": 321,
      "fleet_number": "PM001",
      "registration": "PM005",
      "inspection_type": "Annual Inspection",
      "inspection_number": 123,
      "date_open": "2010-01-01",
      "supplier": "Gearbox",
      "assigned_users": [
        {
            "user": "John Smith"
        }
      ],
      "location": "Sydney Workshop",
      "odometer_scheduled": 100,
      "hours_scheduled": 200,
      "site": "Sydney",
      "certificate_number": "CERT12345",
      "date_scheduled": "2026-08-10T10:45:00.000+10:00",
      "date_scheduled_end": "2026-08-11T10:45:00.000+10:00",
      "jobcard_notes": "Carry out inspection",
      "repairer_notes": "Performed inspection",
      "invoice": "INV12345",
      "invoice_date": "2026-08-10",
      "general_ledger_code": "ABC123 - Inspection",
      "external_transaction_reference": "TRAN_REF_12345",
      "external_document_reference": "DOC_REF_12345",
      "cost": "50.0",
      "tax": "4.55",
      "service_number": 1024,
      "linked_fault_reports": "12, 15",
      "closed": true,
      "date_closed": "2010-06-30",
      "hours_closed": 400,
      "odometer_closed": 300,
      "calculate_next_due_from": "date_closed",
      "next_inspection_due": "2011-06-30",
      "created_at": "2014-07-14T23:30:26.000+10:00",
      "updated_at": "2026-08-10T10:47:10.100+10:00"
    }
  ]
}
```

###### Example

```
curl --location --request GET 'https://api.gearbox.com.au/public/v1/inspections' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN'
```

## Create inspections

`POST /public/v1/inspections` creates a new inspection with the provided information.

Please note:

- Content-Type header `Content-Type: application/json` is required when POSTing inspections into Gearbox.
- Snake case object keys are required.
- `repairer` and `supplier` both set the inspection's supplier. If both are provided, `repairer` is used.
- See [Next inspection due](#next-inspection-due) for how `calculate_next_due_from` and `next_inspection_due` work.

### Request

```
URL: https://api.gearbox.com.au/public/v1/inspections
Method: POST
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  fleet_number: "",                   // string, required if registration is blank, must match existing fleet number in the system
  registration: "",                   // string, required if fleet_number is blank, must match existing registration in the system
  inspection_type: "",                // string, required, if a match is not found then an error is thrown
  date_open: "",                      // date, required, format: 'yyyy-mm-dd'
  odometer_scheduled: "",             // integer, optional
  hours_scheduled: "",                // integer, optional
  jobcard_notes: "",                  // string, optional, maximum 255 characters
  repairer_notes: "",                 // string, optional, maximum 1000 characters
  closed: "",                         // boolean, required, true or false
  date_closed: "",                    // date, required if closed is true, cannot be in the future, format: 'yyyy-mm-dd'
  hours_closed: "",                   // integer, optional
  odometer_closed: "",                // integer, optional
  calculate_next_due_from: "",        // string, optional, must match date_closed, inspection_due_date, another_date - defaults to date_closed
  next_inspection_due: "",            // date, optional, only allowed when calculate_next_due_from is another_date, format: 'yyyy-mm-dd'
  cost: "",                           // float, optional, format: 100.00
  invoice: "",                        // string, optional, maximum 45 characters
  invoice_date: "",                   // date, optional, format: 'yyyy-mm-dd'
  location: "",                       // string, optional, maximum 50 characters
  date_scheduled: "",                 // datetime, optional, format: `yyyy-mm-dd hh:mm:ss +0000` - if timezone is not included it will be inferred from the businesses timezone
  date_scheduled_end: "",             // datetime, optional, format: `yyyy-mm-dd hh:mm:ss +0000` - if timezone is not included it will be inferred from the businesses timezone
  site: "",                           // string, optional, if a site match is not found than an error is thrown
  general_ledger_code: "",            // string, optional, if a general ledger code match is not found than an error is thrown
  repairer: "",                       // string, optional, if a repairers name or code match is not found than an error is thrown
  supplier: "",                       // string, optional, same as repairer
  certificate_number: "",             // string, optional, maximum 50 characters
  external_document_reference: "",    // string, optional
  external_transaction_reference: "", // string, optional
  service_number: "",                 // integer, optional, links the inspection to a service, if a service number match is not found than an error is thrown
  assigned_users: [                   // array, optional
    {
      name: ""                        // string, required, must match an existing user's full name (first and last name, case-insensitive)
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
curl --location --request POST 'https://api.gearbox.com.au/public/v1/inspections' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN' \
--data-raw '{
    "fleet_number": "PM01",
    "registration": "ABC123",
    "inspection_type": "Annual Inspection",
    "date_open": "2021-01-01",
    "odometer_scheduled": 1000,
    "hours_scheduled": 10,
    "jobcard_notes": "Perform annual inspection per checklist",
    "repairer_notes": "Minor chassis wear discovered",
    "closed": true,
    "date_closed": "2021-01-05",
    "hours_closed": 12,
    "odometer_closed": 1050,
    "calculate_next_due_from": "another_date",
    "next_inspection_due": "2021-12-01",
    "cost": 100.0,
    "invoice": "Invoice #123",
    "invoice_date": "2021-01-05",
    "location": "Sydney",
    "date_scheduled": "2021-01-01 09:00",
    "date_scheduled_end": "2021-01-01 17:00",
    "site": "Sydney",
    "general_ledger_code": "5000-05",
    "supplier": "Inhouse mechanic",
    "certificate_number": "CERT12345",
    "external_document_reference": "DOC_REF_12345",
    "external_transaction_reference": "TRAN_REF_12345",
    "service_number": 1024,
    "assigned_users": [
      {
        "name": "John Smith"
      }
    ]
}'
```

## Update inspections

`PATCH /public/v1/inspections/:id` updates the inspection with the provided `:id`.

Please note:

- Content-Type header `Content-Type: application/json` is required when PATCHing inspections into Gearbox.
- Snake case object keys are required.
- All fields are optional; fields not provided are left unchanged.
- Providing `null` or an empty string for `site`, `general_ledger_code`, `repairer`, `supplier` or `service_number` clears it.
- Providing `assigned_users` replaces the inspection's assigned users. An empty array clears them.
- `repairer` and `supplier` both set the inspection's supplier. If both are provided, `repairer` is used.
- Setting `closed` to `true` requires a `date_closed`, either in the request or already on the inspection.
- See [Next inspection due](#next-inspection-due) for how `calculate_next_due_from` and `next_inspection_due` work.

### Request

```
URL: https://api.gearbox.com.au/public/v1/inspections/123
Method: PATCH
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  fleet_number: "",                   // string, optional, must match an existing fleet number
  registration: "",                   // string, optional, must match an existing registration
  inspection_type: "",                // string, optional, must match an existing inspection type
  date_open: "",                      // date, optional, format: 'yyyy-mm-dd'
  odometer_scheduled: "",             // integer, optional
  hours_scheduled: "",                // integer, optional
  jobcard_notes: "",                  // string, optional, maximum 255 characters
  repairer_notes: "",                 // string, optional, maximum 1000 characters
  closed: "",                         // boolean, optional, true or false
  date_closed: "",                    // date, required when closing without an existing date closed, cannot be in the future, format: 'yyyy-mm-dd'
  hours_closed: "",                   // integer, optional
  odometer_closed: "",                // integer, optional
  calculate_next_due_from: "",        // string, optional, must match date_closed, inspection_due_date, another_date
  next_inspection_due: "",            // date, optional, only allowed when calculate_next_due_from is another_date in the same request, format: 'yyyy-mm-dd'
  cost: "",                           // float, optional, format: 100.00
  invoice: "",                        // string, optional, maximum 45 characters
  invoice_date: "",                   // date, optional, format: 'yyyy-mm-dd'
  location: "",                       // string, optional, maximum 50 characters
  date_scheduled: "",                 // datetime, optional, format: `yyyy-mm-dd hh:mm:ss +0000`
  date_scheduled_end: "",             // datetime, optional, format: `yyyy-mm-dd hh:mm:ss +0000`
  site: "",                           // string, optional, must match an existing site, null or empty clears it
  general_ledger_code: "",            // string, optional, must match an existing general ledger code, null or empty clears it
  repairer: "",                       // string, optional, must match an existing repairer's name or code, null or empty clears it
  supplier: "",                       // string, optional, same as repairer
  certificate_number: "",             // string, optional, maximum 50 characters
  external_document_reference: "",    // string, optional
  external_transaction_reference: "", // string, optional
  service_number: "",                 // integer, optional, must match an existing service number, null or empty clears it
  assigned_users: [                   // array, optional, replaces assigned users, an empty array clears them
    {
      name: ""                        // string, required, must match an existing user's full name (first and last name, case-insensitive)
    }
  ]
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
curl --location --request PATCH 'https://api.gearbox.com.au/public/v1/inspections/123' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN' \
--data-raw '{
  "closed": true,
  "date_closed": "2021-01-05",
  "calculate_next_due_from": "another_date",
  "next_inspection_due": "2021-12-01",
  "certificate_number": "CERT12345",
  "assigned_users": [
    {
      "name": "John Smith"
    }
  ]
}'
```

## Next inspection due

When an inspection is closed, Gearbox sets its next inspection due date based on `calculate_next_due_from`:

- `date_closed` (default): the date closed plus the inspection type's interval.
- `inspection_due_date`: the vehicle's current due date for the inspection type plus the interval. If the vehicle doesn't have one, the date closed is used instead.
- `another_date`: provide a date for `next_inspection_due`. The `next_inspection_due` is required when closing the inspection and the date provided must be after `date_closed`.

`next_inspection_due` can only be provided when `calculate_next_due_from` is `another_date` in the same request. `calculate_next_due_from` must be one of the string values above; numeric values are rejected.

## Create inspection documents

`POST /public/v1/inspection/:id/documents` creates a document attaching it to a provided inspection `:id`.

Please note:

- The request body should be the file's raw binary data.
- Content-Type and Content-Length of the file must be provided in the header.
- The name of the file must be provided as a URI query parameter.
- The file attached must be less than or equal to 5 megabytes.

### Request

```
URL: https://api.gearbox.com.au/public/v1/inspection/1/documents?name=image.png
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
curl --location --request POST 'https://api.gearbox.com.au/public/v1/inspection/1/documents?name=image.png' \
--header 'Content-Type: image/png' \
--header 'Content-Length: 123' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN' \
--data-binary '@image.png'
```
