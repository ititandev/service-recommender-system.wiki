# `DELETE /api/ads/:id`
* Only provider or admin
## Header Request 
`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2NDJlYTE0MjYwZDU1NDgzZDczMTciLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE1NTc4MTYwNzksImV4cCI6MTU1ODQyMDg3OX0.lCm1wazaKq4XGElj3lQecUBxu1fNxYLRcohYoH_7SoE`

## Success Response
```json
{
    "success": true,
    "data": {
        "_id": "5ccd50f8b2839c297af79c31",
        "provider": "5cd69960101138183e51f190",
        "status": "done",
        "banner": "https://upload.wikimedia.org/wikipedia/en/thumb/e/e0/WPVG_icon_2016.svg/1024px-WPVG_icon_2016.svg.png",
        "url": "https://www.facebook.com/",
        "name": "ad1",
        "date_time": "2019-05-03T17:00:00.000Z",
        "adtype": "5ccd51d524fe4a35cc62258d",
        "views": 10,
        "data_time": "2019-05-11T11:29:39.534Z"
    }
}
```
## Error Response
```json
{
    "success": false,
    "message": "Authentication failed"
}
```
```json
{
    "success": false,
    "messsage": "Only Provider or Admin"
}
```
```json
{
    "success": false,
    "message": "Only owner of the advertisement"
}
```