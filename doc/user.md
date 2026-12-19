# User API spec

## Register user

Endpoint : POST /api/users

Request Body :

```json
{
  "username": "balmon",
  "password": "rahasia",
  "name": "balmon exp"
}
```

Response Body (Success) :

```json
{
  "data": {
    "username": "balmon",
    "name": "balmon exp"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "username must not blank, ..."
}
```

## Login user

ndpoint : POST /api/login

Request Body :

```json
{
  "username": "balmon",
  "password": "rahasia"
}
```

Response Body (Success) :

```json
{
  "data": {
    "username": "balmon",
    "name": "balmon exp",
    "token": "uuid"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "username or password wrong, ..."
}
```

## Get user

Endpoint : GET /api/users/current

Request Header :

- X-API-TOKEN : token

Response Body (Success) :

```json
{
  "data": {
    "username": "balmon",
    "name": "balmon exp"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "unauthorized, ..."
}
```

## Update user

Endpoint : PATCH /api/users/current

Request Header :

- X-API-TOKEN : token

Request Body :

```json
{
  "password": "rahasia", // tidak wajib
  "name": "balmon exp" // tidak wajib
}
```

Response Body (Success) :

```json
{
  "data": {
    "username": "balmon",
    "name": "balmon exp"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "unauthorized, ..."
}
```

## Logout user

Endpoint : DELETE /api/users/current

Request Header :

- X-API-TOKEN : token

Response Body (Success) :

```json
{
  "data": "ok"
}
```

Response Body (Failed):

```json
{
  "errors": "unauthorized, ..."
}
```
