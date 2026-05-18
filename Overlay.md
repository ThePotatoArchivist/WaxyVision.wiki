An overlay specifies what model a block should use when overlay conditions are met. It is defined by a JSON file in `assets/<namespace>/waxyvision/overlays/<path>.json`.

## Fields

- `blocks`: A list of blocks that this overlay applies to
  - Typically the blocks will be a similar shape, such as all slabs or all stairs
  - If a block's ID is invalid, it will safely be ignored
- `model`: The ID of a blockstate that will be rendered on top of those blocks when configuration/held item conditions are met
  - For example, if `model` is set to `waxyvision:bars`, it will look for `assets/waxyvision/blockstates/bars.json`

## Example

```jsonc
{
  // This overlay will apply to all 4 of these copper bars blocks
  "blocks": [
    "minecraft:waxed_copper_bars",
    "minecraft:waxed_exposed_copper_bars",
    "minecraft:waxed_weathered_copper_bars",
    "minecraft:waxed_oxidized_copper_bars"
  ],

  // When the overlay is enabled, this blockstate will be rendered on top of the normal block
  "model": "waxyvision:bars"
}
```

## Requirements

- Multiple overlays can reference the same blockstate.
- No two blocks in a single overlay may have a block state property with the same name but a different set of values. For example, rails and powered rails both have a property named `shape`, but normal rails have several additional shapes that powered rails cannot, so they must be put in separate overlays.
- All blocks in an overlay must have every overlay specified in the blockstate. For example, if a blockstate specifies only the property `type` of slab, then both regular slabs and a custom slab with an additional property (e.g. `facing`) can be included in the same overlay.