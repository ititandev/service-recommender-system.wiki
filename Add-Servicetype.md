# `POST /servicetypes`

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
	"serviceTypeName":"Van hoa"
	
}
```
## Success Response
```json
{
    "success": true,
    "message": "new service type is added, please wait for the admin to accept",
    "data": {
        "_id": "5cda5279ef6e6d3facd761ff",
        "name": "Van hoa",
        "status": "pending"
    }
}
```
## Error Response
```json
{
    "success": false,
    "message": "The service type is already added, but is waiting for admin to accept",
    "data": []
}
```