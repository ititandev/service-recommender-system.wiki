# `GET /api/requests`
Get requests from the user for provider
## Require Header
Provider token in the Authorization header

`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2OTk2MDEwMTEzODE4M2U1MWYxOTAiLCJyb2xlIjoicHJvdmlkZXIiLCJpYXQiOjE1NTc3MjA0MzAsImV4cCI6MTU1ODMyNTIzMH0.UNt9R6dw77ijyZH_lIUXTlx-YjpL_4a5px5em0fvmKs`
## Body Request

## Success Response
```json
{
    "success": true,
    "data": [
        {
            "_id": "5cd8ebe611771a167aa20bc8",
            "user": {
                "_id": "5cd62d0a5022522bda8d9b85",
                "email": "a",
                "firstname": "ITitan",
                "lastname": "Dev",
                "phone": "03652353625",
                "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
            },
            "provider": "5cd69960101138183e51f190",
            "message": "I want to use your service",
            "status": "new",
            "data_time": "2019-05-13T04:00:38.516Z",
            "__v": 0
        },
        {
            "_id": "5cd8ebfc11771a167aa20bc9",
            "user": {
                "_id": "5cd62d0a5022522bda8d9b85",
                "email": "a",
                "firstname": "ITitan",
                "lastname": "Dev",
                "phone": "03652353625",
                "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
            },
            "provider": "5cd69960101138183e51f190",
            "message": "I want to use your service, too",
            "status": "new",
            "data_time": "2019-05-13T04:01:00.849Z",
            "__v": 0
        }
    ]
}
```
## Error Response
```json
{
    "success": false,
    "message": "Please login as provider."
}
```
```json
{
    "success": false,
    "message": "Some error happen"
}
```
