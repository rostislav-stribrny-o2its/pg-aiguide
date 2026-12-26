---
name: db-design-postgres-tables
description: |
  Use this skill for general PostgreSQL table design.

  **Trigger when user asks to:**
  - Design PostgreSQL tables, schemas, or data models when creating new tables and when modifying existing ones.
  - Choose data types, constraints, or indexes for PostgreSQL
  - Create user tables, order tables, reference tables, or JSONB schemas
  - Understand PostgreSQL best practices for normalization, constraints, or indexing
  - Design update-heavy, upsert-heavy, or OLTP-style tables


  **Keywords:** PostgreSQL schema, table design, data types, PRIMARY KEY, FOREIGN KEY, indexes, B-tree, GIN, JSONB, constraints, normalization, BCNF, lookup tables, identity columns, partitioning

  Binding table rules of this stack (standard columns, keys, constraints, naming) plus a non-binding PostgreSQL reference for data types, indexing, JSONB and partitioning.
license: Apache-2.0
metadata:
  author: tigerdata
---

# PostgreSQL Table Design

Target: **PostgreSQL 18**. The schema is changed only by Flyway migrations (`db-flyway-migrations`);
the application accesses it with Spring Data JDBC and `JdbcClient`.

This file holds the **binding rules** of the stack. General PostgreSQL knowledge (all data types,
index kinds, partitioning, extensions, JSONB, update/insert-heavy tables) is in
[reference.md](reference.md) and is **not binding** — use it to choose among options the binding
rules leave open.

**Step 0 — load the application supplement.** Before applying this skill, list
`.agents/skills/app-*/SKILL.md` and load every one whose description names this skill. Such a
supplement (an application skill, name prefix `app-`) carries the application's values and overrides
this skill on the same point.

## Binding rules

- **Normalize to at least BCNF, aim for 5NF** in the logical model; denormalize only for measured,
  high-ROI reads, and record why (ADR-STACK-00005 point 2).
- **Integrity in the database, business logic in the services.** Declarative constraints (PK, FK,
  UNIQUE, CHECK, EXCLUDE, NOT NULL) belong here; no triggers or procedures with business logic. A
  trigger may only guard integrity or immutability (example: an append-only table) (ADR-STACK-00005
  point 3).
- **Primary key** on every entity table: `BIGINT GENERATED ALWAYS AS IDENTITY (MAXVALUE
  9007199254740991)` — the bound 2^53−1 keeps every ID exact as a JSON number. **Never `UUID` as a
  primary key**; an opaque public identifier, when really needed, is a separate `UNIQUE` column.
- **Enumerated values and code lists are lookup tables** with a foreign key — never
  `CREATE TYPE … AS ENUM` and never a column with `CHECK (… IN (…))` (ADR-STACK-00005 point 8, `DB-004`):
  - **System enums** (values fixed by code and shipped in `V` migrations): `code VARCHAR(n) PRIMARY KEY`
    (the stable value the aggregate stores) + `name`, referenced by
    `VARCHAR(n) REFERENCES <lookup> (code)` (canonical `counter_status` in
    `backend/backend-service/src/main/resources/db/migration/V00010__create_counter.sql`).
  - **Admin-managed code lists** (maintained by administrators at runtime):
    `id BIGINT GENERATED ALWAYS AS IDENTITY (MAXVALUE 9007199254740991) PRIMARY KEY`,
    `code VARCHAR(n) NOT NULL UNIQUE`, `name` (plus `version` and audit columns if editable as an
    aggregate root), referenced by `BIGINT REFERENCES <codelist> (id)`.
  - An existing free-text status column is migrated to a lookup table with a foreign key
    (`ADD CONSTRAINT … FOREIGN KEY … NOT VALID`, validated separately, `db-postgres-database-migration`)
    in a **new** migration — never `CHECK (… IN (…))` and never an edit of an applied migration.
- **Types:** `TIMESTAMPTZ` for instants (never `timestamp` without zone, `timetz` or a precision
  like `timestamptz(0)`; the one exception is ShedLock's own table, `be-scheduling-shedlock`), `DATE`
  for dates, `NUMERIC(p,s)` for money and every exact quantity (never float, never `money`),
  `BIGINT` for IDs, `INTEGER` where the range fits, `BOOLEAN NOT NULL`, identity never `serial`.
- **Strings with a limit:** `text` + `CHECK (length(col) <= n)`, or `varchar(n)` where the
  repository's existing migrations already use it — one style per schema, never mixed. The limit
  equals the `@Size(max = n)` of the API model (`be-api-contract-first`). No `char(n)`.
- **NOT NULL** wherever the value is required; **DEFAULT** for common values.
- **Row-level security** only by explicit project decision; authorization lives in the application.

### Standard columns (ADR-STACK-00005 points 10, 15)

```sql
id          BIGINT GENERATED ALWAYS AS IDENTITY (MAXVALUE 9007199254740991) PRIMARY KEY,
-- … business columns …
version     BIGINT NOT NULL DEFAULT 0,                 -- aggregate root only: optimistic locking (@Version)
created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
created_by  BIGINT,                                    -- person/account ID; write without a user uses the named technical principal ID (ADR-STACK-00005 pt 15)
updated_by  BIGINT                                     -- add NOT NULL (and FK if accounts are retained) per docs/design/database/
```

- `id` + `version` on every aggregate root; `created_at`, `updated_at`, `created_by`, `updated_by`
  on every table holding user data. Lookup tables and pure junction tables have none of the four.
  `persons` is an *example* name of the application's person table.
  Template default: `created_by`/`updated_by` carry no foreign key so hard deletion of a person or
  account stays unblocked (comment of
  `backend/backend-service/src/main/resources/db/migration/V00013__add_audit_columns.sql`, same
  principle as ADR-STACK-00012 point 3 for audit and history). Where an application stores human and
  technical actors in one user-account table whose rows are retained rather than hard-deleted,
  `docs/design/database/` may require `NOT NULL` and a foreign key
  `REFERENCES <accounts> (id) ON DELETE RESTRICT`.
- **Who fills them:** the service, on every write — times from the injected `Clock`, the actor from
  `AppAuthentication.personId()` (`be-oauth2-resource-server`) for user writes, or the ID of the
  named **technical principal** (ADR-STACK-00005 point 15, ADR-STACK-00012 point 1) for writes
  without a user (scheduled jobs, source takeovers, retention or outbox runs without a user) —
  **never `NULL` and never an invented person**.
  The database `DEFAULT now()` only covers an insert by plain SQL (migrations, test data). No
  trigger and no Spring Data auditing sets them.
- **Open application decisions (`docs/design/database/`):** each application decides and records:
  1. how a technical principal is represented so one `BIGINT` column holds person and principal IDs
     without ambiguity (for example, one user-account table with a kind, or a disjoint ID range that
     never meets person IDs);
  2. what goes into `created_by`/`updated_by` for a job or async task started by a user (actor
     "uživatel přes úlohu", ADR-STACK-00012 point 1 — e.g. the starting user's ID);
  3. where a job obtains its technical principal's ID at run time.
- **Verification:** once the technical principal representation exists, add an integration test
  proving a scheduled job's write stores the named technical principal's ID in `created_by`/`updated_by`,
  never `NULL`.
- Deletion is hard; validity from–to only where the specification asks for it. Change history
  (who, when, what, from which value to which) is a separate decision of the specification.
- Index `created_by`/`updated_by` only when a query filters on them.

### Keys, constraints, indexes

- **Every FK states `ON DELETE`:** `RESTRICT` by default; `CASCADE` only for rows that belong to the
  parent (junction rows, parts of the same aggregate); `SET NULL` only for an optional reference
  whose loss is acceptable. `ON UPDATE` is never needed (identity keys do not change).
- **Index every FK column** (PostgreSQL does not), plus columns that are actually filtered, joined
  or sorted on. FK columns that already lead the primary key or a `UNIQUE` constraint are indexed by
  it: a second index on the same leading columns only costs every write (guard `ForeignKeyIndexIT`).
- **UNIQUE:** plain `UNIQUE` when every column is `NOT NULL`. When a column of the key is nullable,
  decide: `UNIQUE NULLS NOT DISTINCT` if at most one `NULL` row is allowed, plain `UNIQUE` if many
  are.
- **CHECK** passes `NULL`; combine with `NOT NULL` where the value is required.
- **EXCLUDE** (GiST) for non-overlap rules, e.g. `EXCLUDE USING gist (room_id WITH =, period WITH &&)`.

### Naming

- `snake_case`, unquoted. Primary key `id`; foreign key `<referenced table, singular>_id`.
- Table names: plural (`persons`, `roles`, `counters`) across all schemas — one convention
  everywhere. Exceptions: uncountable nouns (example: `inventory`) and
  library-defined names (`shedlock`). Avoid reserved words (`user`, `order`).
- PostgreSQL cuts a name to 63 bytes. A service that maps a violation by the name of its constraint takes the stored name,
  and an IT compares the constant with `pg_constraint`.
- Index names: `idx_<table>_<columns>` (also a `CREATE UNIQUE INDEX`); an inline `PRIMARY KEY` / `UNIQUE` /
  `REFERENCES` / `CHECK` keeps PostgreSQL's generated name, as every migration does. A constraint named
  explicitly (`ADD CONSTRAINT`, `NOT VALID` then `VALIDATE`, `EXCLUDE`) is named the way PostgreSQL names
  its own, `<table>_<columns>_<pkey|key|fkey|check|excl>`, so it starts with the table name and a table
  rename finds it by that prefix; never `fk_user` or `orders_status_nn`.

#### Module prefixes (only when the application declares them)

Objects of one module sort and read together in the database: one schema holds every module
(ADR-STACK-00005 point 12). This is a naming convention only: no grants per module, no PL/pgSQL layer.
The rule applies to **new** database objects only; existing objects keep their names, including the
tables of the canonical module `counter`. The module → prefix list is the application's value (its
`app-*` supplement and `docs/design/database/`); this skill declares none. Without a declared list there
are no prefixes.

| Object | Name | Example (module `fin`) |
|---|---|---|
| prefix | 2–4 lowercase letters + `_`, one per module, unique | `fin_` |
| table | `<prefix><plural noun>` | `fin_invoices`, `fin_invoice_items` |
| view | `<prefix>v_<name>` | `fin_v_open_invoices` |
| materialized view | `<prefix>mv_<name>` | `fin_mv_monthly_totals` |
| function (integrity, immutability or audit only, ADR-STACK-00005 point 3) | `<prefix>fn_<name>` | `fin_fn_forbid_update` |
| trigger | `trg_<table>_<purpose>` (the table already carries the prefix) | `trg_fin_invoices_append_only` |
| sequence (explicit ones only; identity columns keep the generated name) | `<prefix>seq_<name>` | `fin_seq_invoice_number` |
| index | unchanged: `idx_<table>_<columns>` | `idx_fin_invoices_customer_id` |
| inline PK / FK / UNIQUE / CHECK | unchanged: PostgreSQL's generated name (it contains the table name) | `fin_invoices_pkey` |
| primary key column | unchanged: `id` | `id` |
| foreign key column | `<referenced table, singular, WITHOUT prefix>_id` | `invoice_id` (not `fin_invoice_id`) |

- The prefix is the module of the Java package that owns the table. Each table has exactly one owning
  module; a table shared by several modules belongs to the shared module (for example `core_`).
- Library tables (`shedlock`, `flyway_schema_history`) never get a prefix. Reference data (system enums
  and managed code lists, ADR-STACK-00005 point 8) follows the same rule: `fin_invoice_states`.
- An existing table gets its prefix only through a new migration: `ALTER TABLE … RENAME TO …`, together
  with its views, explicit sequences, `idx_<table>_*` indexes and the constraints and identity sequence
  derived from the old name. A deployed migration is never edited (ADR-STACK-00005 point 11). Whether and
  when to rename is the application's decision.

## Example (the one example set of the stack's database skills)

```sql
-- V00002__create_order_status.sql — lookup table, reference data in the migration
CREATE TABLE order_status (
    code  VARCHAR(30) PRIMARY KEY,
    name  VARCHAR(100) NOT NULL
);
INSERT INTO order_status (code, name) VALUES
    ('PENDING', 'Pending'), ('CONFIRMED', 'Confirmed'), ('CANCELLED', 'Cancelled');

-- V00003__create_customer.sql
CREATE TABLE customer (
    id          BIGINT GENERATED ALWAYS AS IDENTITY (MAXVALUE 9007199254740991) PRIMARY KEY,
    name        TEXT NOT NULL CHECK (length(name) <= 200),
    email       TEXT NOT NULL CHECK (length(email) <= 254),
    version     BIGINT NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by  BIGINT,
    updated_by  BIGINT
);
CREATE UNIQUE INDEX idx_customer_lower_email ON customer (LOWER(email));

-- V00004__create_customer_order.sql
CREATE TABLE customer_order (
    id               BIGINT GENERATED ALWAYS AS IDENTITY (MAXVALUE 9007199254740991) PRIMARY KEY,
    customer_id      BIGINT NOT NULL REFERENCES customer (id) ON DELETE RESTRICT,
    status           VARCHAR(30) NOT NULL DEFAULT 'PENDING' REFERENCES order_status (code),
    total_amount     NUMERIC(19,2) NOT NULL CHECK (total_amount >= 0),
    version          BIGINT NOT NULL DEFAULT 0,
    created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by       BIGINT,
    updated_by       BIGINT
);
CREATE INDEX idx_customer_order_customer_id ON customer_order (customer_id);
CREATE INDEX idx_customer_order_status ON customer_order (status);
CREATE INDEX idx_customer_order_created_at ON customer_order (created_at);

-- V00005__create_customer_note.sql — a child row without its own natural key
CREATE TABLE customer_note (
    id          BIGINT GENERATED ALWAYS AS IDENTITY (MAXVALUE 9007199254740991) PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customer (id) ON DELETE CASCADE,  -- notes die with the customer
    note        TEXT NOT NULL CHECK (length(note) <= 500),
    version     BIGINT NOT NULL DEFAULT 0,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by  BIGINT,
    updated_by  BIGINT
);
CREATE INDEX idx_customer_note_customer_id ON customer_note (customer_id);
```

## Gotchas

- Agent applies the skill without loading the `app-` supplement that names it — Step 0 first
- Agent leaves out `created_by`/`updated_by` or `version` — standard columns above
- Agent writes `NULL` or an invented person into `created_by`/`updated_by` from a scheduled job — use the named technical principal ID (ADR-STACK-00005 point 15, ADR-STACK-00012 point 1)
- Agent fills `updated_at`/`updated_by` with a trigger or Spring Data auditing — the service sets them
- Agent writes a FK without `ON DELETE` — `RESTRICT` unless the child belongs to the parent
- Agent forgets the index on a FK column — PostgreSQL does not create it
- Agent adds an index on columns that already lead the primary key or a `UNIQUE` constraint — that index serves them already
- Agent uses `UUID` as primary key or `serial` — bounded `BIGINT` identity
- Agent creates `ENUM` types or `CHECK (status IN (…))` for an enum column — always a lookup table with FK (`DB-004`, ADR-STACK-00005 point 8)
- Agent gives an admin-managed code list only a `code` PK without a bounded `BIGINT` identity PK — system enums use `code` PK, managed code lists use bounded `BIGINT` identity PK + unique `code` (ADR-STACK-00005 point 8)
- Agent uses `timestamp` without zone, `float` for money or `varchar` in a `text` schema — binding types
- Agent mixes naming conventions inside one schema — table names are plural (`persons`, `roles`, `counters`; exception: `shedlock`) and FKs are `<referenced table, singular>_id`
- Agent prefixes a foreign key column or a library table with a module prefix — Naming, module prefixes
- Agent treats partitioning, extensions or RLS in reference.md as defaults — only on decision

## Provenance

Modified for the Elysium Java base (PostgreSQL 18, Flyway, Spring Data JDBC) — this file has been changed from the original.
Source: [timescale/pg-aiguide](https://github.com/timescale/pg-aiguide), `skills/design-postgres-tables`,
Apache License 2.0 (see the repository `LICENSE` and `NOTICE`: Copyright 2025 Timescale, Inc., d/b/a Tiger Data).
Changes: bounded `bigint` identities (2^53−1) instead of UUID keys, BCNF/5NF, lookup tables instead of ENUM/CHECK lists,
no business logic or password hashing in the database, RLS only by explicit decision, outdated partition FK note corrected,
TimescaleDB references removed, `NUMERIC` for exact quantities; split into binding rules (this file) and a
non-binding reference (`reference.md`), standard columns, `ON DELETE` and naming rules, one example set, application-supplement loading step (Step 0).
