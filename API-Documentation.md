# Dr. Booze API description.

## Authentification Services

### Register

**Requests:**
```json
{
     "username":"value",
     "email":"value",
     "password":"value"
}
```

**Response:**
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
### Login

**Requests:**
```json
{
    "username":"value",
    "password":"value"
}
```

**Response:**
```json
{
    "user":{
        "username":"value",
        "email":"value",
        "otherStuff":"..."
    }
}
```