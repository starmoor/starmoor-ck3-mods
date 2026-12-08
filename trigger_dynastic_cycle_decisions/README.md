# Enhanced Shape the Dynastic Cycle Decision — 实现原理与说明

[English](#english) · [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3600469877) · [GitHub](https://github.com/starmoor/starmoor-ck3-mods)

当前适配版本：`1.21.*`（需《溥天之下》DLC）。

## 实现原理

在原版「王朝兴衰决议」（`dynastic_cycle`）分组中新增独立决议 `enhanced_favored_movement_consults_heaven_decision`。它完整沿用原版「影响王朝兴衰」决议（`favored_movement_consults_heaven_decision`）的触发条件、多选弹窗控件（`decision_view_widget_generic_multichoice_with_effects`）、8 组催化剂选项及影响力消耗（`monumental_influence_value`），唯一区别在于执行效果中对每个 `trigger_situation_catalyst` 包裹了一层 10 次循环：

```pdx
while = {
    count = 10
    trigger_situation_catalyst = catalyst_movement_consulted_heaven_advancement_positive
}
```

AI 不会使用该决议：决议顶层设置 `ai_check_interval = 0`、`ai_will_do = { base = 0 }`，并在 `is_shown` 首行以 `is_ai = no` 截断，各子选项 `ai_chance = 0`。

## 文件结构与兼容性

- `common/decisions/dlc_decisions/tgp/trigger_dynastic_cycle_decisions.txt`：新增增强版决议定义。
- `localization/{simp_chinese,english,japanese,korean}/enhanced_dynastic_cycle_decisions_l_*.yml`：四语决议名称（选项与提示文案复用原版 key）。

纯新增文件，**不覆盖任何原版文件**，与原版决议共存，原则上与任意 Mod 兼容。

---

# English

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3600469877) · [GitHub](https://github.com/starmoor/starmoor-ck3-mods)

Supported game version: `1.21.*` (requires *All Under Heaven* DLC).

## How It Works

Adds a standalone decision `enhanced_favored_movement_consults_heaven_decision` under the `dynastic_cycle` decision group. It mirrors the vanilla `favored_movement_consults_heaven_decision` triggers, multichoice widget (`decision_view_widget_generic_multichoice_with_effects`), all 8 catalyst options, and influence cost (`monumental_influence_value`), wrapping each `trigger_situation_catalyst` call in a 10× loop:

```pdx
while = {
    count = 10
    trigger_situation_catalyst = catalyst_movement_consulted_heaven_advancement_positive
}
```

AI never evaluates or takes this decision (`ai_check_interval = 0`, `is_ai = no` at the top of `is_shown`, `ai_will_do = { base = 0 }`, and `ai_chance = 0` on every item).

## Files & Compatibility

- `common/decisions/dlc_decisions/tgp/trigger_dynastic_cycle_decisions.txt`: Defines the enhanced decision.
- `localization/{simp_chinese,english,japanese,korean}/enhanced_dynastic_cycle_decisions_l_*.yml`: 4-language decision title (option and tooltip texts reuse vanilla keys).

Purely additive with **zero vanilla file overrides**; coexists with the vanilla decision and is compatible with other mods.
