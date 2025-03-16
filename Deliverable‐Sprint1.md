## Architecture Update

[Clases diagram updated](https://drive.google.com/file/d/1sVonCblqo1oEADhhbDjVWGyKoyXE3Fet/view?usp=sharing)

[Components diagram updated](https://drive.google.com/file/d/1iF8AukoBlKlNs-97ULTo-yyeBVamZBpD/view?usp=sharing)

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

### Meeting Summaty - 03/10/2025
![Screenshot 2025-03-10 at 5 26 42 PM](https://github.com/user-attachments/assets/ccd8c1c8-eaab-4e51-b6cf-84032d57aada)

In this meeting, we showed the product owner some features that had been added in recent weeks, in addition to answering certain doubts we had regarding the project.


## Functional Test Cases
[Test cases](https://github.com/users/mvasquezb99/projects/5)
## Prototype
To try the Prototype we have for this sprint, follow this steps:
1. ... 
2. ...
3. ...

## Software Quality Check

### Static Code Analysis

![Screenshot 2025-03-07 at 2 43 56 PM](https://github.com/user-attachments/assets/b5354c7d-78bc-402d-93a1-69c448ef8837)

For both our frontend and backend applications, we use [ESLint](https://eslint.org/), a powerful static code analysis tool specifically designed for JavaScript and TypeScript. This linter plays a crucial role in maintaining high-quality code by helping us adhere to established best programming practices throughout the development process.

ESLint offers a comprehensive set of configurable rules that address various coding standards and styles. These rules cover multiple aspects, including consistency in code formatting, management of undefined variables, and identification of unused variables, along with other potential issues that could lead to bugs or decreased readability.

To customize our linting process to suit our unique coding style and project requirements, we have defined all our ESLint rules in the ‘eslint.config.mjs’ file. This configuration file enables us to activate or deactivate specific rules, set their severity levels, and adjust the linter's behavior to align with our development team's standards, ensuring a unified coding approach across our project. By integrating ESLint into our workflow, we can significantly enhance code quality, maintainability, and collaboration among team members.

The most important rules for the frontend include:

* no-unused-vars
* no-undef
* react/prop-types
* react/jsx-uses-react
* react-hooks/rules-of-hooks
* react-hooks/exhaustive-deps

For the backend, the following rules are fundamental:

* no-empty-functions
* no-empty-interface
* no-explicit-any
* no-misused-promises
* no-unsafe-call
* no-unsafe-member-access
* no-unused-vars

For more backend rules, please refer to: https://typescript-eslint.io/rules/no-unused-vars

The team utilizes [Prettier](https://prettier.io/) as the primary code formatter for a variety of programming languages, including JavaScript, TypeScript, JSX, JSON, HTML, and more. This tool plays a crucial role in ensuring that the code adheres to a consistent style across the entire project. By parsing and re-printing the entire codebase, Prettier helps achieve predefined formatting standards, which enhances overall code readability and maintainability. It automatically formats the code according to established conventions, effectively establishing a set of ground rules for writing code within the project.

One of the key advantages of using Prettier is its ability to alleviate the pressure on newcomers to JavaScript, allowing them to focus on writing high-quality code without becoming overwhelmed by concerns related to formatting and readability. This feature makes it an invaluable tool not only for beginners but also for experienced developers who appreciate the efficiency and uniformity that Prettier brings to their coding practices.

Importantly, Prettier is designed to complement ESLint rather than replace it. Developers are encouraged to use both tools in tandem, with Prettier handling the formatting aspects and ESLint focusing on identifying and rectifying bugs. This collaborative approach allows teams to maintain clean, readable code while also ensuring adherence to best practices and preventing the introduction of errors.

You can learn more here: https://prettier.io/docs/comparison

### Naming Standards

We follow the naming standards commonly used in the main frameworks: React with Vite for the frontend and NestJS for the backend. Below, you will find the naming conventions we have adopted to enhance readability and maintain code consistency, ensuring that any developer can contribute to the project at any time.

**Frontend (React + Vite):**

_General:_

- Work only with **React functional components**.  
- **Export default** for all components.  
- Use **PascalCase** for component names.  
- Use **UPPER_SNAKE_CASE** for constants.  
- Structure folders using **camelCase**.  
- Name main component folders using **PascalCase**.  
- Inside each component's folder, include a `Stories` folder containing the story files for each component in that folder.  
- Use only **English** for variable and function declarations.  
- Do not use **acronyms** or **non-English words** when declaring variables or functions.  
- Always use `;` at the end of each line.  


_File naming conventions:_

* Filename (Component): <Component>.jsx
* * Example: PofileForm.jsx
* Filename (Stories): <Component>.stories.jsx
* * Example: ProfileForm.stories.jsx


_HTML Semantics standards:_

* Use the sematics HTML elements to describe the elements to both the browser and other developers.

### Backend (NestJS): 

_General:_

* Define all function's visibility
* Enums in PascalCase and properties in uppercase
* Environment variables in UPPER_SNAKE_CASE
* Constants in UPPER_SNAKE_CASE
* Main routes in plural
* Folders in camelCase
* Types PascalCase for name and camelCase for members
* Use ';' at the end of each line

_File naming conventions (single entity):_

* Filename (controller): <entity>.controller.ts
* * Example: user.controller.ts
* Filename (service): <entity>.service.ts
* * Example: user.service.ts
* Filename (interface): <entity>.interface.ts
* * Example: user.interface.ts
* Filename (dto): <request | response>-<entity>.dto.ts
* * Example: response-user.dto.ts
* Filename (mapper): <entity>.mapper.ts
* * Example: user.mapper.ts
* Filename (model): <entity>.model.ts
* * Example: user.model.ts

_File naming conventions (multiple entities):_

* Filename: <entity>-<entity>.<type>.ts
* * Example: user-location.<type>.ts

_Functions:_

* Function Name: findAll
* * Description: Find all entities
* Function Name: findOne
* * Description: Find a single entity
* Function Name: findBy<filter>
* * Description: Find all entities by a given filter
* Function Name: findOneBy<filter>
* * Description: Find one entity by a given filter
* Function Name: updateAll
* * Description: Update all entities
* Function Name: updateOne
* * Description: Update a single entity
* Function Name: deleteAll
* * Description: Delete all entities
* Function Name: deleteOne
* * Description: Delete one entity

_Classes:_

* ClassName (PascalCase): <Entity>Class
* * Example: UserClass
* Properties (camelCase): <property>
* * Example: firstName

Links:

* https://github.com/stephenhenckaerts/appwise-nestjs-naming-conventions/blob/main/naming-conventions.md
* https://basarat.gitbook.io/typescript/styleguide#type-vs.-interface
* https://docs.nestjs.com/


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

[Swagger](https://swagger.io/docs/): For the back-end, we are using Swagger to automatically create all the API documentation, from endpoints to DTOs, all with examples and testing

![Screenshot_2025-03-08-10-05-03_1920x1080](https://github.com/user-attachments/assets/ea3299ec-c537-46c8-a6e4-c00f2c91daeb)


