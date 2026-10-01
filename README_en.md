# EndermanFix-26.3 · Enderman Fix

**Language / 语言:** **English** | [简体中文](README.md)

**Unofficial port to Minecraft Java `26.3`** — stops endermen from picking up mushrooms, which fixes the entity-explosion / server-death problem caused by that behaviour.

> **This is NOT the original author's repository.**
> Upstream: [**linstar-fxt/EndermanFix**](https://github.com/linstar-fxt/EndermanFix)
> Original author: **linstar-fxt** ｜ Upstream last updated: 2021-08-04 ｜ Upstream declares support for `1.13 – 1.17.1`
> This port is maintained by [Pau1am](https://github.com/Pau1am) and is **unofficial**.

---

## What it does

A tiny datapack that does exactly one thing: **remove mushrooms from the enderman's "holdable blocks" list.**

In vanilla, mushrooms can grow almost anywhere. If they grow in the End, they spread everywhere. And when an enderman picks a mushroom up, that mushroom **is not counted toward the mob cap** — so mushrooms and endermen multiply without limit and your server dies (the original author's words: *your server will BOOM*).

With this datapack installed, endermen will not pick up mushrooms.

---

## Why the upstream pack does not work on 26.3

The upstream pack (`pack_format: 7`) **fails silently** on 26.3 — no error, no warning, it shows as "enabled" in the datapack list, but has **zero effect**. Three reasons, and #2 is the main one:

| # | Problem | Upstream | Required by 26.3 |
|---|---|---|---|
| 1 | Metadata format | `pack_format: 7` | `min_format` / `max_format` = `121` |
| 2 | **Old plural directory names (main cause)** | `data/minecraft/tags/**blocks**/`<br>`data/datapacktree/**advancements**/` | `data/minecraft/tags/**block**/`<br>`data/datapacktree/**advancement**/` |
| 3 | Advancement icon form | `"icon": {"item": "..."}` | `"icon": {"id": "..."}` (1.20.5+ item component form) |

Reason #2 is the sneaky one: on 26.3, unrecognised directories under `data/` are **silently ignored**, so the whole pack effectively does not exist.

Reason #3 is worse: once you fix the directory names so the advancement files actually load, the old syntax **crashes the server outright** (`Failed to load datapacks, can't proceed with server load`). In other words, upstream is in a state where half-fixing it makes things strictly worse.

---

## What this repository changes

### 1. Metadata

```diff
 {
-  "pack_format": 7,
-  "description": [ ... "1.13 - 1.17.1 Compatible." ]
+  "min_format": 121,
+  "max_format": 121,
+  "description": [ ... "1.13 - 26.3 Compatible." ]
 }
```

### 2. Directory rename (26.3 singular form)

```diff
- data/minecraft/tags/blocks/enderman_holdable.json
+ data/minecraft/tags/block/enderman_holdable.json

- data/datapacktree/advancements/{root,epicc,antiendermangrief}.json
+ data/datapacktree/advancement/{root,epicc,antiendermangrief}.json
```

### 3. Advancement fixes (3 files)

```diff
- "icon": { "item": "minecraft:bookshelf" }
+ "icon": { "id":   "minecraft:bookshelf" }

- "background": "minecraft:textures/block/black_concrete.png"
+ "background": "minecraft:gui/advancements/backgrounds/stone"
```

> Note: the `datapacktree` advancements are **purely cosmetic** — a "Datapack Tree" tab (borrowed from [Epicc](https://github.com/EpiccMC)'s generic template) that lists installed datapacks in the advancement screen. `minecraft:tick` triggered, no rewards, no gameplay effect.

### 4. Whitelist modernisation — **two variants**, pick one

Upstream's whitelist is a **hard-coded 19-entry list from the 1.13 era**, untouched for years, and it is missing a pile of blocks that vanilla later made enderman-holdable.

| | `datapack/` (**recommended**) | `datapack-legacy-whitelist/` (conservative) |
|---|---|---|
| Intent | **Fix only, change nothing else** | Keep the author's original 1.13 whitelist verbatim |
| Approach | Use 26.3's full `#minecraft:enderman_holdable` and **delete only the 4 mushrooms** | Keep the 19 hard-coded entries; fix only directories + metadata |
| Blocks after expansion | **41** (vanilla 45 − 4 mushrooms) | **35** |
| Difference vs vanilla | Only "endermen can't carry mushrooms" | Also makes 6 more blocks un-holdable: `mud` / `moss_block` / `pale_moss_block` / `rooted_dirt` / `muddy_mangrove_roots` / `cactus_flower` |

**Use `datapack/`.** It restores enderman behaviour to exactly "vanilla 26.3 minus mushrooms" — the bug is fixed without needlessly making endermen more restrictive.

Using tag references (`#minecraft:dirt`, `#minecraft:mud`, `#minecraft:moss_blocks`, `#minecraft:grass_blocks`, `#minecraft:small_flowers`) instead of hard-coded IDs also makes this pack far less likely to go stale on future updates.

The 4 removed mushrooms:

```
minecraft:brown_mushroom
minecraft:red_mushroom
minecraft:crimson_fungus
minecraft:warped_fungus
```

---

## Installation

1. Download the zip you want from [Releases](../../releases);
2. Drop it into `saves/<world>/datapacks/` (or `<server root>/world/datapacks/` on a server);
3. Run `/reload` in game, or check `datapack list`.

No server restart needed.

> Install **only one** of the two variants. Both override `minecraft:enderman_holdable`; if both are present the higher-priority one wins, which is easy to mistake for "it didn't work".

---

## How it was verified

Real-machine verification on a **standalone vanilla 26.3 test server**. The key trick:

```
execute if block <pos> #minecraft:enderman_holdable
```

This queries whether a block is in the tag — i.e. **it asks "can an enderman carry this?" directly**, with no need to wait for a random enderman pickup. (Positive controls `cactus` / `dirt`, negative control `stone`.)

Results:

- Cold start: **zero errors, zero warnings**;
- `datapack/`: out of 45 vanilla blocks, **only the 4 mushrooms** are reported un-holdable; the other 41 behave exactly as vanilla;
- `datapack-legacy-whitelist/`: 35 blocks, byte-identical to the author's original list.

---

## License & credits

- The **original datapack** is copyright of [**linstar-fxt**](https://github.com/linstar-fxt). The upstream repository **declares no open-source license**.
- The 26.3 port (metadata, directory renames, advancement fixes, whitelist modernisation) was done by [Pau1am](https://github.com/Pau1am).
- This port is shared **with attribution** so that servers still on 26.3 can keep using it. **If the original author wants this taken down, renamed, or taken over, contact me and I will act immediately.**
- Since upstream declares no license, this repository does **not** attach a separate license to the original datapack content.

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

---

## Links

- Upstream: https://github.com/linstar-fxt/EndermanFix
- 26.3 port (this repo): https://github.com/Pau1am/EndermanFix-26.3
