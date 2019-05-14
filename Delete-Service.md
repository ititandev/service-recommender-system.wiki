# `DELETE /services/:id`

## Required Header
`
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2MmQwYTUwMjI1MjJiZGE4ZDliODUiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1NzU1NjMzMiwiZXhwIjoxNTU4MTYxMTMyfQ.3-CntYRbi2WSTF2KDTc8KrNZH6jLG0h26qRepGYSIkk
`
## Param Request
`
id: 5cda511c00af241b4943e96b
`
### Required

### Optional


## Body Request

```
## Success Response
```json
{
    "success": false,
    "message": "Delete Success",
    "data": "5cda511c00af241b4943e96b"
}
```
## Error Response
```json
{
    "success": false,
    "message": "the service is not existed",
    "data": "5cda511c00af241b4943e96b23"
}
```