# `DELETE /api/ads/:id`
* Provider can change own advertisement, except the status of the advertisement
* Admin can change advertisement, include the status of the advertisement
## Header Request 
`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2NDJlYTE0MjYwZDU1NDgzZDczMTciLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE1NTc4MTYwNzksImV4cCI6MTU1ODQyMDg3OX0.lCm1wazaKq4XGElj3lQecUBxu1fNxYLRcohYoH_7SoE`

## Body Request
```json
{
    "status": "running"
}
```
## Success Response
```json
{
    "success": true,
    "data": {
        "_id": "5ce411a66fd4e71bf1445823",
        "provider": "5cd69960101138183e51f190",
        "status": "running",
        "banner": "https://upload.wikimedia.org/wikipedia/en/thumb/e/e0/WPVG_icon_2016.svg/1024px-WPVG_icon_2016.svg.png",
        "url": "https://www.facebook.com/",
        "name": "test2",
        "adtype": "5ccd51d524fe4a35cc62258d",
        "views": 0,
        "data_time": "2019-05-21T14:56:38.386Z",
        "__v": 0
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
    "messsage": "Advertisement not found"
}
```
```json
{
    "success": false,
    "message": "Only admin can modify other advertisement"
}
```
```json
{
    "success": false,
    "message": "Only admin can modify status of advertisement"
}
```