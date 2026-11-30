# Seongtae Jang (mungiyo)

**Data Engineer** — I build and run data platforms: CDC and batch ingestion into a Databricks lakehouse, workflows on Airflow, and feature serving on top.

## What I build

![Data platform overview](diagrams/overview.svg)

The numbers on the diagram match the sections below.

<details>
<summary><b>1 · CDC pipeline</b> — Kafka straight into the lakehouse, no landing layer</summary>
<br>

![CDC pipeline](diagrams/cdc-pipeline.svg)

- Debezium topics are merged directly into Delta replicas by one Spark job every 10 minutes; the intermediate landing tables and their dedup step are gone.
- Schema changes (new table, new column, widened type) are applied by the job and announced on a topic, so nobody finds out from a broken model.
- Re-snapshots are a button in a self-service portal instead of a ticket.

</details>

<details>
<summary><b>2 · Lakehouse on Databricks</b> — one copy of the data, several engines</summary>
<br>

![Lakehouse on Databricks](diagrams/lakehouse.svg)

- **Storage** — Delta and Iceberg tables in Unity Catalog, with the files on S3. Delta is the default; Iceberg is used where an engine outside Databricks writes the table. Data moves through three layers: Raw (Bronze → Silver) → Core → Mart.
- **Compute** — the tables are shared, the engine is chosen per step. Open-source Spark on Kubernetes merges CDC, Kafka Connect sinks events, Databricks jobs run Auto Loader, and a SQL warehouse builds dbt models and answers queries.
- **Processing** — CDC is merged by key every 10 minutes, events are appended, and batch sources are published only after they pass checks. dbt then builds staging → core → mart, with tests and source freshness gating every run.
- **Serving** — marts feed dashboards and ad-hoc SQL, a feature store that syncs only changed rows to an online store, and scheduled exports. Access is granted by layer and managed as Terraform.

**Ingestion** — every batch source lands the same way.

![Lakehouse ingestion](diagrams/ingestion.svg)

- Every non-CDC source — 3rd-party APIs, files, external storage — goes through the same pipeline: S3 landing → Bronze → Validate → Silver. Adding a source is a new instance of it, not new code.
- Landing files are never overwritten and Bronze keeps every column as STRING, so Silver can always be rebuilt from what was received.
- Write-Audit-Publish: each batch is typed, deduplicated and checked in a stage table first. Only a passing batch is published — a range replace by default, or a key MERGE inside a transaction. A failing batch is quarantined and Silver is left untouched.

</details>

<details>
<summary><b>3 · User feature platform (feach)</b> — bulk reads from the mart, single lookups from one API</summary>
<br>

![User feature platform](diagrams/feach.svg)

- CRM reads user attributes in two ways. Segment extraction scans the dbt mart in the lakehouse directly; send-time checks and event-trigger decisions look up one user in the online store within a few milliseconds. The attributes are defined once, in the mart, so both paths see the same values. When lookups moved here from the earlier ClickHouse setup, production latency went from a p50 of 53 ms to 3 ms (p95 96 → 27 ms) at about 50,000 lookups a day.
- Batch features: an Airflow operator diffs two Delta versions of the dbt mart and upserts only the changed rows into the online store.
- Real-time features: Flink jobs on one session cluster upsert from CDC and event topics; plain table copies go through a Kafka Connect JDBC sink.
- feach itself holds contracts and serves lookups. It never moves data, so every table has exactly one writer.

</details>

<details>
<summary><b>4 · dbt CI/CD</b> — one commit SHA names both the image and the DAG graph</summary>
<br>

![dbt CI/CD](diagrams/dbt-cicd.svg)

- Pull requests build only modified models into a throwaway schema, deferring everything else to production.
- A merge bakes the project into an image, publishes its manifest, then flips a pointer — in that order, so the pointer never names something that is not there.
- Airflow renders the DAG from that manifest and runs dbt from that image, so the graph and the code cannot drift.
- Related: [astronomer/astronomer-cosmos#2815](https://github.com/astronomer/astronomer-cosmos/pull/2815)

</details>

<details>
<summary><b>5 · Airflow-based workflow platform</b> — many ways in, one runtime</summary>
<br>

![Airflow-based workflow platform](diagrams/workflow-platform.svg)

- Workflows come in three ways: hand-written DAGs merged to one repo, specs that a UI or service writes to object storage (one DAG per spec), and dbt DAG files rendered from the manifest.
- Every DAG gets the same platform layer without asking: a cluster policy (timeouts, tags, pools, failure callbacks), shared operators, secrets from an external store, and XCom and task logs on object storage.
- Where a task runs is not written in the DAG. The cluster policy picks the executor by task kind: sensors that release their worker while waiting go to always-warm Celery workers, and operators that launch a pod or a child process get a pod of their own. Resources are measured, not guessed: each task reports its own memory and CPU, an hourly pipeline turns the peaks into per-task requests, and the scheduler's `task_instance_mutation_hook` applies them. Dedicated node-hours fell by 20%, and tasks on warm workers wait a median of 0.33 s to start (27 s for tasks that get a pod).
- Delivery stays split. The platform image is versioned and promoted per environment through GitOps and ArgoCD; DAGs are pulled by a git-sync sidecar in every pod and are live in about a minute.
- Tables are Airflow Assets, so DAGs schedule on data and their lineage flows into the metadata catalog.
- Related: [apache/airflow#73517](https://github.com/apache/airflow/pull/73517) — the streaming S3 task-log reader

</details>

## Tech Stack

- **Ingestion** — Debezium CDC on Kafka Connect, custom SMTs, Iceberg sink
- **Processing** — Spark (Spark Connect on Kubernetes), Flink, dbt
- **Orchestration** — Airflow 3 on Kubernetes, dbt on Cosmos
- **Lakehouse** — Databricks (Delta, Iceberg, Unity Catalog), SQL warehouse, Auto Loader
- **Serving** — feature store on PostgreSQL, dashboards
- **Platform** — Kubernetes, ArgoCD, Terraform, OpenMetadata

## Open Source Contributions

- [apache/airflow#73517](https://github.com/apache/airflow/pull/73517) — Stream S3 remote task logs (peak heap 1,169 → 30 MiB)
- [astronomer/astronomer-cosmos#2815](https://github.com/astronomer/astronomer-cosmos/pull/2815) — Atomic writes for the dbt partial-parse cache
