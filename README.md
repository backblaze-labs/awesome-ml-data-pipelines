# Awesome ML Data Pipelines [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com) [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

![Abstract illustration of ML data pipeline systems](assets/readme-hero.png)

A curated list of open-source frameworks, engines, and platforms for building production ML data pipelines — orchestration, processing, versioning, feature storage, and everything in between.

Maintained by [Backblaze](https://www.backblaze.com).

### Related Lists

- [Awesome Multimodal Data](https://github.com/backblaze-labs/awesome-multimodal-data)
- [Awesome Agent Infrastructure](https://github.com/backblaze-labs/awesome-agent-infrastructure)
- [Awesome Physical AI](https://github.com/backblaze-labs/awesome-physical-ai)
- [Awesome Image Generation](https://github.com/backblaze-labs/awesome-image-generation)
- [Awesome Video Generation](https://github.com/backblaze-labs/awesome-video-generation)
- [Awesome Audio Generation](https://github.com/backblaze-labs/awesome-audio-generation)

## Contents

- [Workflow Orchestration](#workflow-orchestration)
- [ML Pipeline Frameworks](#ml-pipeline-frameworks)
- [Data Versioning and Lineage](#data-versioning-and-lineage)
- [Feature Stores](#feature-stores)
- [Data Processing Engines](#data-processing-engines)
- [Streaming and Ingest](#streaming-and-ingest)
- [Data Labeling](#data-labeling)
- [Storage Formats and Lakehouses](#storage-formats-and-lakehouses)
- [Templates and Example Projects](#templates-and-example-projects)

---

## Workflow Orchestration

> General-purpose orchestrators for scheduling and running data and ML jobs.

- **[Apache Airflow](https://airflow.apache.org)** – The de-facto open-source workflow orchestrator. Python-defined DAGs, thousands of operators, huge ecosystem. [Docs](https://airflow.apache.org/docs/) | SDK: Python
- **[Prefect](https://www.prefect.io)** – Python-first orchestration with dynamic flows, hybrid cloud execution, and strong observability. [Docs](https://docs.prefect.io) | SDK: Python
- **[Argo Workflows](https://argoproj.github.io/workflows/)** – Kubernetes-native workflow engine using container-per-step DAGs. Popular as a Kubeflow Pipelines backend. [Docs](https://argo-workflows.readthedocs.io/)
- **[Dagster](https://dagster.io)** – Asset-oriented orchestrator with strong typing, data-asset lineage, and dev/prod parity. [Docs](https://docs.dagster.io) | SDK: Python
- **[Kedro](https://kedro.org)** – Opinionated Python framework for modular, reproducible data-science code. Pluggable runners for Airflow, Dagster, Databricks. [Docs](https://docs.kedro.org) | SDK: Python
- **[Flyte](https://flyte.org)** – Kubernetes-native workflow engine focused on typed, reproducible ML pipelines. Graduated LF AI & Data project. [Docs](https://docs.flyte.org) | SDK: Python
- **[Apache DolphinScheduler](https://dolphinscheduler.apache.org)** – Distributed workflow scheduler for data pipelines with a visual DAG editor, Python SDK, and REST API.
- **[Kestra](https://kestra.io)** – Declarative, event-driven workflow orchestrator. Workflows defined in YAML, 1300+ plugins, supports Python/Bash/Go/Node.js tasks. Built for data, AI, and infrastructure pipelines at scale. [Docs](https://kestra.io/docs)
- **[Luigi](https://luigi.readthedocs.io)** – Python module for building batch-job pipelines with dependency resolution and task targets.
- **[Maestro](https://github.com/Netflix/maestro)** – Netflix's horizontally scalable workflow-as-a-service orchestrator for data and ML pipelines. Supports acyclic and cyclic workflows, foreach loops, subworkflows, and millions of daily job executions.
- **[Mage AI](https://www.mage.ai)** – Notebook-style data pipeline builder supporting Python, SQL, and R. Handles batch, streaming, and dbt transformations with built-in scheduling and observability. [Docs](https://docs.mage.ai) | SDK: Python
- **[Temporal](https://temporal.io)** – Durable-execution platform for running long-lived workflows defined as code, with SDKs for Go, Java, Python, TypeScript, and .NET. [Docs](https://docs.temporal.io)

## ML Pipeline Frameworks

> Frameworks purpose-built for reproducible ML training and experiment pipelines.

- **[MLflow](https://mlflow.org)** – Open-source platform for experiment tracking, model registry, packaging, and deployment. Supports arbitrary artifact stores. [Docs](https://mlflow.org/docs/latest/) | SDK: Python, Java, R
- **[Metaflow](https://metaflow.org)** – Human-friendly ML framework created at Netflix. Native AWS, Kubernetes, and Argo backends. [Docs](https://docs.metaflow.org) | SDK: Python
- **[ZenML](https://zenml.io)** – MLOps framework standardising production ML pipelines across orchestrators, experiment trackers, and model registries. [Docs](https://docs.zenml.io) | SDK: Python
- **[Kubeflow Pipelines](https://www.kubeflow.org/docs/components/pipelines/)** – Container-based ML workflow platform running on Kubernetes. Standard on Vertex AI Pipelines. [Docs](https://www.kubeflow.org/docs/components/pipelines/overview/)
- **[Apache Hamilton](https://hamilton.apache.org)** – Lightweight Python framework for defining modular, testable dataflows as DAGs of regular functions. Runs in scripts, notebooks, Airflow, and FastAPI. [Docs](https://hamilton.apache.org) | SDK: Python
- **[ClearML](https://clear.ml)** – Open-source MLOps suite covering experiment tracking, pipelines, data management, and remote execution agents. [Docs](https://clear.ml/docs)
- **[MLRun](https://www.mlrun.org)** – Open-source MLOps orchestration platform. Automates data preparation, model training, deployment, and monitoring with built-in lineage tracking across multi-cloud and on-prem infrastructure. [Docs](https://docs.mlrun.org/en/stable/) | SDK: Python

## Data Versioning and Lineage

> Git-like versioning, lineage tracking, and reproducibility for data and models.

- **[DVC](https://dvc.org)** – Git-based data and model versioning with pluggable remote storage (including S3-compatible backends). [Docs](https://dvc.org/doc) | SDK: Python
- **[Pachyderm](https://www.pachyderm.com)** – Data-versioned pipelines on Kubernetes. Auto-incremental reprocessing when upstream data changes. [Docs](https://docs.pachyderm.com)
- **[lakeFS](https://lakefs.io)** – Git-like branching/versioning for data lakes over S3-compatible object storage. [Docs](https://docs.lakefs.io)
- **[OpenLineage](https://openlineage.io)** – Open standard for collecting lineage metadata from data pipelines. Integrations for Airflow, Spark, dbt, Flink, and more. [Docs](https://openlineage.io/docs/)
- **[Cleanlab](https://github.com/cleanlab/cleanlab)** – Data-centric AI library that automatically detects label errors, outliers, near-duplicates, and class overlap in ML training datasets using any model's predicted probabilities. [Docs](https://docs.cleanlab.ai/stable/index.html) | SDK: Python
- **[DataChain](https://datachain.ai)** – Python library for versioning, querying, and transforming unstructured ML datasets (images, video, audio, docs) over S3-compatible object storage. Every file and transformation is automatically lineage-tracked. [Docs](https://docs.datachain.ai) | SDK: Python
- **[Elementary](https://www.elementary-data.com)** – dbt-native data observability CLI. Runs anomaly detection tests and schema change alerts inside dbt, generates a lineage-aware observability report, and pushes alerts to Slack or Teams. [Docs](https://docs.elementary-data.com) | SDK: Python
- **[Evidently AI](https://www.evidentlyai.com)** – Open-source framework for evaluating, testing, and monitoring ML and LLM pipelines. 100+ built-in metrics covering drift, quality, and performance. [Docs](https://docs.evidentlyai.com) | SDK: Python
- **[Great Expectations](https://greatexpectations.io)** – Data quality framework using "Expectations" to define, validate, and document data contracts inside ML pipelines. [Docs](https://docs.greatexpectations.io) | SDK: Python
- **[Marquez](https://marquezproject.ai)** – LF AI & Data metadata service for collecting and visualizing data lineage across pipelines. Reference implementation of the OpenLineage standard; REST API with a lineage graph UI. [Docs](https://marquezproject.ai/docs/)
- **[NannyML](https://www.nannyml.com)** – Post-deployment ML monitoring library. Estimates model performance without ground-truth labels, detects data and concept drift, and traces root causes to specific features. [Docs](https://nannyml.readthedocs.io/en/stable/) | SDK: Python
- **[OpenMetadata](https://open-metadata.org)** – Unified metadata platform for data discovery, lineage, and observability. 120+ connectors for Airflow, Spark, dbt, MLflow. Column-level lineage, data quality, and governance in one self-hostable service. [Docs](https://docs.open-metadata.org)
- **[Oxen](https://oxen.ai)** – Git-like version control for ML datasets. Handles millions of files and terabytes of data with fast indexing for images, audio, video, and Parquet. [Docs](https://docs.oxen.ai) | SDK: Python
- **[Pandera](https://www.union.ai/pandera)** – Statistical data validation library for pandas, Polars, and PySpark DataFrames. Define schemas with type hints or object API; validates column types, ranges, and custom checks. [Docs](https://pandera.readthedocs.io/en/stable/) | SDK: Python
- **[Project Nessie](https://projectnessie.org)** – Transactional catalog for data lakes with Git-like branching and tagging semantics. Works with Iceberg tables across Spark, Trino, and Flink. [Docs](https://projectnessie.org/nessie-latest/)
- **[PyDeequ](https://github.com/awslabs/python-deequ)** – Python API for Deequ, AWS's Spark-based data quality library. Defines unit tests for data, computes metrics, suggests constraints, and persists quality results. [Docs](https://pydeequ.readthedocs.io/) | SDK: Python
- **[Soda Core](https://www.soda.io)** – Data-contract verification engine. Defines quality checks in YAML, validates schema and data values against contracts, and integrates with Airflow, dbt, and Spark pipelines. [Docs](https://docs.soda.io/soda-core/overview-main.html) | SDK: Python
- **[Splink](https://moj-analytical-services.github.io/splink/)** – Probabilistic record linkage and entity resolution library. Deduplicates and links datasets without unique identifiers using unsupervised learning; runs on DuckDB, Spark, and AWS Athena backends. [Docs](https://moj-analytical-services.github.io/splink/) | SDK: Python
- **[TensorFlow Data Validation](https://www.tensorflow.org/tfx/guide/tfdv)** – Library for computing data statistics, inferring schemas, and detecting anomalies in training and serving data for TFX ML pipelines. [Docs](https://www.tensorflow.org/tfx/data_validation/get_started) | SDK: Python

## Feature Stores

> Online/offline feature serving for training and inference.

- **[Feast](https://feast.dev)** – Open-source feature store with pluggable offline stores (Parquet on S3), online stores (Redis/DynamoDB), and registries. [Docs](https://docs.feast.dev) | SDK: Python
- **[Hopsworks](https://www.hopsworks.ai)** – End-to-end ML platform with a built-in feature store. Supports time-travel on Hudi/Iceberg offline tables. [Docs](https://docs.hopsworks.ai)
- **[Chronon](https://chronon.ai)** – Feature platform from Airbnb that defines features once and serves them consistently for training and online inference.
- **[Featureform](https://www.featureform.com)** – Virtual feature store that orchestrates existing data infrastructure. Define, version, and serve ML features via a declarative Python API without replacing current systems. [Docs](https://docs.featureform.com) | SDK: Python
- **[Tecton](https://www.tecton.ai)** – Enterprise feature platform from the creators of Michelangelo at Uber. Real-time and batch feature engineering. [Docs](https://docs.tecton.ai)

## Data Processing Engines

> Distributed compute for transforming, joining, and aggregating data at scale.

- **[Apache Spark](https://spark.apache.org)** – Unified analytics engine for large-scale data processing. PySpark is the default distributed compute for many ML shops. [Docs](https://spark.apache.org/docs/latest/)
- **[Ray](https://ray.io)** – Unified framework for distributed Python. Ray Data, Ray Train, Ray Tune, and Ray Serve cover the ML pipeline end-to-end. [Docs](https://docs.ray.io) | SDK: Python
- **[Polars](https://pola.rs)** – Rust-backed DataFrame library with a lazy query engine. Often 5–10x faster than pandas on single-node workloads. [Docs](https://docs.pola.rs) | SDK: Python, Rust
- **[Dask](https://www.dask.org)** – Parallel computing for Python. Scales NumPy, pandas, and scikit-learn to clusters with familiar APIs. [Docs](https://docs.dask.org) | SDK: Python
- **[dbt Core](https://www.getdbt.com)** – SQL-first transformation framework for analytics and ML feature tables. Deep integration with warehouses and lakehouses. [Docs](https://docs.getdbt.com) | SDK: Python
- **[Apache Beam](https://beam.apache.org)** – Unified programming model for batch and streaming data processing. Runs on Flink, Spark, Dataflow, and more. [Docs](https://beam.apache.org/documentation/)
- **[Apache DataFusion](https://datafusion.apache.org)** – Extensible query engine written in Rust using Apache Arrow in-memory format. Embeddable, multi-threaded, vectorized execution with SQL and DataFrame APIs; Python bindings via datafusion-python. [Docs](https://datafusion.apache.org/user-guide/introduction.html) | SDK: Python, Rust
- **[Daft](https://daft.ai)** – Distributed DataFrame and query engine for multimodal data (images, audio, video, structured) with a Python API and Ray integration. [Docs](https://docs.daft.ai)
- **[Ibis](https://ibis-project.org)** – Portable Python dataframe library with a unified API across 20+ backends including DuckDB, Polars, BigQuery, Snowflake, and Spark. Write transformation logic once and run it on any supported engine. [Docs](https://ibis-project.org/docs/) | SDK: Python
- **[NVIDIA NeMo Curator](https://github.com/NVIDIA-NeMo/Curator)** – GPU-accelerated toolkit for scalable curation and pre-processing of text, image, and video training data. [Docs](https://docs.nvidia.com/nemo/curator/latest/)
- **[SQLMesh](https://github.com/SQLMesh/sqlmesh)** – SQL-first data transformation framework backward-compatible with dbt. Adds virtual dev environments, column-level lineage, and automatic incremental backfills. [Docs](https://sqlmesh.readthedocs.io/en/stable/) | SDK: Python

## Streaming and Ingest

> Message brokers, CDC, and streaming frameworks that feed ML pipelines.

- **[Apache Kafka](https://kafka.apache.org)** – Industry-standard distributed event-streaming platform. Backbone of streaming ML feature pipelines. [Docs](https://kafka.apache.org/documentation/)
- **[Apache Flink](https://flink.apache.org)** – Stateful stream processing at scale. Exactly-once semantics, event-time windowing, and rich SQL support. [Docs](https://nightlies.apache.org/flink/flink-docs-stable/)
- **[Debezium](https://debezium.io)** – Distributed CDC platform. Streams database changes into Kafka for downstream ML and analytics. [Docs](https://debezium.io/documentation/)
- **[Redpanda](https://redpanda.com)** – Kafka-API-compatible streaming platform written in C++. No JVM, no ZooKeeper, simpler ops. [Docs](https://docs.redpanda.com)
- **[Apache NiFi](https://nifi.apache.org)** – Data-flow management with a drag-and-drop UI. Rich processor library for ingesting from heterogeneous sources. [Docs](https://nifi.apache.org/documentation/)
- **[Airbyte](https://airbyte.com)** – ELT data integration platform with 600+ connectors. Pulls from APIs, databases, and files into data lakes and lakehouses for ML pipeline ingestion. [Docs](https://docs.airbyte.com) | SDK: Python
- **[Apache Fluss](https://fluss.apache.org)** – Streaming storage for real-time analytics and AI. Apache-incubating project that integrates with Apache Flink and Iceberg to create sub-second-fresh streaming lakehouses. [Docs](https://fluss.apache.org/docs/)
- **[Apache SeaTunnel](https://seatunnel.apache.org)** – Distributed data-integration tool for batch and streaming sync across 100+ connectors. [Docs](https://seatunnel.apache.org/docs/)
- **[dlt (data load tool)](https://dlthub.com)** – Lightweight Python library for loading data from APIs, databases, and files into structured datasets. Auto-infers schemas and normalises nested JSON; pluggable destinations include DuckDB, BigQuery, and S3. [Docs](https://dlthub.com/docs) | SDK: Python
- **[Meltano](https://meltano.com)** – Declarative, code-first ELT engine built on Singer taps and targets. 500+ connectors, git-managed configuration, and native integrations with dbt, Airflow, and Dagster. [Docs](https://docs.meltano.com) | SDK: Python
- **[Pathway](https://pathway.com)** – Python streaming ETL framework backed by a Rust engine. Unified batch/streaming API with stateful windowing, exactly-once guarantees, and connectors for Kafka, PostgreSQL, and S3. [Docs](https://pathway.com/developers/) | SDK: Python
- **[Quix Streams](https://quix.io)** – Python library for building real-time data pipelines on Apache Kafka. Streaming DataFrame API with stateful operations, windowing, and exactly-once guarantees. [Docs](https://quix.io/docs/quix-streams/introduction.html) | SDK: Python
- **[RisingWave](https://risingwave.com)** – Distributed SQL streaming database, PostgreSQL-compatible. Continuously ingests events, maintains materialized views, and serves features at sub-100ms freshness. [Docs](https://docs.risingwave.com)
- **[River](https://riverml.xyz)** – Python library for online machine learning on streaming data. Learns incrementally from one sample at a time without storing past data; supports classification, regression, clustering, drift detection, and anomaly detection. [Docs](https://riverml.xyz/latest/) | SDK: Python

## Data Labeling

> Annotation platforms for supervised training and human-in-the-loop workflows.

- **[Label Studio](https://labelstud.io)** – Open-source labeling platform supporting text, image, audio, video, time-series, and more. [Docs](https://labelstud.io/guide/) | SDK: Python
- **[CVAT](https://www.cvat.ai)** – Computer vision annotation tool with strong video and 3D support. Originally from Intel. [Docs](https://docs.cvat.ai)
- **[Doccano](https://doccano.github.io/doccano/)** – Open-source text annotation tool for NER, text classification, and sequence-to-sequence tasks.
- **[Argilla](https://argilla.io)** – Collaboration platform for AI engineers and domain experts. Part of HuggingFace since 2024. Focused on LLM data curation. [Docs](https://docs.argilla.io) | SDK: Python
- **[Datumaro](https://open-edge-platform.github.io/datumaro)** – Python library and CLI to build, convert, analyze, and manage computer-vision datasets and annotation formats.
- **[FiftyOne](https://voxel51.com/fiftyone)** – Open-source dataset curation and visualization platform. Browse, filter, and curate labeled image, video, and 3D datasets; detect duplicates and label errors; run AI-assisted annotation and model evaluation. [Docs](https://docs.voxel51.com) | SDK: Python
- **[LabelU](https://opendatalab.github.io/labelU/)** – Multimodal annotation toolbox supporting 2D bounding boxes, segmentation, keypoints, polylines, and AI-assisted labeling for image, audio, and video data. SDK: Python
- **[Potato](https://www.potatoannotator.com)** – Self-hosted, config-driven annotation tool for text, audio, image, and video with LLM-assisted labeling.
- **[X-AnyLabeling](https://github.com/CVHub520/X-AnyLabeling)** – AI-assisted annotation tool integrating SAM, YOLO, and other vision models. Supports bounding boxes, polygons, segmentation, keypoints, and video annotation with GPU/TensorRT acceleration. [Docs](https://github.com/CVHub520/X-AnyLabeling/blob/main/docs/en/get_started.md)

## Storage Formats and Lakehouses

> Open table formats, columnar formats, and lakehouse engines.

- **[DuckDB](https://duckdb.org)** – In-process analytical database. Reads Parquet/CSV directly from S3-compatible stores. Excellent for feature exploration. [Docs](https://duckdb.org/docs/)
- **[Apache Arrow](https://arrow.apache.org)** – Language-independent columnar memory format. Powers pandas, Polars, DuckDB, and cross-process zero-copy data sharing. [Docs](https://arrow.apache.org/docs/)
- **[Delta Lake](https://delta.io)** – ACID-compliant lakehouse format over Parquet. Time travel, schema enforcement, and unified batch/streaming. [Docs](https://docs.delta.io)
- **[Apache Iceberg](https://iceberg.apache.org)** – Open table format for huge analytic tables. Partition evolution, hidden partitioning, and engine-agnostic design. [Docs](https://iceberg.apache.org/docs/latest/)
- **[Apache Hudi](https://hudi.apache.org)** – Lakehouse format with incremental processing, record-level indexing, and streaming ingestion. [Docs](https://hudi.apache.org/docs/overview/)
- **[Apache Parquet](https://parquet.apache.org)** – Columnar storage format optimized for analytics and ML workloads. De-facto standard for feature tables on object storage. [Docs](https://parquet.apache.org/docs/)
- **[Apache Polaris](https://polaris.apache.org)** – Open-source REST catalog for Apache Iceberg implementing the Iceberg REST API spec. Enables multi-engine interoperability across Spark, Flink, Trino, and Doris with fine-grained access control. [Docs](https://polaris.apache.org/in-dev/unreleased/)
- **[Apache XTable](https://xtable.apache.org)** – Cross-table converter providing metadata interoperability between Apache Iceberg, Delta Lake, and Apache Hudi.
- **[DuckLake](https://ducklake.select)** – Lakehouse table format that keeps catalog metadata in a SQL database and data in Parquet files, with a DuckDB extension. [Docs](https://ducklake.select/docs/stable/)
- **[Lance](https://github.com/lance-format/lance)** – Open lakehouse columnar format for multimodal AI data (images, video, audio, embeddings). 100x faster random access than Parquet, native vector index, and data versioning. Compatible with pandas, Polars, DuckDB, and PyTorch. [Docs](https://docs.lancedb.com/lance) | SDK: Python, Rust
- **[Unity Catalog](https://unitycatalog.io)** – Open-source universal catalog for data and AI assets. Governs tables, files, functions, and ML models across Delta Lake, Iceberg, Hudi, and Parquet with fine-grained access control and multi-engine support. [Docs](https://docs.unitycatalog.io)

## Templates and Example Projects

> Reference implementations, demos, and starter projects.

- **[Awesome MLOps (visenger)](https://github.com/visenger/awesome-mlops)** – Broader MLOps reference. Useful companion when you need end-to-end deployment + monitoring beyond pipelines.
- **[Cookiecutter Data Science](https://cookiecutter-data-science.drivendata.org)** – Project template with a standardized directory structure for reproducible data-science work.

---

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). One entry per PR — edit `entries.yaml` only and let the maintainers regenerate `README.md`.

## Start building with Genblaze

Save on tokens by using the [Genblaze](https://github.com/backblaze-labs/genblaze) SDK — Backblaze's open-source Python SDK for AI-generated video, audio, and images. It orchestrates multi-provider generation pipelines with built-in, tamper-evident provenance and native Backblaze B2 storage.

## License

Released under [CC0 1.0 Universal](LICENSE). You may copy, modify, and redistribute without attribution.

## About Backblaze B2

[Backblaze B2 Cloud Storage](https://www.backblaze.com/cloud-storage) is S3-compatible object storage designed for AI and media workloads. This list is maintained as part of our work making B2 a convenient storage layer for AI workflows.
