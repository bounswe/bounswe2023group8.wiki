##  Issues Related to the Practice Application
* [Dockerization of Practice-App #171](https://github.com/bounswe/bounswe2023group8/issues/171): We worked on dockerization of our app, since i had past experience i took lead on creating docker image.
* [Review Pull Requests #166](https://github.com/bounswe/bounswe2023group8/issues/166): I worked on most of conflicts since i knew resolving conflicts via github UI, most of conflicts happened due to package-lock.json file.
* [New feature for Practice App: Translator #128](https://github.com/bounswe/bounswe2023group8/issues/128): My feature revolves around translation, i used AWS Translate API.

##  External API
I used AWS Translate API as the external API. I chose this API because it uses ML algorithms for translation.
I created an AWS translate object to call functions of this API.
* listLanguages: This function lists all languages AWS Translate API covers.
* translateText: This function translates given text from source language to target language.

### API Functions
I have created 2 API functions, including GET and POST requests, i didnt create delete since i am keeping all old data and finding similar datas among them. These functions are as follows:

1. createTranslate - POST(/api/translate/all) : Takes a string as a param and returns all related entities. 
2. getAll - GET(/api/translate) : Takes a string id as a param and returns the entity with that id.
 
<img width="625" alt="Screenshot_2" src="https://github.com/bounswe/bounswe2023group8/assets/45850661/c41a3b3a-abd8-4ebf-9a21-3e4db9527718">
<img width="637" alt="Screenshot_3" src="https://github.com/bounswe/bounswe2023group8/assets/45850661/eb5c9773-296a-4e5a-aaef-5ceed3d2209b">

### Challenges
I was not familiar with spring boot also i had experiences with docker in the past but it was a challenge still. Working in a large group lead to a lot of conflicts that was another challenge