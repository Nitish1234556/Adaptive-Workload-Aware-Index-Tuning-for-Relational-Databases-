# Adaptive Workload-Aware Index Tuning

An intelligent database optimization system that automatically selects efficient index configurations by analyzing SQL workloads, evaluating query performance, and adapting to changing workload patterns.

## Overview

Database indexes improve query execution performance, but creating unnecessary indexes increases storage consumption and write-operation overhead.

This project implements an **Adaptive Workload-Aware Index Tuning System** that identifies useful indexes and selects an optimized configuration by balancing:

- Read query performance
- Write-operation overhead
- Index storage consumption
- Index creation and removal costs

The system also adapts to changing workloads by comparing the initial and new query patterns and reconsidering the index configuration when necessary.

Instead of relying only on query frequency or individual index benefits, the system evaluates complete index configurations using a cost-based optimization approach.

## Key Features

- **SQL Workload Analysis** - Parses SQL queries and identifies tables, columns, filtering conditions, joins, sorting, and grouping operations.
- **Candidate Index Generation** - Generates single-column and composite index candidates from workload patterns.
- **Query Cost Estimation** - Uses PostgreSQL EXPLAIN plans to estimate query execution costs.
- **Hypothetical Index Evaluation** - Uses HypoPG to evaluate potential indexes without physically creating every candidate index.
- **Multi-Factor Cost Optimization** - Considers read costs, write penalties, storage consumption, and reconfiguration costs.
- **CP-SAT Optimization** - Uses Google OR-Tools CP-SAT to select an efficient index configuration.
- **Workload Adaptation** - Detects changes between initial and new SQL workloads.
- **Structural Workload Drift** - Measures changes in workload structure independently of literal query values.
- **Hysteresis Mechanism** - Avoids unnecessary index configuration changes when improvements are too small.
- **Performance Benchmarking** - Compares query execution performance before and after index selection.
- **Experimental Reporting** - Generates performance graphs and CSV reports.

## System Architecture

```text
              PostgreSQL Database
                      |
                      v
               SQL Workloads
                      |
                      v
              Workload Analyzer
                      |
                      v
             Candidate Generation
                      |
                      v
             Candidate Index Profiling
                      |
             +--------+--------+
             |                 |
             v                 v
        HypoPG Testing    Cost Estimation
             |                 |
             +--------+--------+
                      |
                      v
              CP-SAT Optimizer
                      |
                      v
             Selected Index Set
                      |
                      v
             Performance Testing
                      |
                      v
              Workload Changes
                      |
                      v
             Structural Drift
                      |
                      v
             Adaptive Optimization
                      |
                      v
            Updated Index Configuration
                      |
                      v
             Graphs and CSV Results
```

## Project Workflow

### 1. Workload Analysis

The system reads SQL workloads and analyzes their structure using SQLGlot.

It identifies:

- Query types: SELECT, INSERT, UPDATE, DELETE
- Tables accessed by queries
- WHERE clause columns
- JOIN columns
- ORDER BY columns
- GROUP BY columns

It also calculates table and column usage frequencies.

### 2. Candidate Index Generation

Potential indexes are generated based on the analyzed workload.

The system considers:

- Frequently accessed columns
- Filtering patterns
- Join conditions
- Sorting and grouping operations
- Composite index combinations

Candidate generation is controlled by configurable limits to reduce the optimization search space.

### 3. Hypothetical Index Evaluation

The system uses the PostgreSQL HypoPG extension to evaluate candidate indexes without physically creating each index.

For every candidate configuration, it evaluates query plans and estimates:

- Query execution cost
- Index storage requirements
- Potential workload performance improvement

### 4. Cost-Based Optimization

The system evaluates index configurations using multiple cost components:

- Read Cost - Cost of executing SELECT queries.
- Write Cost - Estimated overhead associated with write operations.
- Storage Cost - Space consumed by selected indexes.
- Reconfiguration Cost - Cost associated with creating and removing indexes.

The objective is to minimize the overall optimization cost while satisfying the index storage budget.

### 5. CP-SAT Index Selection

Google OR-Tools CP-SAT is used to solve the index selection problem.

The optimization model considers:

- Binary index selection variables
- Storage constraints
- Individual candidate benefits
- Pairwise index interactions
- Write-operation penalties
- Index transition costs

A surrogate optimization model is used to make the selection process computationally manageable.

### 6. Adaptive Workload Optimization

The project evaluates two different SELECT workloads.

- Initial Workload - Represents the original query patterns.
- New Workload - Represents changed query patterns.

The system compares both workloads and calculates structural workload drift.

It then:

1. Identifies added and removed query patterns.
2. Measures workload structural changes.
3. Generates and evaluates indexes for the new workload.
4. Compares the proposed configuration with the previous configuration.
5. Applies hysteresis to avoid unnecessary reconfiguration.
6. Selects the updated index configuration.

### 7. Experimental Evaluation

The system benchmarks index configurations by measuring query execution performance.

It evaluates:

- Execution time before indexing
- Execution time after indexing
- Query plan cost
- Number of selected indexes
- Index storage consumption
- Performance improvement
- Workload drift

The results are saved as PNG graphs and a CSV report.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| PostgreSQL | Relational database |
| SQL | Workload definition |
| SQLGlot | SQL parsing and analysis |
| Psycopg2 | PostgreSQL connectivity |
| HypoPG | Hypothetical index evaluation |
| Google OR-Tools | CP-SAT optimization |
| Matplotlib | Experimental visualization |
| CSV / JSON | Results and reporting |

## Project Structure

```text
AdaptiveIndexTuning/
│
├── main.py
├── optimizer.py
├── adaptive.py
├── workload.py
├── db_manager.py
├── config.py
│
├── database/
│   └── export_database.py
│
├── workload/
│   ├── workload_1.sql
│   ├── workload_2.sql
│   └── workload_3.sql
│
├── experiments/
│   └── results/
│       ├── initial_workload_index_impact.png
│       ├── adapted_workload_index_impact.png
│       └── index_tuning_results.csv
│
└── README.md
```

## Module Description

| File | Responsibility |
|---|---|
| `config.py` | Database settings and optimization parameters |
| `workload.py` | SQL parsing, workload analysis, and query statistics |
| `db_manager.py` | Database connectivity, statistics, EXPLAIN, and HypoPG operations |
| `optimizer.py` | Candidate generation, cost evaluation, and CP-SAT optimization |
| `adaptive.py` | Workload comparison, drift calculation, and index change analysis |
| `main.py` | Complete execution, benchmarking, graph generation, and reporting |
| `database/export_database.py` | Exports database schema and documentation |

## Workload Design

The project uses three SQL workload files.

| Workload | Description | Queries |
|---|---|---:|
| `workload_1.sql` | Initial SELECT workload | 50 |
| `workload_2.sql` | Changed SELECT workload | 30 |
| `workload_3.sql` | INSERT, UPDATE, and DELETE operations | 6 |

The workloads represent an e-commerce database environment containing customer, supplier, product, order, and order-item operations.

The write workload is used to estimate the maintenance overhead associated with index configurations.

## Optimization Parameters

The optimization parameters are configurable through `config.py`.

| Parameter | Value |
|---|---:|
| Storage Budget | 500 MB |
| Maximum Composite Index Columns | 3 |
| Maximum Candidate Indexes | 100 |
| Minimum Query Frequency | 1 |
| CP-SAT Solver Time Limit | 300 seconds |
| Read Cost Weight | 1.0 |
| Write Cost Weight | 1.0 |
| Storage Cost Weight | 1.0 |
| Reconfiguration Cost Weight | 1.0 |

These parameters control the optimization constraints and cost model.

## Installation and Setup

### Prerequisites

- Python 3.x
- PostgreSQL
- HypoPG PostgreSQL extension
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AdaptiveIndexTuning.git

cd AdaptiveIndexTuning
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install psycopg2-binary sqlglot ortools matplotlib
```

### 4. Configure PostgreSQL

Create the database:

```sql
CREATE DATABASE index_tuning;
```

Configure the database credentials in `config.py`.

```python
DB_HOST = "localhost"
DB_PORT = 5432
DB_NAME = "index_tuning"
DB_USER = "postgres"
DB_PASSWORD = "your_password"
```

For security, use environment variables for credentials before publishing the repository.

### 5. Prepare the Database

The project expects the e-commerce database schema and sample data to be available in PostgreSQL.

The `database/export_database.py` utility can export the existing database schema and documentation. It does not generate the sample database from scratch.

### 6. Install HypoPG

Install the HypoPG extension compatible with your PostgreSQL installation.

Then execute:

```sql
CREATE EXTENSION IF NOT EXISTS hypopg;
```

### 7. Run Database Checks

```bash
python db_manager.py
```

This checks:

- PostgreSQL connectivity
- HypoPG availability
- Database statistics

### 8. Run the Complete Project

```bash
python main.py
```

The main program executes the initial and adapted workload experiments, evaluates index configurations, benchmarks performance, and generates experimental reports.

## Experimental Results

The following results are from the existing experimental CSV included in the repository.

### Initial Workload

| Metric | Before Indexing | After Indexing |
|---|---:|---:|
| SELECT Queries | 50 | 50 |
| Selected Indexes | 0 | 14 |
| Index Storage | 0 MB | 29.59 MB |
| Execution Time | 5953.82 ms | 2859.38 ms |
| Query Plan Cost | 243434.70 | 128395.85 |

**Execution-time improvement: 51.97%**

### Adapted Workload

| Metric | Before Indexing | After Indexing |
|---|---:|---:|
| SELECT Queries | 30 | 30 |
| Selected Indexes | 0 | 14 |
| Index Storage | 0 MB | 29.59 MB |
| Execution Time | 2005.59 ms | 1059.60 ms |
| Query Plan Cost | 148165.75 | 62283.53 |

**Execution-time improvement: 47.17%**

### Workload Adaptation

The measured structural workload drift between the initial and new workloads was:

**73.02%**

This demonstrates that the new workload has substantially different query patterns and provides an experimental setting for evaluating adaptive index selection.

### Performance Visualizations

**Initial Workload**

![Initial Workload Index Impact](experiments/results/initial_workload_index_impact.png)

**Adapted Workload**

![Adapted Workload Index Impact](experiments/results/adapted_workload_index_impact.png)

Detailed experimental measurements are available in:

`experiments/results/index_tuning_results.csv`

*Execution times are experimental measurements and may vary across database systems and execution environments.*

## Future Improvements

- Continuous workload monitoring.
- More advanced index candidate generation.
- Improved cost estimation for large-scale workloads.
- Evaluation on larger and more diverse databases.
- Support for additional index types.
- Further optimization of candidate interactions.
- Automated workload-driven index reconfiguration.

## Author

**Nitish Choudhary**

B.Tech - Mathematics and Computing  
Indian Institute of Technology, Ropar

---

*An academic project focused on adaptive database optimization, workload analysis, and cost-aware index selection.*
