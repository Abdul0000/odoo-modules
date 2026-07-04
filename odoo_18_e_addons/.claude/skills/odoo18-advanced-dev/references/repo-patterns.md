# Repo Patterns

Use these layouts as defaults. Remove folders you do not need.

## Standard addon

```text
my_module/
├── __init__.py
├── __manifest__.py
├── models/
├── wizard/
├── controllers/
├── security/
│   ├── ir.model.access.csv
│   └── security.xml
├── data/
├── views/
├── report/
├── static/
│   └── src/
│       ├── js/
│       ├── xml/
│       └── scss/
├── tests/
└── demo/
```

## Repo hints from current tree

- `web/` is the reference for core web client architecture: `controllers`, `models`, `views`, `static/src/core`, `static/src/views`, `static/src/webclient`, `static/src/search`, `static/src/scss`.
- `point_of_sale/` is the reference for a large Owl app: `static/src/app`, `static/src/backend`, `static/src/customer_display`, `static/src/scss`, plus dedicated asset bundles in the manifest.
- `point_of_sale/__manifest__.py` explicitly notes that many files are auto-loaded by directory, unlike generic backend modules where you usually wire assets yourself.

## Python placement

- `models/`: business models, computed fields, overrides, service-like ORM helpers.
- `wizard/`: `TransientModel` flows.
- `controllers/`: HTTP/json routes only.
- `report/`: report helpers and report models.

## XML placement

- `views/*.xml`: actions, menus, form/tree/search/kanban views, settings, inherited templates tied to backend UI.
- `data/*.xml`: sequences, cron, defaults, templates, config records, onboarding data.
- `report/*.xml`: report actions and report templates.
- `security/*.xml`: groups and record rules.

## Frontend placement

### Generic backend module

```text
my_module/static/src/
├── js/
├── xml/
└── scss/
```

- JS: services, patches, field widgets, client actions, view extensions.
- XML: Owl/QWeb templates.
- SCSS: feature styles, variables, overrides.

### Owl app style module

```text
my_module/static/src/
├── app/
│   ├── components/
│   ├── screens/
│   ├── popups/
│   ├── store/
│   ├── services/
│   └── utils/
├── backend/
├── customer_display/
└── scss/
```

- Use this style only if the host module already follows it.
- In POS-like modules, inspect existing folders and naming before introducing new layers.

## JS extension patterns

- Use registries for fields, views, formatters, services, and actions.
- Use `patch()` for targeted behavior changes on existing classes/prototypes.
- Use services and hooks such as `useService` when working inside Owl components.
- Keep RPC and business transforms out of templates.

## Asset rules

- Backend UI work usually goes to `web.assets_backend`.
- Website/public work usually goes to frontend bundles.
- Tests go to `web.assets_tests` or `web.assets_unit_tests`.
- POS has separate bundles such as `point_of_sale._assets_pos`, `point_of_sale.assets_prod`, and customer display bundles.

## Safe implementation rules

- Never replace a whole core file if XPath inheritance, registry extension, or `patch()` is enough.
- Avoid brittle XPath targets like translated strings or deep positional nodes when stable ids/classes exist.
- Keep XML ids stable once shipped.
- Update imports in module `__init__.py` files whenever new Python files are added.
