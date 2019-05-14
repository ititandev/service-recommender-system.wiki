# `POST /services/best`

## Required Header

## URL Params
### Required

### Optional


## Data Params

## Success Response
```json
{
    "success": true,
    "message": "Find best services",
    "data": [
        {
            "rating": {
                "total": 1,
                "points": 5
            },
            "_id": "5ccd53a3286f162f6bc8e0aa",
            "avatar": "https://material-ui.com/static/images/grid-list/breakfast.jpg",
            "name": "foody",
            "description": "Website cung cap dia diem an uong"
        },
        {
            "rating": {
                "total": 1,
                "points": 5
            },
            "_id": "5cd710597098ba20c747a9c5",
            "avatar": "https://material-ui.com/static/images/grid-list/breakfast.jpg",
            "name": "Du lich sinh thai",
            "description": "Du lich sinh thai"
        },
        {
            "rating": {
                "total": 2,
                "points": 8
            },
            "_id": "5cd710417098ba20c747a9c4",
            "avatar": "https://material-ui.com/static/images/grid-list/breakfast.jpg",
            "name": "Day hoc tai nha",
            "description": "Day hoc tai nha"
        }
    ]
}
```
## Error Response