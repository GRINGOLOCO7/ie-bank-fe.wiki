# Introduction

The **IE Bank Account Management System** is being developed to streamline and handle accounts at IE Bank Corp. The project involves the creation of a web-based application that allows for CRUD (Create, Read, Update, Delete) operations on bank accounts. The system integrates with a backend API and a PostgreSQL database and is currently in the **User Acceptance Testing (UAT)** phase before final deployment to production. We will explore how I deployed it using Azure, and the process of connecting FE - BE - DB. We have 2 environments: Development (for testing and modifications. Which will come from branches different than the main) and UAT (for user acceptance testing. Content will come for PR (pull requests) to main). We used Flusk for BE API, testing it with POSTMAN, and Node.js (along with vue) for Frontend. 


## General System Description

- The system is being developed to improve the efficiency of managing bank accounts and learn web app deployment:
  
- **Components:**
  1. **Frontend (Bank Web Portal):** A user-friendly web interface for managing bank accounts.
  2. **Backend (Flask API):** Processes requests from the frontend and performs actions to the DB (POST, PUT, DELETE, GET).
  3. **PostgreSQL Database:** Stores all user and account data.

- **Interfaces:**
  - **User Interface (Web Portal):** Allows interaction with the account management system.
  - **REST API:** Facilitates CRUD operations and communication between the front end and the database.
  - **Database Interface:** Performs data transactions like storing, updating, and retrieving account details.

### System Environments and Modes

- **Development Environment:** Where the system is built and unit-tested.
- **Testing (UAT) Environment:** For integration and acceptance testing by the business analysts.
- **Production Environment:** The live environment where the system will be available to bank employees and users (not developed).

### User Characteristics

- **Input Display/User Interface:** Web-based interface allowing for easy navigation and clear account management.
- **Operator Control Requirements:** Role-based access control ensuring that only authorized users can perform sensitive operations (e.g., deleting accounts).
- **User Operations:** Users perform operations like creating new accounts, updating account details, seeing accounts, and deleting them.

### Operational Scenarios

1. **Normal Operation:** 
   - A bank employee logs into the system views a list of accounts, and updates account information as needed.

2. **Disaster Mode:** (not explicitly implemented)
   - In case of data loss, the system administrator initiates the recovery process from the most recent backup.

### Standards, Procedures, and Processes Used in this Project

- **Software Development Process:** Follows Agile methodology with iterative development, continuous testing, and dynamic deployment through Azure and Bicep files.
- **Coding Standards:** API standards for backend development.
- **Version Control:** Managed via Git with separate branches for development and testing.
- **Review and Documentation Standards:** Peer reviews of code and maintaining detailed documentation on system functions and testing procedures.

## System Context

- **Important Features:**
  - CRUD (GET, PUT, POST, DELETE) operations for bank accounts.

- **Objectives:**
  - Create managing account system
  - learn deploy apps with azure
  - automate deployment trough Git workflow and comunication with azure bicep
  
- **Decision to Develop:** 
  The system was developed as a custom solution for IE Bank Corp to integrate account management functions.

## Assumptions

- **Platform:** PostgreSQL is assumed to be the database system, with web hosting for the frontend and API components.
- **Technology:** The system will rely on modern web development stacks, including Node.js/Python/Flask/more for the backend API. And Azure for deployment
- **Personnel:** Sufficient developers, testers, and business analysts are available for UAT and deployment.
- **Equipment:** Cloud-based infrastructure for hosting the application and database.

## Constraints

- **Schedule:** Development must be completed within the 15/10/2024
- **Budget:** Resources for additional infrastructure (cloud services Azure)
- **Programming Languages:** The backend API is developed using Python with Flask (SQLite for local DB as well as pbAdmin and Postman for testing), and the frontend uses JavaScript/Node.js and vue.
- **Development Tools:** VSCode and Git for version control.
- **Security:** Azure credentials will be kept secret in secret variables of Github repos and other important variables in .gitignore or as well in environment variables of Git

---

# Software Requirements

## Functional Requirements

1. **User Authentication**
   - There will be no useer aut.

2. **Bank Account Management (CRUD Operations)**
   - **Create:** The system must allow authorized users to create a new bank account.
     - **Input:** Account details: `account_name`, `county`, `currency`.
     - **Output:** Confirmation of successful account creation and generation ID.
   - **Read:** Users must be able to view all account details or search by `account_id`.
     - **Output:** A list of bank accounts with relevant details such as `account_id`, `balance`, and `county`.
   - **Update:** Users must be able to modify the details of an existing account.
     - **Input:** Fields like `account_name`, and `balance` for update.
     - **Output:** A confirmation that the account has been updated.
   - **Delete:** Users must be able to delete accounts.
     - **Input:** button
     - **Output:** A confirmation message that the account was deleted.

## Interface Requirements

- **Web Interface (UI/UX):** A user-friendly interface for bank employees to interact with the system.
   - It should provide login functionality, forms for CRUD operations, and responsive design for different devices.
- **API Interface:** A postman API to allow external systems to integrate with the bank's account management features.

## Data Management

- **Primary Data Source:** PostgreSQL database to store and manage all data related to accounts, balance, and users.
- **Retention and Archival:** All records must be kept for a minimum of 5 years. Older records will be archived. (not implemented)
- **Data Backup:** Automated backups should be performed daily, and data must be recoverable in case of failure. (not implemented)

---

# Non-functional Requirements

### Security

- There is no security level in the webapp
- Security is aimed when avoiding sharing crucial variables

### Availability and Reliability

- The system must be available 99.9% of the time, with minimal downtime scheduled during off-hours for maintenance. UAT environment has this scope, will be always up and running, while dev environment is just for testing an dadding new features before merging working code to UAT

### Recoverability

- **Backup and Restore:** In the event of system failure, the system should be restored from the most recent backup within 1 hour. (not explored)

### System Maintenance and Support

- The system includes documentation for all components and updates.

### Performance, Capacity, and Scalability

- The system is cloud-hosted. This means that traffic can be handled just by adding more resources. For now users are me and the professor.

---

# Software Modeling

## Use Case and Sequence Model

### Use Case: Account Creation

- **Actor:** Bank Employee
- **Precondition:** The employee is logged into the system.
- **Steps:**
  1. The employee navigates to the "Accounts" page.
  2. They input the required details (`account_name`, `currency`, and `country`).
  3. The system validates the input and creates the account.
  4. A success message with the `account_id` is displayed.

### Sequence Diagram for Account Creation:

User -> Front End (POST /accounts) -> API -> Database API -> Front End (Success Response)

## Entity Relationship Diagram (ERD)

The ERD will include the following entities:
- **Accounts:** `account_id`, `account_name`, `balance`, `currency`, `county`, `status`.
- **Actions:** `Create account`, `edit`, `delete`

## Data Flow Diagram (DFD)

- **Level 0:**
  - User interacts with the web interface for account and transaction management. The requests are processed by the API, which interacts with the database.
  
- **Level 1:**
  - The front end sends requests to the API, which performs CRUD operations in the PostgreSQL database and returns results or errors back to the user.



# Design

## Infrastructure Architecture Design

![Screenshot 2024-10-15 230038](https://github.com/user-attachments/assets/097047c3-fe62-45dd-9ef9-45676535a280)

The **Bank Account Management System** will follow a layered architecture design, which separates different concerns and enhances scalability, user-friendly UI, and CRUD actions.

- **Frontend Layer (IE Bank Web Portal):**
  - Built using HTML, vue, and JavaScript (React framework) to provide a responsive interface for bank employees.
  - Communicates with the API for all data-related tasks via HTTP requests.
  
- **Backend Layer (API):**
  - API built using Python to handle business logic and interact with the database.
  - Provides endpoints for CRUD operations on bank accounts and transaction processing.

- **Database Layer:**
  - A PostgreSQL database to store account data and user credentials.
  - Data is stored in relational tables with indexing for faster lookups.

- **Infrastructure (Hosting):**
  - The application is deployed using **Azure** for hosting the backend, with **PostgreSQL** databases hosted on the same platform for low-latency interaction. Along with bicep files, we are able to automate deploy of the desired environment based on triggered conditions. Combined with Github workflow actions.

![Screenshot 2024-10-15 225956](https://github.com/user-attachments/assets/679259f3-4cbc-4f5b-a0f2-0479341fc515)

## GUI Mockups

![Immagine WhatsApp 2024-10-16 ore 16 46 50_6e59589c](https://github.com/user-attachments/assets/e42b47f2-1855-446a-902a-de2fcf7ff825)

![Immagine WhatsApp 2024-10-16 ore 16 46 51_f8b25006](https://github.com/user-attachments/assets/33666cf2-5966-40e1-89e9-f90fb72a1972)

![Immagine WhatsApp 2024-10-16 ore 16 46 51_b0550ea0](https://github.com/user-attachments/assets/018dcf99-f9ab-4f52-8a88-09cdd714d0d8)

![Immagine WhatsApp 2024-10-16 ore 16 46 51_98a585d0](https://github.com/user-attachments/assets/bc877ab2-f5e6-4e58-aad8-82bd8bc7045a)

![Immagine WhatsApp 2024-10-16 ore 16 46 51_82817e0c](https://github.com/user-attachments/assets/b9e90aab-0e7e-4f5c-935f-3186b2c2ec1b)


1. **Index Page:**
   - Home page with welcome and IE logo
   
2. **Dashboard:**
   - Displays the list of bank accounts.
   - Options for CRUD operations (Create, Update, Delete) are available as buttons for each account.

## Environments Design

![gitgit](https://github.com/user-attachments/assets/0c323f84-4bd0-404c-88c0-20511a45b458)

- **Development Environment:**
  - Local development setup using Docker for containerization.
  - Developers use **Git** for version control and **Visual Studio Code (VSCode)** for coding.

- **Testing/UAT Environment:**
  - Hosted on **Azure** for testing, where business analysts will validate features before deployment.
  - Includes integration with continuous integration tools (**GitHub Actions**) for automated testing.

- **Production Environment:**
  - Hosted on **Azure** for scalability and reliability.

![envs](https://github.com/user-attachments/assets/ec94fe9f-65cc-4a25-857a-70eee7b1745c)

## Release Strategy

- **Version Control:** 
  - Follow a **Gitflow workflow** where feature development is done in branches and merged to the main branch after testing.
  
- **Release Phases:**
  1. **Alpha:** Internal testing by developers, focusing on basic features.
  2. **Beta:** Deployment to the Development environment for testing.
  3. **Release Candidate:** Includes minor bug fixes and performance improvements.
  4. **Production Release:** Deployment to the production environment with monitoring tools enabled in UAT environment.

---

# Software Quality Assurance (SQA)

## Test Plan

### Objectives:
The test plan ensures that the **Bank Account Management System** functions as expected and meets the business and technical requirements.

### Types of Testing:

1. **Unit Testing:**
   - Performed on individual components (API, database functions) to ensure that each function behaves as expected.
   - Tools: **Pytest**. Resulting in a 81% coverage.
            - test wrong HTTP handling in BE code
            - tested Get account module function
            - tested Create Account function
            - tested Updating/editing account function
            - tested the delete function
            - tested to get a non-existing account
            - tested update non-existing account
            - tested delete non-existing account
           => 81% coverage
   
2. **Integration Testing:**
   - Validates the interaction between the frontend and backend API.
   - Ensures that data flows correctly between the web interface and the database.
   - Tools: **Postman** for API testing, **Selenium** for UI testing.
   
3. **User Acceptance Testing (UAT):**
   - Performed in the UAT environment by business analysts.
   - Focus on validating that business requirements (account creation, transactions, reporting) are met.
   
4. **Regression Testing:**
   - Ensures that new features or updates do not introduce bugs into existing functionality.
   - Automated scripts run to test common functions after every new code deployment.
   
5. **Performance Testing:**
   - Checks if the system can handle the expected number of users (10,000 concurrent) with an acceptable response time (<2 seconds).

6. **Security Testing:**
   - Ensures sensitive data is encrypted and protected from unauthorized access.
   - Penetration testing to check for vulnerabilities like SQL injection, cross-site scripting (XSS), and insecure authentication.
   
### Testing Schedule:
1. **Unit Testing:** During development (continuous).
2. **Integration Testing:** After key features are integrated.
3. **UAT:** After integration testing is complete.
4. **Performance Testing:** Before the production release.
5. **Security Testing:** Regularly scheduled and before every major release.

---

# Conclusion

The **Bank Account Management System** is designed with a robust infrastructure and will follow best practices in terms of testing and deployment. The combination of detailed UI/UX mockups, layered architecture, and a comprehensive release and testing strategy ensures that the application will meet the needs of the bank efficiently and securely.

