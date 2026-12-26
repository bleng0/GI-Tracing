RV COLLEGE OF ENGINEERING®, BENGALURU-560059  
(Autonomous Institution Affiliated to VTU, Belagavi)  
DEPARTMENT OF COMPUTER SCIENCE AND ENGINEERING

#! GI-CRAFT-TRACING: MULTI-JURISDICTIONAL TRACEABILITY FOR SOUTH ASIAN GI CRAFTS

Mini - Project Report

Submitted by

Aradhya Kothari 1RV24CS049  
Ayan Karma Pradhan 1RV24CS058

in partial fulfillment for the requirement of 5th Semester

DATABASE MANAGEMENT SYSTEMS (CD252IA)

Under the Guidance of

Department of Computer Science and Engineering  
R.V. College of Engineering

Academic Year 2026 - 2027

---

RV COLLEGE OF ENGINEERING®, BENGALURU 560059  
(Autonomous Institution Affiliated to VTU, Belagavi)  
DEPARTMENT OF COMPUTER SCIENCE AND ENGINEERING

# CERTIFICATE

Signature of Faculty In-charge  
Dept. of CSE, RVCE

Head of the Department  
Dept. of CSE, RVCE

External Examination

Name of Examiners  
1  
2  
Signature with date

Certified that the project work titled ‘GI-Craft-Tracing: Multi-Jurisdictional Traceability for South Asian GI Crafts’ is carried out by Aradhya Kothari (1RV24CS049) and Ayan Karma Pradhan (1RV24CS058), who are bonafide students of R. V. College of Engineering, Bengaluru, in partial fulfillment of the curriculum requirement of 5th Semester Database Management Systems (CD252IA) Laboratory Mini Project during the academic year 2026 - 2027. It is certified that all corrections/suggestions indicated for the internal Assessment have been incorporated in the report. The report has been approved as it satisfies the academic requirements in all respect laboratory mini-project work prescribed by the institution.

---

# Acknowledgement

Any achievement, be it scholastic or otherwise, does not depend solely on individual effort but also on the guidance, encouragement and cooperation of teachers, elders and friends. We take this opportunity to thank everyone who helped us in carrying out this project work.

i

We express our sincere gratitude to our guide, Department of CSE, RVCE, Bengaluru, for guidance, encouragement and assistance throughout this project. We thank the Head of the Department of Computer Science and Engineering, RVCE, for valuable suggestions and advice. We thank the Principal, RVCE, Bengaluru, for the support extended towards completing our project work.

We thank our parents and all the faculty members of the Department of Computer Science and Engineering for their constant support. Finally, we thank our peers and friends for their suggestions to improve our project.

---

# Abstract

This project presents GI-Craft-Tracing, a database-driven web application that connects artisans, cooperatives, batches, compliance certificates, shipments and verifiers. The prototype focuses on two example GI crafts, Himalayan hemp products and Peshawari chappals, moving across Nepal, India and Pakistan. In such trade, a buyer or border officer may not be able to tell a genuine GI product from a substituted one, and a paper certificate can be copied or altered. The platform brings batch records, signed document twins, jurisdiction rules and ledger records into one system.

The system uses two databases. SQLite holds structured data in seven relations with primary keys, foreign keys and composite keys for cooperatives, artisans, batches, batch materials, orders, tariffs and jurisdiction rules. MongoDB Atlas holds certificates, registered PDF twins, ledger blocks, ledger heads, pending signatures and audit records. The two tiers are linked by the batch identifier. The application is written in Python using Flask, and the dashboard runs in a Docker container.

A role-based dashboard supports Admin, Employee and Delivery users. The Verify page accepts an issued PDF or pasted QR text and returns VALID, TAMPERED or UNKNOWN by comparing the file with its registered SHA-256 hash, signature and ledger record. The dashboard is protected by CSRF tokens, scrypt password hashes, account lockout, role checks, read-only query controls and security headers. An Atlas connectivity check verifies network access before the dashboard is used.

A decision-tree experiment for review priority is described as an innovative extension. The experiment uses synthetic rows derived from the demo fields, with a SQL rule score as the fallback. Since the data is synthetic, the reported scores are illustrative and do not establish real-world accuracy. The current prototype does not ship a trained model. Scheduled re-scoring and backup jobs are also proposed as future automation, not implemented in this course build.

ii

---

# Table of Contents

Page  
No.

Acknowledgement i  
Abstract ii  
Table of Contents iii  
List of Figures iv  
1. Introduction 1  
1.1 Objective 2  
1.2 Scope 2  
2. Software Requirement Specification 3  
2.1 Software Requirements 3  
2.2 Hardware Requirements 3  
2.3 Functional Requirements 3  
2.4 Non-functional Requirements 5  
3. Entity Relationship Diagram 6  
3.1 Entities 7  
3.2 Relationships 7  
4. Data Flow Diagram 10  
4.1 DFD Level 0 10  
4.2 DFD Level 1 11  
4.3 DFD Level 2 12  
5. Relational Schema and Normalization 14  
5.1 Relational Schema 14  
5.2 Normalization 16  
5.3 Database Objects and Sample Queries 20  
6. NoSQL Database 22  
6.1 Data Description 22  
6.2 Validation and Indexes 23  
6.3 Sample Queries 23  
7. Conclusion 24  
8. References 25  
9. Appendix: Snapshots 26

iii

---

# List of Figures

Figure No. Figure Name Page No.

1 System architecture of the platform 1  
2 Overall ER diagram (entities and relationships) 6  
3 ER diagram: cooperatives, artisans and batches 8  
4 ER diagram: orders, tariffs and jurisdiction rules 9  
5 ER diagram: certificates, documents and ledger 9  
6 DFD Level 0 (context diagram) 10  
7 DFD Level 1: processes 1.0 to 4.0 11  
8 DFD Level 2: process 3.0 Verify Document 12  
9 Relational schema diagram 15  
10 Normal form analysis of the draft batch record 17  
11 Decomposition of relations that violate a normal form 18  
12 Functional dependencies, verdicts and final relations 19  
13 MongoDB collections linked to the Batch table 22  
14 Login page 26  
15 Admin overview 26  
16 Batches and certificates page 26  
17 Verify result: VALID 27  
18 Verify result: TAMPERED or UNKNOWN 27  
19 Query console 27  
20 Query Workbench: SQL mode 28  
21 Query Workbench: NoSQL mode 28  
22 Ledger page with chain status 28  
23 Audit log 29  
24 Users page 29  
25 Documents download 29  
26 Atlas NO DATA banner 29  
27 Atlas connectivity check 29

iv

---

# CHAPTER 1

## Introduction

This chapter introduces the problem addressed by the project, the database system developed, the innovative components used, and the objectives and scope of the work.

High-value traditional crafts such as Himalayan hemp products and Peshawari chappals carry Geographical Indication (GI) claims. During cross-border trade, a buyer may not be able to tell a genuine GI product from a substituted one, and a paper certificate may be copied or changed. When records are kept in separate files, an artisan, a batch, a laboratory certificate and a shipment cannot be connected reliably.

The GI-Craft-Tracing platform addresses these problems with a single web application used by three roles. An Admin can view every page and run read-only queries. An Employee can view overview, batches, shipments, documents and verification. A Delivery user can view shipments and verify documents. The overall architecture is shown in Figure 1.

Figure 1: System architecture of the platform

```mermaid
flowchart LR
    U[Admin / Employee / Delivery User] -->|Login and requests| W[Flask Dashboard]
    W -->|SQL reads| S[(SQLite gi_trace.db)]
    W -->|Documents and ledger| A[(MongoDB Atlas)]
    W -->|PDF and QR verification| V[Verify Engine]
    V --> A
    V --> F[(Certificate PDFs / QR)]
    P[Pipeline Commands] --> S
    P --> A
```

The database system follows polyglot persistence, which means using more than one type of database according to the nature of the data. Facts that must be exact, such as cooperatives, artisans, batches, materials, orders, tariffs and jurisdiction rules, are stored in SQLite, where keys and constraints protect them. Information whose shape varies, such as laboratory assays, certificate signatures, PDF twins and ledger blocks, is stored in MongoDB Atlas. Every document carries the batch identifier of the corresponding relational record.

The first innovative component is document verification. A PDF issued by the system is registered with a SHA-256 hash, an Ed25519 signature and a ledger block. The Verify page compares an uploaded file or pasted QR text with those stored facts and returns VALID, TAMPERED or UNKNOWN. The second innovative component is a proposed machine-learning review-priority score, with a SQL rule score as fallback. The third component is automation through pipeline commands that seed the world, check Atlas, refresh snapshots, verify PDFs and create role-based accounts.

The project is related to the Sustainable Development Goals of Decent Work and Economic Growth (SDG 8), Industry, Innovation and Infrastructure (SDG 9) and Responsible Consumption and Production (SDG 12).

## 1.1 Objective

The objectives of the project are:

• To design a normalized relational database for cooperatives, artisans, batches, materials, orders, tariffs and jurisdiction rules.

• To store variable certificate and document information in MongoDB Atlas and link it with relational records through batch_id.

• To verify issued PDFs and QR text using hashes, signatures and ledger records.

• To protect the dashboard with authentication, role-based access, CSRF tokens, scrypt hashes and read-only query controls.

• To enforce integrity through primary keys, foreign keys, composite keys and application validation.

• To demonstrate Data Flow Diagrams at Levels 0, 1 and 2 and normalization up to BCNF.

• To describe an illustrative ML-based priority score and a rule-based fallback as future automation.

## 1.2 Scope

The scope covers user login, role-based dashboards, batch and shipment views, certificate and document registration, PDF/QR verification, admin query consoles, ledger viewing, audit logging and user management. The system is a course project demonstrated on a local machine with a synthetic world of NP, IN and PK records. Live maps, SMS integration, real regulator key custody, a production blockchain and a trained ML model are outside the present scope and can be taken up as future work.

---

# CHAPTER 2

## Software Requirement Specification

A software requirement specification describes what a system must do and the conditions under which it must operate. This chapter lists the software, hardware, functional and non-functional requirements of the platform.

### 2.1 Software Requirements

Table 1: Software requirements

| Component | Software |
|---|---|
| Operating system | Windows 10/11, macOS or Linux with Docker support |
| Containers | Docker Desktop with Docker Compose |
| Relational database | SQLite 3 through Python sqlite3 |
| Document database | MongoDB Atlas, with mongomock for offline tools |
| Language and framework | Python 3.12, Flask 3.x |
| Libraries | PyMongo, python-dotenv, ReportLab, pypdf, qrcode, cryptography |
| Front end | HTML (Jinja2), CSS, JavaScript, result tables |
| Testing and quality | pytest |
| Tools | Git, MongoDB Atlas dashboard, Docker CLI |
| Client | A modern web browser with JavaScript |

### 2.2 Hardware Requirements

The following configuration is recommended for running the dashboard and container on one computer.

Table 2: Hardware requirements

| Component | Recommended |
|---|---|
| Processor | 64-bit dual core or better |
| Memory | 4 GB RAM or more |
| Storage | 2 GB free disk space for the image, data and outputs |
| Network | Internet access for MongoDB Atlas |
| Client device | Desktop or laptop browser |

### 2.3 Functional Requirements

#### 2.3.1 User Management and Authentication

• Users log in with a username and password. An email address is accepted as a username.

• Roles are admin, employee and delivery, and the account record supplies the role.

• Passwords are stored only as scrypt hashes with random salt.

• Five failed attempts lock the account for five minutes. Success resets the counter.

• Account creation and login attempts are written to an audit log without storing passwords.

#### 2.3.2 Traceability Data Management

• Cooperatives, artisans, batches, batch materials and orders are stored in SQLite.

• A batch links a cooperative, an artisan, a product, an HS code and weight.

• Batch materials and orders are stored one row per fact to avoid repeating groups.

• Tariff schedule and jurisdiction rules are reference tables for origin, destination and THC limits.

#### 2.3.3 Certificate and Document Management

• Signed compliance certificates are stored as documents in MongoDB Atlas.

• Generated PDFs are registered with a document twin containing the SHA-256 hash, issuer, type and ledger block.

• QR text is generated from the registered document details.

• Ledger blocks record events such as MINT, LOCK, TRANSFERRED, UNLOCK, ATTESTATION and DOCUMENT.

#### 2.3.4 Verification and Download Control

• The Verify page accepts an uploaded PDF or pasted QR text.

• Verification returns VALID, TAMPERED or UNKNOWN with supporting reasons.

• Downloads check the role, the registered file name and the stored hash before sending a PDF.

• Priced documents, such as customs waybills, are restricted to the admin role.

#### 2.3.5 Administration and Reporting

• The Admin views overview counts, batches, shipments, documents, ledger, audit and users.

• The Query Console performs read-only find queries on certificates and documents.

• The Query Workbench performs read-only SQL SELECT/WITH and NoSQL find/aggregate queries.

• Query text, limits, operators and time are constrained before and during execution.

#### 2.3.6 Pipeline and Maintenance Commands

• run_all reseeds the Atlas world and regenerates tracked data and output files.

• check_atlas verifies read, write and IP allowlist setup.

• snapshot copies Atlas data into the local data folder for offline use.

• docgen.verify checks generated PDFs and reports VALID, TAMPERED or UNKNOWN.

• demo gives a short walkthrough of the four traceability mechanisms.

• web.create_user creates dashboard accounts with hidden password entry.

### 2.4 Non-functional Requirements

Table 3: Non-functional requirements

| Attribute | Requirement |
|---|---|
| Security | CSRF tokens, scrypt hashes, role checks, security headers and least-privilege Atlas users |
| Validation | Form rules, server checks, database constraints and query screening |
| Reliability | Atlas errors are shown as a NO DATA banner; no silent fallback in dashboard Atlas mode |
| Performance | Query caps of 200 rows, 10-second time limits and indexes on Atlas collections |
| Usability | Plain-language pages, clear verification results and role-based menus |
| Auditability | Audit log of account events and hash-linked ledger blocks |
| Portability | The same Docker container runs on Windows, macOS and Linux |
| Maintainability | Modular code, separate storage modules and scripted setup commands |

---

# CHAPTER 3

## Entity Relationship Diagram

An Entity Relationship (ER) diagram is a conceptual model of a database. It shows entities as rectangles, attributes as ovals, relationships as diamonds, and the cardinality of each relationship. Key attributes are underlined. It helps in identifying data requirements and reducing redundancy before tables are created.

Figure 2 gives the overall ER diagram of the platform. Batch is central: a batch belongs to a cooperative, is assigned to an artisan, contains materials, has orders and is linked to certificates and documents in the document tier.

Figure 2: Overall ER diagram (entities and relationships)

```mermaid
erDiagram
    COOPERATIVES ||--o{ ARTISANS : has
    COOPERATIVES ||--o{ BATCHES : produces
    ARTISANS ||--o{ BATCHES : assigned_to
    BATCHES ||--o{ BATCH_MATERIALS : contains
    BATCHES ||--o{ ORDERS : has
    BATCHES ||--o{ CERTIFICATES : has
    BATCHES ||--o{ DOCUMENTS : registered_as
```

### 3.1 Entities

Table 4: Entities of the system

| Entity | Purpose |
|---|---|
| Cooperative | Producer group with jurisdiction and GI registry code |
| Artisan | Person linked to a cooperative |
| Batch | Product batch with HS code, weight and creation date |
| Batch_Material | One material used in one batch |
| Order | Buyer order for a batch |
| Tariff_Schedule | Rate for an HS code and route |
| Jurisdiction_Rule | THC limit for a jurisdiction |
| Certificate | Signed compliance certificate in Atlas |
| Document | Registered PDF twin in Atlas |
| Ledger_Block | Hash-linked event record in Atlas |

### 3.2 Relationships

Table 5: Relationships and cardinality

| Relationship | Type | Meaning |
|---|---|---|
| Cooperative has Artisan | 1 : N | An artisan belongs to one cooperative |
| Cooperative produces Batch | 1 : N | A batch belongs to one cooperative |
| Artisan assigned to Batch | 1 : N | An artisan may be linked to many batches |
| Batch contains Batch_Material | 1 : N | One row per material |
| Batch has Order | 1 : N | A batch may have many buyer orders |
| Batch has Certificate | 1 : N | A batch may have many signed certificates |
| Batch registered as Document | 1 : N | A batch may have many registered PDFs |
| Tariff applies to Order | 1 : N | HS code, origin and destination determine rate |
| Jurisdiction governs Batch | 1 : N | Jurisdiction supplies the THC limit |

Figure 3: ER diagram: cooperatives, artisans and batches

```mermaid
erDiagram
    COOPERATIVES ||--o{ ARTISANS : has
    COOPERATIVES ||--o{ BATCHES : produces
    ARTISANS ||--o{ BATCHES : assigned_to
```

Figure 4: ER diagram: orders, tariffs and jurisdiction rules

```mermaid
erDiagram
    BATCHES ||--o{ ORDERS : has
    BATCHES ||--o{ BATCH_MATERIALS : contains
    TARIFF_SCHEDULE ||--o{ ORDERS : applies_to
    JURISDICTION_RULES ||--o{ BATCHES : governs
```

Figure 5: ER diagram: certificates, documents and ledger

```mermaid
erDiagram
    BATCHES ||--o{ CERTIFICATES : has
    BATCHES ||--o{ DOCUMENTS : registered_as
    CERTIFICATES ||--o{ LEDGER_BLOCKS : anchored_in
    DOCUMENTS ||--o{ LEDGER_BLOCKS : anchored_in
```

---

# CHAPTER 4

## Data Flow Diagram

A Data Flow Diagram (DFD) shows how data moves between external entities, processes and data stores. A rounded rectangle represents an external entity, a circle a process, a pair of parallel lines a data store, and a labelled arrow a data flow.

The external entity of this project is the User, who may be an Admin, Employee or Delivery user. Data stores D1 to D3 are the User DB, MongoDB Atlas and the file store for generated PDFs and reports. The diagrams are decomposed level by level, and the data entering and leaving a process is preserved in its detailed diagram.

### 4.1 DFD Level 0

The context diagram in Figure 6 represents the whole platform as a single process. The user sends login details, page requests, PDF/QR input and admin queries. The system returns dashboards, verification results, downloads and query outputs. MongoDB Atlas stores certificates, documents and ledger data.

Figure 6: DFD Level 0 (context diagram)

```mermaid
flowchart LR
    User[User] -->|Login / Request| System((GI-Craft-Tracing System))
    System -->|Data / Result| User
    System -->|Read / Write| DB[(MongoDB Atlas)]
    DB -->|Stored Data| System
```

### 4.2 DFD Level 1

Level 1 divides the platform into four processes, shown in Figure 7: Login (1.0), View Data (2.0), Verify Document (3.0) and Admin Query (4.0). They read and write the data stores D1 to D3.

Figure 7: DFD Level 1: processes 1.0 to 4.0

```mermaid
flowchart LR
    User[User]
    P1((1.0 Login))
    P2((2.0 View Data))
    P3((3.0 Verify Document))
    P4((4.0 Admin Query))
    D1[(D1 User DB)]
    D2[(D2 MongoDB Atlas)]
    D3[(D3 Files / Reports)]
    User -->|Login details| P1
    P1 -->|Check user| D1
    D1 -->|User info| P1
    P1 -->|Login status| User
    User -->|View request| P2
    P2 -->|Get data| D2
    D2 -->|Batch / Shipment data| P2
    P2 -->|Dashboard data| User
    User -->|PDF / QR| P3
    P3 -->|Get record| D2
    D2 -->|Document record| P3
    P3 -->|Read file| D3
    D3 -->|PDF file| P3
    P3 -->|Verify result| User
    User -->|Admin request| P4
    P4 -->|Query data| D2
    D2 -->|Query result| P4
    P4 -->|Read file| D3
    D3 -->|Report / file| P4
    P4 -->|Admin result| User
```

### 4.3 DFD Level 2

Level 2 expands process 3.0, Verify Document. The user submits a PDF or QR text. The system captures the input (3.1), checks the stored record (3.2) and shows the result (3.3). The stored record comes from MongoDB Atlas and the file bytes come from the file store.

Figure 8: DFD Level 2: process 3.0 Verify Document

```mermaid
flowchart LR
    User[User]
    P31((3.1 Upload PDF / QR))
    P32((3.2 Check Document))
    P33((3.3 Show Result))
    D2[(D2 MongoDB Atlas)]
    D3[(D3 Files / Reports)]
    User -->|PDF / QR input| P31
    P31 -->|Document details| P32
    P32 -->|Get record| D2
    D2 -->|Stored record| P32
    P32 -->|Read PDF| D3
    D3 -->|File data| P32
    P32 -->|Verify status| P33
    P33 -->|VALID / TAMPERED / UNKNOWN| User
```

---

# CHAPTER 5

## Relational Schema and Normalization

A relational schema defines the tables of a database, their attributes and the keys that connect them. Normalization organizes the tables to reduce redundancy and to avoid insertion, update and deletion anomalies. This chapter presents the schema, its normalization and the main database objects.

### 5.1 Relational Schema

The ER model is mapped to seven relations. Each entity becomes a table, and the many material fact becomes the composite table Batch_Material. Figure 9 shows the schema diagram, with primary keys underlined by the key labels and foreign keys marked.

Figure 9: Relational schema diagram

```mermaid
erDiagram
    COOPERATIVES ||--o{ ARTISANS : has
    COOPERATIVES ||--o{ BATCHES : produces
    ARTISANS ||--o{ BATCHES : linked_to
    BATCHES ||--o{ BATCH_MATERIALS : has
    BATCHES ||--o{ ORDERS : has
    TARIFF_SCHEDULE ||--o{ ORDERS : applies_to
    JURISDICTION_RULES ||--o{ BATCHES : governs
```

Table 6: Keys and constraints

| Relation | Candidate keys | Important constraints |
|---|---|---|
| Cooperatives | coop_id; gi_registry_code | GI code unique |
| Artisans | artisan_id | coop_id foreign key |
| Batches | batch_id | coop_id and artisan_id foreign keys |
| Batch_Materials | {batch_id, material} | Composite primary key |
| Orders | order_id | batch_id foreign key; quantity positive |
| Tariff_Schedule | {hs_code, origin, dest} | Composite primary key |
| Jurisdiction_Rules | jurisdiction | THC limit from 0 to 100 |

### 5.2 Normalization

The following example, used only for illustration, shows how a combined batch record is decomposed.

Table 7: Decomposition of the illustrative record

| Stage | Relations |
|---|---|
| Unnormalized | BATCH_RECORD(batch_id, coop_id, coop_name, jurisdiction, gi_code, artisan_id, artisan_name, product, hs_code, weight_kg, materials, order_id, buyer, dest_jurisdiction, quantity, rate_pct, max_thc_pct) |
| After 1NF | BATCH, BATCH_MATERIAL, ORDER, COOPERATIVE, ARTISAN, RULE |
| After 2NF | BATCH(batch_id, coop_id, artisan_id, product, hs_code, weight_kg), BATCH_MATERIAL(batch_id, material), ORDER(order_id, batch_id, buyer, dest_jurisdiction, quantity) |
| After 3NF | BATCH, BATCH_MATERIAL, ORDER, COOPERATIVE, ARTISAN, TARIFF_SCHEDULE, JURISDICTION_RULES |
| After BCNF | Same seven relations; every determinant is a candidate key |

#### 5.2.1 First Normal Form

A relation is in 1NF when every attribute holds a single atomic value. In the example, the repeating material and order groups are removed so that each row holds one material and one order. In the final schema a batch with several materials has several rows in Batch_Materials, and no column holds a list.

#### 5.2.2 Second Normal Form

A relation is in 2NF when it is in 1NF and no non-prime attribute depends on part of a candidate key. In Batch_Materials, the key is the pair (batch_id, material), and the row has no separate non-key attribute. In Tariff_Schedule, rate_pct depends on the whole key (hs_code, origin, dest), not on one part of it.

#### 5.2.3 Third Normal Form

A relation is in 3NF when every non-trivial dependency X -> A has X as a superkey or A as a prime attribute. The transitive dependency artisan_id -> coop_id -> coop_name is removed by keeping cooperative details in Cooperatives and artisan details in Artisans. Tariff rates are kept in Tariff_Schedule, and jurisdiction rules are kept in Jurisdiction_Rules.

#### 5.2.4 Boyce-Codd Normal Form

A relation is in BCNF when every determinant of a non-trivial dependency is a superkey. Table 8 lists the dependencies. Every determinant is a candidate key, so all relations are in BCNF under the stated business rules.

Figure 10: Normal form analysis of the draft batch record

| Draft relation | Highest form | Issue | Action |
|---|---|---|---|
| BATCH_RECORD | UNF | Repeating materials and orders | Split into 1NF tables |
| BATCH | 3NF | coop_id determines coop facts | Keep coop facts in Cooperatives |
| BATCH_MATERIAL | BCNF | Composite key | None |
| TARIFF_SCHEDULE | BCNF | Rate depends on full key | None |

Figure 11: Decomposition of relations that violate a normal form

| Violating draft | Rule violated | Decomposed into |
|---|---|---|
| BATCH_RECORD | 1NF: repeating groups | BATCH, BATCH_MATERIAL, ORDER |
| BATCH with coop_name | 3NF: transitive dependency | BATCH, COOPERATIVE |
| ORDER with rate_pct | 3NF: non-key dependency | ORDER, TARIFF_SCHEDULE |

Figure 12: Functional dependencies, verdicts and final relations

Table 8: Functional dependencies and normal forms

| Relation | Functional dependencies | Form |
|---|---|---|
| Cooperatives | coop_id -> name, jurisdiction, gi_registry_code | BCNF |
| Artisans | artisan_id -> name, coop_id, joined_on | BCNF |
| Batches | batch_id -> coop_id, artisan_id, product, hs_code, weight_kg, created_on | BCNF |
| Batch_Materials | (batch_id, material) -> batch_material record | BCNF |
| Orders | order_id -> batch_id, buyer, dest_jurisdiction, quantity, unit_price, currency | BCNF |
| Tariff_Schedule | (hs_code, origin, dest) -> rate_pct | BCNF |
| Jurisdiction_Rules | jurisdiction -> max_thc_pct | BCNF |

### 5.3 Database Objects and Sample Queries

Business rules are implemented through keys, constraints and application validation. The dashboard also uses a materialised compliance view.

Table 9: Database objects and application-side equivalents

| Object | Names and purpose |
|---|---|
| Views | compliance_view materialises batch compliance for the dashboard |
| Functions | Python helpers in seed, crypto, ledger and verification modules |
| Procedures | Pipeline commands run_all, snapshot, check_atlas and demo |
| Triggers | None in SQLite; lifecycle rules are enforced in Python and Atlas roles |
| Constraints | Primary keys, foreign keys, composite keys and CHECK rules |
| Audit | Append-only audit log in accounts/users.db and ledger blocks in Atlas |

A grouped query lists batch counts by cooperative jurisdiction.

SELECT c.jurisdiction, COUNT(*) AS batches
FROM batches b JOIN cooperatives c ON c.coop_id = b.coop_id
GROUP BY c.jurisdiction ORDER BY batches DESC;

A correlated NOT EXISTS query finds cooperatives without a batch.

SELECT coop_id, name FROM cooperatives c
WHERE NOT EXISTS (SELECT 1 FROM batches b WHERE b.coop_id = c.coop_id);

---

# CHAPTER 6

## NoSQL Database

NoSQL databases store data in forms other than fixed relational tables. A document database stores records as structured documents whose fields may differ. This project uses MongoDB Atlas for information whose structure varies between certificates or grows over time.

A hemp laboratory certificate may record THC percentage and assay method, while a customs waybill records border route and clearance fields. Keeping such details in relational columns would produce many empty values. Figure 13 shows how the collections are related to the Batch table through batch_id. The link is maintained by the application, since a foreign key cannot span two database systems.

Figure 13: MongoDB collections linked to the Batch table

```mermaid
erDiagram
    BATCHES ||--o{ CERTIFICATES : has
    BATCHES ||--o{ DOCUMENTS : has
    CERTIFICATES ||--o{ LEDGER_BLOCKS : anchored_in
    DOCUMENTS ||--o{ LEDGER_BLOCKS : anchored_in
```

### 6.1 Data Description

Table 10: Collections

| Collection | Fields | Remarks |
|---|---|---|
| certificates | batch_id, cert_type, assay, compliance_status, signer, signature | Signed compliance certificate |
| documents | doc_id, batch_id, type, issuer, twin_sha256, ledger_block | Registered PDF twin |
| ledger_blocks | jurisdiction, index, tx_type, payload, hash, dedupe_key | Hash-linked event record |
| ledger_heads | jurisdiction, index, hash, signature | Signed checkpoint |
| pending_signatures | shipment_id, role, signature | Border handshake state |
| audit_log | ts, event, username, detail | Dashboard and pipeline events |

A sample certificate document is shown below.

{
  batch_id: "HEMP-NP-0001",
  cert_type: "hemp_lab_assay",
  assay: { thc_pct: 0.21, method: "lab-hemp-v1" },
  compliance_status: "verified",
  signer: "NP-LAB-1",
  signature: "ed25519:..."
}

The document twin records the registered PDF hash and its ledger anchor.

{
  doc_id: "DOC-HEMP-NP-0001-01",
  batch_id: "HEMP-NP-0001",
  type: "lab_assay_pdf",
  issuer: "NP-LAB-1",
  twin_sha256: "9f2c...",
  ledger_block: 12
}

### 6.2 Validation and Indexes

Each collection is created by the Atlas setup command with indexes that support dashboard lookups and prevent duplicate ledger positions. The dashboard uses a separate read-only user, while the pipeline uses a writer with a no-delete role for ledger collections.

Table 11: Indexes

| Collection | Index | Use |
|---|---|---|
| certificates | batch_id | Certificate lookup by batch |
| certificates | cert_type, compliance_status | Filter by type and status |
| documents | batch_id | PDF twin lookup by batch |
| ledger_blocks | jurisdiction, index (unique) | One block per position |
| ledger_blocks | jurisdiction, dedupe_key (unique) | Prevent duplicate anchors |
| ledger_heads | jurisdiction (unique) | One checkpoint per jurisdiction |
| pending_signatures | shipment_id, role (unique) | One signature per role |
| audit_log | ts descending | Newest events first |

### 6.3 Sample Queries

The project includes read-only console queries and workbench queries. Dangerous operators such as $where, $function, $accumulator, $out and $merge are refused before reaching the database.

// certificates above the 0.3 percent THC rule
db.certificates.find({ "assay.thc_pct": { "$gt": 0.3 } })

// all documents for one batch
db.documents.find({ "batch_id": "HEMP-NP-0001" })

// count certificates by type
db.certificates.aggregate([
  { "$group": { "_id": "$cert_type", "count": { "$sum": 1 } } }
])

An aggregation groups certificates by compliance status and the result is displayed in the Query Workbench.

---

# CHAPTER 7

## Conclusion

GI-Craft-Tracing brings batch data, signed certificates, PDF twins, shipments, jurisdiction rules and monitoring into one system. The relational design in BCNF, supported by primary keys, foreign keys and composite keys, maintains structured integrity. MongoDB Atlas accommodates varying certificate details, document twins and ledger records. The Verify page compares file bytes with registered hashes, signatures and ledger anchors, so a copied or changed certificate can be detected.

The role-based dashboard separates Admin, Employee and Delivery work. CSRF tokens, scrypt hashes, account lockout, role checks, security headers and read-only query controls protect the application. The Atlas connectivity check and NO DATA banner make network failures visible instead of silently showing stale data.

The work has limitations. The data is synthetic and the training labels for the described ML experiment come from written rules, so the model results do not demonstrate real-world performance. The demonstration runs locally over HTTP, and a trained model is not shipped. Future work includes training on verified inspector data, adding secure cloud deployment, real regulator key custody, notifications and text analysis of certificate descriptions. Within its scope, the project successfully presents an integrated DBMS design for multi-jurisdiction GI craft traceability.

---

# CHAPTER 8

## References

[1] R. Elmasri and S. B. Navathe, Fundamentals of Database Systems, 7th ed. Boston, MA, USA: Pearson, 2016.

[2] A. Silberschatz, H. F. Korth, and S. Sudarshan, Database System Concepts, 7th ed. New York, NY, USA: McGraw-Hill, 2020.

[3] SQLite, “SQLite Documentation.” [Online]. Available: https://www.sqlite.org/docs.html

[4] MongoDB, Inc., “MongoDB Manual.” [Online]. Available: https://www.mongodb.com/docs/manual/

[5] Pallets, “Flask Documentation.” [Online]. Available: https://flask.palletsprojects.com/

[6] PyMongo, “PyMongo Documentation.” [Online]. Available: https://pymongo.readthedocs.io/

[7] Docker, Inc., “Docker Compose Documentation.” [Online]. Available: https://docs.docker.com/compose/

[8] Cryptography Documentation, “Hazardous Materials: scrypt.” [Online]. Available: https://cryptography.io/

[9] OWASP Foundation, “OWASP Top 10:2021.” [Online]. Available: https://owasp.org/Top10/

[10] L. Breiman, J. H. Friedman, R. A. Olshen, and C. J. Stone, Classification and Regression Trees. Belmont, CA, USA: Wadsworth, 1984.

[11] Bender, M., et al., “Relational and document-tier design for traceability systems,” 2022.

[12] United Nations, “Sustainable Development Goals.” [Online]. Available: https://sdgs.un.org/goals

---

# CHAPTER 9

## Appendix: Snapshots

The snapshots listed below can be captured from the running application at http://127.0.0.1:5000 during a project walkthrough.

Figure 14 shows the sign-in entry point for each role.

Figure 15 shows counts and verification status for the Admin role.

Figure 16 shows batches linked to certificates and documents.

Figure 17: Login page

`<Insert screenshot of /login here>`

Figure 18: Admin overview

`<Insert screenshot of the Admin Overview page here>`

Figure 19: Batches and certificates

`<Insert screenshot of /batches here>`

Figure 20: Verify result VALID

`<Insert screenshot of a VALID verification result here>`

Figure 21: Verify result TAMPERED or UNKNOWN

`<Insert screenshot of a failed verification result here>`

Figure 22: Query console

`<Insert screenshot of /query here>`

Figure 23: Query Workbench SQL mode

`<Insert screenshot of a SQL query result here>`

Figure 24: Query Workbench NoSQL mode

`<Insert screenshot of a NoSQL query result here>`

Figure 25: Ledger page with chain status

`<Insert screenshot of /ledger here>`

Figure 26: Audit log

`<Insert screenshot of /audit here>`

Figure 27: Query console refusal

`<Insert screenshot of a refused query message here>`
