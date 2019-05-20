# `PUT /api/users/:id`
* Only admin can modify other user
* Only admin can modify role of user
## Required Header
`
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2RhN2M0MzA2Y2IxZTYzYmFjOTIwYTkiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1NzgyMjU0NywiZXhwIjoxNTU4NDI3MzQ3fQ.pu4L1bmas1CZknHRoLpx9q65f0jQlB0aF2EYzjf36pg`

## Body Request
```json
{
  "email": "a",
  "password": "$2b$10$0gwpL5M5u4HdP4o2qz2yyODc0TYhAqYM7b934ZsV5vW5tlE3Jgg9q",
  "firstname": "a",
  "lastname": "a",
  "role": "user",
  "phone": "03652353625",
  "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
}
```
## Success Response
```json
{
    "success": true,
    "data": {
        "_id": "5cda7c4306cb1e63bac920a9",
        "email": "a",
        "password": "$2b$10$0gwpL5M5u4HdP4o2qz2yyODc0TYhAqYM7b934ZsV5vW5tlE3Jgg9q",
        "firstname": "a",
        "lastname": "a",
        "role": "user",
        "phone": "03652353625",
        "avatar": "https://pixel.nymag.com/imgs/daily/vulture/2018/11/02/02-avatar-2.w700.h700.jpg"
    }
}
```
## Error Response
```json
{
    "success": false,
    "message": "Authentication failed"
}
```
```json
{
    "success": false,
    "message": "Only admin can modify other user"
}
```
```json
{
    "success": false,
    "message": "User not found"
}
```
```json
{
    "success": false,
    "message": "Only admin can modify role of user"
}
```