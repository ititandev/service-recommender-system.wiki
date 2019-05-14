# `GET /ads`

## Required Header

## Param Request
### `/ads?limit=10`
### Required

### Optional
* limit: limit the number of results, default = 2


## Body Request

## Success Response
```
{
    "success": true,
    "data": [
        {
            "_id": "5ccd50f8b2839c297af79c31",
            "provider": {
                "_id": "5cd69960101138183e51f190",
                "firstname": "provider",
                "lastname": "provider",
                "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
            },
            "status": "running",
            "banner": "https://upload.wikimedia.org/wikipedia/en/thumb/e/e0/WPVG_icon_2016.svg/1024px-WPVG_icon_2016.svg.png",
            "url": "https://www.facebook.com/",
            "name": "ad1",
            "date_time": "2019-05-03T17:00:00.000Z",
            "adtype": {
                "_id": "5ccd51d524fe4a35cc62258d",
                "name": "Normal",
                "max_views": 10
            },
            "views": 7,
            "data_time": "2019-05-11T11:29:39.534Z"
        },
        {
            "_id": "5ccd53d39c6b54297aad85cd",
            "provider": {
                "_id": "5cd69960101138183e51f190",
                "firstname": "provider",
                "lastname": "provider",
                "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
            },
            "status": "running",
            "banner": "https://upload.wikimedia.org/wikipedia/commons/thumb/d/d9/Icon-round-Question_mark.svg/1024px-Icon-round-Question_mark.svg.png",
            "url": "https://www.youtube.com/",
            "name": "ad2",
            "date_time": "2019-05-04T17:00:00.000Z",
            "adtype": {
                "_id": "5ccd522524fe4a35cc62258e",
                "name": "Enterprise",
                "max_views": 1000
            },
            "views": 7,
            "data_time": "2019-05-11T23:27:17.766Z"
        }
    ]
}
```
## Error Response