# Introduction




## General System Description
`- Describe why the software (or upgrade) is being developed,`
`- Describe the functions of each component and identify the respective interfaces`


### System Environments and Modes
`- Describe the environments the proposed system requires: test, development, production, etc. Modes could consist of recovery, standby, outage, debug, etc...`


### User Characteristics
`Describe those characteristics of the end users that have an effect on the specific`
`requirements of the software. `

`Some items to consider include:`
`- Input display and user interface`
`- Operator control requirements`
`- User Operations and Practices`


### Operational Scenarios
`Provide a descriptive example of how the system may be used as an operational scenario (i.e., normal, operation, disaster mode, etc.) without describing how it would be designed.`


### Standards, Procedures, and Processes Used in this Project
`This section includes documentation procedures, software coding standards or practices to be used, reports, and review standards.`




## System Context
`- List the most important features and capabilities,`
`- What is the software project intended to accomplish (objectives)`
`- summarize the decision to develop software of a particular type`




## Assumptions
`basic assumptions upon which`
`the specific software requirements depend such that if the assumptions change, the`
`requirements also change. `
`Assumptions include:`
`- Availability of a hardware/software platform`
`- Developments in technology`
`- Availability of personnel`
`- Availability of specific equipment`




## Constraints
`Conditions outside the control of the project that limit the design`
`alternatives. Describe any high-level items that limit the developer's options for designing`
`the software,`
`such as:`
`- Standards (including hardware and software) Imposed on the Solution`
`- Schedule`
`- Budget`
`- Preferred Software Programming Language(s)`
`- Required Development Tools`
`- Handling of Security Requirements (if any)`
`- Potential Risks`
`- Policy and Regulation`







# Software Requirements




## Functional requirements
`These requirements should describe high-level business functions performed by the`
`system. Each requirement should be uniquely numbered and identified for traceability.`
`- Describe engineering algorithms and business rules to be used in general terms`
`- Describe sources of inputs (manual data entry, read files, etc.)`
`- Describe the range of validity of input and validation`
`- Describe any processing requirements: such as validity checks, sequence of`
`operations, error handling, or responses to abnormal situations and degraded`
`operations`
`- Describe the outputs required: such as report formats, plotting, etc.`
`- Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM)`
`helps track the requirements and features of the software throughout the software`
`process`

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



##  Interface Requirements
`- Specify major interfaces between the system and users.`
`- Specify descriptions of each interface, if any, between the application system and`
`external hardware devices as well as interfaces to other application systems`

- **Web Interface (UI/UX):** A user-friendly interface for bank employees to interact with the system.
   - It should provide login functionality, forms for CRUD operations, and responsive design for different devices.
- **API Interface:** A RESTful API to allow external systems to integrate with the bank's account management features.
   - Endpoints should handle account creation, updates, and deletion using JSON over HTTP.

---



## Data Management
`Describe the data management requirements for the system, including the primary data`
`sources and repositories. Also describe the data retention, archival, and warehousing.`

- **Primary Data Source:** PostgreSQL database to store and manage all data related to accounts, transactions, and users.
- **Retention and Archival:** All records must be kept for a minimum of 5 years. Older records will be archived.
- **Data Backup:** Automated backups should be performed daily, and data must be recoverable in case of failure.

---


## Non-functional requirements
`Describe the non-functional requirements; do not state how these requirements will be`
`satisfied.`

### Security
`Describe the attributes of each of the topics listed`
`- Security - describe the requirements for application system security controls; such`
`as authentication and authorization`
`- Availability - System availability is the time when the application must be`
`available for use and times that are most acceptable for maintenance.`
`- Reliability - Reliability is the probability that the system will be able to process`
`work correctly and completely without being aborted.`
`- Recoverability - Recoverability is the ability to restore function and data in the`
`event of a failure and amount of time to restore functions after failure.`
`- Business Continuity - Business continuity requirements capture the features and`
`actions pertaining to resumption of normal service, critical functions and`
`protection of data in the event of a catastrophic even`

- **Authentication and Authorization:** Only authenticated users can access the system, and role-based access control should ensure that only authorized users can perform certain actions (e.g., account deletion).
- **Encryption:** Sensitive data, such as passwords, must be encrypted at rest and in transit using industry-standard encryption protocols.
  


### Availability and reliability
- The system must be available 99.9% of the time, with minimal downtime scheduled during off-hours for maintenance.


### Recoverability
- **Backup and Restore:** In the event of system failure, the system should be restored from the most recent backup within 1 hour.


### Business Continuity
- A disaster recovery plan must be in place to restore critical services in the event of a catastrophic failure, ensuring recovery within 2 hours.


### Cost management
Azure key access provided by school

### System maintenance and support
`Describe maintenance and support requirements`

- The system must include documentation for all components, regular updates must be applied monthly, and support personnel should be available during business hours.



### Performance, Capacity and Scalability
`- Describe the Static and Dynamic numerical requirements (i.e. number of`
`simultaneous users, size of tables, number of task/transactions to be completed`
`per unit time).`
`- List the required capacities and expected volumes of major business transactions.`
`Estimate for at least 3-5 years. Expected volumes and capacities should be stated`
`in terms of current and future growth in business transactions. This input is used`
`to estimate the application's ability to either handle growing amounts of work or`
`to be readily enlarged (scalability).`

- The system must support at least 10,000 concurrent users with response times under 2 seconds for key operations like transactions.
- Expected growth over 5 years is a 20% increase in users and a 50% increase in transaction volume. The system should scale horizontally to accommodate this growth.

---






# Software modeling




## Use Case and Sequential model
`Add Use Case and Sequence diagram/s and explain each use case.`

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




## Infrastructure Architecture design



## GUI mockups



## Environments design



## Release strategy







# Software Quality Assurance (SQA)




## Test plan
