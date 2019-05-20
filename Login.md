# `POST /api/login`

## Body Request
```json
{
    "email": "email@gmail.com",
    "password": "abc123"
}
```
## Success Response
### Header 
`Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkYXRhIjp7fSwiaWF0IjoxNTU3NTQ2MDQzLCJleHAiOjE1NTgxNTA4NDN9.CjGKnsamBlWp1laC8WS4jnn5KaIXxSW4MlCn1dC07qg`
### Body
```json
{
    "success": true,
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2Q2MmQwYTUwMjI1MjJiZGE4ZDliODUiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1Nzc0NjYzOSwiZXhwIjoxNTU4MzUxNDM5fQ.YER38uWtmhWT3xwX8AJbM7CHolR2NYRNTXJK-jBEEi8",
        "user": {
            "_id": "5cd62d0a5022522bda8d9b85",
            "email": "a",
            "password": "$2b$10$L4Iaoz7K1gVbkqWaWiX0pufnOlZsA0cy9bFRxo6SCGcQ4wQ1LtTD6",
            "firstname": "ITitan",
            "lastname": "Dev",
            "role": "user",
            "phone": "03652353625",
            "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
        }
    }
}
```
## Error Response
```json
{
    "success": false,
    "message": "Email or password is wrong"
}
```