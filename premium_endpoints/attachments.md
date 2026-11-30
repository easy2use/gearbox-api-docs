# Premium Attachments

- [Create an attachment](#create-an-attachment)

## Create an attachment

`POST /public/v1/premium/attachments` uploads one file and returns an `attachment_token` to be used in subsequent requests for premium prestarts or fault reports.

Please note:

- The request body should be the file's raw binary data.
- Content-Type and Content-Length of the file must be provided in the header.
- The name of the file must be provided as a URI query parameter.
- The file attached must be less than or equal to 5 megabytes.
- Tokens expire after one hour and are no longer valid after that period.

### Supported media types

- `image/jpeg`
- `image/png`
- `image/gif`
- `application/pdf`
- `text/csv`

### Request

```
URL: https://api.gearbox.com.au/public/v1/premium/attachments?name=photo.jpg
Method: POST
Content-Type: image/jpeg
Content-Length: <file size in bytes>
Authorization: Bearer $ACCESS_TOKEN
```

### Response status codes

- 201: Created
- 400: Bad Request
- 401: Unauthorised
- 403: Forbidden
- 411: Length Required
- 413: Request Entity Too Large
- 415: Unsupported media type
- 422: Unprocessable Entity

### 201 - Successful response

```json
{
  "attachment_token": "<attachment-token>"
}
```

###### Example

`curl` sets `Content-Length` from the local file in this example.

```shell
curl --location --request POST 'https://api.gearbox.com.au/public/v1/premium/attachments?name=photo.jpg' \
--header 'Content-Type: image/jpeg' \
--header 'Accept: application/json' \
--header "Authorization: Bearer $ACCESS_TOKEN" \
--data-binary '@photo.jpg'
```
