
Lecture topics:

1. Data ingestion
2. REST API services
3. Deep Dive on Linear Regression
4. Clustering
5. Principal Component Analysis
6. Deployment

Extra components:

Data Version Control
Concurrency
Worker processes
Data and Model drift
Model versioning
Data Validation
ORM
Out-of-memory dataframes
AI-assisted data analysis
Vectorized search
Apache Arrow

Narwhals
Columnar datasets (e.g. Parquet)
Polars
DuckDB
Map Data
Hypothesis testing (running an A/B test)




In this masterclass, you will build a production-grade Python REST API that connects cleanly and reliably to a database—without turning persistence into a tangled cross-cutting concern. Starting from a minimal API, we will design a persistence layer using the Repository Pattern, then implement and compare three concrete approaches:

    Raw SQL using DuckDB (explicit control, predictable performance)
    ORM with sqlmodel (developer ergonomics, complex query trade-offs)
    NoSQL with MongoDB (schema flexibility, consistency implications)

Along the way, we will focus on engineering decisions that matter in real systems: data validation, idempotency, incremental updates, and integration testing in a containerized environment. You will leave with a working reference implementation and many aspects worth considering in your next project.
Learning Outcomes

By the end of the masterclass, you will be able to:

    Design a clean persistence boundary using the Repository Pattern
    Implement the same API persistence layer with SQL, ORM, and NoSQL approaches
    Apply robust validation and update strategies that avoid subtle bugs
    Implement idempotency patterns suitable for real-world services
    Create a Docker-based integration test setup
    Write meaningful tests
