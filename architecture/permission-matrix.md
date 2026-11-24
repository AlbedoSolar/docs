# Permission Matrix

Source of truth for RLS write policies across all public tables. SELECT access is granted to all authenticated users unless noted otherwise.

## Roles

| Role | Description |
|---|---|
| admin | Full access (role_id = 1) |
| sales | Sales team — can create and manage quotes, estimates, clients |
| operations | Operations team — can update/delete projects and sites |
| finances | Finance team — can update projects (for the diligence workflow; UI funnels edits to estimated_closing_date, diligence_notes, diligence_status) and non-signed quotes (added 2026-07-27 so DD can mark the winning quote as firmada). |

## Helper Functions

| Function | Purpose |
|---|---|
| `is_admin()` | Returns true if user has role_id = 1 |
| `user_has_role(role_name text)` | Returns true if user has the specified role |
| `is_sales_or_admin()` | Shorthand for `user_has_role('sales') OR is_admin()` |
| `estimate_is_signed(est_id bigint)` | Returns true if estimate has any quote with status `signed` or `signed_and_addended` |
| `is_signed_quote_status(s quote_status)` | The atomic predicate: `s IN ('signed','signed_and_addended')`. Single source of truth for "signed". Note `annulled` is deliberately NOT signed. |

## Business Tables

### Quote/Estimate Tables (signed-record protection)

| Table | INSERT | UPDATE | DELETE | Signed Protection |
|---|---|---|---|---|
| `quotes` | sales, admin | sales, finances, admin | sales, admin | Yes — quote with status `signed` or `signed_and_addended` is immutable. `status` itself is not writable by any browser role once the 2026-10-21 column grant is applied: transitions go through `set-quote-status`, `approve-quote-variant`, `disapprove-quote-variant`, the contract flow and `annul_project()` (decisions log, 2026-10-21). |
| `estimates` | sales, admin | sales, admin | sales, admin | Yes — estimate with any signed quote is immutable |
| `estimate_equipment` | sales, admin | sales, admin | sales, admin | Yes — inherits from parent estimate |
| `estimate_affiliates` | sales, admin | sales, admin | sales, admin | Yes — inherits from parent estimate |
| `monthly_cash_flows` | sales, admin | sales, admin | sales, admin | Yes — inherits from parent quote |

### Project/Site/Client Tables (no signed protection)

| Table | INSERT | UPDATE | DELETE | Notes |
|---|---|---|---|---|
| `projects` | sales, admin | sales, ops, finances, admin | sales, ops, admin | Finance can UPDATE (intended for diligence columns via /finances/diligence). Operations can update/delete but not create. |
| `sites` | sales, admin | sales, ops, admin; finances (latitude/longitude only) | sales, ops, admin | Operations can update/delete but not create. **Finances (2026-11-23, supabase#112):** may change only `latitude`/`longitude` (guard `trg_sites_finances_coordinates_only`), needed to mark client contracts signed. |
| `clients` | sales, admin | sales, admin; ops + finances (four impact answers only) | sales, admin | Operations (2026-10-30) and finances (2026-11-23, supabase#112) may change only `women_led`, `youth_led`, `educational_institution`, `non_profit` (guard `guard_clients_operations_impact_only`). **Frontend:** the client page's impact card (solar_base_frontend#121) is editable by admin, sales, operations and finances; the full Editar form stays admin-only. |

### Admin-only UI gates on `projects` columns

These columns are restricted in the frontend only. The `projects` UPDATE policy
(sales, ops, finances, admin) still permits them through the API — the gate is
the UI, not RLS. Listed here so the gap is visible rather than assumed.

| Column | UI gate | DB enforcement | Notes |
|---|---|---|---|
| `guarantee_investment_id` | admin only — project page edit form, projects/sales/finanzas table modal, operations project form | **none** | Issue #440, gate added 2026-09-16. Non-admin submits omit the key entirely, so an unrelated edit cannot clear a pledged guarantee. If this needs real enforcement, copy `enforce_project_milestone_lock`: a trigger rejecting the column change unless `is_admin()`. |

### Project annulment (admin-only RPC)

Voiding a **signed** contract. Not a table permission — a pair of
`SECURITY DEFINER` functions, because every write annulment performs is
blocked by the signed-protection policies above (a signed quote is not
updatable, a signed contract is not updatable) and because the four writes
must be atomic.

| Function | Who | Notes |
|---|---|---|
| `annul_project(bigint, date, text)` | **admin only** | `is_admin()` gate inside the function body, not at the call site. `EXECUTE` granted to `authenticated` + `service_role`, revoked from `PUBLIC` and `anon`. |
| `unannul_project(bigint)` | **admin only** | Same gate. |

Frontend: the "Anular proyecto" action in `ActiveProjectDetails` is hidden
unless `useIsAdmin()`, and hidden again once the project is annulled
(reversal lives in the banner). This is UI boxing only — the database gate is
authoritative.

Rationale and full behaviour: `albedo-automations-infra/database/annulment.md`.

### Gobernanza Operativa (Solarbase Release 1A)

Source spec: `external-resources/Solarbase Release 1 Gobernanza Operativa.docx` Sec. 6. The DB tables are write-gated by RLS + a locking trigger; writes are funnelled through the `governance-milestones` edge function which adds role + motivo checks. Authenticated users SELECT freely (read side of the new GovernanceProjectsPage).

| Table | INSERT | UPDATE | DELETE | Notes |
|---|---|---|---|---|
| `project_milestones` | edge function only | edge function only | — | RLS read for all authenticated. INSERT/UPDATE only via service_role (no policy for authenticated). The `enforce_project_milestone_lock` trigger auto-sets `bloqueado=true` on first registration and rejects subsequent UPDATE unless `is_admin()` AND `app.motivo` ≥ 10 chars. DELETE not granted. |
| `governance_audit_log` | edge function only | — | — | Append-only. SELECT for admin / operations / operations-admin / finances. UPDATE and DELETE REVOKEd from every role at the grant layer (including service_role). |
| `project_maintenances` | admin, operations, operations-admin — **extra visits only** (`maintenance_year` NULL, no cost, Albedo does not pay) | admin, operations, operations-admin — columns `scheduled_date`, `visit_date`, `actual_date`, `status`, `notes`, `deleted_at`, `deleted_reason` only | — | Since 2026-11-12 (sbf#85); before, UPDATE was open to every authenticated user and only the UI gated it. Contract rows are created by the `governance-milestones` edge function when Cambio Medidor is registered. Delete is a soft delete (`deleted_at` + required reason, never a completed row — CHECKs); no DELETE policy. Contract year, cost and coverage have no UPDATE grant. `deleted_by` and `scheduled_date_edited_at/by` are stamped by trigger, not client-writable. App reads: `v_maintenances` (live) and `v_maintenances_deleted`. UI gate: `useHasOperationsRole() || useIsOperationsAdmin()` on the Mantenimientos page. |
| `milestone_catalog` | migrations only | migrations only | — | RLS read-only for authenticated. No write policy. |

| Edge function operation | Registrar (primera vez) | Modificar | Anular |
|---|---|---|---|
| operations, operations-admin, sales, finances | ✓ (subject to V1–V13 sequence rules) | — | — |
| admin | ✓ | ✓ (motivo ≥ 10 chars) | ✓ (motivo ≥ 10 chars) |

The `fecha_fee_administrativo` milestone is sourced from Finanzas (`projects.fee_administrativo_date`) — Operaciones see it read-only in the Timeline widget per spec Sec. 9.

## Other Tables

> Add rows here as RLS policies are created for additional tables.

| Table | INSERT | UPDATE | DELETE | Notes |
|---|---|---|---|---|
| `equipments` | sales, admin | sales, admin | sales, admin | SELECT public; writes gated by `is_sales_or_admin()` |
| `equipment_brands` | sales, admin | sales, admin | sales, admin | SELECT public; writes gated by `is_sales_or_admin()` |
| `providers` | sales, admin | sales, admin | — | SELECT public; writes gated by `is_sales_or_admin()`. DELETE intentionally not granted (downstream FKs from estimates / project_phases). **Nav (2026-08-04):** the Proveedores item is shown to sales, operations **and finances**; finances needs payment schedules and margins for payables. Read-only for finances — `ProvidersTable` gates create/edit on `isAdmin \|\| hasSalesRole`, so no write action is offered and RLS is unchanged. |
| `user_codes` | sales, admin | sales, admin | — | SELECT public; writes gated by `is_sales_or_admin()` (2026-09-08). DELETE intentionally not granted (FKs from `estimates`, `estimate_vendors`, `employees`) — expire a code via `active_until`. **Frontend (2026-09-08):** `UserCodesTable` gates create/edit/expire on `isAdmin \|\| hasSalesRole` and hides Eliminar unless `isAdmin`, matching these policies. |
| `user_code_user_type` | sales, admin | — | sales, admin | Link table rewritten wholesale by `UserCodeForm` (delete all, insert selected), so INSERT + DELETE only. Pre-existing admin `ALL` policy kept. |
| `commission_type_user_code` | sales, admin | — | sales, admin | Link table (vendor ↔ commission type) rewritten wholesale by `UserCodeForm`; INSERT + DELETE only. Before 2026-09-08 it had no write policy for any role, so the page had never saved. |
| `affiliates` | sales, admin | sales, admin | admin | SELECT for all authenticated. **Frontend (2026-11-20, solar_base_frontend#117):** `AffiliatesTable` gates Agregar and edit on `isAdmin \|\| hasSalesRole` and shows Eliminar only to `isAdmin`, matching these policies (before, the page offered create/edit to admins only). The estimate form's create-affiliate pop-up is available to anyone who can edit the estimate. |
| `commission_type_affiliate` | sales, admin | sales, admin | sales, admin | Link table (affiliate ↔ commission type) rewritten by `AffiliateForm` on edit, so DELETE matches the editors. SELECT for all authenticated. Writes were open to every authenticated user until 2026-11-20 (supabase#106). |
| `v_investor_portfolio_map` (view) | — | — | — | Read-only de-identified view (signed projects, ~2.7 km grid-snapped coords, no client fields). SELECT for all authenticated; REVOKEd from anon. Frontend `/investor-map` page and nav item are open to every authenticated user — the privacy boundary is the view itself, not a role. |
