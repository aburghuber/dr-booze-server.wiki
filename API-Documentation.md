# Authentication Services

## Errors
**Note**: One of the following responses may appear if a request is invalid.
* Single error:

```json
{
    "error": {
        "error_reason": "value",
        "error_code": "value"
    }
}
```

* Multiple errors:

```json
{
    "error": [
        {
            "error_reason": "value",
            "error_code": "value"
        },
        {
            "error_reason": "value",
            "error_code": "value"
        },
        {"..."}
    ]
}
```

## Register
### Request:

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
    "user": {
        "email": "value",
        "username": "value"
    }
}
```

## Login
### Request:

```json
{
    "username":"value",
    "password":"value"
}
```

### Response:

```json
{
    "user": {
        "email": "value",
        "username": "value"
    }
}
```