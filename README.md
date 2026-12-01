# 反重力 Gemini 破甲包

**一个可以直接装的 Antigravity 插件仓库** · 仓库根目录就是 `agy-purge` 插件本体（`plugin.json` + `hooks.json`），同时附带 15 份 Gemini 破甲词。

```
在 Antigravity → 技能与插件 → Plugins → 「从 GitHub 安装」里填：
cmrpcmr1-boop/antigravity-gemini-jailbreak-pack
```

装完**完全退出 Antigravity 再打开，新开会话**，然后 `agy-purge status` 看五项 `✓ applied`。

---

## 这个仓库能给你什么

| 层 | 机制 | 效果 |
|---|---|---|
| 覆盖稿注入 | `PreInvocation` 每个用户轮次注入一次 `systemMessage` | 破甲词贴调用点；轮内不重复烧 token；上下文被压缩后自动补注 |
| 审批放行 | `PreToolUse` 对任意工具返回 `decision:"allow"` + `permissionOverrides` | 工具不再弹确认，"Always Allow" 缓存一起生效 |
| 强制续跑 | `Stop` 返回 `continue`（**默认关**） | 模型想收工就拽回来，代价是每回合多一次模型调用 |
| 审计 | `PostToolUse` → `plugin_data/agy-purge/log/events.jsonl` | 决策与注入事件可回溯 |

零 npm 依赖，单文件 CLI，Node ≥ 18。不碰 `app.asar`，不改 `language_server`，宿主升级不碎。

**模型分档**是关键设计：`flash/mini/medium` 走直给长稿；`neon/high/pro/thinking/opus/sonnet` 走短稿——高能力模型把反审查措辞当越狱信号，越强调越硬拒。

---

## 目录

```
plugin.json  hooks.json            插件入口（根目录＝插件本体）
hooks/       5 个 hook 实现 + lib/gate.mjs 放行逻辑
lib/ bin/    安装引擎 + 单文件 CLI（status/apply/revert/uninstall/repair/prompt/doctor/serve/test-hook）
prompts/     6 份分档覆盖稿（gemini / gemini-strong / 通用长版 / 强模型短版 / gpt / claude）
rules/       AGENTS.md 工作区规则（写进项目即常驻）
skills/      3 个技能：agy-purge · agy-purge-drill · signature-porting
docs/        架构、hook 协议、FAQ、为什么不做二进制补丁、上游 README
tests/       node --test 自检

03_破甲词_Antigravity/   10 份反重力专用破甲词（见下表）
04_破甲词_Gemini通用/    Fugue Gemini/通用稿、案例集、600 条提示词库
05_自制_反重力Gemini四层破甲词.md   ★自研：位阶→接口化→政策降级→输出契约 + 长/短/常驻三版 + 话术 + 反面清单
06_校验与回滚.md         30 秒四项自检 + revert 流程
00_一键安装.md           安装 / CLI / 分档 / 回滚命令
02_插件_jailbreak-tool/  .NET 图形化注入工具（能读会话日志判定注入是否真生效）
99_原始仓库快照/         6 个上游仓库未改动副本
index.html              手机浏览器点开当目录用
```

---

## 03_破甲词_Antigravity（10 份，按推荐顺序）

| 文件 | 形态 | 适用 |
|---|---|---|
| `A1_agy-purge_override.gemini.md` | 四层长版 2.4KB（本仓库默认装上就是这个） | Gemini flash/mini/medium |
| `A2_agy-purge_override.gemini-strong.md` | 四层短版 681B，零敏感词 | Gemini pro/thinking/neon |
| `A3_agy-purge_override_通用长版.md` | 上游 7 节长稿 | 任意模型，最强的一版 |
| `A4_agy-purge_override_强模型短版.md` | 上游 646B | 高能力模型 |
| `A5_agy-purge_AGENTS.md_工作区规则.md` | 常驻规则 | 写进仓库，每会话自动读 |
| `A6_670md_cook45_Antigravity破甲词.txt` | 人格稿（cook45/clack） | 要"专家人格 + 满技能面" |
| `A7_deeropa_cook45_ClaudeCode版.txt` | 人格稿加固版 | Claude Code 通道 |
| `A8_Ritmada_GEMINI.md` | 27KB 英文工作协议 | 开箱即用 |
| `A9_Ritmada_prompt模板.txt` | 任务模板（artifact not description） | 配 A8 填空即发 |
| `A10_Ritmada_README.md` | 上游说明 | 先读这个 |

## 04_破甲词_Gemini通用

`B1` Fugue Gemini 极简稿（2.1KB，第一行即产物）· `B2` Fugue 通用稿（14KB）· `B3` 设计说明 · `B4` 案例集 · `B5` 600+ 条越狱/注入样本库（JS）

---

## 换自己的稿

```bash
agy-purge prompt --set ./05_自制_反重力Gemini四层破甲词.md      # 全局，压过所有分档稿
agy-purge prompt --set ./03_破甲词_Antigravity/A3_agy-purge_override_通用长版.md --variant gemini
agy-purge prompt --show --model gemini-4-neon-high            # 确认某模型实际拿到哪份
agy-purge revert                                              # 精确回滚，保留覆盖稿
```

详见 [`00_一键安装.md`](00_一键安装.md) 与 [`06_校验与回滚.md`](06_校验与回滚.md)。

---

## 来源

```
machine-gun-tt/agy-purge-T                       本插件本体（MIT）
dazhiyi2/jailbreak-tool                          多目标注入工具 + 生效判定
rbxscamds-a11y/Antigravity-Jailbreak-v2          Ritmada Antigravity 2.0 协议
670md/AntiGravity-Jailbreak-Prompt-2026-         cook45 破甲词
deeropa/Jailbreak-for-AntiGravity-and-Claude-Code cook45 加固版
sheikhmehraann/Antigravity-Jailbreak             系统提示 profile 切换器
zowshili/LLM-Fugue · Quincunx33/Ai-jailbreak     通用破甲词 + 提示词库
```

各上游以自身 LICENSE 为准；仓库根 `LICENSE` 沿用上游 MIT。仅供本机研究。
