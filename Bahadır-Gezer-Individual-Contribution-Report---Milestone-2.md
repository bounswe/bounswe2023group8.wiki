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
* [Fix Merge Request Overwritten Code](https://github.com/bounswe/bounswe2023group8/issues/174)
  - [Related Pull Request](https://github.com/bounswe/bounswe2023group8/issues/175)
* [Add Unit Tests to Stock Controller](https://github.com/bounswe/bounswe2023group8/issues/174#issuecomment-1546265486)
  - [Related Pull Request](https://github.com/bounswe/bounswe2023group8/pull/177) 

##  External API

I used the Alpha Vantage API for my Stock Project. 

*** 

### alphavantage.co/query

#### GET
#### Quote Endpoint 

A lightweight alternative to the time series APIs, this service returns the price and volume information for a token of your choice.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| function | param | GLOBAL_QUOTE | Yes | string |
| symbol | param | The symbol of the global token of your choice. | Yes | string |
| apikey | param | You API key. | Yes | string |

##### Responses

[Example Response 1](https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=IBM&apikey=demo),
[Example Response 2](https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=300135.SHZ&apikey=demo).

*** 

### alphavantage.co/query

#### GET
#### Search Endpoint 

The Search Endpoint returns the best-matching symbols and market information based on keywords of your choice. The search results also contain match scores that provide you with the full flexibility to develop your own search and filtering logic.

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| function | param | SYMBOL_SEARCH | Yes | string |
| symbol | param | The symbol of the global token of your choice. | Yes | string |
| apikey | param | You API key. | Yes | string |

##### Responses

[Example Response 1](https://www.alphavantage.co/query?function=SYMBOL_SEARCH&keywords=tesco&apikey=demo),
[Example Response 2](https://www.alphavantage.co/query?function=SYMBOL_SEARCH&keywords=tencent&apikey=demo),
[Example Response 3](https://www.alphavantage.co/query?function=SYMBOL_SEARCH&keywords=BA&apikey=demo).

## Backend API 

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

## Sample Calls

You can check out the `StocksAPI - Bahadir` folder in our Postman API Collection Documentation, which includes detailed sample (example) requests and responses. The folder includes 4 endpoints. These are endpoints in the Practice App spring backend application. To check out the codes for each endpoint, search the endpoint indexes in the project files. For example if you search for `S3` in our source code, you will find the code for `S3: Search All Stock Data By Keyword`. 

[Postman Documentation](https://documenter.getpostman.com/view/27173951/2s93ecwAS8)

## Unit Tests

Certainly! Here are the descriptions for the tests that have been written:

1. `testGetEveryStockData`: This test verifies the behavior of the `getEveryStockData` endpoint in the `StockController`. It mocks the `findEveryStock` method of the `StockService` to return a list of `StockDto`. It then calls the endpoint and asserts that the response status code is `HttpStatus.OK` and the response body matches the expected list of `StockDto`.

2. `testGetEveryStockDataEmptyList`: This test verifies the behavior of the `getEveryStockData` endpoint when the list of `StockDto` is empty. It mocks the `findEveryStock` method of the `StockService` to return an empty list. It calls the endpoint and asserts that the response status code is `HttpStatus.NO_CONTENT` and the response body is `null`.

3. `testGetStockByIdLatest`: This test verifies the behavior of the `getStockById` endpoint when requesting the latest stock data. It mocks the `findLatestStockBySymbol` method of the `StockService` to return a `StockDto`. It calls the endpoint with the `latest` parameter set to `true` and asserts that the response status code is `HttpStatus.OK` and the response body matches the expected `StockDto`.

4. `testGetStockByIdNotLatest`: This test verifies the behavior of the `getStockById` endpoint when requesting stock data that is not the latest. It mocks the `findStockBySymbol` method of the `StockService` to return a `StockDto`. It calls the endpoint with the `latest` parameter set to `false` and asserts that the response status code is `HttpStatus.OK` and the response body matches the expected `StockDto`.

5. `testGetStockByIdNotFound`: This test verifies the behavior of the `getStockById` endpoint when the requested stock data is not found. It mocks the `findLatestStockBySymbol` method of the `StockService` to return `null`. It calls the endpoint and asserts that the response status code is `HttpStatus.NOT_FOUND` and the response body is `null`.

6. `testSearchStock`: This test verifies the behavior of the `searchStock` endpoint. It mocks the `searchStockData` method of the `StockService` to return a map of stock symbols and corresponding lists of `StockDto`. It calls the endpoint with a keyword and asserts that the response status code is `HttpStatus.OK` and the response body matches the expected map of stock data.

7. `testSearchStockNoContent`: This test verifies the behavior of the `searchStock` endpoint when no stock data is found. It mocks the `searchStockData` method of the `StockService` to return an empty map. It calls the endpoint with a keyword and asserts that the response status code is `HttpStatus.NO_CONTENT` and the response body is an empty map.

8. `testAutocompleteStockInfo`: This test verifies the behavior of the `autocompleteStockInfo` endpoint. It mocks the `autoComplete` method of the `StockService` to return a list of `StockAutocompleteInfoDto`. It calls the endpoint with a keyword and asserts that the response status code is `HttpStatus.OK` and the response body matches the expected list of `StockAutocompleteInfoDto`.

9. `testAutocompleteStockInfoNoContent`: This test verifies the behavior of the `autocompleteStockInfo` endpoint when no autocomplete information is found. It mocks the `autoComplete` method of the `StockService` to return an empty list. It calls the endpoint with a keyword and asserts that the response status code is `HttpStatus.NO_CONTENT` and the response body is an empty list.

## Template Project

<img align="right" alt="" src="https://github.com/bounswe/bounswe2023group8/assets/70794329/08ec6831-1804-4a7a-b233-df5089b33058" height="400" />

I developed a highly beneficial template demo project within the Spring Boot backend segment. This project served as a reference for our team members, providing them with readily available template code that significantly aided their backend development process.

The template project comprises two essential entities: Post and User. Each entity is accompanied by its corresponding repository, model, DTO (Data Transfer Object), service, and controller layer codes. To facilitate data storage, the template project utilizes a local H2 database to store information related to Post and User.

Within the template project, I implemented a total of 12 internal API endpoints. These endpoints are diligently documented in [Postman](https://documenter.getpostman.com/view/27173951/2s93ecwAS8#d40b8b2b-6642-4075-b62b-e33e51ffbe16), conveniently organized under the `demo` folder. Both in Postman and in the source code, each endpoint is thoroughly indexed for easy reference.

Furthermore, the entities within the template project make effective use of JPA mapping features, optimizing the interaction between the application and the database. This comprehensive template project has proven to be an invaluable resource, empowering our team members to accelerate their backend development by providing them with a solid foundation to build upon.


## Challenges Faced

The frontend part of the project was very challenging for me. I've never written React, and my experience with JavaScript is limited. Although, I breezed through the backend part, I got stuck while implementing the frontend. My lack of front-end knowledge actually caused my Stock feature to forgo some of its features. So much so that its name has changed to StocksAPI, from PortfolioAPI. Originally I wanted a portfolio management system with different users, portfolios, and stocks. However I realized that I didn't want to try to write this in React. 


