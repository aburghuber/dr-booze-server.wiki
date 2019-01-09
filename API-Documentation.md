# Dr. Booze API description.

## Authentification Services

### Register

**Requests:**
`{\n
     \t"username":"value",\n
     \t"email":"value",\n
     \t"password":"value"\n
}`
\n
**Response:**
`{\n
     \t"error":[\n
        \t\t {\n
            \t\t\t "error_code":"value",\n
            \t\t\t "error_reason":"value"\n
         \t\t},\n
         \t\t{\n
             \t\t\t"error_code":"value",\n
             \t\t\t"error_reason":"value"\n
         \t\t},\n
         \t\t{...}\n
     \t],\n
     \t"user":{\n
         \t\t"username":"value",\n
         \t\t"email":"value"\n
     \t}\n
}`