# `DELETE /api/servicetypes/:id`

## Required Header
Admin token

`
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2MmQwYTUwMjI1MjJiZGE4ZDliODUiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1NzU1NjMzMiwiZXhwIjoxNTU4MTYxMTMyfQ.3-CntYRbi2WSTF2KDTc8KrNZH6jLG0h26qRepGYSIkk
`

## Body Request

```
## Success Response
```json
{
    "success": true,
    "data": {
        "_id": "5ce294d8187c6c0024a0186b",
        "name": "OK",
        "status": "pending",
        "__v": 0
    }
}
```
## Error Response
```json
{
    "success": false,
    "message": "Servicetype not found"
}
```