# `GET /api/servicetypes`

## Required Header

## Param Request
status : active|inactive|pending

## Body Request

## Success Response
```json
{
    "success": true,
    "message": "Find service Types",
    "data": [
        {
            "_id": "5ccd4f2224fe4a35cc622589",
            "name": "Food"
        },
        {
            "_id": "5ccd4f4324fe4a35cc62258a",
            "name": "Education"
        },
        {
            "_id": "5ccd4f8724fe4a35cc62258b",
            "name": "Fashion"
        }
    ]
}
```
## Error Response
```json
{ 
"success": false, 
"data": [], 
"message": "Not have Service Types yet" 
}
```