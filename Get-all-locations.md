# GET /locations

## Required Header

## URL Params
### Required

### Optional


## Data Params

## Success Response
```json
{
    "success": true,
    "message": "found locations",
    "data": [
        {
            "_id": "5ccd4dff24fe4a35cc622586",
            "name": "Ha Noi"
        },
        {
            "_id": "5ccd4e7d24fe4a35cc622587",
            "name": "Ho Chi Minh"
        },
        {
            "_id": "5ccd4ebc24fe4a35cc622588",
            "name": "Đà Nẵng"
        }
    ]
}
```
## Error Response
```json
{ 
"success": false, 
"data": [], 
"message": "Not have locations yet" 
}

```