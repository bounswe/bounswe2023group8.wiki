### Issues Related to the Practice Application
* [#136](https://github.com/bounswe/bounswe2023group8/issues/136): Created an API endpoint for viewing stock prices in real time.
* [#167](https://github.com/bounswe/bounswe2023group8/issues/167): Created individual contribution report.

### External API
I utilized an API for Stocks. It retrieves stock prices entered by user and allows user to star stocks for their personal use.

To make the API call, I used the following URI: https://api.polygon.io/v2/aggs/ticker/${stock}/range/1/day/2023-01-09/2023-01-09?apiKey=zU5yH0bOuEGYnRBpqCxeRiuAAljoU_Rr.


### API Functions
I have created 3 functions, consisting 2 GET and 1 POST functions. These functions are as follows:

* `getStockPrice` - GET: This functions shows the current price of the inputted stock. 

<img width="737" alt="Screenshot 2023-05-12 at 22 31 19" src="https://github.com/bounswe/bounswe2023group8/assets/61426414/66000d36-5a31-444e-8957-8ad171c2040b">

* `addStarStock` - POST: This function allows users to add selected stocks to stars.

<img width="723" alt="Screenshot 2023-05-12 at 22 31 42" src="https://github.com/bounswe/bounswe2023group8/assets/61426414/231bd332-5b5d-4042-abeb-9059db1ecee1">

* `getAllStarStocks` - GET: This function allows users to return their all starred stocks.

<img width="699" alt="Screenshot 2023-05-12 at 22 31 59" src="https://github.com/bounswe/bounswe2023group8/assets/61426414/5e26e45d-a72d-40b2-a440-f2ec7975fe77">


### Sample Calls
* Returns all of the starred stocks of user whose id is 1:

http://localhost:8081/api/stock/star/all?userId=1

* Returns stock prices of AAPL in real time:

http://localhost:8081/api/stock/search/AAPL

(I could not use Postman due to problems I could not solve so I could not upload images about call examples.)

### Challenges
I was not familiar with Spring, React or API implementations or tools yet I did my best.