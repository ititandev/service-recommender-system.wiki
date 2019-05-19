# `GET /services/:id`

## Required Header
```
Authorization: token của user đang đăng nhập 
```

## Param Request
id: id of the service that you want to see the content.


## Body Request

## Success Response
```json
{
    "success": true,
    "data": [
        {
            "rating": {
                "total": 1,
                "points": 5
            },
            "info": {
                "location_id": {
                    "_id": "5ccd4e7d24fe4a35cc622587",
                    "name": "Ho Chi Minh"
                },
                "address": "234 Lý Thường Kiệt",
                "price": "5000VND-10000VND",
                "website": "https://www.foody.vn",
                "content": "Cung cấp các món ngon bình dân."
            },
            "comments": [
                {
                    "replies": [
                        {
                            "_id": "5cd691e6101138183e51f164",
                            "user_id": {
                                "_id": "5cd62d0a5022522bda8d9b85",
                                "firstname": "ITitan",
                                "lastname": "Dev",
                                "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
                            },
                            "content": "Yes!",
                            "date_time": "2018-04-30T10:00:00.000Z"
                        },
                        {
                            "_id": "5cd691e6101138183e51f165",
                            "user_id": {
                                "_id": "5cd62d0a5022522bda8d9b85",
                                "firstname": "ITitan",
                                "lastname": "Dev",
                                "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
                            },
                            "content": "No",
                            "date_time": "2018-04-30T10:00:00.000Z"
                        }
                    ],
                    "_id": "5cd6920a101138183e51f16d",
                    "user_id": {
                        "_id": "5cd62d0a5022522bda8d9b85",
                        "firstname": "ITitan",
                        "lastname": "Dev",
                        "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
                    },
                    "content": "Website rat hay",
                    "date_time": "2018-04-29T10:00:10.000Z"
                }
            ],
            "images": [
                "https://banner2.kisspng.com/20180627/zkj/kisspng-android-google-play-flat-avatar-5b340fe303b272.1119788915301385950152.jpg",
                "https://banner2.kisspng.com/20180627/zkj/kisspng-android-google-play-flat-avatar-5b340fe303b272.1119788915301385950152.jpg"
            ],
            "ratings": [
                "5cd6c48190848d6369d0bd24"
            ],
            "_id": "5ccd53a3286f162f6bc8e0aa",
            "avatar": "https://material-ui.com/static/images/grid-list/breakfast.jpg",
            "name": "foody",
            "description": "Website cung cap dia diem an uong",
            "provider_id": {
                "_id": "5cd62d0a5022522bda8d9b85",
                "firstname": "ITitan",
                "lastname": "Dev",
                "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
            },
            "category_id": {
                "_id": "5ccd4f2224fe4a35cc622589",
                "name": "Food"
            },
            "status": "inactive"
        }
    ],
    "message": "Found service"
}
```
## Error Response
```json
{
    "success": false,
    "data": [],
    "message": "Result not found"
}
```