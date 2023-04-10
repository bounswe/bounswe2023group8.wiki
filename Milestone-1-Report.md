<details><summary><h3>Software Requirement Specification</h3></summary>

## Glossary
   * IA: Interest Area
   * API: Application Programming Interface
   * GDPR: General Data Protection Regulation
   * KVKK: Turkish Personal Data Protection Law
   * W3C: World Wide Web Consortium

### Visitor Types
   * **Guest**: Visitors without a verified account. They can only explore public IAs on the platform.
   * **Registered User**: Visitors with verified accounts. They will be referred to as "Users" throughout this document.
   * **System Administrator**: Site administrative users which have access to administrative dashboard. 

### Content Types
   * **Post**: Main entities that users create when they want to save links. 
   * **Interest Area(IA)**: Main container of posts on the platform. Users create IAs in order to categorize their posts and share them with other users on the platform should they desire.

You can find more details about these under item "1.2.1 Content"


## 1. Functional Requirements
   <details open ><summary><h3>1.1 User Requirements</h3></summary>

   * <h4>1.1.1 Registration and Login </h4>

      * 1.1.1.1 Guests : 
         * 1.1.1.1.1 Shall be able to register using an email and password.
         * 1.1.1.1.2 Should be able to register using a social media account.
      * 1.1.1.2 Users shall be able to:
         * 1.1.1.2.1 Login. 
         * 1.1.1.2.2 Logout.
         * 1.1.1.2.3 Reset their passwords.

   * <h4>1.1.2 Account</h4>

      * 1.1.2.1 Guests shall verify their account via email before they can be considered as users.
      * 1.1.2.2 Users shall be able to delete their accounts.
      * 1.1.2.3 Users shall be able to update some of the account information.
         * 1.1.2.3.1 Users shall be able to change passwords, phone numbers and email addresses.
         * 1.1.2.3.2 Users shall not be able to change their username and birthday.
      * 1.1.2.4 Users should be able to link their accounts to social media profiles.
      * 1.1.2.5 Users shall have control over their own privacy settings such that profiles, posts and IAs may have public, private and invite-only options.
    
   * <h4>1.1.3 User-to-User Interactions</h4>

      Users shall be able to:
      * 1.1.3.1 View other users profiles' and see their publicly viewable data such as their public posts(posts they created in public IAs), names of their public and invite-only IAs, users that they follow and tags that they are interested in.
      * 1.1.3.2 Follow other users on the platform.
      * 1.1.3.3 Vote on other users based on their merits. (See "1.2.3.2 Reputation system")

   * <h4>1.1.4 User-to-Platform Interactions</h4>

      Users shall be able to interact with the platform via:

      * 1.1.4.1 Posts: (See "1.2.1.1 Posts")
         * 1.1.4.1.1 Creating a post by providing a title, a main link that this post refers to, a description, tags defined by [Wikidata](https://www.wikidata.org/), original source of the provided link, publication date, geolocation of the subject in accordance with [W3C Recommendation standards](https://www.w3.org/TR/geolocation/), fact-checking status, and purpose of the post.
         * 1.1.4.1.2 Editing fields of a post.
         * 1.1.4.1.3 Commenting on a post.
         * 1.1.4.1.4 Down/Upvoting a post.
         * 1.1.4.1.5 Reporting inappropriate posts to IA moderators. (See "1.1.4.2.8" for more info in Moderators)
         * 1.1.4.1.6 Annotating their own posts in order to give more detailed information about certain parts of these posts (See "1.2.1.4 Annotations")
         * 1.1.4.1.7 Suggesting additional tags to posts created by other users.

      * 1.1.4.2 Interest Areas: (See "1.2.1.2 Interest Areas")
         * 1.1.4.2.1 Creating an interest area by providing a title, tags defined by [Wikidata](https://www.wikidata.org/) to describe the focus of the IA, the IA's access levels (See item "1.2.1.2.5" about access levels), and the set of IAs that the new IA will consist of in case the new IA is a collection of other IAs.
         * 1.1.4.2.2 Editing fields of interest area.
         * 1.1.4.2.3 Following interest areas.
         * 1.1.4.2.4 Joining invite-only interest areas. (See item "1.2.1.2.5" about access levels)
            * Users shall be able to request to join an invite-only interest area.
         * 1.1.4.2.5 Creating posts in interest areas. 
         * 1.1.4.2.6 Suggesting additional tags to IAs created by other users.
         * 1.1.4.2.7 Following interest areas.
         * 1.1.4.2.8 Reporting inappropriate IAs to System Administrators.
         * 1.1.4.2.9 Managing roles of other users in their own interest areas. Every role in the role hierarchy below shall have the permissions of all the roles below itself:
            * Owner: Only the owner of the IA shall have this role. Only an owner shall be able to manage roles of other users within that IA.
            * Moderator: Moderators shall moderate the content and the behavior of the users within an IA. They shall have access to the moderator dashboard which grants certain abilities within that particular IA, explained more in detail under item "1.2.4.1"
            * Creator: Creators in an IA shall be able to create new posts within that IA.
            * Consumer: Consumers in an IA shall be able to interact with the posts or the IA in every way possible explained under items "1.1.4.1" and "1.1.4.2" except creating new posts.

      
   </details>
   <details open ><summary><h3>1.2 System Requirements</h3></summary>

   * <h4>1.2.1 Content</h4>

     System shall have a certain structure of content and content containers as follows:
     * 1.2.1.1 Post
        * 1.2.1.1.1 Shall have a title
        * 1.2.1.1.2 Shall have a main body that consists of only a main non-empty link, that is the target of the post in question, and an optional text for the creator to comment on this target link or describe it.      
        * 1.2.1.1.3 Shall contain required relevant metadata: 
           * At least one semantic label(tag) that utilizes the man tagging system on the platform, which uses [Wikidata](https://www.wikidata.org/) knowledge base (See "1.2.3.1 Tags")  
           * Source - Which source of media does this link originate from?
           * Creator - Either a person(author, photographer etc.) or an entity in accordance with the utilized tagging system.
        * 1.2.1.1.4 Shall contain optional relevant metadata:
           * Geolocation of the subject of the link, which follows the [W3C Recommendation standards](https://www.w3.org/TR/geolocation/).
           * Creation and publication dates
           * Fact-checking status 
        * 1.2.1.1.5 Shall have comments, upvotes, and downvotes.
        * 1.2.1.1.6 Shall specify actions (e.g., documentation, learning, research, news) tied to its purpose.

     * 1.2.1.2 Interest Areas (IA):
        * 1.2.1.2.1 Shall consist of posts created by their users or posts created within their nested IAs.
        * 1.2.1.2.2 Shall be able to consist of a collection of other IAs.(nested)
        * 1.2.1.2.3 Shall obtain at least one semantic label(tag) during their creation. IA tags only show the topic scope of an IA and shall utilize the main tagging system on the platform, which uses [Wikidata](https://www.wikidata.org/) knowledge base (See "1.2.3.1 Tags")
            * Users shall be able to alter the tags of an IA later.
        * 1.2.1.2.4 Shall have a "Recommended IAs" section where it lists other IAs that might interest the user based on their tags.
        * 1.2.1.2.5 Offers various access levels:
            * Public: IAs that are open to anyone that visits the platform, guests and users alike.
            * Private: IAs that are only accessible by their owners.
            * Invite-only: IAs that are fully accessible only to the users who have been invited by the IA's owners. 
               * Content of these IAs shall be invisible to the outsiders. 
               * These IAs shall still be discoverable by outsider users either through a search on the platform(based on tags or title search) or through recommendations made by the system under other IAs. 
               * Outsider users shall be able to send request to have full access to these IAs.  

     * 1.2.1.3 Home Page for each user: 
        Each Home Page shall be personalized for its user and shall achieve this by:
        * 1.2.1.3.1 Displaying recent posts from followed interest areas and users.
        * 1.2.1.3.2 Suggesting new posts and interest areas that are relevant to its user based on the users interests. This system shall use the main tagging system to make the semantic connections between the users interests and the suggestions(See "1.2.3.1 Tags") 

     * 1.2.1.4 Annotations</h4>

        * 1.2.1.4.1 Annotations shall have the [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/).
        * 1.2.1.4.2 Annotations shall appear in form of a highlight made on the annotated text without displaying any extra content.
        * 1.2.1.4.3 Annotations shall display a pop-up over the highlighted areas upon user interaction and only then provide its contents within this pop-up.
   
  * <h4>1.2.2 Search and Filtering</h4>

     * 1.2.2.1 The system shall allow users to search for posts, users, and IAs based on semantic labels, metadata, and interest areas.
     * 1.2.2.2 The system shall enable post filtering by interest areas, date, location, and other metadata.
     * 1.2.2.3 The system shall be able to sort search results by relevance, date, and popularity.

   * <h4>1.2.3 Labeling</h4>

     * 1.2.3.1 Tags 
        * 1.2.3.1.1 The system shall utilize [Wikidata](https://www.wikidata.org/) API, in order to implement a semantic labeling mechanism on the platform and this mechanism shall appear in form of tags under each post or IA.
        * 1.2.3.1.2 Upon user interaction, each tag shall be able to display more tags, to which it is semantically related.
        * 1.2.3.1.3 The system shall facilitate post and IA searching based on these tags
        * 1.2.3.1.5 Tags shall allow users to find interest areas, users, and posts related to themselves.

     * 1.2.3.2 Reputation system:
        * 1.2.3.2.1 The system shall allow users to vote on other users based on their qualities and it shall keep record of these votes.
        * 1.2.3.2.2 Votes shall represent either positive or negative side of a quality of the user.
        * 1.2.3.2.3 The system shall assign badges to users depending on how many positive and negative votes they received on a certain quality.
          * A user might be good at fact-checking and receive many positive fact-checker votes from other users. Conversely, a user might do false fact-checks constantly and receive negative fact-checker votes from other users. When the user accumulates enough net positive or negative votes as a fact-checker, the system shall assign them with the badge that represents this good or bad quality.


   * <h4>1.2.4 Reporting and Moderation</h4>
       
     The system shall have two distinct dashboards to review reported content and users.
     * 1.2.4.1 Moderative Dashboard available to IA moderators shall grant abilities for:
        * 1.2.4.1.1 Removing inappropriate posts from the IA temporarily or permanently.
        * 1.2.4.1.2 Warning users that create such inappropriate posts or misbehave under comment sections.
        * 1.2.4.1.3 Banning users from the IA temporarily or permanently.
        * 1.2.4.1.4 Reporting issues to System Administrators in case these issues require actions outside the scope of the Moderative Dashboard.

     * 1.2.4.2 Administrative Dashboard available to System Administrators shall grant abilities for: 
        * 1.2.4.2.1 Removing inappropriate posts or IAs from the platform temporarily or permanently.
        * 1.2.4.2.2 Warning users that create such inappropriate posts or misbehave under comment sections.
        * 1.2.4.2.3 Banning users from the platform temporarily or permanently.
         
   * <h4>1.2.5 Account Management</h4>

      * 1.2.5.1 When a user's account is deleted, all account information including the username, password, phone number and email address shall be deleted from the database.
      * 1.2.5.2 All private IAs created by deleted account shall be deleted along with the posts created in them.
      * 1.2.5.3 Public posts, comments, invite-only IAs, and public IAs created by deleted account shall remain visible on the platform.
      * 1.2.5.4 The system shall not allow creating more than one account with the same email address. The attempt to do so shall prompt a warning.
      * 1.2.5.5 The system shall check the birth day of a user during the access to age-restricted content. This information is immutable after account creation.
      * 1.2.5.6  The system shall log all user authentication attempts and notify users of suspicious login attempts or activity.

   </details>

## 2. Non-Functional Requirements

   * <h4>2.1 Platforms </h4>

      * 2.1.1 Application shall be available for Web and Android platforms.
      * 2.1.2 The web version of the application shall be compatible with commonly used web browsers, including Google Chrome, Mozilla Firefox, and Safari.
      * 2.1.3 The Android version of the application shall be compatible with Android 5.0 and higher.

   * <h4>2.2 Supported Languages </h4>

      * 2.2.1 Application shall support English and Turkish languages.
      * 2.2.2 The application shall provide a language switch option in the user interface, allowing users to switch between supported languages.

   * <h4>2.3 Security </h4>

      * 2.3.1 User authorization information shall be encrypted.
      * 2.3.2 The application shall implement strong password requirements and provide guidance to users on creating secure passwords.

   * <h4>2.4 Privacy and Ethical Considerations </h4>

      * 2.4.1 The platform shall protect personal information and contact information, adherence to copyrights, and licensing considerations; according to [GDPR](https://gdpr-info.eu/)/[KVKK](https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6698&MevzuatTur=1&MevzuatTertip=5) rules.
      * 2.4.2 The application shall have a concrete "Community Guidelines" to bring Users and System Administrators on the same page in terms of appropriate content and behavior allowed on the platform.

   * <h4>2.5 Restricted Content </h4>

      * 2.5.1 Adult content should have age restrictions.
      * 2.5.2 Application shall not contain criminal content and gore.

</details>

<details><summary><h3>Mockups</h3></summary>

Mock-ups of the project are the static representation of the product. They show users and stakeholders how it will look and how it will be used. There are design patterns for every essential page such as logos, icons, fonts, colors and other components that will be used generically throughout the product.

In our project, we used Figma to design the visual impression of the application. There are three main pages in the file that separates assets of the whole product, web designs and mobile designs.

In the Assets page, there are components that are used and may be used again over the whole product. Those components are generic, meaning they may be used by copying to pages and changes on the main component affects all copies, but changes on instances stay discrete. 

In the Web and Mobile pages, we grouped the scenes as OAuth as authorization, Timeline, Search, Profile, Post, Interest Area and Settings. For both web and mobile there are different page designs for member and visitor users. Furthermore, the pop-up views are designed as scenes too, if needed.

***

<details><summary><h3>Web</h3></summary>

### Opening Page
![Opening Page](https://user-images.githubusercontent.com/61244299/230888231-1a36a747-f5a8-4375-a028-9b99a9785b36.png)

### Opening Page - Log In
![Opening Page - Log In](https://user-images.githubusercontent.com/61244299/230888227-599979fc-2322-4267-914e-50cabc49db52.png)

### Opening Page - Sign Up
![Opening Page - Sign Up](https://user-images.githubusercontent.com/61244299/230889402-97eafc17-f16d-471b-bb04-8500b7860683.png)

### Home Page
![Home Page](https://user-images.githubusercontent.com/61244299/230888223-2daa09e1-3e30-4291-8d41-3aa3de5d2d8d.png)

### Explore Page
![Explore Page](https://user-images.githubusercontent.com/61244299/230888221-8e74f0d7-2781-4ade-9753-3022cbe6c8b1.png)

### Profile Page 
![Profile Page](https://user-images.githubusercontent.com/61244299/230888239-8e101468-e5ef-498c-ba72-839aeaccf879.png)

### Profile Page - Followers
![Profile Page - Followers](https://user-images.githubusercontent.com/61244299/230888236-83002099-b91a-45e4-8061-b1369ae401a5.png)

### Profile Page - Following
![Profile Page - Following](https://user-images.githubusercontent.com/61244299/230888238-8e075d18-acb8-4a55-ba4a-b7896b58b6f9.png)

### Post - Member
![Post - Member](https://user-images.githubusercontent.com/61244299/230888232-25ff8219-1a00-4619-8304-e40a6d195741.png)

### Post - Visitor
![Post - Visitor](https://user-images.githubusercontent.com/61244299/230888233-aeeefbdd-47b5-4c45-8995-be8a0f312217.png)

### Create Post
![Create Post](https://user-images.githubusercontent.com/61244299/230888215-73db0ba6-78f6-4aa9-a636-3bba07b9f87d.png)

### Edit Post 
![Edit Post](https://user-images.githubusercontent.com/61244299/230888846-9be0ebad-98ec-48af-aa84-290339db56a9.png)

### Interest Area - Member
![Interest Area - Member](https://user-images.githubusercontent.com/61244299/230888225-71653850-8c6b-43f9-bf0b-1b62b18a1d42.png)

### Interest Area - Visitor
![Interest Area - Visitor](https://user-images.githubusercontent.com/61244299/230888226-408cbecd-9bc4-4a3f-a67a-66860d7251aa.png)

### Create Interest Area
![Create Interest Area](https://user-images.githubusercontent.com/61244299/230888211-37d7ba2a-a3fa-414b-a0b8-b59f14edb126.png)

### Edit Interest Area
![Edit Interest Area](https://user-images.githubusercontent.com/61244299/230888217-bb3f15ab-99ac-4e6e-9a11-39f4e4cd5dfd.png)

### Search Page - Member
![Search Page - Member](https://user-images.githubusercontent.com/61244299/230888241-c4c351ae-bfd9-40db-9493-564861adb900.png)

### Search Page - Visitor
![Search Page - Visitor](https://user-images.githubusercontent.com/61244299/230888242-f229abe4-29ff-40b4-a682-ea066d1f1e18.png)

### Settings Page - Member
![Settings Page - Member](https://user-images.githubusercontent.com/61244299/230888243-0d4f7173-a77b-4b56-bcd7-c891f77388a4.png)

### Settings Page - Visitor
![Settings Page - Visitor](https://user-images.githubusercontent.com/61244299/230888245-9a9b4fec-3198-4c3a-bc7c-ffc9bfd03ce4.png)

</details>

<details><summary><h3>Mobile</h3></summary>

![Create Interest Area](https://user-images.githubusercontent.com/22966868/230892739-081baa51-6e96-405b-a054-615788b3f17d.png)
![Create Post](https://user-images.githubusercontent.com/22966868/230892742-781144fb-f9d6-4435-bda6-54e2a0f6f958.png)
![Edit Interest Area](https://user-images.githubusercontent.com/22966868/230892744-2de83e3c-93de-4395-8fb4-a562e2cf725a.png)
![Edit Post](https://user-images.githubusercontent.com/22966868/230892748-eee3e0c4-fc11-4e62-8a9d-5bad337cfe5b.png)
![Explore Page](https://user-images.githubusercontent.com/22966868/230892750-b2facefd-25ae-472d-943d-51532c593762.png)
![Home Page](https://user-images.githubusercontent.com/22966868/230892756-9f425931-12fd-45cb-bd7b-e179dfb6fc1b.png)
![Interest Area - Member](https://user-images.githubusercontent.com/22966868/230892760-e7245d53-46ae-4fc7-86b8-4fd9ab08d567.png)
![Interest Area - Visitor](https://user-images.githubusercontent.com/22966868/230892763-d1b8058f-8b6d-4967-9430-9212fae6a16e.png)
![Log In Page](https://user-images.githubusercontent.com/22966868/230892765-3b5e6523-3a30-4036-bc42-11bd0435a988.png)
![Opening Page](https://user-images.githubusercontent.com/22966868/230892768-cd5e398b-c9b4-48e5-96e3-8a6c8d4271a9.png)
![Post - Member](https://user-images.githubusercontent.com/22966868/230892770-f77f63b5-eb69-4179-9486-d69ab57eed08.png)
![Post - Visitor](https://user-images.githubusercontent.com/22966868/230892772-4c2f244c-092a-4b53-a62e-5deb962b0092.png)
![Profile Page - Followers](https://user-images.githubusercontent.com/22966868/230892775-d3428f3f-44b2-4079-947b-a8c933743cb4.png)
![Profile Page - Following](https://user-images.githubusercontent.com/22966868/230892779-bf06fd79-c3a2-441f-80c7-83ddbf3369c0.png)
![Profile Page](https://user-images.githubusercontent.com/22966868/230892781-7a2ae882-9412-4f1c-a784-52726e95101f.png)
![Search Page - Member](https://user-images.githubusercontent.com/22966868/230892784-19fdea78-e2c5-40c2-8662-bce48ee868e7.png)
![Search Page - Visitor](https://user-images.githubusercontent.com/22966868/230892789-a779aee5-b4b3-46cb-8bee-e7bc1054f4d1.png)
![Settings - Member](https://user-images.githubusercontent.com/22966868/230892791-9d6a6004-b7a2-48ca-9e2a-6653a9cd28a9.png)
![Settings - Visitor](https://user-images.githubusercontent.com/22966868/230892793-5d907b54-e61f-446a-a87c-37e0de247ce6.png)
![Sign Up Page](https://user-images.githubusercontent.com/22966868/230892795-fbedf18d-9a69-4565-9ccf-c6d982f74aff.png)

### Opening Page
![Opening Page](https://user-images.githubusercontent.com/61244299/230886315-b70900e2-76d4-4532-8557-6a462a7f8aae.png)

### Log In Page
![Log In Page](https://user-images.githubusercontent.com/61244299/230886311-55378494-3d4a-445f-a05a-a32b15b02cd0.png)

### Sign Up Page
![Sign Up Page](https://user-images.githubusercontent.com/61244299/230886332-df7ac948-ec4d-447e-94ca-46a36ca2d5d5.png)

### Home Page
![Home Page](https://user-images.githubusercontent.com/61244299/230886306-7daad8ae-9020-43a2-8cf3-1ba8dfa167c2.png)

### Explore Page
![Explore Page](https://user-images.githubusercontent.com/61244299/230886302-6bf60c89-3a40-4d1c-821d-d42afb7ad66a.png)

### Profile Page
![Profile Page](https://user-images.githubusercontent.com/61244299/230886325-b1c7936f-2a39-4e24-b3f1-98272174513c.png)

### Profile Page - Followers
![Profile Page - Followers](https://user-images.githubusercontent.com/61244299/230886322-fedabbba-5db8-4a6c-80ee-7b2718056144.png)

### Profile Page - Following
![Profile Page - Following](https://user-images.githubusercontent.com/61244299/230886324-e82f2b13-a544-479b-bf6e-12801a509beb.png)

### Post - Member
![Post - Member](https://user-images.githubusercontent.com/61244299/230886317-64c6620b-a60d-46c5-a3ae-14f019fd057e.png)

### Post - Visitor
![Post - Visitor](https://user-images.githubusercontent.com/61244299/230886318-ef8860b3-307e-4b8c-9fed-41e9504fa701.png)

### Create Post
![Create Post](https://user-images.githubusercontent.com/61244299/230886296-2e4336a4-d8b6-4548-906a-0f32d899ecca.png)

### Edit Post
![Edit Post](https://user-images.githubusercontent.com/61244299/230886301-551418b8-8025-4b8b-9ea4-d32814d8d143.png)

### Interest Area - Member
![Interest Area - Member](https://user-images.githubusercontent.com/61244299/230886307-465c3782-4415-4dfc-995a-6c0f9fb13ea9.png)

### Interest Area - Visitor
![Interest Area - Visitor](https://user-images.githubusercontent.com/61244299/230886308-6be5f7c0-d971-42c6-920c-bcfd84080a4d.png)

### Create Interest Area
![Create Interest Area](https://user-images.githubusercontent.com/61244299/230886293-a916bc8f-2f5a-42ab-84a5-a3147fe3e95b.png)

### Edit Interest Area
![Edit Interest Area](https://user-images.githubusercontent.com/61244299/230886299-d547d148-e848-4001-9566-20e04fa37654.png)

### Search Page - Member
![Search Page - Member](https://user-images.githubusercontent.com/61244299/230886326-3c961e0f-47eb-4a1b-8278-f2a808c1391d.png)

### Search Page - Visitor
![Search Page - Visitor](https://user-images.githubusercontent.com/61244299/230886327-676c02a5-dc3e-45eb-b0b1-961e1635e475.png)

### Settings - Member
![Settings - Member](https://user-images.githubusercontent.com/61244299/230886329-6577179c-65bf-4dc1-9d1c-6a543cbc9403.png)

### Settings - Visitor
![Settings - Visitor](https://user-images.githubusercontent.com/61244299/230886330-9e327377-7ff5-4f72-ae10-c714b9e04841.png)

</details>

</details>

<details><summary><h3>Software Design: Use Case Diagram</h3></summary>
The use-case diagram provides a visual representation of the ways in which different types of users interact with our system to complete specific tasks. The diagram highlights four user categories: registered users, guests, moderators and admins, and shows the different paths each group can take to perform particular actions. To illustrate the organization of our system's functionalities, we use three arrows. The "include" arrow connects the base use case to the common portion use case, indicating that the behavior of the included use case is part of the base use case. The "extend" arrow, as the name implies, extends the base use case and adds more features to the system which are actions that are not always used. Lastly, solid arrow connects users with base use cases they can perform. Overall, our use-case diagram serves as a valuable resource for any user to understand the actions required to utilize our application's services.

***

You can see our use case diagram below.

<img width="3933" alt="Use Cases" src="https://user-images.githubusercontent.com/110811440/230789028-4996b000-f469-45b6-858e-9067c992d223.png">

</details>

<details><summary><h3>Software Design: Class Diagram</h3></summary>
The class diagram highlights the system's architecture by enumerating all pertinent classes, their attributes, and methods, as well as illustrating the links and interactions among them. This representation provides a more comprehensive perspective on the system's functionalities in comparison to use-case and sequence diagrams. Our class diagram incorporates four distinct relationship types: Bidirectional Association, Unidirectional Association, Composition Association, and Association Class.

Bidirectional Association arrows represent a two-way relationship between classes, indicating that both classes are aware of each other and can interact with one another. Unidirectional Association arrows, on the other hand, denote a one-way relationship, meaning one class is aware of and can interact with the other, while the other class is not aware of the first class. Composition Association arrows depict a strong connection where the contained object only exists concurrently with the container class. Lastly, the Association Class is a unique relationship that illustrates an association between two classes, while also being a class itself, possessing its own attributes and methods.

By utilizing these relationship types, the class diagram effectively captures the relationships and organization of classes within the system.

<img width="1000" alt="Class Diagrams" src="https://user-images.githubusercontent.com/29154729/230791355-d2d0d366-47e4-4db5-87ee-4bd229f8ac1f.png">

</details>


<details><summary><h3>Sequence Diagram</h3></summary>

We adopted a meticulous approach to the creation of sequence diagrams, ensuring that they were meticulously designed to capture every relevant detail. We also collaboratively shared and assigned tasks among ourselves to ensure that the workload was evenly distributed. In order to facilitate better communication between team members, we made it a point to have regular in-person meetings in addition to virtual discussions. Additionally, we ensured that there was a strong correlation between the class diagrams and the sequence diagrams, taking into account how changes to one diagram could affect the other. Overall, our focus was on creating a comprehensive and cohesive set of diagrams that would accurately represent our system's functionalities and interactions.

[Click here to see sequence diagrams on Figma](https://www.figma.com/file/W9AyOlGrUhcS1MW4OR9U0n/Sequence-Diagrams?node-id=0-1&t=MTcPK5QkK6FpALd5-0)

![Screenshot (28)](https://user-images.githubusercontent.com/123721259/230771402-61620341-5376-4b98-bffc-b679c17fbcc0.png)
![Screenshot (29)](https://user-images.githubusercontent.com/123721259/230771409-5efc6ce0-93b9-4648-bec4-33cded81720a.png)
![Screenshot (30)](https://user-images.githubusercontent.com/123721259/230771410-d102e182-ea35-428b-ab17-2d6820040695.png)
![Screenshot (31)](https://user-images.githubusercontent.com/123721259/230771413-39bc2226-f838-4ffe-8004-2f35258d2816.png)
![Screenshot (32)](https://user-images.githubusercontent.com/123721259/230771416-d0e7c2c5-d782-41f4-859a-58d070e67c35.png)
![Screenshot (33)](https://user-images.githubusercontent.com/123721259/230771421-f3b05a7b-26f6-465e-b950-eec9a346ba4a.png)
![Screenshot (34)](https://user-images.githubusercontent.com/123721259/230771424-cbbdb7a5-cefe-467b-b532-6735b4fbf776.png)


</details>

<details><summary><h3>Milestone Report</h3></summary>

This section includes Project plan, RAM (responsibility assignment matrix), and Communication plan.

</details>





