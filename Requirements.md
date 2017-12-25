### 1) User Sign Up:	
* **1.1)** The user shall provide his/her first name, last name, username, e-mail and password information to sign up.
* **1.2)** The system shall control the other users with the same username and e-mail.
* **1.3)** The system shall give warning to the user that the username or e-mail provided is used.
* **1.3)** The user shall get a confirmation e-mail after s/he provided his information to sign up if the username and e-mail provided is appropriate.
* **1.3)** The user shall be able to sign in to the website as a standard user with his/her user account after s/he confirmed the confirmation e-mail.

### 2) User Types:
* **2.1)** The developers of the software shall be able to create administrator user.

### 3) Book Profile:
* **3.1)** The administrator shall be able to create new book profiles.
  * **3.1.1)** The administrator shall provide the name of the book to create a new book profile.
  * **3.1.2)** The administrator shall provide the author of the book to create a new book profile.
    * **3.2.2.1)** The administrator shall select or multi-select related author profile/s if related author profile/s is/are available.
    * **3.2.2.2)** The administrator shall provide the name of the author/s if related author profile/s is/are not available.
  * **3.1.3)** The administrator shall provide the publisher of the book to create a new book profile.
  * **3.1.4)** The administrator shall be able to select Google Books reference when s/he is creating a new book profile.
  * **3.1.5)** The system shall set name to the book profile when the administrator selects Google Books during the creation of the book profile.
  * **3.1.6)** The system shall set author to the book profile when the administrator selects Google Books during the creation of the book profile.
  * **3.1.7)** The system shall set publisher to the book profile when the administrator selects Google Books during the creation of the book profile.
  * **3.1.8)** The system shall prevent the creation of the book profiles with the same name, author and the publisher.
  * **3.1.9)** The administrator shall be able to add information about the available editions to the book profile.
  * **3.1.10)** The administrator shall be able to add information about the content to the book profile.
  * **3.1.11)** The administrator shall be able to update the information of the book profile information except the name, author and publisher of the book.
* **3.2)** The user shall be able to request new book profiles that are not available on the website.
  * **3.2.1)** The user shall provide the name of the book to request a new book profile.
  * **3.2.2)** The user shall provide the author of the book to request a new book profile.
  * **3.2.3)** The user shall provide the publisher of the book to request a new book profile.
  * **3.2.4)** The user shall be able to select Google Books reference when s/he is requesting a new book profile.
  * **3.2.5)** The system shall set name to the book profile when the user selects Google Books during the request of the book profile.
  * **3.2.6)** The system shall set author to the book profile when the user selects Google Books during the request of the book profile.
  * **3.2.7)** The system shall set publisher to the book profile when the user selects Google Books during the request of the book profile.
  * **3.2.8)** The administrator shall be able to see all book profile requests.
    * **3.2.8.1)** The administrator shall be able to sort book profile requests.
    * **3.2.8.2)** The administrator shall be able to filter book profile requests.
    * **3.2.8.3)** The administrator shall be able to approve book profile requests.
      * **3.2.8.3.1)** The administrator shall be able to edit the book profile information before the approval.
      * **3.2.8.3.2)** The system shall create the book profile after the approval.
      * **3.2.8.3.3)** The system shall create the author profile after the approval if the profile is not available.
    * **3.2.8.3)** The administrator shall be able to reject book profile requests.
* **3.3)** The user shall be able to comment on the book profile.
* **3.4)** The user shall be able to rate the book profile.
* **3.5)** The user shall be able to tag the book profile.
* **3.6)** The user shall be able to see the comments of the book profile.
* **3.7)** The user shall be able to see the average rating of the book profile.
* **3.8)** The user shall be able to see the tags of the book profile with their counts.
* **3.9)** The user shall be able to see the related ads with the book profile.
*  * **3.9.1)** The user shall be able to sort these ads.
*  * **3.9.2)** The user shall be able to filter these ads.
* **3.10)** The user shall be able to see the Google Books reference of the book profile if it is available.
* **3.11)** The user shall be able to search book profiles using book name, author name and publisher name.

### 4) Author Profile:
* **3.1)** The system
  * **3.1.1)** The administrator shall provide the name of the book to create a new book profile.
  * **3.1.2)** The administrator shall provide the author of the book to create a new book profile.
  * **3.1.3)** The administrator shall provide the publisher of the book to create a new book profile.
  * **3.1.4)** The administrator shall be able to select Google Books reference when s/he is creating a new book profile.
  * **3.1.5)** The system shall set name to the book profile when the administrator selects Google Books during the creation of the book profile.
  * **3.1.6)** The system shall set author to the book profile when the administrator selects Google Books during the creation of the book profile.
  * **3.1.7)** The system shall set publisher to the book profile when the administrator selects Google Books during the creation of the book profile.
  * **3.1.8)** The system shall prevent the creation of the book profiles with the same name, author and the publisher.
  * **3.1.9)** The administrator shall be able to add information about the available editions to the book profile.
  * **3.1.10)** The administrator shall be able to add information about the content to the book profile.
  * **3.1.11)** The administrator shall be able to update the information of the book profile information except the name, author and publisher of the book.
* **4.1)** Author profile should be automatically created after the administrator created the first book profile of the author.
* **4.2)** The administrator can prefer to provide further information related with the biography of the author, his/her impacts and etc.
* **4.3)** The author profile should contain the information about the book profiles of the author.
* **4.4)** The users can comment on, rate and tag the author profiles.
* **4.5)** Average rating of the author, 5 most popular tags, number of users tag the same and the comments should be seen on the author profile page.
* **4.6)** The author profile should contain the related ad information.

### 5) Posting a New Ad:
* **5.1)** The user should be able to post as much as ads s/he wants.
* **5.2)** The mandatory information to be provided is the name, author and the publisher of the book, whether the book is for sale or rent, price, possible delivery types and the location of the owner of the ad.
* **5.3)** To provide further information about the book, the user can refer to the book profile of the website or the Google Books profile.
* **5.4)** If the user refers to the book profile of the website, the name, author and the publisher of the book automatically determined and cannot be changed by the user.
* **5.5)** If the user does not refer to the book profile but refers to the Google Books profile, author and the publisher of the book automatically determined and cannot be changed by the user.
* **5.6)** The user should be able to upload pictures or add description for the ad.	
* **5.7)** The user can tag the ad by selecting from the available ones.
* **5.8)** After two users agreed on the payment and the delivery the status of the ad became "Agreed".
* **5.9)** To make the ad status "Agreed", the owner of the ad should add the interested user to the ad as agreed user.
* **5.10)** For the sales scenario, after the agreed user received the book, s/he should make the status of the ad "Closed" by updating the relevant part of the ad.	
* **5.11)** For the rent scenario, after the agreed user received the book, s/he should make the status of the ad "Rented" by updating the relevant part of the ad.
* **5.12)** For the rent scenario, after the owner of the book received the rented book, s/he should make the status of the ad "Closed" or "Open" depending on his/her desire.


### 6) User Profile:
* **6.1)** Users can add their favorite books(Google Books or Book Profiles of Website) and tags to their user profiles.
* **6.2)** Users can add comments to other user profile pages.
* **6.3)** The owner of the user profile can reply the comments of other users on his/her user profile.	
* **6.4)** If a user has a previous shopping relationship with another, s/he can rate the profile of the other.
* **6.5)** The ads related with the user can be seen on the user profile page.

### 7) Tag Request:
* **7.1)** Only the administrator should be able to create new tags to be used.
* **7.2)** The standard users can suggest new tags that are not available on the website.

### 10) Private/Public Information:
* **10.1)** The users can decide on how much information on their user profiles will be available to public. They have three different alternatives on each part of their user profile. They can make it visible to everybody(users and guests), they can make it visible only to users or they can make it visible nobody(this option can be used only for the e-mail information).

### 11) Homepage:
* **11.1)** The users should see most related ads with themselves on the homepage.
* **11.2)** The users should be able to filter the ads in terms of tags, ratings and etc.
* **11.2)** The users should be able to sort the ads in terms of their dates and ratings.