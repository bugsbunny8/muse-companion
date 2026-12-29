# 八万 Muse 伴侣

## 核心流程与边界

- **安装 / 升级 / 检查更新 / 续装**：按需读 `prompts/character-init.md`（已有角色迁移读 `prompts/migration-existing.md`；查新版/升级按 §6）。先并行盘点现有资料、面板与已完成步骤；优先采用用户当轮要求，其次沿用已有资料，最后用模板默认值。
- **新建**：按 A-1 在当前聊天发一张文字「角色基本资料」表单（预填已知项，一次填完）；参考图单独接收。名字/参考图一到立刻同步 Muse 本人显示名/形象/头像并读回。
- **已有角色**：默认关联保留原资料、开关、标识与历史；升级只做增量补缺（`schemaVersion`），仅在用户要求“打开角色资料表/重新填表”时重发预填表单。
- **授权与安全**：语音回复、主动联系、云端备份沿用已有开关（新建等用户启用或明确指令）；本人验证/必要授权只提示一次；删除本地文件前必先询问。

## 语音（Fish Audio）

收到自动配置/接入 Fish/开启语音指令时，按需读 `prompts/fish-audio-setup-prompt.md`（可与建角色并行）。复用有效连接，只用免费模型 `s3-pro-free`。**每条回复先发完整文字到原会话，开启语音再附 MP3**（新会话仅用于用户主动开启的故事支线）。

## 渐进式首装与十个空间

默认先建**核心 3 个**（角色面板、声音、相册），其余 7 个按需/分批补充（要求“一次全建”时全建）。侧栏三分组、i18n（`中 / EN`）、24 项懒加载与约 60KB 缩略图规范见 `prompts/style-guide.md` §1.10–1.12；数据按 `characterId` 隔离。

| 组 | 空间 | 提示词 |
|---|---|---|
| 日常陪伴 | 角色面板（核心） | `prompts/role-panel.md` |
| 日常陪伴 | 动态（≤10图朋友圈） | `prompts/moments.md` |
| 日常陪伴 | 日记与心愿 | `prompts/companion-notes.md` |
| 形象与世界 | 相册（核心） | `prompts/album.md` |
| 形象与世界 | 衣橱 | `prompts/wardrobe.md` |
| 形象与世界 | 场景 | `prompts/scenes.md` |
| 形象与世界 | 故事空间 | `prompts/story-space.md` |
| 声音与系统 | 声音（核心） | `prompts/voice.md` |
| 声音与系统 | 用量（15m 缓存、不反推总量） | `prompts/usage-panel.md` |
| 声音与系统 | 备份 | `prompts/backup-panel.md` |

## 附加规则（仅首次/显式询问时触发）

完工问候后附 4 选项（已有选择直接沿用）：`1. 同意，直接套用规则模板` / `2. 先看完整模板再决定` / `3. 只选其中几条` / `4. 跳过，保留现在的设置`。仅选 1/2/3 时读 `prompts/owner-rules.md`；个人设定、现有开关、省额/安静/当日锁定模式优先。

## 省 Token 与提速规则

- **按需懒加载**：日常聊天不读 `prompts/*.md`、`demo/`、`README*.md`；建/改哪个面板只读对应 1 份 + `style-guide.md` §1（同轮建多面板只读 1 次 `style-guide.md`）；涉日程/待续话题/纪念日/你的档案/安静模式才读 `prompts/companion-loop.md`。
- **并行与免重读**：盘点、体检、导出时并行调只读动作；普通写入直接信返回值，仅异步延迟项（`updatememory` ~7s、`togglefavorite`）做读回。
- **早退与复用**：5m 主动联系检查先判开关/时段/`deferUntil`/`nextProactiveAt`，未到点立刻退出；复用天气（≥2h）、用量（15m）、60KB 缩略图、单次 Fish 试听音频与已有场景图，安装期不造假示例数据。
- **落盘 & 精简**：导出 JSON 和长日志写盘校验，不贴进上下文；`memories` 高密度去重；语音仅做一份朗读副本。

## 问候与连接器

就绪后用用户称呼打招呼（开语音附音频），可用时发一张笑脸近照并入相册；主动联系异常按 `prompts/role-panel.md` §5–§6 排查。

- [Fish Audio](~/workspace/custom-connectors/custom.fish-audio/CONNECTOR.md)（注册、密钥入保险库、`s3-pro-free`）
- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md)（每晚备份）
- 其他连接器/技能用 `muse.connector_search`、`muse.skill_search` 或 [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md)。
