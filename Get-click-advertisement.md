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
                "year": 2019,
                "month": 5,
                "day": 21,
                "ad_id": "5ccd53d39c6b54297aad85cd"
            },
            "count": 43,
            "date": "2019-05-21T00:01:37.656Z"
        },
        {
            "_id": {
                "year": 2019,
                "month": 5,
                "day": 24,
                "ad_id": "5ccd53d39c6b54297aad85cd"
            },
            "count": 55,
            "date": "2019-05-24T11:52:23.444Z"
        },
        {
            "_id": {
                "year": 2019,
                "month": 5,
                "day": 25,
                "ad_id": "5ccd53d39c6b54297aad85cd"
            },
            "count": 202,
            "date": "2019-05-25T03:14:47.671Z"
        },
        {
            "_id": {
                "year": 2019,
                "month": 5,
                "day": 26,
                "ad_id": "5ccd53d39c6b54297aad85cd"
            },
            "count": 118,
            "date": "2019-05-26T04:05:17.039Z"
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