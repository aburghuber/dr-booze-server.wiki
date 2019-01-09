# Dr. Booze API description.

## Authentification Services

### Register

**Requests:**
`{
     "username":"value",
     "email":"value",
     "password":"value"
}`

**Response:**
`{
     "error":[
         {
             "error_code":"value",
             "error_reason":"value"
         },
         {
             "error_code":"value",
             "error_reason":"value"
         },
         {...}
     ],
     "user":{
         "username":"value",
         "email":"value"
     }
}`