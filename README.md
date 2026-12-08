# Starmoor CK3 Mods

[English](#english)

《十字军之王 III》独立轻量化 Mod 合集，聚焦《溥天之下》官僚/科举体验优化与高频弹窗合并。仓库内每个 Mod 子目录可单独启用或自由组合，同时提供 Steam 创意工坊订阅与 GitHub Release 手动安装包。

## Mod 列表

| Mod | 目录 | 简介 | 适配版本 | 下载 |
| --- | --- | --- | --- | --- |
| **Quick Career Management** | [`career_managment/`](career_managment/) | 右键角色一键切换文官/武官官途、接受/拒绝任命（零文件覆盖） | `1.21.*` | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3598735569) · [ZIP](https://github.com/starmoor/starmoor-ck3-mods/releases/latest/download/career_managment.zip) |
| **Combined Prisoner Messages** | [`no_mass_messages/`](no_mass_messages/) | 合并批量处决、释放囚犯与任命候选顺位弹窗（仅覆盖 4 条消息定义） | `1.21.*` | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3599391954) · [ZIP](https://github.com/starmoor/starmoor-ck3-mods/releases/latest/download/no_mass_messages.zip) |
| **一键科举 Pass merit exam** | [`pass_exam/`](pass_exam/) | 右键角色逐级或一键通过童子试、乡试、会试、殿试（零文件覆盖） | `1.21.*` | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3597169709) · [ZIP](https://github.com/starmoor/starmoor-ck3-mods/releases/latest/download/pass_exam.zip) |
| **Enhanced Shape the Dynastic Cycle** | [`trigger_dynastic_cycle_decisions/`](trigger_dynastic_cycle_decisions/) | 新增增强版「影响王朝兴衰」决议，单次触发 10 倍催化剂效果，AI 不使用（零文件覆盖） | `1.21.*` | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3600469877) · [ZIP](https://github.com/starmoor/starmoor-ck3-mods/releases/latest/download/trigger_dynastic_cycle_decisions.zip) |

各 Mod 的实现原理、文件结构与兼容性说明见对应子目录的 `README.md`。

## 安装方式

### Steam 创意工坊
直接点击表格中的创意工坊链接订阅，后续更新会自动同步。

### GitHub Release 手动安装
1. 前往本仓库 [Releases](../../releases) 页面，下载对应 Mod 的 `.zip` 压缩包。
2. 将压缩包直接解压到 CK3 本地 Mod 目录，路径见文末 [Mod 目录路径](#mod-目录路径--mod-directory-paths)；解压后目录中应同时出现 `<mod名>/` 文件夹与 `<mod名>.mod` 文件。
3. 打开 Paradox 启动器，在播放集中勾选启用即可。

---

# English

A collection of standalone lightweight *Crusader Kings III* mods focused on *All Under Heaven* bureaucracy/examination QoL and notification spam reduction. Each mod subdirectory can be enabled individually or combined freely, distributed via Steam Workshop and GitHub Releases.

## Mods

| Mod | Directory | Summary | Game Version | Download |
| --- | --- | --- | --- | --- |
| **Quick Career Management** | [`career_managment/`](career_managment/) | Right-click character interactions to switch civilian/military career paths and accept/refuse appointments (zero file overrides) | `1.21.*` | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3598735569) · [ZIP](https://github.com/starmoor/starmoor-ck3-mods/releases/latest/download/career_managment.zip) |
| **Combined Prisoner Messages** | [`no_mass_messages/`](no_mass_messages/) | Combines mass execution, prisoner release, and appointment candidacy popups (overrides only 4 message entries) | `1.21.*` | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3599391954) · [ZIP](https://github.com/starmoor/starmoor-ck3-mods/releases/latest/download/no_mass_messages.zip) |
| **一键科举 Pass merit exam** | [`pass_exam/`](pass_exam/) | Right-click interactions to pass Child, Provincial, Metropolitan, and Palace exams individually or in one click (zero file overrides) | `1.21.*` | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3597169709) · [ZIP](https://github.com/starmoor/starmoor-ck3-mods/releases/latest/download/pass_exam.zip) |
| **Enhanced Shape the Dynastic Cycle** | [`trigger_dynastic_cycle_decisions/`](trigger_dynastic_cycle_decisions/) | Standalone decision triggering 10× vanilla Shape the Dynastic Cycle catalyst per click; player-only (zero file overrides) | `1.21.*` | [Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3600469877) · [ZIP](https://github.com/starmoor/starmoor-ck3-mods/releases/latest/download/trigger_dynastic_cycle_decisions.zip) |

See each mod's subdirectory `README.md` for implementation details, file layout, and compatibility notes.

## Installation

### Steam Workshop
Subscribe via the Workshop links in the table above for automatic updates.

### Manual Install from GitHub Releases
1. Download the `.zip` archive for the mod you want from [Releases](../../releases).
2. Extract it directly into your local CK3 `mod` folder, see [Mod Directory Paths](#mod-目录路径--mod-directory-paths) below. Both `<mod-name>/` and `<mod-name>.mod` should sit side by side in `mod/`.
3. Enable the mod in your Paradox Launcher playset.

---

## Mod 目录路径 / Mod Directory Paths

| OS | Path |
| --- | --- |
| Windows | `%USERPROFILE%\Documents\Paradox Interactive\Crusader Kings III\mod\` |
| macOS | `~/Documents/Paradox Interactive/Crusader Kings III/mod/` |
| Linux | `~/.local/share/Paradox Interactive/Crusader Kings III/mod/` |

## 许可证 / License

[GNU General Public License v3.0](LICENSE)
