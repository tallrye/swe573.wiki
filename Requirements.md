In this wiki, we'll be defining the main project requirements.

### Definitions & Abbreviations 

* **User:** A general user of the system
* **Teacher:** A user of the system with the role of the teacher
* **Learner:** A user of the system with the role of the learner
* **Topic:** A general category of a discussion created by a teacher for learners to explore
* **Glossary:** Collection of distinctive explanations regarding to the elements described within the Topic
* **Learning-Path:** A consecutive collection of Quizzes created by a teacher
* **Quiz:** A collection of questions created by a teacher as a step of a Learning-Path
* **Quiz-Session:** Session of a quiz where a learner can only have one chance to give answer to each question
* **API:** [WikiData API](https://www.wikidata.org/wiki/Wikidata:Main_Page)

### Requirements

* Users shall be required to login in order to use the platform
* Teacher shall be able to create a Topic with a title and short-description
* Teacher shall be able to edit an existing Topic's short-description
* Teacher shall be able to extract some words out of the Topic title
* Teacher shall be able to search the extracted keywords in the API and see the results
* Teacher shall be able to choose from API result-set and relate the keyword with specific API entry
* Teacher shall be able to create a Glossary for a Topic from keyword-API matchings
* Teacher shall be able to create a Learning-Path for a Topic
* Teacher shall be able to create a Quiz as a Learning-Path step
* Teacher shall be able to create n questions for a Quiz
* Teacher shall be able to create n options for a question
* Glossary shall have items which are explorable by other teachers and learners
* A Question shall only have one correct answer among its options
* A teacher shall not be able to delete a Topic since there might be learners
* A teacher shall be able to archive a Topic without deleting. This will only affect the visibility of the Topic.
* A learner shall be able to browse Topics through a topic-list
* A learner shall be able to click on a Topic and see the details of a Topic such as its short-description, Glossary and the learning path
* A learner shall be able to take-on a Learning-Path and start with the first Step
* A learner shall be able to exit the Learning-Path at anytime
* A progress of a learner in a Learning-Path shall not be deleted when learner exited from a Learning-Path
* A progress of a learner in a Quiz-Session shall be deleted when learner exited from a Quiz-Session
* Learner shall not be able to enter to the next steps of a Learning-Path without passing the current step unless it is the first step
* Learner shall be able to repeat a Quiz-Session if he/she fails 
* Learner shall not be able to pass a Quiz without answering all the questions correctly in single Quiz-Session
* Quiz-Session shall be finished when all questions are answered by the learner
* Learner shall be notified to be successful or not when Quiz-Session is finished
* Learner shall be notified when Learning-Path is completed
* Teachers shall be able to browse Topics through a topic-list
* Teachers shall be able to click on a Topic and see the details of a Topic such as its short-description and Glossary
* System shall use Java as a back-end language
* System shall use MySQL as a database
