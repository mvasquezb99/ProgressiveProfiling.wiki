## Section 1: Introduction  

### Problem Description and Software Solution  

When a candidate enters Magneto for a job opportunity, they can select many options. According to Ocupacol, there are more than 678 occupational profile records, and users often do not know which one they belong to. Additionally, the process of collecting information about the candidate becomes tedious, leading many users to leave their profiles incomplete and abandon the selection process.

To address this, we propose a model for Magneto that refines candidates professional profiles using progressive profiling techniques and data analysis. This will enhance the user experience and make job searches more effective.

To achieve this, a software solution will be designed to begin profiling users from their initial registration. It will leverage strategies to ensure a seamless user experience, encouraging users to provide key information. This data will then be processed using algorithms to segment and define the professional profile of each Magneto candidate.


### Team and Roles  
| Name | Role | Responsibilities |
|------|------|----------------|
| **Tomas Pineda** | **Scrum master** | **Facilitates agile processes and ensures team collaboration.** |
| **Emanuel Patiño** | **Product Designer** | **Creates designs, prototypes, and defines product aesthetics.** |
| **Esteban Muriel** | **Architect** | **Designs system architecture, ensures scalability, and sets technical standards.** |
| **Miguel Vasquez** | **UX** | **Enhances user experience through research, wireframing, and usability testing.** |
| **Manuel Villegas** | **Tester** | **Identifies bugs, validates functionality, and ensures software quality.** |

### Target Audience and Context  

There are many different job positions available, and often, several of them are very similar. Sometimes, the only difference is the title, making it difficult for users to know where they fit in. As a result, they struggle to provide a specific answer when it comes to identifying their profession.

The main goal of this project is to target an audience that uses Magneto but cannot identify their profession. For some, the extensive list of possible job titles can be overwhelming. We aim to help users interact with our services in a more personalized manner, thereby increasing their chances of discovering job opportunities that align with their interests.

As a result, users will have a more satisfying experience using Magneto's services, and their likelihood of finding suitable job opportunities will significantly increase.

![Image](https://github.com/user-attachments/assets/12abb25d-101a-4542-8227-14701bd168db)


### Description of the Process of the Iteration  
 
The process is in the following link:
[Diagram](https://eafit-my.sharepoint.com/:u:/g/personal/mvasquezb_eafit_edu_co/ERgq8XtKB71KqdCaBsuBGHgBDNp6fqC6-_fm6NFhey5OHg?e=V3dv4z&action=edit&or=PrevEdit)

### Glossary of Terms  

Progressive Profiling: A technique that gradually collects user information over time, rather than all at once, to reduce friction and improve user experience. It ensures users are not overwhelmed and provides a more personalized interaction.

Occupational Profile: A comprehensive description of the skills, knowledge, experience, and qualifications required for a specific job or profession. It outlines the key responsibilities, competencies, and attributes needed to perform effectively in a particular role.

User Experience (UX): The overall experience a person has when interacting with a product, system, or service, taking into account aspects such as usability, accessibility, and efficiency. It focuses on designing solutions that meet user needs and provide meaningful and enjoyable interactions.

Data Analysis: The process of systematically examining, transforming, and interpreting data to uncover patterns and trends. It involves using statistical and computational methods to make informed decisions or solve problems based on the information derived from the data.

Algorithm: A set of steps, instructions or rules designed to solve a specific problem or perform a task. It processes input data, applies logical or mathematical operations, and produces an output, often used to automate decision-making or optimize processes.

---

## Section 2: Requirements & Research  

### Functional Requirements (Brainstorm)

* The user must be able to deny or accept an example profile. 
* The system must send the resulting profiles to Magneto. 
* The user must be able to enter their name, email address, and education through the user interface.
* The user must be able to select the professional occupations they identify with the most.
* The system must implement an algorithm to categorize users into different professional occupations.
* The system must display various professional occupations relevant to the user
* The system must display different candidate profiles to the user 
* The system should receive Google Analytics data from Magneto’s platform 
* The system should utilize Google Analytics data to update an existing profile 
* The system must create a profile for the users who use the app for the first time.
* The system must validate all user inputs (e.g., email, birthdate, etc.)
* The system should periodically send questions to the user, allowing for profile updates with non-deductible information.
* The system must save the user-generated profile on the database. 
* The system shall track and store the user's selections (accepted and denied profiles) in the database.
* The system shall dynamically adjust the suggested profiles based on previous user selections.
* The system shall implement a progress indicator to inform users how far they are in the profiling process.
* The system shall redirect users to the main page after their profile is generated.
* The system shall allow users to retake the profile selection process if they believe the generated profile is inaccurate.
* The system should notify the user that the profiling process has been successful before exiting the web.
* The system shall notify users via email or push notifications when their profile has been refined.

[Requirements](https://github.com/users/mvasquezb99/projects/4)

<img src="https://github.com/user-attachments/assets/2a159d8e-d323-44c9-89df-e7cd751e5a2d" width="200">
<img src="URL_IMAGEN_2" width="200">
<img src="URL_IMAGEN_3" width="200">

![Image](https://github.com/user-attachments/assets/2a159d8e-d323-44c9-89df-e7cd751e5a2d)

![Image](https://github.com/user-attachments/assets/c3706b5c-cbe3-45b6-8c5d-ed25e27eb60a)

![Image](https://github.com/user-attachments/assets/e025eab8-33b7-4c57-be74-26e145fd7b6e)
  

### Exploration of Background  
 
Now, let's look at some applications within our field of study that have used progressive profiling as a way to provide appropriate recommendations to their users:

[LinkedIn](https://www.linkedin.com/signup/cold-join?session_redirect=https%3A%2F%2Fwww.linkedin.com%2Ffeed%2F)

LinkedIn is an application that helps people find new opportunities and connect with professionals in the workforce. From the beginning, LinkedIn allows users to register simply by entering an email, a name, and a password. However, over time, users gradually add key aspects to their profile, such as work experience, skills, etc. These elements are essential since LinkedIn personalizes the user experience and displays job vacancies or people that best match their information.
Although LinkedIn has not published specific details about the implementation of progressive profiling, the platform employs strategies aligned with this approach to enhance user experience and provide personalized recommendations.
Our application aims not just for users to enter their information manually, but to narrow down the vast number of job profiles as much as possible. Instead of requiring users to fill out surveys or sections about their information, we replace this process with profile identification through interactions and brief questions.


Some LinkedIn’s screens:

<img src="https://github.com/user-attachments/assets/f340d84e-deda-44cd-af73-192e487f5f6a" width="300" height="200" alt="Description of Image 1">
<img src="https://github.com/user-attachments/assets/e84a8dfd-ddc1-4065-990f-06ebd2cc07dd" width="300" height="200" alt="Description of Image 2">



[Amazon](https://www.amazon.com/)

Amazon implements the idea of progressive profiling by gradually gathering information on user's searches, previous purchases, ratings and reviews, wish lists, and other activities. Amazon can provide customers with a customized experience as a result.
Our application's goal is to collect user interactions to allow our algorithm to customize users' profiles. We intend to employ Google Analytics technologies to monitor this activity to accomplish this.
However, since our goal is to create an accurate profile with the fewest number of clicks, we do not concentrate on such a large procedure as Amazon. We anticipate that consumers will not spend a lot of time on the website perusing and completing questionnaires.

Some Amazon’s screens:

<img src="https://github.com/user-attachments/assets/3f003245-aa80-439b-a203-22130cf2ec5d" width="300" height="200" alt="Description of Image 1">
<img src="https://github.com/user-attachments/assets/62808b0b-8728-4f1b-b612-71bc350396e9" width="300" height="200" alt="Description of Image 2">



Algorithms:
Content-based filtering is an algorithm used for making recommendations based on various methods, including item descriptions, tags, and other known data. It aims to identify user preferences using information that is not explicitly known. The algorithm analyzes personal user information based on interactions, likes, and dislikes related to different item features. The goal is to attribute key characteristics to the items displayed to the user, allowing the algorithm to align closely with the user's true profile and suggest the items they are likely to prefer most. This can be accomplished through learning techniques such as decision trees, cluster analysis, Bayesian classifiers, and more.

Collaborative filtering is a recommendation method based on user interactions and behaviors. This method uses approaches such as the KNN-based collaborative filter applying the K-Nearest Neighbors algorithm to create recommendations. This collaborative filtering strategy is based on the notion that if two users have liked the same items in the past, they are likely to maintain similar preferences in the future.To determine the K nearest neighbors and offer suggestions based on their preferences, the K-Nearest Neighbors machine learning method measures the distance between users using several metrics, such as cosine similarity.

---

## Section 3: System & Planning  

### Story Mapping  

![Image](https://github.com/user-attachments/assets/54cffbc8-7885-4f9d-832e-7f4c73b1e64d)
https://miro.com/app/board/uXjVLiUz8OU=/

### Backlog + Sprint Planning 

The planning of Backlog and Sprint 1 was done based on the needs of the product to achieve an MVP and its difficulty. The following link shows the backlog where the requirements are already distributed by sprints.

https://github.com/users/mvasquezb99/projects/4


### Architecture Design  
 

### Scope  
  
As mentioned earlier in this document, the primary goal of this project is to help new Magneto users feel comfortable by minimizing the number of questions they need to answer. This approach allows us to gather the necessary information to identify the best professional profile and occupation for them, even if they are unsure about which occupation they identify with.

This application will enable users to access all of Magneto's available services, such as the job openings they provide, with minimal clicks. Additionally, it will help Magneto collect profile information more quickly and minimize the number of users who find the login process tedious.

An additional solution that the project will offer is the capability for user profiles to develop based on their engagements with Magneto's services on their website, by implementing and setting up web analytics services.


### Dimension of the System and Non-Functional Requirements  

- The system must make profile suggestions within 2 seconds
- The interface must be intuitive for users.
- The information entered by the user must be secure
- All operating systems must support the system 
- The system must have good maintainability
- The system design must be modular to allow future enhancements.
- Provide thorough documentation for both users and developers.
- The system must provide meaningful error messages for error handling
- The system error rate must be below 0.01% for all operations
- The system must receive approval from the users to use their data.
- The system shall continuously improve its profiling algorithm based on user interactions.

### Domain Model  

The business domain of our project is professional profiling for job candidates in the Magneto platform. It focuses on collecting user responses through progressive profiling techniques, analyzing the data with algorithms, and suggesting the most suitable occupational profiles. The goal is to enhance user experience, reduce abandonment, and provide accurate career recommendations. This project has a lot of entities that represent the main domains of the product, those are: 

The candidate, who is the user seeking job opportunities, would provide personal and professional information that will help to achieve the project objective.
 
OccupationalProfile, this will be the different types of professional profiles we will have to classify the candidates, for this we will support in the Ocupacol 678 profiles.

Answers, the candidates' responses to different interactions and questions, will help us to create a good algorithm that refines candidates' profiles.

Questions, These will be part of the interaction with the user that will allow us to know them more.

The diagram is in the following link:
[Diagram](https://drive.google.com/file/d/1sVonCblqo1oEADhhbDjVWGyKoyXE3Fet/view?usp=sharing)

### Components Description  

**User Interface**: This component is responsible for the user's initial interaction. Through this interface, we collect the basic data needed to create a preliminary professional profile.

**Profiling Module**: A core component of our solutions phase one, this module receives initial data from the user interface and generates a personalized profile using recommendation algorithms trained on a large dataset of other candidates registered in Magneto. Additionally, it is responsible for providing these generated profiles to the Magneto system, which will retrieve them for its use. 

**Updating Module**: A core component of Phase Two of our solution, this module receives data from the Google Analytics API and captures various user interactions within Magneto's system. These interactions may include applied jobs, likes, dislikes, viewed jobs, and other metadata that will help the Updating Module modify a user's previous profile.

**Database**: The primary data persistence component, responsible for storing and managing the profiles generated by the Profiling Module, ensuring efficient retrieval and availability for further processing.

**MAGNETO System**: The primary consumer of the data generated by the Profiling Module, representing our client and utilizing the processed profiles for its operations. It should not be known by any other components, working as an isolated system from our solution.

**Google Analytics API**: External component that is essential for tracking user interactions with Magneto's site. This component provides the AnalyticsData interface, which is required by the updating component to improve user profile personalization.

### Components System Diagram  

![Image](https://github.com/user-attachments/assets/49688faa-1ac5-4a34-9dd8-a34764edbb1d)
The diagram is in the following link:
[Diagram](https://drive.google.com/file/d/1iF8AukoBlKlNs-97ULTo-yyeBVamZBpD/view?usp=sharing)