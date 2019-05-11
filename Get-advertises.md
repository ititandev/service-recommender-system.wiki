# `GET /ads`

## Required Header

## URL Params
### `/ads?limit=10`
### Required

### Optional
* limit: limit the number of results, default = 2


## Data Params

## Success Response
```
{
    "success": true,
    "data": [
        {
            "_id": "5ccd50f8b2839c297af79c31",
            "provider_id": {
                "_id": "5cd69960101138183e51f190",
                "email": "c",
                "firstname": "provider",
                "lastname": "provider"
            },
            "status": "done",
            "banner": "https://upload.wikimedia.org/wikipedia/en/thumb/e/e0/WPVG_icon_2016.svg/1024px-WPVG_icon_2016.svg.png",
            "url": "https://www.facebook.com/",
            "name": "ad1",
            "date_time": "2019-05-03T17:00:00.000Z",
            "adtype": {
                "_id": "5ccd51d524fe4a35cc62258d",
                "name": "Normal",
                "max_views": 10
            },
            "views": 10,
            "data_time": "2019-05-11T11:29:39.534Z"
        }
    ]
}
```
## Error Response