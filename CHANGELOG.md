# CHANGELOG

本文件只保留最新一个版本的条目，完整历史见 [GitHub Releases](https://github.com/LifeSci-Craft/EndermanFix-26.3/releases)。

## v1.1.0 - 2026-12-30

### 变更

- 兼容范围扩展至 Minecraft Java `26.3 – 26.4.1`（两个版本的 `pack.mcmeta` 更新为 `min_format: 121`、`max_format: 129`，描述改为准确的版本范围 `26.3 - 26.4.1 Compatible.`）。

### 修复

- 修正两个版本的 `datapacktree/advancement/antiendermangrief.json`：原描述仍写 `1.13 - 1.17.1 Compatible.` 与 `Prevents endermans from picking up blocks.`，现更正为 `Prevents endermen from picking up mushrooms.` 与 `26.3 - 26.4.1 Compatible.`。

### 打包与工程

- 从两个发布包内移除过时的 `CHANGELOG-26.3.md`；`README.md` 与 `README_en.md` 同步为通配符下载文件名、新组织链接与 `26.3 – 26.4.1` 兼容信息。
- 已与 `26.4.1` 服务端 jar 内原版 `#minecraft:enderman_holdable`（共 45 方块）逐项核对，集合与 26.3 一致，无需增删方块条目。

### 验证

- 原版 Minecraft `26.4.1` 独立测试服冷启动零数据包报错/警告：推荐版实测放行 41/45（仅拦 4 种蘑菇），保守版放行 35/45。
- 原版 Minecraft `26.3` 独立测试服回验通过：冷启动零数据包报错/警告，`dirt` 判定可搬运、`brown_mushroom` 判定不可搬运。
