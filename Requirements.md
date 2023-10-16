## Glossary
   * **IA**: Interest Area
   * **API**: Application Programming Interface
   * **GDPR**: General Data Protection Regulation
   * **KVKK**: Turkish Personal Data Protection Law
   * **W3C**: World Wide Web Consortium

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

      * 1.1.1.1 Guests shall be able to : 
         * 1.1.1.1.1 Register giving the following information; email, password, username, birthday.
      * 1.1.1.2 Users shall be able to:
         * 1.1.1.2.1 Login by giving the following information: email and password or username and password.
         * 1.1.1.2.2 Logout.
         * 1.1.1.2.3 Update their passwords.
         * 1.1.1.2.4 Reset their passwords using 'Forgot Password?' option.

   * <h4>1.1.2 Account</h4>

      * 1.1.2.1 Guests shall verify their account via email before they can be considered as users.
      * 1.1.2.2 Users shall be able to delete their accounts.
      * 1.1.2.3 Users shall be able to update some of the account information.
         * 1.1.2.3.1 Users shall be able to change passwords, email addresses and other account related settings.
         * 1.1.2.3.2 Users shall not be able to change their username and birthday.
      * 1.1.2.5 Users shall have control over privacy settings of IAs. (e.g. public, private and personal).
    
   * <h4>1.1.3 User-to-User Interactions</h4>

      Users shall be able to:
      * 1.1.3.1 View other users profiles' and see their publicly viewable data such as their public posts (posts they created in public IAs), names of their public and private IAs, followers, followings, and tags that they are interested in.
      * 1.1.3.2 Follow other users on the platform.
      * 1.1.3.3 Vote on other users based on their profile, behaviour and activity on the platform which will affect the target's reputation scores (See "1.2.3.2 Reputation system")

   * <h4>1.1.4 User-to-Platform Interactions</h4>

      Users shall be able to interact with the platform via:

      * 1.1.4.1 Posts: (See "1.2.1.1 Posts")
         * 1.1.4.1.1 Creating a post in an IA by providing a title, a main link that this post refers to, a description, tags that the post relates to defined by [Wikidata](https://www.wikidata.org/), original source of the provided link, and optionally: publication date of the original source, geolocation of the subject in accordance with [W3C Recommendation standards](https://www.w3.org/TR/geolocation/), fact-checking status, and purpose of the post.
         * 1.1.4.1.2 Editing fields of their own post.
         * 1.1.4.1.3 Commenting on a post.
         * 1.1.4.1.4 Down/Upvoting a post.
         * 1.1.4.1.5 Reporting inappropriate posts to IA moderators. (See "1.1.4.2.7" for more info in Moderators)
         * 1.1.4.1.6 Annotating any post in order to give more detailed information about certain parts of these posts (See "1.2.1.4 Annotations")
         * 1.1.4.1.7 Suggesting additional tags to posts created by other users.

      * 1.1.4.2 Interest Areas: (See "1.2.1.2 Interest Areas")
         * 1.1.4.2.1 Creating an interest area by providing a title, tags defined by [Wikidata](https://www.wikidata.org/) to describe the focus of the IA, the IA's access levels (See item "1.2.1.2.5" about access levels), and the set of IAs that the new IA will consist of in case the new IA is a collection of other IAs.
         * 1.1.4.2.2 Editing fields of interest areas which they have owner or moderation access level except. (See item "1.2.1.2.5" about access levels)
         * 1.1.4.2.3 Following other IAs.
         * 1.1.4.2.4 Joining private IAs. (See item "1.2.1.2.5" about access levels)
            * Users shall be able to request to join a private interest area.
         * 1.1.4.2.5 Creating posts in interest areas which they have an access level higher than viewer. (See item "1.2.1.2.5" about access levels)
         * 1.1.4.2.6 Suggesting additional tags to IAs created by other users.
         * 1.1.4.2.7 Reporting inappropriate IAs to System Administrators.
         * 1.1.4.2.8 Managing roles of other users in their own interest areas. Every role in the role hierarchy below shall have the permissions of all the roles below itself:
            * Owner: Only the owner of the IA shall have this role. Only an owner shall be able to manage roles of other users within that IA.
            * Moderator: Moderators shall moderate the content and the behavior of the users within an IA. They shall have access to the moderator dashboard which grants certain abilities within that particular IA, explained more in detail under item "1.2.4.1"
            * Creator: Creators in an IA shall be able to create new posts within that IA.
            * Consumer: Consumers in an IA shall be able to interact with the posts or the IA in every way possible explained under items "1.1.4.1" and "1.1.4.2" except creating new posts.

      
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
        * 1.2.1.1.5 Shall contain optional relevant metadata:
           * Geolocation of the subject of the link, which follows the [W3C Recommendation standards](https://www.w3.org/TR/geolocation/).
           * Publication dates
           * Fact-checking status 
        * 1.2.1.1.6 Shall have comments, upvotes, and downvotes.
        * 1.2.1.1.7 Shall specify its purpose by labels. (e.g. documentation, learning, research, news, discussion, sharing).

     * 1.2.1.2 Interest Areas (IA):
        * 1.2.1.2.1 Shall consist of posts created by their users or posts created within their nested IAs.
        * 1.2.1.2.2 Shall be able to consist of a collection of other IAs.(nested)
        * 1.2.1.2.3 Shall obtain at least one semantic label(tag) during their creation. IA tags only show the topic scope of an IA and shall utilize the main tagging system on the platform, which uses [Wikidata](https://www.wikidata.org/) knowledge base (See "1.2.3.1 Tags")
            * Users shall be able to alter the tags of an IA later.
        * 1.2.1.2.4 Shall have a "Recommended IAs" section where it lists other IAs that might interest the user based on their tags.
        * 1.2.1.2.5 Offers various access levels: (See 1.1.4.2.8 for managing roles)
            * Public: 
                * Owner: Creator of the IA. 
                * Moderator: Users invited by the owner to administer the IA. 
                * Creator: Users who meets the necessary requirements set by the owner and moderators for this IA. 
                * Consumer: Everyone except those who are explicitly blocked.      
         
            * Private: 
                * Owner: Creator of the IA. 
                * Moderator: Users invited by the owner to administer the IA. 
                * Creator: Users invited by either the owner or moderators. 
                * Consumer: Users invited by either the owner or moderators. 
                

                The private IAs' access level is immutable for privacy and security reasons. 
            * Personal: 
                * Owner: Creator of the IA. 
                * Moderator: Nobody
                * Creator: Nobody
                * Consumer: Nobody


                Personal IAs are not listed for any user other than the creator. 


     * 1.2.1.3 Home Page for each user: 
        Each Home Page shall be personalized for its user and shall achieve this by:
        * 1.2.1.3.1 Displaying recent posts from followed interest areas and users.
        * 1.2.1.3.2 Suggesting new posts and interest areas that are relevant to its user based on the users interests. This system shall use the main tagging system to make the semantic connections between the users interests and the suggestions(See "1.2.3.1 Tags") 

     * 1.2.1.4 Annotations</h4>

        * 1.2.1.4.1 Annotations shall have the [W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/).
        * 1.2.1.4.2 Annotations shall appear in form of a highlight made on the annotated text without displaying any extra content.
        * 1.2.1.4.3 Annotations shall display a pop-up over the highlighted areas upon user interaction and only then provide its contents within this pop-up.
        * 1.2.1.4.4 Annotations shall only be placed on Post main bodies.

   
  * <h4>1.2.2 Search and Filtering</h4>

     * 1.2.2.1 The system shall allow users to search for posts, users, and IAs based on semantic labels, metadata, and interest areas.
     * 1.2.2.2 The system shall enable post filtering by interest areas, date, location, and other metadata.
     * 1.2.2.3 The system shall enable the user to sort search results by relevance, date, and popularity.
     * 1.2.2.4 The system shall allow public and private IAs to be searchable. 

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
     * 1.2.4.1 Moderation Dashboard available to IA moderators shall grant abilities for:
        * 1.2.4.1.1 Removing inappropriate posts from the IA. 
        * 1.2.4.1.2 To warn users that create such inappropriate posts or misbehave under comment sections. 
        * 1.2.4.1.3 Banning users from the IA. 
        * 1.2.4.1.4 Reporting issues to System Administrators in case these issues require actions outside the scope of the Moderation Dashboard.

     * 1.2.4.2 Administration Dashboard available to System Administrators shall grant abilities for: 
        * 1.2.4.2.1 Removing inappropriate posts or IAs from the platform.
        * 1.2.4.2.2 Warning users that create such inappropriate posts or misbehave under comment sections.
        * 1.2.4.2.3 Banning users from the platform.
         
   * <h4>1.2.5 Account Management</h4>

      * 1.2.5.1 When a user's account is deleted, all account information including the username, password, phone number and email address shall be deleted from the database.
      * 1.2.5.2 All private IAs created by deleted account shall be deleted along with the posts created in them.
      * 1.2.5.3 Public posts, comments, private IAs, and public IAs created by deleted account shall remain visible on the platform.
      * 1.2.5.4 The system shall not allow creating more than one account with the same email address. The attempt to do so shall prompt a warning.
      * 1.2.5.5 The system shall check the birthday of a user during the access to age-restricted content. This information is immutable after account creation.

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
      * 2.3.2 The application shall have a concrete "Community Guidelines" to bring Users and System Administrators on the same page in terms of appropriate content and behavior allowed on the platform.

   * <h4>2.4 Restricted Content </h4>

      * 2.4.1 Adult content should have age restrictions.
      * 2.4.2 Application shall not contain criminal content and gore.
