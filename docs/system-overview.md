# System CardDemo - Overview for User Stories

**Version:** March 25, 2026  
**Purpose:** Single source of truth for creating well-structured User Stories

---

## 📊 Platform Statistics

- **Technology Stack:** COBOL, CICS, VSAM, JCL, DB2 (optional), IMS DB (optional), MQ (optional)
- **Architecture Pattern:** Mainframe Transaction Processing with Optional Distributed Integration
- **Key Capabilities:** Credit Card Management, Account Management, Transaction Processing, User Administration, Authorization Processing, Bill Payment
- **COBOL Programs:** 29 online and batch programs
- **BMS Maps:** 17 screen definitions
- **Copybooks:** 29 data structure definitions
- **JCL Jobs:** 33 batch processing jobs
- **Optional Modules:** 3 (Authorization with IMS-DB2-MQ, Transaction Type Management with DB2, Account Extractions with MQ-VSAM)

---

## 🏗️ High-Level Architecture

### Technology Stack
**Backend:** COBOL (Core Business Logic)  
**Transaction Processing:** CICS  
**Database:** VSAM (KSDS with AIX), DB2 (optional), IMS DB (optional)  
**Messaging:** IBM MQ (optional)  
**Batch Processing:** JCL  
**Security:** RACF  
**System-Level:** ASSEMBLER (MVSWAIT, COBDATFT utilities)

### Architectural Patterns
- **Transaction Processing Pattern:** CICS-based online transaction processing with BMS screens
- **Data Access Pattern:** VSAM file I/O for core entities, optional DB2/IMS for extensions
- **Communication Pattern:** Communication Area (COMMAREA) for program-to-program data passing
- **Batch Processing Pattern:** JCL-driven batch jobs for data loading, reporting, and maintenance
- **Multi-tier Security:** RACF-based authentication with user type differentiation (Admin/User)
- **Optional Integration Patterns:** MQ request/response for asynchronous processing, DB2 for relational data, IMS for hierarchical data

---

## 📚 Module Catalog

<!-- MODULE_LIST_START -->
**Modules:** authentication, user-management, account-management, card-management, transaction-management, bill-payment, reporting, authorization-processing, transaction-type-management, mq-integration, batch-processing, data-utilities
<!-- MODULE_LIST_END -->

### 1. Authentication
**ID:** `authentication`  
**Purpose:** User authentication and session management for CardDemo application  
**Key Components:**
- COSGN00C - Signon screen program
- COSGN00 - Signon BMS map
- USRSEC - User security VSAM file

**Public APIs:**
- Transaction CC00 - User login interface
- VSAM READ on USRSEC file for credential validation

**Business Rules:**
- Users must authenticate before accessing any application functions
- Two user types supported: Admin (A) and Regular User (U)
- Default credentials: ADMIN001/PASSWORD (admin), USER0001/PASSWORD (user)
- Failed authentication returns user to signon screen with error message

**User Story Examples:**
- As a user, I want to sign in with my credentials so that I can access my account information
- As an admin, I want to authenticate with elevated privileges so that I can manage users and system settings
- As a security officer, I want authentication to be validated against RACF so that unauthorized access is prevented

---

### 2. User Management
**ID:** `user-management`  
**Purpose:** Administrative functions for managing user accounts and permissions  
**Key Components:**
- COUSR00C - List users program
- COUSR01C - Add user program
- COUSR02C - Update user program
- COUSR03C - Delete user program
- COUSR00/01/02/03 - User management BMS maps
- COADM01C - Admin menu program

**Public APIs:**
- Transaction CU00 - List users
- Transaction CU01 - Add new user
- Transaction CU02 - Update user
- Transaction CU03 - Delete user
- Transaction CA00 - Admin menu

**Business Rules:**
- Only admin users can access user management functions
- User IDs must be unique (8 characters max)
- Passwords are required and stored in USRSEC VSAM file
- User type (Admin/User) determines access privileges
- Admin menu (CA00) provides gateway to user management and optional transaction type management

**User Story Examples:**
- As an admin, I want to add new users so that authorized personnel can access the system
- As an admin, I want to update user information so that I can maintain accurate user records
- As an admin, I want to delete users who no longer need access so that security is maintained
- As an admin, I want to see a list of all users so that I can review who has system access

---

### 3. Account Management
**ID:** `account-management`  
**Purpose:** View and update customer account information including balances, limits, and status  
**Key Components:**
- COACTVWC - Account view program
- COACTUPC - Account update program
- COACTVW - Account view BMS map
- COACTUP - Account update BMS map
- CARDDAT - Account data VSAM file
- CBACT01C/02C/03C/04C - Batch account processing programs

**Public APIs:**
- Transaction CAVW - View account details
- Transaction CAUP - Update account information
- VSAM READ/UPDATE on CARDDAT file

**Data Model:**
```cobol
ACCOUNT-RECORD (300 bytes)
- ACCT-ID: 9(11) - Account number
- ACCT-ACTIVE-STATUS: X(01) - Account status (active/inactive)
- ACCT-CURR-BAL: S9(10)V99 - Current balance
- ACCT-CREDIT-LIMIT: S9(10)V99 - Credit limit
- ACCT-CASH-CREDIT-LIMIT: S9(10)V99 - Cash advance limit
- ACCT-OPEN-DATE: X(10) - Account open date
- ACCT-EXPIRAION-DATE: X(10) - Account expiration
- ACCT-REISSUE-DATE: X(10) - Card reissue date
- ACCT-CURR-CYC-CREDIT: S9(10)V99 - Current cycle credits
- ACCT-CURR-CYC-DEBIT: S9(10)V99 - Current cycle debits
- ACCT-ADDR-ZIP: X(10) - ZIP code
- ACCT-GROUP-ID: X(10) - Account group identifier
```

**Business Rules:**
- Account balance must not exceed credit limit
- Cash credit limit cannot exceed overall credit limit
- Account status determines transaction authorization
- Account data is accessed via customer-account-card cross-reference
- Cycle credits and debits are calculated monthly
- Interest calculations run via batch job CBACT04C (INTCALC)

**User Story Examples:**
- As a user, I want to view my account balance so that I can track my spending
- As a user, I want to update my account information so that my records are current
- As a credit analyst, I want to review account limits so that I can assess credit risk
- As a user, I want to see my current cycle activity so that I can understand my monthly usage

---

### 4. Card Management
**ID:** `card-management`  
**Purpose:** Manage credit card information including card details, status, and expiration  
**Key Components:**
- COCRDLIC - Credit card list program
- COCRDSLC - Credit card details view program
- COCRDUPC - Credit card update program
- COCRDLI - Card list BMS map
- COCRDSL - Card details BMS map
- COCRDUP - Card update BMS map
- CARDAIX - Card data VSAM file with alternate index

**Public APIs:**
- Transaction CCLI - List credit cards
- Transaction CCDL - View card details
- Transaction CCUP - Update card information
- VSAM READ on CARDAIX file

**Data Model:**
```cobol
CARD-RECORD
- CARD-NUM: 9(16) - Card number
- CARD-ACCT-ID: 9(11) - Associated account
- CARD-CVV-CD: X(03) - CVV code
- CARD-EMBOSSED-NAME: X(50) - Name on card
- CARD-EXPIRAION-DATE: X(10) - Expiration date
- CARD-ACTIVE-STATUS: X(01) - Card status
```

**Business Rules:**
- Each card must be associated with a valid account
- Card numbers must be unique (16 digits)
- CVV codes are 3 digits
- Card expiration dates must be future dates
- Card status determines transaction authorization
- Cards can be linked to multiple accounts via cross-reference file (XREFFILE)

**User Story Examples:**
- As a user, I want to view all my credit cards so that I can manage my payment methods
- As a user, I want to see card details including expiration date so that I know when to request renewal
- As a user, I want to update my card information so that my details are accurate
- As a cardholder, I want to see which account each card is linked to so that I can track spending by card

---

### 5. Transaction Management
**ID:** `transaction-management`  
**Purpose:** Process, view, and manage credit card transactions  
**Key Components:**
- COTRN00C - Transaction list program
- COTRN01C - Transaction view program
- COTRN02C - Transaction add program
- COTRN00/01/02 - Transaction BMS maps
- CBTRN01C/02C/03C - Batch transaction processing programs
- TRANSACT - Transaction VSAM file

**Public APIs:**
- Transaction CT00 - List transactions
- Transaction CT01 - View transaction details
- Transaction CT02 - Add new transaction
- Batch Job POSTTRAN - Process daily transactions

**Data Model:**
```cobol
TRAN-RECORD (350 bytes)
- TRAN-ID: X(16) - Transaction identifier
- TRAN-TYPE-CD: X(02) - Transaction type code
- TRAN-CAT-CD: 9(04) - Category code
- TRAN-SOURCE: X(10) - Transaction source
- TRAN-DESC: X(100) - Description
- TRAN-AMT: S9(09)V99 - Transaction amount
- TRAN-MERCHANT-ID: 9(09) - Merchant identifier
- TRAN-MERCHANT-NAME: X(50) - Merchant name
- TRAN-MERCHANT-CITY: X(50) - Merchant city
- TRAN-MERCHANT-ZIP: X(10) - Merchant ZIP
- TRAN-CARD-NUM: X(16) - Card number
- TRAN-ORIG-TS: X(26) - Original timestamp
- TRAN-PROC-TS: X(26) - Processing timestamp
```

**Business Rules:**
- Transactions must reference valid card numbers
- Transaction amounts can be positive (charges) or negative (credits/refunds)
- Transaction types and categories from reference files (TRANTYPE, TRANCATG)
- Transactions are posted in batch via CBTRN02C program
- Daily transaction backup via TRANBKP job
- Transaction reporting via CBTRN03C program (TRANREPT job)
- Alternate index (TRANIDX) enables multiple access paths

**User Story Examples:**
- As a user, I want to view my transaction history so that I can review my spending
- As a user, I want to see transaction details including merchant information so that I can verify purchases
- As a user, I want to add manual transactions so that I can record cash advances or adjustments
- As a user, I want to filter transactions by date range so that I can find specific purchases
- As an operations team, I want to process daily transaction batches so that customer accounts are updated

---

### 6. Bill Payment
**ID:** `bill-payment`  
**Purpose:** Process bill payments against customer accounts  
**Key Components:**
- COBIL00C - Bill payment program
- COBIL00 - Bill payment BMS map

**Public APIs:**
- Transaction CB00 - Bill payment interface

**Business Rules:**
- Payment amounts must not exceed account balance + credit limit
- Payments reduce current balance
- Payment processing updates account current cycle credits
- Payments are recorded as credit transactions
- Validation ensures sufficient funds or credit available

**User Story Examples:**
- As a user, I want to make a bill payment so that I can reduce my account balance
- As a user, I want to see my available payment amount so that I know how much I can pay
- As a user, I want confirmation of my payment so that I have a record of the transaction

---

### 7. Reporting
**ID:** `reporting`  
**Purpose:** Generate transaction reports and statements  
**Key Components:**
- CORPT00C - Report menu program
- CORPT00 - Report selection BMS map
- CBSTM03A - Statement generation batch program
- CBTRN03C - Transaction report batch program

**Public APIs:**
- Transaction CR00 - Report menu
- Batch Job CREASTMT - Produce transaction statements
- Batch Job TRANREPT - Generate transaction reports

**Business Rules:**
- Reports can be filtered by date range
- Statements include account summary, transactions, and balances
- Reports are generated in batch for performance
- Multiple report formats supported (detail, summary)
- Generated statements stored for customer access

**User Story Examples:**
- As a user, I want to generate a transaction report so that I can review my spending patterns
- As a user, I want to receive monthly statements so that I can reconcile my account
- As an operations team, I want to run batch report generation so that customers receive timely statements

---

### 8. Authorization Processing
**ID:** `authorization-processing`  
**Purpose:** Process real-time credit card authorization requests via MQ with IMS and DB2 integration (Optional Module)  
**Key Components:**
- COPAUA0C - Authorization request processor (MQ trigger)
- COPAUS0C - Authorization summary display
- COPAUS1C - Authorization details display
- COPAUS2C - Fraud marking and DB2 update
- CBPAUP0C - Expired authorization purge batch
- COPAU00/01 - Authorization BMS maps
- DBPAUTP0 - HIDAM primary database
- DBPAUTX0 - HIDAM index
- AUTHFRDS - DB2 fraud tracking table

**Public APIs:**
- Transaction CP00 - Process authorization requests (MQ trigger)
- Transaction CPVS - View authorization summary
- Transaction CPVD - View authorization details
- Batch Job CBPAUP0J - Purge expired authorizations
- MQ Queue: AWS.M2.CARDDEMO.PAUTH.REQUEST (input)
- MQ Queue: AWS.M2.CARDDEMO.PAUTH.REPLY (output)

**Data Model:**
```
Authorization Request (CSV via MQ):
- AUTH-DATE, AUTH-TIME, CARD-NUM, AUTH-TYPE
- CARD-EXPIRY-DATE, MESSAGE-TYPE, MESSAGE-SOURCE
- PROCESSING-CODE, TRANSACTION-AMT
- MERCHANT-CATAGORY-CODE, ACQR-COUNTRY-CODE
- POS-ENTRY-MODE, MERCHANT-ID, MERCHANT-NAME
- MERCHANT-CITY, MERCHANT-STATE, MERCHANT-ZIP
- TRANSACTION-ID

Authorization Response (CSV via MQ):
- CARD-NUM, TRANSACTION-ID, AUTH-ID-CODE
- AUTH-RESP-CODE, AUTH-RESP-REASON, APPROVED-AMT

IMS Hierarchy:
- PAUTSUM0 (Authorization Summary - Root)
  - PAUTDTL1 (Authorization Details - Child)

DB2 AUTHFRDS Table:
- CARD_NUM, AUTH_TS, AUTH_TYPE, CARD_EXPIRY_DATE
- MESSAGE_TYPE, MESSAGE_SOURCE, AUTH_ID_CODE
- AUTH_RESP_CODE, AUTH_RESP_REASON, PROCESSING_CODE
- TRANSACTION_AMT, APPROVED_AMT, MERCHANT_CATAGORY_CODE
- MERCHANT_ID, MERCHANT_NAME, MERCHANT_CITY
- MATCH_STATUS, AUTH_FRAUD, FRAUD_RPT_DATE
- ACCT_ID, CUST_ID
```

**Business Rules:**
- Authorization requests received via MQ trigger CP00 transaction
- Account and customer data retrieved via VSAM cross-reference
- Business rules applied to approve or decline (available credit, account status)
- Response sent back via MQ reply queue
- Authorization details stored in IMS HIDAM database
- Suspicious transactions can be marked as fraudulent (PF5 on details screen)
- Fraudulent authorizations inserted into DB2 AUTHFRDS table for analytics
- Two-phase commit across IMS DB and DB2 ensures data consistency
- Expired authorizations purged daily via batch job
- Available credit adjusted when unmatched authorizations deleted

**User Story Examples:**
- As a merchant system, I want to send authorization requests via MQ so that transactions can be approved in real-time
- As a cardholder, I want my transactions to be authorized based on available credit so that fraudulent charges are declined
- As a fraud analyst, I want to view authorization summaries so that I can identify suspicious patterns
- As a fraud analyst, I want to mark suspicious authorizations as fraudulent so that they are tracked in the DB2 fraud database
- As an operations team, I want to purge expired authorizations daily so that the database remains current

**Dependencies:**
- Requires IMS DB (HIDAM configuration)
- Requires DB2 (AUTHFRDS table)
- Requires IBM MQ (request/response queues)
- Requires base CardDemo (VSAM files for account/customer data)

---

### 9. Transaction Type Management
**ID:** `transaction-type-management`  
**Purpose:** Maintain transaction type reference data in DB2 tables (Optional Module)  
**Key Components:**
- COTRTUPC - Transaction type add/edit program
- COTRTLIC - Transaction type list/update/delete program
- COTRTUP/COTRTLI - Transaction type BMS maps
- COBTUPDT - Batch transaction type maintenance
- DSNTEP4 - DB2 table creation utility
- DSNTIAUL - DB2 extract utility

**Public APIs:**
- Transaction CTTU - Add/edit transaction types
- Transaction CTLI - List/update/delete transaction types
- Batch Job CREADB21 - Create DB2 database and load tables
- Batch Job TRANEXTR - Extract DB2 data for VSAM integration
- Batch Job MNTTRDB2 - Batch maintenance of transaction types

**Data Model:**
```sql
DB2 Table: CARDDEMO.TRANSACTION_TYPE
- TR_TYPE CHAR(2) PRIMARY KEY - Transaction type code
- TR_DESCRIPTION VARCHAR(50) - Transaction description

DB2 Table: CARDDEMO.TRANSACTION_TYPE_CATEGORY
- TRC_TYPE_CODE CHAR(2) PRIMARY KEY - Type code (FK to TRANSACTION_TYPE)
- TRC_TYPE_CATEGORY CHAR(4) PRIMARY KEY - Category code
- TRC_CAT_DATA VARCHAR(50) - Category description
- Foreign Key: TRC_TYPE_CODE references TRANSACTION_TYPE.TR_TYPE
  with DELETE RESTRICT
```

**Business Rules:**
- Transaction types stored in DB2 for administrative functions
- Data extracted and synchronized to VSAM for high-performance transaction processing
- Admin menu options 5 and 6 enable transaction type management
- Cursor processing supports forward/backward paging through transaction types
- Delete operations check referential integrity (category relationships)
- Static embedded SQL with host variables for DB2 operations
- Proper SQLCA error handling and commit/rollback management

**User Story Examples:**
- As an admin, I want to add new transaction types so that new transaction categories can be processed
- As an admin, I want to update transaction type descriptions so that terminology remains current
- As an admin, I want to delete obsolete transaction types so that the reference data is clean
- As an admin, I want to page through transaction types so that I can review the complete catalog
- As an operations team, I want to extract DB2 transaction types to VSAM so that online transactions have fast access to reference data

**Dependencies:**
- Requires DB2 subsystem
- Requires CICS with DB2 support
- Requires base CardDemo (VSAM files for transaction processing)

---

### 10. MQ Integration
**ID:** `mq-integration`  
**Purpose:** Enable account data extraction and system inquiries via IBM MQ (Optional Module)  
**Key Components:**
- CODATE01 - System date inquiry via MQ
- COACCT01 - Account details inquiry via MQ

**Public APIs:**
- Transaction CDRD - Inquire system date via MQ
- Transaction CDRA - Inquire account details via MQ
- MQ Queues: CARDDEMO.REQUEST.QUEUE, CARDDEMO.RESPONSE.QUEUE

**Data Model:**
```cobol
Date Request Message:
- REQUEST-TYPE: X(4) VALUE 'DATE'
- REQUEST-ID: X(8)

Date Response Message:
- RESPONSE-TYPE: X(4) VALUE 'DATE'
- RESPONSE-ID: X(8)
- SYSTEM-DATE: X(10)

Account Request Message:
- REQUEST-TYPE: X(4) VALUE 'ACCT'
- REQUEST-ID: X(8)
- ACCOUNT-NUMBER: X(11)

Account Response Message:
- RESPONSE-TYPE: X(4) VALUE 'ACCT'
- RESPONSE-ID: X(8)
- ACCOUNT-DATA: X(300)
```

**Business Rules:**
- Request/response pattern using asynchronous MQ
- Message correlation using REQUEST-ID
- Account data extracted from VSAM files for MQ transmission
- Proper error handling for MQ operations
- Demonstrates asynchronous processing patterns

**User Story Examples:**
- As an external system, I want to query system date via MQ so that I can synchronize operations
- As an external system, I want to retrieve account details via MQ so that I can integrate with CardDemo data
- As a developer, I want MQ request/response examples so that I can implement similar integration patterns

**Dependencies:**
- Requires IBM MQ
- Requires CICS with MQ support
- Requires base CardDemo (VSAM files)

---

### 11. Batch Processing
**ID:** `batch-processing`  
**Purpose:** Execute scheduled and on-demand batch operations for data loading, processing, and maintenance  
**Key Components:**
- JCL Jobs (33 total)
- CBTRN02C - Transaction posting batch program
- CBACT04C - Interest calculation batch program
- CBSTM03A - Statement generation
- CBPAUP0C - Authorization purge (optional module)
- Various IDCAMS utilities for VSAM operations

**Public APIs:**
- Job CLOSEFIL - Close VSAM files in CICS
- Job ACCTFILE - Load account database
- Job CARDFILE - Load card database
- Job CUSTFILE - Load customer database
- Job XREFFILE - Load cross-reference database
- Job POSTTRAN - Core transaction processing
- Job INTCALC - Run interest calculations
- Job TRANBKP - Backup transaction database
- Job COMBTRAN - Combine system transactions with daily ones
- Job CREASTMT - Produce transaction statement
- Job TRANIDX - Define alternate index on transaction file
- Job OPENFIL - Open files in CICS
- Job WAITSTEP - Wait job for given time
- Job CREADB21 - Create DB2 database (optional)
- Job TRANEXTR - Extract DB2 data (optional)
- Job CBPAUP0J - Purge expired authorizations (optional)

**Business Rules:**
- Batch jobs must run in specific sequence (see installation guide)
- Files must be closed in CICS before batch processing
- Files must be opened in CICS after batch processing
- GDG (Generation Data Groups) used for versioned datasets
- Transaction processing updates account balances and cycle totals
- Interest calculations run monthly
- Statement generation creates customer reports
- Batch processing enables high-volume operations without impacting online performance

**User Story Examples:**
- As an operations team, I want to run daily batch processing so that transactions are posted to accounts
- As an operations team, I want to close and open VSAM files so that batch jobs can safely access data
- As an operations team, I want to load sample data so that the system can be tested
- As a DBA, I want to backup transaction data so that recovery is possible in case of failure
- As an operations team, I want to generate customer statements so that customers receive monthly reports

---

### 12. Data Utilities
**ID:** `data-utilities`  
**Purpose:** System-level utilities for data conversion and processing support  
**Key Components:**
- MVSWAIT (ASSEMBLER) - Timer control for batch jobs
- COBDATFT (ASSEMBLER) - Date format conversion utility
- CSUTLDTC - Date utility COBOL program
- IDCAMS - VSAM utilities
- SORT - Data sorting utility

**Public APIs:**
- MVSWAIT - Wait for specified time duration
- COBDATFT - Convert date formats between various mainframe formats
- IDCAMS - Define/delete/repro/print VSAM datasets
- SORT - Sort flat files and VSAM datasets

**Business Rules:**
- Date conversions support multiple formats (YYYYMMDD, Julian, etc.)
- Wait utilities enable job scheduling and dependencies
- VSAM utilities handle KSDS, ESDS, RRDS, and AIX
- Sort utilities support various record formats (FB, VB, FBA)

**User Story Examples:**
- As a batch job, I want to wait for a specified time so that I can coordinate with other processes
- As a batch program, I want to convert date formats so that data is properly formatted
- As an operations team, I want to define VSAM datasets so that data files can be created
- As an operations team, I want to sort transaction files so that data is ordered for processing

---

## 🔄 Architecture Diagram

```mermaid
graph TB
    subgraph "User Interface Layer"
        BMS[BMS Screens<br/>17 Maps]
        CICS[CICS Transaction<br/>Processing]
    end
    
    subgraph "Business Logic Layer"
        AUTH[Authentication<br/>COSGN00C]
        USRMGMT[User Management<br/>COUSR00C-03C]
        ACCTMGMT[Account Management<br/>COACTVWC/COACTUPC]
        CARDMGMT[Card Management<br/>COCRDLIC/COCRDSLC/COCRDUPC]
        TRANMGMT[Transaction Management<br/>COTRN00C-02C]
        BILLPMT[Bill Payment<br/>COBIL00C]
        RPTMGMT[Reporting<br/>CORPT00C]
        
        subgraph "Optional Modules"
            AUTHPROC[Authorization Processing<br/>COPAUA0C/COPAUS0C-2C]
            TRANTMGMT[Transaction Type Mgmt<br/>COTRTUPC/COTRTLIC]
            MQINT[MQ Integration<br/>CODATE01/COACCT01]
        end
    end
    
    subgraph "Data Layer"
        VSAM1[USRSEC<br/>User Security]
        VSAM2[CARDDAT<br/>Account Data]
        VSAM3[CARDAIX<br/>Card Data]
        VSAM4[CUSTDATA<br/>Customer Data]
        VSAM5[TRANSACT<br/>Transaction Data]
        VSAM6[XREFFILE<br/>Cross Reference]
        VSAM7[DISCGRP<br/>Disclosure Groups]
        VSAM8[TRANCATG<br/>Transaction Categories]
        VSAM9[TRANTYPE<br/>Transaction Types]
        
        subgraph "Optional Databases"
            DB2[(DB2<br/>Transaction Types<br/>Fraud Tracking)]
            IMS[(IMS DB<br/>Authorization<br/>Hierarchy)]
        end
    end
    
    subgraph "Integration Layer"
        MQ[IBM MQ<br/>Authorization Requests<br/>Account Inquiries]
    end
    
    subgraph "Batch Layer"
        BATCH[JCL Batch Jobs<br/>33 Jobs]
        BATCHPRG[Batch Programs<br/>CBTRN02C/CBACT04C<br/>CBSTM03A]
    end
    
    BMS --> CICS
    CICS --> AUTH
    CICS --> USRMGMT
    CICS --> ACCTMGMT
    CICS --> CARDMGMT
    CICS --> TRANMGMT
    CICS --> BILLPMT
    CICS --> RPTMGMT
    CICS --> AUTHPROC
    CICS --> TRANTMGMT
    CICS --> MQINT
    
    AUTH --> VSAM1
    USRMGMT --> VSAM1
    ACCTMGMT --> VSAM2
    ACCTMGMT --> VSAM6
    CARDMGMT --> VSAM3
    CARDMGMT --> VSAM6
    TRANMGMT --> VSAM5
    TRANMGMT --> VSAM8
    TRANMGMT --> VSAM9
    BILLPMT --> VSAM2
    RPTMGMT --> VSAM5
    
    AUTHPROC --> MQ
    AUTHPROC --> IMS
    AUTHPROC --> DB2
    AUTHPROC --> VSAM2
    AUTHPROC --> VSAM4
    TRANTMGMT --> DB2
    MQINT --> MQ
    MQINT --> VSAM2
    
    BATCH --> BATCHPRG
    BATCHPRG --> VSAM2
    BATCHPRG --> VSAM3
    BATCHPRG --> VSAM4
    BATCHPRG --> VSAM5
    BATCHPRG --> VSAM6
    BATCHPRG --> VSAM7
    BATCHPRG --> VSAM8
    BATCHPRG --> VSAM9
    BATCHPRG --> DB2
    BATCHPRG --> IMS
```

---

## 🔄 Module Dependencies

```mermaid
graph LR
    AUTH[Authentication]
    USRMGMT[User Management]
    ACCTMGMT[Account Management]
    CARDMGMT[Card Management]
    TRANMGMT[Transaction Management]
    BILLPMT[Bill Payment]
    RPTMGMT[Reporting]
    AUTHPROC[Authorization Processing]
    TRANTMGMT[Transaction Type Mgmt]
    MQINT[MQ Integration]
    BATCH[Batch Processing]
    DATAUTIL[Data Utilities]
    
    AUTH --> USRMGMT
    AUTH --> ACCTMGMT
    AUTH --> CARDMGMT
    AUTH --> TRANMGMT
    AUTH --> BILLPMT
    AUTH --> RPTMGMT
    AUTH --> AUTHPROC
    AUTH --> TRANTMGMT
    
    ACCTMGMT --> CARDMGMT
    ACCTMGMT --> TRANMGMT
    ACCTMGMT --> BILLPMT
    ACCTMGMT --> AUTHPROC
    
    CARDMGMT --> TRANMGMT
    CARDMGMT --> AUTHPROC
    
    TRANMGMT --> RPTMGMT
    TRANMGMT --> TRANTMGMT
    
    AUTHPROC -.Optional.-> MQINT
    TRANTMGMT -.Optional.-> BATCH
    
    BATCH --> DATAUTIL
    
    style AUTHPROC stroke-dasharray: 5 5
    style TRANTMGMT stroke-dasharray: 5 5
    style MQINT stroke-dasharray: 5 5
```

---

## 📊 Data Models

### Core Entities

#### User Security (USRSEC)
```cobol
CSUSR01Y - User Security Record
- USER-ID: X(08) - User identifier
- USER-PWD: X(08) - User password
- USER-TYPE: X(01) - User type (A=Admin, U=User)
- USER-FNAME: X(25) - First name
- USER-LNAME: X(25) - Last name
```

#### Customer (CUSTDATA)
```cobol
CVCUS01Y - Customer Record (500 bytes)
- CUST-ID: 9(09) - Customer identifier
- CUST-FIRST-NAME: X(25) - First name
- CUST-MIDDLE-NAME: X(25) - Middle name
- CUST-LAST-NAME: X(25) - Last name
- CUST-ADDR-LINE-1: X(50) - Address line 1
- CUST-ADDR-LINE-2: X(50) - Address line 2
- CUST-ADDR-LINE-3: X(50) - Address line 3
- CUST-ADDR-STATE-CD: X(02) - State code
- CUST-ADDR-COUNTRY-CD: X(03) - Country code
- CUST-ADDR-ZIP: X(10) - ZIP code
- CUST-PHONE-NUM-1: X(15) - Primary phone
- CUST-PHONE-NUM-2: X(15) - Secondary phone
- CUST-SSN: 9(09) - Social Security Number
- CUST-GOVT-ISSUED-ID: X(20) - Government ID
- CUST-DOB-YYYY-MM-DD: X(10) - Date of birth
- CUST-EFT-ACCOUNT-ID: X(10) - EFT account
- CUST-PRI-CARD-HOLDER-IND: X(01) - Primary cardholder indicator
- CUST-FICO-CREDIT-SCORE: 9(03) - FICO score
```

#### Account (CARDDAT)
```cobol
CVACT01Y - Account Record (300 bytes)
- ACCT-ID: 9(11) - Account identifier
- ACCT-ACTIVE-STATUS: X(01) - Active status
- ACCT-CURR-BAL: S9(10)V99 - Current balance
- ACCT-CREDIT-LIMIT: S9(10)V99 - Credit limit
- ACCT-CASH-CREDIT-LIMIT: S9(10)V99 - Cash credit limit
- ACCT-OPEN-DATE: X(10) - Open date
- ACCT-EXPIRAION-DATE: X(10) - Expiration date
- ACCT-REISSUE-DATE: X(10) - Reissue date
- ACCT-CURR-CYC-CREDIT: S9(10)V99 - Current cycle credit
- ACCT-CURR-CYC-DEBIT: S9(10)V99 - Current cycle debit
- ACCT-ADDR-ZIP: X(10) - ZIP code
- ACCT-GROUP-ID: X(10) - Group identifier
```

#### Card (CARDAIX)
```cobol
CVACT02Y - Card Record (150 bytes)
- CARD-NUM: 9(16) - Card number
- CARD-ACCT-ID: 9(11) - Account identifier
- CARD-CVV-CD: X(03) - CVV code
- CARD-EMBOSSED-NAME: X(50) - Embossed name
- CARD-EXPIRAION-DATE: X(10) - Expiration date
- CARD-ACTIVE-STATUS: X(01) - Active status
```

#### Transaction (TRANSACT)
```cobol
CVTRA05Y - Transaction Record (350 bytes)
- TRAN-ID: X(16) - Transaction identifier
- TRAN-TYPE-CD: X(02) - Transaction type code
- TRAN-CAT-CD: 9(04) - Category code
- TRAN-SOURCE: X(10) - Transaction source
- TRAN-DESC: X(100) - Description
- TRAN-AMT: S9(09)V99 - Amount
- TRAN-MERCHANT-ID: 9(09) - Merchant identifier
- TRAN-MERCHANT-NAME: X(50) - Merchant name
- TRAN-MERCHANT-CITY: X(50) - Merchant city
- TRAN-MERCHANT-ZIP: X(10) - Merchant ZIP
- TRAN-CARD-NUM: X(16) - Card number
- TRAN-ORIG-TS: X(26) - Original timestamp
- TRAN-PROC-TS: X(26) - Processing timestamp
```

#### Cross Reference (XREFFILE)
```cobol
CVACT03Y - Cross Reference Record (50 bytes)
- XREF-CARD-NUM: 9(16) - Card number
- XREF-CUST-ID: 9(09) - Customer identifier
- XREF-ACCT-ID: 9(11) - Account identifier
```

### Communication Area

```cobol
COCOM01Y - CARDDEMO-COMMAREA
  CDEMO-GENERAL-INFO:
    - CDEMO-FROM-TRANID: X(04) - Source transaction ID
    - CDEMO-FROM-PROGRAM: X(08) - Source program name
    - CDEMO-TO-TRANID: X(04) - Target transaction ID
    - CDEMO-TO-PROGRAM: X(08) - Target program name
    - CDEMO-USER-ID: X(08) - Current user ID
    - CDEMO-USER-TYPE: X(01) - User type (A=Admin, U=User)
    - CDEMO-PGM-CONTEXT: 9(01) - Program context (0=Enter, 1=Reenter)
  
  CDEMO-CUSTOMER-INFO:
    - CDEMO-CUST-ID: 9(09) - Customer ID
    - CDEMO-CUST-FNAME: X(25) - First name
    - CDEMO-CUST-MNAME: X(25) - Middle name
    - CDEMO-CUST-LNAME: X(25) - Last name
  
  CDEMO-ACCOUNT-INFO:
    - CDEMO-ACCT-ID: 9(11) - Account ID
    - CDEMO-ACCT-STATUS: X(01) - Account status
  
  CDEMO-CARD-INFO:
    - CDEMO-CARD-NUM: 9(16) - Card number
  
  CDEMO-MORE-INFO:
    - CDEMO-LAST-MAP: X(7) - Last map name
    - CDEMO-LAST-MAPSET: X(7) - Last mapset name
```

---

## 📋 Business Rules by Module

### Authentication Module Rules
- **AUTH-001**: All users must authenticate via CC00 transaction before accessing any functions
- **AUTH-002**: User credentials validated against USRSEC VSAM file
- **AUTH-003**: Two user types supported: Admin (A) and Regular User (U)
- **AUTH-004**: User type determines accessible menu options and transactions
- **AUTH-005**: Failed authentication displays error message and returns to signon screen
- **AUTH-006**: Session information stored in COMMAREA for inter-program communication
- **AUTH-007**: PF3 key returns "Thank you for using CardDemo" message

### User Management Rules
- **USRMGMT-001**: Only admin users (USER-TYPE='A') can access user management functions
- **USRMGMT-002**: User IDs must be unique, maximum 8 characters
- **USRMGMT-003**: Passwords required for all users, maximum 8 characters
- **USRMGMT-004**: User first name and last name are required fields
- **USRMGMT-005**: User deletion removes record from USRSEC file
- **USRMGMT-006**: User update preserves User ID (key field)
- **USRMGMT-007**: User list supports scrolling with PF7/PF8 keys

### Account Management Rules
- **ACCTMGMT-001**: Account balance must not exceed credit limit
- **ACCTMGMT-002**: Cash credit limit cannot exceed overall credit limit
- **ACCTMGMT-003**: Account status (ACCT-ACTIVE-STATUS) determines transaction authorization
- **ACCTMGMT-004**: Account access via customer-account-card cross-reference (XREFFILE)
- **ACCTMGMT-005**: Cycle credits and debits calculated monthly
- **ACCTMGMT-006**: Interest calculations run via batch job CBACT04C (INTCALC)
- **ACCTMGMT-007**: Account open date must be in past
- **ACCTMGMT-008**: Account expiration date must be in future
- **ACCTMGMT-009**: Account group ID enables grouping for reporting

### Card Management Rules
- **CARDMGMT-001**: Each card must reference a valid account (CARD-ACCT-ID)
- **CARDMGMT-002**: Card numbers must be unique, exactly 16 digits
- **CARDMGMT-003**: CVV codes are exactly 3 characters
- **CARDMGMT-004**: Card expiration dates must be future dates (MM/YY format)
- **CARDMGMT-005**: Card status (CARD-ACTIVE-STATUS) determines transaction authorization
- **CARDMGMT-006**: Cards linked to accounts via cross-reference file (XREFFILE)
- **CARDMGMT-007**: Embossed name maximum 50 characters
- **CARDMGMT-008**: Card list accessible via CCLI transaction
- **CARDMGMT-009**: Card details viewable via CCDL transaction
- **CARDMGMT-010**: Card updates via CCUP transaction

### Transaction Management Rules
- **TRANMGMT-001**: All transactions must reference valid card numbers
- **TRANMGMT-002**: Transaction amounts: positive=charges, negative=credits/refunds
- **TRANMGMT-003**: Transaction types from TRANTYPE reference file
- **TRANMGMT-004**: Transaction categories from TRANCATG reference file
- **TRANMGMT-005**: Transactions posted in batch via CBTRN02C program (POSTTRAN job)
- **TRANMGMT-006**: Daily transaction backup via TRANBKP job
- **TRANMGMT-007**: Transaction reporting via CBTRN03C program (TRANREPT job)
- **TRANMGMT-008**: Alternate index (TRANIDX) enables access by card number and date
- **TRANMGMT-009**: Transaction timestamps: TRAN-ORIG-TS (original), TRAN-PROC-TS (processing)
- **TRANMGMT-010**: Merchant information mandatory for purchase transactions
- **TRANMGMT-011**: Transaction description maximum 100 characters
- **TRANMGMT-012**: Transaction source identifies origination (online, batch, authorization)

### Bill Payment Rules
- **BILLPMT-001**: Payment amounts validated against account balance + credit limit
- **BILLPMT-002**: Payments reduce current account balance (ACCT-CURR-BAL)
- **BILLPMT-003**: Payments update account current cycle credits (ACCT-CURR-CYC-CREDIT)
- **BILLPMT-004**: Payments recorded as credit transactions (negative amount)
- **BILLPMT-005**: Payment processing validates sufficient funds or credit available
- **BILLPMT-006**: Zero or negative payment amounts rejected

### Reporting Rules
- **RPTMGMT-001**: Reports filterable by date range
- **RPTMGMT-002**: Statements include account summary, transactions, and balances
- **RPTMGMT-003**: Reports generated in batch for performance (CREASTMT job)
- **RPTMGMT-004**: Multiple report formats supported: detail and summary
- **RPTMGMT-005**: Generated statements stored for customer access
- **RPTMGMT-006**: Transaction reports via TRANREPT job (CBTRN03C program)
- **RPTMGMT-007**: Report generation combines data from TRANSACT and CARDDAT files

### Authorization Processing Rules (Optional)
- **AUTHPROC-001**: Authorization requests received via MQ (AWS.M2.CARDDEMO.PAUTH.REQUEST queue)
- **AUTHPROC-002**: Account and customer data retrieved via VSAM cross-reference
- **AUTHPROC-003**: Authorization approved if: card active, account active, sufficient available credit
- **AUTHPROC-004**: Authorization declined if: card inactive, account inactive, insufficient credit, expired card
- **AUTHPROC-005**: Response sent via MQ reply queue (AWS.M2.CARDDEMO.PAUTH.REPLY)
- **AUTHPROC-006**: Authorization details stored in IMS HIDAM database (DBPAUTP0)
- **AUTHPROC-007**: Fraudulent authorizations marked via PF5 on CPVD screen
- **AUTHPROC-008**: Fraud transactions inserted into DB2 AUTHFRDS table
- **AUTHPROC-009**: Two-phase commit ensures consistency across IMS and DB2
- **AUTHPROC-010**: Expired authorizations purged daily (CBPAUP0J job)
- **AUTHPROC-011**: Available credit adjusted when unmatched authorizations deleted
- **AUTHPROC-012**: Authorization summary accessible via CPVS transaction
- **AUTHPROC-013**: Authorization details accessible via CPVD transaction

### Transaction Type Management Rules (Optional)
- **TRANTMGMT-001**: Transaction types stored in DB2 TRANSACTION_TYPE table
- **TRANTMGMT-002**: Transaction type codes are 2 characters (CHAR(2))
- **TRANTMGMT-003**: Transaction descriptions maximum 50 characters (VARCHAR(50))
- **TRANTMGMT-004**: Category codes are 4 characters (CHAR(4))
- **TRANTMGMT-005**: Delete operations enforce referential integrity (DELETE RESTRICT)
- **TRANTMGMT-006**: Data extracted to VSAM via TRANEXTR job for transaction processing
- **TRANTMGMT-007**: Admin menu options 5 and 6 enable management (CTLI, CTTU transactions)
- **TRANTMGMT-008**: Cursor processing supports forward/backward paging
- **TRANTMGMT-009**: Static embedded SQL with SQLCA error handling
- **TRANTMGMT-010**: Batch maintenance via MNTTRDB2 job (COBTUPDT program)

### Batch Processing Rules
- **BATCH-001**: Files must be closed in CICS (CLOSEFIL) before batch processing
- **BATCH-002**: Files must be opened in CICS (OPENFIL) after batch processing
- **BATCH-003**: Jobs must run in installation-specified sequence
- **BATCH-004**: GDG bases defined for versioned datasets (DEFGDGB, DEFGDGD jobs)
- **BATCH-005**: Transaction posting (POSTTRAN) updates account balances
- **BATCH-006**: Interest calculation (INTCALC) runs monthly
- **BATCH-007**: Statement generation (CREASTMT) produces customer reports
- **BATCH-008**: Transaction backup (TRANBKP) creates recovery points
- **BATCH-009**: Transaction combination (COMBTRAN) merges system and daily files
- **BATCH-010**: Alternate index creation (TRANIDX) after transaction updates

---

## 🎯 Patterns for User Stories

### Templates by Domain

#### Authentication Stories
**Pattern:** As a [user/admin] I want [authentication action] so that [security value]
- Example 1: As a user, I want to sign in with my credentials so that I can securely access my account
- Example 2: As an admin, I want to authenticate with elevated privileges so that I can manage system users
- Example 3: As a security officer, I want failed login attempts tracked so that unauthorized access can be detected

#### User Management Stories
**Pattern:** As an admin I want [user action] so that [administrative value]
- Example 1: As an admin, I want to add new users so that authorized personnel can access the system
- Example 2: As an admin, I want to update user information so that records remain accurate
- Example 3: As an admin, I want to delete inactive users so that security is maintained

#### Account Management Stories
**Pattern:** As a [cardholder/analyst] I want [account action] so that [account value]
- Example 1: As a cardholder, I want to view my account balance so that I can track my spending
- Example 2: As a cardholder, I want to update my account information so that my details are current
- Example 3: As a credit analyst, I want to review account limits so that I can assess credit risk

#### Card Management Stories
**Pattern:** As a [cardholder/admin] I want [card action] so that [card value]
- Example 1: As a cardholder, I want to view all my credit cards so that I can manage my payment methods
- Example 2: As a cardholder, I want to see card expiration dates so that I know when to request renewal
- Example 3: As an admin, I want to deactivate lost cards so that fraudulent use is prevented

#### Transaction Management Stories
**Pattern:** As a [user/merchant] I want [transaction action] so that [transaction value]
- Example 1: As a user, I want to view my transaction history so that I can review my spending
- Example 2: As a user, I want to filter transactions by date so that I can find specific purchases
- Example 3: As a merchant, I want transactions processed in batch so that accounts are updated daily

#### Bill Payment Stories
**Pattern:** As a cardholder I want [payment action] so that [payment value]
- Example 1: As a cardholder, I want to make a bill payment so that I can reduce my balance
- Example 2: As a cardholder, I want to see my available payment amount so that I know my options
- Example 3: As a cardholder, I want payment confirmation so that I have a record

#### Reporting Stories
**Pattern:** As a [user/analyst] I want [report action] so that [reporting value]
- Example 1: As a user, I want to generate a transaction report so that I can review spending patterns
- Example 2: As a user, I want monthly statements so that I can reconcile my account
- Example 3: As an analyst, I want batch report generation so that customers receive timely statements

#### Authorization Processing Stories (Optional)
**Pattern:** As a [merchant/analyst] I want [authorization action] so that [authorization value]
- Example 1: As a merchant system, I want to send authorization requests via MQ so that transactions are approved in real-time
- Example 2: As a fraud analyst, I want to view authorization summaries so that I can identify suspicious patterns
- Example 3: As a fraud analyst, I want to mark fraudulent authorizations so that they are tracked in the fraud database

#### Integration Stories (Optional)
**Pattern:** As an [external system] I want [integration action] so that [integration value]
- Example 1: As an external system, I want to query account details via MQ so that I can integrate with CardDemo
- Example 2: As an external system, I want to receive authorization responses so that I can complete transactions
- Example 3: As a developer, I want MQ request/response patterns so that I can implement similar integrations

### Story Complexity

#### Simple (1-2 points)
- View existing data (account, card, transaction)
- Simple CRUD with existing screen patterns
- Direct VSAM read operations
- Standard menu navigation
- Basic data validation

**Examples:**
- View account balance (CAVW)
- View card list (CCLI)
- View transaction history (CT00)
- Navigate to main menu (CM00)

#### Medium (3-5 points)
- CRUD with business logic validation
- Cross-file data access (cross-reference lookups)
- Screen updates with calculations
- Data formatting and presentation
- Error handling and user feedback

**Examples:**
- Update account information with balance validation (CAUP)
- Add transaction with merchant data (CT02)
- Make bill payment with credit limit check (CB00)
- Add user with validation (CU01)

#### Complex (5-8 points)
- Multi-system integrations (MQ, DB2, IMS)
- Batch processing with file coordination
- Two-phase commit transactions
- Cursor-based data navigation
- Report generation with data aggregation
- Authorization processing with fraud detection

**Examples:**
- Process authorization request via MQ with IMS/DB2 updates (CP00)
- Mark authorization as fraudulent with DB2 insert (CPVD with PF5)
- Generate customer statement in batch (CREASTMT job)
- Manage transaction types with DB2 cursors (CTLI)
- Post daily transactions in batch (POSTTRAN job)

### Acceptance Criteria Patterns

#### Authentication Criteria
- Must validate credentials against USRSEC file
- Must display appropriate error messages for invalid credentials
- Must establish user session with COMMAREA
- Must redirect admin users to admin menu (CA00)
- Must redirect regular users to main menu (CM00)
- Must handle PF3 key to display thank you message

#### Data Validation Criteria
- Must validate required fields are not empty/spaces
- Must validate numeric fields contain valid numbers
- Must validate date fields are in correct format (YYYY-MM-DD or MM/YY)
- Must validate amounts are within allowable ranges
- Must validate foreign key relationships (account exists, card exists)
- Must display field-level error messages

#### Transaction Processing Criteria
- Must complete within [X] seconds (online: <3s, batch: defined by job)
- Must update all related files atomically
- Must handle VSAM errors gracefully
- Must log errors for troubleshooting
- Must preserve data integrity on failure

#### User Interface Criteria
- Must display data in correct format on BMS screen
- Must handle all function keys (Enter, PF3, PF7, PF8, etc.)
- Must position cursor at error field
- Must display appropriate help text
- Must support scrolling for multi-page data

#### Integration Criteria (Optional Modules)
- Must send/receive MQ messages in correct format
- Must handle MQ timeout conditions
- Must perform two-phase commit for IMS/DB2 updates
- Must validate DB2 SQLCA for errors
- Must handle DB2 cursor positioning

---

## ⚡ Performance Budgets

### Online Transaction Performance
- **Signon (CC00):** < 2s (95th percentile)
- **Menu Navigation:** < 1s (95th percentile)
- **Account View (CAVW):** < 3s (95th percentile)
- **Account Update (CAUP):** < 5s (95th percentile)
- **Card List (CCLI):** < 3s (95th percentile)
- **Transaction List (CT00):** < 4s (95th percentile)
- **Transaction Add (CT02):** < 5s (95th percentile)
- **Bill Payment (CB00):** < 5s (95th percentile)
- **Authorization Request (CP00):** < 2s (95th percentile) - Real-time requirement
- **Authorization View (CPVS/CPVD):** < 3s (95th percentile)

### Batch Processing Performance
- **Account File Load (ACCTFILE):** < 5 minutes for 10,000 records
- **Card File Load (CARDFILE):** < 5 minutes for 10,000 records
- **Transaction Posting (POSTTRAN):** < 30 minutes for 100,000 transactions
- **Interest Calculation (INTCALC):** < 15 minutes for 10,000 accounts
- **Statement Generation (CREASTMT):** < 60 minutes for 10,000 accounts
- **Authorization Purge (CBPAUP0J):** < 10 minutes for 50,000 authorizations

### Database Performance
- **VSAM Read:** < 100ms (P95)
- **VSAM Update:** < 200ms (P95)
- **DB2 Query:** < 500ms (P95)
- **IMS DB Read:** < 150ms (P95)
- **IMS DB Update:** < 300ms (P95)

### Messaging Performance
- **MQ Send/Receive:** < 100ms (P95)
- **MQ End-to-End Latency:** < 500ms (P95)

### Resource Utilization
- **CICS Region:** Target < 70% CPU utilization
- **VSAM Buffer Pool:** Target > 90% hit ratio
- **DB2 Buffer Pool:** Target > 95% hit ratio
- **MQ Channel:** Target < 50% capacity

---

## 🚨 Readiness Considerations

### Technical Risks

**RISK-001: VSAM File Contention**
- **Description:** High concurrent access to VSAM files may cause contention and performance degradation
- **Mitigation:** Implement proper file closing/opening in batch processing; use alternate indexes for multi-path access; monitor LSR pool utilization

**RISK-002: CICS Transaction Timeout**
- **Description:** Long-running transactions may timeout, especially with DB2/IMS integrations
- **Mitigation:** Set appropriate CICS timeout values; optimize DB2 queries; implement async processing for long operations

**RISK-003: MQ Message Loss**
- **Description:** Authorization requests via MQ may be lost if not properly persisted
- **Mitigation:** Use persistent MQ messages; implement retry logic; maintain correlation IDs for tracking

**RISK-004: IMS/DB2 Two-Phase Commit Failure**
- **Description:** Distributed transaction failure may leave data inconsistent across IMS and DB2
- **Mitigation:** Implement proper syncpoint handling; maintain audit trails; establish recovery procedures

**RISK-005: Batch Job Failure Recovery**
- **Description:** Batch job failures mid-stream may leave data in inconsistent state
- **Mitigation:** Implement checkpoint/restart logic; use GDG for version control; maintain backup/restore procedures

**RISK-006: Data Migration Accuracy**
- **Description:** EBCDIC/ASCII conversion during data migration may corrupt data
- **Mitigation:** Use provided data files in EBCDIC format; test conversions thoroughly; validate data post-migration

### Tech Debt

**DEBT-001: Hard-Coded Dataset Names**
- **Impact:** Dataset names contain HLQ (AWS.M2), requiring modifications for different environments
- **Resolution:** Externalize dataset names to JCL symbolics or CICS resource definitions

**DEBT-002: Limited Error Logging**
- **Impact:** Error messages displayed on screen but not logged for analysis
- **Resolution:** Implement centralized error logging to DB2 or sequential file

**DEBT-003: Mixed Coding Styles**
- **Impact:** Programs use different coding styles, making maintenance harder
- **Resolution:** Intentional design for testing modernization tools; document patterns

**DEBT-004: Limited Unit Test Coverage**
- **Impact:** No automated unit tests for COBOL programs
- **Resolution:** Implement unit testing framework; create test data generators

**DEBT-005: Manual CICS Resource Management**
- **Impact:** CICS resources defined manually via CEDA or DFHCSDUP
- **Resolution:** Automate CICS resource definition using provided CSD files

### Sequencing for User Stories

#### Prerequisites
1. Base CardDemo installation complete (VSAM files, CICS region, programs compiled)
2. User security file (USRSEC) loaded with initial users
3. Sample data loaded (accounts, cards, customers, cross-references)
4. All VSAM files opened in CICS
5. For optional modules: DB2/IMS/MQ configured and accessible

#### Recommended Development Order

**Phase 1: Core Foundation**
1. Authentication (CC00) - Required for all other functions
2. Main Menu (CM00) - Navigation hub
3. Account View (CAVW) - Read-only access to verify data
4. Card List (CCLI) - Read-only access to verify data
5. Transaction List (CT00) - Read-only access to verify data

**Phase 2: Data Management**
6. User Management (CU00-CU03) - Admin functions
7. Account Update (CAUP) - Write operations with validation
8. Card Update (CCUP) - Write operations with validation
9. Transaction Add (CT02) - Write operations with business logic

**Phase 3: Business Functions**
10. Bill Payment (CB00) - Business logic with calculations
11. Reporting (CR00) - Data aggregation and presentation

**Phase 4: Optional Modules (if required)**
12. Transaction Type Management (CTLI, CTTU) - Requires DB2
13. MQ Integration (CDRD, CDRA) - Requires MQ
14. Authorization Processing (CP00, CPVS, CPVD) - Requires IMS, DB2, MQ

**Phase 5: Batch Processing**
15. Batch data loading (ACCTFILE, CARDFILE, CUSTFILE, XREFFILE)
16. Batch transaction processing (POSTTRAN)
17. Batch reporting (CREASTMT)
18. Batch maintenance (INTCALC, CBPAUP0J)

---

## 📈 Success Metrics

### Adoption Metrics
- **User Onboarding:** Target: 90% of users successfully authenticate on first attempt
- **Feature Usage:** Target: 80% of users access account view and transaction list within first session
- **Admin Adoption:** Target: 100% of admins use user management functions for user provisioning

### Business Impact Metrics
- **Transaction Processing Accuracy:** Target: 99.99% accuracy (failed validations excluded)
- **Authorization Approval Rate:** Target: > 95% of valid authorization requests approved within SLA
- **Batch Processing Success Rate:** Target: 99% of batch jobs complete successfully without manual intervention
- **Statement Generation Timeliness:** Target: 100% of customer statements generated within defined cycle window
- **Fraud Detection Rate:** Target: > 90% of marked fraudulent authorizations confirmed by analysis
- **System Availability:** Target: 99.9% uptime during business hours

### Technical Metrics
- **VSAM Performance:** Target: > 90% of VSAM operations complete within performance budget
- **CICS Response Time:** Target: > 95% of online transactions complete within SLA
- **Batch Window Compliance:** Target: 100% of batch jobs complete within defined window
- **Error Rate:** Target: < 1% of transactions result in system errors (validation errors excluded)
- **Data Integrity:** Target: Zero data integrity violations (foreign key, referential integrity)

### Modernization Metrics (for testing purposes)
- **Discovery Accuracy:** Target: 100% of programs, files, and transactions identified by discovery tools
- **Migration Fidelity:** Target: 100% functional equivalence post-migration
- **Performance Comparison:** Target: Migrated system performs within 10% of mainframe baseline
- **Test Automation Coverage:** Target: > 80% of test cases automated

---

*Last updated: March 25, 2026*
