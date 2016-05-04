#**Mutirão**

###**Team Members**
|     Evis    |      Brayan     |    Gabriel   |     Ian      |
|:-------------:|:-------------:|:------------:|:------------:|
| ![evis](http://i.imgur.com/eQHRhrm.jpg?2) | ![brayan](http://i.imgur.com/1vZn1BF.jpg?1) | ![](http://i.imgur.com/slpoDsR.jpg?2)             | ![](http://i.imgur.com/ZC0ISOR.jpg?2)              |
| Developer | Scrum Master |  Product Owner |  Developer  |
| el01403n@pace.edu  | bk29400n@pace.edu | gr06604n@pace.edu  | ic34882n@pace.edu  |


###**What is Mutirão?**###
The app is a tool to help people find, promote and organize a very specific, very common in Brazil, type of communal work called “mutirão”. The app is going to use Facebook to leverage reach of the promotion and will use geolocation info so people can see nearby “mutirões” to participate.

###**Idea Proposal**###
> - [Idea Proposal] (https://github.com/paceuniversity/CS3892016team5/wiki/Idea-Page)


###**Calendar**###

> - [Project Calendar](https://calendar.google.com/calendar/embed?src=9u0drlavga9hcdbi91q3opo59k@group.calendar.google.com&ctz=America/New_York)

###**Product Backlog**###
> - [Mutirão - Product Backlog] (https://github.com/paceuniversity/CS3892016team5/wiki/Product-Backlog)

###**Architecture & Design**###
We chose to implement Firebase as our back-end system. The service offers a NOSQL database that can be used to store and retrieve data. It offers an API that uses JSON for its transactions, so the whole content of the database can be thought as a JSON file.
When architecting for Firebase, some design decisions were made. First of all, structures should be as flat as possible, making easy to access data without having to download the whole JSON structure, just by accessing the necessary keys.
In order to represent couples data relations, Firebase suggest always using the key (imagine a dictionary) associated with desired data as the ID for the relation.
As we can see on the image below, there are two main entities: User and Events. Those entities will mainly hold all the information need for the App.
We can see an example of how a relationship between data works in Firebase looking at the fields ‘events_created’, ‘events_participating’ and ‘creator’. The placeholder (event_id or user_id) will be replaced for the actual key that index the user or the event within their respective dictionaries.

|![Firebase](http://i.imgur.com/rNTvbwt.png?2) |                                                                            ![Image](https://github.com/paceuniversity/CS3892016team5/blob/master/Demos/Screen%20Shot%202016-04-12%20at%207.39.57%20PM.png)|
|:-------------:|:-------------:|
[[https://github.com/paceuniversity/CS3892016team5/blob/ProfileView/Demos/Architecture%20Diagram.png]]





> -  1. Mapkit - Apple's default map implementation Classes/delegates
> -  2. CocoaPods - Open source libraries/command line tools to help implement certain features such as Firebase
> -  3. Viewcontrollers/Scenes - The core functions of our application
> -  4. TableViews - A controller to implements lists/interactions with our app
> -  5. Firebase - The core of our app. Observes any changes to our map/events/users and updates the database JSON
 


###**Content**###
> - [Questionnaire] (https://github.com/paceuniversity/CS3892016team5/wiki/Questionnaire)
> - [Pictures] (https://github.com/paceuniversity/CS3892016team5/wiki/Pictures)
> - [Links] (https://github.com/paceuniversity/CS3892016team5/wiki/Links)

###**Sprints/Demos/Scrums**###
> - [Sprint 1 Retrospective] (https://github.com/paceuniversity/CS3892016team5/wiki/Retrospective)
> - [Sprint 2 Retrospective] (https://github.com/paceuniversity/CS3892016team5/wiki/Retrospective-2)
> - [Sprint 3 Retrospective] (https://github.com/paceuniversity/CS3892016team5/wiki/Sprint-3-Retrospective)
> - [Demos] (https://github.com/paceuniversity/CS3892016team5/tree/master/Demos)
> - [Scrums] (https://github.com/paceuniversity/CS3892016team5/wiki/Scrums)

###**Process Description**###
> - Reflection on the process used during the project (to be done at the end of the semester)

###**Communication**###
> - Slack App
> - Email
> - Text
> - In-Class Meetings

###**Tools**###
* [Tools] (https://github.com/paceuniversity/CS3892016team5/wiki/Tools)