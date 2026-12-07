
# Adaptive Workload-Aware Index Tuning

An intelligent database optimization system that analyzes SQL workloads and identifies efficient index configurations by considering query performance, storage consumption, and index maintenance overhead.

## Overview

Database indexes improve query execution speed, but creating unnecessary indexes can increase storage requirements and slow down INSERT, UPDATE, and DELETE operations.

This project aims to address this trade-off through a workload-aware index tuning approach.

The system analyzes SQL queries, identifies potential index candidates, evaluates their performance benefits, estimates storage and maintenance costs, and selects an optimized index configuration.

Unlike approaches that focus only on query execution time, this project considers multiple factors while selecting indexes.

## Key Features

- **Workload Analysis** - Analyzes SQL queries to understand database access patterns.
- **Candidate Generation** - Identifies potential single-column and composite indexes.
- **Query Cost Evaluation** - Uses PostgreSQL EXPLAIN ANALYZE to evaluate query execution costs.
- **Index Benefit Estimation** - Evaluates the potential performance improvement of candidate indexes.
- **Storage Cost Estimation** - Estimates the additional storage required by indexes.
- **Maintenance Cost Estimation** - Considers the overhead introduced by indexes during write operations.
- **Greedy Index Selection** - Selects an index configuration based on marginal benefits and associated costs.
- **Multi-Factor Optimization** - Balances query performance, storage consumption, and maintenance overhead.

## System Architecture

The project follows a modular architecture.

```text
SQL Workload
     |
     v
Workload Analyzer
     |
     v
Candidate Index Generator
     |
     v
Candidate Evaluation
     |
     +----------------------+
     |                      |
     v                      v
Query Benefit          Storage Cost
Estimation             Estimation
     |                      |
     +----------+-----------+
                |
                v
       Maintenance Cost
          Estimation
                |
                v
       Greedy Index Selector
                |
                v
     Optimized Index Configuration
```

## Optimization Approach

The optimization process consists of the following stages:

### 1. Workload Analysis
- Reads SQL queries from the workload file.
- Analyzes filtering, sorting, grouping, and join operations.
- Identifies frequently accessed tables and columns.

### 2. Candidate Index Generation
- Generates possible single-column indexes.
- Identifies potential composite indexes.
- Considers column usage across multiple queries.

### 3. Candidate Evaluation
- Evaluates the impact of candidate indexes on query execution.
- Estimates potential query cost reduction.
- Calculates index storage requirements.
- Estimates index maintenance overhead.

### 4. Index Configuration Selection
- Evaluates candidate indexes using their marginal benefits.
- Considers interactions between selected indexes.
- Uses a greedy selection strategy to construct an efficient configuration.

### 5. Final Configuration
- Produces a selected index configuration based on the optimization process.
- Aims to improve workload performance while controlling storage and maintenance costs.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Optimization and analysis logic |
| PostgreSQL | Relational database |
| SQL | Workload and database operations |
| Psycopg2 | Python-PostgreSQL connectivity |
| EXPLAIN ANALYZE | Query execution analysis |

## Project Structure

```text
AdaptiveIndexTuning/
│
├── analyzer/
│   ├── workload_analyzer.py
│   ├── candidate_generator.py
│   ├── candidate_scoring.py
│   ├── benefit_calculator.py
│   ├── cost_model.py
│   ├── storage_cost.py
│   ├── maintenance_cost.py
│   ├── table_statistics.py
│   ├── index_selector.py
│   └── greedy_selector.py
│
├── config/
│   └── config.py
│
├── database/
│   ├── schema.sql
│   ├── sample_data.sql
│   └── orderitem_data.sql
│
├── workload/
│   └── workload.sql
│
├── experiments/
│   └── results/
│
└── README.md
```

## Database Design

The project uses a sample e-commerce database consisting of five relational tables.

| Table | Records |
|---|---:|
| Customer | 20,000 |
| Supplier | 1,000 |
| Product | 10,000 |
| Orders | 200,000 |
| OrderItem | 600,000 |
| **Total** | **831,000** |

The database represents a transactional environment with customer information, products, suppliers, orders, and order items.

Sample data is generated using PostgreSQL's `generate_series()` and random value generation.

## Installation and Setup

### Prerequisites

- Python 3.x
- PostgreSQL
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AdaptiveIndexTuning.git

cd AdaptiveIndexTuning
```

### 2. Install Dependencies

```bash
pip install psycopg2-binary
```

### 3. Create the Database

Open PostgreSQL and execute:

```sql
CREATE DATABASE index_tuning;
```

### 4. Configure Database Connection

Update the database credentials in:

```text
config/config.py
```

Configure the following parameters:

```python
DB_HOST = "localhost"
DB_PORT = 5432
DB_NAME = "index_tuning"
DB_USER = "postgres"
DB_PASSWORD = "your_password"
```

### 5. Create Database Tables

Execute:

```bash
psql -U postgres -d index_tuning -f database/schema.sql
```

### 6. Generate Sample Data

Execute the following commands:

```bash
psql -U postgres -d index_tuning -f database/sample_data.sql
```

```bash
psql -U postgres -d index_tuning -f database/orderitem_data.sql
```

### 7. Analyze SQL Workload

Run the workload analyzer:

```bash
python -m analyzer.workload_analyzer
```

## Experimental Evaluation

The system is designed to evaluate index configurations using multiple optimization factors:

- Query execution cost
- Potential query performance improvement
- Index storage requirements
- Index maintenance overhead
- Overall workload optimization

The experimental results can be organized in the `experiments/results/` directory.

## Future Improvements

- Dynamic workload monitoring.
- Automatic index creation and removal.
- Adaptive re-optimization when workload patterns change.
- Evaluation on larger and more diverse datasets.
- Comparison with PostgreSQL's existing index recommendations.
- Improved cost estimation and index selection strategies.

## Author

**Nitish Choudhary**

B.Tech - Mathematics and Computing  
Indian Institute of Technology, Ropar

---

*An academic project focused on workload-aware database optimization and intelligent index selection.*
