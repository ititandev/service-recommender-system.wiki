# `PUT /api/requests`
Seen request from the user
## Require Header
Provider token in the Authorization header

`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2OTk2MDEwMTEzODE4M2U1MWYxOTAiLCJyb2xlIjoicHJvdmlkZXIiLCJpYXQiOjE1NTc3MjA0MzAsImV4cCI6MTU1ODMyNTIzMH0.UNt9R6dw77ijyZH_lIUXTlx-YjpL_4a5px5em0fvmKs`
## Body Request
```json
{
    "request_id": "5cd8ebe611771a167aa20bc8"
}
```
## Success Response
```json
{
    "success": true,
    "data": {
        "_id": "5cd8ebe611771a167aa20bc8",
        "user": "5cd62d0a5022522bda8d9b85",
        "provider": "5cd69960101138183e51f190",
        "message": "I want to use your service",
        "status": "seen",
        "data_time": "2019-05-13T04:00:38.516Z",
        "__v": 0
    }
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
