#Glossary	
**System:** The software project that we are developing.	
**User:** A person that uses this system.	
**Member:** A user that is registered to the system.	
**Guest User:**  A user that is not registered to the system.	
**Sign In:** Entering the system as a member with a correct username or e-mail address and a password.	
**Sign Up:** Registering the system as a member by providing an unregistered e-mail address and a proper password with 6-127 characters. 	
**Topic:** A subject that you talk or write about.	
**Rate:** Judging the quality or ability of someone or something.	
**Relationship:** A connection between two or more topics.	
**Answer and Comment:** Adding an opinion or information related to a topic or a question under that post.	
**Profile Page:** Section that includes a user's personal information, profile picture and contribution of his\her.  	
**Emotion :** A button that included set of feelings in order to express.	


# REQUIREMENTS
## 1 FUNCTIONAL REQUIREMENTS 
###  1.1 Sign In-Up		
```  		
  * 1.1.1 The system shall let guest user register with an unregistered, an username e-mail and a proper password.
  * 1.1.2 The system shall let registered users sign in providing her\his correct e-mail and password				
  * 1.1.3 The system shall let user have an option to request a new password in case of that s/he forgets her/his password
```
    				
					
###  1.2 Rating				
```					
  * 1.2.1. Members shall be able to rate any posts and comments.					
    ** 1.2.1.1. Members and guests shall be able to see rating of any post.					
  * 1.2.2. Members shall be able to rate relationships of subjects whether relationships are related or not					
  * 1.2.3. Members shall be able to select one of emotion in a given list in order to express his/her feelings.					
  * 1.2.4. Members shall be able to report any post.					
    ** 1.2.4.1. Members shall be able to imply the reason of report.					
```					
					
###  1.3 Topics and Posts
```					
   * 1.3.1. The system shall let registered user create a topic.					
     ** 1.3.1.1. The system shall let registered user approve the topics before they are posted. 				
     ** 1.3.1.2. The system shan't let a creation of a topic with same title.				
   * 1.3.2. The system shall let registered user relate a topic to earlier topics with relationship.	
   * 1.3.3. The system shall let registered user add tags to her/his topics.			
   * 1.3.4. The system shall let registered user create a content under a topic.	
     ** 1.3.4.1. A registered user shall be able to add a media to the post.
     ** 1.3.4.2. A registered user shall be able to specify a header name. 
     ** 1.3.4.3. A registered user shall be able to create relation between his/her post and another post or topic.		
     ** 1.3.4.4. A registered user shall be able to add tags to his/her post.
```
###  1.4 Comment 
```	
   * 1.4.1. The system shall let registered user add their comments to any topics.
     ** 1.4.1.1. The system shall show comments under the posts.				
     ** 1.4.3.2. The system shall show comments according to post time.				
     ** 1.4.3.3. The system shan't let registered user comment to closed topic.											
   * 1.4.2. A registered user shall be able to vote for an comment.
   * 1.4.3. A registered user shall be able to add tag to an comment.	
```

###  1.5 Search Topics And Users
```
   * 1.5.1. The system shall provide a searching algorithm.					
     ** 1.5.1.1. Searching algorithm should be able to process according to the topics.					
     ** 1.5.1.2. Searching algorithm should be able to process according to the users					
     ** 1.5.1.3. Searching algorithm should be able to process according to the content of the topics					
     ** 1.5.1.4. Searching algorithm should be accessible for both guests and users.					
     ** 1.5.1.5. Searching algorithm should show the results according to similarity such as if bmw is searced, mercedes should be shown above dogs. 
     ** 1.5.1.6. Searching algorithm should be able to sort result according to date, rate or popularity.
   * 1.5.2. The system shall suggest related topics according to the query if the content is not found					
   * 1.5.3. The system shall record the searches that have done by users					
   * 1.5.4. The system shall show the search results with filters					
     ** 1.5.4.1. The system shall provide filtering according to update date of topics 					
     ** 1.5.4.2. The system shall provide filtering from the most related to least related, vice versa.	 
```				
					
###  1.6 Profile Page
```
   * 1.6.1. A registered user shall have a profile page.					
     ** 1.6.1.1. A registered user shall have a profile picture in his/her profile page.				
     ** 1.6.1.2. A registered user shall be able to change his/her profile information except the username.				
   * 1.6.2. A registered user shall be able to see his/her activity history such as his/her past answers, questions, posts.	
   * 1.6.3. A registered user shall be able to see followers.	
   * 1.6.4. Any user shall be able to see others’ profile pages.
```				
					
###  1.7 Visualization					
```
   * 1.7.1. The application should look like a great graph which related topics are connected with strings.					
     ** 1.7.1.1 Topics should look like a giant dot, unless clicking on it. 					
     ** 1.7.1.2 If a user clicks on a topic, the system shall show its related contents.					
     ** 1.7.1.3 Each relation should be in different HEX color depending on relation type.	
     ** 1.7.1.4 Relations can be unidirectional or bi-directional.	
     ** 1.7.1.5 There can be many relations between two topic/content. 	The system shows the relation with high rating.		
    * 1.7.2. Contributor, rating and emotions of a post should be connected to post with strings. 					
```		
###  1.8 Semantic Tag Content		
```  		
  * 1.8.1 The system shall semantically tag the contents.    
    ** 1.8.1.1 The system shall use a semantic tagging engine to add semantic tags to contents.				
  * 1.8.2 The system shall relate the contents, having common semantic tags, in the database.
```	

### 1.9 Tag Content
```
   * 1.9.1 The System shall let users add tags to contents.
     ** 1.9.1.1 The system shall let owner of a post tag the post.
     ** 1.9.1.2 The system shall let users reading content tag content.
   * 1.9.2 The system shall recommend tags to the users who want tag a content.
```
### 1.10 Subject Tracking
```
   * 1.10.1 The system shall keep the contents in subjects.
     ** 1.10.1.1 The system shall collect contents corresponding the same subject in a group.
     ** 1.10.1.2 The system shall let a content being in different subjects.
   * 1.10.2 The system shall keep information about statistics about subjects.
   * 1.10.3 The system shall let creator of a subject see statistics about the subject.
```

					
##2. NONFUNCTIONAL REQUIREMENTS
###2.1. Security
```					
   * 2.1.1 Information of users shall not be shared with any person or third party companies.
   * 2.1.2 Password of users shall be stored as encrypted using RSA crypto system. 
```	
###2.2. Availability
```	
   * 2.2.1 The system shall be implemented as both web and Android application.
   * 2.2.2 The system shall be supported by latest versions of Mozilla Firefox, Google Chrome, Internet Explorer, Opera and Safari. 
```	

###2.3. Languages
```	
   * 2.3.1 Default language of the system shall be English 
   * 2.3.2 The system shall provide a language selection section to user.
```	
###2.4. Usability
```	
   * 2.4.1 The system shall provide a well-structured user manual for newcomers.
   * 2.4.2 The system shall have an interface in which the system elements within the system including human elements interact with each other easily according to **IEEE 9.4.7** 
   	
					
```					
					
