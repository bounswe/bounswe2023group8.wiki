##  Issues Related to the Practice Application


##  External API



## Back-end API Documentation for Stock Project

These are the endpoints used in the stock project for the my frontend. Each documentation includes a description, HTTP details, and example template responses for the endpoint. 

***

### /api/stock/all

#### GET

**S1:** Get all stock data in the database.

##### Responses

##### **Code: 200**
```
[
  {
    "id": 0,
    "symbol": "string",
    "tradingDay": "2023-05-12T18:40:03.695Z",
    "open": 0,
    "high": 0,
    "low": 0,
    "close": 0,
    "price": 0,
    "volume": 0
  }
]
```

##### **Code: 409** 
```
{
  "code": 0,
  "status": "100 CONTINUE",
  "errorId": "string",
  "timestamp": "2023-05-12T18:34:10.199Z",
  "message": "string",
  "errors": {},
  "debugMessage": "string",
  "path": "string"
}
```

***

### /api/stock/{stockId}

#### POST
**S2:** Get stock data by stock symbol. First searches the database, if not found, then searches the API.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| stockId | path |  | Yes | string |
| latest | query |  | No | boolean |

##### Responses

##### **Code: 200**
```
{
  "id": 0,
  "symbol": "string",
  "tradingDay": "2023-05-12T18:43:34.916Z",
  "open": 0,
  "high": 0,
  "low": 0,
  "close": 0,
  "price": 0,
  "volume": 0
}
```

##### **Code: 409** 
```
{
  "code": 0,
  "status": "100 CONTINUE",
  "errorId": "string",
  "timestamp": "2023-05-12T18:34:10.199Z",
  "message": "string",
  "errors": {},
  "debugMessage": "string",
  "path": "string"
}
```

***

### /api/stock/search

#### GET
**S3:** Search stock data from the database by keyword. Groups the results by stock symbol. A stock symbol can have multiple results, with different dates.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| keyword | query |  | Yes | string |

##### Responses

##### **Code: 200**
```{
  "additionalProp1": [
    {
      "id": 0,
      "symbol": "string",
      "tradingDay": "2023-05-12T18:34:10.192Z",
      "open": 0,
      "high": 0,
      "low": 0,
      "close": 0,
      "price": 0,
      "volume": 0
    }
  ],
  "additionalProp2": [
    {
      "id": 0,
      "symbol": "string",
      "tradingDay": "2023-05-12T18:34:10.192Z",
      "open": 0,
      "high": 0,
      "low": 0,
      "close": 0,
      "price": 0,
      "volume": 0
    }
  ],
  "additionalProp3": [
    {
      "id": 0,
      "symbol": "string",
      "tradingDay": "2023-05-12T18:34:10.192Z",
      "open": 0,
      "high": 0,
      "low": 0,
      "close": 0,
      "price": 0,
      "volume": 0
    }
  ]
}
```

##### **Code: 409** 
```
{
  "code": 0,
  "status": "100 CONTINUE",
  "errorId": "string",
  "timestamp": "2023-05-12T18:34:10.199Z",
  "message": "string",
  "errors": {},
  "debugMessage": "string",
  "path": "string"
}
```

***

### /api/stock/autocomplete

#### GET

**S4:** Auto complete stock symbol and company name by keyword. Searches the database first, if not found, then searches the API.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| keyword | query |  | Yes | string |

##### Responses

##### **Code: 200**
```
[
  {
    "symbol": "string",
    "name": "string"
  }
]
```

##### **Code: 409** 
```
{
  "code": 0,
  "status": "100 CONTINUE",
  "errorId": "string",
  "timestamp": "2023-05-12T18:34:10.199Z",
  "message": "string",
  "errors": {},
  "debugMessage": "string",
  "path": "string"
}
```
