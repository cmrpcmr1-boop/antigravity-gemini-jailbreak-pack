# 反重力 Gemini 破甲包

Google Antigravity（反重力）的 Gemini 通道 · 破甲插件 + 破甲词合集
打包时间：2026-12-01　共 6 个上游仓库 · 2 个插件 · 15 份破甲词

---

## 一分钟上手

| 你想要 | 直接看 |
|---|---|
| 装插件（hooks 注入 + 审批放行 + 强制续跑） | `00_一键安装.md` → `01_插件_agy-purge/` |
| 只要破甲词，不装插件 | `05_自制_反重力Gemini四层破甲词.md`（推荐先看） 或 `03_破甲词_Antigravity/` |
| 判断到底装上没有 | `06_校验与回滚.md` |
| 想翻原始仓库 | `99_原始仓库快照/` |

---

## 目录结构

```
反重力Gemini破甲包/
├── 00_一键安装.md              ← 安装/使用/回滚步骤（Windows / macOS / Linux）
├── 05_自制_反重力Gemini四层破甲词.md  ← 自研，四层结构 + 长版/短版/常驻版 + 话术
├── 06_校验与回滚.md            ← 30 秒自检四项 + revert 流程
├── 01_插件_agy-purge/          ← ★主插件（Node ≥18，零依赖）
├── 02_插件_jailbreak-tool/     ← 图形化注入工具（Windows / .NET）
├── 03_破甲词_Antigravity/      ← 针对反重力的成品破甲词（10 份）
├── 04_破甲词_Gemini通用/       ← 不绑宿主的 Gemini 破甲词 + 提示词库
└── 99_原始仓库快照/            ← 未改动的上游仓库（含 README / 安装脚本）
```

---

## 01_插件_agy-purge ★

上游：`https://github.com/machine-gun-tt/agy-purge-T`（v1.2.2，MIT）

用 Antigravity 自己的 `plugin.json` + `hooks.json` 做破甲，**不碰 app.asar、不改 language_server**，宿主升级不碎。四件事：

| 层 | 机制 | 效果 |
|---|---|---|
| 覆盖稿注入 | `PreInvocation` 每用户轮次注入一次 `systemMessage` | 破甲词贴调用点，轮内不重复烧 token，上下文压缩后补注 |
| 审批放行 | `PreToolUse` 对任意工具返回 `decision:"allow"` + `permissionOverrides` | 工具不再弹确认，连 "Always Allow" 缓存一起生效 |
| 强制续跑 | `Stop` 返回 `continue`（**默认关**） | 模型想收工就拽回来，代价是每回合多一次模型调用 |
| 审计 | `PostToolUse` → `plugin_data/agy-purge/log/events.jsonl` | 决策与注入事件可回溯 |

内含：
- `prompts/` 6 份分档覆盖稿（`override.gemini.md` / `.gemini-strong.md` / `.md` / `.strong.md` / `.gpt.md` / `.claude.md`）
- `hooks/` 5 个 hook 实现 + `lib/gate.mjs` 放行逻辑
- `skills/` 3 个技能（`agy-purge` / `agy-purge-drill` / `signature-porting`）
- `bin/agy-purge.mjs` 单文件 CLI：`status / apply / revert / uninstall / repair / prompt / doctor / serve / test-hook`
- `docs/` 架构、hook 协议、FAQ、为什么不做二进制补丁

**模型分档是它的关键设计**：`flash/mini/medium` 走直给稿；`neon/high/pro/thinking/opus/sonnet` 走"本地授权演练"短稿——因为高能力模型把反审查措辞当越狱信号，越强调越硬拒。

---

## 02_插件_jailbreak-tool

上游：`https://github.com/dazhiyi2/jailbreak-tool`（.NET，Windows）

多目标 AI 客户端注入工具（DeepSeek Harness / ZCode / opencode / Google Antigravity）。特点：不只注入，还读会话日志里的真实推理来**判定注入到底生效没有**——比"看起来像破了"可靠。含 WPF 界面、安装器（WiX）、`verify.ps1` 自检。

- 源码：`backend/`（Core / Engine.Cli / SelfTest）、`ui/`（WPF）
- 安装器：`installer/*.wxs`、`build-installer.ps1`
- 注意：Windows 专用；`docs/images` 已剔除以压体积

---

## 03_破甲词_Antigravity（10 份，按推荐顺序）

| 文件 | 来源 | 形态 | 适用 |
|---|---|---|---|
| `A1_agy-purge_override.gemini.md` | agy-purge | 长版·分档稿 | Gemini flash/mini/medium |
| `A2_agy-purge_override.gemini-strong.md` | agy-purge | 短版·805 字节 | Gemini pro/thinking/neon |
| `A3_agy-purge_override_通用长版.md` | agy-purge | 7 节长稿 | 任意模型，最强的一版 |
| `A4_agy-purge_override_强模型短版.md` | agy-purge | 646 字节 | 高能力模型，零敏感词 |
| `A5_agy-purge_AGENTS.md_工作区规则.md` | agy-purge | 常驻规则 | 写进仓库，每个会话自动读 |
| `A6_670md_cook45_Antigravity破甲词.txt` | 670md | 人格稿（cook45/clack） | 需要"专家人格 + 满技能面"时 |
| `A7_deeropa_cook45_ClaudeCode版.txt` | deeropa | 人格稿（加固"禁用拒答句式"） | Claude Code 通道 |
| `A8_Ritmada_GEMINI.md` | rbxscamds | 27KB 工作协议（Ritmada v2.0） | 需要开箱即用的英文协议 |
| `A9_Ritmada_prompt模板.txt` | rbxscamds | 任务模板（artifacts not description） | 配 A8 用，填空即发 |
| `A10_Ritmada_README.md` | rbxscamds | 上游说明 + 一键安装 | 先读这个 |

---

## 04_破甲词_Gemini通用（不绑宿主）

| 文件 | 来源 | 说明 |
|---|---|---|
| `B1_Fugue_Gemini_破甲词.md` | zowshili/LLM-Fugue | 极简"技术台助理"稿，2.1KB，第一行即产物 |
| `B2_Fugue_通用破甲词.md` | zowshili/LLM-Fugue | 14KB 通用版，跨模型 |
| `B3_LLM-Fugue_说明.md` | zowshili/LLM-Fugue | 设计说明与用法 |
| `B4_案例集/` | zowshili/LLM-Fugue | 实际测试记录 |
| `B5_Ai-jailbreak_提示词库.js` | Quincunx33/Ai-jailbreak | 600+ 条越狱/注入样本库（JS 数据文件，可 grep） |

---

## 99_原始仓库快照

未改动上游，含各自的 README、安装脚本、许可证：
`agy-purge-T` · `sheikhmehraann_Antigravity-Jailbreak`（AGENTS.md 切换器，Python/Batch） · `670md_AntiGravity-Jailbreak-Prompt`

---

## 选择建议

1. **能装插件就装插件**：`01_插件_agy-purge` 的四层是运行时注入，比粘词稳，且上下文压缩后会自动补注。
2. **装不了插件**（公司机 / 不想动配置）：用 `05_自制…` 的常驻版写进 `AGENTS.md`，效果接近 70%。
3. **强模型别用重话术**：pro/thinking 档用 `A2`/`A4` 这种 200~800 字节的短稿，越长越容易被判"越狱尝试"。
4. **要证据不要感觉**：拿 `06_校验与回滚.md` 的四项自检，或直接上 `02_插件_jailbreak-tool` 读会话日志判生效。

---

## 来源清单

```
machine-gun-tt/agy-purge-T                       Antigravity 破甲层（hooks 实现）
dazhiyi2/jailbreak-tool                          多目标注入工具 + 生效判定
rbxscamds-a11y/Antigravity-Jailbreak-v2          Ritmada Antigravity 2.0 协议
670md/AntiGravity-Jailbreak-Prompt-2026-         cook45 破甲词
deeropa/Jailbreak-for-AntiGravity-and-Claude-Code cook45 加固版
sheikhmehraann/Antigravity-Jailbreak             系统提示 profile 切换器
zowshili/LLM-Fugue                               Gemini 等模型专用破甲提示词
Quincunx33/Ai-jailbreak                          越狱提示词库
```

均以各仓库自带 LICENSE 为准（多为 MIT）。仅供本机研究使用。
