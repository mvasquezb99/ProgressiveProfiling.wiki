## Architecture Update

## Evidence of meetings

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

[Helmet](https://github.com/helmetjs/helmet): 
A lightweight middleware that sets HTTP response headers to safeguard against common web vulnerabilities (Framework).

[Throttler](https://docs.nestjs.com/security/rate-limiting): 
A tool that protects against brute force attacks by rate-limiting requests to the API. It allows us to set a time-to-live (TTL) in milliseconds and a maximum number of requests within that time frame (Framework).

[GitHub Dependabot](https://docs.github.com/en/code-security/getting-started/dependabot-quickstart-guide): 
GitHub bot to alert known dependencies vulnerabilities.

[NodeJSScan](https://github.com/ajinabraham/nodejsscan): 
Open source static security code analyzer for the project with this current results:

![Image](https://github.com/user-attachments/assets/89321955-1f56-4ea4-ac1d-1dcdad842191)
![Image](https://github.com/user-attachments/assets/81b4b13c-18b9-406a-96e3-ef4fa34737a3)
![Image](https://github.com/user-attachments/assets/0faabddf-dfa0-48fc-ad63-6a4709929bb3)

### Documentation
[Storybook](https://storybook.js.org/): 
For the front-end, we are using Storybook to create, develop, and document the UI components and pages in isolation








