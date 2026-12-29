# 【角色名】的用量 — 复用提示词

> 命名规则与共用角色设定：见 `character-init.md` 第 0、1 节。空间名 = 【角色名】的用量，slug = `【角色名拼音】-de-yong-liang`（英文：`【Name】's Usage`）。

## 1. 面板定位与用途

- 面板名称：【角色名】的用量；slug：`【角色名拼音】-de-yong-liang`。
- 用途：基于 **【日期、用量类别、消耗、当日产出】** 数据表统计 Muse 消耗。顶部展示**本周剩余量、最近更新时间与续航判断**（能否撑到本周重置日），中间按天画**堆叠柱状图**，下方展示所选日期的**类别占比与当日产出记录**。严格**区分缺失值与零**，**禁止从已用量推算总额度**；支持进入/刷新时 **15 分钟缓存自动刷新**及右上角**手动强制刷新**。

## 2. 数据模型

### 2.1 用量明细表（usageRecords 数组；核心四列 + 元数据）

| 字段 | 类型 | 含义 |
|---|---|---|
| id | number | 自增 |
| date | string | **日期**（`YYYY-MM-DD`，按 `character.timezone`） |
| category | string | **用量类别**（如：对话/推理、生图/自拍、视频、语音 TTS、主动联系、其他；支持自定义扩展） |
| usage | `number \| null` | **消耗**；**`null` 表示缺失/未采集，`0` 表示确认零消耗，两者必须严格区分** |
| output | `string \| number \| null` | **当日产出**（如“18 轮对话 / 3 张自拍 / 2 段语音”）；`null` 表示未记录，`""`/`0` 表示确认无产出 |
| origin | string（可选） | 来源归因：`"user"`（用户主动发起）/ `"proactive"`（主动联系自动消耗）/ `"story"`（故事支线）/ `"unknown"` |
| isPartialDay | boolean（可选） | 当日是否为未结算完的部分数据（如截止 18:00），计算日均时可提示或排除 |
| unit | string | 消耗单位（如 `tokens`、`credits`、`%`、`次`），保持同一口径聚合 |
| source | string | 数据来源（`"auto"` / `"api"` / `"manual"`） |
| updatedAt | string（ISO UTC） | 最后更新时间 |

### 2.2 本周额度与刷新状态（quotaState，单条记录）

| 字段 | 类型 | 含义 |
|---|---|---|
| remaining | `number \| null` | **本周剩余量**；`null` 表示暂无数据（禁止显示为 `0`） |
| total | `number \| null` | **官方返回的总额度**（可选）；**平台未提供时必须保持 `null`，严禁通过 `remaining + 已用量` 等任何公式反推** |
| unit | string | 额度单位（必须与 `usage` 或独立标注一致，口径不同时禁止直接相加减） |
| resetAt | `string \| null`（ISO UTC） | 本周重置时间（按 `character.timezone` 展示） |
| lastRefreshedAt | `string \| null`（ISO UTC） | 最近一次**成功刷新**时间（用于 15 分钟自动刷新缓存判定） |
| refreshStatus | string | `"idle"` / `"refreshing"` / `"error"` |
| lastError | string | 最近一次刷新失败原因（失败时保留旧缓存数据） |
| prevRemaining | `number \| null` | 上一次成功刷新时的剩余量（仅用于计算两次刷新间的**实际扣减差值**做漏记自检，**严禁反推总额度**） |
| alertThresholds | array[number]（可选） | 剩余量告警阈值（默认如 `[30, 15, 5]`%，配合绝对值单位时支持自定义数值） |
| economyModeEnabled | boolean（可选） | 可选“省额模式”开关（默认 `false`）：低于阈值时仅提醒，经用户确认后放缓主动联系频率并暂停非必要重绘，重置日后恢复 |
| weeklySummaries | array（可选） | 重置日自动沉淀的周报摘要 `{weekKey, totalRecorded, topCategory, topOutputDay, missingDays, economyTriggered}` |

## 3. 动作清单

| 动作名 | 参数（建议） | 行为与状态变化 |
|---|---|---|
| getusagestate | 无 | 只读。返回 `quotaState` 与完整 `usageRecords`（供页面渲染、续航判断及备份导出使用）。 |
| refreshusage | `force` (`boolean`, 默认 `false`) | **核心刷新动作**：当 `force=false` 且 `lastRefreshedAt` 距今 **< 15 分钟（900 秒）** 时直接返回缓存结果并标记 `skippedCache: true`（不拉取新数据、不浪费 token）；当 `force=true`（右上角手动刷新）或缓存已过期/为空时，重新拉取/聚合真实用量与剩余额度并更新 `lastRefreshedAt`。失败时不覆盖旧值、不将缺失填成 `0`。 |
| upsertusagerecord | `date`, `category`, `usage` (`number \| null`), `output` | 新增或更新某日某类别的消耗与当日产出记录（保留 `null` 与 `0` 语义差异）。 |
| deleteusagerecord | `id` | 删除一条用量记录（两步确认）。 |
| updatequota | `remaining?`, `total?`, `unit?`, `resetAt?` | 手动录入/更新官方公布的本周剩余量与重置时间（未提供 `total` 时保持 `null`）。 |

## 4. UI 细节

- **整体风格**：与主粉/梅子系协调（浅色底 `#f6f1f4`、卡片白 `#ffffff`、次面 `#f4e8ee`、正文 `#2a1e24`、次要 `#6e545f`、边框 `#e6d5dd`、主色 `#a34a67`；状态色：充足绿 `#22704e`、偏紧琥珀 `#a8641c`、告警红 `#b92f45`、缺失灰 `#b5aeb3`）。深色模式沿用主粉/梅子系暗色变量（底 `#171114`、面 `#251b21`、字 `#f8eef2`、主色 `#e3a7ba`）。图表多类别使用低饱和区分色（如玫红、雾紫、暖金、青灰、陶土、蓝灰），确保相邻柱段易分辨。
- **布局**：桌面 `max-w-5xl` 居中，左右内边距 `16–24px`；手机端（390px）单列无横向溢出（图表区域支持水平滚动查看多天）。
- **自上而下结构**：
  1. **顶部栏**（`sticky top-0`，毛玻璃、底边细线）：
     - 左侧：标题“【角色名】的用量”（20–24px 衬线粗体）+ 副标题“最近更新：【时间】（【缓存/已刷新状态】）”。
     - 右侧：`中 / EN` 切换胶囊 + **手动刷新按钮**（描边/主色胶囊，带旋转刷新图标；点击传 `force: true` 强制刷新，刷新中禁用并显示“刷新中…”）。
  2. **本周剩余量与续航判断卡**（顶部大白卡）：
     - 左/上：**本周剩余量**大数字（`remaining === null` 时显示“—（数据缺失）”，不得显示为 `0`）+ 重置时间倒计时（如“距本周重置还有 3 天 6 小时”）。若官方返回了 `total` 则并列展示；未返回时不展示或仅注明“总额度未提供（不从已用量反推）”。
     - 右/下：**续航判断状态条**（绿 / 琥珀 / 红 / 灰）：明确结论（如“预计可撑到重置日”“预计偏紧”“预计提前耗尽”“数据不足，无法判断”），附依据简述（近 N 个有效日均消耗、距重置天数、预计总需消耗）、**数据完整度徽章**（如“本周 5/7 天完整，2 天含缺失”）与**偏差自检**（若口径一致且两次刷新间“实际扣减 > 已记录合计”，提示可能存在隐藏/漏记消耗）。偏紧或不足时给出**节流建议**（只提示不擅自改开关）及可选的“省额模式”开关与阈值设置（默认 30% / 15% / 5%）。
     - 轻量报错条：刷新失败时显示原因与“保留上次缓存数据”提示。
  3. **中间：按天堆叠柱状图卡片**：
     - 顶部提供时间范围切换胶囊（**近 7 天 / 本周（默认） / 近 14 天 / 近 30 天**）、**上周日均参考线开关**、**导出 CSV** 按钮与类别图例。
     - **上周日均参考线**：取上一自然周（按 `character.timezone`）内有效日（至少含 1 个非 `null` 消耗；确认 `0` 计入，全 `null` 跳过）计算均值，在图表上画一条浅色水平虚线标注“上周日均：{val}”；若上周无有效数据则隐藏该线（禁止画成 `0` 误导）。口径一致时同步在标题旁显示较上周日均的涨跌百分比。
     - 纵轴为已记录消耗，横轴为日期；每个日期按 `category` 分色堆叠。
     - **缺失值 vs 零视觉区分（强制）**：
       - **确认零消耗（`0`）**：在基线处绘制细小实心零线标记（Tooltip：`0 · 已确认零消耗`）。
       - **缺失值（`null`）**：绘制灰色斜纹/虚线占位柱或 `?` 标记（Tooltip：`缺失 · 未采集`）。
       - **部分类别缺失**：正常堆叠已知类别，柱顶加小圆点/星号角标（Tooltip 列出缺失类别）。
     - **点击交互**：点击任意柱子高亮选中该日期（默认选中最新有效日或今天），同步更新下方详情区。
  4. **下方：所选日期的类别占比与产出记录**（桌面左右两栏，手机上下堆叠）：
     - **左侧 — 类别占比**：展示选中日期各 `category` 的消耗值与占当日已记录总量的百分比（水平占比条或环形图 + 明细列表）；确认 `0` 的类别显示 `0（0%）`，缺失的类别单独列出并显示 `—（缺失）`，顶部注明“仅基于已记录类别计算占比”。
     - **右侧 — 当日产出记录**：按类别列出 `output`（`null` 显示“未记录”，`""`/`0` 显示“无产出”），同步展示**单位产出消耗**（如每张自拍/每轮对话均耗）、**来源归因标签**（主动发起 / 主动联系 / 故事支线）与异常尖峰标记（明显高于近 7 日均值的日期）；右上提供“＋ 录入/编辑”入口，打开表单支持增改某日记录（消耗留空即存为 `null` 缺失，填 `0` 即存为零消耗，两者有清晰开关/提示）。下方可折叠展示**重置日周报归档**（`weeklySummaries`）。
- **空态 / 加载 / 失败**：无数据时居中提示“暂无用量记录”+“手动刷新 / 录入一条”；加载中显示“正在加载用量…”。

## 5. 业务规则与边界

- **禁止反推总额度（铁律）**：总额度 `total` 仅采信官方接口/账单直接返回的数值或用户手填官方值；**严禁**用 `remaining + 历史已用量`、`剩余百分比反推总量` 或其他估算公式补全 `total`。
- **严格区分缺失值与零（铁律）**：
  - 数据层使用 `null`（缺失/未采集）vs `0`（确认无消耗），严禁 `usage ?? 0` 或 `Number(null)` 把缺失静默吞成零。
  - 图表、占比、表格汇总与日均计算均跳过 `null`，仅把确认的 `0` 计入有效天数；若某日全部类别为 `null`，该日不参与日均计算。
- **自动刷新与 15 分钟缓存节流**：
  - 进入空间或浏览器刷新页面时，自动调用 `refreshusage({ force: false })`：若 `now - lastRefreshedAt < 15 分钟`，**跳过请求、直接展示缓存**并在更新时间旁标注“15 分钟内已更新”。
  - 若 `lastRefreshedAt` 为空或 `>= 15 分钟`，自动执行刷新。
  - 点击页面右上角**手动刷新按钮**时，调用 `refreshusage({ force: true })`，**忽略 15 分钟缓存强制刷新**。
- **续航判断算法（基于历史有效使用状态）**：
  - 从历史记录中筛选**完整且至少有一个非 `null` 数值**的日期，取最近 7 个有效日（若不足 7 天则取全部有效日，排除未过完的今天以免低估日均；若仅今天有值可单独注明“仅含今日部分数据”）。
  - 口径一致前提下计算 `avgDailyBurn = sum(validDailyTotals) / validDayCount`、`projectedNeed = avgDailyBurn * daysUntilReset`。
  - 若 `remaining === null`、`resetAt === null`、`validDayCount === 0` 或 `usage` 与 `remaining` 单位口径不一致 → 输出 **“数据不足，无法判断”**。
  - 若 `avgDailyBurn === 0`（已确认历史零消耗）→ 输出 **“当前已确认零消耗，按现状可撑到重置日”**。
  - 若 `remaining >= projectedNeed * 1.15` → **充足（绿）**；`projectedNeed <= remaining < projectedNeed * 1.15` → **偏紧（琥珀）**；`remaining < projectedNeed` → **不足（红，提示预计可撑 `remaining / avgDailyBurn` 天）**。
  - **CSV 导出（纯前端、零 token 消耗）**：点击“导出 CSV”直接在浏览器生成并下载 `【角色名拼音】-usage-YYYY-MM-DD.csv`（UTF-8 BOM，兼容 Excel 打开中文），列顺序为 `日期,用量类别,消耗,当日产出,单位,来源`。严格保留语义差异：**`null`（缺失值）导出为空单元格 `""`，`0`（确认零消耗）导出为 `0`**；包含逗号/引号/换行的文本按 RFC 4180 转义。
  - **阈值告警、省额模式与误差自检**：
    - 剩余量触达 `alertThresholds` 时发出轻量提示；开启 `economyModeEnabled` 须经用户确认，重置日到达后自动沉淀一条 `weeklySummaries` 并恢复正常策略。
    - 两次刷新间隔内若 `prevRemaining - remaining` 明显大于同期已记录 `usage` 合计（口径一致前提下），仅提示“检测到未统计消耗差值”，**严禁反推 `total`**。
    - 单位产出消耗仅在产出含可解析数量时计算，无法解析时显示“—”。
- **中英文切换（i18n）**：右上角提供紧凑 `中 / EN` 切换胶囊（与手动刷新按钮并排），同步角色面板 `language`（及 `localStorage` 缓存）。主要文案对照：

| 区域 | 中文（`zh`） | 英文（`en`） |
|---|---|---|
| 顶栏与刷新 | 【角色名】的用量 / 最近更新 / 15 分钟内已更新 / 刷新 / 刷新中… / 强制刷新失败，已保留上次数据 | 【Name】's Usage / Last updated / Cached (<15m) / Refresh / Refreshing… / Refresh failed — showing cached data |
| 顶部额度 | 本周剩余量 / 距本周重置 / 总额度未提供（不从已用量反推） / 数据缺失 | Weekly Remaining / Resets in / Total quota unavailable (not inferred) / Missing |
| 续航判断 | 预计可撑到重置日 / 预计偏紧 / 预计提前耗尽 / 数据不足，无法判断 / 按历史日均估算 | On track until reset / Tight before reset / Likely to run out early / Insufficient data / Based on historical daily avg |
| 图表与切换 | 本周 / 近 7 天 / 近 14 天 / 近 30 天 / 上周日均 / 上周无有效数据 / 较上周日均 / 导出 CSV / 已确认零消耗 / 数据缺失（未采集） / 缺失 X 项 | This Week / 7D / 14D / 30D / Last week avg / No valid data last week / vs last week avg / Export CSV / Confirmed zero / Missing (not collected) / X missing |
| 下方详情 | 类别占比 / 仅按已记录类别计算 / 当日产出记录 / 未记录 / 无产出 / ＋ 录入/编辑 / 确认删除 | Category Share / Recorded categories only / Daily Outputs / Not recorded / No output / + Add / Edit / Confirm Delete |

## 6. 已知坑与注意事项

- 严禁在前端或后端汇总时把 `null` 转成 `0`；导入/录入表单须提供“数据缺失（留空）”与“确认零消耗（填 0）”的明确区分。
- 当 `remaining` 单位与 `usage` 单位不同（如剩余是 `%`，消耗是 `tokens`）时，禁止强行做减法或除法判断续航，应直接提示口径不一致。
- 15 分钟自动刷新判断须基于**服务端/持久化的 `lastRefreshedAt`**（而非仅组件内存状态），否则刷新浏览器页面会穿透缓存反复拉取、浪费 token。
- 导出备份时通过 `getusagestate` 只读落盘，不把完整历史表打印进对话上下文。
