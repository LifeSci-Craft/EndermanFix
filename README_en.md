# EndermanFix · Enderman Fix

[简体中文](README.md) | **English**

Unofficial Minecraft Java `26.3 – 26.4.1` port of EndermanFix. Stops endermen from picking up mushrooms so they do not bypass the mob cap and multiply indefinitely.

> Upstream: [linstar-fxt/EndermanFix](https://github.com/linstar-fxt/EndermanFix) (author `linstar-fxt`, last updated 2021-08-04, originally targeting `1.13 – 1.17.1`). Ported to 26.3 – 26.4.1 by [Pau1am](https://github.com/Pau1am). Unofficial and not affiliated with the original author.

## Features

- Removes the 4 mushrooms (`brown_mushroom`, `red_mushroom`, `crimson_fungus`, `warped_fungus`) from `#minecraft:enderman_holdable`.
- Fixes upstream legacy plural directories (`tags/blocks` -> `tags/block`) so the pack loads cleanly on 26.x.
- Removes the upstream `datapacktree` cosmetic advancements and stale packaged `README.md`, and adds a `#minecraft:load` log line via `say` on server startup and `/reload`.
- Ships two variants (**install only one**):

| Variant | Asset | Description | Expanded blocks |
|---|---|---|---|
| Recommended (`datapack/`) | `EndermanFix-v*.zip` | Uses 26.3 – 26.4.1 vanilla tag references minus the 4 mushrooms | 41 (vanilla 45 - 4) |
| Legacy (`datapack-legacy-whitelist/`) | `EndermanFix-v*-legacy-whitelist.zip` | Keeps the 19 hard-coded entries from 1.13 | 35 |

Use the recommended variant unless you specifically want to block `mud`, `moss_block`, `pale_moss_block`, `rooted_dirt`, `muddy_mangrove_roots`, and `cactus_flower` as well.

## Installation

1. Download one variant zip from [Releases](../../releases);
2. Place it in `saves/<world>/datapacks/` (or `<server root>/world/datapacks/`);
3. Run `/reload` or confirm with `datapack list`.

## Compatibility

| Item | Value |
|---|---|
| Minecraft Java | `26.3 – 26.4.1` (tested on standalone 26.3 and 26.4.1 servers) |
| Data pack format | `min_format: 121`, `max_format: 129` |
| Dependencies | None |

## Notes

- Do not install both variants together; both override `minecraft:enderman_holdable`.
- The load message uses vanilla `say`: on server startup it appears only in the console log, and on `/reload` online players will also see it once (vanilla `#minecraft:load` runs with suppressed output and has no op-only selector).
- See [CHANGELOG.md](CHANGELOG.md) for the latest release notes and [GitHub Releases](../../releases) for full history.

## License & Credits

- Original datapack copyright belongs to [linstar-fxt](https://github.com/linstar-fxt). Upstream declares no open-source license, so this repository does **not** attach a separate `LICENSE` file.
- The 26.3 – 26.4.1 port and fixes were made by [Pau1am](https://github.com/Pau1am).
- If the original author requests removal, renaming, or takeover, contact the maintainer.
