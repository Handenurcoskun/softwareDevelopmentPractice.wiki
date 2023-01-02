SWE 573 Report

[**Honor Code](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.5ke8q4posfwo)	[1**](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.5ke8q4posfwo)**

[**Test User](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.rb7125r1kvhi)	[2**](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.rb7125r1kvhi)**

[**3rd Party Softwares](#_8zzqd7dwghm9)	**2****

[**Project details](#_luumh4r5dx20)	**3****

[Overview](#_hgtsgp6tqxjv)	3

[Software Requirements Specification](#_fhcupu8994yt)	3

[Elicitation Questions](#_fgbtmiyedw51)	3

[The User Stories](#_30zdt4jw144z)	4

[Scenarios](#_z7dqjif8e9yt)	4

[Scenario 1](#_5phdmlh8lvqq)	4

[Scenario 2](#_rclkrbyo8v9k)	4

[Scenario 3](#_rjmud9sakc1q)	5

[Requirements](#_mf7sua1t7uoq)	5

[Design (Software & Mockups)](#_uavxvsfz239c)	6

[UML diagrams and images](#_57a05sa4t96f)	9

[Status of your project](#_z7dh0e23yc5x)	9

[Status of Deployment](#_8zk9fdfq1wxv)	10

[System manual](#_jb2a4x4vk9as)	10

[User manual](#_2iyhxp5m5ljb)	11

[Authentication](#_xlvwphi0azm1)	11

[6. Reset password (http://18.184.51.118/account/reset-password)](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.st1nlnv2bkvw)	[15](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.st1nlnv2bkvw)

[7. Search Bar](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.ad0tkd7g0i9j)	[15](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.ad0tkd7g0i9j)

[8. Comment](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.e18e6ea033ny)	[15](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.e18e6ea033ny)

[9. Update Profile (http://18.184.51.118/account/profile-update)](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.ekwmmwwt7tzv)	[16](https://docs.google.com/document/d/1OXTvuHS1ajRVNcxNshAFzSmaqIHFRJclhYTuq1956fM/edit#heading=h.ekwmmwwt7tzv)

[Test results (unit & user)](#_fcgopkfg7ye)	17

[Demo](#_qtksabdema63)	17

[**References](#_gy2d6mz6amae)	**17****

#


#

# Honor Code

Related to the submission of all the project deliverables for the Swe573 2022 Fall semester project reported in this report, I, Handenur Coşkun, declare that:

- I am a student in the Software Engineering MS program at Bogazici University and am registered for Swe573 course during the 2022 Fall semester. 
- All the material that I am submitting related to my project (including but not limited to the project repository, the final project report, and supplementary documents) have been exclusively prepared by myself.
- I have prepared this material individually without the assistance of anyone else with the exception of permitted peer assistance which I have explicitly disclosed in this report. 


Handenur COŞKUN

#


























# Project Repository
***Link:[ ](http://18.184.51.118)<http://notebookplusapp.us-east-1.elasticbeanstalk.com/>*** 

***Git Repository:*** <https://github.com/Handenurcoskun/softwareDevelopmentPractice> 

***Git Wiki:*** <https://github.com/Handenurcoskun/softwareDevelopmentPractice/wiki> 
# Test User 
The user ids and other information I need when testing your deployed system.

Notebook Plus Users:

admin role:

username:admin

password:admin

user role:

username:user

password:user

# 3rd Party Softwares

A declaration that all work in the project you are submitting is performed by yourself, and the declaration of any 3rd party software you used to abide by the licenses.
## Languages
- Java
- React

Frameworks and other technologies

- Docker
- Spring
- AWS
- PostgreSQL
- Git
- Github
# Project details
## Overview 
Hi! My name is Handenur and I am a SWE-573 student. It is a project report that I developed under the “Software Development Practices” course, on a kind of content saving web application called "Notebook Plus". 

Notebook plus social media platform is aimed to be used to store the links of the posts, messages that we want to remember later. The reason I call it Notebook Plus is because it can be used as a smart note taking area.

## Software Requirements Specification 
Elicitation Questions

- What is the problem?
- How will the user use this project?
- Where would the user access this project?
- Is there any other way to accomplish this problem?
- How long does a user post need to be stored?
- Can a user produce and post their own content without quoting from another application?
- What if a user shared a post she liked on Twitter in the application and that post was deleted, how does the program behave?
- What if a user shared a post she liked on Instagram in the application and that post owner has private account, how does the program behave?
- Is there any other way to accomplish this?
- When will this project be used?
- How do people give reaction to posts?
- How do people react to posts?
- What is the end result of doing this project?
- Does this project meet the needs and solve the problem we’re trying to solve?
- How might we think about this project a bit differently?

Terminologies of Notebook+ Application

- Memory: The user can copy a link from Instagram, Facebook, Linkedin, Twitter, and Pinterest and share the link with the user's own comments. Users and users' friends can comment under the memory. The act of writing a memory is called memorizing. Memories can be up to 200 characters long of comment, including spaces, and can include URLs from other applications.



`	`Requirements:

- The user should be able login with its username or email and password.
- The user should be able to register to the system with its name, surname, The username and password.
- The user should be able to reset its password.
- The user should be able to change its user information.
- The user should be able to change its profile picture.
- The user should be able to add a profile picture.
- The user should be able to change its registered mail address.
- The system shall let the user create a memory containing a title, contents, and link from another application.
- The system shall let the user edit a memory containing a title, contents, and link from another application.
- The system shall let the user delete a memory containing a title, contents, and link from another application.
- The system should have an advanced search function that can search for specific string values, and sort them alphabetically.
- The system shall allow users to add friends.
- The system shall allow users to see friendship requests.
- The system shall allow users to accept or decline friendship requests.
- The system shall allow users to see friends' memories on the home page.
- The system shall allow users to share a LinkedIn post link, an Instagram post link, a Facebook post link, a zoom chat message, a google meet chat message, Microsoft teams chat message, an Instagram story link, a Twitter tweets link, a Facebook page link, a youtube video link, a Twitter user profile link, a Trendyol product link, Sahibinden page link, a Trendyol collection link, N11 product link, a Hepsiburada product link, a Ciceksepeti product link, a Letgo product link, on their profile with their own comments as a memory.
- The system shall allow users to see all the memories users shared on their profile pages sorted based on time.
- The system should have a web application.
- The system should keep passwords encrypted in the database.
- The system should be written with Java and Spring Framework.
- The system should use PostgreSQL.
- The system should be dockerize.
- The user should be able to change the application language.

### Scenarios
#### Scenario 1
**Persona name**: Furkan Kara

**Job:** Software developer

**Age:** 23

**Back Story:** Furkan is a software developer. Furkan is also very interested in music. He enjoys recording what he discovers, especially software and music while surfing his social media accounts. However, he has difficulty in finding the relevant content, as he sometimes takes screenshots of what he has recorded, and sometimes adds it to the important ones in the relevant social media account.
#### Scenario 2
**Persona name:** Mete Uzun

**Job:** Development manager

**Age:** 32

**Hobbies:** Likes to discover new places!

**Back Story:** Jason is a 32-year-old business development manager at a tech startup. He is driven and ambitious, and always looking for ways to improve his skills and advance his career. Despite his busy schedule, Jason values a good work-life balance and makes time for his hobbies and interests outside of work. He is a passionate traveler and an avid runner, and enjoys trying out new restaurants and craft breweries in his free time. Jason is also a social person and loves staying connected with his friends and family through various social media platforms. He uses your app to plan and share his activities and interests with his network, and to keep track of the things he wants to do and discover in the future.
#### Scenario 3
**Persona name:** Figen Saka

**Job:** housewife

**Age:** 35

**Hobbies:** cooking

**Back Story**: Figen is a 35-year-old housewife with two young children. She loves staying connected with her friends and family through social media, and spends a lot of time browsing for new recipes to try. Figen is a busy mom who juggles taking care of her kids with her responsibilities at home, and sometimes finds it hard to keep track of everything. She is always looking for ways to streamline her life and make things easier. One challenge Figen faces is taking notes during the meetings with her kids' classmates' parents on Zoom or Meet. She often loses track of important points and wishes she had a tool to help her stay organized. In her free time, Figen enjoys cooking and trying out new recipes, and loves sharing her creations with her friends and family. She is also an avid reader and enjoys spending quiet moments with a good book.


## Design (Software & Mockups)
Mockups for Web Application!
## Sign In Page
![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 001](https://user-images.githubusercontent.com/75884176/210277784-26367b2f-3a55-4655-b252-095222a31c82.png)
## Sign Up Page
![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 002](https://user-images.githubusercontent.com/75884176/210277770-11391afc-00dc-4b00-8c09-50aa30b7921a.png)
## Home Page
![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 003](https://user-images.githubusercontent.com/75884176/210277762-e1a0625f-0ca2-4a10-bf2b-89cafeea2bd9.png)

All posts has comment section

![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 004](https://user-images.githubusercontent.com/75884176/210277744-de905a05-78aa-4ebf-9d4b-220714394fa9.png)
## Profile Page
![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 005](https://user-images.githubusercontent.com/75884176/210277736-88256bf5-a7b3-4052-a753-03a9cb354165.png)
## Friends Page
![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 006](https://user-images.githubusercontent.com/75884176/210277722-e898be37-62e7-460e-82a0-a36c52bd106f.png)
## Friend Requests Page
![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 007](https://user-images.githubusercontent.com/75884176/210277714-6b7d4346-26a1-4061-b90a-c8b6be1e7dd2.png)


## UML Diagram

![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 008](https://user-images.githubusercontent.com/75884176/210277699-0c45f218-7252-4e68-8e5b-6f898681d04f.png)

## Status of your project
The status of each requirement (completed is ticked, not completed where completed means it is documented, tested and deployed not ticked) 

+The user should be able login with its username or email and password.

+The user should be able to register to the system with its name, surname, The username and password.

+The user should be able to reset its password.

+The user should be able to change its user information.

The user should be able to change its profile picture.

The user should be able to add a profile picture.

The user should be able to change its registered mail address.

The system shall let the user create a memory containing a title, contents, and link from another application.

The system shall let the user edit a memory containing a title, contents, and link from another application.

The system shall let the user delete a memory containing a title, contents, and link from another application.

The system should have an advanced search function that can search for specific string values, and sort them alphabetically.

The system shall allow users to add friends.

The system shall allow users to see friendship requests.

The system shall allow users to accept or decline friendship requests.

The system shall allow users to see friends' memories on the home page.

The system shall allow users to share a LinkedIn post link, an Instagram post link, a Facebook post link, a zoom chat message, a google meet chat message, Microsoft teams chat message, an Instagram story link, a Twitter tweets link, a Facebook page link, a youtube video link, a Twitter user profile link, a Trendyol product link, Sahibinden page link, a Trendyol collection link, N11 product link, a Hepsiburada product link, a Ciceksepeti product link, a Letgo product link, on their profile with their own comments as a memory.

The system shall allow users to see all the memories users shared on their profile pages sorted based on time.

+The system should have a web application.

+The system should keep passwords encrypted in the database.

+The system should be written with Java and Spring Framework.

+The system should use PostgreSQL.

+The system should be dockerized.

+The user should be able to change application the language.

## Status of Deployment
- Deployed to AWS: http://notebookplusapp.us-east-1.elasticbeanstalk.com/
- Dockerized
## System manual
What are the requirements to run this system and installation instructions (docker). 

1. To boot your project in Docker, first make sure Docker Desktop is installed on the computer. 
1. After that clone the repo in your local with *https://github.com/Handenurcoskun/softwareDevelopmentPractice.git*
1. Open the project in a code editor and navigate to the relevant directory where the code is located.
- cd [nbplus5](https://github.com/Handenurcoskun/softwareDevelopmentPractice/tree/main/nbplus573)73
1. Final step, run with docker
   1. docker  build -t nbp:v1 .
1. Open the Docker Desktop application and run the container which included our image
## User manual
### Authentication

1. **Registration (<http://notebookplusapp.us-east-1.elasticbeanstalk.com/account/register> )**

In order to login, first you need to register with the link down below and the page name is “Register”.

![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 009](https://user-images.githubusercontent.com/75884176/210277667-3effc148-2230-4275-9f6e-b965ea7ea47c.png)

After registering, the system will hold your user status deactivated. For making the user status activated, sign in with admin user(**Username:admin pw:admin**) and navigate to <http://notebookplusapp.us-east-1.elasticbeanstalk.com/admin/user-management?page=1&sort=id,asc> 

Find your new user and click the deactivated button to switch your account status activated.

![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 010](https://user-images.githubusercontent.com/75884176/210277648-987d807e-5edf-46b7-8f7d-16b3bf3924ce.png)


1. **Login (<http://notebookplusapp.us-east-1.elasticbeanstalk.com/login> )**

- You may now log in anytime with your username and password to the system. 

![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 011](https://user-images.githubusercontent.com/75884176/210277635-39b9237f-6ffb-43d9-894e-97766692c0e4.png)

- Now, you are in 🙂

1. **Logout (<http://notebookplusapp.us-east-1.elasticbeanstalk.com/logout> )**

If you want to log out, you may use the “Sign out” button inside the Account.

![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 012](https://user-images.githubusercontent.com/75884176/210277625-64f92584-6d07-4665-a3a4-7af64d30a298.png)



1. **Change User information (<http://notebookplusapp.us-east-1.elasticbeanstalk.com/account/settings> )**
- You can click on the <Sign in> link when you want to change the user information. If you want to make changes to your profile information, you can update your information on this page. You can change your e-mail address, language, name and surname. After completing the changes, you can click the <Save> button to complete the update.
## 
![Aspose Words 5f4c875b-199d-4a8c-91c5-66e9dfd5b96a 013](https://user-images.githubusercontent.com/75884176/210277591-996728a8-e89e-4627-9d80-52da99c20d5f.png)

## Demo

- Demo link of the project: <https://drive.google.com/drive/folders/1DM9HUX2TA3icUanl6TI1ZsE3-Pd1wqVF?usp=sharing>
# References
- Stackoverflow:
  - There are probably hundreds of pages from here.
- Youtube:
  - <https://www.youtube.com/watch?v=6N3elMAzyfU&ab_channel=ArnauGarcia> 
  - <https://www.youtube.com/watch?v=C0Kny4N8erw&ab_channel=ClassicOss>

- [jhipster](https://www.jhipster.tech/docker-compose/):
  - <https://www.jhipster.tech/docker-compose/>
  - <https://www.jhipster.tech/aws/>
  - <https://www.jhipster.tech/running-tests/> 
- Udemy:
  - <https://www.udemy.com/course/spring-ve-react-ile-web-uygulamas-gelistirmek/learn/lecture> 
- Chat GPT
- Postgresql 
- Spring

