<div style="width: 960px; height: 720px; margin: 10px; position: relative;"><iframe allowfullscreen frameborder="0" style="width:960px; height:720px" src="https://www.lucidchart.com/documents/embeddedchart/d5cc6152-cb24-400d-8fba-6c27938e9ab6" id="9NM7YZ.z4Uuf"></iframe></div>


You can look at out Use Case Diagram [here](https://www.lucidchart.com/invitations/accept/9ad1f28a-3d16-4acd-a960-2f3e488c8e8d)


##Use Case 1    
**Name:** Sign-up     

**Description:** Registering to the system as a member 
       
**Actor:** Guest User
    
**Pre-conditions:**

 * User must select sign-up button.
 * User must not be registered earlier with an e-mail address which exists in database.   

**Basic Flow:**
 * User provides a user name and a password 
 * User provides an e-mail address.
 * User enters name and surname (optional)
 * User selects gender, nation, country and age (optional)
 * User selects interest areas (optional)
 * User must confirm general terms and conditions of agreement
 * User receives a confirmation e-mail and registration is completed.

**Post-conditions:** 

 * Guest becomes a member.   
 * User can log in the system via e-mail address and password 


##Use Case 2    
**Name:** Relation     

**Description:** Adding a Relation Between 2 Different Topics 
       
**Actor:** Registered User
    
**Pre-conditions:**

 * User must be registered and logged in.
 * The topics to be related must exist.   

**Basic Flow:**
 * User clicks "Create a Relation" button.
 * System prompts the user to enter the topics.
 * User enters related topics.
 * User clicks the "Submit" button. 

**Post-conditions:** 

 * Topics become related.
 * The relationship is shown in the graph with a line   
 * This activity of relating two different topics is added to user's action history. 


##Use Case 3    
**Name:**  Sign-in   

**Description:**  Logging into the system  

**Actor:** Member 

**Pre-conditions:** No pre-condition 

**Basic Flow:** 
 
 * Member enters the log-in panel and types e-mail address/user name and password.
 * Member clicks sign - in button or hit enter button on keyboard. 
 * The system checks if the information which is provided by user matches in database.

**Post-conditions:** 

 * If given information is valid, the system enables user get into the system as member.
 * If given user name/ e-mail address doesn't exist in the database, the system returns with a message saying that not registered user name/ e-mail address 
 * If given user name/ e-mail address exists in the system but the password does not match , the system returns with a message saying wrong password.  

##Use Case 4    
**Name:** Search 

**Description:** Searching by topic, member or tag. 

**Actor:** Member or Guest User

**Pre-conditions:** No pre-conditions

**Basic Flow:**    
 * User types a string in the search box.
 * User selects from topic, member or tag options.
 * User clicks on search button or hit enter button on keyboard.

**Post-conditions:**    
 * If the system finds any related results, it shall show the content to user.
 * If the system couldn't find any result, the system shall return an error message that there is no such a content.
 * If there are too many results, the system shall sort and group these results with some parameters (like popularity, rating or relevance).


##Use Case 5    
**Name:** Asking Question     

**Description:** Asking questions under a specific topic.
       
**Actor:** Member
    
**Pre-conditions:**  The user must have logged in.

 * User must be on the related topic.
 * User must select ask-question button.

**Basic Flow:**
 * User types the question on the provided blank box.  
 * User provides media(picture, video, sound etc...)(optional)
 * User adds tags(optional)
 * User labels his/her question as urgent, collective, or comprehensive(optional)
 * User creates a relation with other question or topics(optional)

**Post-conditions:** 

 * New question can be seen by other users and answered by other members. 
 * System shall connect the question with specified questions or topics by provided information(tags, relations)
    

##Use Case 6    
**Name:** Answering Question     

**Description:** Answering a specific question
       
**Actor:** Member
    
**Pre-conditions:**  The user must have logged in.

 * User must choose the question to be answered.
 * User must select answer-question button.

**Basic Flow:**
 * User types the answer on the provided blank box.  
 * User provides media(picture, video, sound etc...)(optional)
 * User adds tags(optional)
 * User creates a relation with other question or topics(optional)

**Post-conditions:** 

 * New answer can be seen by other users.
 * Owner of the question can tick the answer in order to show correct asnwer.
 * System shall connect the answer with specified questions or topics by provided information(tags, relations)
 

***