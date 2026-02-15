# Zima

Zima is a Hytale plugin that reads declarative integration specs from `Server/Zima`, resolves conflicts deterministically, and emits generated override assets as a runtime pack.

Full author documentation with templates/snippets:
- `docs/HOW TO USE ZIMA.md`

## What It Does

- Deterministic spec ordering (`dependsOn/loadAfter/loadBefore`, then `role`, then `priority`, then `modId`).
- Generic mutation intents via `data.op` (no `type` field):
  - `set` (value set at path)
  - `removePath` (remove field/path)
  - `mergeObject` (deep-merge object at path)
  - `add`, `addBefore`, `addAfter`, `remove`, `replace`, `merge`, `upsert` (array patch ops)
- Selector path support in generic operations:
  - index selectors: `$.entries[0]`
  - filter selectors: `$.entries[id="foo"]`
  - wildcard selectors: `$.entries[*]`
- Intent target pattern expansion:
  - `intents[].target` can be a literal asset path or a pattern (`*`, `**`, `?`, `regex:...`)
  - one intent can expand to many concrete target assets
- Array op selector support:
  - `selector.index`
  - `selector.match { key, value }` with `selector.all`
  - `selector.query` (JSONPath evaluated against each array element) with `selector.all`
- Conflict detection when two mods touch the same canonical path.
- Lock modes:
  - `deny`
  - `merge_only`
  - `require_explicit_override`
- Requirement/assertion checks.
- Generated pack registration through `AssetModule.registerPack`.

## Commands

- `zima-run`: rebuilds and reapplies all Zima specs.
- `zima-report`: shows the most recent summary and a short explain sample.

## Spec Location

Put specs in your mod asset pack under `Server/Zima`:

- `Server/Zima/manifest.json` (schema/mod/load/conflictPolicy/targets metadata)
- `Server/Zima/*.intent.json` (intent-only files)

`load` notes in `manifest.json`:
- `role`: one of `core`, `content`, `tweak`, `compat`
- `priority`: integer `>= 0` (higher runs earlier inside same role)

Zima does not read `Server/Patch`. This avoids double-apply behavior with Hytalor patch assets.

## Intent Shape

Each intent is op-driven. In `*.intent.json`, wrap one or more intents in an `intents` array:

```json
{
  "intents": [
    {
      "id": "workbench.add_arcanum_after_tinkering",
      "target": "Server/Item/Items/Bench/Bench_WorkBench.json",
      "data": {
        "path": "$.BlockType.Bench.Categories",
        "op": "addAfter",
        "selector": {
          "match": {
            "key": "Id",
            "value": "Workbench_Tinkering"
          }
        },
        "dedupe": {
          "key": "Id",
          "value": "Workbench_Arcanum"
        },
        "value": {
          "Id": "Workbench_Arcanum",
          "Icon": "Icons/CraftingCategories/Adamantite_Cad.png",
          "Name": "server.benchCategories.workbench.arcanum"
        }
      }
    }
  ]
}
```

Wildcard target expansion example (one intent, many assets):

```json
{
  "intents": [
    {
      "id": "drops.items.add_copper_choice_everywhere",
      "target": "Server/Drops/Items/**/*.json",
      "data": {
        "path": "$.Container.Containers",
        "op": "add",
        "value": {
          "Type": "Choice",
          "Weight": 20,
          "Containers": [
            {
              "Type": "Single",
              "Item": {
                "ItemId": "Coin_Copper",
                "QuantityMin": 1,
                "QuantityMax": 5
              }
            }
          ]
        }
      }
    }
  ]
}
```

## Compatibility Contract

- Schema version is strict and frozen for this line: `zima.integrate.v1`.
- Operation dispatch is only through `intents[].data.op`.
- `intents[].target` accepts either:
  - literal asset path (single target)
  - pattern (`*`, `**`, `?`, `regex:...`) which expands to multiple targets
- Supported non-array ops:
  - `set`
  - `removePath` (alias: `deletePath`)
  - `mergeObject` (alias: `objectMerge`)
- Supported array ops:
  - `add`, `addBefore`, `addAfter`, `remove`, `replace`, `merge`, `upsert`
- Op names are case-insensitive and accept `-`/`_` separators.
- Invalid schema/ops/required fields are rejected during spec load with field-level diagnostics.

## Versioning Policy

- Patch and minor releases keep `zima.integrate.v1` behavior backward-compatible.
- Any breaking spec or op semantics change requires a new schema version.

## Build

```bash
./gradlew clean build
```

Jar output is in `build/libs`.
