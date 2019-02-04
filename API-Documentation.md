# Authentication Services

### Errors
**Note:** One of the following responses may appear if a request is invalid.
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
1. The details have NOT been inserted

```json
{
    "user": {
        "email": "value",
        "username": "value"
    }
}
```

2. The details have been inserted

```json
{
    "person": {
        "birthday": "value",
        "firstName": "value",
        "lastName": "value",
        "gender": "value",
        "weight": "value",
        "height": "value"
    },
    "user": {
        "email": "value",
        "username": "value"
    }
}
```

## Insert Details
### Request:

```json
{
    "email": "value",
    "firstName": "value",
    "lastName": "value",
    "gender": "value",
    "birthday": "value",
    "height": "value",
    "weight": "value"
}
```

### Response:
```json
{
    "person": {
        "birthday": "value",
        "firstName": "value",
        "lastName": "value",
        "gender": "value",
        "weight": "value",
        "height": "value"
    },
    "user": {
        "email": "value",
        "username": "value"
    }
}
```

## Update Details
### Request:

```json
{
    "username": "value",
    "email": "value",
    "password": "value",
    "firstName": "value",
    "lastName": "value",
    "gender": "value",
    "birthday": "value",
    "height": "value",
    "weight": "value"
}
```

### Response:

```json
{
    "person": {
        "birthday": "value",
        "firstName": "value",
        "lastName": "value",
        "gender": "value",
        "weight": "value",
        "height": "value"
    },
    "user": {
        "email": "value",
        "username": "value"
    }
}
```