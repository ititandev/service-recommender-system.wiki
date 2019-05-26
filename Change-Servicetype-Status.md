# `PUT /api/servicetypes/:id`

## Required Header
Only admin can change servicetype status

`
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2MmQwYTUwMjI1MjJiZGE4ZDliODUiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1NzU1NjMzMiwiZXhwIjoxNTU4MTYxMTMyfQ.3-CntYRbi2WSTF2KDTc8KrNZH6jLG0h26qRepGYSIkk
`



## Body Request
```json
{ 
    "status": "active"
}
```
## Success Response
```json
{
    "success": true,
    "data": {
        "_id": "5ce2949e187c6c0024a0186a",
        "name": "Sinh học",
        "status": "active",
        "__v": 0
    }
}
```
## Error Response
