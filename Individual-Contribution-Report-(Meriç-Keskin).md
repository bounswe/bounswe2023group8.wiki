### Issues Related to the Practice Application
* [#130](https://github.com/bounswe/bounswe2023group8/issues/130): Described the feature I'm going to implement, their views, endpoints, and the external API that I used.
* [#153](https://github.com/bounswe/bounswe2023group8/issues/153): Issue for writing this wiki page.

### External API
I utilized the AccuWeather API. This API allows receiving the forecast information of locations.

I used two URI's:
- City search URI to get location key of given city: http://dataservice.accuweather.com/locations/v1/cities/search?apikey={apikey}&q={cityName}
- Daily forecast URI to get the forecast information of given location key: http://dataservice.accuweather.com/forecasts/v1/daily/1day/{locationKey}?apikey={apikey}&metric=true

If you would like to learn more about the API, you can visit this [link](https://developer.accuweather.com/apis).

### API Functions
I have created 2 functions, including one GET request and one POST request. These functions are as follows:

* `createForecast` - POST: This function creates forecast information in database. 

![createForeast](https://github.com/bounswe/bounswe2023group8/assets/88164767/8d188b4f-5adb-4e48-a38b-44ae3a023422)

* `getAll` - GET: This function allows users to see all forecast information at database.

![getAll](https://github.com/bounswe/bounswe2023group8/assets/88164767/1a3dc450-f809-4dcb-ae04-0e2faf8547df)

### Sample Calls
POST Forecast:

![post_req](https://github.com/bounswe/bounswe2023group8/assets/88164767/ff045233-daef-42f7-a48b-e309fa7b749f)

GET All Forecast:

![get_8081_req](https://github.com/bounswe/bounswe2023group8/assets/88164767/94b6045b-793a-4b83-8be0-a017d1d6dbb6)

![get_8081_res](https://github.com/bounswe/bounswe2023group8/assets/88164767/c665647c-0455-4301-9aa6-2fdb4db724e4)

EXTERNAL API: 

![get_req](https://github.com/bounswe/bounswe2023group8/assets/88164767/95d493e9-0ba8-4cd5-bcce-10921811acc7)

![get_res_1](https://github.com/bounswe/bounswe2023group8/assets/88164767/9055d0f6-b1ee-4ea0-99f5-5ed2eeee2381)

### Challenges
It was really difficult for me to do this project. In a short time we are expected to learn and use both back-end and front-end programming accurately. I knew about front-end as I work part-time as a iOS developer, but even that is quite different when upcoming to new front-end tools. I probably couldn't have done it without the help of my teammates and many of my teammates were having worse times. I felt pretty inadequate and stressed because not only there is a responsibility to my teammates, but it is frustrating to try to use something that I don't have any idea about. Even though I learned in the way, I wish there was more support in the course so that we do not regret spending this much time in this course.
