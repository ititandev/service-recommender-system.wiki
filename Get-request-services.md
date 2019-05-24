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
            "_id": "5ce826c4d34dc37e031ae0c5",
            "user": {
                "_id": "5cda7c4306cb1e63bac920a9",
                "email": "a",
                "firstname": "a",
                "lastname": "a",
                "phone": "03652353625",
                "avatar": "https://i.pinimg.com/originals/0d/36/e7/0d36e7a476b06333d9fe9960572b66b9.jpg"
            },
            "provider": "5cd69960101138183e51f190",
            "service": {
                "_id": "5cdd633a90adbc5d95cd3316",
                "avatar": "https://images.foody.vn/res/g90/896108/prof/s576x330/foody-upload-api-foody-mobile-avar-190329172843.jpg",
                "name": "Thuê sân bóng đá Thống Nhất"
            },
            "message": "I want to use your service",
            "status": "new",
            "data_time": "2019-05-24T17:15:48.900Z",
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
