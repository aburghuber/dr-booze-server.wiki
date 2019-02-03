# Authentication Services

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
#### Success:

```json
{
    "user": {
        "email": "value",
        "username": "value"
    }
}
```

#### Failure:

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

## Login
### Request:

```json
{
    "username":"value",
    "password":"value"
}
```

### Response:
1. 
#### Success:

```json
{
    "user": {
        "email": "value",
        "username": "value"
    }
}
```

### Failure:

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