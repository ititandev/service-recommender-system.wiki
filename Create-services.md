# `POST /api/services`
* If user logs in, user_id is uid, provider_id is null
* If provider logs in, user_id is null, provider_id is uid

## Required Header
User or provider must log in

`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2OTk2MDEwMTEzODE4M2U1MWYxOTAiLCJyb2xlIjoicHJvdmlkZXIiLCJpYXQiOjE1NTc4MTEyNzQsImV4cCI6MTU1ODQxNjA3NH0.BKebudykd7FIscA2Qqn2hxyeb6Djg9LjP6KCk1IZ1gw`


## Body Request
```json
{
  "avatar": "https://material-ui.com/static/images/grid-list/breakfast.jpg",
  "name": "Day hoc tai nha 2",
  "description": "Day hoc tai nha 2",
  "info": {
    "location_id": "5ccd4e7d24fe4a35cc622587",
    "address": "234 Lý Thường Kiệt",
    "price": "5000",
    "website": "https://www.foody.vn"
  },
  "images": [
    "https://banner2.kisspng.com/20180627/zkj/kisspng-android-google-play-flat-avatar-5b340fe303b272.1119788915301385950152.jpg"
  ],
  "servicetype": "5ccd4f2224fe4a35cc622589"
}
```
## Success Response
```json
{
    "comments": [],
    "images": [
        "https://banner2.kisspng.com/20180627/zkj/kisspng-android-google-play-flat-avatar-5b340fe303b272.1119788915301385950152.jpg"
    ],
    "ratings": [],
    "_id": "5cda5055f8464d77cee789f9",
    "avatar": "https://material-ui.com/static/images/grid-list/breakfast.jpg",
    "name": "Day hoc tai nha 2",
    "description": "Day hoc tai nha 2",
    "info": {
        "location_id": "5ccd4e7d24fe4a35cc622587",
        "address": "234 Lý Thường Kiệt",
        "price": "5000",
        "website": "https://www.foody.vn"
    },
    "servicetype": "5ccd4f2224fe4a35cc622589",
    "provider_id": "5cd69960101138183e51f190",
    "rating": {
        "total": 1,
        "points": 5
    },
    "status": "inactive",
    "datetime": "2019-05-14T05:21:25.189Z",
    "__v": 0
}
```
## Error Response
```json
{
    "success": false,
    "message": "Authentication failed"
}
```