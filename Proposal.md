## Vision Statement
	
Help students maximize their academic success by providing course-instructor reviews and optimal course selections to achieve the best possible learning experience.

## Motivation

Course selection is one of the most crucial decisions a student must make in their university life. Both course content and instructor are equally important and have a huge impact on a student's overall course experience. Despite this, university students have very little or no insight into what they are signing up for. Sometimes they do not even realize this until later in the course, which ends up in either them withdrawing or receiving an unsatisfactory grade. SimpliPass is a cross-platform mobile and web application that aims to solve this problem by curating section reviews and recommending the best available instructor for a course.

Compared to existing competition, SimpliPass offers a unique feature of reviewing a combination of course and instructor (section) rather than just individual courses or instructors. We believe every instructor has their niche and they are likely to make a difficult course more enjoyable and understandable if it falls under their area of expertise. By bringing the best of both worlds together, our review system resolves the hassle of manually relating them. Also, we are envisioning to introduce features like elective recommendations and course load suggestions per term, making SimpliPass a one-stop destination for all academic planning needs. Not only does this make SimpliPass a valuable tool for the students, but it also gives it a significant competitive advantage over existing solutions.

## Objective and Measurable Success Criteria

We will consider our project a success based on the following criteria:

* If 70% of users find the application's recommendations valuable and helpful constituting an overall better academic experience.
* If we can retain at least 40% of our users each term along with 10% new users, observing a consistent growth.  
* If we observe at least a 5% increase in the average grades of our sample user groups.




# Technical Details


## Virtual Server

We will be using Amazon Web Services since it is compliant with our other choices and
provides an adequate free version, as well as having very good documentation. AWS
provides scalable computing capacity in the cloud making application development and
deployment much faster. It offers numerous services with virtual servers and storage with
configurable security and network settings keeping scalability in mind.

## Server, Framework and Programming Language 

We have decided on using ASP.NET (C#) for our server-side and ReactJS for our clientside
web application. Due to some team members already having some familiarity with
C# it would be easier for the team to quickly transition into development. Also, C# is one
of the top programming languages with great support and resources online. ReactJS is
chosen mainly because of its reusable components, good compatibility, ease of
deployment and huge community support together with excellent marketability in terms
of employment prospects.

For mobile applications, we have chosen Xamarin to build applications for both Android
and iOS. One of the main reasons for choosing Xamarin was because of its ability to build
cross-platform mobile applications with just one shared codebase seamlessly. Even
though most of the team members are not so familiar with Xamarin yet but everyone is
enthusiastic to learn and build our mobile applications with such a cross-platform tool.  

## Data Storage Technology

For data storage, we will be using a non-relational database like NoSQL. So far we have
explored only relational databases through university courses and we are hoping to
explore other types of databases through this project. In addition, nowadays more and
more applications use NoSQL databases and the popularity of Azure and AWS NoSQL
workbenches (CosmoDB and DynamoDB) are rapidly growing.

## Repo and Project Management Board

* GitHub repo - https://github.com/darshanpandhi/SimpliPass

* Trello Board - https://trello.com/b/vbJGemuo/comp-4350-project

## User Stories
	
We have considered the following user stories which are categorized in terms of priority. The highest-priority stories that will form our minimum viable product (MVP) are as follows

### High-Priority User Stories (MVP)

* As a user, I want to be able to view a course and its rating to know its difficulty level.
* As a user, I want to be able to view course-specific instructor ratings so that I can choose the best available section with the best instructor available.
* As a user, I want to be able to rate a course's difficulty to help other users.
* As a user, I want to be able to rate a course section to share my experiences with other users.

### Other User Stories

* As a user, I want recommendations for popular elective courses that have a lighter workload.
* As a user, I want to plan my course load for a term based on combined course difficulty levels.

### Data Model

The following diagram is a data model diagram that shows the important entities in our project and the relationship between them.

![Data Model](https://github.com/darshanpandhi/SimpliPass/blob/master/src/images/data_model.png)

