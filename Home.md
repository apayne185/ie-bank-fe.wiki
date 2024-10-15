# Introduction & Project Description
The IT Director has requested the IR development department of IE Bank Corp to enhance the bank account management to allow for newer features and to improve the systems resilience. This upgrade follows previous development efforts to now focus on ensuring compliance with the latest banking regulations. 

Motivation for Upgrades: 
- Insufficient test coverage, does not adequately test all of the HTTP methods. 
- Deployment process lacks automation. 
- No included/established code protection practices. 
- Does not support multiple testing environments before deploying to production. 
- Lacks handling of country information of customers. 

Key Objectives for Implementation
- Home Page Creation: needs to link to other pages within website.
- Account Country Field: users can now submit their account country when creating an account. 
- Branch Protection: implements protection protocols for the branches across all repositories to avoid direct pushes to the main branch. 
- Enhanced Testing: tests now cover all HTTP methods in the backend, along with adjusting the existing unit tests to fit newer requirements. 
- Automated Deployment: processes for multiple development and UAT environments before final deployment to production. 

Technical Specification: 
This software will be developed using Vue.js in the frontend, Flask for the backend, and PostgreSQL for the database. The deployment to multiple environments will use Azure before being deployed to production. 

# Assumptions, Constraints, Schedule
## Assumptions
The successful deployment of this software relies on several key assumptions:
1. Infrastructure Stability: The existing structure of IE Bank Corp should remain stable and accessible during our new development. Any pre-existing errors could mean delayed progress. 
2. Resource Allocation: The IE Bank Corp possesses the necessary resources to maintain the Azure subscription and associated costs during the project. 
3. Package Compatibility: All packages, dependencies, and libraries that are used within the project are compatible with one another and up to date. 

## Constraints
There are several constraints faced within this project: 
1. Hardware Specifications: Both the development and UAT environments will use Azure PostgreSQL Flexible Server (Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max iops)) and the Azure App Service Plan for Linux (Basic Service Plan, B1 (1 vCore, 1.75 GiB memory)). 
2. Technology Stack: Vue.js (JavaScript framework) is used to develop the frontend, Flask (Python framework) is used to develop the backend, SQLite is used for the test database, and PostgreSQL is used for the production database. 
3. Version Control: Git is used as the version control system, GitHub is used as the code repository, and GitHub Actions is used for deploying the project to both the development and UAT environment. 
4. Regulatory Compliance: The system must adhere to the banking industry regulations and security standards, such as GDPR data privacy laws for storage and handling of customer information. 
5. Budget Constraints: Must be a budget-friendly project to avoid excessive costs for the IE Bank Corp. 
6. Project Deadline: October 15, 2024


# General System Description
## System Context 
The IE Bank Management System allows for users to manage their bank accounts using a web interface with the Model-View-Controller (MVC) architecture. This is comprised of 3 main components:
1. Frontend (IE Bank Website, Azure App Service): This user-facing component allows users to access and interact with the web application. 
2. Backend (IE Bank API, Azure App Service): This is the controller, which handles all requests from the frontend. If a user performs an action that triggers and HTTP request, the backend will process it by calling the API and executing the appropriate operations on the database. 
3. Database (IE Bank Database, Azure Database for PostgreSQL): This is the model of the system where account information and data structure is stored. The backend updates the database in order to perform the necessary data operations. 
All three are interconnected: when an action is executed through the frontend, the controller updates the model to reflect the changes and subsequently updates the frontend to present the new changes. 

## Infrastructure Architecture Design
![image](https://github.com/user-attachments/assets/8f602ac0-1404-4617-b5fc-324f44cf608b)

## Environment Designs
The application will be deployed in two different environments: Development and UAT
* The Development Environment is where the application is deployed to every time the code is pushed to a branch. The project is first built in this branch, followed by running tests to ensure the code functions as expected. 
* The User Acceptance Testing (UAT) Environment is where the application is deployed to when a pull request is made to merge any new changes to the main branch. The project is also built and tests are executed to verify the functionality of the code. This environment is meant for end-user testing to ensure the application meets every requirement before production deployment. 

Both environments have their own deployment of the frontend, backend, and database while ensuring complete isolation. The frontend and backend are deployed to Azure App Services, while the database is hosted on Azure Database for PostgreSQL. All of the resources are deployed with a Linux plan consisting of a VM running the operating system and the application. Each deployment operates on a separate Azure resource groups for further isolation and is automated by GitHub Actions, which utilizes workflows with one or more jobs. Each of these jobs is comprised of several steps which are executed sequentially and handled through runners. Runners are triggered when a workflow is initiated and run the defined steps instead of the application code. 

### Release Strategy

The release strategy follows a structured process to ensure proper testing of the application before it is in the production development stage. The Development environment is where the application is deployed to whenever code is pushed to a branch. This builds the project and runs tests, ensuring the code functions correctly and meets all development standards. The User Acceptance Testing Environment (UAT) is updated when a pull request is made to merge changes to the main branch. The UAT serves as a final testing ground for end-users to verify the project is meeting all functional and non-functional standards before production deployment. 
