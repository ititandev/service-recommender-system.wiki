## Success reponse format
When an API call is successful
```json
{
    "success" : true,
    "message": "",
    "data" : { "id" : 2, "title" : "Another blog post", "body" : "More content" }
}
```

```json
{
    "success" : true,
    "message": "",
    "data" : [
                 { "id" : 1, "title" : "A blog post", "body" : "Some useful content" },
                 { "id" : 2, "title" : "Another blog post", "body" : "More content" },
             ]
}

```

## Error response format
When an API call fails due to an error on the server.
```json
{
    "success" : false,
    "message" : "Unable to communicate with database"
}
```