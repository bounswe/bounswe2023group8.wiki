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