# Liquibase Script Guidelines

## Overview

This document provides guidelines for preparing Liquibase migration scripts for any project on the RedShift platform. This guideline is based on the scripts for catalog-db-core and is subject to change with customized requirements. All database changes must be versioned, repeatable, and follow the conventions described below.

---

## Project Structure

```
changelog/
├── db.changelog-master.yaml          # Master changelog (entry point)
├── db.changelog-vX.0Y.yaml            # Version-specific changelogs for example db.changelog-v1.01.yaml
├── catalog_db_permission_grant.sql   # Permission grants (always-run)
└── releases/
    └── v1.X/                         # Version folder with SQL scripts
        ├── tables/
        ├── functions/
        ├── views/
        ├── indexes/
        ├── constraints/
        ├── data/
        ├── comments/
        └── security/
```

---

## Step-by-Step: Adding a New Migration

### 1. Determine the Next Version Number

Check the existing `db.changelog-v1.X.yaml` files in `changelog/` and increment from the last version. For example, if the latest is `v1.39`, your new version is `v1.40`.

### 2. Create the Version Folder

```
changelog/releases/v1.40/
```

### 3. Organize SQL Files by Object Type

Place your SQL files in the appropriate subfolder using a numeric prefix for ordering:

| Subfolder        | Purpose                                    | Example                           |
|------------------|--------------------------------------------|-----------------------------------|
| `tables/`        | CREATE TABLE, ALTER TABLE                  | `001-common-tables.sql`           |
| `functions/`     | Functions & stored procedures              | `001-common-routines.sql`         |
| `views/`         | CREATE/ALTER VIEW                          | `001-common-views.sql`            |
| `indexes/`       | CREATE INDEX                               | `001-indexes.sql`                 |
| `constraints/`   | ADD CONSTRAINT, UNIQUE, FK                 | `001-constraints.sql`             |
| `data/`          | INSERT/UPDATE seed/reference data          | `001-seed-data.sql`               |
| `comments/`      | COMMENT ON TABLE/COLUMN                    | `001-common-comments.sql`         |
| `security/`      | GRANT/REVOKE permissions                   | `001-permission-grants.sql`       |

### 4. File Naming Convention

```
<NNN>-<schema>-<object-type>.sql
```

- **NNN**: Three-digit numeric prefix (001, 002, ...) for execution order
- **schema**: The target schema name (e.g., `common`, `gracenote`, `tmdb`, `justwatch`, `visibility`)
- **object-type**: Descriptive suffix (`tables`, `routines`, `indexes`, etc.)

**Examples:**
- `001-common-tables.sql`
- `002-gracenote-import-tables.sql`
- `001-common-routines.sql`
- `002-tmdb-routines.sql`

### 5. Create the Version Changelog YAML

Create `changelog/db.changelog-v1.40.yaml`:

```yaml
databaseChangeLog:
  - changeSet:
      id: v1.40-start
      author: your-name
      labels: "version-1.40"
      context: "all"
      comment: "Tag the database for rollback before v1.40 changes"
      changes:
        - tagDatabase:
            tag: v1.40

  - changeSet:
      id: v1.40-001-tables
      author: your-name
      labels: "version-1.40,tables"
      context: "schema-change"
      comment: "Add new tables for feature XYZ"
      changes:
        - sqlFile:
            path: releases/v1.40/tables/001-common-tables.sql
            relativeToChangelogFile: true
            splitStatements: true
            stripComments: false

  - changeSet:
      id: v1.40-002-functions
      author: your-name
      labels: "version-1.40,functions"
      context: "schema-change"
      comment: "Add/update routines for feature XYZ"
      runOnChange: true
      changes:
        - sqlFile:
            path: releases/v1.40/functions/001-common-routines.sql
            relativeToChangelogFile: true
            splitStatements: false
            stripComments: false

  - changeSet:
      id: v1.40-end
      author: your-name
      labels: "version-1.40"
      context: "all"
      comment: "Tag the database to mark v1.40 as complete"
      changes:
        - tagDatabase:
            tag: v1.40-end
```

**Tag & Label Reference:**

| Attribute  | Purpose                                                                 |
|------------|-------------------------------------------------------------------------|
| `labels`   | Categorize changeSets for selective execution (`--labels version-1.40`) |
| `context`  | Control which environments run the changeSet (e.g., `schema-change`, `seed-data`, `test-only`) |
| `comment`  | Human-readable description of what the changeSet does                   |
| `tagDatabase` | Creates a rollback point — place in the **first** changeSet of each version |

**Using tags for rollback:**

```bash
# Roll back to the tag created at the start of v1.40
./scripts/liquibase.sh rollback --tag v1.40

# Run only changeSets with a specific label
./scripts/liquibase.sh update --labels "version-1.40"

# Run only changeSets matching a context
./scripts/liquibase.sh update --contexts "schema-change"
```

### 6. Register in the Master Changelog

Add an include entry in `db.changelog-master.yaml`:

```yaml
databaseChangeLog:
  # ... existing includes ...

  ############################################################################
  # v1.40
  #
  # Add new tables and update routines for feature XYZ.
  ############################################################################

  - include:
      file: db.changelog-v1.40.yaml
      relativeToChangelogFile: true
```

---

## SQL Script Writing Rules

### General Rules

1. **Always use `IF NOT EXISTS`** for CREATE TABLE and CREATE INDEX statements
2. **Always use `CREATE OR REPLACE`** for functions, views, and procedures
3. **Terminate statements with `;`** — each statement on its own line
4. **Use lowercase** for all SQL keywords and identifiers
5. **Include schema prefix** on all objects (e.g., `common.media`, not just `media`)
6. **No `DROP` statements** unless explicitly justified and approved

### Tables

```sql
CREATE TABLE IF NOT EXISTS common.my_new_table (
    id              bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name            text NOT NULL,
    created_at      timestamptz NOT NULL DEFAULT now(),
    updated_at      timestamptz NOT NULL DEFAULT now()
);
```

### Functions / Stored Procedures

```sql
CREATE OR REPLACE FUNCTION common.my_function(
    p_param1 text,
    p_param2 integer
)
RETURNS void
LANGUAGE plpgsql
AS $$
BEGIN
    -- implementation
END;
$$;
```

### Indexes

```sql
CREATE INDEX IF NOT EXISTS idx_my_table_column
    ON common.my_table (column_name);
```

### Seed Data

```sql
INSERT INTO common.reference_table (code, name)
VALUES ('CODE1', 'Description 1'),
       ('CODE2', 'Description 2')
ON CONFLICT (code) DO NOTHING;
```

---

## ChangeSet Best Practices

| Attribute          | When to Use                                              |
|--------------------|----------------------------------------------------------|
| `runOnChange: true`| For functions/views/procedures (re-run when SQL changes) |
| `runAlways: true`  | For permission grants and security scripts               |
| `splitStatements: true` | For DDL scripts with multiple statements           |
| `splitStatements: false`| For function/procedure bodies (contains `$$`)       |
| `stripComments: false`  | Always — preserve SQL comments in scripts           |

### ChangeSet ID Convention

```
v<version>-<sequence>-<description>
```

Examples:
- `v1.40-001-create-new-tables`
- `v1.40-002-add-crud-functions`
- `v1.40-003-seed-data`

---

## Execution Order Within a Version

Follow this order for dependencies:

1. **Extensions** (if needed)
2. **Types / Enums**
3. **Tables** (parent tables before child tables)
4. **Indexes**
5. **Constraints**
6. **Functions / Procedures**
7. **Views**
8. **Seed / Reference Data**
9. **Comments**
10. **Security / Permissions**

---

## Testing Your Migration

### Local Verification

```bash
# Start local RedShift simulator
docker-compose up -d

# Run Liquibase update
./scripts/liquibase.sh update

# Run unit tests
./scripts/run-unit-sql-tests.sh

# Run migration verification
./scripts/run-migration-verification.sh
```

### Pre-PR Checklist

- [ ] SQL passes `sqlfluff lint` (see `.sqlfluff` config)
- [ ] YAML passes `yamllint` (see `.yamllint` config)
- [ ] Migration runs cleanly on a fresh database (`liquibase update`)
- [ ] Migration is idempotent (can run twice without errors)
- [ ] Rollback is possible or documented
- [ ] No hardcoded environment-specific values
- [ ] Unit tests pass
- [ ] Version changelog is registered in master changelog

---

## Common Patterns

### Adding a Column

```sql
ALTER TABLE common.my_table
    ADD COLUMN IF NOT EXISTS new_column text;
```

### Modifying a Function (runOnChange)

Simply update the function body in its SQL file. Since the changeSet uses `runOnChange: true`, Liquibase will detect the change and re-execute.

### Adding Reference/Seed Data

Use `ON CONFLICT DO NOTHING` or `ON CONFLICT DO UPDATE` to make inserts idempotent:

```sql
INSERT INTO common.lookup (code, label)
VALUES ('NEW', 'New Value')
ON CONFLICT (code) DO UPDATE SET label = EXCLUDED.label;
```

### Permissions (Always-Run)

Permission scripts use `runAlways: true` to ensure grants are applied on every deployment:

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA common TO readonly_role;
GRANT EXECUTE ON ALL FUNCTIONS IN SCHEMA common TO app_role;
```

---

## What NOT to Do

- **Do NOT modify existing changeSets** that have already been deployed — Liquibase checksums will fail
- **Do NOT use `DROP TABLE`** without explicit approval
- **Do NOT put multiple unrelated changes** in a single changeSet
- **Do NOT skip version numbers** without documented reason
- **Do NOT include credentials** or environment-specific connection strings in SQL files
- **Do NOT use `public` schema** — always specify the target schema

---

## Branch Strategy for Migrations

1. Create a feature branch: `feature/mc-XXX-description`
2. Add your migration version folder and changelog YAML
3. Test locally with `docker-compose up` + `liquibase update`
4. Open a PR — CI will run `liquibase-test.yml` and `schema-diff.yml` workflows
5. After merge to main, the migration applies to shared environments

---

## Quick Reference: Available Schemas

| Schema               | Purpose                          |
|----------------------|----------------------------------|
| `common`             | Core shared domain tables        |
| `gracenote`          | Gracenote provider data          |
| `gracenote_import`   | Gracenote ETL staging            |
| `justwatch`          | JustWatch provider data          |
| `justwatch_import`   | JustWatch ETL staging            |
| `tmdb`               | TMDB provider data               |
| `tmdb_import`        | TMDB ETL staging                 |
| `boxofficepro`       | BoxOfficePro provider data       |
| `boxofficepro_import`| BoxOfficePro ETL staging         |
| `visibility`         | Access control / permissions     |
| `legacy`             | Deprecated objects               |

---

## Appendix: Ideal Repository Structure

```
catalog-db-core/
├── .devcontainer/                              # Dev container configuration
├── .github/
│   └── workflows/
│       ├── ci.yml                              # Main CI pipeline
│       ├── dependency-submission.yml           # Dependency tracking
│       ├── documentation.yml                   # Docs generation
│       ├── liquibase-test.yml                  # Migration test pipeline
│       ├── pr-labeler.yml                      # Auto PR labeling
│       └── schema-diff.yml                     # Schema diff on PRs
├── changelog/                                  # ★ LIQUIBASE MIGRATIONS ★
│   ├── db.changelog-master.yaml               # Master entry point
│   ├── db.changelog-v1.0.yaml                 # Version changelogs
│   ├── db.changelog-v1.1.yaml
...
│   ├── db.changelog-v1.39.yaml
│   ├── db.changelog-v1.40.yaml
│   ├── catalog_db_permission_grant.sql        # Permission grants (always-run)
│   └── releases/                              # SQL scripts organized by version
│       ├── v1.0/                              # Baseline / init-db
│       │   ├── types/
│       │   │   └── 001-custom-types.sql
│       │   ├── tables/
│       │   │   ├── 001-common-tables.sql
│       │   ├── functions/
│       │   │   ├── 001-common-samples.sql
│       │   ├── views/
│       │   │   └── 001-common-views.sql
│       │   ├── indexes/
│       │   │   ├── 001-common-indexes.sql
│       │   ├── data/
│       │   │   ├── 001-common-inserts.sql
│       │   └── security/
│       │       └── 001-permission-grants.sql
│       ├── v1.1/                              # 001-etl-scripts
│       │   └── functions/
│       │       └── 001-common-etl-routines.sql
...
│       └── v1.40/                             # Permissions (always-run)
│           └── security/
│               └── 001-permission-grants.sql
├── docs/
│   └── plans/                                 # Planning & design documents
├── postman/                                   # API test collections
├── scripts/
│   ├── liquibase.sh                           # Main CLI wrapper (20+ commands)
│   ├── run-migration-verification.sh          # CI migration verification
│   └── run-unit-sql-tests.sh                  # SQL unit test runner
├── tests/
│   └── unit/
│       └── sql/
│           ├── 001_schema_and_liquibase.sql
│           ├── 002_seed_data.sql
│           ├── 003_domain_contracts.sql
│           ├── 004_constraints_and_indexes.sql
│           ├── 005_schema_comments.sql
│           ├── 006_table_completeness.sql
│           ├── 007_routine_completeness.sql
│           └── 008_seed_data_completeness.sql
├── .gitignore
├── .sqlfluff                                  # SQL linting rules
├── .sqlfluffignore
├── .yamllint                                  # YAML linting config
├── docker-compose.yml                         # RedShift simulator container
├── liquibase.properties                       # Liquibase connection config
├── pytest.ini                                 # Test runner config
├── requirements.txt                           # Python CI dependencies
├── CODEOWNERS
├── README.md
├── DEVELOPER_GUIDE.md
└── LIQUIBASE_BEST_PRACTICES.md
```
