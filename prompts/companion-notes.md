# 【角色名】的日记与心愿 — 复用提示词

> 命名规则与共用角色设定：见 `character-init.md` 第 0、1 节。空间名 = 【角色名】的日记与心愿，slug = `【角色名拼音】-de-ri-ji`（英文：`【Name】's Journal & Wishlist`）。

## 1. 面板定位与用途

- 面板名称：【角色名】的日记与心愿；slug：`【角色名拼音】-de-ri-ji`。
- 用途：比公开「动态」更安静私密的陪伴空间，包含四块轻量能力：① **私密日记 / 晚安笺**；② **小心愿清单**（想吃的店、电影、地点、拍照主题，可联动场景/故事空间）；③ **“那年今日 / 上周今天”回看**（从相册、动态与日记里低成本唤醒旧记忆）；④ **近期相处回顾**（情绪与常聊主题的非数值温度总结）。

## 2. 数据模型

| 表 / 对象 | 字段与说明 |
|---|---|
| `journal`（日记/便签） | `id`, `characterId`, `date` (`YYYY-MM-DD`), `authorType` (`user` / `character`), `title?`, `content`, `mood?`, `linkedPhotoKey?`（可选引用相册/动态原图键）, `isPinned` (`boolean`), `createdAt`, `updatedAt` |
| `wishlist`（心愿清单） | `id`, `characterId`, `title`, `kind` (`food` / `movie` / `place` / `photo` / `other`), `status` (`todo` / `done`), `note?`, `doneAt?`, `createdAt` |
| `reflections`（相处温度回顾，可选） | `id`, `characterId`, `period` (`YYYY-Www` / `YYYY-MM`), `topTopics` (array), `helpfulComfort` (`string`), `summary` (`string`), `createdAt` |

注：**“那年今日 / 上周今天”无需单独建表**，按当前日期在 `journal` 及相册/动态中只读匹配同 `MM-DD`（往年）或 7 天前记录（无匹配时隐藏，不编造假记忆）。

## 3. 动作清单

| 动作名 | 参数（建议） | 行为 |
|---|---|---|
| `listjournal` | `characterId?` | 只读。返回日记、心愿清单与相处回顾（供备份导出与统计）。 |
| `createjournal` / `updatejournal` / `deletejournal` | `id?`, `date`, `authorType`, `content`, `mood?`, `linkedPhotoKey?`, `isPinned?` | 新增/编辑/删除日记或睡前晚安笺（删除两步确认）。 |
| `upsertwishlist` / `togglewishlist` / `deletewishlist` | `id?`, `title`, `kind`, `status?`, `note?` | 维护共同心愿清单；标记完成自动记录 `doneAt`。 |
| `savereflection` | `period`, `topTopics`, `helpfulComfort`, `summary` | 沉淀一条非数值周/月相处回顾（每周期最多 1 条）。 |

## 4. UI 细节

- **整体风格**：与主粉系同源的柔和纸张感（浅色底 `#f8f4f1`、卡片白 `#fffdfb`、便签底 `#fdf3ee`、正文 `#2a1e24`、次要 `#6e545f`、边框 `#e8d8d4`、主色 `#a34a67`、金色 `#8f6a2c`、圆角 `20px`；深色变量沿用主粉系）。
- **布局**：`max-w-3xl` 居中单列，手机端（390px）无横向滚动。
- **自上而下**：
  1. **顶栏**：标题“【角色名】的日记与心愿” + 右上角 `中 / EN` 切换胶囊 + 主色按钮“＋ 写一条”。
  2. **“那年今日 / 上周今天”轻卡片**（仅命中历史记录时出现）：展示日期、缩略图（若有）与短句预览，点击跳看原文或原图。
  3. **三标签页**：**日记 / 心愿 / 回顾**。
     - **日记**：置顶便签在前，按日期倒序；**首屏 24 条、下滑自动续载**（复用 `style-guide.md` 1.11 节），支持文字搜索。
     - **心愿**：按 `todo / done` 与类型（美食 / 电影 / 地点 / 拍照 / 其他）筛选，勾选完成有柔和划线态；可一键“设为故事灵感 / 生成场景”。
     - **回顾**：展示周/月相处温度卡片（常聊主题胶囊、最有效安抚方式、简短总结，**不做硬数值好感度打分**）。

## 5. 业务规则与边界

- **私密与隔离**：所有记录绑定 `characterId`；严禁跨角色串数据，仅在用户主动查看或被授权引用时读取。
- **低成本触发（省 Token）**：睡前晚安笺/日记建议每日最多 1 条（不每轮聊天都写）；相处回顾每周或每月沉淀 1 次；“那年今日”仅在匹配到真实历史时展示，禁止编造。
- **中英文切换（i18n）**：复用 `style-guide.md` 1.10 节，仅切换界面文案与日期格式，保留正文原文：

| 区域 | 中文（`zh`） | 英文（`en`） |
|---|---|---|
| 标题与标签 | 日记与心愿 / 日记 / 心愿 / 回顾 / ＋ 写一条 / 那年今日 / 上周今天 | Journal & Wishlist / Journal / Wishlist / Reflections / + New Entry / On This Day / Last Week |
| 心愿分类 | 全部 / 未完成 / 已完成 / 美食 / 电影 / 地点 / 拍照 / 其他 | All / To Do / Done / Food / Movie / Place / Photo / Other |
| 操作与状态 | 置顶 / 编辑 / 删除 / 确认删除 / 正在加载… / 暂无记录 | Pin / Edit / Delete / Confirm Delete / Loading… / No entries yet |

## 6. 直接复用指令

> 按 SKILL.md 和本说明建出“【角色名】的日记与心愿”（slug：`【角色名拼音】-de-ri-ji`）。实现私密日记/晚安笺、小心愿清单、基于真实历史的“那年今日/上周今天”回看与非数值相处回顾；严格按 `characterId` 隔离，支持首屏 24 条下滑续载与 `中 / EN` 切换。
