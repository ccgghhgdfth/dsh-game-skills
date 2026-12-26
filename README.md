# dsh-game-skills

一套面向 AI 编程助手的游戏开发、测试与内容制作技能包，源自 DeepSeek Harness (DSH) 游戏工作室工作流，现开源分享。

## 包含的技能

| Skill | 用途 |
| --- | --- |
| [`asset-license-audit`](skills/asset-license-audit/SKILL.md) | Audit game assets for licensing and commercial-release risk — images, fonts, music/SFX, third-party code licences, source provenance, evidence retention, and a clear to-verify state for anything undetermined. Use wheneve |
| [`evaluating-gameplay-balance`](skills/evaluating-gameplay-balance/SKILL.md) | Evaluates and improves gameplay balance from telemetry in any engine. Use when comparing monotonous vs exploratory play, diagnosing death/spawn/scoring/input issues, setting difficulty, timer, or pacing targets with huma |
| [`game-independent-tester`](skills/game-independent-tester/SKILL.md) | Act as an independent playtester — a normal player, not the developer. Use when a game needs a blind, evidence-based playtest, experience scoring, Bug reproduction or delivery review. This role plays through real input a |
| [`game-ui-aesthetics`](skills/game-ui-aesthetics/SKILL.md) | Design and review game-specific UI — HUD, skill bars, inventory, character stats, minimap, combat interfaces, menu hierarchy and mobile touch layouts. Use when working on any in-game screen, HUD readability, skill cooldo |
| [`game-visual-review`](skills/game-visual-review/SKILL.md) | Review real game screenshots and running frames with a 7-dimension 100-point visual quality report — composition, colour/value/contrast, style consistency, HUD defects, character/scene readability, before/after compariso |
| [`lua-game-test`](skills/lua-game-test/SKILL.md) | Test Lua game logic with assertions, boundary cases, save-game consistency, numeric/economy checks, regression suites and test reports. Use whenever the user asks to test, verify or regression-check Lua game code — inclu |
| [`realtime-game-playtest`](skills/realtime-game-playtest/SKILL.md) | 用"脚本化读屏 + 模拟真实输入"去玩实时游戏并产出试玩证据。适用于 cua_run_code / cua_* 驱动的 Windows 桌面游戏（Godot、UrhoX / TapTap Maker 本地预览、Electron 游戏等），以及任何"模型回合延迟（秒级）远大于游戏帧率（60fps）"的场合。当用户说"玩一个游戏/试玩一下/自动通关/帮我打一局/给游戏提建议"，或需要低延迟键鼠控制、躲避弹幕、识别 HUD 文字、截图取证时使 |
| [`stress-testing-game-concepts`](skills/stress-testing-game-concepts/SKILL.md) | Audits one or more game concepts, rule specs, or early prototypes adversarially for unreachable goals, dominant simple policies, agency collapse, irrelevant mechanics, reward exploits, and unsupported design claims while |
| [`video-recap`](skills/video-recap/SKILL.md) | General-purpose AI video editing and narration recap skill for 30–240s shorts and multi-episode long-form recaps, powered by minimal atomic CLIs (Python stdlib + ffmpeg/ffprobe) and a single canonical timeline.json. Supp |
| [`video-reference`](skills/video-reference/SKILL.md) | Analyze a finished reference video locally to extract shot rhythm, loudness/audio density, and contact sheets, then distill reusable editing and storytelling patterns into plain Markdown REFERENCE_NOTES.md without leakin |

## 安装

把 `skills/` 下需要的目录复制到你的助手技能目录即可：

```bash
# Claude Code / 兼容 Claude 的工具
cp -r skills/<name> ~/.claude/skills/

# DSH / 其他使用 .agents/skills 的工具
cp -r skills/<name> ~/.agents/skills/
```

## 许可与致谢

本仓库整体采用 [MIT License](LICENSE)。

- `skills/video-recap/references/jianying/` 中的剪映协议模板来自 [`duoec/duo-video`](https://github.com/duoec/duo-video)（MIT），已保留 `LICENSE.duo-video` 与 `SOURCE.md`。
- 未收录 `game-visuals`、`game-dev-taste`、`pixel-character-aesthetics`、`procedural-audio-taste`、`game-art-guide`、`software-copyright-materials` 等已有公开来源的技能。
