### 1. Project status and any changes that are planned for moving forward.

<details open ><summary><h3>2. Customer Feedback and Reflections</h3></summary>

<details open ><summary><h3>Summary</h3></summary>
The primary focus is on user-centric design, emphasizing a simple and accessible interface. Key aspects include justifying user data requests, adhering to design principles, highlighting the application's capabilities, ensuring legal naming conventions, providing engaging content examples, using real-life scenarios, maintaining hierarchical content organization, considering diverse user opinions, optimizing mobile user experience, and concentrating on functional utility.
</details>

<details open ><summary><h3>Details</h3></summary>

#### User Data Request Justification

- We must ensure that every piece of user data requested serves a valid and sensible purpose. Excessive or insufficient data should be avoided. 
- For example, when we ask for a user's birth date during the registration process, it's justified by the need to restrict access to adult content based on the user's age. This is both a practical and legal necessity.

#### Simple and User-Friendly Design

- Our application's design must prioritize simplicity and user-friendliness. It should not overwhelm or confuse users with overly complex or detailed interfaces. 
- For instance, the signup page should maintain a straightforward and intuitive design.

#### Adherence to General Design Principles

- It is crucial to adhere to established design principles while considering the layout. Deviating from the familiar layout should only occur when mandatory. Consistency in design helps users adapt quickly and significantly enhances overall usability. 
- An example of this is ensuring that voting buttons follow the conventional order, with the red indicating "up" and green indicating "down."

#### Emphasizing Information about App Capabilities

- Instead of trying to implement every possible detail, we should emphasize providing users with information about what the application can do and its potential benefits. A clear understanding of the app's capabilities can attract and retain users.

#### App Element Naming and Legal Considerations

- Naming elements within the application should be done with meticulous care. Correct designations have legal implications. 
- For instance, it's essential to use "shared" instead of "created" for posts and avoid generic terms like 'Post' in favor of 'Shared' or an appropriate alternative.

#### Comprehensive Examples for Aggregatable Content

- When discussing content aggregation, it's important to provide comprehensive examples. We should avoid relying solely on text and strive to offer samples for everything we promise to customers. A diverse set of examples should illustrate the application's features, making it more engaging. 
- Examples may include a variety of content sources like a song link from Spotify, an article from Academia, a video from YouTube, a movie review from IMDB, and more.

#### Real-Life Scenarios and Convincing the Customer

- We should create and present real-life scenarios from a user's perspective. The examples should help customers visualize the application's utility in real-world situations. 
- Avoid using placeholder information in customer scenarios and provide a compelling narrative behind each scenario.

#### Hierarchical Organization of Links and Filters

- Since our application encompasses numerous links and filters, we need to establish a clear hierarchy and taxonomy among them. Some interest areas may be interrelated or subsets of others. This organization is essential to enhance the user experience and navigate efficiently.

#### User-Friendly Experience

- Ensure that the application offers a straightforward and intuitive user experience. Prevent users from getting lost among links and filters, and make the navigation as seamless as possible.

#### Handling Diverse User Opinions

- Acknowledge that users may have varied opinions about the content they share. While multiple users may share the same link, such repetitions should be allowed only when necessary to avoid clutter.

#### Use of Anchor Titles

- Anchor titles should be included for links to ease user access to content. These titles can provide users with quick insights into the content before they click on a link.

#### Focusing on What the Product Can Do

- Rather than delving into technical specifications, our focus should be on helping customers understand what the product can achieve.
-  We should evaluate customer requests from an innovative and functional perspective.

#### Optimizing Mobile User Experience

- For mobile users who are logged in, consider relocating tags to a more accessible position under the title, enhancing the mobile user experience and usability.

</details>
</details>

### 3. List and status of deliverables.
### 4. Evaluation of the status of deliverables and its impact on the project plan.

While developing our project, we used mockups a lot especially in frontend and mobile teams. We revised and edited them first week with a fresh eye, now they are in the latest version. We tried to remain largely faithful to the design in mockups, and we generally succeeded in doing so. Complying with the designs in the mockup enabled the frontend and mobile teams to design compatible pages without the need for separate communication. Also, we revised and edited UML diagrams, while creating our project we used that diagrams, we used sequence diagrams to establish logic of our functions, and especially backend team used class diagrams. Also, we revised the requirements and complied with them so far. Writing the requirements in detail enabled us to complete them quickly. We followed the project plan and completed what needed to be done on time, in Responsibility Assignment Matrix that can be seen. In addition, making a project plan allowed us to better understand the size of the work we will do and the effort required and move forward realistically. Weekly reports enabled us to work in an agile manner. However, sometimes we had difficulty complying with the communication plan, we strive to communicate more effectively.

### 5. Evaluation of tools and processes we have used to manage the team project.
### 6. [The requirements addressed in this milestone.](https://github.com/bounswe/bounswe2023group8/wiki/The-requirements-addressed-in-this-milestone.)
## 1. Functional Requirements
   <details open ><summary><h3>1.1 User Requirements</h3></summary>

   * <h4>1.1.1 Registration and Login </h4>

      * 1.1.1.1 Guests shall be able to : 
         * 1.1.1.1.1 Register giving the following information; email, password, username, birthday.
      * 1.1.1.2 Users shall be able to:
         * 1.1.1.2.1 Login by giving the following information: email and password or username and password.
         * 1.1.1.2.2 Logout.
         * 1.1.1.2.3 Update their passwords.
         * 1.1.1.2.4 Reset their passwords using 'Forgot Password?' option.

   * <h4>1.1.2 Account</h4>

      * 1.1.2.1 Guests shall verify their account via email before they can be considered as users.
    
   * <h4>1.1.3 User-to-User Interactions</h4>

      Users shall be able to:
      * 1.1.3.1 View other users profiles' and see their publicly viewable data such as their public posts (posts they created in public IAs), names of their public and private IAs, followers, followings, and tags that they are interested in.
      
   </details>
   <details open ><summary><h3>1.2 System Requirements</h3></summary>

   * <h4>1.2.1 Content</h4>

     System shall have a certain structure of content and content containers as follows:
     * 1.2.1.1 Post
        * 1.2.1.1.1 Shall have an IA.
        * 1.2.1.1.2 Shall have a title
        * 1.2.1.1.3 Shall have a main body that consists of only a main non-empty link, that is the target of the post in question, and an optional text for the creator to comment on this target link or describe it.      
        * 1.2.1.1.4 Shall contain required relevant metadata: 
           * At least one semantic label (tag) that utilizes the tagging system on the platform, which uses [Wikidata](https://www.wikidata.org/) knowledge base (See "1.2.3.1 Tags")  
           * Source - Which source of media does this link originate from?
           * Creator - Either a person (author, photographer etc.) or an entity in accordance with the utilized tagging system.
           * Creation date
         
   * <h4>1.2.5 Account Management</h4>

      * 1.2.5.4 The system shall not allow creating more than one account with the same email address. The attempt to do so shall prompt a warning.


   </details>

## 2. Non-Functional Requirements

   * <h4>2.1 Platforms </h4>

      * 2.1.1 Application shall be available for Web and Android platforms.
      * 2.1.2 The web version of the application shall be compatible with commonly used web browsers, including Google Chrome, Mozilla Firefox, and Safari.
      * 2.1.3 The Android version of the application shall be compatible with Android 5.0 and higher.


   * <h4>2.2 Security </h4>

      * 2.2.1 User authorization information shall be encrypted.
      * 2.2.2 The application shall implement strong password requirements and provide guidance to users on creating secure passwords.

   * <h4>2.3 Privacy and Ethical Considerations </h4>

      * 2.3.1 The platform shall protect personal information and contact information, adherence to copyrights, and licensing considerations; according to [GDPR](https://gdpr-info.eu/)/[KVKK](https://www.mevzuat.gov.tr/mevzuat?MevzuatNo=6698&MevzuatTur=1&MevzuatTertip=5) rules.