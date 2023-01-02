This page is created to document User Stories, Elicitation Questions and Scenarios for the term project.

Terminologies of Notebook+ Application:
* Memory: The user can copy a link from Instagram, Facebook, Linkedin, Twitter, and Pinterest and share the link with the user's own comments.
Users and users' friends can comment under the memory.
The act of writing a memory is called memorizing.
Memories can be up to 200 characters long of comment, including spaces, and can include URLs from other applications.


* The user should be able login with its username or email and password. 
* The user should be able to register to the system with its name, surname, The username and password. 
* The user should be able to reset its password.
* The user should be able to change its user information.
* The user should be able to change its profile picture.
* The user should be able to add a profile picture.
* The user should be able to change its registered mail address.
* The system shall let the user create a memory containing a title, contents, and link from another application.
* The system shall let the user edit a memory containing a title, contents, and link from another application.
* The system shall let the user delete a memory containing a title, contents, and link from another application.
* The system should have an advanced search function that can search for specific string values, and sort them alphabetically.
* The system shall allow users to add friends.
* The system shall allow users to see friendship requests.
* The system shall allow users to accept or decline friendship requests.
* The system shall allow users to see friends' memories on the home page.
* The system shall allow users to share a LinkedIn post link, an Instagram post link, a Facebook post link, a zoom chat message, a google meet chat message, Microsoft teams chat message, an Instagram story link, a Twitter tweets link, a Facebook page link, a youtube video link, a Twitter user profile link, a Trendyol product link, Sahibinden page link, a Trendyol collection link, N11 product link, a Hepsiburada product link, a Ciceksepeti product link, a Letgo product link,  on their profile with their own comments as a memory.
* The system shall allow users to see all the memories users shared on their profile pages sorted based on time.
* The system should have a web application.
* The system should keep passwords encrypted in the database.
* The system should be written with Java and Spring Framework.
* The system should use PostgreSQL.
* The system should be dockerize.
* The user should be able to change the application language.


## Elicitation Questions

* What is the problem?
* How will the user use this project?
* Where would the user access this project?
* Is there any other way to accomplish this problem?
* How long does a user post need to be stored?
* Can a user produce and post their own content without quoting from another application?
* What if a user shared a post she liked on Twitter in the application and that post was deleted, how does the program behave?
* What if a user shared a post she liked on Instagram in the application and that post owner has private account, how does the program behave?
* Is there any other way to accomplish this?
* When will this project be used?
* How do people give reaction to posts?
* How do people react to posts?
* What is the end result of doing this project?
* Does this project meet the needs and solve the problem we’re trying to solve?
* How might we think about this project a bit differently?

## Persona 1:

Furkan is a software developer. Furkan is also very interested in music. He enjoys recording what he discovers, especially software and music while surfing his social media accounts. However, he has difficulty in finding the relevant content, as he sometimes takes screenshots of what he has recorded, and sometimes adds it to the important ones in the relevant social media account.


## Persona 2:

Figen is a housewife and has two children. He likes to browse social media, find recipes, keep them and try them whenever he can. The speeches spoken by their children in meetings with the parents of their classmates on zoom or meet need to take notes. Sometimes it gets lost between the notes. He thinks he needs a tool in this regard.

## Persona 3:

Tuğçe is a doctor and acts in the theater. He participates in plenty of online events in these two areas. He takes lots of notes at conferences and writes down the speakers and what he has learned. He doesn't like having to carry papers with him. They like to share the notes they took with their friends among themselves. However, since this is in the form of sharing photos of notes on paper, it can be difficult to find content that was shared a month or a year ago.

## Scenarios

Scenario 1
1. User likes one of the content and clicks the share button.
2. User taps the share with our project button.
3. User is navigated to the post details screen.
4. User writes his/her comment to share with content.
5. User taps the post and the content details are posted.

Scenario 2
1. User navigates to the post listing page
2. User selects a post from a list
3. User looks at the post details and notices an error
4. User taps the “more” button and selects “modify”
5. User corrects the error
6. User taps save and the post details are updated
