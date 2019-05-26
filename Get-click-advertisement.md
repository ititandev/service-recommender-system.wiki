# `GET /api/clicks/:id`
Get views of advertisement `id`, group by day

## Header Request
Provider/Admin 's token must be provided

`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2NDJlYTE0MjYwZDU1NDgzZDczMTciLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE1NTg3MjE5OTUsImV4cCI6MTU1OTMyNjc5NX0.3urZVlM2VDldRWFSMq3c907XxNHU3qKyI5wTDq6aby0`
## Param Request


## Body Request

## Success Response
```json
{
    "success": true,
    "data": [
        {
            "_id": {
                "ad_id": "5ccd53d39c6b54297aad85cd",
                "year": 2019,
                "month": 5,
                "day": 26
            },
            "count": 1
        },
        {
            "_id": {
                "ad_id": "5ccd53d39c6b54297aad85cd",
                "year": 2019,
                "month": 5,
                "day": 21
            },
            "count": 13
        },
        {
            "_id": {
                "ad_id": "5ccd53d39c6b54297aad85cd",
                "year": 2019,
                "month": 5,
                "day": 24
            },
            "count": 2
        },
        {
            "_id": {
                "ad_id": "5ccd53d39c6b54297aad85cd",
                "year": 2019,
                "month": 5,
                "day": 25
            },
            "count": 4
        }
    ]
}
```
## Error Response
```json
{
    "success": false,
    "message": "Authentication failed JsonWebTokenError: jwt must be provided"
}
```