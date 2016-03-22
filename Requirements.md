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
  * 1.1.1 The system shall let guest user register with an unregistered e-mail and a proper password    
  * 1.1.2 The system shall let registered users sign in providing her\his correct username and password				
  * 1.1.3 The system shall let user have an option to request a new password in case of that s/he forgets her/his password
```
    				
					
###  1.2 Rating				
```					
  * 1.2.1. Members shall be able to rate any posts.					
    ** 1.2.1.1. Members and guests shall be able to see rating of any post.					
  * 1.2.2. Members shall be able to rate relationships of subjects whether relationships are related or not					
  * 1.2.3. Members shall be able to select one of emotion in a given list in order to express his/her feelings.					
  * 1.2.4. Members shall be able to report any post.					
    ** 1.2.4.1. Members shall be able to imply the reason of report.					
  * 1.2.5. Members shall be able to mark topics as important.					
```					
					
###  1.3 Contribution
```					
   * 1.3.1. The system shall let registered user create a topic.					
     ** 1.3.1.1. The system shall let registered user approve the topics before they are posted. 				
     ** 1.3.1.2. The system shan't let a creation of a topic with same title.				
   * 1.3.2. The system shall let registered user relate a topic to earlier topics with relationship.					
   * 1.3.3. The system shall let registered user add their comments to any topics.					
     ** 1.3.3.1. The system shall show comments under the topics.				
     ** 1.3.3.2. The system shall show comments according to post time.				
     ** 1.3.3.3. The system shan't let registered user comment to closed topic.
```
###  1.4 Search Topics And Users
```
   * 1.4.1. The system shall provide a searching algorithm.					
     ** 1.4.1.1. Searching algorithm should be able to process according to the topic's title					
     ** 1.4.1.2. Searching algorithm should be able to process according to the users					
     ** 1.4.1.3. Searching algorithm should be able to process according to the content of the topics					
     ** 1.4.1.4. Searching algorithm should be accessible for both guests and users					
     ** 1.4.1.5. Searching algorithm should show the results according to similarity such as if bmw is searced, mercedes should be shown above dogs. 
   * 1.4.2. The system shall suggest related topics according to the query if the content is not found					
   * 1.4.3. The system shall record the searches that have done by users					
   * 1.4.4. The system shall show the search results with filters					
     ** 1.4.4.1. The system shall provide filtering according to update date of topics 					
     ** 1.4.4.2. The system shall provide filtering from the most related to least related, vice versa.	 
```
					
###  1.5 Answer Question
```					
   * 1.5.1. A registered user shall be able to provide an answer to a question asked before.					
   * 1.5.2. A registered user shall be able to provide comments about an answer given by another user.						
   * 1.5.3. A registered user shall be able to vote for an answer which, s/he thinks, answers the question most properly.					
```
					
###  1.6 Profile Page
```
   * 1.6.1. A registered user shall have a profile page.					
     ** 1.6.1.1. A registered user shall have a profile picture in his/her profile page.				
     ** 1.6.1.2. A registered user shall be able to change his/her profile information except the username.				
   * 1.6.2. A registered user shall be able to see his/her activity history such as his/her past answers, questions, posts.	
   * 1.6.3. Any user shall be able to see others’ profile pages.					
```
###  1.7 Asking Question					
```
   * 1.7.1. A registered user shall be able to ask questions on topics.					
     ** 1.7.1.1 A registered user shall be able to add a media to the question.					
     ** 1.7.1.2 A registered user shall be able to label his/her question as urgent, collective, or comprehensive					
     ** 1.7.1.3 A registered user shall be able to create relation between his/her question and another question or topic 					
   * 1.7.2. A registered user shall be able to find a tutorial about how to ask questions in an effective way					
   * 1.7.3. A registered user shall be able to mark his/her question as solved					
```					
					
###  1.8 Visualization					
```
   * 1.8.1. The application should look like a great graph which related topics are connected with strings.					
     ** 1.8.1.1 Topics should look like a giant dot, unless clicking on it. 					
     ** 1.8.1.2 If a user clicks on a topic, the system shall show its related content.					
     ** 1.8.1.3 Each relation should be in different HEX color depeding on relation type.				
   * 1.8.2. Contributor, rating and emotions of a post should connected to post with strings. 					
```		
###  1.9 Semantic Tag Content		
```  		
  * 1.9.1 The system shell semantically tag the contents.    
    ** 1.9.1.1 The system shell use a semantic tagging engine to add semantic tags to contents.				
  * 1.9.2 The system shell relate the contents ,having common semantic tags, in the database.
```	

### 1.10 Tag Content
```
   * 1.10.1 The System shell let users add tags to contents.
     ** 1.10.1.1 The system shell let owner of a post tag the post.
     ** 1.10.1.2 The system shell let users reading content tag content.
     ** 1.10.1.3 The system shell let administrators tag contents.
   * 1.10.2 The system shell recommend tags to the users who want tag a content.
```
### 1.11 Subject Tracking
```
   * 1.11.1 The system shell keep the contents in subjects.
     ** 1.11.1.1 The system shell collect contents corresponding the same subject in a group.
     ** 1.11.1.2 The system shell let a content being in different subjects.
   * 1.11.2 The system shell keep information about statistics about subjects.
   * 1.11.3 The system shell let creator of a subject see statistics about the subject.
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
   * 2.3.2 The system shall suggest a language that depends on user's location. 
   * 2.3.3 The system shall provide a language selection section to user.
```	
###2.4. Usability
```	
   * 2.4.1 The system shall provide a well structured user manual for newcomers.
   * 2.4.2 The system shall have an interface in which the system elements within the system including human elements interact with each other easily according to **IEEE 9.4.7** 
   	
					
```					
					