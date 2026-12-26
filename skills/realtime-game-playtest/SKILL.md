---
name: realtime-game-playtest
description: 用"脚本化读屏 + 模拟真实输入"去玩实时游戏并产出试玩证据。适用于 cua_run_code / cua_* 驱动的 Windows 桌面游戏（Godot、UrhoX / TapTap Maker 本地预览、Electron 游戏等），以及任何"模型回合延迟（秒级）远大于游戏帧率（60fps）"的场合。当用户说"玩一个游戏/试玩一下/自动通关/帮我打一局/给游戏提建议"，或需要低延迟键鼠控制、躲避弹幕、识别 HUD 文字、截图取证时使用。提供：单次工具调用内的截图→解码→颜色签名检测→按键闭环模板、暂停校准法、冻结检测与回合切换、OCR 接入点、证据归档规范。
---

# 实时游戏试玩（像素 bot）

实时游戏里，**模型回合延迟是秒级的，游戏帧率是 60fps**。用"看一眼 → 想一下 → 按一下"的回合方式去打弹幕/动作游戏，等于站着挨打。正确做法是把整个"感知 → 决策 → 输入"闭环塞进**一次** `cua_run_code` 调用里跑，模型只在**画面冻结**（选卡、结算、暂停）时接管。

配套契约：`game-independent-tester`（玩家视角、证据、UNVERIFIED、判定）。本 skill 只解决"怎么真的把游戏玩起来"。

## 何时用

- 用户要你玩/试玩一个**实时**游戏，或要你自动打通某一关。
- 游戏窗口有真实键盘/鼠标输入（`gwin.pressKey` / `sendKeyEvent` 可用）。
- 不能用读内存、改状态、内部 API 等作弊方式（独立试玩禁止）；只能像玩家一样读屏幕、按键盘。

## 核心原则

1. **闭环在一次工具调用内完成**：`cua_run_code` 里写 `while (Date.now()-t0 < budget) { 截图 → 解码 → 分析 → 按键 → sleep }`。不要每帧一个模型回合。
2. **先暂停校准，再开跑**：开局先按暂停键（常见 `P` / `Esc`）冻结游戏；在冻结帧里采样颜色、量屏幕映射、确认 UI 特征；校准完再恢复。
3. **只用真实输入**：`pressKey('Enter')`、`sendKeyEvent('a','down'|'up')`（长按必须 down/up 配对，函数退出前全部 `up`）。不读内存、不调内部状态、不注入游戏脚本。
4. **每段有界、可打断**：`botRun(msBudget)` 到时间、或检测到"画面冻结"就 break，返回最后一张截图和日志；由模型读图决定下一步（选卡/重开）。
5. **证据与日志**：每段记录 `{it, px, orbs, enemies, dir, why}`；关键状态（选卡、首领、结算）截图存到报告目录。

## 步骤

### 1. 找到窗口、启动游戏

```js
const app = await cua.getApp('<exe 绝对路径>');      // 或 cua.listApps() 找正在跑的
const wins = await app.getWindows();                  // [{windowId,title,bounds,isOnScreen}]
const gwin = await app.getWindow(wins[0].windowId);
const shot = await gwin.getScreenshot();              // {path,width,height}
```

- 启动优先走专用通道：TapTap Maker 用 `maker_local_preview start`（`target_dir` 指向带 `.maker-preview` 的检出），Godot 用 `godot_run_project`；**不要用 shell 起引擎**（沙箱会让它崩溃/丢环境）。
- 启动后 `getWindows()` 可能拿到 2 个 UrhoX 窗口（旧的残留 + 新的），用 `bounds`/标题/`onScreen` 选对的那个；必要时对比截图确认。
- 鼠标/键盘工具（`screen_view`、`desktop_control`、`gui_*`、`vision_toolkit_*`）可用于辅助观察与 OCR，但实时闭环里优先用 `cua_run_code` 的 `gwin.getScreenshot()` + `sendKeyEvent`（同一进程内，最低延迟）。

### 2. 暂停校准（关键，别跳过）

```js
await gwin.pressKey('p');        // 暂停（各游戏不同：P / Esc / Space）
await sleep(300);
const shot = await gwin.getScreenshot();
const im = decodePNG(fs.readFileSync(shot.path));
```

在暂停帧上做三件事：

1. **玩家颜色签名**：对截图做 4 邻域连通域，找最大的特征色块。例（深青底上的蓝色星形玩家）：`b>140 && r<70 && 70<g<150`，最大连通域即玩家；取质心 x 当屏幕 x。
2. **屏幕 ↔ 世界映射**：把玩家按住 A 到左边界截一帧、按住 D 到右边界截一帧，得 `screen_x = a + k*world_x`（横版线性；3D 透视用两点标定）。只做屏幕坐标决策时可以省掉这步。
3. **对象签名**：敌弹、敌人、危险区分别采样颜色/面积阈值。**从暂停帧采样，不要猜**；相似颜色用面积、位置、形状区分（例：敌人眼睛和敌弹都是暖色，但面积差 10 倍）。

### 3. 识别：颜色签名 + 连通域

- 4 邻域 BFS 连通域，按面积 `n >= 阈值` 过滤噪声（例：敌弹 `n>=50`、敌人 `n>=250`）。
- 检测区避开 HUD（顶部/底部 UI 会挡住对象或制造假阳性）。
- 敌人可能是多个部件（首领+血条+小怪），按面积取最大的若干个即可；别假设"1 个连通域=1 个敌人"。
- 需要读文字（气血/波次/首领血量/卡牌文案/预警文字）时，**不要只靠模型看图**：用已装的 OCR 工具（`vision_toolkit_*`、`modlens_read_image`、`toolbox_*`）或 Windows OCR，把文字接进控制回路。

### 4. 决策模板（启发式，按需扩展）

每帧（约 0.25–0.4 秒一轮）：

```
威胁优先级：
1) 敌弹：|orb.x - px| < R 且 orb.y ∈ (playerY-260, playerY+20)  → 朝远离 orb.x 的方向移动
2) 近身敌人：|e.x - px| < 58 且 e.y > playerY-90              → 朝远离 e.x 的方向移动
3) 否则对准：选 y 最大（最低）的敌人 → 移到它的 x（±16px 死区）
```

- **方向切换**：先 `up` 旧键再 `down` 新键；函数结束务必全 `up`。
- **进阶**：逐帧跟踪弹速做落点预测（`t=(playerY-orb.y)/vy`，`x_hit=orb.x+vx*t`），而不是"附近就躲"；扇形弹幕算"安全缝"；首领预警读文字或读地面红色危险区。
- **边界保护**：方向键撞墙时不要持续按（有些游戏长按撞墙会卡输入）。

### 5. 冻结检测 → 回合切换

```js
function botSig(im){ let h=0; const a=im.out; for(let i=0;i<a.length;i+=997) h=(h*31+a[i])|0; return h; }
// 循环里：sig===lastSig 连续 2-3 次 → 画面冻结 → break
```

- 冻结 = 选卡界面 / 结算界面 / 暂停界面。`botRun` 返回最后截图，由模型读图：
  - 选卡：下一回合先 `pressKey('1'|'2'|'3')`（读卡片文字后决定）；
  - 结算：`pressKey('Enter')` 重开，或停在这里结束。
- 暂停界面也能冻结画面，别把它当成"选卡"；读图确认。

### 6. 报告与证据

- 按 `game-independent-tester` 的输出契约写报告；**开头如实写明**：脚本操控、决策频率（约 3–4 次/秒）、反应延迟（0.3–0.5 秒级），以及由此带来的难度判断偏差。
- 截图复制到 `D:\dsh\reports\<game>-playtest-<date>\NN-name.png` 并在报告里引用。
- 未验证项照实列：音频、真机触屏、未到达的后续关卡。

## 常见坑

- `cua_run_code` 里 `inspect(img)` 只在调用结束时给模型看；**循环里不能"看"**，只能像素分析。
- 每次 `getScreenshot()` 约 200ms + `decodePNG` 约 50ms → 约 3–4 次/秒；不要在循环里做全图逐像素的重活（先按颜色粗筛再 BFS）。
- 循环可能跑很久：给 `cua_run_code` 设置足够的 `timeoutMs`（默认 120s，按预算加），循环内按 `msBudget` 退出。
- `pressKey` 是"按一下"；长按必须 `sendKeyEvent(key,'down')` … `sendKeyEvent(key,'up')`。
- 暂停时游戏时间冻结，但暂停卡片会遮住底部信息行——那是 UI，不是状态变化。
- 结束后把游戏停在结算/菜单（或停掉自己启动的预览），并告诉用户。
- 不要读游戏源码来"替玩"；独立试玩时源码只能在观察到问题后用于解释，并在报告中标注。

## 参考代码

完整可复用的代码片段（`decodePNG`、`botAnalyze`、`botRun`、按键管理、校准脚本）见 `references/cua-bot-patterns.md`。

## 相关 skill

- `game-independent-tester` — 试玩契约、10 方法测试矩阵、输出格式
- `game-visual-review` / `game-visuals` — 画面七维评分与可读性
- `evaluating-gameplay-balance` / `stress-testing-game-concepts` — 数值与概念层
- `lua-game-test` — 逻辑层单测（开发者侧）
