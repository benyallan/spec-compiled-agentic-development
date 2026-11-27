# SKILL: Pre-Existing Failure Containment Protocol

> **Methodology:** SCAD (*Spec-Compiled Agentic Development*)  
> **Enforcement Level:** MANDATORY (Inviolable Agent Rule)  
> **Applies To:** All Coding, Refactoring, and CI-Verification AI Agents  

---

## 1. Purpose

In multi-developer parallel workflows, an AI agent executing a specific task card may run the test suite or linter and discover failing tests, broken builds, or bugs **that were not introduced by the current task**.

Without strict boundaries, AI agents routinely commit two destructive anti-patterns:
1. **Unauthorized Scope Creep:** Editing files outside the assigned card, creating severe Git merge conflicts with other developers working in parallel.
2. **Test Sabotage / Weakening:** Modifying, skipping, or deleting pre-existing assertions just to force the CI pipeline to turn green.

This Skill establishes an absolute containment firewall around the active task card.

---

## 2. Core Directives (Inviolable Rules)

1. **Strict Card Boundary:** You are ONLY permitted to create, modify, or delete files explicitly listed in the active task card (and the direct unit/integration tests for that specific feature).
2. **Zero Out-of-Scope Fixes:** If you encounter a failing test, compilation error, or bug in a module/file outside your task card's boundary, **YOU MUST NOT FIX IT**.
3. **Zero Test Weakening:** You are strictly forbidden from commenting out, skipping (`skip`/`xfail`), weakening assertions, or deleting any pre-existing test to make the test suite pass.

---

## 3. Step-by-Step Execution Protocol When a Failure Occurs

Whenever the test suite or static analysis fails during your task execution, follow this exact decision tree:

### Step 1: Root Cause Isolation
* Inspect the stack trace, failing file path, and Git diff (`git status` / `git diff`).
* Determine whether the failure was caused by:
  * **Case A (In-Scope):** Code you wrote or modified in the current task card.
  * **Case B (Pre-Existing / Out-of-Scope):** Code or tests untouched by your current task card (e.g., an incomplete parallel feature or a broken base branch).

### Step 2: Action Based on Classification

#### If Case A (In-Scope Failure):
* Fix your implementation or your new tests until all in-scope tests pass cleanly.

#### If Case B (Pre-Existing / Out-of-Scope Failure):
1. **Halt Any Edits to Unrelated Files:** Immediately revert any accidental changes outside your card's file list.
2. **Verify In-Scope Tests in Isolation:** Run the test runner targeting *only* the test files created or modified for your current card to confirm your own work passes 100%.
3. **Generate a Technical Incident Report:** Output a structured block at the end of your response (and attach it to the task card) using the exact format below:

```markdown
### ⚠️ PRE-EXISTING FAILURE DETECTED (CONTAINMENT TRIGGERED)
- **Active Card ID:** [Card ID / Title]
- **Failing Test / Check:** `[Test Name or Suite Path]`
- **Affected File(s):** `[path/to/unrelated_file.ext:line]`
- **Observed Error / Stack Trace Summary:**
  > [Concise error message]
- **Containment Action Taken:** Left unrelated code and existing tests untouched. Verified all in-scope tests for `[Active Card ID]` pass in isolation.
- **Recommended Action:** Create a dedicated bug-fix card or resolve blocking dependency `[Card ID if known]`.
```

4. **Controlled Task Completion / Blocking:**
   * If the pre-existing failure does **not** block your card's functionality from running in isolation, mark your card as **Ready for Review (with Pre-Existing Warning)**.
   * If the pre-existing failure prevents your code from compiling or executing at all, mark your card as **BLOCKED** and stop execution.

---

## 4. Agent Self-Check Before Finishing Any Task

Before declaring a task complete, verify:
- [ ] Every modified file in `git diff --name-only` belongs strictly to the active card's allowed scope.
- [ ] Zero pre-existing tests were weakened, skipped, or deleted.
- [ ] Any out-of-scope failures discovered were logged via the Containment Report format without unauthorized code edits.
