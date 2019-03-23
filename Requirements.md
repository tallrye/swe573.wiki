In this wiki, we'll be defining the main project requirements.

### Definitions & Abbreviations 

* **User:** A general user of the system
* **Teacher:** A user of the system with the role of the teacher
* **Learner:** A user of the system with the role of the learner
* **Topic:** A general category of a discussion created by a teacher for learners to explore
* **Glossary:** Collection of Topics
* **Wiki Content:** A wiki snippet created by the teacher
* **Learning-Path:** A consecutive collection of Quizzes and/or content related to the Topic created by a teacher
* **Quiz:** A collection of questions created by a teacher as a step of a Learning-Path
* **Quiz-Session:** Session of a quiz where a learner can only have one chance to give answer to each question
* **API:** [WikiData API](https://www.wikidata.org/wiki/Wikidata:Main_Page)

### Requirements

**1.	Non-functional Requirements**

1.1.	System shall use one of the following database systems: MySQL, PostgreSQL or MongoDB

1.2.	System shall be written Python or Java based frameworks

1.3.	System shall have a user-interface that can run in all modern browsers

1.4. 	Developed application should be deployed to web

1.5.	System language shall be English

1.6.    System development shall be followed via Github

1.7. 	Users shall be required to login in order to use the platform


**2.	Topic Requirements**

2.1.	Glossary shall have items which are explorable by other teachers and learners

2.2.	A Topic shall have one or more Learning Paths

2.3.	A Learning Path shall have a quiz and/or a content

2.4.	A Question shall only have one correct answer among its options

2.5.	All users shall be able to browse Topics through the Glossary

2.6.	All users shall be able to click on a Topic and see the details of a Topic


**3.	Teacher Requirements**

3.1.	Teacher shall be able to create a Topic with a title and short-description

3.2.	Teacher shall be able to search from API to relate the keyword with specific Wiki entry

3.3.	Teacher shall be able to create a set of wiki-labels for a Topic from keyword-API matchings

3.4.	Teacher shall be able to create a Learning-Path for a Topic

3.5.	Teacher shall be able to create a Quiz for a Learning Path

3.6.	Teacher shall be able to create a content for a Learning Path

3.7.	Teacher shall be able to create several questions for a Quiz

3.9.	Teacher shall be able to create several options for a question

3.10.	Teacher shall be able to relate a question with a wiki-label that's been created for the Topic

3.11.	A teacher shall not be able to delete a Topic since there might be learners


**4.	Learner Requirements**

4.1.	A learner shall be able to click on a Topic and see the details of a Topic such as its short-description, Wiki-Content and the learning paths

4.2.	A learner shall be able to take-on a Learning-Path and start with the first Step

4.3.	Learner shall not be able to enter to the next steps of a Learning-Path without passing the current step unless it is the first step

4.4.	Learner shall be able to repeat a Quiz-Session if he/she fails 

4.5.	Learner shall not be able to pass a Quiz without answering all the questions correctly within a single Quiz-Session

4.6.	Quiz-Session shall be finished when all questions are answered by the learner

4.7.	Learner shall be prompted to be successful or not when Quiz-Session is finished

4.8.	Learner shall be notified when Learning-Path is completed



