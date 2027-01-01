# EndermanFix · 末影人修复

**简体中文** | [English](README_en.md)

Minecraft Java `26.3 – 26.4.1` 移植版数据包（非官方）。禁止末影人搬运蘑菇，避免末地蘑菇扩散与末影人搬运后不计入刷怪上限引发的实体堆积。

> 上游原包：[linstar-fxt/EndermanFix](https://github.com/linstar-fxt/EndermanFix)（原作者 `linstar-fxt`，最后更新 2021-08-04，原声明支持 `1.13 – 1.17.1`）。本仓库由 [Pau1am](https://github.com/Pau1am) 移植至 26.3 – 26.4.1，非官方，与原作者无隶属关系。

## 功能

- 从 `#minecraft:enderman_holdable` 移除 4 种蘑菇（`brown_mushroom`、`red_mushroom`、`crimson_fungus`、`warped_fungus`）。
- 修正上游旧复数目录名（`tags/blocks` -> `tags/block`），避免 26.x 静默失效。
- 移除原包的 `datapacktree` 装饰进度组与包内旧版 `README.md`，新增 `#minecraft:load` 加载日志（开服与 `/reload` 时通过 `say` 输出一行加载信息）。
- 提供两个版本（**二选一安装**）：

| 版本 | 资产文件名 | 说明 | 展开方块数 |
|---|---|---|---|
| 推荐版（`datapack/`） | `EndermanFix-v*.zip` | 基于 26.3 – 26.4.1 原版标签引用，仅移除 4 种蘑菇 | 41（原版 45 - 4） |
| 保守版（`datapack-legacy-whitelist/`） | `EndermanFix-v*-legacy-whitelist.zip` | 保留上游 1.13 硬编码 19 条列表 | 35 |

推荐安装推荐版，保留 `mud`、`moss_block`、`pale_moss_block`、`rooted_dirt`、`muddy_mangrove_roots`、`cactus_flower` 等 6 种原版可搬运方块。

## 安装

1. 从 [Releases](../../releases) 下载对应版本的 zip（只装其中一个）；
2. 放进存档的 `saves/<世界名>/datapacks/`（服务端为 `<服务端根目录>/world/datapacks/`）；
3. 进入游戏执行 `/reload`，或用 `datapack list` 确认已启用。

## 兼容性

| 项目 | 值 |
|---|---|
| Minecraft Java | `26.3 – 26.4.1`（实测 26.3 与 26.4.1 独立测试服） |
| 数据包格式 | `min_format: 121`、`max_format: 129` |
| 依赖 | 无 |

## 注意

- 不要同时安装推荐版与保守版，二者都会覆盖 `minecraft:enderman_holdable`。
- 加载提示通过原版 `say` 输出；开服时仅在后台日志可见，游戏内 `/reload` 时所有在线玩家也会看到一次（原版 `#minecraft:load` 处于静默上下文，且目标选择器无 OP 过滤）。
- 变更记录见 [CHANGELOG.md](CHANGELOG.md)（完整历史见 [GitHub Releases](../../releases)）。

## 许可与致谢

- 原始数据包版权归原作者 [linstar-fxt](https://github.com/linstar-fxt) 所有，上游未声明开源许可证，因此本仓库**不附加额外许可证**（不含 `LICENSE` 文件）。
- 26.3 – 26.4.1 移植与修正部分由 [Pau1am](https://github.com/Pau1am) 完成。
- 若原作者希望撤下、改名或接管本仓库，请联系维护者处理。
