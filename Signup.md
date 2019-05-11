# `POST /signup`

## Data Params
```json
{
    "email": "a",
    "password": "a",
    "firstname": "ITitan",
    "lastname": "Dev"
}
```
## Success Response
```json
{
    "success": true,
    "message": "Create new user successfully",
    "data": {
        "_id": "5cd643c4f3407255742701bd",
        "email": "abc",
        "password": "a",
        "firstname": "ITitan",
        "lastname": "Dev",
        "role": "user",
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
