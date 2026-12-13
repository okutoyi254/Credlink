# Credlink Database Design Document (v1.0)

BIT 420: Credlink PostgreSQL Database Architecture

The entity relationship diagram is in `diagram.svg`. This document describes the same schema in text. Where the earlier PDF and the diagram differ in columns, this document follows the diagram.

---

## 1. Overview and Architecture Strategy

The system uses **PostgreSQL 16+** as its primary relational store, accessed by the Spring Boot backend through Spring Data JPA / JDBC.

### 1.1 Logical Schema Partitioning

The database is split into two logical schemas to separate concerns, enforce security boundaries and keep queries fast.

| Schema | Purpose | Tables |
|---|---|---|
| `core` | Operational and transactional data: identities, multi-business profiles, sector presets, the immutable financial ledger, loan obligations, trader alerts and consent records | `institutions`, `users`, `sector_presets`, `businesses`, `transactions`, `obligations`, `repayments`, `consent_records`, `alerts` |
| `analytics` | Scoring, governance and audit: point-in-time feature snapshots, versioned ML risk assessments, registered model metadata and append-only access logs | `model_registry`, `credibility_profiles`, `risk_assessments`, `access_logs` |

### 1.2 Global Data Standards and Constraints

| Standard | Rule |
|---|---|
| Primary keys | UUIDs, generated at the database or application level, to prevent enumeration attacks on public or institutional APIs |
| Money | All KES amounts use fixed-point `NUMERIC(14,2)`, never floating point |
| Timestamps | `TIMESTAMPTZ`, stored in UTC. Converted to Africa/Nairobi (EAT, UTC+3) when bucketing daily, weekly or monthly periods (FR-11.1) |
| Immutability | Financial transactions (FR-07.2, NFR-11) and audit logs (FR-22.2, NFR-07) are protected by database triggers that block `DELETE`. Audit logs also block `UPDATE`. Voided transactions stay in the ledger with a `VOIDED` status for traceability |

---

## 2. Entity Relationships

![Entity relationship diagram](diagram.svg)

### 2.1 Relationship Matrix

| Parent | Child | Cardinality | Label in diagram | Business rule |
|---|---|---|---|---|
| `core.institutions` | `core.users` | 1 : N | employs | An institution has several institution users and admins. Traders and system admins have a `NULL` `institution_id` |
| `core.institutions` | `core.consent_records` | 1 : N | requests | An institution requests consent from traders |
| `core.institutions` | `analytics.access_logs` | 1 : N | logged_in | Access events record the institution that initiated them |
| `core.users` | `core.businesses` | 1 : N | owns | One trader can register and manage several businesses or branches under one identity |
| `core.users` | `core.transactions` | 1 : N | records | Denormalised owner key, so consolidated multi-business feature queries need no extra joins |
| `core.users` | `core.obligations` | 1 : N | owes | Loans and supplier credits are owed by the person (`user_id`) |
| `core.users` | `core.consent_records` | 1 : N | grants | A trader grants consent to institutions |
| `core.users` | `core.alerts` | 1 : N | receives | Alerts are addressed to the trader |
| `core.users` | `analytics.credibility_profiles` | 1 : N | evaluated_by | Versioned snapshots of the trader's features and confidence |
| `core.users` | `analytics.access_logs` | 1 : N | subject_or_actor | A user can be the actor or the subject of a logged access |
| `core.sector_presets` | `core.businesses` | 1 : N | categorizes | Every business maps to a standard sector preset that controls its labels and quick-entry chips |
| `core.businesses` | `core.transactions` | 1 : N | generates | Every transaction belongs to one business, for per-business tracking |
| `core.businesses` | `core.obligations` | 1 : 0..N | linked_to (0..1) | An obligation can optionally be tagged to one business |
| `core.businesses` | `core.alerts` | 1 : 0..N | triggers (0..1) | An alert can optionally be scoped to one business |
| `core.businesses` | `analytics.credibility_profiles` | 1 : 0..N | scoped_to (0..1) | Populated only for business-scope profiles |
| `core.obligations` | `core.repayments` | 1 : N | settled_by | Each obligation is paid through logged or scheduled installments |
| `analytics.credibility_profiles` | `analytics.risk_assessments` | 1 : 1 | scored_as | Each profile snapshot is paired with one advisory assessment |
| `analytics.model_registry` | `analytics.risk_assessments` | 1 : N | produces | Records which model version and artefact produced each assessment (FR-15.2) |

### 2.2 Entity Relationship Diagram (Mermaid)

```mermaid
erDiagram
    INSTITUTIONS ||--o{ USERS : employs
    INSTITUTIONS ||--o{ CONSENT_RECORDS : requests
    INSTITUTIONS ||--o{ ACCESS_LOGS : logged_in
    USERS ||--o{ BUSINESSES : owns
    USERS ||--o{ TRANSACTIONS : records
    USERS ||--o{ OBLIGATIONS : owes
    USERS ||--o{ CONSENT_RECORDS : grants
    USERS ||--o{ ALERTS : receives
    USERS ||--o{ CREDIBILITY_PROFILES : evaluated_by
    USERS ||--o{ ACCESS_LOGS : subject_or_actor
    SECTOR_PRESETS ||--o{ BUSINESSES : categorizes
    BUSINESSES ||--o{ TRANSACTIONS : generates
    BUSINESSES |o--o{ OBLIGATIONS : linked_to
    BUSINESSES |o--o{ ALERTS : triggers
    BUSINESSES |o--o{ CREDIBILITY_PROFILES : scoped_to
    OBLIGATIONS ||--o{ REPAYMENTS : settled_by
    CREDIBILITY_PROFILES ||--|| RISK_ASSESSMENTS : scored_as
    MODEL_REGISTRY ||--o{ RISK_ASSESSMENTS : produces
```

---

## 3. Core Schema (`core`)

Key notation: **PK** primary key, **FK** foreign key, **UK** unique key.

### 3.1 `core.institutions`

Registered lending organisations (banks, SACCOs, microfinance institutions) authorised to request consent and query profiles through the lender portal or API.

| Column | Type | Key | Notes |
|---|---|---|---|
| `institution_id` | uuid | PK | Unique institution identifier |
| `name` | varchar | | Official institution name |
| `registration_code` | varchar | UK | Regulatory or business registration identifier |
| `api_client_id` | varchar | UK | Machine-to-machine client identifier (FR-21.1) |
| `api_secret_hash` | varchar | | Hashed client secret |
| `status` | varchar | | `ACTIVE` or `SUSPENDED` |
| `created_at` | timestamptz | | |

### 3.2 `core.users`

All human actors: traders, institution credit officers, institution administrators and platform administrators.

| Column | Type | Key | Notes |
|---|---|---|---|
| `user_id` | uuid | PK | |
| `full_name` | varchar | | Legal or display name |
| `phone_number` | varchar | UK | At least one of phone or email is required (FR-01.1) |
| `email` | varchar | UK | |
| `password_hash` | varchar | | bcrypt (NFR-01) |
| `role` | varchar | | `ROLE_TRADER`, `ROLE_INSTITUTION_USER`, `ROLE_INSTITUTION_ADMIN` or `ROLE_ADMIN` |
| `institution_id` | uuid | FK | Required for institution roles. `NULL` for traders and platform admins |
| `status` | varchar | | `ACTIVE`, `LOCKED`, `SUSPENDED` or `CLOSED` |
| `failed_login_attempts` | int | | Used for the 15-minute lockout after five failures (FR-01.2) |
| `locked_until` | timestamptz | | |
| `created_at` | timestamptz | | |

### 3.3 `core.sector_presets`

Configuration table behind the hybrid sector standardisation model. It maps each informal sector to everyday wording and default expense categories.

| Column | Type | Key | Notes |
|---|---|---|---|
| `sector_code` | varchar | PK | For example `BODA_BODA`, `MAMA_MBOGA`, `KIOSK_RETAIL`, `FOOD_EATERY`, `SALON_BEAUTY`, `CLOTHING_SHOES`, `SMALL_FARMING`, `HARDWARE_ELECTRONICS`, `JUA_KALI`, `OTHER` |
| `display_name` | varchar | | User-facing sector title |
| `icon` | varchar | | Icon identifier for the interface |
| `expected_cycle` | varchar | | `DAILY`, `WEEKLY`, `BATCH` or `SEASONAL` |
| `ui_labels` | jsonb | | Maps canonical transaction types (`SALE`, `STOCK_PURCHASE`, `OPERATING_EXPENSE`) to sector-specific button labels |
| `default_expense_chips` | jsonb | | Pre-filled one-tap expense categories |
| `show_stock_button` | boolean | | Whether stock purchase actions appear (false for boda boda) |
| `is_active` | boolean | | Whether the sector is offered to new businesses |

### 3.4 `core.businesses`

Individual businesses or branches owned by a trader.

| Column | Type | Key | Notes |
|---|---|---|---|
| `business_id` | uuid | PK | |
| `user_id` | uuid | FK | Owner |
| `business_name` | varchar | | Trading or stall name |
| `sector_code` | varchar | FK | Links to `sector_presets` |
| `custom_sector_name` | varchar | | Required when `sector_code = 'OTHER'` (for example "Car Wash") |
| `location` | varchar | | Town, market or ward |
| `start_date` | date | | When the business began operating (FR-02.1) |
| `operating_pattern` | varchar | | How the business typically operates (FR-02.1) |
| `payment_channels` | jsonb | | Active channels, for example `["CASH","MPESA_TILL","BANK"]` |
| `custom_expense_chips` | jsonb | | User-defined recurring expense labels |
| `is_active` | boolean | | Whether the business is currently operating |
| `created_at` | timestamptz | | |

### 3.5 `core.transactions`

The immutable ledger: every cash sale, expense, stock purchase, receivable and imported M-PESA or bank record, across all businesses.

| Column | Type | Key | Notes |
|---|---|---|---|
| `txn_id` | uuid | PK | |
| `business_id` | uuid | FK | Business where the transaction occurred |
| `user_id` | uuid | FK | Owner, for fast consolidated queries |
| `canonical_type` | varchar | | `SALE`, `STOCK_PURCHASE`, `OPERATING_EXPENSE` or `RECEIVABLE` |
| `category_label` | varchar | | Label chosen or typed when the record was made |
| `amount` | numeric | | KES, greater than 0 |
| `source` | varchar | | `CASH`, `MPESA` or `BANK` |
| `verification_status` | varchar | | `SELF_REPORTED` (mandatory for all cash entries, BR-02) or `VERIFIABLE` (imported M-PESA or bank records, BR-03) |
| `entry_method` | varchar | | `MANUAL`, `STATEMENT_IMPORT` or `SANDBOX_API` |
| `external_reference` | varchar | | M-PESA receipt code or bank reference. A partial unique index blocks duplicate imports (FR-10.4) |
| `receivable_settled` | boolean | | Whether a customer credit has been paid. Only paid receivables count as revenue for the ML features |
| `record_status` | varchar | | `VALID`, `FLAGGED_INVALID` (excluded from features, FR-10.2), `VOIDED` (FR-07.2) or `CONFLICT` (FR-10.3) |
| `quality_flags` | jsonb | | Data-quality reasons from SRS Table 6.2 |
| `occurred_at` | timestamptz | | When the activity actually happened |

### 3.6 `core.obligations`

Active and historical loans, supplier credit, chama borrowing and mobile loans owed by the trader (FR-07.1). Drives the Credit and Loans dashboard and the obligation-to-income feature.

| Column | Type | Key | Notes |
|---|---|---|---|
| `obligation_id` | uuid | PK | |
| `user_id` | uuid | FK | Borrower |
| `business_id` | uuid | FK | Optional tag linking the obligation to one business |
| `lender_name` | varchar | | For example "Hustler Fund", "SACCO", "Wholesale Supplier" |
| `obligation_type` | varchar | | `LOAN`, `SUPPLIER_CREDIT`, `CHAMA` or `MOBILE_LOAN` |
| `principal_amount` | numeric | | Original amount borrowed |
| `remaining_balance` | numeric | | Current unpaid balance |
| `installment_amount` | numeric | | Expected periodic payment |
| `frequency` | varchar | | `WEEKLY`, `MONTHLY` or `BULLET` |
| `next_due_date` | date | | Next scheduled repayment |
| `status` | varchar | | `ACTIVE`, `SETTLED` or `DEFAULTED` |

### 3.7 `core.repayments`

Installment payments logged against an obligation. Used for the on-time repayment ratio and the missed-repayment count.

| Column | Type | Key | Notes |
|---|---|---|---|
| `repayment_id` | uuid | PK | |
| `obligation_id` | uuid | FK | Parent obligation |
| `amount_paid` | numeric | | KES |
| `due_date` | date | | Scheduled due date |
| `paid_at` | timestamptz | | Actual payment time |
| `status` | varchar | | `ON_TIME`, `LATE` or `MISSED` |
| `source` | varchar | | `CASH`, `MPESA` or `BANK` |
| `external_reference` | varchar | | Receipt or bank reference |

### 3.8 `core.consent_records`

Explicit, time-bound sharing authorisations from a trader to an institution (FR-18.1 to FR-18.4).

| Column | Type | Key | Notes |
|---|---|---|---|
| `consent_id` | uuid | PK | |
| `user_id` | uuid | FK | Trader granting access |
| `institution_id` | uuid | FK | Institution requesting access |
| `scope` | jsonb | | Profile sections permitted |
| `purpose` | text | | Stated reason for the inquiry |
| `status` | varchar | | `PENDING`, `APPROVED`, `REJECTED`, `REVOKED` or `EXPIRED` |
| `requested_at` | timestamptz | | |
| `granted_at` | timestamptz | | |
| `expires_at` | timestamptz | | Defaults to `granted_at` + 30 days (BR-09) |
| `revoked_at` | timestamptz | | |

### 3.9 `core.alerts`

Automated business notifications for the trader (FR-12.1).

| Column | Type | Key | Notes |
|---|---|---|---|
| `alert_id` | uuid | PK | |
| `user_id` | uuid | FK | Recipient |
| `business_id` | uuid | FK | Business that triggered the alert, if any |
| `alert_type` | varchar | | For example `REVENUE_DECLINE`, `EXPENSE_SPIKE`, `REPAYMENT_DUE`, `DATA_CONFLICT` |
| `message` | text | | Plain-language text |
| `is_read` | boolean | | |
| `created_at` | timestamptz | | |

---

## 4. Analytics and Governance Schema (`analytics`)

### 4.1 `analytics.model_registry`

Catalogue of ML model artefacts registered by administrators (FR-25.1), supporting reproducibility and rollback.

| Column | Type | Key | Notes |
|---|---|---|---|
| `model_id` | uuid | PK | |
| `model_version` | varchar | UK | For example `rf-2026.12.1` |
| `artifact_sha256` | char | | Checksum matching the artefact the ML service loads |
| `feature_schema_version` | varchar | | Manifest version the model was trained on |
| `metrics` | jsonb | | Evaluation metrics (`macro_f1`, `evaluated_on`) |
| `status` | varchar | | `REGISTERED`, `ACTIVE`, `ARCHIVED` or `ROLLED_BACK`. A partial unique index allows at most one `ACTIVE` model |
| `activated_at` | timestamptz | | When the model became active |

### 4.2 `analytics.credibility_profiles`

Immutable, timestamped snapshots of a trader's computed feature vector and rule-based profile confidence (FR-14.3, FR-17.1).

| Column | Type | Key | Notes |
|---|---|---|---|
| `profile_id` | uuid | PK | |
| `user_id` | uuid | FK | Assessed trader |
| `scope_type` | varchar | | `CONSOLIDATED` (all businesses, used for lender evaluation) or `BUSINESS` (single business insight) |
| `business_id` | uuid | FK | `NULL` for `CONSOLIDATED`. Set for `BUSINESS` |
| `as_of` | timestamptz | | Cutoff for the feature windows |
| `feature_schema_version` | varchar | | Schema used to build `computed_features` |
| `computed_features` | jsonb | | The exact feature vector sent to `/v1/assess`, with nulls preserved for auditability |
| `confidence_score` | int | | 0 to 100, computed separately from risk (BR-05) |
| `confidence_level` | varchar | | `LOW`, `MEDIUM` or `HIGH` |
| `is_latest` | boolean | | Marks the current version per user and scope |

### 4.3 `analytics.risk_assessments`

Advisory ML results, class probabilities, SHAP attributions and staleness tracking, linked one-to-one with a profile (FR-15.1 to FR-16.1).

| Column | Type | Key | Notes |
|---|---|---|---|
| `assessment_id` | uuid | PK | |
| `profile_id` | uuid | FK | Parent snapshot (unique) |
| `request_id` | uuid | UK | Correlation ID sent to `POST /v1/assess` |
| `model_version` | varchar | FK | Links to `model_registry` |
| `artifact_sha256` | char | | Exact artefact that produced the result |
| `risk_class` | varchar | | `LOW`, `MEDIUM` or `HIGH` |
| `probabilities` | jsonb | | `{"LOW": ..., "MEDIUM": ..., "HIGH": ...}` |
| `risk_score` | numeric | | Internal ordering index: 0.5 × P(MEDIUM) + P(HIGH). Hidden from lenders (BR-01) |
| `explanation` | jsonb | | SHAP `base_value`, `top_factors` and `other_contribution` |
| `warnings` | jsonb | | `IMPUTED` and `OUT_OF_TRAINING_RANGE` flags from the ML service |
| `stale` | boolean | | True when background rescoring has failed |
| `stale_since` | timestamptz | | When the assessment became stale |
| `generated_at` | timestamptz | | When the ML service produced the result |

### 4.4 `analytics.access_logs`

Append-only compliance trail of every consent decision, portal view, API lookup and denied attempt (BR-07, FR-22.1, FR-22.2).

| Column | Type | Key | Notes |
|---|---|---|---|
| `log_id` | uuid | PK | |
| `actor_user_id` | uuid | FK | User performing the action |
| `institution_id` | uuid | FK | Institution making the request |
| `target_trader_id` | uuid | FK | Trader whose profile was queried |
| `action` | varchar | | For example `PROFILE_VIEWED`, `ACCESS_DENIED_NO_CONSENT`, `CONSENT_REVOKED` |
| `authorised` | boolean | | Whether access was permitted |
| `ip_address` | inet | | Client IP |
| `created_at` | timestamptz | | Immutable event time |

---

## 5. Traceability

| Requirement | Where it is met |
|---|---|
| FR-01, FR-02 | `users`, `businesses` |
| FR-03 to FR-10 | `transactions`, `repayments`, `obligations` |
| FR-11, FR-12 | `transactions` (aggregation), `alerts` |
| FR-13, FR-14 | `credibility_profiles` |
| FR-15 to FR-17 | `risk_assessments`, `credibility_profiles` |
| FR-18 | `consent_records` |
| FR-21, FR-22 | `institutions`, `access_logs` |
| FR-25 | `model_registry` |
| BR-01 to BR-09 | Constraints and columns noted in the tables above |
