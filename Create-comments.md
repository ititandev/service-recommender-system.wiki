# `POST /api/comments`

## Required Header
`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2MmQwYTUwMjI1MjJiZGE4ZDliODUiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1NzU1NjMzMiwiZXhwIjoxNTU4MTYxMTMyfQ.3-CntYRbi2WSTF2KDTc8KrNZH6jLG0h26qRepGYSIkk`
## Param Request

## Body Request
```json
{ 
	"serviceId":"5ccd53a3286f162f6bc8e0aa",
	"content": "Tôi sẽ dẫn gia đình đến đây nhiều hơn"
	
}
```
## Success Response
```json
{
    "success": true,
    "message": "success",
    "data": {
        "replies": [],
        "_id": "5cd831e982505f64458e00b4",
        "user_id": "5cd62d0a5022522bda8d9b85",
        "content": "Tôi sẽ dẫn gia đình đến đây nhiều hơn",
        "date_time": "2019-05-12T14:47:05.491Z"
    }
}
```
## Error Response