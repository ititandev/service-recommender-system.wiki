# `POST /api/replies`

## Required Header
`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2MmQwYTUwMjI1MjJiZGE4ZDliODUiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1NzU1NjMzMiwiZXhwIjoxNTU4MTYxMTMyfQ.3-CntYRbi2WSTF2KDTc8KrNZH6jLG0h26qRepGYSIkk`
## Param Request

## Body Request
```json
{ 
	"commentId":"5cd6920a101138183e51f16d",
	"content": "Bình luận này rất hữu ích" 
	
}
```
## Success Response
```json
{
    "success": true,
    "message": "success",
    "data": {
        "_id": "5cd8326d82505f64458e00b5",
        "user_id": "5cd62d0a5022522bda8d9b85",
        "content": "Bình luận này rất hữu ích",
        "date_time": "2019-05-12T14:49:17.404Z"
    }
}
```
## Error Response