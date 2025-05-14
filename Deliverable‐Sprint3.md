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

