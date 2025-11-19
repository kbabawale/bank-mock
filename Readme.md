## ATM

This is a simple Spring Boot application that mocks the features of a bank.

### Features
* Authentication
* Check balance
* Display accounts
* Deposit funds
* Withdraw funds / Transfer funds between accounts
* Create new account


### Checklist
* Authorisation and Authentication
* Utility functions
* Environment variables
* Swagger Documentation
* Middlewares
* Error handling
* IoC for versioning
* CRON jobs
* Data Validation
* CORS
* Rate limiting


### DB Schemas
#### Users
* ID
* firstname
* lastname
* timestamps
* isDeleted
* email
* phone

#### Accounts
* ID
* type
* balance
* log
* timestamps
* owner
* accountNumber

### Transactions
* ID
* timestamps
* type (Internal transfer, External Transfer)
* senderAccount
* recipientAccount
* amount