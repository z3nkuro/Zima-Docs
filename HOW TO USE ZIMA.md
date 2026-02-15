# Zima Authoring Guide

This guide is for mod authors writing `Server/Zima/manifest.json` and `Server/Zima/*.intent.json`.

## Folder Layout

Use this structure inside your mod asset pack:

```text
Server/
  Zima/
    manifest.json
    workbench.intent.json
    recipes.intent.json
    balance.intent.json
```

`manifest.json` holds shared metadata and policy.
`*.intent.json` files hold only intent arrays.

## 1) Manifest Template

Create `Server/Zima/manifest.json`:

```json
{
  "schema": "zima.integrate.v1",
  "mod": {
    "id": "your_mod_id",
    "name": "Your Mod Name",
    "version": "1.0.0"
  },
  "load": {
    "role": "content",
    "priority": 20,
    "dependsOn": [],
    "loadAfter": [],
    "loadBefore": []
  },
  "conflictPolicy": {
    "default": {
      "onOverlap": "warn",
      "onMissingTarget": "error",
      "onMissingMatch": "warn"
    }
  }
}
```

## 2) Intent File Template

Create one or more files like `Server/Zima/workbench.intent.json`:

```json
{
  "intents": [
    {
      "id": "example.intent_id",
      "target": "Server/Path/To/Asset.json",
      "data": {
        "path": "$.Some.Array",
        "op": "add",
        "value": {
          "Id": "Example"
        }
      }
    }
  ]
}
```

Intent files should only contain `intents`.

## 3) Common Snippets

### Add Unique Entry (Append)

```json
{
  "id": "workbench.add_arcanum",
  "target": "Server/Item/Items/Bench/Bench_WorkBench.json",
  "data": {
    "path": "$.BlockType.Bench.Categories",
    "op": "add",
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
```

### Add After Anchor (Fallback Appends if Anchor Missing)

```json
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
```

### Upsert (Create if Missing, Update if Present)

```json
{
  "id": "workbench.upsert_arcanum",
  "target": "Server/Item/Items/Bench/Bench_WorkBench.json",
  "data": {
    "path": "$.BlockType.Bench.Categories",
    "op": "upsert",
    "selector": {
      "match": {
        "key": "Id",
        "value": "Workbench_Arcanum"
      }
    },
    "value": {
      "Id": "Workbench_Arcanum",
      "Icon": "Icons/CraftingCategories/Adamantite_Cad.png",
      "Name": "server.benchCategories.workbench.arcanum"
    }
  }
}
```

### Replace Existing Entry

```json
{
  "id": "workbench.replace_arcanum",
  "target": "Server/Item/Items/Bench/Bench_WorkBench.json",
  "data": {
    "path": "$.BlockType.Bench.Categories",
    "op": "replace",
    "selector": {
      "match": {
        "key": "Id",
        "value": "Workbench_Arcanum"
      }
    },
    "value": {
      "Id": "Workbench_Arcanum",
      "Icon": "Icons/CraftingCategories/New.png",
      "Name": "server.benchCategories.workbench.arcanum"
    }
  }
}
```

### Merge Existing Entry

```json
{
  "id": "workbench.merge_arcanum",
  "target": "Server/Item/Items/Bench/Bench_WorkBench.json",
  "data": {
    "path": "$.BlockType.Bench.Categories",
    "op": "merge",
    "selector": {
      "match": {
        "key": "Id",
        "value": "Workbench_Arcanum"
      }
    },
    "value": {
      "Icon": "Icons/CraftingCategories/New.png"
    }
  }
}
```

### Remove by Match

```json
{
  "id": "workbench.remove_arcanum",
  "target": "Server/Item/Items/Bench/Bench_WorkBench.json",
  "data": {
    "path": "$.BlockType.Bench.Categories",
    "op": "remove",
    "selector": {
      "match": {
        "key": "Id",
        "value": "Workbench_Arcanum"
      }
    }
  }
}
```

### Set Scalar/Object Path

```json
{
  "id": "mana.set_cap",
  "target": "Server/Entity/Stats/Mana.json",
  "data": {
    "path": "$.EntityStatType.MaxValue",
    "op": "set",
    "value": 200
  }
}
```

### Remove Field/Path

```json
{
  "id": "mana.remove_legacy",
  "target": "Server/Entity/Stats/Mana.json",
  "data": {
    "path": "$.EntityStatType.LegacyField",
    "op": "removePath"
  }
}
```

### Deep Merge Object

```json
{
  "id": "mana.merge_regen",
  "target": "Server/Entity/Stats/Mana.json",
  "data": {
    "path": "$.EntityStatType",
    "op": "mergeObject",
    "value": {
      "RegenerationRate": 1.2
    }
  }
}
```

## 4) Selector Cheatsheet

For array patch operations (`add`, `addBefore`, `addAfter`, `remove`, `replace`, `merge`, `upsert`):

### Match by key/value

```json
"selector": {
  "match": {
    "key": "Id",
    "value": "Workbench_Arcanum"
  }
}
```

### Match by index

```json
"selector": { "index": 0 }
```

### Match by query

```json
"selector": {
  "query": "$[?(@.Id == 'Workbench_Arcanum')]"
}
```

Apply to all matches:

```json
"selector": {
  "match": { "key": "Tag", "value": "Magic" },
  "all": true
}
```

## 5) Wildcards

Use this section in three levels:
- A) `data.path` wildcard (`[*]`) inside one target asset.
- B) `target` wildcard to expand one intent to many assets.
- C) manifest path-matching rules (advanced optional).

### A) JSON `data.path` selectors

This is the common one. It is used inside intents.

Use in `set`, `removePath`, `mergeObject`, and array-op `data.path` resolution.

- Index selector: `$.entries[0]`
- Filter selector: `$.entries[id="Workbench_Arcanum"]`
- Wildcard selector: `$.entries[*]`

Example:

```json
{
  "id": "entries.flag_all",
  "target": "Server/Any/Test.json",
  "data": {
    "path": "$.entries[*].Enabled",
    "op": "set",
    "value": true
  }
}
```

### B) Intent `target` Pattern Expansion (many assets)

You can use wildcard/regex in `intent.target` to patch many assets with one intent.

Supported `target` pattern syntax:
- `*` = one path segment
- `**` = multiple path segments
- `?` = one character
- `regex:...` = raw regex

Example: add an item drop choice to every drop list under `Server/Drops/Items`.

```json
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
```

What Zima does:
- resolves target pattern to concrete asset paths
- expands this into multiple concrete intents at rebuild time
- applies normal intent logic for each matched asset

If the pattern matches nothing, Zima warns and skips that intent.

### C) Advanced Manifest Path Matching (optional)

Most mods can skip this.

Where it is used:
- `targets.keying.rulesByGlob`: helps Zima infer array keys for `upsert/remove` when you omit `data.key`.
- `conflictPolicy.overridePermissions[].paths`: path allowlist for override permissions (used with `require_explicit_override` locks).

Where it goes:
- `targets` is top-level in `Server/Zima/manifest.json`.
- `overridePermissions` is under `conflictPolicy` in `Server/Zima/manifest.json`.
- Neither goes in `*.intent.json`.

Path matching syntax:
- `*` = one path segment
- `**` = multiple path segments
- `?` = one character
- `regex:...` = raw regex

Manifest fragment example:

```json
{
  "targets": {
    "keying": {
      "rulesByGlob": {
        "Server/Item/Items/**/*.json": {
          "arrayKeys": {
            "Categories": "Id"
          }
        }
      }
    }
  },
  "conflictPolicy": {
    "default": {
      "onOverlap": "warn",
      "onMissingTarget": "error",
      "onMissingMatch": "warn"
    },
    "overridePermissions": [
      {
        "otherModId": "some.mod:id",
        "allowed": true,
        "paths": [
          "Server/Item/Items/Bench/*.json",
          "regex:^Server/Recipes/.+\\.json$"
        ]
      }
    ]
  }
}
```

If you are just starting, skip this entire C section.

## 6) Operation Reference

- `set`: set value at `data.path`
- `removePath`: remove field/path at `data.path`
- `mergeObject`: deep-merge object into object at `data.path`
- `add`: add array element (append unless `selector.index` is used)
- `addBefore`: add before matched/indexed array element
- `addAfter`: add after matched/indexed array element
- `remove`: remove matched/indexed array element(s)
- `replace`: replace matched/indexed array element
- `merge`: merge into matched/indexed array object
- `upsert`: merge/replace if match exists, otherwise insert

## 7) Dedupe Guidance

Use `dedupe` with `add`, `addBefore`, `addAfter` to prevent duplicate logical entries:

```json
"dedupe": {
  "key": "Id",
  "value": "Workbench_Arcanum"
}
```

Recommended:
- Registries and category lists: use `dedupe`.
- Weighted/repeatable lists: skip `dedupe` if duplicates are intentional.

## 8) Load Ordering

Use `manifest.json -> load`:

- `role`: one of `core`, `content`, `compat`, `tweak`
- `dependsOn`: hard dependency list
- `loadAfter`: soft ordering after another mod
- `loadBefore`: soft ordering before another mod
- `priority`: numeric fallback priority (higher runs earlier inside same role)

### Role Notes

- Allowed values are validated strictly: `core`, `content`, `compat`, `tweak`.
- Current ordering behavior is driven by `dependsOn/loadAfter/loadBefore`, then role, then priority, then `mod.id`.
- Role order is: `core` -> `content` -> `tweak` -> `compat`.

## 9) Hytalor Interop

Zima reads only `Server/Zima`.
Hytalor reads only `Server/Patch`.

In mixed modpacks, this allows gradual migration:
- existing Hytalor patches continue to work
- new/updated content can be authored in Zima intents

## 10) Validation Rules

- `manifest.json` is required per pack when using intent files.
- `*.intent.json` must contain only `intents`.
- Every intent needs:
  - `id`
  - `target`
  - `data.op`
- Schema must be `zima.integrate.v1`.

## 11) Troubleshooting

- `No Zima specs discovered...`
  - confirm files are under `Server/Zima`
  - confirm manifest filename is exactly `manifest.json`
  - confirm intent files end with `.intent.json`
- `Intent-only file may only define 'intents'`
  - move metadata fields into `manifest.json`
- `Missing target asset`
  - target path is wrong or not loaded by current pack set
- `Placement match missing`
  - selector did not find anchor; update selector or switch op strategy
