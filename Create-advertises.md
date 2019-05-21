# `POST /api/ads`

## Required Header
`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2NDJlYTE0MjYwZDU1NDgzZDczMTciLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE1NTc4MTYwNzksImV4cCI6MTU1ODQyMDg3OX0.lCm1wazaKq4XGElj3lQecUBxu1fNxYLRcohYoH_7SoE`
## Param Request


## Body Request
```json
{
    "banner": "https://upload.wikimedia.org/wikipedia/en/thumb/e/e0/WPVG_icon_2016.svg/1024px-WPVG_icon_2016.svg.png",
    "url": "https://www.facebook.com/",
    "name": "ad3",
    "adtype": "5ccd51d524fe4a35cc62258d"
}
```
## Success Response
```json
{
    "success": true,
    "data": {
        "_id": "5ce411a66fd4e71bf1445823",
        "provider": "5cd69960101138183e51f190",
        "status": "pending",
        "banner": "https://upload.wikimedia.org/wikipedia/en/thumb/e/e0/WPVG_icon_2016.svg/1024px-WPVG_icon_2016.svg.png",
        "url": "https://www.facebook.com/",
        "name": "test2",
        "adtype": "5ccd51d524fe4a35cc62258d",
        "views": 0,
        "data_time": "2019-05-21T14:56:38.386Z"
    }
}
```
## Error Response