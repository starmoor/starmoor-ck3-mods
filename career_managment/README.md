# Quick Career Management — 实现原理与说明

[English](#english) · [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3598735569) · [GitHub](https://github.com/starmoor/starmoor-ck3-mods)

当前适配版本：`1.21.*`（需《溥天之下》DLC）。

## 实现原理

原版切换文官/武官路径与接受/拒绝任命分散在多处决议与互动中，且附带冷却、身份或地点限制。本 Mod 通过新增两个独立的角色右键互动，直接复用原版底层的变量与状态接口，跳过多余前置条件：

- **`choose_career_interaction`（选择官途）**：通过互斥选项（`send_options_exclusive = yes`）直接设置目标角色的 `appointment_trait_override` 变量——文官路径写入 `trait:education_stewardship_1`，武官路径写入 `trait:education_martial_1`。
- **`manage_appointment_interaction`（管理任命）**：通过互斥选项调用原版任命超时接口——恢复接受调用 `clear_appointment_timeout = yes`，拒绝未来任命调用 `set_appointment_timeout = { years = 150 }`（与原版一致的伪永久机制）。

两个互动均设置 `auto_accept = yes`、`use_diplomatic_range = no`、`ignores_pending_interaction_block = yes`，仅对玩家可见（`scope:actor = { is_ai = no }`）且 `ai_will_do = 0`；保留的前置条件仅为《溥天之下》DLC（`has_tgp_dlc_trigger = yes`）与目标角色属于非最高领主的贤能制政体（`government_allows = merit`、`this != top_liege`）。

## 文件结构与兼容性

- `common/character_interactions/career_management_interaction.txt`：新增两个角色互动。
- `localization/{simp_chinese,english,japanese,korean}/career_management_l_*.yml`：四语标题与说明（选项文案直接复用原版 key）。

纯新增文件，**不覆盖任何原版文件**，原则上与任意 Mod 兼容。

---

# English

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3598735569) · [GitHub](https://github.com/starmoor/starmoor-ck3-mods)

Supported game version: `1.21.*` (requires *All Under Heaven* DLC).

## How It Works

Vanilla splits career path switching and appointment refusal across separate decisions and interactions with extra cooldowns and restrictions. This mod adds two standalone character right-click interactions that invoke the same underlying vanilla state directly:

- **`choose_career_interaction`**: Uses mutually exclusive options (`send_options_exclusive = yes`) to set `appointment_trait_override` on the target character (`trait:education_stewardship_1` for civilian path, `trait:education_martial_1` for military path).
- **`manage_appointment_interaction`**: Uses mutually exclusive options to call `clear_appointment_timeout = yes` (accept appointments) or `set_appointment_timeout = { years = 150 }` (pseudo-permanent refusal, matching vanilla).

Both interactions set `auto_accept = yes`, `use_diplomatic_range = no`, `ignores_pending_interaction_block = yes`, and are player-only (`scope:actor = { is_ai = no }`, `ai_will_do = 0`). The only retained conditions are the *All Under Heaven* DLC (`has_tgp_dlc_trigger = yes`) and a non-top-liege merit-based target (`government_allows = merit`, `this != top_liege`).

## Files & Compatibility

- `common/character_interactions/career_management_interaction.txt`: Defines the two new interactions.
- `localization/{simp_chinese,english,japanese,korean}/career_management_l_*.yml`: 4-language localisation (option labels reuse vanilla keys).

Purely additive with **zero vanilla file overrides**; compatible with other mods.
