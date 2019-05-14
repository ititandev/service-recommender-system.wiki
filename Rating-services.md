# `POST /ratings`

## Required Header
`
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2MmQwYTUwMjI1MjJiZGE4ZDliODUiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1NzU1NjMzMiwiZXhwIjoxNTU4MTYxMTMyfQ.3-CntYRbi2WSTF2KDTc8KrNZH6jLG0h26qRepGYSIkk
`
## Param Request
### Required

### Optional


## Body Request
```json
{ 
	"serviceId":"5cd710417098ba20c747a9c4",
	"points": 3
	
}
```
## Success Response
```json
{
    "success": true,
    "message": "success",
    "data": {
        "_id": "5cd8307782505f64458e00b3",
        "service_id": "5cd710417098ba20c747a9c4",
        "user_id": "5cd62d0a5022522bda8d9b85",
        "points": 3,
        "date_time": "2019-05-12T14:40:55.593Z"
    }
}
```
## Error Response