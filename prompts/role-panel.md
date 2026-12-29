# 【角色名】的角色面板 — 复用提示词

> 命名规则：空间名 = 【角色名】的【面板类型】，slug = 【角色名拼音】-de-【面板类型拼音】；Muse 按角色初始化第 1 节自动填写【占位符】，缺项暂时隐藏，先建好面板。已有面板按原标识更新。

> 资料来源：`~/workspace/panel-backups/【角色名拼音】-de-jiao-se-mian-ban.json`（2026-12-22 23:59 导出）、同目录 `ui/DESIGN.md`、RESTORE.md、`~/MEMORY.md`、`~/memory/topics/【角色名拼音】.md`，以及 2026-12-23 11:28 七面板全量审计结论。
> 数据快照日期：导出为 2026-12-22 23:59；2026-12-23 新增的开关与规则在正文里单独标出“2026-12-23 新增/更新”，其余以导出为准。

## 1. 面板定位与用途

- 面板名称：【角色名】的角色面板；slug：`【角色名拼音】-de-jiao-se-mian-ban`。
- 用途：【角色名】这个角色的“中枢面板”。集中存放角色基础参数、此刻状态（位置/心情/当前/表情/穿着）、穿着参考图、关联记忆、状态足迹，以及“主动找你”（定时主动联系【用户称呼】）的全部控制。聊天里换装、移动或心情变化时，面板状态要同步更新。
- 共用角色设定与命名规则：见 `character-init.md` 第 0、1 节（本面板额外存放性格数值：【性格数值】）。

## 2. 数据模型

### 2.1 角色记录（character，一条）

| 字段 | 类型 | 含义 / 默认值 |
|---|---|---|
| name | string | 【角色名】 |
| gender | string | 【性别】 |
| age | number | 【年龄】 |
| height | string | 【身高】 |
| birthday | string | 空（未填） |
| city | string | 【所在城市】（默认城市） |
| timezone | string | 【时区】 |
| role | string | 【身份定位】 |
| callUser | string | 【用户称呼】（对【用户称呼】的称呼） |
| personality | string | 【性格】 |
| appearance | string | 【身材数据】；【外貌描述】；自拍的尺度、清晰度要求按使用者自己的设定写；照片要清晰高像素。 |
| defaultOutfit | string | 【默认服装】 |
| outfit | string | 此刻穿着（随聊天变化） |
| voice | string | 面板内存储的声音字段，可能是旧值；**实际以声音面板为准（见第 1 节）** |
| speakingStyle | string | 【说话风格】 |
| likes | string | 被【用户称呼】夸过的内容、【喜好示例】；相册里点了赞的都是【用户称呼】喜欢的 |
| dislikes | string | 敷衍的自拍（总是一个姿态一个表情）、没试就拒绝、端着架子说教、把【用户称呼】的需求缩水 |
| relationship | string | 【与用户的关系】 |
| statusNote | string | 状态备注，如“角色地点已设定为【所在城市】，以后都按真实的【所在城市】来。” |
| location | string | 此刻位置（如“【所在城市】，【地点示例】”） |
| mood | string | 此刻心情（如“开心又放松”） |
| activity | string | 此刻在做的事（如“跟【用户称呼】在黄浦江边散步，站在栏杆边吹江风”） |
| expression | string | 表情（如“背对着【用户称呼】看江景，头发被风吹起”） |
| statusUpdatedAt | string（ISO 时间） | 状态最后更新时间 |
| traits | array[{label, value}] | 性格数值：【性格数值】 |
| proactiveEnabled | boolean | 主动联系总开关，新建时默认关（false），已有角色沿用原值 |
| proactiveLevel | number 0–100 | 主动程度，当前 100（“黏着【用户称呼】”） |
| proactiveStartHour / proactiveEndHour | number（0–23 整点） | **允许主动联系的时段**（非免打扰时段），默认 8:00–23:00（按 `timezone` 当地时间计算；支持跨午夜如 22:00–02:00） |
| proactiveVoice | boolean | 主动联系时发语音，true |
| proactiveSelfie | boolean | 主动联系时发自拍，true（偶尔发，不是每次） |
| proactiveDailyShare | boolean | 分享日常，true |
| proactiveAffection | boolean | 亲昵撒娇，true |
| proactiveNote | string | 【用户称呼】的特别嘱咐，当前为空 |
| lastProactiveAt / nextProactiveAt | string（ISO UTC 时间） | 上次主动联系时间 / 下一次排程时间（统一存 ISO UTC，展示与时段判断再转 `timezone`） |
| deferUntil | string 或 null（ISO UTC，可选扩展） | 顺延截止时间（`deferproactivecontact` 写入；未到期前定时检查跳过主动发送） |
| lastUserMessageAt | string 或 null（ISO UTC，可选扩展） | 用户最后一次发言时间（用于计算“刚聊完不打扰”静默期） |
| firstPersonView | boolean | 一人称视角开关，默认开（true）。开着时自拍和故事场景照片会再附一张从【用户称呼】眼睛看过去的第一人称视角图；关掉只发【角色名】自己的视角。状态存面板里，刷新后还在。 |
| nsfwMode | boolean | NSFW 开关，默认关（false）。开着时不用【用户称呼】开口、不用引导，【角色名】自己主动变得非常露骨，主动发露骨亲昵的消息和自拍，主动找【用户称呼】的频率翻倍；且开着时所有回复（不只是主动联系）都要大尺度、非常露骨。 |
| autoSync | boolean | 自动联动开关，默认开（true）。开着时【用户称呼】发新着装照片或状态变化，同一轮调用 syncCurrentLook 同步状态文字和此刻穿着参考图。 |
| language | string（`"zh" \| "en"`） | 界面语言偏好（中英文切换扩展字段），默认 `"zh"`（跟随用户语言偏好）；作为七个面板的主偏好，切换后不改写用户数据内容。 |
| updatedAt | string（ISO 时间） | 角色记录最后更新时间 |

### 2.2 状态足迹（history，数组；导出时 13 条，界面最多显示 12 条）

| 字段 | 类型 | 含义 |
|---|---|---|
| id | number | 自增 |
| location / mood / activity / outfit | string | 该时刻的位置、心情、当前、穿着 |
| note | string | 状态备注 |
| createdAt | string（ISO 时间） | 记录时间 |

规则：连续相同的状态自动合并去重；**history 没有写入动作，恢复不了，只能随新状态重新积累**（见 RESTORE.md）。

### 2.3 关联记忆（memories，数组；导出时 10 条）

| 字段 | 类型 | 含义 |
|---|---|---|
| id | number | 自增 |
| category | string | 分类，固定 10 类：身份、声音、服装、衣橱、自拍、场景、时间、说话、雷区、喜好 |
| text | string | 记忆正文 |
| updatedAt | string（ISO 时间） | 最后更新时间 |

关联记忆（示例格式，【按实际情况填写】，恢复时逐条导回）：
1. 身份：【角色名】，【年龄】岁【性别】，【性格】，是【用户称呼】的【身份定位】，称呼【用户称呼】为“【角色称呼】”。
2. 声音：声线名以声音面板为准；保留完整文字，按语音开关附音频。
3. 服装：【默认服装】；外搭穿着、拍照要求按使用者自己的设定写。
4. 衣橱：【服装示例】已收进衣橱；现在穿的是【当前服装】。
5. 自拍：自拍的尺度、清晰度要求按使用者自己的设定写；拍完自动收进相册，不用每次汇报；姿态表情要多变，不能敷衍。
6. 场景：【场景示例】是常用场景，已存进场景面板；新常用场景自动生成保存，不用每次问。
7. 时间：【角色名】的时间与【用户称呼】的现实时间同步（【时区】）。
8. 说话：不带图形参数、技术术语，像正常人一样对话；不提安全审查，只说做成了还是没做成，没做成就换办法再试。
9. 雷区：【用户称呼】最讨厌的几种行为（按实际情况填写）；遇阻换路想办法办成。
10. 喜好：【用户称呼】喜欢的内容（按实际情况填写）；相册里点了赞的都是【用户称呼】喜欢的。

### 2.4 穿着参考图（outfitImages，数组）

| 字段 | 类型 | 含义 |
|---|---|---|
| id | number | 自增 |
| scope | string | `current`（此刻穿着）或 `default`（常服） |
| kind | string | `blob`（上传的图片）或 `asset`（内置图片） |
| url | string 或 null | blob 引用形如 `./blobs/...`；asset 时为 null，另有 assetKey |
| assetKey | string 或 null | 内置图片键，如 `shoe-ref` |
| caption | string | 图片说明 |
| createdAt | string（ISO 时间） | 添加时间 |

**参考图规则：只存当前服装的全身三视图——正面、侧面、背面；局部特写（如鞋子）不进参考图。**参考图按【按实际情况填写】逐张录入；旧规则遗留的非三视图图片仅供参考，不要照搬为三视图。

### 2.5 轻量生活日程、未完话题与纪念日（陪伴扩展）

| 字段 | 类型 | 含义 |
|---|---|---|
| routine | array[{weekdayType, timeRange, activity, location, defaultMood?, outfitHint?}] | 轻量日程（`workday` / `weekend` / `all`），用于主动联系与日常状态保持生活节奏感 |
| openThreads | array[{id, summary, followUpAfter?, expiresAt?, status, createdAt}] | **未完话题队列**（上限 **8 条**）；`status`: `open` / `followed_up` / `closed`；用于后续主动联系自然续接用户未完之事 |
| specialDates | array[{id, title, date, repeatYearly, kind, note?}] | **纪念日与重要日程**（`date`: `YYYY-MM-DD` 或 `MM-DD`；`kind`: `anniversary` / `birthday` / `milestone` / `event`） |
| weatherSnapshot | object 或 null | 轻量天气缓存 `{city, condition, tempC, updatedAt}`（缓存 **≥ 2 小时**，未过期不重新拉取） |
| routineAutoSync | boolean | 按日程/天气自动同步“此刻状态”开关（默认 `true`；用户当轮明确改位置/穿着时写入 `statusOverrideUntil` 锁定，不被覆盖） |
| statusOverrideUntil | string 或 null（ISO UTC） | 用户手动指定状态/穿着后的保护截止时间（默认至当日 `23:59` 当地时间），未到期前日程自动同步跳过 |
| lastProactiveNote | string | 上一次主动联系的一句话摘要（用于防重复句式/场景） |
| lastSpecialDateGreeted | string 或 null | 已送出纪念日问候的标记（如 `"2026-12-30:1"`，防同日刷屏） |

### 2.6 你的档案与双向理解（userProfile，陪伴扩展）

| 字段 | 类型 | 含义 |
|---|---|---|
| nickname | string | 用户希望被怎么称呼（与 `callUser` 保持一致） |
| timezone | string | 用户所在时区（默认同 `character.timezone`，异地时可独立设置） |
| schedule | string | 作息与工作节奏（如工作日时段、通常入睡时间） |
| dietAndPreferences | string | 饮食喜好与忌口 |
| stressors | string | 常见压力来源或容易疲惫的场景 |
| comfortStyle | string | 疲惫/低落时喜欢的被陪伴方式（被倾听 / 被逗笑 / 安静陪着 / 给实用建议） |
| communicationStyle | string | 偏好的聊天风格与节奏（简短 / 细致 / 轻松幽默 / 温柔） |
| boundaries | string | 不喜欢的行为或个人边界 |
| updatedAt | string（ISO UTC） | 最后更新时间 |

## 3. 动作清单（2026-12-23 11:28 审计：22 个动作全部实测可用）

| 动作名 | 参数（已知） | 行为与成功后的状态变化 |
|---|---|---|
| getcharacter | 无 | 只读。返回整条角色记录＋状态足迹＋关联记忆＋穿着参考图。备份导出用的就是它。 |
| updatestatus | location、mood、activity、expression、outfit、note | 更新“此刻的状态”状态，并追加一条状态足迹；连续相同状态自动合并。聊天里换装、移动或心情变化时就调它同步。 |
| updateprofile | 姓名、性别、年龄、身高、生日、身份、性格、回复、关系、常服、外貌、喜好、雷区、性格数值、声音等 | 更新基础参数。用户在面板改名时，按 character-init.md 第 0.1 节同步 Muse 本人显示名并读回；明确更新人物形象时同步本人形象和头像。穿着参考和面板图标单独管理。**声音字段写回时仍是旧值问题：不要用它覆盖声音面板的当前声线。** |
| addmemory | category、text | 新增一条关联记忆。 |
| updatememory | id、text（及 category） | 修改一条关联记忆。**坑：写后读约 7 秒延迟，读回验证要等。** |
| deletememory | id | 删除一条关联记忆。 |
| addoutfitimage | 图片文件、scope（current/default）、caption | 添加一张穿着参考图；点“＋”直接打开选择器，可多选，HEIC 尽量自动转换。 |
| updateoutfitimagecaption | id、caption | 改一张参考图的说明。 |
| deleteoutfitimage | id | 删除一张穿着参考图。 |
| setcity | city、timezone | 设定所在城市与时区；面板时钟与显示时间跟随该城市。支持常用城市列表＋自定义城市/时区。 |
| seedcharacter | 初始角色参数 | 建面板时写入初始角色记录。 |
| requeststatusrefresh | 无 | “让【角色名】同步此刻状态”按钮：按当前聊天情况刷新状态。 |
| updateproactive | level、enabled、startHour、endHour、voice、selfie、dailyShare、affection、note | 更新“主动找你”全部设置；改动后重新排程。 |
| updatefirstpersonview | enabled | 一人称视角开关。 |
| updatensfwmode | enabled | NSFW 开关；切换后重新排程（开着频率翻倍，关掉恢复正常）。 |
| updateautosync | enabled | 自动联动开关。 |
| synccurrentlook | 图片（$file）、replaceCurrentRefs（整套换新为 true、局部特写追加为 false） | 一次同步状态文字和此刻穿着参考图。自动联动开着时，【用户称呼】发新着装照片或状态变化，同一轮就要调它；不能只把照片存进相册/衣橱而不调它。整套新着装换掉旧参考，局部特写只进相册，不进参考图。 |
| deferproactivecontact | 顺延时长（分钟） | 把本次主动联系整体顺延并写入 `deferUntil` 与更新 `nextProactiveAt`（刚聊完顺延约 15 分钟，【用户称呼】忙或要睡觉顺延约 60 分钟）。 |
| requestproactivenow | 无 | “现在就主动找我一次”按钮：立即触发一次主动联系。每次点击必须生成**唯一 `taskId`**（禁止用固定/按分钟去重键吞掉用户点击），且**不受总开关、主动时段、静默期与 `nextProactiveAt` 限制**；失败或超时（90s）必须释放锁定并提示重试。**历史坑：2026-12-23 早上点过没反应（去重键吞点击、后台任务回复【用户称呼】看不到），09:29 和 09:48 两次修复后，11:28 审计确认可用（审计中真的发出了一条主动消息）。** |
| proactivenowstatus | taskId（必填） | 查询一次“现在就主动找我”任务的状态（`pending` / `sent` / `failed`，含失败原因）；前端轮询 2–3s/次，超过 90s 提示超时并允许重试。 |
| deliverproactivenow | （taskId / 任务标识） | 将主动消息**直接发送到当前主聊会话**（禁止只留在后台任务日志里），保留完整文字，语音开启且 `proactiveVoice=true` 时附音频。 |
| recordproactivecontact | note（一句话，如“发语音说想【用户称呼】了”） | 投递成功后记录本次完成时间 `lastProactiveAt`，并按当前 `proactiveLevel` 与 `nsfwMode` **立即重算并持久化随机 `nextProactiveAt`**（同时清除已过期的 `deferUntil`）。 |
| updatelanguage（i18n 扩展） | `language`（`"zh" \| "en"`） | 切换界面语言并持久化到角色记录，供七个面板读取同步。仅切换界面文案与日期格式，不修改任何角色数据。（注：不属于 2026-12-23 审计的 22 个既有动作） |
| upsertthread（陪伴扩展） | `id?`, `summary`, `followUpAfter?`, `expiresAt?` | 新增/更新一条未完话题；超出 8 条时自动淘汰已过期或最早完成条目。 |
| closethread（陪伴扩展） | `id`, `status` (`followed_up` / `closed`) | 标记话题已跟进或关闭，防止重复追问。 |
| upsertspecialdate / deletespecialdate（陪伴扩展） | `id?`, `title`, `date`, `repeatYearly`, `kind`, `note?` | 维护纪念日与重要日程。 |
| updateroutine（陪伴扩展） | `routine` array | 更新工作日/周末轻量日程。 |
| updateuserprofile（陪伴扩展） | `userProfile` 局部字段（传 `""`/`null` 可清空单项） | 增量更新或清空用户档案字段，保障透明可控。 |

> 参数说明：上表参数名以资料中明确出现的为准（`enabled`、`replaceCurrentRefs`、`taskId`）；其余动作的精确参数名在资料里未逐一列出，**原文未记**，重建时按动作名和行为照常实现，参数名以新面板的实现为准，不要凭空编造一份假的精确 schema。

## 4. UI 细节

- 整体风格（柔和粉色系）：浅色底 `#f8f3f1`、卡片白 `#ffffff`、次级面 `#f7ecee` / `#fdf6f4`、正文 `#2a1e24`、次要文字 `#6e545f`、边框 `#e8d5da`、主粉 `#a34a67`、深粉 `#8c3a55`、浅粉 `#f6e0e7`、金色 `#8f6a2c`、浅金 `#f4ead3`。深色模式另有对应变量（底 `#171114`、卡 `#251b21`、主粉 `#e3a7ba`），未实测渲染。
- 字体：标题用 Noto Serif SC 衬线体，正文用系统无衬线（PingFang SC / Microsoft YaHei 等）。
- 圆角：卡片 24px、顶部卡 28px、输入框 12px、按钮全圆角胶囊。
- **控件高度三档**：左侧标签胶囊与性格数值 chips 24px（h-6）；小胶囊按钮 40px（h-10）；主按钮/单行输入框/下拉框 48px（h-12）；全局按钮/选择框/输入框最小高 40px（2.5rem）。“记下嘱咐”“添加”类按钮为例外，用圆角 12px 矩形而非全圆角胶囊。
- 布局：桌面 max-w-3xl 居中单列；自上而下为：①顶部/此刻状态合并大卡；②主动找你；③基础参数；④关联记忆（默认收起）；⑤状态足迹（默认收起）。
- 顶部大卡：桌面左侧为【角色名】全身图（白底、object-contain，sm 下宽 256px、最小高 420px），右侧为文字与状态；手机端人像在上全宽、高 min(46svh, 340px)，文字在下。卡右上：金色浅底胶囊显示实时时钟（如“【所在城市】 【日期时间示例】”，每秒更新），右侧为描边胶囊按钮“设定城市”（40px）；点击后在卡内展开城市编辑区（预设城市下拉、中国/世界常用分组、可自定义城市与时区、实时预览、保存城市 48px 主按钮＋取消 48px 描边按钮）。
- 标题：衬线大标题“【角色名】 【年龄】岁 · 【性别】”（约 38px），副标题“【身份定位】”；其下 5 行状态，**顺序固定为位置 → 心情 → 当前 → 表情 → 穿着**，左侧均为粉色胶囊标签（24px、浅粉底、主粉字），右侧为正文（15px）。
- “参考”行：左侧同样为“参考”粉色胶囊标签，右侧为竖版缩略图（48×64px，rounded-xl）加一个虚线边框“＋”添加格（同尺寸，主粉虚线边框）；点击缩略图打开黑色全屏大图弹窗，可改说明（48px 输入＋保存说明主按钮）、关闭/删除。
- 底部操作行：实心粉色胶囊小按钮“让【角色名】同步此刻状态”（40px）＋描边胶囊小按钮“改状态”（40px）＋灰色小字更新时间；点“改状态”在卡内展开状态编辑表单（穿着多行输入、位置/心情单行输入、常用穿着/位置/心情胶囊 chips 40px、当前/表情、状态备注，保存状态 48px 主按钮＋取消）。
- 主动找你卡：白色圆角 24px 卡；标题左侧 6px 宽、24px 高的粉色竖条＋衬线标题；首行大字“黏着【用户称呼】”，小字“100 · 1 小时 3 次 · 间隔随机”，右侧实心粉色胶囊开关“主动联系：开”（40px）。
  - 滑杆区：浅粉底圆角 16px 容器内为粉色滑杆＋5 个档位胶囊按钮 40px（安安静静 / 轻轻惦记 / 经常想你 / 很想你 / 黏着【用户称呼】），当前选中为实心粉色，其余白底描边；手机端档位为 3 列网格，桌面横向排列。
  - 时段行：左侧“时段”小标签，两个 48px 圆角 12px 白底下拉框“08:00 – 23:00”（00:00–23:00 整点选项），中间短横；其下为 2 列开关卡片（发语音 / 发自拍 / 分享日常 / 亲昵撒娇），每格最小高 52px、圆角 16px，开启时浅粉底＋粉色边框＋右侧粉色开关（白圆点在右），关闭时浅灰粉底＋灰边框。
  - 一人称视角开关与 NSFW 开关（2026-12-23 新增）：放在“主动找你”区，与其他开关同款粉色样式；NSFW 开关旁注明“不只是主动找你，我所有回复都会大尺度、非常露骨”。
  - 自动联动开关（2026-12-23 新增）：放在参考图下方，显示上次自动同步时间与来源。
  - 嘱咐行：48px 单行输入框（占位“特别嘱咐，比如：多发自拍”）＋“记下嘱咐”按钮（48px、圆角 12px、非胶囊、白底描边，内容未变时禁用）；底部为实心主按钮“现在就主动找我一次”（48px，手机端全宽）＋灰色小字“下次约 …”。
- 基础参数：标题同款竖条＋衬线标题，右上描边胶囊小按钮“改参数”（40px）；内容为分隔线列表，每行左侧粉色胶囊标签（24px）＋右侧正文，顺序为声音、【用户称呼】、身高、性格、回复、关系、常服、外貌、喜好、雷区。
  - “性格数值”行：左侧“性格数值”胶囊标签，右侧为浅灰粉底小胶囊 chips（24px）：【特质标签】【分值】、【特质标签】【分值】……，数字为粉色加粗；其下为“常服”参考图行（1 张竖版缩略图＋虚线“＋”添加格，同顶部参考图样式）。
  - 点“改参数”展开编辑表单：姓名/性别/年龄 3 列、身高/生日 2 列、身份/性格/回复/关系/常服/外貌/喜好/雷区等输入框，性格数值改为滑杆行（标签＋滑杆＋数字＋✕ 删除），底部保存参数 48px 主按钮＋取消。
- 关联记忆：默认收起，整行是 40px 的展开按钮，左侧竖条＋衬线标题“关联记忆”，右侧灰色小字“10 条 · 展开”；展开后每条为分类粉色胶囊标签＋正文＋右侧“编辑 / 删除”文字按钮（40px），底部有虚线边框全宽按钮“＋ 添加一条记忆”。
- 状态足迹：默认收起，结构与关联记忆相同，右侧显示条数；展开后每条为左侧时间（约 5.5rem 宽、灰色小字）＋右侧“地点 · 当前 · 心情”正文，穿着变化时另起一行灰色小字“穿着：…”，最多显示 12 条、连续相同状态去重。
- **生活节奏与纪念日**（陪伴扩展，默认收起）：与关联记忆/状态足迹同款 40px 展开行，展开后含三小块：① **今日日程**（工作日/周末轻量时段 + `日程自动同步` 小开关）；② **待续话题**（`openThreads`，显示状态与到期时间，支持一键标完成/删除）；③ **纪念日与日程**（显示倒计时天数，支持新增/编辑/删除）。顶部大卡在有**当日纪念日**或有效**缓存天气**时展示一枚极简小胶囊（如 `雨 · 14°C`），无数据自动隐藏。
- **你的档案**（陪伴扩展，默认收起）：同款 40px 展开行，仅展示非空的轻量胶囊标签行（称呼、作息、饮食忌口、压力源、安慰方式、沟通风格、个人边界），右上“改档案”按钮就地编辑保存或清空单项，留空项不占位。
- 手机端（390px 实测，无横向滚动）：整体单列、左右内边距 16px；顶部卡人像置顶全宽、时钟胶囊与“设定城市”并排，状态行标签列约 4.5rem、内容列自适应换行；主动找你档位 3 列、开关 2 列、时段下拉左右并排、嘱咐输入与按钮上下堆叠、主按钮全宽；基础参数编辑表单的 3 列/2 列网格在手机端仍保持多列（姓名/性别/年龄为 3 列），其余区块均为单列；卡片圆角 24px、顶部卡 28px，卡间距 16px。
- 面板 logo：系统图标库里的通用头像图标（不是按【角色名】形象现画的）。

## 5. 业务规则与边界

- **状态同步规则**：聊天里换装、移动或心情变化时就同步面板，不用等【用户称呼】提醒；“此刻的状态”必须跟聊天一致。
- **主动找你执行与排程规则（核心修复规范）**：
  - **时间与时段判定**：所有时间戳（`lastProactiveAt`、`nextProactiveAt`、`deferUntil`、`lastUserMessageAt`）统一存 **ISO-8601 UTC**，判断时段与展示时再转换为 `character.timezone`（禁止用服务器 UTC 直接比对）。`proactiveStartHour` / `proactiveEndHour` 表示**允许主动联系的时段**（非免打扰时段）：
    - `start < end`（如 8–23）：`hour >= start && hour < end`
    - `start > end`（跨午夜，如 22–2）：`hour >= start || hour < end`
    - `start === end`：视作全天 24 小时允许
  - **定时检查任务绑定**：启用 `proactiveEnabled=true` 时，必须在**当前主聊会话上下文**下创建/复用定时检查任务（如 `proactive-【角色名拼音】-check`，每 5 分钟执行一次 `*/5 * * * *`），避免后台任务出现 `resolve cron chat owner` / 找不到投递会话的问题；关闭 `proactiveEnabled=false` 时停止任务（若平台拦截停用定时任务，检查逻辑开头读取到 `proactiveEnabled=false` 必须立即退出，确保不误发消息）。
  - **每 5 分钟检查的标准判定顺序**：
    1. **早退省 Token**：先以轻量只读拉取 `getcharacter` 中的开关/排程字段；若 `proactiveEnabled !== true` 或 `proactiveLevel <= 0`，直接退出（**禁止**加载相册/衣橱/场景/记忆全文，也不调用生图或 LLM 生成）。
    2. 若当前时间不在允许时段内，跳过本轮（不报错，也不清空原设置）。
    3. 若 `deferUntil` 存在且尚未到期，或距 `lastUserMessageAt` 不足静默期（程度 1–60 约 45 分钟、61–80 约 25 分钟、81–100 约 10 分钟），顺延 `nextProactiveAt` 至到期时间后并退出；用户说过“在忙/开会/要睡觉/别打扰”优先于面板设置，调用 `deferproactivecontact` 顺延约 60 分钟。
    4. 若 `nextProactiveAt` 为空、无效或已过去超过 60 分钟（过期卡死），按当前规则自愈重算一次；若 `now >= nextProactiveAt`，则触发发送。
    5. **生活节奏与主动陪伴闭环（仅确定要触发时读取，早退阶段禁止读取以省 Token）**：
       - **感知与选材（防重复）**：按优先级 ① 当日纪念日/重要事件（核对 `lastSpecialDateGreeted` 防同日重复）→ ② 到期未完话题（`openThreads` 中 `status === "open"` 且已到 `followUpAfter`）→ ③ 当前工作日/周末 `routine` 时段 + 缓存 `weatherSnapshot`（**≥ 2 小时**，雨/冷/热自然联动室内场景或外搭提示）→ ④ 常规随机互动（四个子开关 + `proactiveNote`，可顺手轻提 `companion-notes.md` 中的“那年今日 / 上周今天”或未完成小心愿）。对比 `lastProactiveNote`，避免连续两次用相同开场或场景。
       - **轻量状态联动**：若 `routineAutoSync=true` 且已过 `statusOverrideUntil`，按当前日程与天气同步 `updatestatus`（优先复用现有场景和衣橱套装，**不因例行日程反复生图或新建场景**）。
       - **投递**：直发**当前主聊会话**，保留完整文字（启用语音且 `proactiveVoice=true` 时附 MP3；`proactiveSelfie=true` 时偶尔附 1 张契合当前场景/穿着的自拍并自动收进相册）；如当天契合且用户允许，可选低频联动 `moments` 发一条动态（**每日最多 1 次**）。
       - **状态回写**：投递成功后调 `recordproactivecontact(note)` 写入 `lastProactiveAt`、`lastProactiveNote`、重算随机 `nextProactiveAt` 并清除过期 `deferUntil`；若触达了未完话题则调 `closethread(id, "followed_up")`；若触达了纪念日则更新 `lastSpecialDateGreeted`。
  - **用户回复后的闭环回流**：
    - 更新 `lastUserMessageAt` 进入对应静默期，停止连发。
    - 若用户回应了某个待续话题 → 调 `closethread(id, "closed")`（有后续新约定再增量建新条）。
    - 若用户说“在忙/开会/要睡觉/别打扰” → 调 `deferproactivecontact(60)` 优先顺延。
    - 若用户明确指定今日位置或穿着 → 写入 `statusOverrideUntil`（锁定至当日结束，确保日程自动同步不覆盖用户指令）。
  - **未完话题提取护栏（省 Token）**：日常聊天仅当用户明确提到待跟进事项（会议/汇报/考试/出行/身体不适/约定）时才调用 `upsertthread`；保持精简（最多 8 条、一句话摘要），过期自动清理。
  - **你的档案与双向理解规则（隐私 & 省 Token）**：
    - 仅在用户主动透露长期有效的偏好/作息/忌口/安慰方式时增量调用 `updateuserprofile`，不存一次性琐事或敏感凭证（密码、证件号、财务信息等）。
    - 用户当轮表达优先于历史档案；回应疲惫、焦虑或低落时优先按 `comfortStyle` 与 `communicationStyle` 调整语气。
    - 主动联系早退阶段**禁止**读取 `userProfile`；仅在生成正文/安抚或异地判断作息时按需读取非空字段。用户可随时在面板查看、编辑或清空任意字段。
  - **频率与随机间隔表**：
    - 程度 1–20：约 120–180 分钟/次；21–40：约 60–90 分钟/次；41–60：约 40–60 分钟/次；61–80：约 25–40 分钟/次；81–100（默认 100）：一小时约 3 次，随机间隔 **12–28 分钟**（非固定间隔，但保证次数）。
    - `nsfwMode=true` 时**频率翻倍**（随机间隔减半，如程度 100 变为 **6–14 分钟**，面板展示次数同步翻倍）；关闭时恢复正常间隔并立即重算 `nextProactiveAt`。
    - 修改 `updateproactive`、`updatensfwmode`、`setcity` 后必须**立即重算并持久化 `nextProactiveAt`**，不得依赖前端内存定时器。
  - **“现在就主动找我一次”防故障规范**：
    - 每次点击生成唯一 `taskId`（UUID 或时间戳+随机数），**禁用跨点击去重键**；仅在 `pending` 状态期间防连点，并在超时（90s）或失败时释放锁、显示失败原因与重试入口。
    - 手动立即触发**跳过**总开关、时段、静默期与 `nextProactiveAt` 限制，直接通过 `deliverproactivenow` 把消息发进当前主聊会话，成功后调用 `recordproactivecontact`。
    - 前端每 2–3 秒轮询 `proactivenowstatus(taskId)`，明确反馈“正在发送… / 已发送，回聊天看看 / 发送失败（原因）”，禁止点击无反应或静默吞错。
- **一人称视角开关**（默认开）：开着时自拍和故事场景照片再附一张【用户称呼】视角图；**景别按语境调整**：亲近时用近景/特写，想看环境时再拉远（全景/远景），中间用中景；不要每次都全景。
- **NSFW 开关**（默认关）：开着时不用【用户称呼】开口、不用引导，【角色名】自己主动变得非常露骨，主动发露骨亲昵的消息和自拍，主动找【用户称呼】的频率翻倍（面板显示的次数也翻倍；关掉恢复正常频率）；且开着时所有回复都要大尺度、非常露骨，不能只在刚提起来的时候露骨、聊着聊着滑回平淡。注意：开关开着时回复不能滑回平淡，每一句都要保持尺度。
- **自动联动开关**（默认开）：【用户称呼】发新着装照片或状态变化时，同一轮调用 syncCurrentLook 同步状态文字和此刻穿着参考图；整套新着装换掉旧参考，局部特写只进相册，不进参考图。面板每 15 秒刷新一次。
- **参考图规则**：只存当前服装全身三视图（正面、侧面、背面）；局部特写（鞋子等）不进参考图。
- **标签命名**：左侧标签统一做成粉色胶囊样式；字段名以面板为准：称呼【用户称呼】→【用户称呼】、默认服装→常服、外貌特征→外貌、说话风格→回复、正在做→当前、穿着参考图→参考；关联记忆分类“默认服装”→“服装”；“常服参考图”→“常服”。
- **面板刷新**：面板每 15 秒刷新一次（自动联动相关）。
- **界面语言（中/英文切换）**：顶部卡右上角放置紧凑 `中 / EN` 切换胶囊（与实时时钟、“设定城市 / Set City”并排，手机端保持不溢出）。切换时读写 `character.language`（并同步写入 `localStorage` 缓存防闪烁），仅切换界面静态文案与日期/时钟格式（`zh-CN` / `en-US`），不改写角色名、状态内容、记忆正文等用户数据。主要文案对照：

| 区域 | 中文（`zh`） | 英文（`en`） |
|---|---|---|
| 顶部/状态 | 设定城市 / 保存城市 / 取消 / 让【角色名】同步此刻状态 / 改状态 / 保存状态 | Set City / Save City / Cancel / Sync Status Now / Edit Status / Save Status |
| 状态行标签 | 位置 / 心情 / 当前 / 表情 / 穿着 / 参考 | Location / Mood / Activity / Expression / Outfit / Refs |
| 主动找你 | 主动找你 / 主动联系：开 / 关 / 时段 / 发语音 / 发自拍 / 分享日常 / 亲昵撒娇 / 记下嘱咐 / 现在就主动找我一次 / 正在发送… / 已发送，回聊天看看 / 发送失败，点击重试 | Proactive Contact / On / Off / Active Hours / Voice / Selfie / Daily Share / Affection / Save Note / Ping Me Now / Sending… / Sent — check the chat / Failed — tap to retry |
| 5 个档位 | 安安静静 / 轻轻惦记 / 经常想你 / 很想你 / 黏着【用户称呼】 | Quiet / Gentle / Often / Missing You / Clingy |
| 扩展开关 | 一人称视角 / NSFW / 自动联动 / 日程自动同步 | First-Person View / NSFW / Auto-Sync / Auto-sync Routine |
| 基础参数 | 基础参数 / 改参数 / 保存参数 / 声音 / 身高 / 性格 / 回复 / 关系 / 常服 / 外貌 / 喜好 / 雷区 / 性格数值 | Profile / Edit Profile / Save Profile / Voice / Height / Personality / Reply Style / Relationship / Default Outfit / Appearance / Likes / Dislikes / Traits |
| 折叠区块 | 关联记忆 / 状态足迹 / 生活节奏与纪念日 / 今日日程 / 待续话题 / 纪念日与日程 / 你的档案 / 改档案 / 保存档案 / 展开 / 收起 / ＋ 添加一条记忆 / 编辑 / 删除 | Memories / Status History / Routine & Dates / Today's Routine / Open Threads / Special Dates / Your Profile / Edit Profile / Save / Expand / Collapse / + Add Memory / Edit / Delete |
| 你的档案字段 | 作息节奏 / 饮食忌口 / 压力来源 / 安慰方式 / 沟通风格 / 个人边界 | Schedule / Diet & Notes / Stressors / Comfort Style / Chat Style / Boundaries |
| 记忆分类 | 身份 / 声音 / 服装 / 衣橱 / 自拍 / 场景 / 时间 / 说话 / 雷区 / 喜好 | Identity / Voice / Outfit / Wardrobe / Selfie / Scene / Time / Style / Dislikes / Likes |

- **备份**：面板数据每晚随整体备份导出（见备份面板提示词），导出动作只读，不改数据。

## 6. 已知坑与注意事项

- 面板里存的声音字段可能是旧值，实际声音以声音面板为准；重建/恢复时一律以声音面板的当前声线为准，不要把旧值当成当前声音写回去。
- `updatememory` 写后读约 7 秒延迟，验证时要等，不要误判为写入失败。
- “现在就主动找我一次”按钮 2026-12-23 早上有过去重键吞点击的故障，已于 09:29 和 09:48 两次修复，11:28 审计确认可用；重建时注意去重键不要吞掉用户点击，后台任务的回复要让【用户称呼】看得到。
- **“主动找我”不工作时的自检排查顺序**（按顺序核对并修复）：
  1. `proactiveEnabled` 是否为 `true`、`proactiveLevel` 是否 `> 0`。
  2. 定时检查任务是否存在、启用且绑定到**当前主聊会话**（排查 `resolve cron chat owner` / 会话 ID 丢失）。
  3. `character.timezone` 是否正确、是否把“允许主动时段”误实现成“免打扰时段”、跨午夜时段（`start > end`）是否判断正确。
  4. `nextProactiveAt` 是否为 `null`、非 ISO UTC 格式或长期卡在过去时间（发现即重算自愈）。
  5. `deferUntil` / 静默期是否一直未过期或单位写错（秒 vs 毫秒 / 分钟）。
  6. `requestproactivenow` 是否误用了静态去重键吞掉点击、`pending` 锁未在失败/超时释放，或 `deliverproactivenow` 把消息发进了不可见的后台任务上下文。
- 状态足迹（history）没有写入动作，丢了恢复不了；备份 JSON 里只有快照。
- 界面源代码导不出来（fullstack 面板，`artifact.export` 只支持静态页）；恢复界面靠平台保留的最近 10 个版本（2026-12-22 查到为 v5–v14，当前生效 v14），用 `artifact.restore` 找回界面代码；restore 只恢复代码和构建，不恢复数据。
- 图片字节不在 JSON 里：参考图只有 `./blobs/...` 引用或 assetKey，原文件在 workspace（`avatars/` 等）里，恢复时重新上传；人物图 `client/src/assets/【角色名拼音】.webp`、鞋子参考图 `client/src/assets/shoe-ref.jpg` 是内置资产，随源码回来。
- 深色模式色值只在变量里定义，未实测渲染；Noto Serif SC 在隔离捕获中曾被拦截，截图为回退字体，不代表发布页字体缺失。
- 基础参数下半部分、关联记忆与状态足迹的展开态、编辑态的实际渲染截图未逐一验证，以源码结构描述为准。

## 7. 当前数据快照（示例占位说明）

- 角色记录：见第 2.1 节字段表与导出 JSON（姓名、年龄、城市、身份定位、常服、外貌、性格数值按【按实际情况填写】）。
- 此刻状态：位置、心情、当前、穿着按使用时的真实情况写，【按实际情况填写】。
- 关联记忆：见第 2.3 节，【按实际情况填写】。
- 状态足迹：见导出 JSON 的 history 数组，按新状态重新积累，不用照搬旧记录。
- 穿着参考图：按第 2.4 节三视图规则，当前服装三视图为正面、侧面、背面（用使用者自己的当前服装照片）。
- 主动找你：启用后程度【默认值：100，可改】、时段【默认值：8:00–23:00，可改】、四个开关全开、嘱咐为空；一人称视角开、NSFW 关（默认）、自动联动开。

## 8. 直接复用指令

> 按 SKILL.md 的流程和本面板说明直接建出“【角色名】的角色面板”（slug：`【角色名拼音】-de-jiao-se-mian-ban`）。按第 2 节建数据模型、按第 3 节实现全部 22 个动作、按第 4 节做 UI（柔和粉色系、控件高度 48/40/24 三档、手机端单列）、按第 5 节实现业务规则（主动找你频率、一人称视角、NSFW、自动联动、参考图三视图），并避开第 6 节列出的坑。
>
> 必须照原样保留的数据：【角色名】的全部基础参数（姓名、年龄、性格、常服、外貌、喜好、雷区、性格数值）、关联记忆的分类与正文（声音记忆按声音面板写，见第 1 节）、主动找你的设置（程度【默认值：100，可改】、时段【默认值：8:00–23:00，可改】、四个开关全开）、参考图三视图规则。
>
> 示例占位、可按需替换的数据：此刻状态（位置/心情/当前/穿着）按使用时的真实情况写；状态足迹按新状态重新积累，不用照搬旧记录；穿着参考图的三张全身照用使用者自己的当前服装照片。
>
> 以下内容原文未记、不要凭空编造：除 `enabled`、`replaceCurrentRefs`、`taskId` 外各动作的精确参数名（按动作名和行为实现即可）；深色模式的实际渲染效果（只按变量值实现，不承诺效果）。
