# Combined Prisoner Messages (`no_mass_messages`) — 实现原理与说明

[English](#english) · [Steam 创意工坊](https://steamcommunity.com/sharedfiles/filedetails/?id=3599391954) · [GitHub](https://github.com/starmoor/starmoor-ck3-mods)

当前适配版本：`1.21.*`。

## 实现原理

CK3 消息系统（`common/messages/`）支持按消息类型设置 `combine_into_one = yes`，开启后同一时刻高频触发的同类弹窗会被引擎合并为 1 条。

本 Mod 采用**最小化单条目覆盖**方案，不覆盖任何角色互动文件（如 `00_prison_interactions.txt`），仅在独立文件 `common/messages/nmm_override_messages.txt` 中为以下 4 个原版消息类型开启 `combine_into_one = yes`：

| 消息类型 | 原始定义文件 | 对应场景 |
| --- | --- | --- |
| `event_toast_effect_neutral` | `common/messages/00_messages.txt` | 批量释放囚犯等中性 toast 通知 |
| `event_prison_neutral` | `common/messages/01_court_messages.txt` | 批量处决等监狱中性通知 |
| `msg_governor_candidate_promoted_leading` | `common/messages/07_ep3_messages.txt` | 任命候选进入第一顺位 |
| `msg_governor_candidate_demoted_leading` | `common/messages/07_ep3_messages.txt` | 任命候选在继承中落入下风 |

> **为什么不修改 `00_prison_interactions.txt`？**  
> 早期版本曾通过覆盖 `release_from_prison_interaction` 来改用自定义消息类型，但该互动逻辑长达数百行且随版本频繁调整，容易因原版更新导致交互失效（例如此前「协商释放 → 招募」不生效）。改为直接覆盖 `event_toast_effect_neutral` 后，互动逻辑完全交由原版执行，彻底避免版本漂移与互动冲突。

## 文件结构与兼容性

- `common/messages/nmm_override_messages.txt`：覆盖上述 4 条消息定义（共 42 行）。

因按条目加载而非整文件替换，**仅在有其他 Mod 同时修改这 4 个同名消息条目时**才存在覆盖顺序差异；与所有修改角色互动或决议的 Mod 完全兼容。

---

# English

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3599391954) · [GitHub](https://github.com/starmoor/starmoor-ck3-mods)

Supported game version: `1.21.*`.

## How It Works

CK3's message system (`common/messages/`) supports `combine_into_one = yes` per message type, collapsing rapid-fire notifications of the same type into a single popup.

Rather than overriding any character interaction files (such as `00_prison_interactions.txt`), this mod uses a **minimal per-entry override** in `common/messages/nmm_override_messages.txt` to enable `combine_into_one = yes` on four vanilla message types:

| Message Type | Vanilla Source File | Triggered By |
| --- | --- | --- |
| `event_toast_effect_neutral` | `common/messages/00_messages.txt` | Mass prisoner release and other neutral event toasts |
| `event_prison_neutral` | `common/messages/01_court_messages.txt` | Mass execution and other neutral prison notifications |
| `msg_governor_candidate_promoted_leading` | `common/messages/07_ep3_messages.txt` | Appointment candidacy: first in line |
| `msg_governor_candidate_demoted_leading` | `common/messages/07_ep3_messages.txt` | Appointment candidacy: losing title in succession |

> **Why not override `00_prison_interactions.txt`?**  
> Earlier versions overrode `release_from_prison_interaction` to swap its message type. Because that interaction is hundreds of lines long and changes across patches, overriding it caused regressions (such as Negotiate Release → Recruit failing). Overriding `event_toast_effect_neutral` directly keeps all vanilla interaction logic untouched.

## Files & Compatibility

- `common/messages/nmm_override_messages.txt`: Overrides only the 4 message entries above (42 lines total).

Uses per-entry overrides rather than replacing whole vanilla files. Only conflicts if another mod modifies the exact same 4 message keys; fully compatible with interaction and decision mods.
