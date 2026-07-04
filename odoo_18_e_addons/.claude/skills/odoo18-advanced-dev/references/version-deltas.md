# Version Deltas

Use this file when migrating or reviewing mixed-version code. Apply only the deltas relevant to the source and target versions.

## 16 -> 17

- Replace legacy XML `attrs` and `states` usage with direct modifiers where the target codebase already follows that style.
- Prefer `display_name` / `_compute_display_name` patterns over adding new `name_get` overrides.
- Prefer `fields.Command` over legacy x2many command tuples when touching relational writes.
- Review frontend patches for newer web client and Owl patterns before reusing legacy JS.

## 17 -> 18

- Re-check Owl components and services against current `web` and `point_of_sale` source; favor `setup()`-based components and modern hooks.
- Re-check manifest asset bundles because frontend bundle composition often changes between major versions.
- Re-test patched controllers, report hooks, and POS store patches against current source signatures.

## 18 -> 19

- Re-verify ORM helpers, grouped queries, and record-rule expressions against the target version before assuming old behavior.
- Re-check JS import paths, registries, and service APIs against core modules because frontend internal paths can move.
- Re-run security and performance validation because multi-company rules and batching assumptions often surface regressions after upgrades.

## Safe migration workflow

1. Diff the target core method, template, or component before changing custom code.
2. Rewrite the smallest deprecated surface first.
3. Re-run imports, manifests, assets, and XML inheritance checks.
4. Validate user-facing flows, ACLs, and one representative test path.
