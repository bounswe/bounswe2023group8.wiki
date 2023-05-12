# Individual Contribution Report - Orkun Kılıç

### Issues Related to the Practice Application
* [#129](https://github.com/bounswe/bounswe2023group8/issues/129): Issue related to the implementation

### External API
The [IP Address](https://ipapi.co/json/) API is used. This API provides details about the callers IP and location.

### API Functions
I have created 3 endpoints for my internal API.

* `createIP` - POST: This endpoint saves the data that user sends and it expects the data to be in an appropriate format like (IP, Country, City).

* `getAllIPs` - GET: This endpoint gets all the saved IPS with all the details.

* `getDetailsByIP` - GET: This endpoint returns Country and City for a saved IP.

### Sample Calls

I send a GET request to the IP API through user's frontend. This request allow me to retrieve users data into my React application

Example return value:
<img width="536" alt="Screenshot 2023-05-12 at 20 51 46" src="https://github.com/bounswe/bounswe2023group8/assets/29154729/b7628c1c-f3e5-47b8-91f5-f9cd57e3212e">


### Challenges
It was easy to create frontend and backend. Frontend must be more clean and well-constructed but right now it is in MVP format.