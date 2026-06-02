# dbt Enpal Assessment — Pipedrive Sales Pipeline Analytics

## Overview

This project builds a modular dbt analytics layer on top of raw Pipedrive CRM data loaded into a local Postgres instance. The goal was to deliver the required `rep_sales_funnel_monthly` reporting model while building a full, production-grade pipeline that answers the deeper questions the funnel table alone would raise.

---

## Setup

1. Install and launch Docker Desktop.
2. Fork and clone this repo, then run `docker compose up` from the project root.
3. Connect to the local Postgres database:
   ```
   Host: localhost  |  User: admin  |  Password: admin  |  Port: 5432
   ```
4. Install dependencies:
   ```bash
   pip install dbt-core dbt-postgres
   # or, if using uv:
   uv run dbt debug --profiles-dir .
   ```
5. Run the full pipeline:
   ```bash
   uv run dbt build --profiles-dir .
   ```

All models are built into the `public_pipedrive_analytics` schema.

---

## Architecture

The project follows a standard three-layer dbt structure:

```
sources (raw Postgres tables)
    ↓
staging/   — views: rename columns, cast types, document sources
    ↓
intermediate/  — tables: complex transformations, reusable grain models
    ↓
reporting/     — tables: final consumer-facing models
```

**Why three layers?**
Each layer has a single responsibility. Staging creates a stable contract with the source — if a raw column is renamed, only the staging model needs to change. Intermediate isolates complex logic (the EAV pivot, deal lifecycle summary) so it can be reused and tested independently. Reporting models are intentionally thin, reading like "select these columns from this clean table."

**Materialization decisions:**
Staging models are `views` (no storage cost, always fresh). Intermediate models are `tables` because `int_deal_monthly_snapshot` is referenced by four downstream models — as a view it would re-execute the expensive cross-join four times per `dbt run`. Reporting models are `tables` for query performance.

---

## Source Data

Six raw tables from a Pipedrive CRM export:

| Table | Description |
|---|---|
| `deal_changes` | EAV event log — one row per field change on a deal. Core source. |
| `stages` | Lookup: 9 funnel stages from Lead Generation to Renewal/Expansion. |
| `users` | Salespeople. Used for ownership attribution. |
| `fields` | Field metadata including JSONB enum options for stage_id and lost_reason. |
| `activity` | Activities (calls, emails) logged against deals. |
| `activity_types` | Reference for activity type names. |

The `deal_changes` table uses an **EAV (Entity-Attribute-Value)** pattern: instead of one wide row per deal, it stores one row per field change. Each row records which deal changed, which field changed, and what the new value was. This design is flexible for Pipedrive's extensible field model but requires pivot logic to produce analytics-ready output — which is the core job of `int_deal_monthly_snapshot`.

---

## Models

### Staging (`models/staging/`)

| Model | Description |
|---|---|
| `stg_deal_changes` | Typed, renamed event log. Renames `change_time → changed_at`, `changed_field_key → field_key`. |
| `stg_stages` | Stage lookup. |
| `stg_users` | User/salesperson reference. |
| `stg_fields` | Unpacks `field_value_options` JSONB into one row per `(field_key, option_id, label)`. Replaces hardcoded CASE statements across the project — label changes in Pipedrive propagate automatically. |
| `stg_activity` | Activities, deduplicated on `activity_id` (source data quality issue). |
| `stg_activity_types` | Activity type reference. |

### Intermediate (`models/intermediate/`)

**`int_deal_monthly_snapshot`**
The core transformation model. Resolves the EAV event log into a point-in-time snapshot: one row per deal × calendar month, showing the deal's stage and owner as of the last second of that month. Uses `generate_series` for a self-updating date spine and `DISTINCT ON` for efficient latest-value-as-of resolution. Both `is_churned` (carries forward from loss month) and `is_lost_this_month` (fires once) are exposed to support different analysis patterns.

**`int_deal_summary`**
One row per deal. Captures the full lifecycle: creation date, final stage, lost reason, owner, days in pipeline, stages touched, and `all_lost_reasons_history` (a `string_agg` of all lost reasons in chronological order, useful for deals re-opened and re-closed multiple times).

### Reporting (`models/reporting/`)

**`rep_sales_funnel_monthly`** *(required by assessment)*
Monthly funnel counts per stage. `deals_count` = active non-churned deals at each stage at month-end. `funnel_step` uses `concat('Step ', stage_id)` to avoid a brittle nine-branch CASE statement. Steps 2.1 and 3.1 are derived from the activity table — see data findings below.

**`rep_deal_status_monthly`**
Dashboard-ready pivot of deal lifecycle. One row per deal × month. Null owner → `'Unassigned'`, null stage → `'Registered – Awaiting Stage Assignment'`. Lost reason is carried forward across all churned months (not just the month of loss) so dashboard filters work correctly. The strict point-in-time version is in `int_deal_monthly_snapshot`.

**`rep_stage_movement_monthly`**
Tracks deal flow between stages. Per month × stage: how many deals are new to the funnel, stayed in the same stage, or moved in from another stage. Also surfaces how many deals were lost from each stage that month. High "stayed" counts signal pipeline stalling; "moved_in" shows stage progression velocity.

**`rep_stage_funnel_analysis`**
Drop-off analysis. For each combination of lost month × final stage × lost reason: count of deals lost, average days in pipeline, percentage of monthly losses, and a cumulative running total. `is_duplicate_entry` flags "Duplicate Entry" losses separately, with `deals_lost_excl_duplicates` and `pct_of_monthly_losses_excl_duplicates` for cleaner signals. See data findings for the caveat on duplicate verification.

**`rep_salesperson_performance`**
Monthly scorecard per rep: pipeline size, deals lost, deals reaching Closing (stage 6), deals won (stage 9), `total_deals_worked` (all-time deals ever assigned, even if later transferred), `conversion_rate_pct`, `avg_days_to_loss`, `avg_days_to_win`, and all-time coaching signals (`most_common_lost_stage`, `most_common_lost_reason`).

---

## Data Findings

### 1. Low overlap between activity and deal_changes

The `activity` table contains ~1,000 rows but the `deal_changes` table covers hundreds of deals across a 12+ month window. Cross-referencing `deal_id` between the two tables shows that most deals have zero corresponding activity records.

**Impact on Steps 2.1 and 3.1:** The funnel requires "Sales Call 1" (step 2.1) and "Sales Call 2" (step 3.1), which are not present in `deal_changes` and must be inferred from completed activities while a deal is in stages 2 and 3 respectively. Due to low coverage, these counts are materially understated. The modelling logic is correct — the limitation is at source.

**Hypothesis:** Activity logging was not consistently maintained in Pipedrive during this period, or the activity export covers a different date range than deal_changes.

**Recommended action:** Confirm with source engineering whether activity logging was mandatory during the data window, and audit the Pipedrive API connection for completeness.

### 2. Deals skip funnel stages routinely

Many deals jump from stage 2 to stage 5, or stage 1 to stage 4, without passing through intermediate stages. This is expected in solar energy sales (warm referrals may enter late in the funnel) but means conversion rates between adjacent stages cannot be calculated from this data without making assumptions.

### 3. Some deals have multiple lost_reason events

The data contains deals with more than one `lost_reason` event — indicating they were re-opened and re-closed, or the API wrote the event twice. Both intermediate models deduplicate to the most recent lost_reason event per deal (or per deal × month in the snapshot). The `all_lost_reasons_history` column in `int_deal_summary` preserves the full sequence.

### 4. Duplicate Entry as a lost reason cannot be verified

Deals marked as lost with reason "Duplicate Entry" are flagged in `rep_stage_funnel_analysis` via `is_duplicate_entry`. However, without customer-level identifiers (customer ID, email, address), it is not possible to confirm whether these deals are genuine duplicates or mislabelled. These losses should be excluded from performance metrics until verified against a customer reference table.

### 5. No explicit "won" event

There is no `status = won` event in `deal_changes`. Stage 9 (Renewal/Expansion) is used as the "won" proxy throughout. This is documented as an assumption across all models.

---

## Tests

Six singular tests in `tests/`, each designed to catch silent data quality issues:

| Test | What it catches |
|---|---|
| `assert_rep_deal_status_monthly_unique_grain` | Duplicate `deal_id + reporting_month` pairs — would silently double-count KPIs |
| `assert_lost_deals_have_final_stage` | Lost deals with no stage — would be invisible in drop-off analysis |
| `assert_stage_ids_within_range` | Stage values outside 1–9 — would produce null stage names in all reporting |
| `assert_lost_reason_values_known` | Unknown lost reason codes — would produce null labels if Pipedrive adds new reasons |
| `assert_no_stage_change_before_deal_created` | Events before `add_time` — would corrupt the date spine and pipeline age metrics |
| `assert_stages_match_field_options` | Divergence between `stages` table and `fields.field_value_options` — catches new stages added to only one source |

Schema tests (`not_null`, `unique`, `accepted_values`) are also defined for every model in the `_staging.yml`, `_intermediate.yml`, and `_reporting.yml` files.

---

## Macros

Three macros in `macros/` abstract Postgres-specific SQL patterns so the models compile correctly on any dbt-supported warehouse (Snowflake, BigQuery, Redshift) without code changes.

| Macro | Postgres pattern replaced | Why it matters |
|---|---|---|
| `last_record_per_group` | `DISTINCT ON (...)` | Not available outside Postgres — replaced with `ROW_NUMBER()` on other adapters |
| `generate_monthly_spine` | `generate_series(start, end, '1 month')` | Not available on Snowflake/BigQuery — replaced with dialect-specific equivalents |
| `end_of_month_ts` | `month + interval '1 month - 1 second'` | Interval syntax varies by warehouse |

**How to use macros when writing SQL in DBeaver:**
When writing and testing SQL directly in DBeaver, write plain Postgres SQL (using `DISTINCT ON`, `generate_series`, etc.) to validate logic. Once the logic is confirmed, replace the dialect-specific patterns with the corresponding macros when adding the model to the dbt project. The compiled output of any dbt model (pure Postgres SQL with all macros resolved) is available at:
```
target/compiled/enpal_assessment_project/models/<layer>/<model_name>.sql
```
Run `uv run dbt compile --profiles-dir .` to generate or refresh these files.

---

## Why the additional models?

The assessment required `rep_sales_funnel_monthly` (monthly deal counts per funnel stage). Delivering only that table would immediately raise follow-up questions from any stakeholder:

- *Which stages are we actually losing deals at, and why?* → `rep_stage_funnel_analysis`
- *Which salespeople are performing well, and where do they struggle?* → `rep_salesperson_performance`
- *Are deals moving through the funnel, or stalling?* → `rep_stage_movement_monthly`
- *For any given deal, what was its status each month?* → `rep_deal_status_monthly`

Rather than deliver a single number and wait for the questions, these models provide the analytical foundation to act on the funnel data immediately.
