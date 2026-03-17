# System CardDemo - Overview for User Stories

**Version:** 1.0 (2026-03-17)  
**Purpose:** Single source of truth for engineers and Product Owners planning User Stories that touch the CardDemo credit-card management platform.

---

## 📊 Platform Statistics
- **Technology Stack:** COBOL + BMS maps running inside CICS, JCL-managed batch, VSAM (KSDS), optional DB2/IMS/MQ integration, simple scheduler definitions (CA7/Control-M).
- **Architecture Pattern:** Hybrid online/batch mainframe application with BMS-driven screens, transactional programs for user journeys, and nightly batch chains orchestrated through scheduler definitions.
- **Key Capabilities:** Account/card management, transaction processing, bill payments, admin CRUD, transactional reporting, authorization workflows (IMS/DB2/MQ), transaction-type master data in DB2, VSAM↔MQ extraction adapters, rich dataset utilities.
- **Supported Languages:** COBOL, assembler macros, JCL, VSAM copybooks (COBOL copybooks define data models), CA7/Control-M XML.

---

## 🏗️ High-Level Architecture

### Technology Stack
- **Backend:** COBOL programs (online and batch) compiled for CICS and batch regions; copybooks under `app/cpy` and module-specific `cpy` folders.
- **Online:** CICS transactions driven by BMS maps under `app/bms` invoking COBOL programs in `app/cbl`.
- **Batch:** JCL job library under `app/jcl` with utilities and dataset loaders; extensions include DB2/IMS utilities and MQ listeners.
- **Data Stores:** VSAM KSDS (accounts, cards, transactions) + optional DB2 tables (transaction type, fraud tracking) + IMS HIDAM hierarchy (pending authorizations) + MQ queues for asynchronous integrations.
- **Scheduler:** CA7 definitions (`app/scheduler/CardDemo.ca7`) and Control-M XML (`app/scheduler/CardDemo.controlm`) orchestrate nightly jobs.

### Architectural Patterns
- **Service Layer:** COBOL programs isolate business logic and call copybook-defined structures for data access.
- **Repository Pattern:** All data access flows go through copybooks that map VSAM records or DB2 segments; newly added DB2/IMS segments live in module-specific `cpy` directories.
- **Multi-tenancy Readiness:** Namespaced datasets (HLQ + CARDDEMO) keep environments isolated; optional modules require separate MQ/DB2/IMS resources.
- **Authentication:** CICS sign-on transaction (CC00/COSGN00C) authenticates users before showing CM00 main menu; admin functions gated via menu options.

---

## 📚 Module Catalog

<!-- MODULE_LIST_START -->
**Modules:** core-card-demo, authorization-ims-db2-mq, transaction-type-db2, vsam-mq-extractions, jcl-utilities, batch-scheduler
<!-- MODULE_LIST_END -->

### 1. Core Card Demo
**ID:** `core-card-demo`  
**Purpose:** Provide the baseline CICS and batch experiences for regular and admin users managing accounts, cards, transactions, reports, and statements.  
**Key Components:** BMS maps (`app/bms/*.bms`), COBOL programs/screen drivers (`app/cbl`), VSAM copybooks (`app/cpy/*.cpy`), dataset definitions (`app/data`), main menu transaction CC00/COSGN00C, dataset loader batch jobs (`ACCTFILE.jcl`, `CARDFILE.jcl`, `CUSTFILE.jcl`, etc.).  
**Public APIs:** CICS transactions (e.g., `CC00` sign-on, `CM00` main menu, `CAVW` account view, `CT02` transaction add, `CB00` bill payment, `CA00` admin menu, `CU00–CU03` user CRUD).  
**User Story Examples:**
- As a **cardholder**, I want to view account and card balances from `CAVW` so that I can verify spending before making a payment.  
- As an **admin**, I want to update user information via `CU02` so that role changes reflect immediately in CICS.

### 2. Authorization IMS DB2 MQ
**ID:** `authorization-ims-db2-mq`  
**Purpose:** Simulate real-world authorization flows with MQ-triggered requests, IMS HIDAM storage, DB2 fraud logging, and fraud-marking screens.  
**Key Components:** COBOL programs (`COPAUA0C`, `COPAUS0C`, `COPAUS1C`, `COPAUS2C`, `CBPAUP0C`), IMS segments (`app/app-authorization-ims-db2-mq/ims`), MQ configuration under `app/app-authorization-ims-db2-mq/mq`, DB2 scripts under `app/app-authorization-ims-db2-mq/ddl`, copybooks (`*.cpy`) for request/response, BMS maps (`COPAU00`, `COPAU01`).  
**Public APIs:** MQ queues `AWS.M2.CARDDEMO.PAUTH.REQUEST`/`.REPLY`, CICS transactions `CP00`/`CPVS`/`CPVD`, DB2 table `AUTHFRDS`, batch purge job `CBPAUP0J`.  
**User Story Examples:**
- As a **fraud analyst**, I want to mark a pending authorization as fraudulent in `CPVD` so that DB2 stores the incident and downstream alerts trigger.  
- As a **client system**, I want MQ request `AWS.M2.CARDDEMO.PAUTH.REQUEST` to return a response within 500 ms so approvals feel real-time.

### 3. Transaction Type DB2
**ID:** `transaction-type-db2`  
**Purpose:** Provide DB2-backed transaction-type metadata maintenance for admins and batch synchronization between DB2 and VSAM.  
**Key Components:** Transactions `CTTU`/`CTLI`, DB2 DDL (`app/app-transaction-type-db2/ddl`), DB2 declarations (`dcl`), COBOL programs (`app/app-transaction-type-db2/cbl`), JCL jobs `CREADB21`, `TRANEXTR`, `MNTTRDB2`, admin menu options 5/6 (enabled by this extension).  
**Public APIs:** CICS transactions `CTLI`/`CTTU`, DB2 CRUD operations on `CARDDEMO.TRANSACTION_TYPE` and `TRANSACTION_TYPE_CATEGORY` tables, batch jobs that repopulate VSAM references.  
**User Story Examples:**
- As an **admin**, I want to delete a transaction type via `CTLI` and see it removed from VSAM-derived lists so that downstream transaction processing stays consistent.  
- As a **platform engineer**, I want `TRANEXTR` to run weekly so DB2 master data is exported into VSAM-compatible datasets before nightly processing.

### 4. VSAM MQ Extractions
**ID:** `vsam-mq-extractions`  
**Purpose:** Demonstrate MQ request/response patterns that expose VSAM-stored system date and account details to asynchronous clients (CDRD/CDRA).  
**Key Components:** Programs `CODATE01`, `COACCT01`, MQ configuration under `app/app-vsam-mq`, BMS pickup via CICS transactions `CDRD` (date inquiry) and `CDRA` (account inquiry).  
**Public APIs:** MQ message formats for date (`DATE-REQUEST-MSG`, `DATE-RESPONSE-MSG`) and account (`ACCT-REQUEST-MSG`, `ACCT-RESPONSE-MSG`), the customer-facing transactions `CDRD` and `CDRA`.  
**User Story Examples:**
- As an **integration partner**, I want to submit an MQ account query and receive an account payload so that downstream analytics pipelines always see fresh customer data.  
- As an **operations engineer**, I want to replay `CDRD` to check MQ connectivity without touching VSAM files.

### 5. JCL Utilities
**ID:** `jcl-utilities`  
**Purpose:** Bundle dataset creation, data-loading, transformation, and utility jobs (FTP, TXT2PDF, dataset dumps) that support both online and extension modules.  
**Key Components:** Job library under `app/jcl` (e.g., `ACCTFILE`, `CARDFILE`, `CUSTFILE`, `READ*` utilities, `FTPJCL`, `TXT2PDF1.JCL`), supporting control libraries (`ctl`, `proc`), copybooks used by jobs, macros for dataset naming.  
**Public APIs:** Batch jobs accessible via JES, CA7, Control-M (see `jcl` directory), and helper utilities like `TXT2PDF1.JCL` for formatting statements.  
**User Story Examples:**
- As a **batch ops engineer**, I want `FTPJCL` to ship datasets nightly so partner systems can consume sample data.  
- As an **integration tester**, I want `TXT2PDF1.JCL` to generate a statement PDF to validate formatting before release.

### 6. Batch Scheduler
**ID:** `batch-scheduler`  
**Purpose:** Capture CA7 and Control-M definitions that sequence the nightly batch workload (close files, run main transaction job, wait steps, open files).  
**Key Components:** CA7 job book `app/scheduler/CardDemo.ca7`, Control-M definition `app/scheduler/CardDemo.controlm`, triggers for `CLOSEFIL`, `POSTTRAN`, `WAITSTEP`, `OPENFIL`, and grouped folders for weekly/monthly updates.  
**Public APIs:** Scheduler definitions expose run windows, dependencies, and restart behaviors needed when authorizations or transaction-type exports change.  
**User Story Examples:**
- As a **release engineer**, I want `CardDemo.ca7` to automatically trigger `POSTTRAN` after `CLOSEFIL` so nightly processing never misses a dataset closure window.  
- As a **scheduler admin**, I want Control-M folder `DAILY-TransactionBackup` to highlight downstream jobs to rerun when `TRANEXTR` fails.

---

## 🔄 Architecture Diagram
```mermaid
graph TD
    User["Regular/Admin Users"] -->|BMS Trans| CICS["CICS/COBOL Layer"]
    User -->|MQ Intents| MQClient["MQ client apps"]
    CICS --> VSAM["VSAM KSDS (accounts/cards/transactions)"]
    CICS --> DB2["DB2 tables (transaction type, fraud)"]
    CICS --> IMS["IMS HIDAM (pending auths)"]
    CICS --> MQ["MQ queues (AUTH requests, VSAM extractions)"]
    Batch[JCL Batch Jobs] --> VSAM
    Batch --> MQ
    Batch -->|Refresh| DB2
    MQClient --> MQ
    Scheduler["CA7/Control-M"] --> Batch
    AuthorizationAdd["Authorization Module"] --> IMS
    AuthorizationAdd --> DB2
    AuthorizationAdd --> MQ
    TransactionType --> DB2
    VsamMq --> MQ
    VsamMq --> VSAM
```
```

## 🔗 Module Dependencies
```mermaid
graph LR
    core-card-demo --> authorization-ims-db2-mq
    core-card-demo --> transaction-type-db2
    core-card-demo --> vsam-mq-extractions
    core-card-demo --> jcl-utilities
    jcl-utilities --> batch-scheduler
    authorization-ims-db2-mq --> MQ
    authorization-ims-db2-mq --> IMS
    authorization-ims-db2-mq --> DB2
    transaction-type-db2 --> DB2
    vsam-mq-extractions --> MQ
    batch-scheduler --> jcl-utilities
    batch-scheduler --> core-card-demo
``` 

## 🔌 Public Interfaces
- **CICS transactions:** `CC00`/`COSGN00C` for sign-on, `CM00`/`COMEN01C` for main menu, `CAVW`/`COACTVWC` for account view, `CT02`/`COTRN02C` for new transactions, `CB00`/`COBIL00C` for bill payment, `CA00`/`COADM01C` for admin menu, `CTTU`/`COTRTUPC` and `CTLI`/`COTRTLIC` for DB2 transaction-type management, `CP00`/`COPAUA0C` plus `CPVS`, `CPVD` for authorization flows, `CDRD`/`CODATE01` and `CDRA`/`COACCT01` for MQ extraction demonstrations.
- **MQ queues:** `AWS.M2.CARDDEMO.PAUTH.REQUEST` for authorization requests, `AWS.M2.CARDDEMO.PAUTH.REPLY` for responses, `CARDDEMO.REQUEST.QUEUE`/`CARDDEMO.RESPONSE.QUEUE` for VSAM extraction tutorials.  
- **DB2 tables:** `CARDDEMO.TRANSACTION_TYPE`, `CARDDEMO.TRANSACTION_TYPE_CATEGORY`, `AUTHFRDS` (fraud tracking) as defined under `app/app-authorization-ims-db2-mq/ddl` and `app/app-transaction-type-db2/ddl`.  
- **MQ message formats (request -> response example):**
```text
01 ACCT-REQUEST-MSG.
   05 REQUEST-TYPE        PIC X(4) VALUE 'ACCT'.
   05 REQUEST-ID          PIC X(8).
   05 ACCOUNT-NUMBER      PIC X(11).
01 ACCT-RESPONSE-MSG.
   05 RESPONSE-TYPE       PIC X(4) VALUE 'ACCT'.
   05 RESPONSE-ID         PIC X(8).
   05 ACCOUNT-DATA        PIC X(300).
```

## 📊 Data Models
### Account Record (VSAM `CVACT01Y.cpy`)
```cobol
01 ACCOUNT-RECORD.
    05 ACCT-ID                           PIC 9(11).
    05 ACCT-ACTIVE-STATUS                PIC X(01).
    05 ACCT-CURR-BAL                     PIC S9(10)V99.
    05 ACCT-CREDIT-LIMIT                 PIC S9(10)V99.
    05 ACCT-CASH-CREDIT-LIMIT            PIC S9(10)V99.
    05 ACCT-OPEN-DATE                    PIC X(10).
    05 ACCT-EXPIRAION-DATE               PIC X(10).
    05 ACCT-REISSUE-DATE                 PIC X(10).
    05 ACCT-CURR-CYC-CREDIT              PIC S9(10)V99.
    05 ACCT-CURR-CYC-DEBIT               PIC S9(10)V99.
    05 ACCT-ADDR-ZIP                     PIC X(10).
```
*Located in `app/cpy/CVACT01Y.cpy`; `ACCT-ACTIVE-STATUS` flags whether accounts appear in `CAVW`.*

### Card Record (VSAM `CVACT02Y.cpy`)
```cobol
01 CARD-RECORD.
    05 CARD-NUM                          PIC X(16).
    05 CARD-ACCT-ID                      PIC 9(11).
    05 CARD-CVV-CD                       PIC 9(03).
    05 CARD-EMBOSSED-NAME                PIC X(50).
    05 CARD-EXPIRAION-DATE               PIC X(10).
    05 CARD-ACTIVE-STATUS                PIC X(01).
```
*Used by `CCLI`, `CCDL`, `CCUP` transactions; `CARD-ACTIVE-STATUS` drives dropdown states.*

### Daily Transaction Record (VSAM `CVTRA06Y.cpy`)
```cobol
01 DALYTRAN-RECORD.
    05 DALYTRAN-ID                             PIC X(16).
    05 DALYTRAN-TYPE-CD                        PIC X(02).
    05 DALYTRAN-CAT-CD                         PIC 9(04).
    05 DALYTRAN-SOURCE                         PIC X(10).
    05 DALYTRAN-DESC                           PIC X(100).
    05 DALYTRAN-AMT                            PIC S9(09)V99.
    05 DALYTRAN-MERCHANT-ID                    PIC 9(09).
    05 DALYTRAN-MERCHANT-NAME                  PIC X(50).
    05 DALYTRAN-ORIG-TS                        PIC X(26).
```
*Drives `CT00` list views and `CT02` transaction creation.*

### Pending Authorization Summary (IMS `CIPAUSMY.cpy` segment)
```cobol
05  PA-ACCT-ID                   PIC S9(11) COMP-3.
05  PA-AUTH-STATUS               PIC X(01).
05  PA-APPROVED-AUTH-CNT         PIC S9(04) COMP.
05  PA-DECLINED-AUTH-AMT         PIC S9(09)V99 COMP-3.
```
*Data stored in IMS HIDAM (DBPAUTP0/DBPAUTX0) and surfaced via `CPVS`/`CPVD`.*

### DB2 Fraud Table Layout (`AUTHFRDS`)
```sql
CARD_NUM CHAR(16) NOT NULL,
TRANSACTION_ID CHAR(15),
AUTH_RESP_CODE CHAR(2),
AUTH_FRAUD CHAR(1),
PRIMARY KEY(CARD_NUM, AUTH_TS)
```
*See `app/app-authorization-ims-db2-mq/ddl` for the full create script.*

### DB2 Transaction Type Tables
- `CARDDEMO.TRANSACTION_TYPE`: `TR_TYPE` (PK), `TR_DESCRIPTION`.  
- `CARDDEMO.TRANSACTION_TYPE_CATEGORY`: `TRC_TYPE_CODE` (FK), `TRC_CAT_DATA`, `TRC_TYPE_CATEGORY`.  
*CRUD happens inside `CTTU`/`CTLI`; `TRANEXTR` exports to CSV-like VSAM files.*

## 📋 Business Rules by Module
### Core Card Demo
- Accounts must be marked **active** before bills or statements appear.  
- Transactions created via `CT02` feed `DALYTRAN` datasets and appear in `TRANREPT`/`CBIL00` outputs.  
- Admin menu options `CU00–CU03` require `CA00` privileges and ensure `USER-SEC` dataset updates.

### Authorization IMS DB2 MQ
- Authorization requests must be deduplicated by `AUTH-ID-CODE` before writing to IMS/DB2.  
- Fraud-marked records (`AUTH_FRAUD = 'Y'`) stay in DB2 for analytics, while CMD-level updates refresh IMS segments via `COPAUS2C`.  
- Expired authorizations are purged daily by `CBPAUP0J` to keep IMS HIDAM compact.

### Transaction Type DB2
- Transaction type & category rows are the source of truth; deletes have DB2 referential constraints to prevent orphaned transactions.  
- Weekly `TRANEXTR` must export DB2 data before VSAM-copy jobs load they become visible to CICS lists.  
- Admin menu options 5/6 remain disabled until this module is installed.

### VSAM MQ Extractions
- MQ requests must set correlation IDs so responses land in the right CICS task (CICS-MQ routines enforce this).  
- Date/account extractions are read-only and always reference VSAM copybooks (`app/cpy/CSMSG*.cpy`).  

### JCL Utilities
- Dataset loaders such as `ACCTFILE`/`CARDFILE` must run before `OPENFIL` enables CICS.  
- Utility jobs (`FTPJCL`, `TXT2PDF1.JCL`) operate in batch windows and log to JES; they are not interactive.

### Batch Scheduler
- CA7 job chains (`CardDemo.ca7`) require `CLOSEFIL` to finish before `POSTTRAN`, with `WAITSTEP` gating final `OPENFIL`.  
- Control-M folders replicate the same dependencies; reruns must honor `MAXRERUN`/`MAXWAIT` values documented in `CardDemo.controlm`.

## 🌐 Internationalization and Translation
- There is no external i18n file tree; every label lives inside the BMS definitions under `app/bms/*.bms`.  
- Labels follow the transactional names (e.g., `COACTUP` for account updates); translations or new languages require editing BMS maps.  
- Messages in COBOL use copybooks (`app/cpy/CSMSG01Y.cpy`, `CSMSG02Y.cpy`) for reusable text constants.

## 📋 Form and Listing Patterns
- **Forms:** Each feature ships a dedicated BMS map (e.g., `COACTUP.bms`, `COCRDUP.bms`, `COTRN02.bms`), meaning there are no shared “base forms”; copybooks define the shared fields. Validation is implemented inside the corresponding COBOL program (e.g., `COACTUPC` checks `ACCT-ACTIVE-STATUS`).  
- **Modals vs. pages:** Mainframe screens are full-page BMS maps with PF key navigation (PF3 to exit, PF7/PF8 for pagination).  
- **Validation:** Custom COBOL logic uses `PIC` clauses plus manual error fields tied to BMS response areas (`app/cpy/CSMSG*.cpy`).  
- **Notifications:** Field-level messages populate BMS response lines, no toast/snackbar system.  
- **Listings:** Transaction lists (`COTRN00`/`COTRN01`) display cards in BMS table rows with inline actions (PF keys for select/edit). Pagination relies on PF7/PF8, while actions trigger child transactions like `CT02` for edits.

## 🎭 Actors & Journeys
- **Regular Users:** Authenticate via `CC00`, browse transactions (`CT00`), pay bills (`CB00`), view statements (`CREASTMT`).  
- **Admin Users:** Use `CA00` to reach `CU00–CU03` for user CRUD, optional `CTLI/CTTU` for transaction-type management, and `CPVS`/`CPVD` when authorization extension is active.  
- **Batch Operator:** Runs nightly jobs (`CLOSEFIL`, `POSTTRAN`, `WAITSTEP`, `OPENFIL`) and triggers dataset loaders from `app/jcl`.  
- **Integration Partner:** Sends MQ messages (authorization or account) and consumes responses via configured MQ queues.  
- **DBA/IMS Engineer:** Loads DB2 tables (`CREADB21`, `EXPORT` jobs) and provisions IMS HIDAM structures before enabling authorization features.

## 🎯 User Story Templates
- **Core features:** “As a [regular user/admin], I want [CICS operation] so that [business value].”  
- **Authorization module:** “As a fraud analyst, I want [MQ-driven approval, IMS persist, DB2 log] so that [risk is managed].”  
- **DB2 transaction type:** “As an admin, I want [CRUD via CTLI/CTTU] so that [data congruence across VSAM/DB2].”  
- **MQ extraction:** “As an integration partner, I want [request/response via MQ queue] so that [data sync occurs without manual intervention].”  
- **Batch utilities:** “As a batch ops engineer, I want [JCL job] so that [datasets are refreshed before online work starts].”

## ⚡ Performance Budgets
- **CICS interactive latency:** P95 ≤ 1.8 s (typical PF-key path), P99 ≤ 3 s when extensions hit DB2/IMS.  
- **MQ response:** Authorization/MQ queries should return in < 500 ms; VSAM extractions can take up to 1 s due to cross-file reads.  
- **Batch jobs:** Individual jobs (`POSTTRAN`, `INTRDR`, `CREASTMT`) fit within nightly window (estimated 45–60 min total); `CLOSEFIL`/`OPENFIL` guard dataset locks.  
- **DB2/IMS operations:** Embedded SQL commits and IMS DML must complete within typical CICS 2-second expectations to avoid transaction timeouts.

## 🚨 Readiness Considerations
- **RISK:** Optional DB2/IMS/MQ components require infrastructure setup (tables, PSBs, queues).  
  **Mitigation:** Follow README installation steps before deploying `authorization-ims-db2-mq` or `transaction-type-db2`; mark dependencies in backlog.  
- **RISK:** BMS maps are tightly coupled to COBOL programs; screen changes cascade easily.  
  **Mitigation:** Update both `.bms` and corresponding `.cbl` files, rerun BMS translator, and redeploy via CICS resource definitions.  
- **Tech debt:** Dataset metadata and job names are hard-coded (e.g., `AWS.M2.CARDDEMO.*`); migrating requires careful HLQ refactor.  
  **Resolution:** Document HLQ replacement pattern and automate dataset parameterization in future stories.  
- **Sequencing for US:** Install `core-card-demo` before enabling optional modules; DB2 must exist before running `CREADB21`/`CTLI`; MQ endpoints must be defined before `CP00` can trigger authorizations.

## 📈 Success Metrics
### Adoption
- **Target:** 100% of required CICS transactions scripted in regression tests/checklists.  
- **Engagement:** Daily usage of `CT00`, `CB00`, `CM00` tracked by MQ logs or CICS statistics; zero-day backlog for admin options.  
- **Retention:** Batch chain completes nightly without manual intervention for ≥ 4 weeks.

### Business Impact
- **Metric 1:** Fraud module flags and DB2 records reduce manual reviews by 30% (tracked via `AUTHFRDS`).  
- **Metric 2:** Transaction-type data refreshes maintain 99.9% parity between DB2 and VSAM outputs (monitored via `TRANEXTR` exports).

*Last updated: 2026-03-17*
