# `PUT /users`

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
	"userId":"5cd99c97a3cd355203bf18ec",
	"role":"admin"
}
```
## Success Response
```json
{
    "success": true,
    "message": "Update success",
    "data": "5cd99c97a3cd355203bf18ec"
}
```
## Error Response