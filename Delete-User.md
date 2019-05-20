# `DELETE /api/users/:id`
* Only admin can delete user.
## Required Header
`
Authorization: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI1Y2RhN2M0MzA2Y2IxZTYzYmFjOTIwYTkiLCJyb2xlIjoidXNlciIsImlhdCI6MTU1NzgyMjU0NywiZXhwIjoxNTU4NDI3MzQ3fQ.pu4L1bmas1CZknHRoLpx9q65f0jQlB0aF2EYzjf36pg`

## Body Request

## Success Response
```json
{
    "success": true,
    "message": "the user is deleted",
    "data": "5cdc329d228a4443e4f7ddd8"
}
```
## Error Response
```json
{
    "success": false,
    "message": "Sorry! Only admin is allowed to delete the user"
}
```
```json
{
    "success": false,
    "message": "the user is not existed",
    "data": "asdfakjsld32323lkj23lkj2"
}
```
