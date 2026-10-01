# EndermanFix-26.3 · 末影人修复

**语言 / Language:** **简体中文** | [English](README_en.md)

**Minecraft Java 版 `26.3` 移植版** — 禁止末影人搬运蘑菇，修复由此引发的实体爆炸式增长（卡服）。

> **本仓库不是原作者仓库。**
> 上游原包：[**linstar-fxt/EndermanFix**](https://github.com/linstar-fxt/EndermanFix)
> 原作者：**linstar-fxt** ｜ 上游最后更新：2021-08-04 ｜ 上游声明支持：`1.13 – 1.17.1`
> 本仓库由 [Pau1am](https://github.com/Pau1am) 移植到 **26.3**，**非官方**，与原作者无隶属关系。

---

## 这是什么

一个极小体积的数据包，只做一件事：**把蘑菇从末影人的「可搬运方块」列表里去掉。**

原版特性：蘑菇几乎可以在任何地方生长，如果长在末地，就会扩散到处都是。而末影人捡起蘑菇后，蘑菇**不计入刷怪上限**——于是蘑菇和末影人会无限增殖，服务器直接爆炸（作者原文：*your server will BOOM*）。

装上这个数据包后，末影人便不会再搬运蘑菇。

---

## 为什么上游版本在 26.3 上不能直接用

上游原包（`pack_format: 7`）在 26.3 上会**静默失效**——不报错、不警告、数据包列表里显示"已启用"，但**零效果**。原因有三个，其中第 2 条是主因：

| # | 问题 | 上游写法 | 26.3 要求 |
|---|---|---|---|
| 1 | 元数据格式号 | `pack_format: 7` | `min_format` / `max_format` = `121` |
| 2 | **目录名用了旧复数（失效主因）** | `data/minecraft/tags/**blocks**/`<br>`data/datapacktree/**advancements**/` | `data/minecraft/tags/**block**/`<br>`data/datapacktree/**advancement**/` |
| 3 | 进度的物品图标写法 | `"icon": {"item": "..."}` | `"icon": {"id": "..."}`（1.20.5+ 物品组件格式） |

第 2 条的后果最隐蔽：26.3 遇到 `data/` 下不认识的目录名会**直接静默忽略**，整个数据包等于不存在。

第 3 条则更危险：一旦把目录名修好、让进度文件真的被加载，**旧写法会直接炸服**（`Failed to load datapacks, can't proceed with server load`）。也就是说，上游包在 26.3 上是"修好一半反而更糟"的状态。

---

## 本仓库改了什么（对照上游）

### 1. 元数据

```diff
 {
-  "pack_format": 7,
-  "description": [ ... "1.13 - 1.17.1 Compatible." ]
+  "min_format": 121,
+  "max_format": 121,
+  "description": [ ... "1.13 - 26.3 Compatible." ]
 }
```

### 2. 目录改名（26.3 单数形式）

```diff
- data/minecraft/tags/blocks/enderman_holdable.json
+ data/minecraft/tags/block/enderman_holdable.json

- data/datapacktree/advancements/{root,epicc,antiendermangrief}.json
+ data/datapacktree/advancement/{root,epicc,antiendermangrief}.json
```

### 3. 进度文件修正（3 个文件）

```diff
- "icon": { "item": "minecraft:bookshelf" }
+ "icon": { "id":   "minecraft:bookshelf" }

- "background": "minecraft:textures/block/black_concrete.png"
+ "background": "minecraft:gui/advancements/backgrounds/stone"
```

> 顺带说明：`datapacktree` 这一组进度是**纯装饰**的「Datapack Tree」（借自 [Epicc](https://github.com/EpiccMC) 的通用模板），用于在游戏进度界面里列出已装数据包，`minecraft:tick` 触发、无奖励，不影响玩法。

### 4. 白名单现代化（本仓库的**两个版本**，请按需选用）

上游的白名单是 **1.13 时代硬编码的 19 条列表**，多年未动，比 26.3 原版少了一堆后来新增的可搬运方块。本仓库提供两种取向：

| | `datapack/`（**推荐**） | `datapack-legacy-whitelist/`（保守） |
|---|---|---|
| 取向 | **只做修复，不动其它行为** | 严格保留作者 1.13 原白名单 |
| 做法 | 用 26.3 原版 `#minecraft:enderman_holdable` 的完整内容，**只删 4 种蘑菇** | 保留作者原 19 条硬编码列表，仅修目录名与元数据 |
| 展开后方块数 | **41**（原版 45 − 4 蘑菇） | **35** |
| 与原版差异 | 仅"末影人不能搬蘑菇"这一条 | 额外还会让末影人**不能搬运 6 种方块**：`mud` / `moss_block` / `pale_moss_block` / `rooted_dirt` / `muddy_mangrove_roots` / `cactus_flower` |

**推荐用 `datapack/`**：它把末影人的行为精确还原到"原版 26.3 减去蘑菇"，既修了 bug，又不会让末影人白白变"拘谨"。

用标签引用（`#minecraft:dirt`、`#minecraft:mud`、`#minecraft:moss_blocks`、`#minecraft:grass_blocks`、`#minecraft:small_flowers`）而不是硬编码，也让这个包在以后版本更新时更不容易再次过期。

被移除的 4 种蘑菇：

```
minecraft:brown_mushroom      棕色蘑菇
minecraft:red_mushroom        红色蘑菇
minecraft:crimson_fungus      绯红菌
minecraft:warped_fungus       诡异菌
```

---

## 安装

1. 从 [Releases](../../releases) 下载对应 zip；
2. 放进存档的 `saves/<世界名>/datapacks/`（服务器为 `<服务端根目录>/world/datapacks/`）；
3. 进游戏执行 `/reload`，或用 `datapack list` 确认已启用。

无需重启服务端。

> 只能装**其中一个版本**，不要两个同时放进 `datapacks/`——它们都会覆盖 `minecraft:enderman_holdable`，同时存在时优先级较高的一方生效，容易让人误解为"没生效"。

---

## 验证方式与结果

移植后在**原版 26.3 独立测试服**上做过真机验证。核心手法值得一提：直接用

```
execute if block <坐标> #minecraft:enderman_holdable
```

查询某个方块是否在标签内——**等于直接问"末影人能不能搬走它"**，不需要等末影人随机触发，判定干净利落（阳性对照 `cactus` / `dirt`、阴性对照 `stone`）。

结论：

- 冷启动**零报错、零警告**；
- `datapack/` 版本：45 个原版方块中**只有 4 种蘑菇**被判定为"不可搬运"，其余 41 个全部保持原版行为；
- `datapack-legacy-whitelist/` 版本：35 个方块可搬运，与作者原始列表逐字节一致。

---

## 许可与致谢

- **原始数据包** 版权归原作者 [**linstar-fxt**](https://github.com/linstar-fxt) 所有。上游仓库**未声明任何开源许可证**。
- 本仓库的 26.3 移植部分（元数据、目录改名、进度修正、白名单现代化）由 [Pau1am](https://github.com/Pau1am) 完成。
- 本仓库以**署名方式**分享这一移植成果，以便同样停留在 26.3 的服务器继续使用。**若原作者希望撤下、改名或接管本仓库，请联系我，我会立即处理。**
- 由于上游未声明许可证，本仓库**不对原数据包内容另行附加许可证**。

---

## 版本记录

见 [CHANGELOG.md](CHANGELOG.md)。

---

## 相关链接

- 上游原包：https://github.com/linstar-fxt/EndermanFix
- 26.3 移植版（本仓库）：https://github.com/Pau1am/EndermanFix-26.3
