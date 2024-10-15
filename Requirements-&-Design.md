# Introduction

The **IE Bank Account Management System** is being developed to streamline and handle accounts at IE Bank Corp. The project involves the creation of a web-based application that allows for CRUD (Create, Read, Update, Delete) operations on bank accounts. The system integrates with a backend API and a PostgreSQL database and is currently in the **User Acceptance Testing (UAT)** phase before final deployment to production. We will explore how I deployed it using Azure, and the process of connecting FE - BE - DB. We have 2 environments: Development (for testing and modifications. Which will come from branches different than the main) and UAT (for user acceptance testing. Content will come for PR (pull requests) to main). We used Flusk for BE API, testing it with POSTMAN, and Node.js (along with vue) for Frontend. 

---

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

The end users include bank employees (admin and non-admin roles), with varying levels of access and responsibilities.

- **Input Display/User Interface:** Web-based interface allowing for easy navigation and clear account management.
- **Operator Control Requirements:** Role-based access control ensuring that only authorized users can perform sensitive operations (e.g., deleting accounts).
- **User Operations:** Users perform operations like creating new accounts, updating account details, processing transactions, and generating reports.

### Operational Scenarios

1. **Normal Operation:** 
   - A bank employee logs into the system, views a list of accounts, and updates account information as needed.

2. **Disaster Mode:** 
   - In case of data loss, the system administrator initiates the recovery process from the most recent backup.

---

### Standards, Procedures, and Processes Used in this Project

- **Software Development Process:** Follows Agile methodology with iterative development and continuous testing.
- **Coding Standards:** Adheres to RESTful API standards for backend development.
- **Version Control:** Managed via Git with separate branches for development, testing, and production.
- **Review and Documentation Standards:** Peer reviews of code and maintaining detailed documentation on system functions and testing procedures.

---

## System Context

- **Important Features:**
  - Secure user login.
  - CRUD operations for bank accounts.
  - Role-based access control.
  - Transaction processing.
  - Report generation (CSV, PDF).

- **Objectives:**
  - Automate the account management process to improve efficiency and accuracy.
  - Ensure secure transactions and data management.
  
- **Decision to Develop:** 
  The system was developed as a custom solution for IE Bank Corp to integrate account management functions while ensuring compliance with banking regulations.

---

## Assumptions

- **Platform:** PostgreSQL is assumed to be the database system, with web hosting for the frontend and API components.
- **Technology:** The system will rely on modern web development stacks, including React for frontend and Node.js/Python for the backend API.
- **Personnel:** Sufficient developers, testers, and business analysts are available for testing and deployment.
- **Equipment:** Cloud-based or on-premise infrastructure for hosting the application and database.

---

## Constraints

- **Standards:** The system must comply with banking and data security regulations.
- **Schedule:** Development must be completed within the semester timeline.
- **Budget:** Resources for additional infrastructure (cloud services, backups) are limited.
- **Programming Languages:** The backend API is developed using Python or Node.js, and the frontend uses JavaScript/React.
- **Development Tools:** VSCode and Git for version control.
- **Security:** All sensitive data (e.g., passwords) must be encrypted, and the system should have robust authentication and authorization mechanisms.
- **Risks:** Data breaches and system downtime are potential risks.
- **Policy/Regulation:** Compliance with banking standards, GDPR for data protection.

---

# Software Requirements

## Functional Requirements

1. **User Authentication**
   - The system must allow users to securely log in using their credentials.
   - **Input:** Username and password.
   - **Output:** A session token granting access to the system.
   - **Processing:** Validate user credentials and generate a session.

2. **Bank Account Management (CRUD Operations)**
   - **Create:** The system must allow authorized users to create a new bank account.
     - **Input:** Account details such as `account_name`, `account_type`, `initial_deposit`.
     - **Output:** Confirmation of successful account creation.
     - **Validation:** Ensure that `account_name` is unique and `initial_deposit` meets the minimum required balance.
   - **Read:** Users must be able to view all account details or search by `account_id`.
     - **Output:** A list of bank accounts with relevant details such as `account_id`, `balance`, `account_type`.
   - **Update:** Users must be able to modify the details of an existing account.
     - **Input:** Fields like `account_name`, `account_type`, `balance` for update.
     - **Output:** A confirmation that the account has been updated.
   - **Delete:** Users must be able to delete accounts.
     - **Input:** `account_id` of the account to be deleted.
     - **Output:** A confirmation message that the account was deleted.

3. **Transaction Processing**
   - Users must be able to perform transactions (deposit, withdrawal, and transfer).
   - **Input:** Transaction details such as `transaction_type`, `amount`, `from_account`, `to_account` (for transfers).
   - **Output:** Confirmation message with updated account balances.
   - **Validation:** Ensure that the `from_account` has sufficient funds before processing a withdrawal or transfer.

4. **Reports Generation**
   - The system must generate daily, weekly, and monthly transaction reports.
   - **Input:** Time range and account filters.
   - **Output:** PDF or CSV formatted reports of transactions within the specified range.

---

## Interface Requirements

- **Web Interface (UI/UX):** A user-friendly interface for bank employees to interact with the system.
   - It should provide login functionality, forms for CRUD operations, and responsive design for different devices.
- **API Interface:** A RESTful API to allow external systems to integrate with the bank's account management features.
   - Endpoints should handle account creation, updates, and deletion using JSON over HTTP.

---

## Data Management

- **Primary Data Source:** PostgreSQL database to store and manage all data related to accounts, transactions, and users.
- **Retention and Archival:** All records must be kept for a minimum of 5 years. Older records will be archived.
- **Data Backup:** Automated backups should be performed daily, and data must be recoverable in case of failure.

---

# Non-functional Requirements

### Security

- **Authentication and Authorization:** Only authenticated users can access the system, and role-based access control should ensure that only authorized users can perform certain actions (e.g., account deletion).
- **Encryption:** Sensitive data, such as passwords, must be encrypted at rest and in transit using industry-standard encryption protocols.

### Availability and Reliability

- The system must be available 99.9% of the time, with minimal downtime scheduled during off-hours for maintenance.

### Recoverability

- **Backup and Restore:** In the event of system failure, the system should be restored from the most recent backup within 1 hour.

### Business Continuity

- A disaster recovery plan must be in place to restore critical services in the event of a catastrophic failure, ensuring recovery within 2 hours.

### System Maintenance and Support

- The system must include documentation for all components, regular updates must be applied monthly, and support personnel should be available during business hours.

### Performance, Capacity, and Scalability

- The system must support at least 10,000 concurrent users with response times under 2 seconds for key operations like transactions.
- Expected growth over 5 years is a 20% increase in users and a 50% increase in transaction volume. The system should scale horizontally to accommodate this growth.

---

# Software Modeling

## Use Case and Sequence Model

### Use Case: Account Creation

- **Actor:** Bank Employee
- **Precondition:** The employee is logged into the system.
- **Steps:**
  1. The employee navigates to the "Create Account" page.
  2. They input required details (`account_name`, `account_type`, `initial_deposit`).
  3. The system validates the input and creates the account.
  4. A success message with the `account_id` is displayed.

### Sequence Diagram for Account Creation:

User -> Front End (POST /accounts) -> API -> Database API -> Front End (Success Response)


---

## Entity Relationship Diagram (ERD)

The ERD will include the following entities:
- **Accounts:** `account_id`, `account_name`, `balance`, `account_type`.
- **Users:** `user_id`, `username`, `password_hash`, `role`.
- **Transactions:** `transaction_id`, `account_id`, `amount`, `transaction_type`, `timestamp`.

---

## Data Flow Diagram (DFD)

- **Level 0:**
  - User interacts with the web interface for account and transaction management. The requests are processed by the API, which interacts with the database.
  
- **Level 1:**
  - The front end sends requests to the API, which performs CRUD operations in the PostgreSQL database and returns results or errors back to the user.



# Design

## Infrastructure Architecture Design

The **Bank Account Management System** will follow a layered architecture design, which separates different concerns and enhances scalability, maintainability, and security.

- **Frontend Layer (IE Bank Web Portal):**
  - Built using HTML, CSS, and JavaScript (React framework) to provide a responsive interface for bank employees.
  - Communicates with the API for all data-related tasks via AJAX/HTTP requests.
  
- **Backend Layer (API):**
  - A RESTful API built using Node.js/Python to handle business logic and interact with the database.
  - Provides endpoints for CRUD operations on bank accounts and transaction processing.
  - Implements authentication and authorization using JWT (JSON Web Tokens).

- **Database Layer:**
  - A PostgreSQL database to store account data, user credentials, and transaction histories.
  - Data is stored in relational tables with indexing for faster lookups.

- **Infrastructure (Hosting):**
  - The application will be deployed using **Heroku** or **Azure** for hosting the backend, with **PostgreSQL** databases hosted on the same platform for low-latency interaction.
  - Regular backups of the database are automated for disaster recovery.

---

## GUI Mockups

1. **Login Page:**
   - Includes fields for username and password.
   - Role-based access for administrators and standard employees.
   
2. **Dashboard:**
   - Displays the list of bank accounts.
   - Options for CRUD operations (Create, Update, Delete) available as buttons for each account.
   
3. **Transaction Processing Page:**
   - Form for selecting the account, transaction type (deposit/withdrawal/transfer), and entering the amount.
   - Transaction history is shown in a table below the form.
   
4. **Reports Page:**
   - Date range selector for generating reports.
   - Download options in PDF or CSV format.

---

## Environments Design

- **Development Environment:**
  - Local development setup using Docker for containerization.
  - Developers use **Git** for version control and **Visual Studio Code (VSCode)** for coding.

- **Testing/UAT Environment:**
  - Hosted on **Heroku/Azure** for testing, where business analysts will validate features before deployment.
  - Includes integration with continuous integration tools (like **GitHub Actions**) for automated testing.

- **Production Environment:**
  - Hosted on **Azure** for scalability and reliability.
  - Secure database access using **SSL/TLS** encryption.
  - Regular backups and disaster recovery setup included.

---

## Release Strategy

- **Version Control:** 
  - Follow a **Gitflow workflow** where feature development is done in branches and merged to the main branch after testing.
  
- **Release Phases:**
  1. **Alpha:** Internal testing by developers, focusing on basic features.
  2. **Beta:** Deployment to the UAT environment for testing by business analysts and QA teams.
  3. **Release Candidate:** Final stage after feedback from UAT. Includes minor bug fixes and performance improvements.
  4. **Production Release:** Deployment to the production environment with monitoring tools enabled.

- **Post-Release:**
  - **Hotfixes** for urgent issues.
  - **Patch releases** for minor updates and security improvements.
  - **Major updates** planned on a quarterly basis, if needed.

---

# Software Quality Assurance (SQA)

## Test Plan

### Objectives:
The test plan ensures that the **Bank Account Management System** functions as expected and meets the business and technical requirements.

### Types of Testing:

1. **Unit Testing:**
   - Performed on individual components (API, database functions) to ensure that each function behaves as expected.
   - Tools: **Jest**, **Mocha**, or **Pytest** (depending on backend language).
   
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
   - Tools: **Apache JMeter** or **Gatling** for load testing.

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

## Conclusion

The **Bank Account Management System** is designed with a robust infrastructure and will follow best practices in terms of testing and deployment. The combination of detailed UI/UX mockups, layered architecture, and a comprehensive release and testing strategy ensures that the application will meet the needs of the bank efficiently and securely.

