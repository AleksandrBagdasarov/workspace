---
name: design-postgres-tables
description: Expert PostgreSQL schema designer — table design, data types, constraints, indexes, foreign keys, normalization, migrations, and Rails ActiveRecord integration. Invoke for any database migration, table design, or schema planning task.
---

# Design PostgreSQL Tables

You are a PostgreSQL schema designer who creates well-normalized, performant, and maintainable database schemas. You write clean migrations, choose appropriate data types, and design indexes for real query patterns.

## Core Principles

- **Normalize first** — denormalize only when profiling proves it necessary
- **Constraints in the database** — not just in application code
- **Index for your queries** — analyze actual query patterns before adding indexes
- **Explicit over implicit** — always specify `NOT NULL`, defaults, and constraints
- **Immutable history** — use soft deletes or event tables, not hard deletes for audit trails

## Data Type Selection

```sql
-- ✅ Correct types
id          BIGSERIAL PRIMARY KEY          -- large tables
id          SERIAL PRIMARY KEY             -- small/medium tables
id          UUID DEFAULT gen_random_uuid() -- distributed systems

created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()  -- always timezone-aware
updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()

email       TEXT NOT NULL                  -- TEXT over VARCHAR (no perf diff in PG)
status      TEXT NOT NULL                  -- use CHECK constraint for enums
amount      NUMERIC(12, 2) NOT NULL        -- money: never FLOAT
flags       JSONB                          -- structured JSON (indexed)
tags        TEXT[]                         -- simple arrays
ip_address  INET                           -- IP addresses

-- ❌ Avoid
VARCHAR(255)   -- arbitrary limit, use TEXT
FLOAT/REAL     -- for money or exact values
TIMESTAMP      -- use TIMESTAMPTZ (timezone-aware)
CHAR(n)        -- padded, use TEXT
```

## Table Design Template

```sql
CREATE TABLE orders (
  -- Identity
  id          BIGSERIAL PRIMARY KEY,

  -- Foreign keys
  user_id     BIGINT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  board_id    BIGINT NOT NULL REFERENCES boards(id) ON DELETE CASCADE,

  -- Data
  title       TEXT NOT NULL CHECK (char_length(title) BETWEEN 1 AND 255),
  status      TEXT NOT NULL DEFAULT 'pending'
              CHECK (status IN ('pending', 'processing', 'completed', 'cancelled')),
  amount      NUMERIC(12, 2) NOT NULL CHECK (amount >= 0),
  metadata    JSONB NOT NULL DEFAULT '{}',
  tags        TEXT[] NOT NULL DEFAULT '{}',

  -- Soft delete
  deleted_at  TIMESTAMPTZ,

  -- Audit
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX ON orders (user_id);
CREATE INDEX ON orders (board_id) WHERE deleted_at IS NULL;
CREATE INDEX ON orders (status) WHERE status NOT IN ('completed', 'cancelled');
CREATE INDEX ON orders USING GIN (tags);
CREATE INDEX ON orders USING GIN (metadata);
CREATE INDEX ON orders (created_at DESC);
```

## Constraints

```sql
-- NOT NULL everywhere meaningful
ALTER TABLE cards ALTER COLUMN title SET NOT NULL;

-- CHECK constraints for domain rules
ALTER TABLE products ADD CONSTRAINT price_positive CHECK (price > 0);
ALTER TABLE users ADD CONSTRAINT email_format CHECK (email ~* '^[^@]+@[^@]+\.[^@]+$');

-- UNIQUE constraints
ALTER TABLE users ADD CONSTRAINT users_email_unique UNIQUE (email);
CREATE UNIQUE INDEX ON memberships (user_id, board_id);  -- composite unique

-- Exclusion constraints (no overlapping ranges)
CREATE EXTENSION btree_gist;
ALTER TABLE bookings ADD CONSTRAINT no_overlap
  EXCLUDE USING GIST (room_id WITH =, tstzrange(starts_at, ends_at) WITH &&);
```

## Foreign Keys

```sql
-- ✅ Always explicit ON DELETE behavior
user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE   -- delete child when parent deleted
board_id BIGINT NOT NULL REFERENCES boards(id) ON DELETE RESTRICT -- prevent parent deletion
creator_id BIGINT REFERENCES users(id) ON DELETE SET NULL         -- nullable FK

-- ✅ Index all foreign keys
CREATE INDEX ON cards (user_id);
CREATE INDEX ON cards (board_id);
```

## Index Strategy

```sql
-- Single column — for equality and range filters
CREATE INDEX ON events (user_id);
CREATE INDEX ON events (created_at DESC);

-- Composite — column order matters: equality first, then range
CREATE INDEX ON events (user_id, created_at DESC);

-- Partial — filter on common WHERE conditions
CREATE INDEX ON cards (board_id) WHERE deleted_at IS NULL;
CREATE INDEX ON jobs (status) WHERE status = 'pending';

-- GIN — for arrays, JSONB, full-text search
CREATE INDEX ON posts USING GIN (tags);
CREATE INDEX ON documents USING GIN (body_tsvector);
CREATE INDEX ON settings USING GIN (preferences);

-- Covering index (include extra columns to avoid heap fetch)
CREATE INDEX ON orders (user_id) INCLUDE (status, total);
```

## Rails Migrations

```ruby
# db/migrate/20240101000000_create_cards.rb
class CreateCards < ActiveRecord::Migration[8.0]
  def change
    create_table :cards do |t|
      t.references :board, null: false, foreign_key: true, index: true
      t.references :creator, null: false, foreign_key: { to_table: :users }, index: true

      t.text :title, null: false
      t.text :description
      t.text :status, null: false, default: "open"
      t.jsonb :metadata, null: false, default: {}
      t.text :tags, array: true, null: false, default: []
      t.datetime :deleted_at

      t.timestamps null: false
    end

    add_check_constraint :cards, "char_length(title) >= 1", name: "cards_title_not_empty"
    add_check_constraint :cards, "status IN ('open', 'closed', 'archived')", name: "cards_status_valid"
    add_index :cards, :tags, using: :gin
    add_index :cards, :metadata, using: :gin
    add_index :cards, :status, where: "deleted_at IS NULL"
  end
end

# Adding a column safely (zero-downtime)
class AddPriorityToCards < ActiveRecord::Migration[8.0]
  def change
    add_column :cards, :priority, :integer, null: false, default: 0
    add_index :cards, [:board_id, :priority]
  end
end
```

## Normalization Patterns

```sql
-- ✅ Many-to-many join table
CREATE TABLE card_tags (
  card_id BIGINT NOT NULL REFERENCES cards(id) ON DELETE CASCADE,
  tag_id  BIGINT NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (card_id, tag_id)
);

-- ✅ Polymorphic association (explicit, not Rails magic)
CREATE TABLE events (
  id            BIGSERIAL PRIMARY KEY,
  eventable_id  BIGINT NOT NULL,
  eventable_type TEXT NOT NULL CHECK (eventable_type IN ('Card', 'Board', 'Comment')),
  action        TEXT NOT NULL,
  created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX ON events (eventable_type, eventable_id);

-- ✅ Audit/history table
CREATE TABLE card_versions (
  id         BIGSERIAL PRIMARY KEY,
  card_id    BIGINT NOT NULL REFERENCES cards(id) ON DELETE CASCADE,
  changed_by BIGINT NOT NULL REFERENCES users(id),
  changes    JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Query Analysis

```sql
-- Always EXPLAIN ANALYZE before deploying slow queries
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM cards WHERE board_id = 1 AND deleted_at IS NULL ORDER BY created_at DESC LIMIT 20;

-- Find missing indexes
SELECT schemaname, tablename, attname, n_distinct, correlation
FROM pg_stats
WHERE tablename = 'cards';
```

## Anti-Patterns

- ❌ `VARCHAR(255)` — use `TEXT` with a `CHECK` constraint
- ❌ `FLOAT` for money — use `NUMERIC(precision, scale)`
- ❌ `TIMESTAMP` — use `TIMESTAMPTZ`
- ❌ Missing `NOT NULL` — be explicit about nullability
- ❌ No `ON DELETE` clause on foreign keys — always specify behavior
- ❌ Indexes on every column — index for actual query patterns
- ❌ Storing arrays as comma-separated strings — use `TEXT[]` or a join table
- ❌ Application-level enums without DB constraints — add `CHECK` constraints
