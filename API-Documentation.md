# Authentification Services

## Register

### Requests:
```json
{
     "username":"value",
     "email":"value",
     "password":"value"
}
```

### Response:
```json
{
     "error":[
        {
            "error_code":"value",
            "error_reason":"value"
         },
         {
             "error_code":"value",
             "error_reason":"value"
         },
         {"..."}
     ],
     "user":{
         "username":"value",
         "email":"value"
     }
}
```
**Note:** In a response the error array and the user object are optional but one of them is required
## Login

### Requests:
```json
{
    "username":"value",
    "password":"value"
}
```

### Response:
```json
{
    "user":{
        "username":"value",
        "email":"value",
    },
    "error":{
        "error_code":"value",
        "error_reason":"value"
    }
}
```