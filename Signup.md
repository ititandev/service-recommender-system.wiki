# `POST /api/signup`

## Body Request
```json
{
    "email": "a",
    "password": "a",
    "firstname": "ITitan",
    "lastname": "Dev",
    "avatar": "https://us.v-cdn.net/6022045/uploads/defaultavatar.png",
    "phone": "0547253353"
}
```
## Success Response
```json
{
    "success": true,
    "message": "Create new user successfully",
    "data": {
        "_id": "5cd8e0ada90c947a5155d95b",
        "email": "e",
        "password": "$2b$10$L4Iaoz7K1gVbkqWaWiX0pufnOlZsA0cy9bFRxo6SCGcQ4wQ1LtTD6",
        "firstname": "ITitan",
        "lastname": "Dev",
        "role": "user",
        "avatar": "https://us.v-cdn.net/6022045/uploads/defaultavatar.png",
        "phone": "0547253353",
        "__v": 0
    }
}
```
## Error Response
```json
{
    "success": false,
    "message": "User exists"
}
```
```json
{
    "success": false,
    "message": "Some error happen"
}
```
