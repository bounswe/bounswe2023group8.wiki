# Bahadır Gezer - Milestone 2 Report Section

### Issues: 
* [Create Backend Project](https://github.com/bounswe/bounswe2023group8/issues/115)
* [Open Branches for Development](https://github.com/bounswe/bounswe2023group8/issues/116)
* [Add Template Spring Boot Code](https://github.com/bounswe/bounswe2023group8/issues/117)
* [Create Branching Policy Guideline](https://github.com/bounswe/bounswe2023group8/issues/119)
* [Add New Repository Labels for Project Development](https://github.com/bounswe/bounswe2023group8/issues/120)
* [Meeting 10 Notes](https://github.com/bounswe/bounswe2023group8/issues/121)
* [Add Branching and Version Control Guideline Page](https://github.com/bounswe/bounswe2023group8/issues/122)
  - [Related Wiki Page](https://github.com/bounswe/bounswe2023group8/wiki/Branching-Model)
* [Add Global Exception Control to Backend Project](https://github.com/bounswe/bounswe2023group8/issues/125)
  - [Related Pull Request](https://github.com/bounswe/bounswe2023group8/pull/140)
* [Configure Swagger API Documentation for the Backend](https://github.com/bounswe/bounswe2023group8/issues/141)
  - [Related Pull Request](https://github.com/bounswe/bounswe2023group8/pull/143)
* [Add Stocks Feature Endpoints to the Backend](https://github.com/bounswe/bounswe2023group8/issues/144)
  - [Related Pull Request](https://github.com/bounswe/bounswe2023group8/pull/147)
* [Add Stocks Feature Frontend React Code](https://github.com/bounswe/bounswe2023group8/issues/159)
  - [Related Pull Request](https://github.com/bounswe/bounswe2023group8/pull/160)
* [Create Individual Contribution Report](https://github.com/bounswe/bounswe2023group8/issues/161)

### Pull Requests: 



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
