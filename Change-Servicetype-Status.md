# `PUT /servicetypes`

## Required Header
`
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2MmQwYTUwMjI1MjJiZGE4ZDliODUiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1NzU1NjMzMiwiZXhwIjoxNTU4MTYxMTMyfQ.3-CntYRbi2WSTF2KDTc8KrNZH6jLG0h26qRepGYSIkk
`
## URL Params
### Required

### Optional


## Data Params
```json
{ 
	"serviceTypeId":"5cda5279ef6e6d3facd761ff",
	"status":"active"
}
```
## Success Response
```json
{
    "success": true,
    "message": "service is update",
    "data": "active"
}
```
## Error Response
```json
{
    "success": false,
    "message": "not found the service type to update",
    "data": "5cda5279ef6e6d3facd7612f"
}
```