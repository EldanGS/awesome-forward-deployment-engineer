# Domain 3: Data Integration and Pipelines

Weight: **15%** of the mock exam. Core question: *How do I turn the customer's real data into a trustworthy model of their world?*

Most FDE engagements are data engagements wearing a different label. The agent, the dashboard and the workflow app all fail if the underlying data is late, duplicated, mislabeled or inaccessible. The FDE's job is to get access to messy enterprise sources, land them reliably, model them into the business objects people actually reason about and prove that the result can be trusted.

## Learning objectives

- [ ] Inventory a customer's data landscape and choose an access pattern for each source.
- [ ] Choose between ETL and ELT, batch and streaming, and between DuckDB, Polars, Spark and a warehouse for a given workload.
- [ ] Build a layered transformation project (raw, staging, intermediate, marts) with dbt, including incremental models and tests.
- [ ] Handle the classic messy-data problems: duplicates, late-arriving records, slowly changing dimensions, inconsistent identifiers and broken encodings.
- [ ] Resolve entities across systems and keep an auditable crosswalk.
- [ ] Explain ontologies and semantic layers and model objects, links and actions for an operational use case.
- [ ] Define data quality checks and data contracts, and report data quality to the customer.
- [ ] Prepare unstructured documents for AI use with metadata and permissions preserved.

## Core concepts

### The enterprise data reality

| Source type | Common examples | Typical access pattern | Usual pain |
| --- | --- | --- | --- |
| Transactional database | ERP, MES, core banking, EHR | Read replica, change data capture, nightly export | No access to production; schema undocumented |
| SaaS application | CRM, ticketing, HR | Vendor API, managed connector | Rate limits, pagination, API quirks |
| File drops | SFTP, S3 or Blob buckets, email attachments | Scheduled pull with checksum and manifest | Schema drift, partial files, encodings |
| Spreadsheets | Planning sheets, trackers, "the master file" | Shared drive sync, upload UI | Merged cells, manual edits, hidden logic |
| Documents | Contracts, SOPs, reports, scanned PDFs | Document store API, file share crawl | OCR quality, permissions, versioning |
| Mainframe and legacy | Fixed-width extracts, EBCDIC files | Batch extract via an intermediary team | Long lead times, copybook interpretation |
| Streams and sensors | Telemetry, IoT, logs | Message bus subscription | Volume, ordering, clock skew |

Start every engagement with a **source inventory**: system, owner, access path, refresh frequency, volume, sensitivity, known quality issues, and the person who can explain the weird columns.

### ETL, ELT and where computation runs

| Choice | Prefer when | Watch for |
| --- | --- | --- |
| ELT (load raw, transform in the warehouse or lakehouse) | A capable warehouse exists; you want raw history and replayability | Cost of storing and scanning raw data; sensitive fields landed unmasked |
| ETL (transform before loading) | Data must be filtered or masked before it leaves a boundary; target is constrained | Lost raw history; harder to reprocess |
| Batch | Decisions are daily or hourly; sources export in batches | Freshness expectations creeping toward real time |
| Streaming or CDC | Operational decisions within minutes; source supports CDC | Operational cost, ordering, exactly-once semantics |

### Choosing a compute engine

| Engine | Sweet spot | Notes for the field |
| --- | --- | --- |
| DuckDB | Single machine, up to hundreds of gigabytes, fast iteration | Runs anywhere including air-gapped laptops; reads CSV, Parquet, JSON directly |
| Polars | DataFrame transformations in Python on one machine | Lazy execution, fast, good for custom parsing |
| Apache Spark | Many terabytes, existing Databricks or Hadoop estate | Heavy to operate; use when data size or the customer's platform demands it |
| Customer warehouse (Snowflake, BigQuery, Synapse, Redshift) | Data already lives there; security prefers it stays | Respect their cost controls and naming conventions |
| Postgres | Small operational marts and app backends | Do not turn it into an analytics warehouse by accident |

A field rule: **prototype in DuckDB, deploy where the customer's data and security team want it.** dbt adapters make the move mostly a configuration change.

### Layered modeling

| Layer | Also called | Contents | Rules |
| --- | --- | --- | --- |
| Raw | Landing, bronze | Exact copy of source plus load metadata | Never edited; append only; keep source file name and load time |
| Staging | Silver (part) | One model per source table: renamed, typed, deduplicated | No joins across sources; no business logic |
| Intermediate | Silver (part) | Joins, entity resolution, reusable business logic | Named for what they do, not where they come from |
| Marts | Gold | Business entities and metrics for consumers | Stable contracts; documented; tested |

A minimal dbt staging model and its tests:

```sql
-- models/staging/erp_a/stg_erp_a__purchase_orders.sql
with source as (
    select * from {{ source('erp_a', 'purchase_orders') }}
),
renamed as (
    select
        cast(po_no as varchar)                     as purchase_order_id,
        upper(trim(vendor_code))                   as supplier_source_id,
        try_cast(order_dt as date)                 as ordered_on,
        try_cast(replace(amount, ',', '') as decimal(18, 2)) as amount_usd,
        _loaded_at,
        row_number() over (
            partition by po_no order by _loaded_at desc
        ) as _row_rank
    from source
)
select * exclude (_row_rank) from renamed where _row_rank = 1
```

```yaml
# models/staging/erp_a/_erp_a__models.yml
models:
  - name: stg_erp_a__purchase_orders
    columns:
      - name: purchase_order_id
        data_tests: [unique, not_null]
      - name: supplier_source_id
        data_tests:
          - not_null
          - relationships:
              to: ref('stg_erp_a__suppliers')
              field: supplier_source_id
      - name: amount_usd
        data_tests: [not_null]
```

### Messy-data problems and standard fixes

| Problem | Symptom | Standard fix |
| --- | --- | --- |
| Duplicates from re-sent files | Counts double after a reload | Deduplicate on a natural key plus latest load time; make loads idempotent |
| Late-arriving records | Yesterday's totals change today | Incremental models with a lookback window; restate recent partitions |
| Slowly changing attributes | A supplier's region changes and history rewrites itself | Snapshots (SCD Type 2) with valid-from and valid-to |
| Inconsistent identifiers | Same supplier is `ACME CORP`, `Acme Corporation` and `V-10023` | Entity resolution with a reviewed crosswalk table |
| Mixed types and formats | Dates as `03/04/25`, amounts with currency symbols | Typed staging with `try_cast`; quarantine rows that fail |
| Encodings | Mojibake in names, broken CSV quoting | Detect encoding at load; enforce UTF-8 in raw-to-staging |
| Hidden business logic | Excel formulas or tribal rules | Interview the owner; encode the rule in one intermediate model with a test |
| Time zones | Events out of order across plants | Store UTC plus source time zone; convert at the mart |

The [awesome-falsehood](https://github.com/kdeldycke/awesome-falsehood) list is a good reminder of how many assumptions about names, addresses, time and money are wrong.

### Entity resolution

Entity resolution decides which records across systems refer to the same real-world thing.

1. **Normalize**: case, whitespace, punctuation, legal suffixes, address formats.
2. **Block**: limit comparisons to plausible candidates (same postal code, same tax ID prefix).
3. **Match**: deterministic rules first (exact tax ID), then fuzzy scores (name similarity, address distance). An LLM can adjudicate ambiguous pairs, but log its decisions.
4. **Review**: send low-confidence matches to a human queue owned by the customer.
5. **Persist**: a crosswalk table mapping every source ID to a stable canonical ID, with match method, score, reviewer and timestamp.

Never silently merge. A wrong merge corrupts every downstream metric and is hard to undo.

### Ontologies and semantic layers

A **semantic layer** defines metrics and dimensions once so every consumer computes "on-time delivery rate" the same way. An **ontology** goes further: it models the operational world as **objects** (Supplier, PurchaseOrder, Shipment), **properties**, **links** (a Shipment fulfills a PurchaseOrder) and **actions** (expedite a shipment, change a supplier status) with permissions. Palantir Foundry's Ontology is the best-known commercial example; dbt's semantic layer and Cube cover the metrics side in open tooling.

| Concept | Why an FDE cares |
| --- | --- |
| Objects map to how users talk | Users and agents query "late shipments for Supplier X", not table joins |
| Links make traversal cheap | Agents can follow relationships as tools instead of writing SQL |
| Actions encode allowed changes | Writes go through validated, permissioned, audited operations |
| Shared definitions | Ends metric arguments between departments |

For AI agents, the ontology is the tool surface: each object type becomes a read tool, each action becomes a write tool with its own guardrails.

### Data quality and contracts

| Dimension | Example check |
| --- | --- |
| Completeness | Less than 1% of shipments missing a carrier |
| Uniqueness | One row per purchase order ID |
| Validity | Dates within plausible range; status in an allowed set |
| Consistency | Sum of line amounts equals header amount within tolerance |
| Timeliness | Latest file landed less than 26 hours ago |
| Accuracy | Sample of 50 records matches the source screen |

A **data contract** is an agreement with a source owner about schema, semantics, freshness and quality, with a named contact when it breaks. Contracts turn "the pipeline broke" into "the upstream export changed without notice," which is a conversation the customer can fix.

Report quality to the customer in their terms: "3% of receipts cannot be matched to a purchase order; 80% of those come from Plant 4's manual entries."

### Unstructured data for AI

When documents feed retrieval or agents, preserve:

- **Source and version**: document ID, version, last modified, URL back to the original.
- **Structure**: headings, tables and page numbers, so answers can cite precisely.
- **Permissions**: the access control list at ingestion, enforced again at query time.
- **Lineage**: which parser and chunking settings produced each chunk.

Treat document parsing as a pipeline with tests (page counts, table extraction checks) rather than a one-off script.

## Patterns and anti-patterns

| Pattern | Why it works |
| --- | --- |
| Land raw, transform later | Lets you reprocess when you discover a new rule |
| Idempotent loads keyed on file or batch ID | Re-running a job never double counts |
| Quarantine bad rows instead of failing the whole load | Keeps good data flowing and gives the owner a fix list |
| One owner per source, named in the inventory | Breakages get fixed by someone with authority |
| Ship a data quality report with every milestone | Builds trust and makes data issues the customer's to prioritize |

| Anti-pattern | Consequence |
| --- | --- |
| Hand-edited CSVs as a pipeline step | Unrepeatable results and silent errors |
| Joining across sources in staging | Business logic scattered and hard to test |
| Silent fuzzy merges | Corrupted entities that nobody can audit |
| Copying production data to a laptop without approval | A security incident and a lost customer |
| Building marts for one dashboard instead of for business entities | Every new question requires a new pipeline |

## Reading list

- [dbt-labs/dbt](https://github.com/dbt-labs/dbt) and the [dbt documentation](https://docs.getdbt.com/): transformation as version-controlled, tested SQL.
- [How we structure our dbt projects](https://docs.getdbt.com/best-practices/how-we-structure/1-guide-overview): the staging, intermediate and marts convention.
- [dbt data tests](https://docs.getdbt.com/docs/build/data-tests) and the [dbt semantic layer](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl).
- [dbt-labs/jaffle-shop](https://github.com/dbt-labs/jaffle-shop): a reference project to copy structure from.
- [duckdb/duckdb](https://github.com/duckdb/duckdb), [DuckDB documentation](https://duckdb.org/docs/) and [duckdb/dbt-duckdb](https://github.com/duckdb/dbt-duckdb).
- [pola-rs/polars](https://github.com/pola-rs/polars) and [apache/spark](https://github.com/apache/spark) with the [Spark documentation](https://spark.apache.org/docs/latest/).
- [dlt-hub/dlt](https://github.com/dlt-hub/dlt) and the [dlt docs](https://dlthub.com/docs/intro): Python-first loading from APIs and files.
- [dagster-io/dagster](https://github.com/dagster-io/dagster) and [apache/airflow](https://github.com/apache/airflow): orchestration.
- [fivetran/great_expectations](https://github.com/fivetran/great_expectations) with the [Great Expectations docs](https://docs.greatexpectations.io/), and [sodadata/soda-core](https://github.com/sodadata/soda-core): data quality checks.
- [OpenLineage/OpenLineage](https://github.com/OpenLineage/OpenLineage): lineage metadata across tools.
- [cube-js/cube](https://github.com/cube-js/cube): an open-source semantic layer.
- [Palantir Ontology overview](https://www.palantir.com/docs/foundry/ontology/overview/): objects, links and actions in a commercial platform.
- [Kimball dimensional modeling techniques](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/): facts, dimensions and slowly changing dimensions.
- [igorbarinov/awesome-data-engineering](https://github.com/igorbarinov/awesome-data-engineering): a wider map of the tool landscape.

## Free credentials

| Credential | Provider | Why it fits |
| --- | --- | --- |
| [Intro to SQL](https://www.kaggle.com/learn/intro-to-sql) and [Advanced SQL](https://www.kaggle.com/learn/advanced-sql) | Kaggle Learn | SQL fluency, window functions, joins |
| [Data Cleaning](https://www.kaggle.com/learn/data-cleaning) | Kaggle Learn | Encodings, dates, inconsistent entries |
| [Pandas](https://www.kaggle.com/learn/pandas) | Kaggle Learn | DataFrame manipulation for custom parsing |
| [Palantir learning paths](https://learn.palantir.com/) | Palantir | Ontology and pipeline building in Foundry |

More options in the [Free AI Certifications Tracker](../free-certifications/README.md).

## Hands-on lab

**Lab 3: Integrate two messy ERPs into a tested supplier ontology.**

Scenario: a manufacturer acquired a competitor. Each runs its own ERP. Leadership wants one view of supplier performance.

1. Write a Python script that generates synthetic CSVs for two ERPs: suppliers, purchase orders and goods receipts. Inject realistic mess: duplicate rows, `DD/MM/YYYY` versus `MM-DD-YYYY` dates, amounts with currency symbols, supplier names with suffix variations, one file in Windows-1252 encoding and 2% receipts with no matching order.
2. Create a dbt project with the `dbt-duckdb` adapter. Load the CSVs as sources in a raw schema with load metadata.
3. Build staging models for each source table with typing, renaming and deduplication. Quarantine rows that fail casting into a separate model.
4. Build an intermediate entity-resolution model that maps both ERPs' suppliers to a canonical supplier ID using deterministic rules plus a similarity score. Output low-confidence pairs to a review table.
5. Build marts: `dim_supplier`, `fct_purchase_order_line` and a metric model for on-time delivery rate by supplier and month.
6. Add tests: uniqueness, not-null, relationships, accepted values and one custom test that header amounts equal the sum of lines.
7. Write `ontology.yml` describing object types (Supplier, PurchaseOrder, Receipt), their properties, links and two actions (flag supplier for review, request expedite) with who may perform them.
8. Produce a one-page data quality report written for the customer's procurement head.

Deliverable: `lab-03/` with the generator script, the dbt project, `ontology.yml` and `dq-report.md`. `dbt build` must pass from a clean checkout.

## Review questions

1. A customer's security team will not allow raw customer names to leave their network, but the warehouse is in your vendor cloud. ETL or ELT?

    <details><summary>Answer</summary>

    ETL for the sensitive fields: mask, tokenize or drop names inside the customer boundary before loading. ELT can still apply to the non-sensitive remainder. Better still, ask whether the transformation can run in a warehouse inside the customer's boundary.

    </details>

2. Totals for last week change every morning. What is the likely cause and fix?

    <details><summary>Answer</summary>

    Late-arriving records. Use incremental models with a lookback window that restates recent partitions, document the expected restatement window to users, and consider showing data as provisional until it settles.

    </details>

3. Why keep a crosswalk table instead of overwriting source IDs with canonical IDs?

    <details><summary>Answer</summary>

    It preserves auditability and reversibility. Each mapping records the method, score, reviewer and time, so wrong merges can be found and undone, and source systems can still be joined by their own IDs.

    </details>

4. When should you move from DuckDB to Spark?

    <details><summary>Answer</summary>

    When data volume or concurrency exceeds a single machine, or when the customer's platform standard is Spark (for example an existing Databricks estate) and operations will be owned there. Not because Spark feels more "enterprise".

    </details>

5. How does an ontology help an AI agent compared with raw tables?

    <details><summary>Answer</summary>

    It exposes business objects, links and permissioned actions that map to how users talk. Each object type can be a read tool and each action a validated write tool, so the agent does not have to generate arbitrary SQL against undocumented schemas.

    </details>

6. A daily file arrives twice with the same contents. How do you make the pipeline safe?

    <details><summary>Answer</summary>

    Make loads idempotent: record a checksum or batch ID per file, skip or replace already-loaded batches, and deduplicate in staging on natural key plus latest load time.

    </details>

7. What belongs in a data contract with a source owner?

    <details><summary>Answer</summary>

    Schema and field meanings, freshness and delivery schedule, quality thresholds, the change notification process and a named contact for breakages.

    </details>

8. When indexing documents for an agent, why capture access control lists at ingestion?

    <details><summary>Answer</summary>

    So retrieval can enforce the same permissions as the source system. Without them, the agent can surface documents a user is not allowed to see, which is a data leak.

    </details>
