## Architecture Update

## Evidence of meetings
### Meeting Summary – 02/17/2025
Our team met to define the requirements to be worked on, which can be viewed in the GitHub backlog. The main goal was to establish an initial data collection flow for the algorithm, including a user interface, as well as to define and create the database

![Screenshot 2025-03-07 at 2 02 41 PM](https://github.com/user-attachments/assets/0006d509-4247-4cab-b948-ab6487bf63f4)

### Meeting Summary – 02/24/2025
**Meeting with our Product Owner, Miguel Marin** 

This was our first meeting with the product owner for Sprint 1, as he had been on vacation. The objective of this meeting was to present the progress of the algorithm's flow and showcase the design of the Neo4j database.

First, we demonstrated the user interface, where users register by selecting the area they are interested in within Magneto. Then, we showed how users can identify candidates similar to their selection, with those candidates being related to the chosen area. At this point, Miguel provided user experience recommendations, such as explicitly indicating the required interactions to prevent user confusion. Additionally, he suggested exploring AI tools like Uizard to improve these aspects.

Regarding API usage, he advised ensuring that any APIs we implement can be easily integrated into the project and replaced with better alternatives in the future.

Next, we discussed the database and introduced our initial algorithm concepts. He approved the progress made in the database design and the approach we took. He also recommended researching academic papers on similar algorithms and mentioned that, if the process is well-documented, we could potentially turn it into a scientific publication in collaboration with Magneto.
Conclusion: We successfully presented the progress of Sprint 1, and the client was satisfied with the results. In the next meeting, we will showcase further developments, particularly in the core algorithm design.

![Screenshot 2025-03-07 at 2 06 36 PM](https://github.com/user-attachments/assets/facc1962-5962-4d87-91ed-334cc3d06089)

### Meeting Summary - 02/25/2025
![Screenshot 2025-03-07 at 2 07 41 PM](https://github.com/user-attachments/assets/777efc91-7271-42a8-87b8-b0047d2b9add)

Team meeting to define algorithm ideas and flow

### Meeting Summary - 03/06/2025
![Screenshot 2025-03-07 at 2 09 56 PM](https://github.com/user-attachments/assets/f728d42c-3eac-46d1-b6ac-13aa519bad94)

In this meeting, the team focused on outlining every aspect of the initial approach to the algorithm, including its inputs, outputs, and internal workings. We moved away from treating the algorithm as a black box; instead, we have defined how the algorithm will leverage user interaction to infer the correct profile.

After that, we established tasks for each team member to work towards achieving the Sprint 1 delivery.


## Business Plans

## Usability Tests

## Functional Test Cases

## Prototype

## Software Quality Check

## Extras
### Branching Strategy
We are using GitHub Flow as our branching strategy. This approach is effective for small teams like ours, as it enhances modularity in development and reduces merge conflicts. The primary concept is to create a new branch for each feature, bug fix, or refactor. Once a branch is merged, it is closed.

This strategy helps maintain the code on the main branch, ensuring it remains fast and efficient while allowing features to be developed sequentially. It aligns well with agile methodologies, enabling the team to easily resolve issues from any branch. This approach is particularly effective when maintaining a single version of the product suffices.

Branches are initially named after the user story related to the feature being developed. Other names may be used depending on the branch's purpose, such as for refactoring, bug fixing, or feature modification.

### Security helpers
In the backend, we are utilizing several packages to enhance security and protect against vulnerabilities. These packages include:

[Helmet](https://github.com/helmetjs/helmet): A lightweight middleware that sets HTTP response headers to safeguard against common web vulnerabilities (Framework).

[Throttler](https://docs.nestjs.com/security/rate-limiting): A tool that protects against brute force attacks by rate-limiting requests to the API. It allows us to set a time-to-live (TTL) in milliseconds and a maximum number of requests within that time frame (Framework).

[GitHub Dependabot](https://docs.github.com/en/code-security/getting-started/dependabot-quickstart-guide): GitHub bot to alert known dependencies vulnerabilities.

[NodeJSScan](https://github.com/ajinabraham/nodejsscan): Open source static security code analyzer for the project with this current results:

![Image](https://github.com/user-attachments/assets/89321955-1f56-4ea4-ac1d-1dcdad842191)
![Image](https://github.com/user-attachments/assets/81b4b13c-18b9-406a-96e3-ef4fa34737a3)
![Image](https://github.com/user-attachments/assets/0faabddf-dfa0-48fc-ad63-6a4709929bb3)

### Documentation
[Storybook](https://storybook.js.org/): For the front-end, we are using Storybook to create, develop, and document the UI components and pages in isolation

![Screenshot 2025-03-07 at 2 00 33 PM](https://github.com/user-attachments/assets/779ab1c4-d465-4498-9d25-52f4e85c7220)





