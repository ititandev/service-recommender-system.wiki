# `GET /api/services`
Get services with filter

## Required Header

## Param Request
### Required
* filterText: the string in the search box.(if the filterText is "", it cover all the result.
### Optional
* serviceType: string in filter of the Service Type (to search). 
* locationName: string in filter of the location of the service (to search).
* status: `pending|active|inactive`
*(pending: Dịch vụ chưa được admin duyệt.
active:Dịch vụ đã được duyệt và có thể hiển thị lên trang tìm kiếm.
inactive: Dịch vụ bị admin từ chối.)

## Body Request

## Success Response
```json
{
    "success": true,
    "data": [
        {
            "rating": {
                "total": 2,
                "points": 7
            },
            "info": {
                "location_id": {
                    "_id": "5ccd4e7d24fe4a35cc622587",
                    "name": "Ho Chi Minh"
                },
                "address": "322 Trần Duy Hưng",
                "price": "15000VND-100000VND",
                "website": "bongdaplus.vn",
                "content": "Cung cấp các dịch vụ ăn uống: trà sữa, bún bò,.. một cách nhanh chóng"
            },
            "comments": [
                {
                    "replies": [
                        {
                            "_id": "5cd6a44d847b973b3f35103c",
                            "user_id": {
                                "_id": "5cd62d0a5022522bda8d9b85",
                                "firstname": "ITitan",
                                "lastname": "Dev",
                                "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
                            },
                            "content": "Day la reply",
                            "date_time": "2019-05-11T10:30:37.212Z",
                            "__v": 0
                        }
                    ],
                    "_id": "5cd67a225db5354e540ad5ca",
                    "user_id": {
                        "_id": "5cd62d0a5022522bda8d9b85",
                        "firstname": "ITitan",
                        "lastname": "Dev",
                        "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
                    },
                    "content": "Hay vcl",
                    "date_time": "2019-05-11T07:30:42.235Z"
                },
                {
                    "replies": [],
                    "_id": "5cd6a349de686233e74cddd3",
                    "user_id": {
                        "_id": "5cd62d0a5022522bda8d9b85",
                        "firstname": "ITitan",
                        "lastname": "Dev",
                        "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
                    },
                    "content": "Very good",
                    "date_time": "2019-05-11T10:26:17.370Z",
                    "__v": 0
                }
            ],
            "images": [
                "https://banner2.kisspng.com/20180627/zkj/kisspng-android-google-play-flat-avatar-5b340fe303b272.1119788915301385950152.jpg",
                "https://banner2.kisspng.com/20180627/zkj/kisspng-android-google-play-flat-avatar-5b340fe303b272.1119788915301385950152.jpg"
            ],
            "ratings": [
                "5cd6adb022a94f39610057c6"
            ],
            "_id": "5ccd4c86ea92292b92e3fb07",
            "avatar": "https://material-ui.com/static/images/grid-list/breakfast.jpg",
            "name": "foody",
            "description": "Website cung cap dia diem an uong",
            "provider_id": {
                "_id": "5cd69960101138183e51f190",
                "firstname": "provider",
                "lastname": "provider",
                "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
            },
            "category_id": {
                "_id": "5ccd4f2224fe4a35cc622589",
                "name": "Food"
            },
            "status": "active"
        }
    ],
    "message": "Found result"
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