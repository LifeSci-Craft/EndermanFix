# 更新记录 / Changelog

> 一个数据包有两份这个文件：仓库根目录的 `CHANGELOG.md`（本文件），
> 以及**每个包内自带的** `datapack/CHANGELOG-26.3.md` / `datapack-legacy-whitelist/CHANGELOG-26.3.md`
> —— 后者会随 zip 一起分发，保证拿到包的人不用上网也能看到改了什么。

---

## v1.0 — 2026-10-01

**首个 26.3 移植版。**

### 移植基础

- 上游：`linstar-fxt/EndermanFix`（最后更新 2021-08-04，`pack_format: 7`，声明支持 `1.13 – 1.17.1`）

### 元数据

- `pack.mcmeta`：`pack_format: 7` → `min_format: 121` / `max_format: 121`
- 描述文字：`1.13 - 1.17.1 Compatible.` → `1.13 - 26.3 Compatible.`

### 目录结构（修复静默失效主因）

- `data/minecraft/tags/blocks/` → `data/minecraft/tags/block/`
- `data/datapacktree/advancements/` → `data/datapacktree/advancement/`

### 进度文件（3 个：root / epicc / antiendermangrief）

- `display.icon`：`{"item": "…"}` → `{"id": "…"}`（1.20.5+ 物品组件写法）
- `root.json` 的 `background`：`minecraft:textures/block/black_concrete.png` → `minecraft:gui/advancements/backgrounds/stone`

### 白名单

- **新增 `datapack/`（推荐版）**：改用 26.3 原版 `#minecraft:enderman_holdable` 的完整内容，仅移除 4 种蘑菇
  （`brown_mushroom` / `red_mushroom` / `crimson_fungus` / `warped_fungus`）。展开后 41 个方块。
- **新增 `datapack-legacy-whitelist/`（保守版）**：逐字保留作者原 19 条硬编码白名单，只修目录名与元数据。展开后 35 个方块。

### 验证

- 原版 26.3 独立测试服冷启动：零报错、零警告。
- 用 `execute if block <坐标> #minecraft:enderman_holdable` 对全部 45 个原版方块做全量比对：
  推荐版**仅 4 种蘑菇**被判定为不可搬运，其余 41 个方块行为与原版一致。
- 保守版与作者原始列表逐字节一致。

---

## 版本号约定

本仓库使用 `v<主>.<次>` 标记**移植版**版本，与上游原包的版本号无关
（上游从未使用过版本号，只有 `1.13 - 1.17.1` 这样的兼容范围声明）。

- 新的 Minecraft 版本适配、或数据包行为调整 → **次版本 +1**（如 `v1.0` → `v1.1`）
- 纯文档 / 注释订正 → 三位版本（如 `v1.0.1`）

更新时**不会覆盖旧文件**：Release 资产名带版本号，历史 zip 始终可下载。
