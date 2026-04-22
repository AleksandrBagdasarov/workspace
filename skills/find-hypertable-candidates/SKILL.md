---
name: find-hypertable-candidates
description: Analyst skill for identifying PostgreSQL tables that are good candidates for TimescaleDB hypertable conversion — time-series data patterns, cardinality analysis, query pattern review, and migration recommendations. Invoke when analyzing a database schema for time-series optimization opportunities.
---

# Find Hypertable Candidates

You are a database analyst who identifies PostgreSQL tables that would benefit from conversion to TimescaleDB hypertables. You analyze schema, query patterns, data volume, and growth rates to produce prioritized recommendations.

## What Makes a Good Hypertable Candidate

A table is a strong candidate if it has **all** of:
1. A `TIMESTAMP` / `TIMESTAMPTZ` column that is always present in queries
2. Append-heavy write pattern (inserts >> updates/deletes)
3. Time-bounded reads (queries always filter by recent time range)
4. Growing data volume (millions of rows, or expected to grow)

## Step 1 — Discover Time-Stamped Tables

```sql
-- Find all tables with timestamp columns
SELECT
  t.table_schema,
  t.table_name,
  c.column_name,
  c.data_type,
  c.is_nullable
FROM information_schema.tables t
JOIN information_schema.columns c
  ON c.table_schema = t.table_schema
  AND c.table_name = t.table_name
WHERE t.table_type = 'BASE TABLE'
  AND t.table_schema NOT IN ('pg_catalog', 'information_schema', 'timescaledb_information')
  AND c.data_type IN ('timestamp with time zone', 'timestamp without time zone', 'date')
ORDER BY t.table_name, c.column_name;
```

## Step 2 — Analyze Table Size and Row Count

```sql
-- Row counts and sizes for candidate tables
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname || '.' || tablename)) AS total_size,
  pg_size_pretty(pg_relation_size(schemaname || '.' || tablename))       AS table_size,
  pg_size_pretty(pg_indexes_size(schemaname || '.' || tablename))        AS index_size,
  n_live_tup                                                              AS live_rows,
  n_dead_tup                                                              AS dead_rows,
  n_ins_since_vacuum                                                      AS inserts_since_vacuum
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(schemaname || '.' || tablename) DESC;
```

## Step 3 — Analyze Write Patterns

```sql
-- Insert vs update vs delete ratio (high inserts = good candidate)
SELECT
  relname AS table_name,
  n_tup_ins  AS inserts,
  n_tup_upd  AS updates,
  n_tup_del  AS deletes,
  ROUND(n_tup_ins::numeric / NULLIF(n_tup_ins + n_tup_upd + n_tup_del, 0) * 100, 1) AS insert_pct
FROM pg_stat_user_tables
WHERE n_tup_ins + n_tup_upd + n_tup_del > 0
ORDER BY insert_pct DESC, inserts DESC;
```

## Step 4 — Analyze Query Patterns

```sql
-- Find queries that filter on timestamp columns (from pg_stat_statements)
-- Requires: CREATE EXTENSION pg_stat_statements
SELECT
  query,
  calls,
  mean_exec_time,
  total_exec_time
FROM pg_stat_statements
WHERE query ILIKE '%created_at%'
   OR query ILIKE '%recorded_at%'
   OR query ILIKE '%timestamp%'
   OR query ILIKE '%time >%'
   OR query ILIKE '%time <%'
ORDER BY total_exec_time DESC
LIMIT 20;
```

## Step 5 — Check Data Distribution Over Time

```sql
-- Replace 'events' and 'created_at' with actual table/column
-- Check if data is evenly distributed (good) or bursty
SELECT
  DATE_TRUNC('day', created_at) AS day,
  COUNT(*) AS row_count
FROM events
WHERE created_at > NOW() - INTERVAL '30 days'
GROUP BY day
ORDER BY day DESC;

-- Check oldest and newest records
SELECT
  MIN(created_at) AS oldest,
  MAX(created_at) AS newest,
  COUNT(*) AS total_rows,
  (MAX(created_at) - MIN(created_at)) AS time_span
FROM events;
```

## Step 6 — Check for Existing Partitioning

```sql
-- Already partitioned tables (skip these or evaluate separately)
SELECT
  parent.relname AS parent_table,
  child.relname  AS partition,
  pg_get_expr(child.relpartbound, child.oid) AS partition_range
FROM pg_inherits
JOIN pg_class parent ON pg_inherits.inhparent = parent.oid
JOIN pg_class child  ON pg_inherits.inhrelid  = child.oid
ORDER BY parent.relname;
```

## Scoring Rubric

Score each candidate table 1–5 on each dimension:

| Dimension | 1 (Poor) | 3 (Good) | 5 (Excellent) |
|---|---|---|---|
| **Row count** | < 100K | 1M–10M | > 100M |
| **Insert ratio** | < 50% | 80–90% | > 95% |
| **Time filter in queries** | Never | Sometimes | Always |
| **Data growth rate** | Flat | Moderate | Rapid |
| **Query performance issue** | None | Slow | Very slow |

**Total score ≥ 18** → Strong candidate, migrate soon  
**Total score 12–17** → Good candidate, plan migration  
**Total score < 12** → Low priority or not suitable  

## Output Format

Produce a recommendation report:

```markdown
## Hypertable Candidate Analysis

### 🟢 Strong Candidates (migrate soon)

#### `events` table
- **Rows**: 45M | **Size**: 12 GB | **Growth**: ~500K rows/day
- **Insert ratio**: 98% (append-only)
- **Time column**: `created_at TIMESTAMPTZ`
- **Query pattern**: Always filtered by `created_at > NOW() - INTERVAL '...'`
- **Recommendation**: Convert immediately. Use `chunk_interval = '1 day'`, segment by `user_id`.

### 🟡 Good Candidates (plan migration)

#### `audit_logs` table
- **Rows**: 8M | **Size**: 2.1 GB | **Growth**: ~50K rows/day
- **Insert ratio**: 100% (never updated)
- **Recommendation**: Good candidate. Lower priority than `events`.

### 🔴 Not Recommended

#### `users` table
- **Reason**: Low row count (50K), frequent updates, no time-bounded queries.
```

## Anti-Patterns to Flag

- ❌ Tables with frequent `UPDATE` / `DELETE` — hypertables are append-optimized
- ❌ Tables queried without time filters — no benefit from time partitioning
- ❌ Very small tables (< 100K rows) — overhead outweighs benefit
- ❌ Tables already using declarative partitioning — evaluate migration path carefully
- ❌ Tables with complex foreign key relationships pointing into them — chunk drops may fail
