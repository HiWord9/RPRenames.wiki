# Rename Properties

> Available since **0.13.0+26.3**.

RP Renames supports custom properties on renames defined in vanilla item models (`assets/<namespace>/items/<item>.json`).

## Where to place it

Add `"rprenames:properties"` directly inside a case of a `minecraft:select` model matching `minecraft:custom_name` (`"property": "minecraft:component"`, `"component": "minecraft:custom_name"`).

> `"rprenames:properties"` only works on `minecraft:custom_name` select cases (including when nested inside other `select`, `condition`, `range_dispatch`, or `composite` models). Placing it on any other `select` case is ignored and logs a warning.

Vanilla Minecraft ignores unknown fields in item model cases, so packs using `"rprenames:properties"` remain completely safe to use without RP Renames installed.

### Basic example

```json
{
  "model": {
    "type": "minecraft:select",
    "property": "minecraft:component",
    "component": "minecraft:custom_name",
    "cases": [
      {
        "when": "Secret Sword",
        "rprenames:properties": {
          "visibility": "hidden",
          "description": [
            "An easter egg rename",
            { "text": "Only visible if you know the name!", "color": "gray" }
          ]
        },
        "model": {
          "type": "minecraft:model",
          "model": "mypack:item/secret_sword"
        }
      }
    ],
    "fallback": {
      "type": "minecraft:model",
      "model": "minecraft:item/diamond_sword"
    }
  }
}
```

If `"when"` is a list of names, `"rprenames:properties"` applies to all of them.

## Built-in properties

Property keys without a namespace default to `rprenames:` (so `"visibility"` and `"rprenames:visibility"` are equivalent - specifying both in the same object is a duplicate property error).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `visibility` | `"listed"` \| `"hidden"` | `"listed"` | Controls whether the rename is shown in RP Renames listings. |
| `description` | Text Component \| Text Component[] | `[]` | Custom tooltip lines shown under the rename's name (when **Show Description** is enabled in config). |

### `visibility`

- **`"listed"`** *(default)* - shown normally everywhere.
- **`"hidden"`** - hides the rename from:
  - the anvil catalog
  - the RP Renames creative tab
  - `/rprenames list`

Hidden renames still work normally in-game when renaming an item in an anvil, still appear in the `Favorite` tab if a player has already favorited them, and can still be inspected with `/rprenames info`.

### `description`

Accepts either a single [Minecraft text component](https://minecraft.wiki/w/Text_component_format) (a plain string or a JSON text object with formatting, `translate`, etc.) or a JSON array of text components, where each entry renders as a separate tooltip line:

```json
"description": "Simple one-line description"
```

```json
"description": [
  { "text": "Legendary Blade", "color": "gold" },
  { "translate": "mypack.rename.legendary_blade.desc", "color": "gray" }
]
```

## Templates and `extends`

To reuse properties across many renames, define JSON template files at:

```text
assets/<namespace>/rprenames/properties/<path>.json
```

For example, `assets/mypack/rprenames/properties/secret.json`:

```json
{
  "visibility": "hidden",
  "description": { "text": "Secret", "color": "dark_purple" }
}
```

Nested paths are supported as well (e.g. `mypack:easter_eggs/secret` -> `assets/mypack/rprenames/properties/easter_eggs/secret.json`).

> **Namespace is required** for template references (`"mypack:secret"`, not `"secret"`).

### Ways to reference templates

1. **Shorthand - single template** (no inline overrides):
   ```json
   "rprenames:properties": "mypack:secret"
   ```
2. **Shorthand - list of templates** (no inline overrides):
   ```json
   "rprenames:properties": ["mypack:base", "mypack:secret"]
   ```
3. **Object with `"extends"` (single template) + overrides**:
   ```json
   "rprenames:properties": {
     "extends": "mypack:secret",
     "description": "Custom override description"
   }
   ```
4. **Object with `"extends"` (list of templates) + overrides**:
   ```json
   "rprenames:properties": {
     "extends": [
       "mypack:base",
       "mypack:secret"
     ],
     "description": "Custom override description"
   }
   ```

Template files use the exact same format as `"rprenames:properties"`, so templates can also extend other templates (using a single ID, a list in `"extends"`, or the shorthand forms).

### Precedence & overriding rules

- Templates in `"extends"` (or a shorthand array) are applied **in order** - later templates override earlier ones.
- Inline properties in the object have the highest priority and override any inherited values.
- Overriding is **per property** (values are replaced whole, not merged). For example, overriding `"description"` replaces the template's description rather than appending to it.
- You can reset an inherited property back to its default explicitly:
  - `"visibility": "listed"` overrides an inherited `"hidden"`.
  - `"description": []` clears an inherited description.
- Standard resource pack layering applies: a higher-priority pack can override a template at the same `<namespace>:<path>`, and packs can reference templates from other loaded packs.

## Notes & error handling

- **Multi-item merging**: When the same rename is defined on multiple items in a pack, RP Renames merges them into one multi-item entry only if their resolved properties match. Using a shared template is an easy way to keep them consistent.
- **Partial parsing**: If one property in a block is unknown or malformed, a warning is logged while valid properties in the same block still apply.
- **Missing or cyclic templates**: Missing templates log a warning with the expected file path and resolve as empty; cyclic `extends` chains (e.g. `a -> b -> a`) are detected, logged, and safely broken.

## Debugging

Useful tools when authoring or testing packs with custom properties:

- **Config -> Debug -> `Show Hidden Renames`**: temporarily displays `"hidden"` renames in the anvil menu, creative tab, and `/rprenames list`.
- **Config -> Debug -> `Log Rename Properties`**: writes each rename's raw definition and resolved properties to the log on resource reload.
- **`/rprenames info`**: prints all resolved properties of the renamed item you are holding in chat (works on hidden renames too).
