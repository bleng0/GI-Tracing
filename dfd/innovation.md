#! Component 10: Innovative Experiment

GI-Craft-Tracing

## 1. Societal concern (4 marks)

Customers cannot easily tell a genuine GI craft from a substituted product, and a paper certificate can be copied or altered during cross-border trade. GI-Craft-Tracing connects the batch to its artisan, cooperative, signed certificates, shipment state and jurisdiction rules so that a claim can be checked instead of trusted.

| Problem | How the project addresses it |
|---|---|
| Substitution of GI products | Batch records link product, artisan, cooperative and GI registry code |
| Copied or tampered certificates | SHA-256 hash, Ed25519 signature, QR text and ledger registration |
| Different country rules | tariff_schedule and jurisdiction_rules tables for NP, IN and PK |
| Slow border checks | Signed border state machine with LOCKED, COMMITTED and ABORTED states |
| Buyers cannot verify a claim | Role-based dashboard and Verify page for PDFs or pasted QR text |
| No accountability | Audit log of user actions and hash-linked ledger blocks |

Sustainable Development Goals: SDG 8 (Decent Work and Economic Growth), SDG 9 (Industry, Innovation and Infrastructure) and SDG 12 (Responsible Consumption and Production).

## 2. Recent trend: machine learning (3 marks)

A decision-tree experiment can rank batches as High, Medium or Low review priority from THC percentage, certificate status, missing documents, destination jurisdiction and waiting days. A SQL rule score is the fallback when the model is unavailable.

| Measure (400 synthetic batches) | Decision tree | SQL rule |
|---|---|---|
| Accuracy | 0.916 | 0.712 |
| High-risk recall | 0.938 | 0.421 |
| High-risk batches ranked lower (of 107) | 7 | 61 |

Limitation: the 400 rows are generated from the demo fields, and the labels come from a written risk rule with some added noise. These scores are illustrative and do not show real-world accuracy. A trained model is not shipped in the current prototype.

Proposed risk-score column in the admin Batches screen

## 3. Automation (2 marks)

| Automation | What it does |
|---|---|
| Docker Compose startup | `docker compose up --build -d` starts the dashboard with fixed dependencies |
| Full pipeline | `python -m gi_trace.run_all --yes` reseeds Atlas and regenerates tracked data and outputs |
| Atlas connectivity check | `python -m gi_trace.check_atlas` verifies write, read and IP allowlist setup |
| Snapshot refresh | `python -m gi_trace.snapshot` copies Atlas data into `data/` for offline use |
| PDF batch verification | `python -m gi_trace.docgen.verify out/certificates` labels PDFs VALID, TAMPERED or UNKNOWN |
| Demo walkthrough | `python -m gi_trace.demo` exercises the four traceability mechanisms |
| User setup | `python -m gi_trace.web.create_user` adds role-based dashboard accounts |
| Tests | `pytest` checks storage, query validation and dashboard access rules |
| Proposed risk re-scoring | A scheduled job would refresh batch priority; this is a future extension, not built now |

Show it: run `python -m gi_trace.check_atlas`, `python -m gi_trace.snapshot`, `python -m gi_trace.docgen.verify out/certificates` and `pytest`.

## 4. Presentation and reporting (1 mark)

- State the GI substitution and fake-certificate problem.
- Open Batches and show the artisan, cooperative and certificate links.
- Verify a generated PDF and show VALID, then change a byte and show TAMPERED.
- Show SQLite tables in the SQL workbench and certificates or documents in NoSQL mode.
- Show the proposed risk-score column and explain the SQL fallback.
- Show the automation commands and the audit log.

Admin overview with verification counts

## 5. Viva answers

- Why a decision tree? Its rules can be read and explained, which suits a small tabular DBMS project.
- Why focus on High recall? Missing a risky batch is worse than sending one extra batch for review.
- What if the model fails? The SQL rule score orders the review queue using THC, certificate status, route and document completeness.
- What is the innovation? Risk ranking, two database tiers, signed QR documents, ledger checks and automation in one traceability workflow.
- Are the ML results real? No. They are illustrative results from synthetic classroom data; the current prototype does not ship a trained model.
- Future work? Train on real inspector-labelled batches and add text analysis of certificate descriptions. Text analysis is not built now.
