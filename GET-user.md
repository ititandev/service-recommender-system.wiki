# `GET /api/users`
Get all users

## Header Request
Admin token must be provided

`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2NDJlYTE0MjYwZDU1NDgzZDczMTciLCJyb2xlIjoiYWRtaW4iLCJpYXQiOjE1NTg3MjE5OTUsImV4cCI6MTU1OTMyNjc5NX0.3urZVlM2VDldRWFSMq3c907XxNHU3qKyI5wTDq6aby0`
## Param Request


## Body Request

## Success Response
```json
{
    "success": true,
    "data": [
        {
            "_id": "5cd642ea14260d55483d7317",
            "email": "b",
            "password": "$2b$10$L4Iaoz7K1gVbkqWaWiX0pufnOlZsA0cy9bFRxo6SCGcQ4wQ1LtTD6",
            "firstname": "ITitan",
            "lastname": "Dev",
            "role": "admin",
            "avatar": "https://i.pinimg.com/originals/0d/36/e7/0d36e7a476b06333d9fe9960572b66b9.jpg",
            "phone": "0358628596",
            "__v": 0
        },
        {
            "_id": "5cd69960101138183e51f190",
            "email": "d",
            "password": "$2b$10$QLhj4aKckAYSnrDuQBMN3e0QziBA5Hk7Q9Dcwrl.IN57JR5JVq4O2",
            "firstname": "Zalo",
            "lastname": "Group",
            "role": "provider",
            "phone": "03652353625",
            "avatar": "https://i.pinimg.com/originals/0d/36/e7/0d36e7a476b06333d9fe9960572b66b9.jpg"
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