# Load Sheets

- [Get load sheets](#get-load-sheets)
- [Create load sheets](#create-load-sheets)
- [Create load sheet documents](#create-load-sheet-documents)

## Get load sheets

`GET /public/v1/load_sheets` retrieves a [paginated list](../readme.md/#pagination) of load sheets.

Please note:

- This endpoint requires Load Sheet API access for the OAuth application and the Compliance module to be enabled for your account.
- Optional [filtering](../readme.md/#filtering) is available for this endpoint if needed.
- Load sheets are ordered by `date`, then `id`.
- `trailers` are ordered by `position`. `trailers` is an empty array when the load sheet has no trailers.
- Filtering on `trailers.fleet_number` or `trailers.registration` returns load sheets that include a matching trailer. All of the load sheet's trailers are still returned.

<details>
<summary>Filter attributes names</summary>
<br>

- id
- number
- fleet_number
- registration
- date
- odometer
- hours
- steer_axle_group
- steer_axle_group_limit
- drive_axle_group
- drive_axle_group_limit
- gross_prime_mover
- gross_prime_mover_limit
- gross_combination_mass
- gross_combination_mass_limit
- employee
- employee_number
- loads
- location
- mass_scheme_type
- notes
- overloads
- page_number
- spare1
- spare2
- spare3
- period
- created_at
- updated_at
- trailers.fleet_number
- trailers.registration
</details>

### Request

```
URL: https://api.gearbox.com.au/public/v1/load_sheets
Method: GET
Authorization: Bearer $ACCESS_TOKEN
```

### 200 - Successful response

```JSON
{
  "load_sheets": [
    {
      "id": 123,
      "fleet_number": "PM01",
      "registration": "ABC123",
      "date": "2021-01-01",
      "odometer": 1000,
      "hours": 100,
      "steer_axle_group": 5800,
      "steer_axle_group_limit": 6000,
      "drive_axle_group": 16000,
      "drive_axle_group_limit": 16500,
      "employee": "John Smith",
      "employee_number": 1001,
      "loads": 3,
      "location": "Depot",
      "mass_scheme_type": "GML",
      "notes": "Loaded at depot",
      "overloads": 0,
      "page_number": "7",
      "spare1": "",
      "spare2": "",
      "spare3": "",
      "period": "Weekly",
      "gross_prime_mover": 21800,
      "gross_prime_mover_limit": 22500,
      "gross_combination_mass": 42300,
      "gross_combination_mass_limit": 42500,
      "number": 45,
      "created_at": "2021-01-01T10:00:00.000+11:00",
      "updated_at": "2021-01-01T10:00:00.000+11:00",
      "trailers": [
        {
          "fleet_number": "TR01",
          "registration": "XYZ789",
          "axle_group1": 0,
          "axle_group1_limit": 0,
          "axle_group2": 20500,
          "axle_group2_limit": 20000,
          "position": 1,
          "odometer": 500,
          "hours": 50
        }
      ]
    }
  ]
}
```

###### Example

```
curl --location --request GET 'https://api.gearbox.com.au/public/v1/load_sheets' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer $ACCESS_TOKEN'
```

## Create load sheets

`POST /public/v1/load_sheets` creates a new load sheet with the provided information.

Please note:

- This endpoint requires Load Sheet API access for the OAuth application and the Compliance module to be enabled for your account.
- Content-Type header `Content-Type: application/json` is required when POSTing load sheets into Gearbox.
- Snake case object keys are required.
- Axle group limits are taken from the vehicle's and each trailer's mass limits for the provided `mass_scheme_type`. The vehicle and every trailer must have a mass limit set up for that mass scheme type.
- `gross_prime_mover`, `gross_combination_mass` and their limits are calculated from the axle groups and can't be provided.
- `odometer` and `hours` are the visual readings, for both the vehicle and its trailers. Any odometer or hours offset set on the vehicle or trailer is applied when the load sheet is saved.
- The number of trailers can't exceed the number of trailers allowed in your account's prestart settings (2 by default). A trailer can't be added more than once and can't be the same vehicle as the load sheet's vehicle.

### Request

```
URL: https://api.gearbox.com.au/public/v1/load_sheets
Method: POST
Content-Type: application/json
Authorization: Bearer $ACCESS_TOKEN

{
  load_sheet: {
    fleet_number: "",       // string, required if registration is blank, maximum 12 characters, must match existing fleet number in the system
    registration: "",       // string, required if fleet_number is blank, maximum 12 characters, must match existing registration in the system
    date: "",               // date, required, format: 'yyyy-mm-dd'
    mass_scheme_type: "",   // string, required, must match GML, CML, HML, Permit, QML 1 or QML 2 (PBS, PBS - CML and PBS - HML are also accepted when enabled for your account)
    odometer: 0,            // integer, optional, visual reading of the odometer
    hours: 0,               // integer, optional, visual reading for hours
    steer_axle_group: 0,    // integer, optional, mass of the steer axle group
    drive_axle_group: 0,    // integer, optional, mass of the drive axle group
    employee: "",           // string, optional, must match an existing employee's name
    employee_number: 0,     // integer, optional, identifies the employee when names are not unique
    loads: 0,               // integer, optional
    location: "",           // string, optional, maximum 50 characters
    notes: "",              // string, optional
    overloads: 0,           // integer, optional
    page_number: "",        // string, optional
    spare1: "",             // string, optional
    spare2: "",             // string, optional
    spare3: "",             // string, optional
    period: "",             // string, optional, must match an existing period, e.g. Weekly
    trailers: [             // array, optional
      {
        fleet_number: "",   // string, required if registration is blank, must match existing fleet number in the system
        registration: "",   // string, required if fleet_number is blank, must match existing registration in the system
        position: 1,        // integer, required, 1 to 6
        axle_group1: 0,     // integer, optional, mass of the trailer's first axle group
        axle_group2: 0,     // integer, optional, mass of the trailer's second axle group
        odometer: 0,        // integer, optional, visual reading of the trailer's odometer
        hours: 0            // integer, optional, visual reading for the trailer's hours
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

### 422 - Missing mass limit

```
PM01 does not have a GML mass limit
```

### 422 - Too many trailers

```
Trailers exceeds the allowed number of trailers (2)
```

###### Example

```
curl --location --request POST 'https://api.gearbox.com.au/public/v1/load_sheets' \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
--header "Authorization: Bearer $ACCESS_TOKEN" \
--data-raw '{
  "load_sheet": {
    "fleet_number": "PM01",
    "date": "2021-01-01",
    "mass_scheme_type": "GML",
    "odometer": 1000,
    "hours": 100,
    "steer_axle_group": 5800,
    "drive_axle_group": 16000,
    "employee": "John Smith",
    "loads": 3,
    "location": "Depot",
    "period": "Weekly",
    "trailers": [
      {
        "fleet_number": "TR01",
        "position": 1,
        "axle_group2": 20500,
        "odometer": 500,
        "hours": 50
      }
    ]
  }
}'
```

## Create load sheet documents

`POST /public/v1/load_sheet/:id/documents` creates a document attaching it to a provided load sheet `:id`.

Please note:

- This endpoint requires Documents and Load Sheet API access for the OAuth application, and the Documents and Compliance modules to be enabled for your account.
- Use the load sheet ID returned when creating or retrieving a load sheet.
- The request body should be the file's raw binary data.
- Content-Type and Content-Length of the file must be provided in the header.
- The name of the file must be provided as a URI query parameter.
- The file attached must be less than or equal to 5 megabytes.
- Documents attached to a load sheet can be retrieved with the [documents](documents.md) endpoint using the `load_sheet` parent.

### Request

```
URL: https://api.gearbox.com.au/public/v1/load_sheet/123/documents?name=weighbridge.pdf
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
curl --location --request POST 'https://api.gearbox.com.au/public/v1/load_sheet/123/documents?name=weighbridge.pdf' \
--header 'Content-Type: application/pdf' \
--header 'Accept: application/json' \
--header "Authorization: Bearer $ACCESS_TOKEN" \
--data-binary '@weighbridge.pdf'
```

Curl sets the Content-Length header from the file size.
