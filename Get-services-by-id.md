# `GET /api/services/:id`

## Required Header

###Optional 
```
Authorization: token của user đang đăng nhập 
```
Nếu không có Authorization thì vẫn trả về service nhưng trường ratings là mảng rỗng.

## Param Request
id: id of the service that you want to see the content.


## Body Request

## Success Response
```json
{
    "success": true,
    "data": [
        [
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
                    "address": "23 Thống Nhất, quận 1",
                    "price": "50000 VND",
                    "website": "bongdaplus.vn"
                },
                "comments": [],
                "images": [
                    "https://ichef.bbci.co.uk/news/976/cpsprodpb/27C9/production/_103158101_tha.jpg",
                    "https://ichef.bbci.co.uk/news/976/cpsprodpb/27C9/production/_103158101_tha.jpg"
                ],
                "ratings": [
                    {
                        "_id": "5cd82ed216f9365bd2db8670",
                        "service_id": "5cdd633a90adbc5d95cd3316",
                        "user_id": "5cdd5e8f90adbc5d95cd3311",
                        "points": 3,
                        "date_time": "2019-05-12T14:40:55.593Z",
                        "__v": 0
                    }
                ],
                "_id": "5cdd633a90adbc5d95cd3316",
                "avatar": "https://images.foody.vn/res/g90/896108/prof/s576x330/foody-upload-api-foody-mobile-avar-190329172843.jpg",
                "name": "Thuê sân bóng đá Thống Nhất",
                "description": "Cho thuê sân bóng để bạn luyện tập nâng cao trình độ.",
                "user_id": null,
                "datetime": "2019-05-13T04:00:38.516Z",
                "provider_id": {
                    "_id": "5cd69960101138183e51f190",
                    "firstname": "Zalo",
                    "lastname": "Group",
                    "avatar": "https://i.pinimg.com/originals/0d/36/e7/0d36e7a476b06333d9fe9960572b66b9.jpg"
                },
                "servicetype": {
                    "_id": "5cd98dcf6c1bed67b05f7229",
                    "name": "Thể thao",
                    "status": "active",
                    "__v": 0
                },
                "status": "active"
            }
        ]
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