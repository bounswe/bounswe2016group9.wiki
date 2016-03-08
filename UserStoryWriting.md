#Stories, Themes and Epics

###Stories

A story is a brief statement of a product requirement or a business case. Typically, stories are expressed in plain language to help the reader understand what the software should accomplish. Stories are the heart of Scrum. 
Stories come in different sizes. A small story, called simply a “user story,” is one that is well understood and can be implemented within a sprint.
User stories typically follow a simple format:
As a <type of users> , I want <something> so that <some reasons>.

[![image](http://i.hizliresim.com/Ykkd9l.jpg)](http://hizliresim.com/Ykkd9l)

###Themes
A scrum theme is the highest level of the story hierarchy.
A theme is a collection of related user stories. Often the stories all contribute to a common goal or are related in some obvious way. However, while some stories in a theme may be dependent on one another, they do not need to encapsulate a specific work flow or be delivered together.

###Epics
Large user stories are typically referred to as epics.
They resemble themes in the sense that they are made up of multiple stories. As opposed to themes, these stories often comprise a complete work flow for a user.
But there's an even more important difference between themes and epics. While the stories that comprise an epic may be completed independently, their business value isn't realized until the entire epic is complete. This means that it rarely makes sense to deliver an epic until all of the underlying stories are complete. In contrast, while stories comprising a theme are related, each is independent enough to be delivered separately and still provide some measurable sense of business value.

##Examples Of A Theme And Epic

* As a salesperson, I'd like for the UI of the application to remain responsive while the report is loading, so I can cancel the report if desired.
* As a developer, I'd like to pre-aggregate and cache the sales numbers as of the previous day, so they do not need to be recalculated each time the report is run.
* As a developer, I'd like to generate the HTML table containing the sales numbers on the server and send it pre-rendered to the client, so it no longer has to be rendered by JavaScript on the client.

Each of these stories has the potential to improve the performance of the report. However, while each story contributes to the same overarching goal, they do not need to be completed in a specific order. 
Furthermore, each story could be delivered independently from the others and still provide some measurable benefit to the end user.
For these reasons, these stories are best grouped into a theme rather than an epic. 

* As an administrator, I'd like to send an email to a new salesperson containing a tokenized access link, so they can temporarily access the system in order to set their password.
* As a salesperson, I'd like to edit my profile, so I can set my password.
* As an administrator, I'd like to ensure that all salespeople's passwords meet corporate strength requirements, so I can harden access to the system.

Each individual story paints a deeper picture of what's actually happening in the system than the original epic ever could. In the least, this may highlight new interactions with the existing system that may increase or decrease the estimates.
Next, the stories comprise a work flow to users. Namely, they provide no measurable business value on their own. 
For these reasons, these group of stories may often be thought as an epic.

[[https://www.scrumalliance.org/community/articles/2014/march/stories-versus-themes-versus-epics|1]] 


##How Do I Write User Stories?
A well-format user story should be :
* Independent - to develop in any sequence.
* Negotiable - to avoid too much detail; to keep them flexible.
* Valuable - Users or customers get some value from the story.
* Estimatable - To use them for planning.
* Small - Large stories are harder to estimate and plan. By the time of iteration planning, the story should be able to be designed, coded, and tested within the iteration.
* Testable- Document acceptance criteria, or the definition of done for the story, which lead to test cases.
These are called the criteria of Bill Wake's INVEST acronym.

###When Do I Add Detail?
Accepted criteria define the features of user stories more detailed. Accepted criteria are simple sentences. They show the functionality of user stories when the implementation of user stories is finished.

[[https://help.rallydev.com/writing-great-user-story|2]] 