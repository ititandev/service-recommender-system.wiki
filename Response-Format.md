## Success reponse format
When an API call is successful
```json
{
    "status" : "success",
    "data" : { "post" : { "id" : 2, "title" : "Another blog post", "body" : "More content" }},
    "message": ""
}
```

## Error response format
When an API call fails due to an error on the server.
```json
{
    "status" : "error",
    "message" : "Unable to communicate with database"
}
```