### Issues Related to the Practice Application
* [#137](https://github.com/bounswe/bounswe2023group8/issues/137): Described the functionalities I'm going to implement, their views, endpoints, model and steps to my overall task.
* [#149](https://github.com/bounswe/bounswe2023group8/issues/149): Issue for writing this wiki page.

### External API
I utilized the Numbers API. This API allows retrieving fun facts about numbers.

To make the API call, I used the following URI: http://numbersapi.com/${num}.

If you would like to learn more about the API, you can visit this [link](http://numbersapi.com/#42).

### API Functions
I have created 2 functions, including one GET request and one POST request. These functions are as follows:

* `updateSearchCount` - POST: This function increments searched numbers search count every time that number is searched. 

![updateSearchCount](https://github.com/bounswe/bounswe2023group8/assets/110811440/d465c3de-ec18-4602-998d-fc1fcbd3c649)

* `getMaxSearchedNumber` - GET: This function allows users to see most searched number.

![getMaxSearchedNumber](https://github.com/bounswe/bounswe2023group8/assets/110811440/3085778d-33b6-43c2-9702-ae2c1246d987)

### Sample Calls
* updateSearchCount

![saveNumbers](https://github.com/bounswe/bounswe2023group8/assets/110811440/bc3e8a4f-688a-4765-85b9-42526bfab83e)

![searchedPayload](https://github.com/bounswe/bounswe2023group8/assets/110811440/d0ee8fed-5994-42ec-b1a9-bf066fa80fd6)


* getMaxSearchedNumber

![getmax](https://github.com/bounswe/bounswe2023group8/assets/110811440/1994fbd0-2648-4691-a20b-80f5cd4b1b07)

![maxResponse](https://github.com/bounswe/bounswe2023group8/assets/110811440/78e6e9a7-6e1e-4187-978e-fba57a90d6f6)


### Challenges
Since I was not familiar with spring boot framework, it was a big challenge but also an opportunity for me to learn. I tried to do my best work.