# InvoiceEye — Smart Invoice Verification System

InvoiceEye is a full-stack financial document verification platform designed to automate the initial validation of vendor invoices against purchase orders and vendor records.

The application processes uploaded invoices, extracts structured information using document parsing and OCR, performs financial consistency checks, identifies duplicate invoices, and generates explainable verification outcomes.

Built using React.js, Node.js, Express.js, Python, and database technologies including SQLite and MySQL, InvoiceEye combines document processing, financial reconciliation, rule-based verification, and human review workflows into a centralized invoice management system.

The system is designed as an assistive financial verification solution. It identifies discrepancies and provides evidence-based recommendations while keeping final approval decisions under human control.

---

## Key Features

### 1. Invoice Upload and Document Processing

- Supports invoice uploads in PDF, PNG, JPG, WEBP, TIFF, and TXT formats.
- Supports invoice text input for direct verification.
- Extracts document text using Python-based document processing.
- Uses `pypdf` for text-based PDF extraction.
- Integrates Tesseract OCR for scanned images and scanned PDFs.
- Normalizes extracted information into structured invoice fields.
- Supports invoice batch processing with up to 15 documents per batch.
- Processes up to three documents concurrently.
- Maintains individual processing status, progress, and retry history.
- Isolates failed documents without interrupting other batch items.

### 2. Invoice Data Extraction and Validation

Extracts and processes important invoice information, including:

- Invoice number and invoice date.
- Vendor information.
- Purchase order reference.
- Product or service descriptions.
- Item quantities.
- Unit prices.
- Subtotal and tax.
- Final invoice amount.

Extracted invoice information is normalized before being passed to the verification engine.

### 3. Purchase Order and Vendor Verification

- Maintains vendor master records and purchase order information.
- Matches invoices against their associated vendors and purchase orders.
- Validates purchase order references and vendor associations.
- Compares invoice quantities against remaining quantities available for invoicing.
- Compares unit prices against expected purchase order prices.
- Supports multi-line invoice and purchase order reconciliation.
- Handles missing or ambiguous purchase order references through configurable review policies.

### 4. Financial Reconciliation

The verification engine performs deterministic financial checks to identify discrepancies.

**Quantity Validation**
- Compares invoiced quantities against remaining purchase order quantities.
- Detects quantity mismatches.
- Checks individual mapped purchase order line items.

**Unit Price Validation**
- Compares invoice unit prices with expected purchase order prices.
- Identifies pricing discrepancies.
- Routes unsupported or ambiguous price comparisons for review.

**Subtotal Validation**
- Verifies the relationship between item quantities, unit prices, and subtotal values.

\[
\text{Subtotal} \approx \sum(\text{Quantity}\times\text{Unit Price})
\]

**Total Amount Validation**
- Checks whether the subtotal, tax, and final invoice amount are mathematically consistent.

\[
\text{Total} \approx \text{Subtotal}+\text{Tax}
\]

**Currency Validation**
- Identifies invoice, vendor, and purchase order currency mismatches.
- Uses a one-currency-unit tolerance for monetary comparisons.

### 5. Duplicate Invoice Detection

- Identifies previously processed invoice numbers for the same vendor.
- Performs case-insensitive duplicate detection.
- Ignores surrounding whitespace during invoice-number comparison.
- Prevents previously rejected records from incorrectly triggering duplicate detection.
- Distinguishes invoices belonging to different vendors even when invoice numbers match.

### 6. Explainable Risk Assessment

InvoiceEye implements a rule-based verification and risk assessment engine.

- Generates an explainable rule attention score ranging from 0 to 99.
- Assigns configurable weights to failed verification checks.
- Uses historical vendor invoice information as a supporting anomaly signal.
- Records individual check results and supporting evidence.
- Classifies invoices into three verification outcomes:

| Decision | Description |
|---|---|
| ACCEPTED | Financial validation checks are satisfied |
| NEEDS REVIEW | Discrepancies or insufficient evidence require human review |
| REJECTED | A configured hard-rejection rule is triggered |

The risk score represents rule-based review attention, not the probability of fraud or an automatic payment decision.

### 7. Human Review and Approval Workflow

- Provides reviewers with detailed invoice verification results.
- Supports approve, reject, and request-review actions.
- Displays the evidence behind individual verification checks.
- Maintains reviewer comments and decision history.
- Records review actions in the audit trail.
- Keeps final financial decisions under authorized human control.

### 8. Batch Processing and Retry Management

- Supports persistent invoice processing batches.
- Handles up to 15 files in a single batch.
- Uses a shared scheduler with a maximum of three concurrent workers.
- Maintains per-file processing status and progress.
- Records individual processing attempts.
- Supports retrying failed documents.
- Preserves retry history.
- Prevents duplicate submissions from incorrectly inflating batch totals.
- Ensures one failed document does not interrupt other batch items.

### 9. Vendor Insights and Analytics

Provides administrators with historical vendor information based on approved invoice and purchase order records.

- Analyzes historical invoice line items.
- Compares approved invoice unit-price ranges with purchase order price ranges.
- Displays recorded discrepancy outcomes.
- Supports searches using SKU, item descriptions, and vendor categories.
- Provides historical evidence to assist vendor evaluation.
- Avoids generating recommendations when sufficient historical evidence is unavailable.

Vendor Insights provides read-only historical analysis and does not automatically create purchase orders or guarantee current market prices.

### 10. Vendor Communication and Notifications

- Supports administrative notifications through Email, WhatsApp, and SMS.
- Integrates configurable SMTP for email communication.
- Supports Meta WhatsApp Business Cloud API.
- Supports Twilio SMS integration.
- Provides notification previews before submission.
- Records notification attempts and provider responses.
- Requires administrative confirmation and contact verification/consent before sending vendor communications.
- Supports controlled retries for definitive provider failures.

### 11. Audit Trail and Reporting

- Maintains audit records for invoice processing and review activities.
- Stores verification decisions and associated evidence.
- Records review actions and administrative activities.
- Provides searchable invoice records with pagination.
- Offers authenticated invoice document access.
- Supports CSV invoice report export.
- Displays dashboard KPIs, trends, and verification outcome distributions.

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Backend | Node.js, Express.js |
| Document Processing | Python |
| PDF Extraction | pypdf, pypdfium2 |
| OCR | Tesseract OCR |
| Database | SQLite, MySQL |
| Authentication | JWT |
| Password Security | bcryptjs |
| File Upload | Multer |
| Data Processing | CSV parsing and structured field normalization |
| Visualization | Recharts |
| Notifications | SMTP, Meta WhatsApp Cloud API, Twilio |
| Development Tools | Git, GitHub, VS Code, Docker, Postman |

**Database configuration:** SQLite is the default database for local development. MySQL is supported as an optional database backend through environment configuration and Docker Compose.

---

## System Architecture

InvoiceEye follows a modular full-stack architecture that separates the frontend, backend APIs, document-processing services, and verification logic.

```text
                 React.js Client
                       |
          Dashboard / Invoice Management
          Upload / Review / Vendor Insights
                       |
                   REST APIs
                       |
              Node.js / Express
                       |
        +--------------+--------------+
        |              |              |
   Authentication  Invoice          Admin &
      & RBAC        Management       Review APIs
        |              |              |
        +--------------+--------------+
                       |
              Verification Engine
                       |
        +--------------+--------------+
        |              |              |
    Quantity &     Financial       Duplicate &
     PO Checks    Reconciliation  Anomaly Checks
        |              |              |
        +--------------+--------------+
                       |
               Python Processing
                       |
          PDF Extraction / OCR / Parsing
                       |
             SQLite / MySQL Database
                       |
       +---------------+---------------+
       |               |               |
   Invoice Data    Review History   Audit Logs
       |
   Vendor / PO Records
```

---

## Invoice Verification Workflow

The core processing pipeline follows these steps:

```text
         Invoice Upload
               |
               v
       Document Validation
               |
               v
       Text Extraction / OCR
               |
               v
       Field Normalization
               |
               v
       Vendor and PO Matching
               |
               v
       Financial Verification
               |
       +-------+-------+
       |               |
       v               v
 Quantity / Price   Subtotal / Total
    Validation       Validation
       |               |
       +-------+-------+
               |
               v
       Duplicate Detection
               |
               v
       Historical Anomaly Check
               |
               v
      Explainable Risk Assessment
               |
       +-------+--------+
       |       |        |
       v       v        v
   ACCEPTED  NEEDS    REJECTED
             REVIEW
               |
               v
        Human Review
               |
               v
       Decision and Audit
```

---

## Core Verification Logic

### Quantity Reconciliation

InvoiceEye checks invoice quantities against the remaining-to-invoice quantities of the associated purchase order.

The remaining quantity is derived from previously accepted and needs-review invoices linked to the purchase order.

### Price Reconciliation

For applicable purchase orders, invoice unit prices are compared against expected purchase order prices.

For multi-line invoices, the system uses line-level matching based on descriptions or SKUs and corresponding unit prices.

### Financial Consistency

The verification engine checks:

- Quantity multiplied by unit price against subtotal.
- Subtotal and tax against final invoice total.
- Multi-line invoice totals against the sum of individual line amounts.
- Vendor, purchase order, and invoice currency consistency.

### Non-PO Invoice Handling

When an invoice does not contain a purchase order number, InvoiceEye can attempt purchase order inference when a single suitable approved purchase order matches the vendor, currency, descriptions/SKUs, prices, and available quantities.

Otherwise, a configurable policy controls whether the invoice requires review, can be accepted under supported conditions, or must be rejected.

### Duplicate Detection

The system checks whether an invoice number has previously been processed for the same identified vendor.

A confirmed duplicate triggers a hard-rejection rule.

### Risk Scoring

The 0–99 rule attention score combines configured verification-failure weights and supporting historical anomaly points.

The score is not a fraud probability and does not independently determine the final outcome.

Hard-rejection conditions and review conditions are handled separately, with individual verification evidence available to reviewers.

---

## Database Design

InvoiceEye uses a relational database model for maintaining financial and verification records.

Core entities include:

| Entity | Purpose |
|---|---|
| Users | Authentication and user roles |
| Vendors | Vendor master information |
| Purchase Orders | Purchase order headers and references |
| PO Items | Expected purchase order line items |
| Invoices | Uploaded and processed invoice records |
| Invoice Items | Extracted and normalized invoice line items |
| Verification Results | Decisions, risk scores, and check results |
| Review Actions | Reviewer decisions and comments |
| Audit Logs | Processing and administrative activity history |

The database schema uses primary keys, foreign keys, status constraints, and indexes for frequently accessed fields such as invoice numbers, purchase order references, vendor identifiers, and verification status.

---

## REST API Overview

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/me` | Retrieve authenticated user information |

### Dashboard

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Backend health check |
| GET | `/api/summary` | Retrieve dashboard metrics |

### Invoice Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/invoices` | Search and paginate invoices |
| GET | `/api/invoices/:id` | Retrieve invoice details |
| GET | `/api/invoices/:id/document` | Download source invoice document |
| POST | `/api/invoices/verify` | Upload and verify an invoice |
| POST | `/api/invoices/:id/review` | Submit a reviewer decision |
| GET | `/api/reports/invoices.csv` | Export invoice records as CSV |

### Batch Processing

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/invoice-batches` | Create an invoice batch |
| GET | `/api/invoice-batches` | List invoice batches |
| GET | `/api/invoice-batches/:batchId` | Retrieve batch progress and results |
| POST | `/api/invoice-batches/:batchId/items/:itemId/retry` | Retry a failed document |

Additional batch endpoints manage individual processing attempts, progress updates, and failure records.

### Vendor and Purchase Order Management

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/vendors` | Retrieve vendor records |
| POST | `/api/vendors` | Create a vendor record |
| GET | `/api/purchase-orders` | Search purchase orders |
| POST | `/api/purchase-orders` | Create a purchase order |
| POST | `/api/purchase-orders/import/preview` | Preview PO CSV import |
| POST | `/api/purchase-orders/import` | Import validated PO records |
| GET | `/api/admin/vendor-insights` | Retrieve historical vendor insights |

### Notifications and Administration

The backend also provides endpoints for vendor communication previews, confirmed notifications, notification history, controlled retries, notification-contact verification, audit logs, and administrative user management.

---

## Getting Started

### Prerequisites

Install the following tools:

- Node.js 22.12 or newer.
- npm 10 or newer.
- Python 3.10 or newer.
- Git.
- Tesseract OCR for scanned document processing.
- Docker Desktop with Docker Compose v2 (optional, for MySQL).

### 1. Clone the Repository

```bash
git clone https://github.com/shivanshcollege2-lang/InvoiceEye.git

cd InvoiceEye
```

### 2. Install JavaScript Dependencies

```bash
npm ci
```

### 3. Configure Python Document Processing

Python is required for document uploads and extraction workflows.

**Windows PowerShell:**

```powershell
py -3 -m venv .venv

.\.venv\Scripts\python.exe -m pip install -r python\requirements.txt
```

**macOS / Linux:**

```bash
python3 -m venv .venv

.venv/bin/python -m pip install -r python/requirements.txt
```

Text-based PDFs use `pypdf`. Scanned PDFs and images require the appropriate Python processing packages and a working Tesseract OCR installation.

### 4. Configure Environment Variables

Create a local environment file:

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

**macOS / Linux:**

```bash
cp .env.example .env
```

Configure a private owner password before the first startup:

```env
OWNER_PASSWORD=your_private_password
```

Configure the remaining environment variables using `.env.example`.

Do not commit `.env`, database passwords, JWT secrets, OAuth credentials, or notification-provider credentials to GitHub.

### 5. Start the Application

For local development:

```bash
npm run dev
```

This starts:

| Service | Local URL |
|---|---|
| Backend API | http://127.0.0.1:5050 |
| React Frontend | http://127.0.0.1:5173 |

### 6. Load Demo Data

Synthetic vendor records, purchase orders, and example invoices can be generated using:

```bash
npm run seed:demo
```

This command is optional. It does not create additional sign-in accounts.

### 7. Optional MySQL Configuration

SQLite is the default database.

To use MySQL, configure the appropriate database credentials and set:

```env
DB_MODE=mysql
```

Start the MySQL service using Docker Compose:

```bash
docker compose up -d --wait mysql
```

The database schema is initialized automatically for a fresh MySQL volume.

### 8. Production-Style Local Build

Build the frontend:

```bash
npm run build
```

Start the application:

```bash
npm start
```

The local application is available at:

```text
http://127.0.0.1:5050
```

---

## Testing and Validation

InvoiceEye includes automated business-rule tests and API integration tests.

### Business-Rule Smoke Tests

Run:

```bash
npm test
```

These tests cover important application behavior, including account lifecycle, demo-data seeding, file validation, and verification outcomes.

### API Integration Tests

Run:

```bash
npm run test:integration
```

The integration suite uses an isolated SQLite database and validates:

- Document upload and extraction.
- Source-document access.
- Invalid file rejection.
- Invoice review transitions.
- CSV report export.
- Batch processing with different file counts.
- Mixed valid, discrepant, duplicate, and corrupt documents.
- Failed-document retry handling.
- Duplicate submission protection.
- Vendor data isolation.
- Batch totals against persisted invoice results.

Scanned-image OCR testing depends on the availability of the Tesseract executable.

---

## Test Invoice Dataset

The repository includes a controlled test invoice pack for validating different verification scenarios.

| Test Case | Scenario |
|---|---|
| `01_clean_accepted` | Financially consistent invoice |
| `02_quantity_mismatch` | Invoice quantity discrepancy |
| `03_price_mismatch` | Unit price discrepancy |
| `04_duplicate_invoice` | Duplicate invoice detection |
| `05_unknown_purchase_order` | Unrecognized purchase order |
| `06_total_mismatch` | Financial total discrepancy |

The test pack helps demonstrate how the verification engine responds to both valid and inconsistent invoice data.

---

## Suggested Project Demonstration

A demonstration can follow this sequence:

1. Start the application and sign in using the configured owner account.
2. Load synthetic demonstration data using the seed command.
3. Open the invoice register.
4. Upload a clean invoice and demonstrate the `ACCEPTED` outcome.
5. Upload a quantity-mismatch invoice and inspect the discrepancy evidence.
6. Upload a duplicate invoice and demonstrate duplicate detection.
7. Open the invoice review panel.
8. Demonstrate the approve, reject, and request-review workflow.
9. Open the audit trail to inspect recorded actions.
10. Explore vendor and purchase order records.
11. Demonstrate batch processing and retry handling.

---

## Implementation and Verification Status

| Component | Status |
|---|---|
| React frontend and local SQLite application | PASS |
| Business-rule smoke tests | PASS |
| API integration tests | PASS, with OCR environment limitation |
| Text-based PDF extraction | PASS with Python dependencies |
| Scanned image/PDF OCR | Environment-dependent; requires Tesseract |
| Optional MySQL runtime | Not verified by the documented integration tests |
| Hosted production deployment | Not deployed |
| PDF report export | Not implemented; CSV export is available |

---

## Security and Production Considerations

InvoiceEye is an academic software project intended for initial invoice verification.

Before production deployment, additional measures should be implemented and validated:

- Secure secret and credential management.
- HTTPS enforcement.
- Stronger password and session policies.
- Rotating refresh tokens.
- Upload malware scanning.
- Secure object storage for uploaded documents.
- API rate limiting.
- Structured logging and monitoring.
- Stronger transaction and concurrency controls.
- Data retention and financial-data privacy policies.

Uploaded files are currently limited to 8 MB and validated against file signatures. File-signature validation does not replace malware scanning.

---

## Project Scope

InvoiceEye supports the initial verification of vendor invoices against trusted vendor and purchase order records.

It is designed to identify discrepancies, provide explainable verification evidence, and assist human reviewers in making financial decisions.

The system does not independently authorize payments, replace ERP/accounting systems, perform tax filing, or act as a payment gateway.

---

## Author

**Shivansh Mittal**  
B.Tech — Computer Science and Engineering

**GitHub:** [shivanshcollege2-lang](https://github.com/shivanshcollege2-lang)

**Project Repository:** [InvoiceEye](https://github.com/shivanshcollege2-lang/InvoiceEye)
