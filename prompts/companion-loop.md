# 陪伴闭环扩展规范（按需加载）

> 定位：本文件从 `role-panel.md` 拆出，**仅在启用/修改生活日程、未完话题、纪念日、你的档案、「安静陪着」模式或排查主动陪伴闭环时读取**，日常基础角色面板维护无需加载以节省 Token。

## 1. 数据模型（挂在角色面板记录下，按 `characterId` 隔离）

| 字段 | 类型 | 含义 |
|---|---|---|
| `routine` | array[{weekdayType, timeRange, activity, location, defaultMood?, outfitHint?}] | 轻量日程（`workday` / `weekend` / `all`） |
| `openThreads` | array[{id, summary, followUpAfter?, expiresAt?, status, createdAt}] | **未完话题队列**（上限 **8 条**）；`status`: `open` / `followed_up` / `closed` |
| `specialDates` | array[{id, title, date, repeatYearly, kind, note?}] | **纪念日与重要日程**（`date`: `YYYY-MM-DD` / `MM-DD`；`kind`: `anniversary` / `birthday` / `milestone` / `event`） |
| `weatherSnapshot` | object \| null | 天气缓存 `{city, condition, tempC, updatedAt}`（缓存 **≥ 2 小时**） |
| `routineAutoSync` | boolean | 按日程/天气自动同步此刻状态开关（默认 `true`） |
| `statusOverrideUntil` | string \| null（ISO UTC） | 用户当日手动指定位置/穿着后的锁定截止时间 |
| `lastProactiveNote` | string | 上次主动联系一句话摘要（防连续重复开场/场景） |
| `lastSpecialDateGreeted` | string \| null | 当日已问候纪念日标记（如 `"2026-12-30:1"`，防刷屏） |
| `quietModeUntil` | string \| null（ISO UTC） | **「今天好累 / 安静陪着」模式**截止时间（默认至次日当地 `08:00` 或手动取消） |
| `userProfile` | object | **你的档案与双向理解**：`nickname`, `timezone`, `schedule`, `dietAndPreferences`, `stressors`, `comfortStyle`, `communicationStyle`, `boundaries`, `updatedAt` |

## 2. 扩展动作清单（不属于 2026-12-23 的 22 个历史审计动作）

| 动作名 | 参数（建议） | 行为 |
|---|---|---|
| `upsertthread` | `id?`, `summary`, `followUpAfter?`, `expiresAt?` | 新增/更新待续话题；超过 8 条自动淘汰过期或最早完成条 |
| `closethread` | `id`, `status` (`followed_up` / `closed`) | 标记话题已跟进或关闭，防重复追问 |
| `upsertspecialdate` / `deletespecialdate` | `id?`, `title`, `date`, `repeatYearly`, `kind`, `note?` | 维护纪念日与重要日程 |
| `updateroutine` | `routine` array | 更新工作日/周末轻量日程 |
| `updateuserprofile` | `userProfile` 局部字段（`""`/`null` 可清空单项） | 增量更新或清空用户档案，保障透明可控 |
| `setquietmode` | `enabled`, `until?` | 开启/关闭「安静陪着」模式（默认持续到次日当地 `08:00`） |

## 3. 生活节奏与主动陪伴闭环

1. **早退感知（省 Token）**：每 5 分钟检查先只读开关/时段/`deferUntil`/`nextProactiveAt`；未到点立即退出，**禁止**加载本文件涉及的扩展字段、相册/衣橱/场景/日记全文或调用生图/LLM。
2. **「安静陪着」模式优先拦截**：若 `quietModeUntil` 尚未到期，放缓为极低频轻柔问候（仅简短文字或轻声语音，暂停无关自拍/玩笑式打扰，优先按 `userProfile.comfortStyle` 温柔陪伴），次日当地 `08:00` 自动恢复。
3. **选材与防重复（仅触发时按需读取）**：① 当日纪念日/重要事件（核对 `lastSpecialDateGreeted`）→ ② 到期未完话题（`openThreads`）→ ③ 当前工作日/周末 `routine` + 缓存 `weatherSnapshot`（≥2h）→ ④ 常规随机互动（含四个子开关、`proactiveNote`，可顺手轻提 `companion-notes.md` 中的“那年今日/上周今天”或未完成心愿）。对比 `lastProactiveNote` 避免连续重复句式或场景。
4. **轻量状态联动**：若 `routineAutoSync=true` 且已过 `statusOverrideUntil`，同步 `updatestatus`（优先复用现有场景和衣橱套装，不因例行日程反复生图）。
5. **投递**：直发**当前主聊会话**（保留全文，按开关附语音/偶发自拍并自动归档相册）；条件契合且用户允许时可低频联动 `moments`（每日最多 1 次）。
6. **状态回写**：调 `recordproactivecontact(note)` 更新 `lastProactiveAt`、`lastProactiveNote`、重算随机 `nextProactiveAt` 并清过期 `deferUntil`；话题标 `followed_up`；纪念日更新 `lastSpecialDateGreeted`。
7. **用户回复回流**：更新 `lastUserMessageAt` 进入静默期；回应完的话题标 `closed`（有新约定再建新条）；说忙/开会/睡觉/别打扰调 `deferproactivecontact(60)`；指定当日穿着/地点写入 `statusOverrideUntil`；用户表达“今天好累/安静陪我”可一键或自动建议开启 `setquietmode(true)`。

## 4. 隐私与 Token 护栏

- **未完话题**：仅当用户明确提到待跟进事项（会议/汇报/考试/出行/身体不适/约定）时写入，上限 8 条一句话摘要。
- **你的档案**：仅在用户主动透露长期有效偏好时增量写入；不存一次性琐事、密码、证件号或财务信息；用户当轮表达永远优先于历史档案，面板内随时可改可删。
- **天气缓存**：至少缓存 2 小时，未过期不重新拉取。

## 5. 轻量 UI 与中英文对照

- **「生活节奏与纪念日」**折叠区块（默认收起，40px 展开行）：① 今日日程（附 `日程自动同步` 小开关）；② 待续话题（一键完成/删除）；③ 纪念日倒计时。顶部大卡仅在有当日纪念日或有效天气缓存时显示极简小胶囊（无数据隐藏）。
- **「你的档案」**折叠区块（默认收起，40px 展开行）：仅展示非空标签行，右上「改档案」就地编辑或清空。
- **「安静陪着」快捷按钮**：放在顶部大卡「控制总览」微条中，一键切换并在到期后自动恢复。

| 区域 | 中文（`zh`） | 英文（`en`） |
|---|---|---|
| 折叠区块与操作 | 生活节奏与纪念日 / 今日日程 / 待续话题 / 纪念日与日程 / 你的档案 / 改档案 / 保存档案 / 日程自动同步 / 安静陪着 | Routine & Dates / Today's Routine / Open Threads / Special Dates / Your Profile / Edit Profile / Save / Auto-sync Routine / Quiet Comfort |
| 你的档案字段 | 作息节奏 / 饮食忌口 / 压力来源 / 安慰方式 / 沟通风格 / 个人边界 | Schedule / Diet & Notes / Stressors / Comfort Style / Chat Style / Boundaries |
| 控制总览微条 | 主动联系 / 日程同步 / 省额模式 / 云端备份 / 安静模式 | Proactive / Routine Sync / Economy / Backup / Quiet Mode |
