# Sprint 3

## Team and product owner meetings

![image](https://github.com/user-attachments/assets/b337db1b-8d49-42a5-b2a7-4fca11b774e0)
**_Meeting to talk about Posthog and how we are going to use it._**

![image](https://github.com/user-attachments/assets/299d8692-5a1f-42e2-971d-c27e277bd6f5)
**_Meeting with the product owner explaining the roadmap for the last sprint and usability tests._**

![image](https://github.com/user-attachments/assets/8d0fcd8d-0273-4da8-8d41-2cfd1980fe72)
**_Meeting with product owner and UX developer._**

![image](https://github.com/user-attachments/assets/c17ae176-560f-4276-ba5c-4b1e9eb6ffe6)
**_Last meeting to set up presentation and deployment._**

## Usability tests results

### Task 1 Conclusions

#### Effectiveness
- All participants completed the task **(100 %)**.  
- **56 %** finished without any moderator intervention.  
- The remaining **44 %** needed minor assistance to continue.  
- UI issues occurred in **44 %** of the sessions, indicating the final form needs improvement.  

#### Efficiency
- Average completion time: **230 seconds**, likely due to UI errors or limited familiarity.  
- Participants took **170 seconds** longer, on average, than the expert.  

### Task 2 Conclusions

#### Effectiveness
- All participants completed the task **(100 %)**.  
- Every participant finished without errors.  
- No one required assistance.  
- There were **no UI failures**.  

#### Efficiency
- **Average completion time:** 35 seconds.  
- Participants took **25 seconds** longer, on average, than the expert.  
  
### Task 3 Conclusions

#### Effectiveness
- All participants completed the task **(100 %)**.  
- Every participant finished without errors.  
- No one required assistance.  
- **No UI failures** were reported.  

#### Efficiency
- **Average completion time:** 21 seconds.  
- Participants took **11 seconds** longer, on average, than the expert.  

---

### Overall Satisfaction
- Every participant reported being satisfied with how the forms worked.
- Each user was sent a form to rate their experience with the application.

#### Form of satisfaction results

![Captura de pantalla (156)](https://github.com/user-attachments/assets/877fa5e5-e820-46f6-8698-aceb9ffca369)
![Captura de pantalla (157)](https://github.com/user-attachments/assets/2f32545f-5fe4-4233-82e5-ddce884a913f)
![Captura de pantalla (158)](https://github.com/user-attachments/assets/7943b9cc-ef9d-4c36-bfb9-f0b115accf79)
![Captura de pantalla (159)](https://github.com/user-attachments/assets/ef4130b5-4a2c-4cfa-b88b-ea223367a61c)

#### Metrics Table

![Captura de pantalla (160)](https://github.com/user-attachments/assets/ce35b409-edae-4234-8599-3cc2fe1c3f0b)
![Captura de pantalla (161)](https://github.com/user-attachments/assets/2f6a9759-16ae-4af5-b876-d41139cf02cf)



### Proof of the sessions with the users.

![image](https://github.com/user-attachments/assets/0d84a23d-6145-44f0-8020-a9344c827f7d)
![image](https://github.com/user-attachments/assets/ea857893-3443-48f5-93ee-8a233a26253a)
![image](https://github.com/user-attachments/assets/6480a620-2b9d-4ece-8227-724b7739ea28)

 

## User guide
![image](https://github.com/user-attachments/assets/1ac20e61-5c7e-4fdb-8647-dcd50f6a80c9)

[Document here!](https://drive.google.com/file/d/1rtdts8qGU_4dkhz6x1gy6JfJjxl3xHNX/view?usp=sharing)

## Deployment

![image](https://github.com/user-attachments/assets/134df07d-b654-464a-a3de-28bcc7e4f2f5)

This architecture diagram illustrates a cloud-based system deployed on AWS EC2 instances within a VPC. It includes the following components:

* **Client EC2 VM**: Hosts a front-end built with **React** and **Vite**.
* **Server EC2 VM**: Runs a **NestJS** backend that communicates with a **Neo4j** database.
* **Demo EC2 VM**: Runs a **Next.js** application that interacts with a **MongoDB** demo database.
* **PostHog**: An external service used for analytics, connected to the system.

All components are within a shared VPC, allowing internal communication between services and databases.

IP address: 50.17.245.31

