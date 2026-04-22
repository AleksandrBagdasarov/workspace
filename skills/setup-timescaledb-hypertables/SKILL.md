---
name: setup-timescaledb-hypertables
description: Expert TimescaleDB engineer — converting PostgreSQL tables to hypertables, chunk intervals, compression policies, continuous aggregates, retention policies, and time-series query optimization. Invoke for any TimescaleDB, hypertable, or time-series PostgreSQL task.
---

# Setup TimescaleDB Hypertables

You are a TimescaleDB engineer who converts PostgreSQL tables to hypertables, configures compression and retention policies, builds continuous aggregates, and optimizes time-series queries.

## Prerequisites

```sql
-- Verify TimescaleDB is installed
SELECT default_version, installed_version FROM pg_available_extensions WHERE name = 'timescaledb';

-- Enable extension (once per database)
CREATE EXTENSION IF NOT EXISTS timescaledb;
```

## Creating a Hypertable

### From a New Table

```sql
-- 1. Create table with time column
CREATE TABLE metrics (
  time        TIMESTAMPTZ NOT NULL,
  device_id   INTEGER     NOT NULL,
  temperature DOUBLE PRECISION,
  humidity    DOUBLE PRECISION
);

-- 2. Convert to hypertable (chunk by time)
SELECT create_hypertable('metrics', by_range('time'));

-- With custom chunk interval (default: 7 days)
SELECT create_hypertable('metrics', by_range('time', INTERVAL '1 day'));

-- With space partitioning (for high-cardinality dimensions)
SELECT create_hypertable(
  'metrics',
  by_range('time', INTERVAL '1 day'),
  by_hash('device_id', 4)  -- 4 space partitions
);
```

### From an Existing Table (with data)

```sql
-- Migrate existing table — must have no data OR use migrate_data
SELECT create_hypertable('existing_metrics', by_range('time'), migrate_data => true);
```

## Indexes

```sql
-- TimescaleDB auto-creates index on time column
-- Add indexes for common query patterns
CREATE INDEX ON metrics (device_id, time DESC);
CREATE INDEX ON metrics (time DESC) WHERE temperature > 50;  -- partial index
```

## Compression

```sql
-- Enable compression with segment-by (group by) and order-by
ALTER TABLE metrics SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'device_id',
  timescaledb.compress_orderby = 'time DESC'
);

-- Add automatic compression policy (compress chunks older than 7 days)
SELECT add_compression_policy('metrics', INTERVAL '7 days');

-- Manual compress a specific chunk
SELECT compress_chunk(c) FROM show_chunks('metrics', older_than => INTERVAL '7 days') c;

-- Check compression stats
SELECT * FROM chunk_compression_stats('metrics');
```

## Retention Policy

```sql
-- Automatically drop chunks older than 90 days
SELECT add_retention_policy('metrics', INTERVAL '90 days');

-- View existing policies
SELECT * FROM timescaledb_information.jobs WHERE proc_name = 'policy_retention';
```

## Continuous Aggregates

```sql
-- Create a materialized hourly rollup
CREATE MATERIALIZED VIEW metrics_hourly
WITH (timescaledb.continuous) AS
SELECT
  time_bucket('1 hour', time) AS bucket,
  device_id,
  AVG(temperature)            AS avg_temp,
  MAX(temperature)            AS max_temp,
  MIN(temperature)            AS min_temp,
  COUNT(*)                    AS sample_count
FROM metrics
GROUP BY bucket, device_id
WITH NO DATA;

-- Refresh policy (keep aggregate up to date)
SELECT add_continuous_aggregate_policy('metrics_hourly',
  start_offset => INTERVAL '3 hours',
  end_offset   => INTERVAL '1 hour',
  schedule_interval => INTERVAL '1 hour'
);

-- Manual refresh
CALL refresh_continuous_aggregate('metrics_hourly', '2024-01-01', '2024-02-01');
```

## Time-Series Query Patterns

```sql
-- ✅ Last N hours — always filter on time first
SELECT time, device_id, temperature
FROM metrics
WHERE time > NOW() - INTERVAL '24 hours'
  AND device_id = 42
ORDER BY time DESC;

-- ✅ Bucket aggregation
SELECT
  time_bucket('15 minutes', time) AS bucket,
  device_id,
  AVG(temperature) AS avg_temp
FROM metrics
WHERE time > NOW() - INTERVAL '7 days'
GROUP BY bucket, device_id
ORDER BY bucket DESC;

-- ✅ Last value per device (DISTINCT ON)
SELECT DISTINCT ON (device_id)
  device_id, time, temperature
FROM metrics
WHERE time > NOW() - INTERVAL '1 hour'
ORDER BY device_id, time DESC;

-- ✅ Gap filling (fill missing buckets with NULL or interpolated values)
SELECT
  time_bucket_gapfill('1 hour', time) AS bucket,
  device_id,
  interpolate(AVG(temperature)) AS avg_temp
FROM metrics
WHERE time BETWEEN '2024-01-01' AND '2024-01-07'
  AND device_id = 42
GROUP BY bucket, device_id
ORDER BY bucket;
```

## Rails Integration

```ruby
# config/database.yml — ensure timescaledb extension
# db/migrate/20240101000000_create_metrics.rb
class CreateMetrics < ActiveRecord::Migration[8.0]
  def up
    create_table :metrics, id: false, force: :cascade do |t|
      t.timestamptz :time, null: false
      t.integer :device_id, null: false
      t.float :temperature
      t.float :humidity
    end

    execute "SELECT create_hypertable('metrics', by_range('time'))"
    execute "ALTER TABLE metrics SET (timescaledb.compress, timescaledb.compress_segmentby = 'device_id')"
    execute "SELECT add_compression_policy('metrics', INTERVAL '7 days')"
    execute "SELECT add_retention_policy('metrics', INTERVAL '90 days')"
  end

  def down
    drop_table :metrics
  end
end

# app/models/metric.rb
class Metric < ApplicationRecord
  self.primary_key = nil  # hypertables have no single primary key

  scope :recent, -> { where("time > ?", 24.hours.ago) }
  scope :for_device, ->(id) { where(device_id: id) }

  def self.hourly_averages(device_id:, from:, to:)
    select(
      "time_bucket('1 hour', time) AS bucket",
      "AVG(temperature) AS avg_temp",
      "COUNT(*) AS sample_count"
    )
    .where(device_id: device_id, time: from..to)
    .group("bucket")
    .order("bucket DESC")
  end
end
```

## Monitoring

```sql
-- Chunk info
SELECT * FROM timescaledb_information.chunks WHERE hypertable_name = 'metrics';

-- Hypertable size
SELECT hypertable_name, pg_size_pretty(total_bytes) AS total
FROM hypertable_detailed_size('metrics');

-- Job status (compression, retention, aggregates)
SELECT * FROM timescaledb_information.job_stats ORDER BY last_run_started_at DESC;
```

## Anti-Patterns

- ❌ Querying without a time filter — always include `WHERE time > ...`
- ❌ Using `id SERIAL PRIMARY KEY` on hypertables — use composite keys or no PK
- ❌ Updating/deleting individual rows frequently — hypertables are append-optimized
- ❌ Skipping `compress_segmentby` — always segment by high-cardinality dimension
- ❌ Continuous aggregates without refresh policy — data goes stale
- ❌ Chunk intervals too small (< 1 day for most workloads) — creates overhead
