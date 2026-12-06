# Credlink Backend-Server ↔ ML-Service Integration Contract

**Version 1.0**

This document is the agreed contract between the Spring Boot backend and the Python ML scoring service. It tells the ML developers exactly what to build, what they may assume about the backend, and what is outside their scope. If the ML service behaves as described here, the backend will work with it without further coordination.

---

## 1. The Contract

Spring Boot decides whether, when and on what data to score, and owns everything the user sees. The ML service answers one question, "given this validated feature vector, what is the risk class, and why?", and knows nothing else.

## 2. Scope

| Topic | Spring Boot backend | ML service |
|---|---|---|
| Data | Owns all data. Reads the database, validates records, computes features. | Owns none. No database, no storage of requests, no memory between calls. |
| Identity and privacy | Knows who the trader is. Sends only the request id belonging to a user (unique). | Never sees names, phones, locations or institutions. |
| Eligibility | Decides whether a trader may be scored (30 days, 20 transactions). | Never asked for ineligible traders, and never checks. |
| Features | Defines and computes them, including nulls for what cannot be computed. | Validates shape and range, and applies its training-time imputation. |
| Prediction | Treats the result as an opaque, versioned answer. | Runs the model and returns class, probabilities and explanation. |
| Explanation | Translates factor keys into plain language, using its own label catalogue. | Returns feature keys, values and contributions only, never user-facing text. |
| Confidence | Computes it (a rule-based formula). | Not involved. |
| Business rules | Consent, alerts, the advisory disclaimer, stale handling, retries. | None. |
| Model lifecycle | Registers, activates and rolls back versions through the admin console. | Loads the artefact it is told to load, verifies its checksum, and serves it. |
| Training | Exports the training dataset through the same feature code. | Training happens offline. |

### 2.1 The ML Service MUST NOT

- Connect to the backend's database or call back into the backend.
- Persist or log feature values and request bodies.
- Compute or modify features, apply business rules, or decide eligibility.
- Read the system clock to influence a prediction; use the supplied `as_of` only.
- Return different results for the same model version and the same input.
- Be reachable from outside the internal network.

### 2.2 The Backend MUST NOT

- Adjust, rescale or override probabilities or the risk class returned by the model.
- Send personal data, or send a feature set that does not match the declared schema version.
- Call the ML service from a user-facing request; scoring runs asynchronously in a worker.

---

## 3. Conventions

| Topic | Rule |
|---|---|
| Transport | JSON over HTTP on the internal network only. The ML service is not reachable from the internet or from any client. |
| Authentication | Every request carries a shared secret in the `X-Service-Key` header. The ML service rejects missing or wrong keys with 401. |
| Content type | `application/json; charset=utf-8` for requests and responses. |
| Naming | `snake_case` for all field names. Enum values (`LOW`, `MEDIUM`, `HIGH`) are uppercase. |
| Timestamps | ISO 8601, UTC, i.e. `2026-12-04T10:15:00Z`. Dates without time use `YYYY-MM-DD`. |
| Correlation | Spring sends `X-Request-Id` (UUID). The ML service echoes it in the response and includes it in every log line. |
| Versioning | The API version is in the URL (`/v1/`). The feature schema has its own `schema_version`. The two change independently. |
| Statelessness | The ML service stores no requests, no results and no trader data. Logs hold request IDs, versions and timings only, never feature values. |
| Numbers | Monetary and ratio values are JSON numbers. Missing values are `null`, never `0`, `-1` or `""`. |

---

## 4. Feature Manifest

The feature manifest is a single versioned file (`feature_schema.json`) in the shared repository between the ML service and the Java backend. Spring's feature builder, the synthetic data generator, the training notebook and the ML service's validator all use it.

### 4.1 Common definitions

| Term | Definition |
|---|---|
| `as_of` | The date the features are computed for. It is sent in every request. Every window is measured backwards from it, and no record dated after it is used. |
| Period | A 30-day block counted back from `as_of`. Period 1 is the 30 days ending on `as_of`, period 2 the 30 days before that, and so on. Periods are not calendar months, so there are no partial months. |
| Complete period | A period that falls entirely on or after the date of the trader's first valid record. |
| Valid record | A transaction that is not voided and not flagged invalid under FR-10.2. Cash, M-PESA and bank records all count. |
| Revenue | The sum of valid sale records (cash, digital, bank) in KES. Customer debts (receivables) count only when paid. |
| Expenses | The sum of valid expense records plus stock purchases, in KES. |
| Surplus | Revenue minus expenses for a period. It can be negative. |

### 4.2 Features (v1.0)

| Name | Type | Null? | Window | Definition | Null when |
|---|---|---|---|---|---|
| `history_days` | integer | no | all | Days from the first valid record to `as_of` | never |
| `active_days_ratio_90d` | number 0–1 | no | last 90 days | Days with at least one valid transaction ÷ days in window (or `history_days` if shorter) | never |
| `txn_count_90d` | number ≥ 0 | no | last 90 days | Valid transactions per week | never |
| `avg_monthly_revenue` | number ≥ 0 | no | up to 6 periods | Mean revenue per complete period | never (eligibility guarantees ≥ 1 period) |
| `revenue_cv` | number 0–5 | yes | up to 6 periods | Std dev ÷ mean of period revenue; capped at 5 | fewer than 3 complete periods, mean revenue = 0 |
| `expense_ratio` | number ≥ 0 | yes | last 90 days | Expenses ÷ revenue | revenue = 0 |
| Cash flow stability ratio | number 0–1 | no | up to 3 periods | 1 − coefficient of variation of monthly surplus, clipped to 0–1 | Fewer than 3 months, monthly surplus <= 0 |
| `on_time_repayment_ratio` | number 0–1 | yes | 12 months | On-time repayments ÷ repayments due | `repayments_due_12m` = 0 |
| `missed_repayments_12m` | number >= 0 | no | 12 months | Missed or defaulted repayments | > 12 months/periods |
| `obligation_to_income` | number ≥ 0 | yes | current | Monthly value of open obligations ÷ `avg_monthly_revenue` | `avg_monthly_revenue` = 0 |
| `verified_txn_ratio` | number 0–1 | no | last 90 days | Verifiable transactions ÷ valid transactions (by count) | never (0 when no transactions) |

### 4.3 Missing values

- Missing values are always `null`, never `0`, `-1` or an empty string, because zero is a real answer (zero revenue is a different thing from unknown revenue).
- Spring sets a feature to `null` exactly as the "Null when" column says, and nowhere else.
- The ML service applies the imputation it was trained with, and it is documented in the manifest under `imputation`, for example `"strategy": "median"` plus a missing-indicator flag. Spring never imputes.
- Features marked "no" in the Null? column must never be null. The ML service returns 422 if they are.

### 4.4 Manifest entry format

```json
{
  "name": "revenue_cv",
  "type": "number",
  "min": 0,
  "max": 5,
  "nullable": true,
  "unit": "ratio",
  "window": { "unit": "periods", "length_days": 30, "max_periods": 6, "min_periods": 3 },
  "definition": "Std dev / mean of period revenue over up to 6 complete 30-day periods, capped at 5",
  "null_when": "fewer than 3 complete periods, or mean revenue is 0",
  "imputation": { "strategy": "median", "missing_indicator": true },
  "training_range": [0.05, 2.1]
}
```

---

## 5. Requests

### POST /v1/assess: request

| Field | Type | Required | Description |
|---|---|---|---|
| `request_id` | UUID | yes | Chosen by Spring. Echoed in the response and in every log line. |
| `as_of` | ISO 8601 UTC (datetime) | yes | Instant the features were computed for. Informational. |
| `feature_schema_version` | string | yes | Must be in the service's `supported_schema_versions`, else 422. |
| `features` | object | yes | Every feature in the manifest, exactly once. Unknown or missing names are rejected. `null` only where the manifest says nullable. |
| `options.explain` | boolean | no | Default `true`. If `false`, `explanation` is omitted. |
| `options.top_k` | integer 1–10 | no | Default 5. Number of factors returned. |

**Request body**

```json
{
  "request_id": "7c1e0a52-5f1b-4c0e-9d6a-3f2b8a1d9e10",
  "as_of": "2026-12-04T06:00:00Z",
  "feature_schema_version": "1.0",
  "features": {
    "history_days": 182,
    "txn_count_90d": 412,
    "active_days_ratio_90d": 0.81,
    "avg_monthly_revenue": 86500.00,
    "revenue_cv": 0.21,
    "expense_ratio": 0.64,
    "cashflow_stability_index": 0.72,
    "verified_txn_ratio": 0.58,
    "on_time_repayment_ratio": null,
    "missed_repayments_12m": 0,
    "obligation_to_income_ratio": 0.18
  },
  "options": { "explain": true, "top_k": 5 }
}
```

### POST /v1/assess: response

| Field | Type | Always present | Description |
|---|---|---|---|
| `request_id` | UUID | yes | Echo of the request's `request_id`. |
| `model_version` | string | yes | Version of the model that produced the result. |
| `model_sha256` | string | yes | SHA-256 of the model artefact. Spring stores it with each assessment. |
| `feature_schema_version` | string | yes | Schema version the features were validated against. |
| `risk_class` | enum | yes | `LOW`, `MEDIUM` or `HIGH`. The class with the highest probability. A tie goes to the higher-risk class. |
| `probabilities` | object | yes | One entry per class. Sums to 1 (±0.001). |
| `risk_score` | number 0–1 | yes | 0.5 × P(MEDIUM) + P(HIGH). An internal index for ordering and explanation. It is not a credit score and must not be shown to lenders as one (BR-01). |
| `explanation` | object | if `options.explain` is true | See below. |
| `warnings` | array | yes | Empty when there are none. |
| `generated_at` | ISO 8601 UTC | yes | When the result was produced. |

#### explanation

| Field | Type | Description |
|---|---|---|
| `method` | string | SHAP (tree explainer). |
| `explained_output` | string | Always `risk_score`. The factors explain this number, not an individual class probability. |
| `unit` | string | `probability`. Contributions are in the same units as `risk_score`. |
| `base_value` | number | The model's average `risk_score` over the training data. |
| `top_factors` | array | At most `top_k` entries, sorted by absolute contribution, descending. |
| `top_factors[].feature` | string | Feature name from the manifest. The ML service returns keys only, never user-facing text. |
| `top_factors[].value` | number or null | The value the model saw for this feature (before imputation, so null stays null). |
| `top_factors[].contribution` | number | Signed contribution to `risk_score`. |
| `top_factors[].direction` | enum | `INCREASES_RISK` if above 0, `DECREASES_RISK` if below 0, `NEUTRAL` if 0. |
| `other_contribution` | number | Combined contribution of all features not listed in `top_factors`. |

#### warnings

| Code | Extra fields | Meaning | Server expected behaviour |
|---|---|---|---|
| `IMPUTED` | `feature` | A null value was replaced using the training-time imputation. | Recorded. Optionally lower confidence. |
| `OUT_OF_TRAINING_RANGE` | `feature` | The value falls outside the range seen in training. The result is less reliable. | Recorded and flag the assessment for review. |

**Invariants** (the ML service guarantees these, and Spring's contract tests check them):

1. `base_value + Σ top_factors[].contribution + other_contribution = risk_score` (±0.001).
2. `probabilities` has exactly the classes the model was trained on.
3. `top_factors` is sorted by absolute contribution, descending.
4. Identical requests to the same `model_sha256` return identical results.

**Response body**

```json
{
  "request_id": "7c1e0a52-5f1b-4c0e-9d6a-3f2b8a1d9e10",
  "model_version": "rf-2026.12.1",
  "artifact_sha256": "9f2c…",
  "feature_schema_version": "1.0",
  "risk_class": "MEDIUM",
  "probabilities": { "LOW": 0.28, "MEDIUM": 0.55, "HIGH": 0.17 },
  "risk_score": 0.445,
  "explanation": {
    "method": "SHAP",
    "explained_output": "risk_score",
    "unit": "probability",
    "base_value": 0.41,
    "top_factors": [
      { "feature": "revenue_cv", "value": 0.21, "contribution": -0.06, "direction": "DECREASES_RISK" },
      { "feature": "verified_txn_ratio", "value": 0.58, "contribution": 0.04, "direction": "INCREASES_RISK" }
    ],
    "other_contribution": 0.055
  },
  "warnings": [ { "code": "IMPUTED", "feature": "on_time_repayment_ratio" } ],
  "generated_at": "2026-12-04T06:00:01Z"
}
```

### GET /v1/model

Describes the model currently loaded. It does no scoring. Spring fetches it at startup, after any deployment, and when the admin console opens the model page, and may cache it until `artifact_sha256` changes.

**Response (200)**

| Field | Type | Description |
|---|---|---|
| `model_version` | string | Human-readable version, e.g. `rf-2026.12.1`. |
| `artifact_sha256` | string | SHA-256 of the model artefact loaded. Same value returned by `/v1/assess`. |
| `trained_at` | ISO 8601 UTC | When training finished. |
| `feature_schema_version` | string | The schema version this model was trained on. |
| `supported_schema_versions` | array of string | Schema versions the service accepts in `/v1/assess`. |
| `classes` | array of string | The classes, in the order used for `probabilities`. |
| `features` | array | One entry per model input: `name`, `type`, `nullable`, `min`, `max` (where applicable) and `training_range`. Generated from `feature_schema.json`, never handwritten. |
| `explanation` | object | `method` and `unit`, matching the `/assess` response. |
| `metrics` | object | `macro_f1` and `evaluated_on`. |

**Response body**

```json
{
  "model_version": "rf-2026.12.1",
  "feature_schema_version": "1.0",
  "supported_schema_versions": ["1.0"],
  "classes": ["LOW", "MEDIUM", "HIGH"],
  "features": [
    { "name": "history_days", "type": "integer", "nullable": false, "min": 0, "training_range": [30, 540] }
  ],
  "explanation": { "method": "SHAP", "unit": "probability" },
  "metrics": { "macro_f1": 0.81, "evaluated_on": "synthetic-test-2026-12" },
  "trained_at": "2026-12-01T10:00:00Z",
  "artifact_sha256": "9f2c…"
}
```

**Rules**

1. `features` and `supported_schema_versions` come from the same manifest file the validator uses, so they cannot drift from what `/assess` enforces.
2. `metrics.evaluated_on` always names the dataset. For this prototype that is a synthetic test set, and the admin console and project report must say so.
3. The response is the same for every caller until the model changes.
4. Returns 503 `MODEL_NOT_LOADED` if no model is loaded.

### GET /v1/health

Tells monitoring and Spring whether the service can score right now. It is cheap, needs no authentication, and returns no data about models or traders beyond the fields below.

**Response body**

```json
{
  "status": "ok",
  "model_loaded": true,
  "model_version": "rf-2026.12.1",
  "uptime_seconds": 86412
}
```

| Field | Type | Description |
|---|---|---|
| `status` | enum | `ok` when the service can score, `unavailable` when it cannot. |
| `model_loaded` | boolean | Whether a model is loaded and verified. |
| `model_version` | string or null | Null when no model is loaded. |
| `uptime_seconds` | integer | Time since the process started. |

**Rules**

1. Returns 200 when `status` is `ok` and 503 otherwise, with the same body, so the Docker health check can use the status code alone.
2. `/v1/health` is for "can you score?", while `/v1/model` is for "what are you?". Spring checks health before sending a batch of jobs, and model info only on startup or when it changes.

---

## 6. Errors and Retries

### 6.1 Error response format

Every non-2xx response from the ML service has the same body:

```json
{
  "request_id": "7c1e0a52-5f1b-4c0e-9d6a-3f2b8a1d9e10",
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "One or more features are invalid.",
    "details": [
      { "feature": "revenue_cv", "issue": "ABOVE_MAX", "detail": "value 7.2 exceeds maximum 5" },
      { "feature": "history_days", "issue": "NULL_NOT_ALLOWED", "detail": "feature is not nullable" }
    ]
  }
}
```

| Field | Description |
|---|---|
| `request_id` | Echo of the request's ID, or null if the request could not be parsed. |
| `error.code` | Stable machine-readable code from the table below. Spring branches on this, never on `message`. |
| `error.message` | Short English text for logs. Never shown to users. |
| `error.details` | Present for validation errors only. One entry per problem, so all problems are reported at once. |

Validation `issue` values: `MISSING`, `UNKNOWN_FEATURE`, `NULL_NOT_ALLOWED`, `WRONG_TYPE`, `BELOW_MIN`, `ABOVE_MAX`.

### 6.2 Status codes

| HTTP | `error.code` | When | Retry? |
|---|---|---|---|
| 400 | `MALFORMED_REQUEST` | Body is not valid JSON, or a required top-level field is missing | No |
| 401 | `UNAUTHORIZED` | `X-Service-Key` is missing or wrong | No |
| 422 | `VALIDATION_FAILED` | Features fail the manifest checks | No |
| 422 | `UNSUPPORTED_SCHEMA_VERSION` | `feature_schema_version` is not in `supported_schema_versions` | No |
| 500 | `INTERNAL_ERROR` | Unexpected failure in the service | Yes |
| 503 | `MODEL_NOT_LOADED` | No verified model is available | Yes |
| 503 | `SERVICE_UNAVAILABLE` | Service is starting up, reloading or shutting down | Yes |

Out-of-range values are not errors. A value inside the type limits but outside `training_range` produces an `OUT_OF_TRAINING_RANGE` warning in a normal 200 response.

### 6.3 What each failure means for the Server

- **4xx** means Spring's request was wrong. It is a bug or a version mismatch on our side, not a temporary condition. Retrying the same request will fail the same way. Spring marks the job `FAILED`, logs the full error body, and raises an admin alert.
- **5xx, timeouts and connection failures** mean the ML service is unavailable. The same request may succeed later, so these are retried.
- Server must not treat a 4xx as "trader is high risk" or any other score. A failure produces no result at all.

### 6.4 Retry policy (Server)

Scoring runs in a background job (not in a user request), so retries never make a trader or lender wait.

| Setting | Value |
|---|---|
| Per-call timeout | 10 s for `/v1/assess`, 5 s for `/v1/model` and `/v1/health` |
| Immediate retries within a job | 5, after 2 s and 4 s |
| After those fail | Leave the profile flagged for reassessment. The scheduler tries again every 15 minutes. |
| Maximum attempts per reassessment | 5 |
| After the maximum | Mark the job `FAILED` and alert an admin. No further automatic retries until a new trigger arrives. |

Retrying is always safe, because `/assess` does not store or change anything. Spring reuses the same `request_id` for all attempts of one reassessment, so log lines from every attempt can be correlated.

### 6.5 Stale assessments

When scoring fails or cannot happen (UC-05, alternative flow 3a):

1. Spring keeps the previous assessment and does not delete or overwrite it.
2. It marks the assessment `stale = true` and records `stale_since`.
3. Everywhere the assessment is shown (trader view, lender portal, API), Spring shows its age or the stale marker.
4. When a retry succeeds, Spring stores the new assessment as the latest, clears the stale flag, and keeps the old one in history.
5. If a trader has never been scored, Spring shows "assessment pending", not an empty or default risk class.

### 6.6 Compatibility check at startup

Before sending any `/assess` request, Spring calls `/v1/model` and checks that:

1. its own `feature_schema_version` is in `supported_schema_versions`, and
2. every feature in the manifest that Spring computes is present in the model's `features` list.

If either check fails, Spring does not send scoring requests, raises an admin alert, and treats reassessments as failed until the mismatch is fixed. This catches a deployment mismatch immediately instead of after a pile of 422 errors.

Spring also compares `artifact_sha256` with its cached copy. If it changed, Spring refreshes its cache and the admin console shows the new model.

### 6.7 Service-side behaviour

1. Validation errors report every problem found, not just the first.
2. Logs contain request_id, status, model version and timing only, never feature values.
3. If the model fails its checksum at load, the service does not serve it. It keeps the previous model if there is one, otherwise it returns 503 `MODEL_NOT_LOADED`.
4. During a model reload the service finishes in-flight requests on the old model and switches to the new one only after it has loaded and passed its checksum, so no request sees a half-loaded model.

---

## 7. Behavioral Guarantees

### 7.1 Reproducibility

1. The same `artifact_sha256` and the same features always produce the same `risk_class`, `probabilities`, `risk_score` and `explanation`. The service holds no state between calls, uses no randomness at prediction time, and never reads its own clock to compute anything. Only `generated_at` varies.
2. All numbers in a response are rounded to 4 decimal places. The ±0.001 tolerance on the invariants in 4.1 absorbs the rounding.
3. `as_of` is informational. The service does not use it in any calculation. Spring owns time: it chooses `as_of`, applies it when computing features, and stores it with the assessment so the result can be reproduced later.
4. Because of 1, Spring may safely retry and may cache a result keyed by `(artifact_sha256, features)`.

### 7.2 Missing values and imputation

1. Imputation belongs to the model artefact. The rules, such as the median per feature and which features get a missing-indicator column, are stored inside the artefact and recorded in the manifest under `imputation`. Spring never imputes.
2. A null in a nullable feature is imputed, and the response carries an `IMPUTED` warning for that feature.
3. Missing-indicator columns are an internal detail of the model. They never appear in `features` or `top_factors`. Their SHAP contribution is added to the contribution of the parent feature, so every `top_factors[].feature` is a name from the manifest.
4. In `top_factors[].value`, a feature that was null is reported as null, not as the imputed number.
5. A null in a non-nullable feature is a validation error, never imputed.

### 7.3 Out-of-range values

1. Every feature has hard limits (`min`, `max`) in the manifest. A value outside them is rejected with 422.
2. Every feature also has a `training_range`. A value inside the hard limits but outside the training range is scored normally, with an `OUT_OF_TRAINING_RANGE` warning.
3. The service never clips, rescales or otherwise changes an input value. What Spring sends is what the model sees (apart from the imputation in 6.2).
4. Spring's response to the warning: record it with the assessment, and let the confidence calculation take it into account if the team chooses.

### 7.4 Security and privacy guarantees

1. The ML service is reachable only on the internal network. It is not exposed to the internet or to any browser.
2. Every endpoint except `/v1/health` requires the `X-Service-Key` header. The key is stored in configuration or a secret store, never in code or in the repository. Rotating it means updating both services together.
3. The ML service stores no requests, features or results, anywhere, including logs. The only exception is anonymous operational counters such as request counts and timings.
4. The service never sees direct identifiers.
5. The ML service has no database credentials and no outbound connection to anything except the model store.

### 7.4 Deprecation

Deprecated fields, endpoints or codes stay for at least one full sprint after being announced, and are marked in this document with the version that will remove them. No removal without a documented replacement.

---

## 8. Testing

### 8.1 Contract tests (shape)

Both teams test against the same machine-readable description of the API, an OpenAPI file (`mlservice.openapi.yaml`) kept in the shared repository.

| Side | Test | Checks |
|---|---|---|
| ML service | Response conforms to the schema | Every field in every response (including errors) matches the OpenAPI file |
| ML service | Validation behaviour | Each issue value in 5.1 is produced by a request that triggers it |
| Server | Request builder | Requests Spring creates validate against the OpenAPI file and the manifest |
| Server | Response parser | Spring correctly parses recorded sample responses, including ones with unknown fields and unknown warning codes |

Real example responses are saved as JSON files in the repository (`/contract/examples/`), and both teams' tests read them. If the example files and the code disagree, the build fails.

### 8.2 Golden tests

Shape tests cannot catch the dangerous failure, where Spring and the model both agree on the shape but disagree on what a feature means.

1. Make a small set of fixture traders (8–12), each a fixed list of transactions, obligations and a profile, stored as files in the repository. Chosen to cover:
   - a normal trader with a long history
   - a trader with exactly the minimum history (30 days, 20 transactions)
   - a trader with no repayments due (forces `on_time_repayment_ratio` to null)
   - a trader with zero revenue in some periods
   - a trader with one huge outlier month (tests the CV cap)
   - a trader with mostly cash and one with mostly M-PESA
   - a trader with voided and flagged records (tests what counts as valid)
   - a trader whose history crosses a month-end and the Nairobi day boundary
2. For each fixture, store the expected feature vector (all manifest features, with null where expected) and a fixed `as_of`.
3. Spring test: run the feature builder on each fixture and compare to the expected vector, with a small tolerance (for example 1e-6).
4. Training-side test: run the data generator and training feature code on the same fixtures and compare to the same expected vectors.
5. Both tests read the same files. If the Spring code and the Python code ever diverge on a definition, one of them fails immediately.
6. Expected outputs: for the active model, also store the expected `risk_class` and `probabilities` for each fixture's feature vector. The ML service's tests check them. These need updating whenever a model changes, which is deliberate: a model change should always be a visible event.

### 8.3 Invariant tests (the ML service)

Run on every fixture and on a few hundred randomly generated valid feature vectors:

1. `probabilities` sums to 1 (±0.001) and has exactly the model's classes.
2. `risk_class` is the class with the highest probability, ties going to the higher-risk class.
3. `risk_score` = 0.5 × P(MEDIUM) + P(HIGH) (±0.001).
4. `base_value + Σ contribution + other_contribution = risk_score` (±0.001).
5. `top_factors` is sorted by absolute contribution and has at most `top_k` entries.
6. Every `top_factors[].feature` is in the manifest, never a missing-indicator column.
7. The same request twice gives identical output apart from `generated_at`.
8. A feature that was null produces an `IMPUTED` warning, and a feature outside its `training_range` produces `OUT_OF_TRAINING_RANGE`.
9. A value outside `min` or `max` returns 422 and no result.

### 8.4 Behaviour tests (Spring Boot Server)

Using a stubbed ML service (a small fake that returns canned responses and errors):

| Scenario | Expected Spring behaviour |
|---|---|
| ML returns 503 | Retries per the set retries attempts above, keeps the previous assessment, marks it stale |
| ML times out | Same as 503 |
| ML returns 422 | No retry. Job marked `FAILED`. Admin alert raised. |
| ML returns 401 | No retry. Admin alert raised. |
| Response has an unknown field and an unknown warning code | Parsed without error |
| Response fails the sum invariant | Treated as a failed call, not stored |
| `/v1/model` lists a schema version Spring does not send | Scoring stops, admin alert raised (5.6) |
| `artifact_sha256` changes between calls | Spring refreshes its cache and records the new version |
| Trader never scored and ML is down | UI data shows "assessment pending", not a default class |
| Consent absent or expired | Spring never calls the ML service for display purposes and never exposes the assessment (BR-06) |

### 8.7 When tests run

| Test group | When |
|---|---|
| Contract, golden, invariant, behaviour | Every pull request, in CI (GitHub Actions) |
| Load and security checks | Before each sprint demo |

### 8.8 Who owns what

| Item | Owner |
|---|---|
| OpenAPI file and example responses | ML service developer |
| Feature manifest and fixture traders | Both, with Spring as the keeper of the feature code |
| Golden feature vectors | Spring developer writes them. The ML side checks them. |
| Golden model outputs | ML service developer |
| Spring behaviour tests and the stubbed ML service | Spring developer |

---

## Prediction and Explanation Semantics

### Classes and risk class

The classes are ordered LOW < MEDIUM < HIGH. `risk_class` MUST be the class with the highest probability. If two classes tie, return the higher-risk class.

### risk_score

`risk_score = 0.5 × P(MEDIUM) + 1.0 × P(HIGH)`, a number in [0, 1]. It collapses the ordered classes into one value so that "increases risk" has one meaning for every class. It is the quantity that is explained.

### Explanation

- **Method:** SHAP values in the units of `risk_score` (not log-odds). Because `risk_score` is a linear combination of class probabilities, its attribution is 0.5 × SHAP(MEDIUM) + 1.0 × SHAP(HIGH) when using per-class probability outputs.
- **Additivity:** `base_value + Σ contribution(all features) ≈ risk_score` within an absolute tolerance of 0.01.
- **top_factors:** the `top_k` features with the largest absolute contribution, sorted by absolute contribution descending, ties broken alphabetically by feature name. Features whose absolute contribution is below 1e-4 MUST be left out.
- **other_contribution:** the sum of the contributions of the features not listed, so the additivity identity can be checked from the response.
- **direction:** `INCREASES_RISK` if contribution > 0, `DECREASES_RISK` if < 0.
- **value:** the feature value as received (after imputation, report the imputed value used and add the `IMPUTED` warning).
- **No prose.** Plain-language wording is produced by the backend.

The backend relies only on the sign and rank of contributions, not their magnitude.

---

## 9. Glossary

| Term | Meaning |
|---|---|
| Feature | A number computed from a trader's records, used as model input |
| Feature vector | The full set of features for one trader at one `as_of` |
| Manifest | `feature_schema.json`, the written definition of every feature |
| Imputation | Replacing a null with a training-time default |
| Artefact | The saved model file |
| SHAP | The method that splits a prediction into per-feature contributions |
| Golden test | A test with fixed inputs and stored expected outputs |
| Stale | An assessment kept because a fresh one could not be produced |
