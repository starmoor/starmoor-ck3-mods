# 一键科举 (`pass_exam`) — 实现原理与说明

[English](#english) · [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3597169709) · [GitHub](https://github.com/starmoor/starmoor-ck3-mods)

当前适配版本：`1.21.*`（需《溥天之下》DLC）。

## 实现原理

原版科举考试需要通过活动事件链逐级完成。本 Mod 将各级科举的通过结算提取为独立的 scripted effects，并通过 4 个玩家专属的角色右键互动直接触发：

- **分步互动**（`pass_provincial_exam_interaction`、`pass_metropolitan_exam_interaction`、`pass_palace_exam_interaction`）：按乡试 → 会试 → 殿试顺序逐级解锁，通过对应考试后直接授予原版 character flag（`passed_*_exam`）、角色修正（`tgp_passed_*_exam_modifier`）、角色记忆（`passed_*_exam_memory`）以及高分档的影响力与功绩奖励。
- **一键科举**（`pass_exam_interaction`）：按童子试 → 乡试 → 会试 → 殿试的顺序依次检查 `has_character_flag`，仅补发尚未通过的阶段。

四级结算逻辑统一封装在 `common/scripted_effects/pass_exam_scripted_effects.txt` 中（`pass_child_exam_effect`、`pass_provincial_exam_effect`、`pass_metropolitan_exam_effect`、`pass_palace_exam_effect`）。其中殿试通过 `$MERIT$` 参数区分单考（`4000`）与一键科举（`24000`）。

所有互动均限制为玩家操作（`scope:actor = { is_ai = no }`、`ai_will_do = 0`），目标需为非最高领主的贤能制角色（`government_allows = merit`）。

## 文件结构与兼容性

- `common/character_interactions/pass_exam_interaction.txt`：4 个科举角色互动。
- `common/scripted_effects/pass_exam_scripted_effects.txt`：4 级科举结算 scripted effects。
- `localization/{simp_chinese,english,japanese,korean}/pass_exam_l_*.yml`：四语本地化。

纯新增文件，**不覆盖任何原版文件**，原则上与任意 Mod 兼容。

---

# English

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3597169709) · [GitHub](https://github.com/starmoor/starmoor-ck3-mods)

Supported game version: `1.21.*` (requires *All Under Heaven* DLC).

## How It Works

Instead of running through the full vanilla examination activity chains, this mod extracts each exam's completion rewards into standalone scripted effects triggered via 4 player-only character right-click interactions:

- **Step-by-step interactions** (`pass_provincial_exam_interaction`, `pass_metropolitan_exam_interaction`, `pass_palace_exam_interaction`): Unlock sequentially (Provincial → Metropolitan → Palace) and grant the vanilla character flags (`passed_*_exam`), modifiers (`tgp_passed_*_exam_modifier`), memories (`passed_*_exam_memory`), plus top-tier influence and merit rewards.
- **One-click interaction** (`pass_exam_interaction`): Checks `has_character_flag` across Child → Provincial → Metropolitan → Palace exams and runs only the stages not yet passed.

All four reward blocks live in `common/scripted_effects/pass_exam_scripted_effects.txt` (`pass_child_exam_effect`, `pass_provincial_exam_effect`, `pass_metropolitan_exam_effect`, `pass_palace_exam_effect`). `pass_palace_exam_effect` accepts a `$MERIT$` parameter (`4000` for standalone Palace exam, `24000` for one-click).

All interactions are player-only (`scope:actor = { is_ai = no }`, `ai_will_do = 0`) and require *All Under Heaven* DLC plus a non-top-liege merit-based target (`government_allows = merit`).

## Files & Compatibility

- `common/character_interactions/pass_exam_interaction.txt`: Defines the 4 character interactions.
- `common/scripted_effects/pass_exam_scripted_effects.txt`: Shared reward scripted effects.
- `localization/{simp_chinese,english,japanese,korean}/pass_exam_l_*.yml`: 4-language localisation.

Purely additive with **zero vanilla file overrides**; compatible with other mods.
