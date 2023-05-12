# Individual Contribution Report (Egemen Kaplan)

### Overview
While using the feature, user can place a marker on the Google Map, which will return a list of addresses available around the coordinates of the marker. Then, the user can select one of these addresses and submit it under a title. Later, the user can access these stored addresses by doing a search by title.

### Issues Related to the Practice Application
* [#126](https://github.com/bounswe/bounswe2023group8/issues/126): Gave an overall description of the API and UI I was going to implement.
* [#158](https://github.com/bounswe/bounswe2023group8/issues/158): Issue for creating this wiki page.

### External API and Packages
I utilized 2 different APIs from Google Maps Platform in order to receive the information I needed for this feature.

In order to place the map on the page and receive coordinates(latitude, longitude) data from a marker, I used the [@react-google-maps/api](https://www.npmjs.com/package/@react-google-maps/api) package. This package did most of the heavy lifting for creating the React component that displays the map and interacting with it. It also makes the external API call to [Maps Javascript API](https://developers.google.com/maps/documentation/javascript/overview) by itself to return me the coordinate data.

In order to receive addresses available around the coordinate data, I used the [reverse coding endpoint](https://developers.google.com/maps/documentation/geocoding/requests-reverse-geocoding) endpoint of Maps Geocoding API, which has the URL : https://maps.googleapis.com/maps/api/geocode

### API Functions
I created two GET and one POST endpoints on the server side.

#### `createLocation` - POST: 
This endpoint allows users to save a location along with an address, coordinates(latitude, longitude) and a title. It has the following mapping when the server is running on local: http://localhost:8081/api/location

Request Body Sample:

<img width="279" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/127a4a55-59b4-48fa-a45b-2a8875f03cf1">

Request Headers Sample:

<img width="379" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/12e624c7-3152-435a-b5de-44b606ce8560">

Response Headers Sample: Upon successful creation, response header includes a path to the created object. In this example we can see the ID of the created object at the end of the path: http://localhost:8081/api/location/47

<img width="573" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/720a400f-e3f8-4801-86d8-4ac4f9215df2">

#### `getLocationsByTitle` - GET: 
This endpoint returns saved locations based on the title under which they were saved. It has the following mapping when it runs on local: http://localhost:8081/api/location/{title}

Sample Request URL: http://localhost:8081/api/location/Mock%20Title

Sample Response Headers: 

<img width="557" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/7f69ad6f-24ab-4e43-967a-f70983b25f4b">

Sample Response Body: 

<img width="614" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/87468411-354a-45b8-871f-980d73e91358">

#### `getCountByTitle` - GET:
This endpoint returns how many locations are saved under a title. It has the following mapping when it is running on local: http://localhost:8081/api/location/{title}/count 

Sample Request URL: http://localhost:8081/api/location/mock%20title2/count

Sample Response Body: 

<img width="355" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/6aefdf74-32bd-46b8-8fa8-f6d12e642cb1">

Sample Response Header:

<img width="540" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/16075251-1550-40ea-93ea-88c09428f725">

### Unit Tests

In my feature, there are 3 API endpoints, meaning 3 controller functions, and 3 service layer functions that correspond to these controller functions respectively. My goal with unit functions was to make sure that each function can be tested without any outside influence while I simulate the parts where these functions are supposed to receive information from or return information to the outside. As an example this code can be reviewed as such: 

<img width="1169" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/03112786-5e1b-47aa-a94d-46cb23577d41">


* "mockLocationJson" and "mockLocation" variables at lines 42 and 43 are supposed to be the data coming from the request body and service layer respectively during the runtime of the controller function `createLocation`.
* Line 51 makes it so that when the service layer is supposed to be accessed during the controller's flow, service layer is not activated but the controller will still receive "mockLocation" variable as needed. 
* Lines 54 and 59 simulate the POST request made to the endpoint and we access the response from the controller at line 61. 
* Finally at lines 63 and 65, we compare the data from this response with the values we expect from this endpoint. If all goes well, this particular controller function is tested without running any other part of the controller.


### Challenges
I could say that most of our group members had hard time getting into the project. Bahadır, Baki and I had to teach most of our friends how to write their parts of the project and we could see how hard it can be to do full-stack development when someone doesn't know neither front-end nor back-end. This also made organizing as a group harder.
