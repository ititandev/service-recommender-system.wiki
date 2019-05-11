# `POST /login`

## Data Params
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
    "message": "",
    "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkYXRhIjp7fSwiaWF0IjoxNTU3NTQ1OTgxLCJleHAiOjE1NTgxNTA3ODF9.MznigQ29RHEZ_blPFFsXzhvFdPtPPNspxFB3kCC19YA"
}
```
## Error Response
```json
{
    "success": false,
    "message": "Email or password is wrong"
}
```