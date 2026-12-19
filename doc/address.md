# Address API Spec

## Create Address

Endpoint: POST/api/contacts/:idContacts/addresses

Request Header :

- X-API-TOKEN: token

Request Body :

```json
{
  "street": "Jalan",
  "city": "kota",
  "province": "provinsi",
  "country": "country",
  "postal_code": "11111"
}
```

Response Body (Success):

```json
{
  "data": {
    "id": 1,
    "street": "Jalan",
    "city": "kota",
    "province": "provinsi",
    "country": "country",
    "postal_code": "11111"
  }
}
```

Response Body (Failed):

```json
{
  "errors": "postal_code is required, ..."
}
```

## Get Address

Endpoint: GET /api/contacts/:idContacts/addresses/:idAddress

Request Header :

- X-API-TOKEN: token

Response Body (Success):

```json
{
  "data": {
    "id": 1,
    "street": "Jalan",
    "city": "kota",
    "province": "provinsi",
    "country": "country",
    "postal_code": "11111"
  }
}
```

Response Body (Fialed):

```json
{
  "errors": "address is not found, ..."
}
```

## Update Address

Endpoint: PUT /api/contacts/:idContacts/addresses/:idAddress

Request Header :

- X-API-TOKEN: token

Request Body :

```json
{
  "street": "Jalan",
  "city": "kota",
  "province": "provinsi",
  "country": "country",
  "postal_code": "11111"
}
```

Response Body (Success):

```json
{
  "data": {
    "id": 1,
    "street": "Jalan",
    "city": "kota",
    "province": "provinsi",
    "country": "country",
    "postal_code": "11111"
  }
}
```

Response Body (Fialed):

```json
{
  "errors": "postal_code is not found, ..."
}
```

## Remove Address

Endpoint: DELETE /api/contacts/:idContacts/addresses/:idAddress

Request Header :

- X-API-TOKEN: token

Response Body (Success):

```json
{
  "data": "ok"
}
```

Response Body (Fialed):

```json
{
  "errors": "address is not found, ..."
}
```

## List Address

Endpoint: GET /api/contacts/:idContacts/addresses/

Request Header :

- X-API-TOKEN: token

Response Body (Success):

```json
{
  "data": [
    {
      "id": 1,
      "street": "Jalan",
      "city": "kota",
      "province": "provinsi",
      "country": "country",
      "postal_code": "11111"
    },
    {
      "id": 2,
      "street": "Jalan",
      "city": "kota",
      "province": "provinsi",
      "country": "country",
      "postal_code": "11111"
    }
  ]
}
```

Response Body (Fialed):

```json
{
  "errors": "Contact is not found, ..."
}
```
