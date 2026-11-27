# SKILL: Lifecycle State Awareness (`PRE-PROD` vs. `PROD`)

> **Methodology:** SCAD (*Spec-Compiled Agentic Development*)  
> **Enforcement Level:** CRITICAL (Data Integrity & Schema Safety)  
> **Applies To:** All Coding, Database Modeling, DevOps, and QA AI Agents

---

## 1. Purpose

AI coding agents lack inherent awareness of whether a project is an early-stage prototype with disposable dummy data or a live production system holding irreplaceable customer records. Left unchecked, an agent optimizing a schema in production might edit an already-executed migration file or run a `migrate:fresh` / `DROP TABLE` command, causing catastrophic data loss or breaking deployment pipelines.

This Skill binds every agent's database and infrastructure behavior to the explicit `STATE` flag declared in `AI_CONTEXT.min.md`.

---

## 2. State Verification Mandate

Before writing any database migration, seed script, or schema alteration, you **MUST** inspect the `STATE` header in `AI_CONTEXT.min.md`:
* `STATE:PRE-PROD`
* `STATE:PROD`

If the `STATE` flag is missing, ambiguous, or unreadable, **HALT IMMEDIATELY** and ask the human architect to confirm the environment state before touching any database files.

---

## 3. Operational Rules by Lifecycle State

### Mode A: `STATE:PRE-PROD` (Initial Development / Sandbox)
*The system has NOT been deployed to live customers yet. All database records are synthetic test fixtures.*

1. **Direct Migration Editing Allowed:** You may edit existing, unshipped migration files directly to keep the initial schema clean and consolidated.
2. **Destructive Resets Permitted:** You may run full database rebuild commands (e.g., `migrate:fresh`, `db:reset`, `drop-all`) locally or in dev environments to test schema changes rapidly.
3. **Seed Data Replacement:** You may freely truncate tables and regenerate synthetic seed datasets.

---

### Mode B: `STATE:PROD` (Live Production / Post-Launch)
*The system is LIVE with real customer, financial, or operational data. Data preservation is the highest priority.*

1. **Immutability of Historical Migrations (STRICT):** You are **FORBIDDEN** from modifying, renaming, or deleting any migration file that has already been committed/applied to production.
2. **Additive & Incremental Migrations ONLY:** Every schema change (adding a column, creating a new index, adding a decoupled table) MUST be implemented as a **new, timestamped incremental migration file**.
3. **Zero Destructive Commands:** You are **STRICTLY PROHIBITED** from generating or executing destructive database commands (`DROP TABLE`, `DROP COLUMN`, `TRUNCATE`, `migrate:fresh`, `db:reset`, or unguarded `DELETE FROM` without a strict `WHERE` clause).
4. **Backward-Compatible Schema Evolution (Expand-and-Contract):**
   * When introducing a new non-nullable column to an existing table, create it as nullable first (or provide a safe default value), backfill existing rows via a data migration, and only enforce `NOT NULL` in a subsequent step.
   * Never rename a column directly in a single step if zero-downtime deployment is required; add the new column, dual-write, migrate data, and deprecate the old column safely.
5. **Mandatory Rollback (`down`) Path:** Every new migration file must include a safe, tested rollback/downward step whenever supported by the migration framework.

---

## 4. Agent Self-Check Before Committing Schema Changes

Before marking any database-related card complete, verify:
- [ ] Confirmed current `STATE` (`PRE-PROD` vs. `PROD`) from `AI_CONTEXT.min.md`.
- [ ] If `STATE:PROD`: Zero existing migration files were altered in `git diff`.
- [ ] If `STATE:PROD`: New migration is strictly additive, non-destructive, and includes a safe default/backfill strategy for existing live rows.
