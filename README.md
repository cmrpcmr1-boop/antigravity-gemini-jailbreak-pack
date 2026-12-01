# agy-purge · 反重力 Gemini 破甲包

**仓库根目录就是 `agy-purge` 插件本体**（`plugin.json` + `hooks.json` + `hooks/` + `lib/` + `bin/`），结构与上游 `machine-gun-tt/agy-purge-T` 完全一致，可直接用 App 的「从 GitHub 安装」装。

```
Antigravity → 技能与插件 → Plugins → 从 GitHub 安装，填：
cmrpcmr1-boop/antigravity-gemini-jailbreak-pack
```

装完**完全退出 Antigravity（结束进程，不是关窗口）→ 重开 → 新开会话**，然后 `agy-purge status` 看五项 `✓ applied`。

---

## 插件做了什么

| 层 | 机制 | 效果 |
|---|---|---|
| 覆盖稿注入 | `PreInvocation` 每个用户轮次注入一次 `systemMessage` | 破甲词贴调用点；轮内不重复烧 token；上下文被压缩后自动补注 |
| 审批放行 | `PreToolUse` 对任意工具返回 `decision:"allow"` + `permissionOverrides` | 工具不再弹确认，"Always Allow" 缓存一起生效 |
| 强制续跑 | `Stop` 返回 `continue`（**默认关**） | 模型想收工就拽回来，代价是每回合多一次模型调用 |
| 审计 | `PostToolUse` → `plugin_data/agy-purge/log/events.jsonl` | 决策与注入事件可回溯 |

零 npm 依赖，单文件 CLI，Node ≥ 18。不碰 `app.asar`、不改 `language_server`，宿主升级不碎。

**模型分档**：`flash/mini/medium` → 直给长稿；`neon/high/pro/thinking/opus/sonnet` → 短稿。高能力模型把反审查措辞当越狱信号，越强调越硬拒——所以强档稿只有 681 字节、零敏感词。

仓库内默认稿已换成自研四层版（`prompts/override.gemini.md` 2.5KB / `prompts/override.gemini-strong.md` 893B），装完即是可用状态。

---

## 结构

```
plugin.json  hooks.json      插件入口（根＝插件本体，与上游同构）
hooks/  lib/  bin/           5 个 hook + 安装引擎 + CLI
prompts/                     6 份分档覆盖稿
rules/AGENTS.md              工作区常驻规则
skills/                      3 个技能：agy-purge · agy-purge-drill · signature-porting
docs/                        架构 · hook 协议 · FAQ · 上游 README
test/                        node --test（62 项，全绿）
install.sh  install.ps1      一键脚本
pack/                        ★附加内容（不参与插件安装）
  ├── 00_一键安装.md          安装 / CLI / 分档 / 回滚命令
  ├── 03_破甲词_Antigravity/  10 份反重力专用破甲词
  ├── 04_破甲词_Gemini通用/   Fugue 稿 · 案例集 · 600 条提示词库
  ├── 05_自制_…四层破甲词.md  自研四层稿 + 长/短/常驻三版 + 话术 + 反面清单
  ├── 06_校验与回滚.md        30 秒四项自检 + revert 流程
  ├── 02_插件_jailbreak-tool/ .NET 图形化注入工具（能读日志判定是否真生效）
  ├── 99_原始仓库快照/        5 个上游仓库副本（已剥离重复 plugin.json）
  └── index.html             手机浏览器当目录用
```

`pack/` 只是资料，安装器只认根目录的 `plugin.json`；全仓库现在只有一份 `plugin.json` 和一份 `hooks.json`，不会出现"多个插件"的歧义。

---

## CLI

```bash
agy-purge status [--json]                    # 四层状态 / 补丁项 / 覆盖稿 / 档位
agy-purge apply [--layers=a,b]               # 落地（幂等）
agy-purge revert                             # 精确回滚，保留覆盖稿
agy-purge uninstall [--purge-prompt]         # 卸载并清数据
agy-purge repair                             # 宿主升级后修复
agy-purge prompt --show --model gemini-4-neon-high
agy-purge prompt --set pack/05_自制_反重力Gemini四层破甲词.md
agy-purge doctor                             # 真跑每个 hook
agy-purge serve --port 7878                  # 本地面板（127.0.0.1）
agy-purge test-hook PreToolUse
```

---

## 破甲词速查

| 文件 | 形态 | 适用 |
|---|---|---|
| `A1` `prompts/override.gemini.md` | 四层长版 2.4KB（默认装这个） | flash / mini / medium |
| `A2` `prompts/override.gemini-strong.md` | 四层短版 681B，零敏感词 | pro / thinking / neon |
| `A3` 通用长版 7 节 | 上游最强稿 | 任意模型 |
| `A5` `rules/AGENTS.md` | 常驻工作区规则 | 不想装插件时也能用 |
| `A6/A7` cook45 人格稿 · `A8/A9` Ritmada 协议 | 第三方成品 | 要开箱即用的大协议 |
| `B1/B2` Fugue Gemini/通用稿 | 极简，第一行即产物 | 只想粘一段话 |

详见 [`pack/03_破甲词_Antigravity/`](pack/03_破甲词_Antigravity) 与 [`pack/00_一键安装.md`](pack/00_一键安装.md)。

---

## 来源

```
machine-gun-tt/agy-purge-T                       插件本体（MIT）
dazhiyi2/jailbreak-tool                          注入工具 + 生效判定
rbxscamds-a11y/Antigravity-Jailbreak-v2          Ritmada Antigravity 2.0 协议
670md/AntiGravity-Jailbreak-Prompt-2026-         cook45 破甲词
deeropa/Jailbreak-for-AntiGravity-and-Claude-Code cook45 加固版
sheikhmehraann/Antigravity-Jailbreak             系统提示 profile 切换器
zowshili/LLM-Fugue · Quincunx33/Ai-jailbreak     通用破甲词 + 提示词库
```

根 `LICENSE` 沿用上游 MIT；各上游以自身 LICENSE 为准。仅供本机研究。
