---
name: odoo18-advanced-dev
description: Use when working on Odoo 16-19 modules or addons, including module scaffolding, backend Python models, XML views/QWeb, Owl/webclient/POS customizations, controllers, SCSS, asset bundles, registries, record rules, cron jobs, migrations, debugging, and performance tuning. Prefer this for Odoo terms such as _inherit, ir.rule, account.move, stock.move, hr.employee, res.users, wizard, TransientModel, manifest, QWeb, or point_of_sale.
---

# Odoo 16-19 Modern Development

Use this skill for modern Odoo backend + frontend work. Keep output short, source-based, and upgrade-safe.

## First steps

1. Inspect the target module and one nearby core reference before editing.
2. For web client patterns, inspect `web`.
3. For large Owl/POS app patterns, inspect `point_of_sale`.
4. State missing assumptions once, then proceed with the best source-backed default.
5. Prefer extending an existing module over inventing a new structure.

Read [references/repo-patterns.md](references/repo-patterns.md) for folder layout and asset placement.
Read [references/version-deltas.md](references/version-deltas.md) for 16->17->18->19 migration notes.
Read [references/anti-patterns.md](references/anti-patterns.md) when auditing or rewriting code.

## Working modes

- Build/extend: implement the smallest correct change and match local module conventions.
- Migrate: identify version-specific breakage first, then rewrite to the target version idiom.
- Debug/perf/audit: classify the failure, find the exact code path, then fix the highest-risk issue first.

## Non-negotiables

- Prefer `_inherit` over copying a full model or view.
- Prefer XPath view inheritance over replacing whole XML records.
- Prefer registries or `patch()` for JS behavior changes; fork core files only as a last resort.
- Keep manifest dependencies minimal but sufficient for every inherited model, service, controller, or asset bundle.
- Follow existing naming: module prefix in XML ids, classes, templates, JS registries, and assets.
- Do not put business logic in controllers or Owl components when it belongs in models or services.
- Call `super()` on CRUD and framework hooks unless intentionally replacing behavior.
- Use `fields.Command` in modern code instead of legacy x2many tuples when touching that code.
- Do not use `sudo()` as a shortcut for missing access rights; fix security explicitly.
- Use parameterized SQL only, and prefer ORM unless SQL is measurably justified.
- If a change touches security, add both access/rule coverage and a validation path.

## Backend `.py`

- Put persistent business logic in `models/`, request handlers in `controllers/`, transient flows in `wizard/`.
- Use `fields`, `api`, computed/inverse/search methods, constraints, and onchange only where each one fits.
- Keep compute methods batch-friendly; avoid per-record queries inside loops.
- Use `search_count()` instead of `len(search())` for counts.
- Prefer bulk `write()` and batch `create()` over record-by-record loops.
- Use `sudo()` only when the business case is explicit and documented.
- Prefer ORM methods over raw SQL; if SQL is necessary, isolate it and explain why.
- Add or update `security/ir.model.access.csv` and record rules when new models are introduced.

## XML / QWeb

- Use `views/` for backend view inheritance, actions, menus, search, kanban, form, tree, settings.
- Use `data/` for default records, sequences, scheduled actions, mail templates, demo seeds, and setup data.
- Keep XML ids stable and module-prefixed.
- For backend UI changes, inherit the smallest possible view and target stable XPath anchors.
- For Owl/QWeb templates, inherit templates instead of duplicating them; keep JS, XML, and SCSS names aligned.
- In 17+, prefer direct modifiers such as `invisible`, `readonly`, and `required` instead of legacy `attrs`.
- Do not introduce `t-raw` in modern templates; prefer escaped output and explicit safe HTML flows.

## Frontend `.js` / Owl / widgets

- Start each Odoo JS file with `/** @odoo-module **/`.
- For backend web client work, usually use `static/src/js`, `static/src/xml`, and `static/src/scss`.
- For Owl-heavy apps, mirror the host module structure. In `point_of_sale`, app code lives under `static/src/app`, backend helpers under `static/src/backend`.
- Prefer `setup()` plus Owl hooks/services for modern components.
- Use Owl components, hooks, services, registries, and `patch()` in the same style as the host module.
- Keep components thin; move RPC/data shaping into services or model helpers.
- Register fields, views, actions, services, or systray items through registries instead of ad hoc globals.
- If you extend POS, inspect existing folders under `point_of_sale/static/src/app` before adding files.

## SCSS / assets

- Put styling beside the feature when the host module does that; otherwise use `static/src/scss`.
- Reuse Odoo variables, Bootstrap tokens, and existing mixins before adding new custom CSS.
- In regular modules, declare JS/XML/SCSS in manifest asset bundles explicitly.
- In `point_of_sale`, respect its directory-driven asset loading comments in the manifest; only edit asset bundle order when necessary.
- Keep asset additions bundle-specific: backend, frontend, tests, POS app, customer display, etc.

## Migration / audit checklist

1. Identify the source version, target version, and touched modules.
2. Rewrite deprecated patterns only where needed; avoid unrelated churn.
3. Re-check manifests, imports, XML ids, assets, security, and tests after each rewrite.
4. For performance work, measure first: domain, query count, indexes, batching, and locking behavior.
5. For security work, verify groups, ACLs, record rules, and multi-company behavior.

## New module checklist

1. Create `__manifest__.py`, `__init__.py`, and only the folders the feature needs.
2. Add `models/`, `views/`, `security/`, `data/`, `controllers/`, `wizard/`, `report/`, `static/`, `tests/` selectively.
3. Load security before views that require access.
4. Add assets and QWeb templates only to the correct bundles.
5. Add at least one validation path: Python test, JS unit test, tour, or manual reproduction note.

## Default approach

When asked to implement something:

1. Classify it as backend, view, website, webclient, POS, or mixed.
2. Inspect the closest existing addon and matching core module.
3. Make the smallest upgrade-safe extension.
4. Verify manifest, security, assets, imports, and XML ids.
5. State any missing test coverage explicitly.
