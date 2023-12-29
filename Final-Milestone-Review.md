**Prepared by:** 

Furkan Özçelik

Hasan Baki Küçükçakıroğlu

Bahadır Gezer

Meriç Keskin

Sude Konyalıoğlu

Begüm Yivli

Bahri Alabey

Ömer Faruk Çelik

Enes Yıldız

Egemen Kaplan

**Video**:  [Web Info Aggregator - Demo](https://youtu.be/B0VO3WRjnZE?si=CYTf5N7-UgaxMt-z)

# Executive Summary

BunchUp is a web aggregation application which aims to collaboratively save and organize nodes from the Internet. The application solves the problem of bookmarking that it is scattered and dies away after a while. In our team we focused to ease this process of saving nodes of the Internet and tried to make it fun.

We have implemented annotations to our project by the ability to add extra comments to spot descriptions. This way users can interact better and emphasize the things they want to better.

Our product’s design is made beforehand the implementation, this made the implementation easier and let us see the lacks of our project clearer. The designs were also helped building a easy-to-read organization.

Our project is deployed on an EC2 machine.

# Final release notes

Our annotation server uses a different url for its endpoints.

- In the web application, the host url for annotation requests were hard-coded in the code. Thats why, when we closed our EC2 machine and restarted it before writing the report, annotation endpoints were not working. In order for them to work, you need to find 4 or 5 occurrences of this host url and change the IP part of these urls to the url you will see in the .env file. (Don’t forget the :80/wia suffix)
- Due to the same underlying reasons, the previous IP address, 18.192.100.93:80, utilized for API calls within the mobile application, needs to be updated to 3.79.231.219:80 across five distinct instances within the mobile code.

# Management

One of the most important lessons we have learned was in Milestone 2, we now avoid making changes to our project at the last minute. We renamed Interest Area and Post to Bunch and Spot, which is more original and purposeful, but sometimes we confused the name in our own documentation, so we could have made this change earlier. We changed the mock-up designs in the middle of the semester, there was a risk that we couldn't deliver the functions on time, but we did, so we have a platform that is more aesthetic and provides a better user experience. Apart from that, we have always valued customer feedback and implemented them in the next milestones.

<h1>Status of Deliverables</h1>

Deliverable | Status | Notes
-- | -- | --
Final Project Team Report | Delivered / Complete |  
Individual Contributions | Delivered / Complete |  
All design documents | Delivered / Complete |  
Software release in GitHub | Delivered / Complete |  
Video | Delivered / Complete | 

 
<h1>Requirements Coverage</h1>

Requirement ID | Name | Status | Notes
-- | -- | -- | --
1 | Functional Requirements |   |  
1.1 | - User Requirements |   |  
1.1.1 | - Registration and Login | Completed |  
1.1.1.1 | - Guests shall be able to register... | Completed |  
1.1.1.2 | - Users shall be able to login... | Completed |  
1.1.2 | - Account |   |  
1.1.2.1 | - Guests shall verify their account... | Completed |  
1.1.2.2 | - Delete account | Completed |  
1.1.2.3 | - Update account |   |  
1.1.2.3.1 | - Change passwords and other account information | Completed |  
1.1.2.3.2 | - Users shall not be able to change their username, email address, and birthday. | Completed |  
1.1.2.5 | - Users shall have control over privacy settings of IAs. | Completed |  
1.1.3 | - User-to-User Interactions |   |  
1.1.3.1 | - View other users' profiles... | Completed |  
1.1.3.2 | - Follow other users on the platform. | Completed |  
1.1.3.3 | - Vote on other users based on their profile, behavior, and activity... | Completed |  
1.1.4 | - User-to-Platform Interactions |   |  
1.1.4.1 | - Posts |   |  
1.1.4.1.1 | - Creating a post in an IA by providing a title, a main link... | Completed |  
1.1.4.1.2 | - Editing fields of their own post. | Completed |  
1.1.4.1.3 | - Commenting on a post. | Completed |  
1.1.4.1.4 | - Down/Upvoting a post. | Completed |  
1.1.4.1.5 | - Reporting inappropriate posts to IA moderators. | Completed |  
1.1.4.1.6 | - Annotating any post in order to give more detailed information about certain parts of these posts. | Completed |  
1.1.4.1.7 | - Suggesting additional tags to posts created by other users. | Completed |  
1.1.4.2 | - Interest Areas |   |  
1.1.4.2.1 | - Creating an interest area by providing a title, tags... | Completed |  
1.1.4.2.2 | - Editing fields of interest areas... | Completed |  
1.1.4.2.3 | - Following other IAs. | Completed |  
1.1.4.2.4 | - Joining private IAs. | Completed |  
1.1.4.2.5 | - Creating posts in interest areas... | Completed |  
1.1.4.2.6 | - Suggesting additional tags to IAs created by other users. | Completed |  
1.1.4.2.7 | - Reporting inappropriate IAs to System Administrators. | Completed |  
1.1.4.2.8 | - Managing roles of other users in their own interest areas. | Not completed |  
1.2 | System Requirements |   |  
1.2.1 | - Content |   |  
1.2.1.1 | - Post |   |  
1.2.1.1.1 | - Shall have an IA. | Completed |  
1.2.1.1.2 | - Shall have a title. | Completed |  
1.2.1.1.3 | - Shall have a main body... | Completed |  
1.2.1.1.4 | - Shall contain required relevant metadata... | Completed |  
1.2.1.1.5 | - Shall contain optional relevant metadata... | Completed |  
1.2.1.1.6 | - Shall have comments, upvotes, and downvotes. | Completed |  
1.2.1.1.7 | - Shall specify its purpose by labels. | Completed |  
1.2.1.2 | - Interest Areas (IA) |   |  
1.2.1.2.1 | - Shall consist of posts created by their users or posts created within their nested IAs. | Completed |  
1.2.1.2.2 | - Shall be able to consist of a collection of other IAs. | Completed |  
1.2.1.2.3 | - Shall obtain at least one semantic label(tag) during their creation. | Completed |  
1.2.1.2.4 | - Shall have a "Recommended IAs" section... | Not completed |  
1.2.1.2.5 | - Offers various access levels...(public, private, personal) | Completed |  
1.2.1.3 | - Home Page |   |  
1.2.1.3.1 | - Displaying recent posts from followed interest areas and users. | Completed |  
1.2.1.3.2 | - Suggesting new posts and interest areas... | Not completed |  
1.2.1.4 | - Annotations |   |  
1.2.1.4.1 | - Annotations shall have the W3C Web Annotation Data Model. | Completed |  
1.2.1.4.2 | - Annotations shall appear in form of... | Completed |  
1.2.1.4.3 | - Annotations shall appear in form of a highlight made on the annotated text without displaying any extra content. | Completed |  
1.2.1.4.4 | - Annotations shall only be placed on Post main bodies. | Completed |  
1.2.2 | - Search and Filtering |   |  
1.2.2.1 | - The system shall allow users to search for posts, users, and IAs. | Completed |  
1.2.2.2 | - The system shall enable post filtering by interest areas, date, location, and other metadata. | Not completed |  
1.2.2.3 | - The system shall enable the user to sort search results by relevance, date, and popularity. | 2/3 Completed | sort by relevance is missing
1.2.2.4 | - The system shall allow public and private IAs to be searchable. | Completed |  
1.2.3 | - Labeling |   |  
1.2.3.1 | - Tags |   |  
1.2.3.1.1 | - The system shall utilize Wikidata API for semantic labelig. | Completed |  
1.2.3.1.2 | - Each tag shall each tag shall be able to display more semantically related tags… | Not completed |  
1.2.3.1.3 | - The system shall facilitate post and IA searching by tags | Completed | However it is not semantic search
1.2.3.1.5 | - Tags shall allow users to find interest areas and posts. | Completed |  
1.2.3.2 | - Reputation system |   |  
1.2.3.2.1 | - The system shall allow users to vote on other users… | Completed |  
1.2.3.2.2 | - Votes shall represent either positive or negative quality… | Completed |  
1.2.3.2.3 | - The system shall assign badges to users... | Completed |  
1.2.4 | - Reporting and Moderation |   |  
1.2.4.1 | - Moderation Dashboard |   |  
1.2.4.1.1 | - Removing inappropriate posts from the IA. | Not completed |  
1.2.4.1.2 | - To warn users that create such inappropriate posts... | %50 Completed | backend completed
1.2.4.1.3 | - Banning users from the IA. | Not completed |  
1.2.4.1.4 | - Reporting issues to System Administrators... | %50 Completed | backend completed
1.2.4.2 | - Administration Dashboard |   |  
1.2.4.2.1 | - Removing inappropriate posts or IAs from the platform. | %50 Completed | backend completed
1.2.4.2.2 | - Warning users that create such inappropriate posts... | %50 Completed | backend completed
1.2.4.2.3 | - Banning users from the platform. | %50 Completed | backend completed
1.2.5 | - Account Management |   |  
1.2.5.1 | - All account information should be deleted when a user's account is deleted. | Completed |  
1.2.5.2 | - All private IAs created by deleted account should be deleted. | Completed. | We don’t delete private and public interest areas since customer wanted so. We only delete personal interest areas.
1.2.5.3 | - Public posts, comments, … of deleted account shall remain visible on the platform. | Completed |  
1.2.5.4 | - The system shall not allow creating more than one account with the same email address. | Completed |  
1.2.5.5 | - The system shall check the birthday of a user during the access to age-restricted content | Completed |  
2 | Non-Functional Requirements |   |  
2.1 | - Platforms |   |  
2.1.1 | - Application shall be available for Web and Android platforms. | Completed | It is also available for IOS.
2.1.2 | - The web version of the application shall be compatible with common browsers. | Completed |  
2.1.3 | - The Android version of the application shall be compatible with Android 5.0 and higher. | Completed |  
2.2 | - Security |   |  
2.2.1 | - User authorization information shall be encrypted. | Completed | 256 bit encryption
2.2.2 | - The application shall implement strong password requirements... | Not completed |  
2.3 | - Privacy and Ethical Considerations |   |  
2.3.1 | - The platform shall protect personal information and contact information... | Completed |  
2.3.2 | - The application shall have a concrete "Community Guidelines"... | Not completed | We have privacy policy but not community guidelines
2.4 | - Restricted Content |   |  
2.4.1 | - Adult content should have age restrictions. | Completed | No automatic adult content tagging(it is kinda big tech level) but user can tag content as adult content.
2.4.2 | - Application shall not contain criminal content and gore. | Completed | No automatic mechanism(it is kinda big tech level) but content can be deleted by administrators.

## API

### [API Documentation](https://documenter.getpostman.com/view/30817138/2s9YRGy9fA)

Explore our API through the comprehensive documentation available on Postman. You'll find details on endpoints, request and response formats, and example API calls.

#### Example API Calls

1. [**Creates a New Interest Area**](https://universal-satellite-753680.postman.co/workspace/CMPE452~6823a577-d1e8-4625-87da-3ff282a38b25/request/30817138-36c3af98-2f0c-4329-871a-f0c836d0901d?action=share&creator=30817138&ctx=documentation&active-environment=30817138-2547cf0a-0e1a-4c69-97f3-3ed95acb6fb1)
   - **Endpoint:** `{{host}}/v1/interest-area`
   - **Method:** POST
   - **Required Fields for Request Body:**
     - `accessLevel`: 0 | 1 | 2 (public | private | personal)
     - `title`: String
     - `description`: String
     - `nestedInterestAreas`: Array<Long>
     - `wikiTags`: Array<String>
   - **[Example Request](https://universal-satellite-753680.postman.co/workspace/CMPE452~6823a577-d1e8-4625-87da-3ff282a38b25/request/30817138-36c3af98-2f0c-4329-871a-f0c836d0901d?action=share&creator=30817138&ctx=documentation&active-environment=30817138-2547cf0a-0e1a-4c69-97f3-3ed95acb6fb1)**

2. [**Creates a New Post**](https://universal-satellite-753680.postman.co/workspace/CMPE452~6823a577-d1e8-4625-87da-3ff282a38b25/request/30817138-54247ea1-476f-4271-83cb-241207aae836?action=share&creator=30817138&ctx=documentation&active-environment=30817138-2547cf0a-0e1a-4c69-97f3-3ed95acb6fb1)
   - **Endpoint:** `{{host}}/v1/post`
   - **Method:** POST
   - **Required Fields for Request Body:**
     - `interestAreaId`: Long
     - `sourceLink`: String
     - `title`: String
     - `wikiTags`: String
     - `label`: 0 | 1 | 2 | 3 | 4 (documentation | learning | news | research | discussion)
     - `content`: String
     - `isAgeRestricted`: Boolean
     - `GeoLocation`: Object(latitude: Float, longitude: Float, address: String)
   - **[Example Request](https://universal-satellite-753680.postman.co/workspace/CMPE452~6823a577-d1e8-4625-87da-3ff282a38b25/request/30817138-54247ea1-476f-4271-83cb-241207aae836?action=share&creator=30817138&ctx=documentation&active-environment=30817138-2547cf0a-0e1a-4c69-97f3-3ed95acb6fb1)**

3. [**Gets Interest Area's Posts**](https://universal-satellite-753680.postman.co/workspace/CMPE452~6823a577-d1e8-4625-87da-3ff282a38b25/request/30817138-c49363b2-639f-4e2e-8cf3-7c1b3e9af0e8?action=share&creator=30817138&ctx=documentation&active-environment=30817138-2547cf0a-0e1a-4c69-97f3-3ed95acb6fb1)
   - **Endpoint:** `{{host}}/v1/interest-area/:interestAreaId/posts`
   - **Method:** GET
   - **Required Parameters:**
     - `interestAreaId`: Long
   - **[Example Request](https://universal-satellite-753680.postman.co/workspace/CMPE452~6823a577-d1e8-4625-87da-3ff282a38b25/request/30817138-c49363b2-639f-4e2e-8cf3-7c1b3e9af0e8?action=share&creator=30817138&ctx=documentation&active-environment=30817138-2547cf0a-0e1a-4c69-97f3-3ed95acb6fb1)**

   All three requests require a valid JWT token for security. Include the token in the "Authorization" header as a "Bearer" token. Set the `{{host}}` field to "3.79.231.219/api," the current EC2 instance host URL. If you have Postman installed, run all three example requests by right-clicking the Postman folder `examples` and selecting "Run Folder." 

## User Interface / User Experience

## Mobile

- Member
    - Opening Page
        - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/opening)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 13 38](https://github.com/bounswe/bounswe2023group8/assets/88164767/5de3af39-ea1a-4f13-b3fa-f331abe93959)

    - Authentication Pages
        - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/authentication)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 13 44](https://github.com/bounswe/bounswe2023group8/assets/88164767/fc247e01-c04c-47b9-898a-6a6421bcd3ad)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 13 47](https://github.com/bounswe/bounswe2023group8/assets/88164767/fae9d386-d835-4760-b945-f2b318781891)

    - Home Page
        - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/home)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 15 47](https://github.com/bounswe/bounswe2023group8/assets/88164767/fd031e33-7e37-4bb4-8d08-6c0b6dc5ea22)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 15 56](https://github.com/bounswe/bounswe2023group8/assets/88164767/88af5aac-7de9-418f-a587-292fce8db194)

    - Profile Page
        - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/profile)
        - Owner
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 16 07](https://github.com/bounswe/bounswe2023group8/assets/88164767/006a471b-32ae-4c2c-a01d-7b52ea1007e1)

        - User
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 32 18](https://github.com/bounswe/bounswe2023group8/assets/88164767/9a3ddda2-3b46-4ef2-b8c3-50a3eb742fbc)

    - New Spot
        - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/newPost)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 17 59](https://github.com/bounswe/bounswe2023group8/assets/88164767/731f3d9d-db52-4c04-b4d0-376f7787ac1c)

    - Create Bunch
        - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/newIa)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 26 57](https://github.com/bounswe/bounswe2023group8/assets/88164767/90f1e65d-1cc9-474b-a292-9a25a9fc6116)

    - Settings
        - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/settings)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 31 16](https://github.com/bounswe/bounswe2023group8/assets/88164767/fff2fce0-80a0-4c10-a2a5-6cb2dfa8b306)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 31 26](https://github.com/bounswe/bounswe2023group8/assets/88164767/aa26642b-8cf7-4d17-9dac-750375ba8d9d)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 31 32](https://github.com/bounswe/bounswe2023group8/assets/88164767/588fe028-cf9f-47f8-b4b0-a2ee4488fbf2)

    - Spot
        - Details
            - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/post_details)
            - Owner
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 34 16](https://github.com/bounswe/bounswe2023group8/assets/88164767/bf5c735e-1d02-4a54-b172-653e494da8df)

            - User
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 33 57](https://github.com/bounswe/bounswe2023group8/assets/88164767/eb13fa14-7948-4c8a-8fdb-ffd83c5c2e9f)

        - Edit
            - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/editPost)
            - Owner
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 35 13](https://github.com/bounswe/bounswe2023group8/assets/88164767/5f5bef75-e0bb-476f-a479-1b0208291cbe)

    - Bunch
        - Details
            - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/interestArea)
            - Owner
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 50 28](https://github.com/bounswe/bounswe2023group8/assets/88164767/c08d9e8a-6ffe-4d14-80b3-a03339cf54af)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 53 15](https://github.com/bounswe/bounswe2023group8/assets/88164767/209c4117-49fe-4855-91b4-b98279f186be)


            - User
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 52 01](https://github.com/bounswe/bounswe2023group8/assets/88164767/903a54c7-3e95-4fc0-bf90-7550c37b995c)
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 53 33](https://github.com/bounswe/bounswe2023group8/assets/88164767/d76abb5a-532c-4560-a796-616903813ea8)

        - Edit
            - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/editIA)
            - Owner
![Simulator Screenshot - BunchUp - 2023-12-29 at 21 51 31](https://github.com/bounswe/bounswe2023group8/assets/88164767/f04ad826-1d4e-4686-ba68-5fc7c499d746)

- Visitor
    - Explore Page
        - [Code](https://github.com/bounswe/bounswe2023group8/tree/main/app/mobile/lib/modules/visitor_explore)
![Simulator Screenshot - BunchUp - 2023-12-29 at 22 01 15](https://github.com/bounswe/bounswe2023group8/assets/88164767/e1bedfb6-d5fd-4e85-a34f-ae2f3838c6dd)

## Web

### Opening Page
- [Opening Page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/OpeningPage/index.tsx), [Topbar](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Layout/Topbar/Topbar.tsx), [Sidebar](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Layout/Sidebar/Sidebar.tsx)
<img width="1347" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/8e6ad290-0fd0-4ca1-9a21-7feabaa39750">

### Authentication Modals
- [Login Modal](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Login/LoginModal.tsx)
<img width="1336" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/daa05d0c-718e-41df-93b7-aa717d0b61a0">

- [Signup Modal](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Register/RegisterModal.tsx)
<img width="675" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/4200ce2f-c137-4bfd-b855-c9cf59ac2427">

- [Forgot Password Modal](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/ForgotPassword/ForgotPasswordModal.tsx)
<img width="886" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/dc9919e6-b411-44fe-8910-e0d6a6beee52">


### Home Page
- [Home Page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/TimelineHomePage/index.tsx), [Post Preview Card](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Post/PostSmallPreview/PostPreviewCard.tsx)
<img width="1373" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/dfbdb0f2-6e93-4042-96f9-713747ecd4a7">

### Profile Page
- [Profile Page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/ProfilePage/index.tsx), [Profile Header](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/ProfileHeader/ProfileHeader.tsx), [Small Interest Area Card](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/InterestArea/InterestAreaCard.tsx)
- Owner of the profile
<img width="1517" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/e728305a-3f00-41f4-90e6-7117accbd1a4">

- [Profile Picture Upload Modal](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/ProfileHeader/PictureUploadModal.tsx)
<img width="840" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/4e2636d1-9770-4888-a714-c8ad323a3687">

- [Follower Modal](https://github.com/bounswe/bounswe2023group8/tree/main/app/web/src/components/Follow/Follower)
<img width="830" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/afdb6559-c8e1-4d06-9e45-f6a43a975f83">

- [Following Modal](https://github.com/bounswe/bounswe2023group8/tree/main/app/web/src/components/Follow/Following), 
<img width="806" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/8908aeb9-b56a-4ead-a791-7ae37d88ce02">

- Other Users
<img width="1497" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/b7d54c23-97a7-407b-a06b-91d8f4707e7a">

- Other Users Following Modal
<img width="711" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/6d954ced-02ca-4bda-850d-9d731de1e34e">


### Settings Page
- [Settings View](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/SettingsPage/index.tsx)
<img width="1461" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/7284e83f-0d43-4131-8b1c-ee8d93a13060">

### Search Page
- [Search View](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/SearchResult/index.tsx)
<img width="1445" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/a37b9b49-d72b-4451-a2a6-656d17225718">

### Spot Page
- [Spot Page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/PostViewPage/index.tsx), [Detailed Post Card](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Post/DetailedPostCard.tsx), [Comment](https://github.com/bounswe/bounswe2023group8/tree/main/app/web/src/components/Comment), [Location View Modal](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Geolocation/LocationViewer.tsx), [Suggest Tag](https://github.com/bounswe/bounswe2023group8/tree/main/app/web/src/components/SuggestTags)
- Owner
<img width="1448" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/532402ec-9232-4411-a3af-de347a4f69ee">

- Owner looking at Suggested Tags (same in bunch page as well)
<img width="692" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/14426e61-7246-4639-ba56-a80ff0050f54">

- Other Users
<img width="1440" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/fa72608c-600d-440a-8f71-8d64dd325815">

- Other User Suggesting Tags (same in bunch page as well)
<img width="699" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/8ee576a5-74e9-4e4c-bf02-5dfbf33253d2">

### Spot Create/Edit
- [Create Page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/PostCreatePage/index.tsx), [Create Card](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Post/Create/PostCreateCard.tsx), [Preview shown on the page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Post/DetailedPostCardPreview.tsx)
<img width="1489" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/2c3e8da3-58b2-4d63-a3e0-891e5aae10f9">

- [Edit Page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/PostUpdatePage/index.tsx)
<img width="1485" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/7b8ceb0c-44eb-4dc2-9d7e-e4fc83dc9055">

- [Location Picker Modal](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/Geolocation/LocationPicker.tsx)
<img width="797" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/6a4bb557-2022-4b84-aaf3-b3f59d3cf786">



### Bunch Page
- [Bunch View Page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/InterestAreaViewPage/index.tsx),

- Owner
<img width="1561" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/7bb485f3-f45d-4564-9ed1-9d84afa083c0">

- Owner looking at follow requests
<img width="512" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/5edd5737-7f60-4597-abfc-baa296aedc03">

- Other User
<img width="1561" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/328faee0-d353-49bf-99ee-f3ebda652910">

- Other User trying to look at a private bunch without enough access level
<img width="1572" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/2c2ba1a4-2812-4afc-878a-7b3d5bc3df55">


### Create Bunch
- [Bunch Create Page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/InterestAreaCreatePage/index.tsx), [Bunch Create Card](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/components/InterestArea/InterestAreaCreateCard.tsx)
<img width="1411" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/cf74a658-c5e8-4bc9-8185-78be2ea058ad">

### Edit Bunch
- [Bunch Edit Page](https://github.com/bounswe/bounswe2023group8/blob/main/app/web/src/pages/InterestAreaUpdatePage/index.tsx)
<img width="1422" alt="image" src="https://github.com/bounswe/bounswe2023group8/assets/22966868/d02ded8c-8960-4fbc-b7d1-a41588e14b91">


# Annotations

### Frontend

In the frontend side, everyone can annotate spots and see other users' annotations.
When annotations are visible users might mess up with annotations, so we require users to hide other annotations first by clicking a button. Then user should highlight the section of text which she wants to highlight, then from the input field on the right hand side of screen she can complete this annotation by providing body. Then user can choose to display other annotations again.

On the right hand side of the screen there is a dropdown to filter annotations by users, we included this because otherwise there might be too many annotations in a popular post.
Below that dropdown, there is a search bar, from this bar user can filter by input, this search is done by string matching(considering lowercase-uppercase) search input to target or body of annotation.

We also considered case of conflicting annotations, for example assume there is an annotation on 0-5 range and 0-15 range of a text, we simply merge that range while highlighting and if user hovers over that area, on the right hand side(on sidebar) we display annotations that belong to that merged annotation region. 

The annotations are not editable/removable. Users can't annotate images.

### Mobile

On the mobile side, everything is more or less the same as the web part. 

### **Annotation Web Server**

The server architecture is designed as a standalone system, complete with its own application layer and database, in compliance with the W3C recommendations for web annotations. 

### **Compliance Status**

**Server Architecture**

Our Web Annotation Server is made to operate autonomously, with a dedicated application and database. This design choice aligns with the W3C's guidelines for a robust and self-sufficient annotation ecosystem.

**JSON-LD Implementation**

Our server exclusively processes requests and responses formatted in JSON-LD (JSON Linked Data). Any request without the proper headers are not processed. 

**Annotation Containers, Annotations and Requests**

The server's implementation of annotation containers, annotations and requests is in line with W3C’s model. The URLs, request bodies, and headers are in line with the standards.

**Response Fields**

Responses from our sever are structured in the JSON-LD format. All necessary fields are present as required by W3C. Our response format ensures that our annotations provide the necessary information in a structured and understandable manner.

**Target Implementation**

For the 'target' component of our annotations, we have chosen to only implement the TextualBody type targets. This decision was made to focus our annotations on text-based resources, allowing for ease of development. This restriction did not restrict the potential of the application, since the use of other resources other than text is minimal, and practically does not require the addition of annotations. 

Please check the `/annotation` folder in our Postman API documentation for further investigation and example API calls and responses. 

# Scenario

**Main User:** Bahri

**Sub User:** Begüm

Bahri is planning to go to Italy for his master's education.

- He enters "Italy" in the search bar and discovers Begüm’s “Traveling Europe Bunch.”
- He follows the bunch.

A post titled "**Toss a coin to your fountain!**" spotted by Enes catches Bahri's attention. He comments under it, inquiring about directions to the Trevi Fountain.

- Bahri suggests some new tags to Begüm for the “Travelling Europe” bunch, adding an “Italy TAG.”

He then creates a new PRIVATE Bunch titled “Masters in Europe,” which includes sub-bunches:

- Learning Italian
- Travelling in Europe

Within the "Masters in Europe" bunch, Bahri finds and shares a valuable link:

- [[Top Universities for Computer Science & Information Systems](https://www.topuniversities.com/university-subject-rankings/computer-science-information-systems)](https://www.topuniversities.com/university-subject-rankings/computer-science-information-systems)
- He notes that this website is comprehensive, offering lists of top schools for master's education in CS (Computer Science), and includes information on scholarships.

Bahri annotates "CS" as an abbreviation for "Computer Science."

Begüm checks her “Traveling Europe Bunch” and sees the tag suggestion made by Bahri, which she accepts.

- She searches for "master" in the search bar and finds Bahri’s “Masters in Europe Bunch.”
- She sends a follow request, which Bahri accepts.

Begüm then reviews the spots in the “Masters in Europe” bunch:

- She comments under the spot and
- Annotates “scholarship” as: *"A grant or payment made to support a student's education, awarded on the basis of academic or other achievement."*

# Use and Maintenance

## Project Artifacts

- **Manuals**
    - [User Manual](https://github.com/bounswe/bounswe2023group8/wiki/User-Manual)
    - System Manual
- [Software Requirements Specification](https://github.com/bounswe/bounswe2023group8/wiki/Requirements)
- **Software Design Documents**
    - [Sequence Diagrams](https://www.figma.com/file/W9AyOlGrUhcS1MW4OR9U0n/Sequence-Diagrams?type=whiteboard&node-id=0%3A1&t=lV1aWRwj2H8ZE09J-1)
    - [Class Diagrams](https://www.figma.com/file/xRDJrFl2QWtz4lgKIpNHH8/Class-Diagrams?type=whiteboard&node-id=0%3A1&t=2z9FYU2AOMHl7qaj-1)
    - [Use Case Diagrams](https://www.figma.com/file/SlDeAXly2P1jDTQl2Ug7C7/Use-Cases?type=whiteboard&node-id=0%3A1&t=bTZfrwl2ZTKW5XNk-1)
- **User Scenarios**
- **Mockups** ([Mobile](https://www.figma.com/file/4cbCQzzqZlZw2WI0fn5QZX/Mockups?type=design&node-id=1010-667&mode=design&t=jW9eNkUJtSfYFneE-0) / [Web](https://www.figma.com/file/4cbCQzzqZlZw2WI0fn5QZX/Mockups?type=design&node-id=811-2&mode=design&t=jW9eNkUJtSfYFneE-0))
- **Research**
  
  The integration of the W3C Web Annotation Data Model into our platform has brought substantial contributions. The incorporation of annotations has enriched our posts, adding valuable context to the content and enhancing user understanding. Users have contributed by introducing unique descriptions and keyword groups, further enriching the content with different perspectives. This collaboration has led to a dynamic and comprehensive platform experience, reflecting the collective knowledge and insights of our user community.

  Through group research, we determined that using Java Spring on the backend, React with TypeScript on the frontend, and Flutter for mobile development was the most suitable choice for our project. These technologies were selected for their adaptability and effectiveness, as well as our team members' background knowledge.

  We conducted API research to add geolocation to our spots and decided on the Google Maps API. Its ease of use and detailed location information have added another sophisticated feature to our platform. Users can select the relevant location when creating a spot, providing more detailed information to the platform.

  Additionally, we researched and used wiki tags in our platform. Wiki tags help organize content, making it easier for users to find what they're looking for, enhancing the accessibility of relevant content when searched with a keyword.

- [Project Plan](https://github.com/bounswe/bounswe2023group8/wiki/Project-Plan)
- **Unit Test Reports** (Not completed)

## Software

### Dockerization and Deployment

- All items are under the same host thanks to proxy.
    - Hostname: [http://bunchup.com.tr/](http://bunchup.com.tr/) or [3.79.231.219](http://3.79.231.219)
    - API: [http://bunchup.com.tr/api](http://bunchup.com.tr/api) or [3.79.231.219/api](http://3.79.231.219/api)
    - Annotation API: [http://bunchup.com.tr/wia](http://bunchup.com.tr/wia) or [3.79.231.219/wia](http://3.79.231.219/wia)
- Released. [Go to release.](https://github.com/bounswe/bounswe2023group8/releases/tag/final-submission-g8)
- All instructions for building are provided in the build description and project report.
    - Relevant private information (such as environment variables, passwords, etc.) is provided in the "secret" folder in milestone deliverables. Build instructions explain how to use this folder.

### Build and Deployment Instructions

**Pre-requisites**

- Docker
- Docker-Compose
- Git

**Pre-build**
1. **Clone the Repository**
    
    ```
    git clone <https://github.com/bounswe/bounswe2023group8.git>
    ```
    
2. **Database Environment Configuration** (Required)
Navigate to the root directory:
    
    ```
    cd bounswe2023group8/app
    ```
    
    Create a .env.annotation-db file and populate it with the values provided in the `annotation-db` file, which is located in the 'secrets' folder of the deliverables uploaded to Moodle.
    
3. **Database Environment Configuration** (Required)
Navigate to the root directory:
    
    ```
    cd bounswe2023group8/app
    ```
    
    Create a .env.enigma-db file and populate it with the values provided in the `enigma-db` file, which is located in the 'secrets' folder of the deliverables uploaded to Moodle.
    
4. **Backend Environment Configuration** (Required)
Navigate to enigma directory:
    
    ```
    cd bounswe2023group8/app/backend/enigma
    ```
    
    Create a .env file and populate it with the values provided in the `enigma-server` file, which is located in the 'secrets' folder of the deliverables uploaded to Moodle.
    
5. **Backend Environment Configuration** (Required)
Navigate to the annotation directory:
    
    ```
    cd bounswe2023group8/app/backend/annotation
    ```
    
    Create a .env file and populate it with the values provided in the `annotation-server` file, which is located in the 'secrets' folder of the deliverables uploaded to Moodle.
    
6. **Frontend Environment Configuration** (Required)
Navigate to the web directory and modify the `.env.development` file:
    
    ```
    cd bounswe2023group8/app/web
    ```
    
    Replace IP of the `REACT_APP_BACKEND_API_URL`with the IP of the host machine. (localhost if in local environment)
    

**Build steps**

1. **Navigate to App Directory**
    
    ```
    cd bounswe2023group8/app
    ```
    
2. **Start Services with Docker-Compose**
    
    ```
    docker-compose up
    ```
    

If you encounter any issues in determining the correct values, please contact @bakikucukcakiroglu to obtain a valid .env file.

After running the above steps, your application should be up and running. You can send requests to 80 port of the host machine. Make sure to check any logs for potential issues during startup.

### Mobile Application Manual

**System Requirements:**

- **Operating System**: Windows (7 SP1 or later), macOS (10.12.0 or later), Linux (64-bit) or Android Device
- **Disk Space**: 2.8 GB for Windows, 4.5 GB for macOS, and 2.8 GB for Linux
- **Tools**: Android Studio for APK on the emulator, Xcode for iOS version on the simulator

### Running APK on your Android Device:

- Allow Chrome to install unknown apps by going to **Settings** > **Apps** > **Menu** > **Special access** > **Install unknown apps**.
- Install a file manager (such as Cx File Explorer or File Manager) so that you can find the APK file after you download it to your phone.
- Download the APK file from [here](https://github.com/bounswe/bounswe2023group8/releases/download/final-submission-g8/app-release.apk) and open it to install it. Alternatively, transfer the APK Installer from your computer using USB.

### Running App on Computer:

### Installation Instructions:

### Flutter SDK Installation:

1. **Download Flutter**: Visit the [Flutter website](https://flutter.dev/) and download the latest stable release suitable for your operating system.
2. **Extract the Zip File**: Extract the downloaded file to a location on your computer.
3. **Add Flutter to PATH (Windows)**:
    - From the Start search bar, type 'env' and select 'Edit the system environment variables.'
    - Click 'Environment Variables...'
    - Under 'System Variables', select 'Path' and click 'Edit...'
    - Click 'New' and add the path to the 'bin' folder in the Flutter directory.
4. **Run `flutter doctor`**: Open a terminal or command prompt and run `flutter doctor` to verify the Flutter installation and to identify any missing dependencies.

### Running on Emulator/Simulator:

### Emulator Setup (Android Studio):

1. **Download Android Studio**: Install Android Studio from the official website.
2. **Launch Android Studio** and navigate to `Tools > AVD Manager`.
3. **Create a Virtual Device**: Click on `+ Create Virtual Device`, select a device definition, and follow the prompts to create an Android emulator.
4. **Run the Emulator**: Start the emulator by clicking on the play button next to the created device in the AVD Manager.

### iOS Simulator Setup:

1. **Install Xcode**: Download and install Xcode from the Mac App Store.
2. **Open Xcode**: Accept the license agreement and install any necessary components.
3. **Open the iOS Simulator**: Launch Xcode, then go to `Xcode > Open Developer Tool > Simulator`.

### Set Up the Development Environment

Choose an IDE: Select an Integrated Development Environment (IDE) such as Visual Studio Code (VS Code), Android Studio, Xcode, etc. Download and install the IDE of your choice.

Integrate with Flutter: If you're using VS Code, install the Flutter and Dart extensions to make your IDE Flutter-ready.

### Clone the Project

Open a Terminal or Command Prompt.

Get the Clone URL: Get the clone URL for the project repository from a source like GitHub.

Navigate to a Desired Folder: Navigate to the directory where you want to store the project on your computer.

Clone the Project: Use the following command to clone the project:

git clone https://github.com/bounswe/bounswe2023group8.git

Step 4: Install Dependencies

Move to the Project Directory: Use the Terminal or Command Prompt to navigate to the project's root directory.

Install Dependencies: Run the following command to install the project's dependencies:

flutter pub get

### Usage:

- Once your simulator/emulator is ready: In the terminal, navigate to your Flutter project directory `/mobile` and execute `flutter run` to launch the app
- Once the application is installed on the emulator/device, interact with it as you would with any other mobile application.
- Use the emulator/simulator controls to simulate touch, gestures, and other interactions as needed for testing the application.

Remember, Flutter offers a rich set of documentation and resources that can further assist with troubleshooting.

During the development process, our team rigorously tested our application on a range of devices to ensure its compatibility and performance. At the same time we verified and validated the user and system manuals.

The devices used for testing include:

- MacBook Air M1
- 2 x MacBook Pro M1
- HP Spectre
- iPhone X
- iPhone XS
- iPhone 14
- iPhone 15
- Oppo Reno 2Z
- Google Pixel 4a

### Real Database Data (The data for at least 100 realistic posts)

Exported real database data is uploaded to drive. [[Go to drive.](https://drive.google.com/drive/folders/1LsgyaHMSg42Pe6fd1U-l8Fj35JXGEoTj?usp=sharing)](https://drive.google.com/drive/folders/1LsgyaHMSg42Pe6fd1U-l8Fj35JXGEoTj?usp=sharing)

# Individual Report

- [Bahadır Gezer - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/Bahadır-Gezer-%E2%80%90-Final-Milestone)
- [Bahri Alabey - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/Bahri-Alabey-%E2%80%90-Final-Milestone-Individual-Contribution-Report)
- [Begüm Yivli - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/Beg%C3%BCm-Yivli-%E2%80%90-Individual-Final-Milestone-Report)
- [Egemen Kaplan - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/Egemen-Kaplan-%E2%80%90-Individual-Final-Milestone-Report)
- [Enes Yıldız - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/Enes-Y%C4%B1ld%C4%B1z-%E2%80%90-Final-Milestone)
- [Hasan Baki Küçükçakıroğlu - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/Hasan-Baki-K%C3%BC%C3%A7%C3%BCk%C3%A7ak%C4%B1ro%C4%9Flu-%E2%80%90-Final-Milestone)
- [İbrahim Furkan Özçelik - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/%C4%B0brahim-Furkan-%C3%96z%C3%A7elik-%E2%80%90-Individual-Final-Milestone-Report)
- [Meriç Keskin - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/Meri%C3%A7-Keskin-Individual-Contribution-Report-for-Final-Milestone)
- [Sude Konyalıoğlu - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/Sude-Konyal%C4%B1o%C4%9Flu-%E2%80%90-Individual-Final-Milestone-Report)
- [Ömer Faruk Çelik - Final Milestone](https://github.com/bounswe/bounswe2023group8/wiki/%C3%96mer-Faruk-%C3%87elik-%E2%80%90-Final-Milestone)
