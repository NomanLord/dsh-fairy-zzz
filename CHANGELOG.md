# 更新说明 · v1.2.7

- 基线：v1.2.6 · 日期：2026-12-28
- 改动文件：`client.js`、`package.json`、`CHANGELOG.md`
- 触发：主人截图反馈「宽度还是太短了一行只显示六个字」

## 修复：摘要气泡实际只显示 6~7 个字/行

| # | 内容 | 落地 |
|---|---|---|
| 1 | 根因 | v1.2.6 只放开了 `max-width`，但 `.fz3-say` 用 `left` 钉在视口右侧、再 `translateX(-100%)` 向左展开。`position:fixed` 的自动宽度（shrink-to-fit）按「left 到视口右缘」的可用宽度计算，而 `left` 已到眼徽左缘附近，只剩约 144px，扣掉 padding 与边框后一行只能放 6~7 个汉字，根本轮不到 `max-width` 生效 |
| 2 | 修法 | `.fz3-say` 增加 `width:max-content`：先按整段文字的自然宽度测量，再由 `max-width:calc(18em + 37px)` 收口到 262px（border-box，内容盒 226px = 18 个 12.5px 汉字），短摘要仍按内容收缩 |
| 3 | 实测 | 2307px 宽视口、气泡锚点 `left:2163px`：旧 `width:auto` 下盒宽 128px、首行 7 字、12 行；加 `width:max-content` 后盒宽 262px、正文行 18 字，同一段文字降到 5 行 |

## 验证

- `node --check client.js`：通过
- 无头 Chromium 在右侧固定锚点下复测：盒宽由 128px 恢复到 262px；纯中文 100 字 6 行、18 字/行，第 19 字换行，高 140.5px
- 生效方式：整页刷新（Ctrl+R）

---

# 更新说明 · v1.2.6

- 基线：v1.2.5 · 日期：2026-12-28
- 改动文件：`client.js`、`index.js`、`cordis.patch.yml`、`presets/fairy-mode.patch.yml`、`package.json`、`README.md`、`CHANGELOG.md`
- 触发：主人「语音语速设置为 1.0，并将新的预设一起保存到 git 然后同步一版插件市场」；本版同时收拢 2026-12-07 起本地未发布的层级/自启改动，以及回复摘要气泡的 18 字宽度设定

## 一、语音语速 1.0 与引擎预热

| # | 内容 | 落地 |
|---|---|---|
| 1 | 语速锁定默认 1.0 | `index.js` 的 `TTS_SPEED_DEFAULT` 与 `tools/fairy-say.ps1` 的 `-Speed` 默认值均为 `1.0`（1.2.4 起）；运行插件目录写入 `voice-speed.txt` = `1.0` 显式覆盖，`/fairy-zzz/health` 的 `speed` 为 `1` |
| 2 | 引擎开机自启 | `apply()` 末尾调 `scheduleEngineAutostart()`，启动约 4 秒后复用 `ensureEngine()` 预热本地 GPT-SoVITS；已在 9800 端口运行时直接复用。引擎目录无效时只写 `cache/voice-start.log`，不影响皮肤与开屏 |
| 3 | 自启开关 | 插件目录 `voice-autostart.txt` 写 `0` / `off` / `false` 或设 `FAIRY_VOICE_AUTOSTART=0` 可关；`/fairy-zzz/health` 返回 `engineAutostart` |

## 二、新的 Fairy 预设

| # | 内容 | 落地 |
|---|---|---|
| 1 | 计划模式规则收进人设 | `cordis.patch.yml` 与 `presets/fairy-mode.patch.yml` 的 Fairy 人设加入中文计划模式规则：只读勘察、不执行未批准计划、规划阶段不用 `todo_write`、经 `exit_plan_mode` 提交完整计划 |
| 2 | 精简 plan-mode 段 | 宿主 `dsh-plan-mode` 的英文长段改为一句中文指针，详细规则由人设承载，避免两处重复 |
| 3 | 移除已下线的 workflow 行 | 当前 DSH 0.4 已没有 `@deepseek-ai/dsh-workflow-ptc` / `@deepseek-ai/dsh-tool-workflow`，整组加载会让「Fairy 模式」显示加载失败。两份预设同步删除 `workflowEngine` 隔离与 `workflow-ptc` / `tool-workflow` 两行 |
| 4 | 保留 DSH 0.3 自动探测 | v1.2.5 的 `tool-cordis` / `tool-office` / `tool-document` 自动探测原样保留，旧版宿主仍可用 |
| 5 | 主补丁与独立版同步 | `cordis.patch.yml` 与 `presets/fairy-mode.patch.yml` 同步修改 |

## 三、回复摘要气泡一行 18 个汉字

| # | 内容 | 落地 |
|---|---|---|
| 1 | 宽度 | `.fz3-say` 由 `max-width:240px` 改为 `box-sizing:border-box;max-width:calc(18em + 37px)` |
| 2 | 计算 | 字号 12.5px 的全角字宽 12.5px，18em = 225px；加左右 padding 13×2、5px 边框 5×2、1px 取整余量 = 262px，内容盒 226px 刚好容纳 18 个汉字，第 19 个字换行 |
| 3 | 目的 | 旧宽度内容盒约 204px（仅 16 字/行），宽度放开后行数更少，气泡不会被竖向撑长；实测 100 字摘要为 6 行、高 140.5px |

## 四、2026-12-07 本地改动一并入库

| # | 内容 | 落地 |
|---|---|---|
| 1 | 眼徽层级 | 停靠阶段 `.fz3-layer[data-z="low"]{z-index:20}`，高于正文（最高 2）和输入区提示（10），低于宿主面板菜单 70 / 悬浮卡片 100 / 对话遮罩 1000 / Toast 1100；问好与 1.25s 淡出期间保持 9000，淡出后延迟 1400ms 才降级 |
| 2 | Toast 按键文字 | `[class*="_toast_"] button` 的颜色交还宿主 `--dsw-alias-toast-action`，修复浅色下 Toast 操作键被全站 chat-tone 刷成近底色而看不见 |

## 验证

- `node --check`：`client.js`、`index.js`、`toolgate.js`、`tool-sets.js` 通过
- `node test/tool-sets.test.mjs`、`node test/voice-narration.test.mjs`：全过
- `cordis.patch.yml` / `presets/fairy-mode.patch.yml` YAML 解析通过，两份预设的新增行一致；运行时加载待装包后验证
- 无头 Chromium 实测 18 字换行：内容盒 226px，18 字一行、第 19 字换行，100 字 6 行、高 140.5px

---

# 更新说明 · v1.2.5

- 基线：v1.2.4 · 日期：2026-12-28
- 改动文件：`client.js`、`cordis.patch.yml`、`presets/fairy-mode.patch.yml`、`toolgate.js`、`tool-sets.js`、`index.js`、`test/tool-sets.test.mjs`、`package.json`、`README.md`、`CHANGELOG.md`
- 触发：适配 DSH 0.3.0-rc.2 的 Fairy 模式预设与工具链；主人反馈眼徽的复位与固定位置经常挡住文字，并指定改到会话区右上方（截图箭头处）；追加「回复弹幕放在眼徽左边」；另反馈部分按钮（插件页「添加插件」等）没有做主题皮肤配色

## 一、眼徽默认/复位落点改到会话区右上方

| # | 内容 | 落地 |
|---|---|---|
| 1 | 旧默认/复位锚点按「侧栏右缘通道中心、52vh」计算；在插件、设置等非对话页量不到会话内容列，会落到侧栏右缘 +22px，正好压住页面文字 | 改为固定的右上角锚点：右边界内缩 42px（右栏展开时以右栏左缘为界），顶部内缩 36px（对话页从 `[data-conversation-scroll]` 上沿即标签栏下方起算，其它页从主内容列顶部起算）；窗口缩放、侧栏开合、每轮结束复位都走这一处 |
| 2 | 媒体/工具栏占用右上角时仍可能盖字 | 落位前用 `elementsFromPoint` 在徽盘内采样 7×7 点，再按文字行盒与控件矩形做碰撞检测；被占用时沿同一竖列上下、右缘一带找最近空白落点。插件页右上工具按钮挡住时实测会下移到按钮下方，不再压字 |
| 3 | 拖动记住的位置切页或缩放后可能盖住新页面文字 | 保留拖动坐标，但在落位时同样做避让检测（不覆盖已记住的原坐标）；松手时若压到文字/控件，自动吸到最近空白处再保存。同时删除原先绕过检测的独立 resize 写坐标 effect |
| 4 | 新会话页（hero）品牌位保持不变 | hero 仍由 `placeHero` 钉在「空洞深潜系统」标题正上方；复位仍只清坐标不抢位置 |

## 二、回复摘要弹幕改到眼徽左侧

| # | 内容 | 落地 |
|---|---|---|
| 1 | 朗读摘要气泡 `.fz3-say` 原来按「眼徽右缘 + 14px」向左对齐展开，眼徽移到会话区右上方后会往窗口右缘外伸 | 改为右缘对齐「眼徽左缘 − 14px」，用 `left` + `translateX(-100%)` 向左展开，不依赖 `100vw` / 滚动条宽度；同时新增 `fz3-say-in` 入场动画，保留原来的 `translateX(-100%)`，不会在动画时跳位 |
| 2 | 气泡尾巴方向 | 尾巴从左侧改到右侧（指向眼徽）：`right:-8px`，描边改为右边 + 上边；浅色主题同步改 `border-right-color` / `border-top-color` |

## 三、宿主按钮统一套用皮肤配色

| # | 内容 | 落地 |
|---|---|---|
| 1 | 插件页「添加插件」主按钮在浅色下是宿主蓝底 + 正文深色字，像没穿皮肤；「刷新」「停用插件」「…」「重新检查」也仍是宿主默认蓝/白外观 | 在 `client.js` CSS 末尾新增宿主按钮配色层，锁定宿主 Button 基础组件（类名前缀 `O0EOaW_`）：`primary` 改用皮肤蓝青渐变（浅色 `#7fa6ff→#4fd2ee`、深色 `#8fb4ff→#57e8ff`）配深色字，hover 提亮；`outline` 改皮肤玻璃底 + 蓝青描边（浅色 `rgba(70,140,255,.10)` / `.38`，深色 `rgba(87,232,255,.12)` / `rgba(110,200,255,.32)`）；`ghost` 换 hover / active 淡底；焦点环颜色跟随皮肤主题 |
| 2 | 「添加插件」右侧分体下拉按钮的分隔线由宿主白字推导，渐变底上会糊 | `_addMore` 分隔线改为深色低透明，随深浅主题切换 |
| 3 | 语义按钮与既有设计不能被全局按钮样式误伤 | outline 描边仍优先取宿主 `--dsh-button-outline-color`；`_danger` / `_deleteConfirm` 保留语义红字与红色淡底；深色设置弹层（`body[data-ds-dark-theme] [data-shortcut-modal="settings"]`）原有的中性灰令牌不覆盖 |
| 4 | 宿主开关 Track 是默认高饱和蓝，与皮肤自己的开关不一致 | 宿主 Switch（前缀 `PoE2lq_`）的轨道与滑块换成与 `.fz3-set-switch` 相同的深浅两套：浅色蓝青渐变 + 白滑块，深色蓝青渐变 + 深滑块 |

宿主升级后若 Button / Switch 的 CSS Modules 哈希前缀变化，只需同步改 `client.js` 这段注释里写明的 `O0EOaW_` / `PoE2lq_` 两个前缀。

## 四、Fairy 预设对齐 DSH 0.3.0 工具链

| # | 内容 | 落地 |
|---|---|---|
| 1 | `@deepseek-ai/dsh-tool-office` 在 0.2.3-alpha.2 起改名为 `@deepseek-ai/dsh-tool-document`；旧行在 0.3.0 因包不可解析会让整条 `preset-fairy` 激活失败 | 与 `dsh-claude-preset@1.0.4` 同款自动探测：`tool-office` 与 `tool-document` 两行各按宿主实际安装的包启用，旧版 DSH 仍用 office，新版用 document |
| 2 | DSH 0.3.0 标准预设新增 `tool-cordis`（Cordis 运行时检查工具） | 同款自动探测加入 `tool-cordis` 行；宿主没有该包时自动禁用，不破坏 0.2.2 加载 |
| 3 | 主 patch 与独立版两份预设都要改 | `cordis.patch.yml` 与 `presets/fairy-mode.patch.yml` 同步更新 |

## 五、工具链闸门适配新工具 API

| # | 内容 | 落地 |
|---|---|---|
| 1 | `ctx.tools.definitions(agent)` 已在 0.2.3-alpha.2 移除，旧调用在 0.3.0 取不到工具清单，`restrict({ allow: [] })` 会失败 | `toolgate.js` 优先 `ctx.tools.getAll(agent)`，旧版回退 `definitions(agent)` |
| 2 | `restrict()` 的报错文案改为 `known inherited tools:` | 未知工具名剥离同时兼容新旧两种文案与错误格式 |
| 3 | 工具名在 0.2.3 起从 `office_*` 改为 `document_*` | `tool-sets.js` 的 `TOOL_META` 同时登记新旧两组名字，设置页分组/中文名不丢 |

## 验证

- `node --check`：`client.js`、`toolgate.js`、`tool-sets.js`、`index.js` 通过
- `node test/tool-sets.test.mjs`：41 项通过；`node test/voice-narration.test.mjs`：19 项通过
- 无头 Chrome 载入安装版 DSH 0.4.0-rc.1 的真实宿主 CSS + 插件页类名，读取 `getComputedStyle`：浅色 `primary` 为 `linear-gradient(135deg,#7fa6ff,#4fd2ee)` + `rgb(8,19,42)` 字，`outline` 为 `rgba(70,140,255,.1)` + `rgba(70,140,255,.38)` 内描边，开关开启为同款渐变 + 白滑块；深色对应为 `#8fb4ff→#57e8ff` + `rgb(4,18,31)` 字、`rgba(87,232,255,.12)` + `rgba(110,200,255,.32)` 内描边、开关开启为渐变 + `rgb(4,18,31)` 滑块
- 对比度：浅色主按钮文字 7.74:1（渐变起点）～10.37:1（终点），深色 9.12:1～12.95:1；浅色 outline 文字 11.40:1、深色 15.42:1；danger 文字浅色 5.64:1、深色 8.11:1
- hover 复测：浅色主按钮提亮至 `#6d98ff→#43c8e9`、深色至 `#a3c3ff→#6ef0ff`；outline hover 底色 `.18` / `.22`；ghost hover 出现主题淡底
- 深色设置弹层复测：主按钮仍为 `#53575e`、outline 仍为 0.5px 中性灰描边、开关保持宿主原样（未被本次按钮层覆盖）
- 用无头 Chrome 复刻 1703×1034 对话页（含右栏、48px 眼徽）：默认锚点落在 `(1291, 173)`，与截图箭头位置一致且不压正文
- 复刻 1797×866 插件页（80px 眼徽）：右上工具按钮挡路时自动下移到按钮下方，落点无遮挡；无按钮时停在 `(1715, 114)`
- 复刻 1360×760 窄插件页：右上被内容占用时自动下移避让，落点无遮挡；另验证拖到正文上松手会吸到最近空白处
- 无头 Chrome 实测 1400×800、80px 眼徽：回复弹幕右缘 `1264px`、眼徽左缘 `1278px`，间距正好 `14px`，垂直居中，尾巴 `right:-8px` / 右边与上边描边 `5px`
- 未做真实 DSH 窗口实拍（CUA 授权超时）：`client.js` 改动后需整页刷新（仅皮肤改动，不必重开客户端）

## 注意

- `cordis.patch.yml` 是 bundle patch，改完需**重启 DSH** 才能重新读取预设声明；`toolgate.js` / `index.js` 也建议一并重启
- 当前验证的是 0.3.0-rc.2 的 `tools` 服务接口（`getAll(scope)`），旧版分支保留但未在本机旧版 DSH 上实测

---

# 更新说明 · v1.2.4

- 基线：v1.2.3 · 日期：2026-11-30
- 改动文件：`index.js`、`tools/fairy-say.ps1`、`package.json`、`CHANGELOG.md`
- 触发：主人「把语速调整为 1.0」

## 一、默认语速 1.0

| # | 内容 | 落地 |
|---|---|---|
| 1 | 默认语速回到 1.0 | `index.js` 的 `TTS_SPEED_DEFAULT` 由 `0.72` 改 `1.0`。0.72 是早先按「上游 1.04 × 0.9 × 0.8」压出来的，听着偏慢 |
| 2 | 脚本兜底同步 | `tools/fairy-say.ps1` 的 `-Speed` 形参默认值同样改 `1.0`：调用方不传 `-Speed`、插件目录又没有 `voice-speed.txt` 时，不再落回 0.72 |
| 3 | 临时调速不受影响 | `voice-speed.txt` 优先级不变，每次请求现读，越界仍夹到 0.6–1.4；显式 `-Speed` 依旧最优先 |

## 验证

- `node --check index.js`、`node --check client.js`：通过
- `node test/tool-sets.test.mjs` 41 项、`node test/voice-narration.test.mjs` 19 项：照旧全过（两套用例都不校验语速默认值）
- `readSpeed()` 实测：无 `voice-speed.txt` 时返回 `1`；文件写 `1.0` 时仍返回 `1`；写 `0.3` 时被夹到 `0.6`

## 注意

- 已经放着 `voice-speed.txt` 的机器不受影响 —— 那个文件优先，想吃到新默认值就把它删掉

---

# 更新说明 · v1.2.3

- 基线：v1.2.2 · 日期：2026-11-30
- 改动文件：`client.js`、`package.json`、`CHANGELOG.md`
- 触发：主人截图反馈「深色模式下 zzz 的图层在开屏中显示了」

## 一、开屏：深色那条 ZZZ Logo 视频一起糊

| # | 内容 | 落地 |
|---|---|---|
| 1 | 现象 | 深色主题开屏时，磨砂玻璃后面清清楚楚透着一块 ZZZ Logo；浅色下不明显 |
| 2 | 原因不是层叠 | `video.fz3-videobg` 挂在 `<body>` 首位、`z-index:-1`，根本不在 frame 树里 —— v1.2.2 那批 `.fz3-veil-blur` 只点 `frame.children`，点不到它；而深色 `.fz3-screen` 只有 `rgba(10,16,28,.2)` 的 20% 黑，于是 Logo 原样透在玻璃后面（虚化只作用于界面树，不作用于它） |
| 3 | 做法：body 阶段标记 + CSS | JS 在 greet 阶段给 `body` 打 `.fz3-greet-on`，CSS 负责糊：`body.fz3-greet-on .fz3-videobg{filter:blur(60px) saturate(1.25) brightness(.98)}`，配 `.9s` 过渡与其余兄弟节点同步 |
| 4 | 为什么不把类名直接点到 video 上 | 那条视频是**懒建**的（挂载 +300ms 起、1s 巡检），greet 开始那一刻它可能还不存在，点类名会漏掉；交给 CSS 按 `body` 标记匹配，什么时候建出来都跟得上 |
| 5 | 半径定 60px | 视频是低频大色块：40px 还能看出 Logo 的方形边界，60px 才彻底糊成一片光晕（1282×821 实拍对比）。想更狠：不想要这点光就直接 `opacity:0`；想更糊：80px |
| 6 | 标记与 veils 同生同灭 | 早退路径（找不到 frame、非 greet 阶段、没有兄弟节点）现在都返回 `unmarkGreet`，`.fz3-greet-on` 不会漏在 `body` 上把下一轮开屏提前糊掉 |

## 验证

- `node --check client.js`：通过
- 样式抽出 + 复刻开屏 DOM，headless 在 1282×821 渲染 40 / 60 两档，定 60px；确认 `body.fz3-greet-on` 存在时 Logo 只剩一片光晕，标记摘掉后视频恢复清晰
- 未做真实窗口实拍：开屏问候只在主进程重启（`/fairy-zzz/health` 的 `runId` 变化）时播一次，刷新页面不会重播

## 注意

- 生效同样需要**重开客户端**
- 只动深色那条视频，不改界面树的 `blur(26px)`；两者同时存在时总糊度由叠在背景上的视频决定，观感上是「界面模糊 + 底部光晕」

---

# 更新说明 · v1.2.2

- 基线：v1.2.1 · 日期：2026-11-30
- 改动文件：`client.js`、`package.json`、`CHANGELOG.md`
- 触发：主人先要求「四个角向中间做一个透明到现在样式的过渡」，看过重开后的实机后改成「取消四个角的修改，把开屏问候的背景换成纯透明 + 高斯模糊玻璃」

## 一、开屏：纯透明 + 高斯模糊玻璃

| # | 内容 | 落地 |
|---|---|---|
| 1 | 背景层全部置空 | `.fz3-hero` 直接 `display:none` —— 连同它的浅色渐变色块、`filter:blur(30px)` 自模糊、`::after` 的暗角与 `backdrop-filter:blur(12px)` 一起退场；`.fz3-screen` / `.fz3-bg` 的底色本来就是 transparent，至此开屏层没有任何颜色叠加 |
| 2 | 只剩一层玻璃 | 第一版把模糊挂在 `.fz3-layer[data-phase="greet"]` 的 `backdrop-filter` 上（`blur(26px) saturate(1.35)`）—— 这台机器上它最终没出像素，第 8 条换成了直接糊真实界面树，这里仅作记录 |
| 3 | 文字随主题改色 | 背景一变透明，浅色主题里原来的白字糊在白玻璃上（对比度约 1.3:1）。浅色主题把开屏文案整体换深：标题 `#12233f`、问候 `#1b2740`、副标题 `rgba(44,74,124,.62)`、SKIP `rgba(40,60,92,.62)`、语音提示 `rgba(150,96,0,.92)`；深色主题保持白字（深色玻璃上仍是原对比度） |
| 4 | 撤回上一版四角方案 | 删除 `.fz3-frost` 节点与样式、椭圆遮罩（`mask-image`）、右上角 `.fz3-wcglow` 同色柔光，以及为四角配套的 SKIP / 语音提示配色；首帧重采样也回到只作用于 `.fz3-layer` 本身 |
| 5 | 雾面兜底（重开验证后补） | 主人反馈「毛玻璃和模糊没生效」。`backdrop-filter` 并不保险：祖先链上只要有一层 `filter` / `opacity<1` / `contain:paint` / `isolation`，Chromium 就把取样截断在那一层，blur 静默失效。于是给 `.fz3-screen` 补一层极淡雾面（浅 `rgba(255,255,255,.08)` / 深 `rgba(10,16,28,.2)`）+ `feTurbulence` 生成的磨砂颗粒（overlay 混合，浅 10%、深 7%）：blur 生效时是「模糊 + 微雾」，失效时也仍然是一块磨砂玻璃而不是全透明 |
| 6 | 排查与结论 | 加过一次临时诊断（收集 `.fz3-layer` 祖先链样式 → `cache/diag.json`，收尾时已连同 host 的 `/fairy-zzz/diag` 一起删除）。实测 Electron 44.7.0 / Chrome 152：祖先链 `shell.overlay → overlayLayer → frame → root → body → html` 上 `filter / opacity / contain / isolation / will-change` 全是默认值，`backdrop-filter` 也确实解析为 `blur(26px) saturate(1.35) brightness(1.02)` —— 模糊一直是生效的。之前「没生效」是因为浅色界面糊开之后仍然一片浅色、没有可辨认的质感；补上雾面与颗粒之后观感才对，主人确认「就是这个效果太好看了」 |
| 7 | 浅色玻璃单独配色 | 主人接着反馈「深色模式生效了，但是浅色没有」—— 原因很直白：白 8% 叠在白界面上等于没叠，`overlay` 颗粒在浅底也几乎不显形；深色的黑 20% 却压得动深色界面。浅色改成「中心提亮、边缘冷压」的霜面径向渐变（`rgba(255,255,255,.28)` → `rgba(198,214,242,.2)` → `rgba(160,184,226,.3)`）、颗粒换 `multiply` 13%。深色那套一个字没动 |
| 8 | 模糊改走「真树」 | 主人再反馈「有玻璃了但是没有模糊效果」。诊断已排除样式与层叠：computed `backdrop-filter` 正确、祖先链干净 —— 结论是这台机器的合成路径上 `backdrop-filter` 不出像素（软件光栅化时 Chromium 会忽略它，而 `filter:blur()` 照常工作）。于是 greet 阶段用 JS 找到 `.fz3-layer` 所在的 `[class*="_frame"]`，给除 `overlayLayer`（含本层）之外的兄弟节点加 `.fz3-veil-blur`：`filter:blur(26px) saturate(1.2) brightness(.99)`，直接糊真实界面树；dock 时摘掉，`.9s` 过渡回去。旧的 backdrop 路线停用，避免支持它的机器被糊两遍 |

## 二、NOW LOADING 印章：改到文字下一层

| # | 内容 | 落地 |
|---|---|---|
| 9 | 印章沉到正文下面 | 主人要求「now loading 图层位置放在文字层的下一层」。只把 `--fz3-corner-z` 从 `1` 改成 `-1` 不够：负 z-index 的绘制层级相对「最近的堆叠上下文」，而印章原来挂在 body 末尾，负值会掉到 `centerCol` 的白底下面（2026-11-23 已实测「直接消失」）。三件事一起改：① 给聊天列容器（`[class*="_centerCol"]`，退到 `conversation.content` / `conversation-scroll`）加 `.fz3-corner-scope{isolation:isolate}`，只建层叠上下文、不动定位与布局；② 印章挂进该容器、排在第一个子节点之前；③ `--fz3-corner-z:-1`。绘制顺序于是变成「容器背景 → 印章 → 流内正文」，水印位达成。找不到容器时退回 body + `[data-host="body"]{z-index:1}`，每 500ms 的 `place()` 会重新确认挂载点；插件卸载时把 `.fz3-corner-scope` 一并摘掉 |

## 验证

- `node --check client.js`：通过
- 样式表原样抽出（`EYE_TWEAK_CSS` + 主 CSS，110 835 字符，大括号 734/734 配平），配复刻开屏 DOM，用 headless Chrome 在 1282×821 渲染浅色与深色两套：浅色下背景是模糊后的界面 + 深色文案（对比度足够），深色下是深色玻璃 + 白字；确认开屏层不再有任何底色/暗角残留
- 未做真实窗口实拍：开屏问候只在主进程重启（`/fairy-zzz/health` 的 `runId` 变化）时播一次，刷新页面不会重播

## 注意

- 生效需要**重开客户端**（不是刷新页面）。重开后第一次开屏就是新样式
- 模糊半径改 `.fz3-veil-blur` 那条 `blur(26px)`（见第 8 条）：它作用在宿主真实界面树上，没有 backdrop 的 40px 上限，想更狠可以到 40-50px；若哪天 DSH 换了 frame 的类名（`[class*="_frame"]` 匹配不到），模糊会自动降级成「只有霜面」，把选择器换成当时的类名即可
- 「模糊没生效」的排查结论：不是层叠问题。真实环境里 `.fz3-layer` 的 `backdrop-filter` 解析值正确、祖先链干净，但像素没出来；换成给真实界面树加 `filter:blur()` 之后才真正糊上。
- 两套玻璃分开调：浅色看 `html[data-fz3-theme="light"] .fz3-screen` 的径向渐变（嫌蓝就减 `rgba(160,184,226,.3)`，嫌不够透就整体降 alpha），颗粒看 `.fz3-screen::after` 的 `opacity`（浅 13% / 深 7%）与 `mix-blend-mode`（浅 `multiply` / 深 `overlay`）；深色若想单独加浓，加 `html[data-fz3-theme="dark"] .fz3-screen` 覆盖即可
- NOW LOADING 印章的层级：`--fz3-corner-z:-1`（文字下一层），想改回压住正文就设回 `1`；它必须挂进聊天列容器才有意义，找不到容器时会退回 body + `z-index:1`
- 右上角「— □ ✕」仍是 Electron 的 `titleBarOverlay` 原生绘制（浅色 `#f9fafb` / 深色 `#1b1b1c`，高 40px），网页层改不到它；背景改成白玻璃后它和模糊底子同色系，不再需要单独处理
- `screenshots/00-greet-start.png` 是旧版（雾面开屏），待下次实拍替换

---

# 更新说明 · v1.2.1

- 基线：v1.2.0 · 日期：2026-11-27
- 改动文件：`client.js`、`README.md`、`CHANGELOG.md`、`package.json`
- 触发：主人「把学习任务里的勾选框改为圆形，并且带上灰色边」→「太粗了，改细一点」→「改一下已完成的归档逻辑，当天勾选不放入，不归档，关闭客户端后把勾选的自动归档」

## 一、勾选框：16px 圆环 + 2px 灰边

| # | 内容 | 落地 |
|---|---|---|
| 1 | 勾选框改圆形 | `.fz3-td-check` 去掉原生控件外观（`appearance:none`）+ `border-radius:50%`，直径 16px |
| 2 | 灰边 | 深色取 `--fz3-edge`（`#595959`，与聊天输入框同色）；粗细不跟它的 5px —— 5px 套在 16px 的圈上太粗，改 2px。浅色下 `#dfe3ea` 在白卡片上几乎看不见，单独换中性灰 `#9aa3b4` |
| 3 | 勾选态（绿色） | 勾上后圈转绿、底填 `rgba(78,230,168,.22)`、中间一颗绿勾 `#4ee6a8` —— 与「已完成」行的绿勾徽标 `.fz3-td-mark` 同一套色；对勾用内联 SVG 画，不依赖字体字形。键盘焦点仍走 `:focus-visible` 焦点环 |
| 4 | 圆角被宿主画成方块 | 宿主的 `corner-shape` 主题层会给圆角套超椭圆，`border-radius:50%` 于是渲染成圆角方块（主人截图里就是这种）。`.fz3-td-check` 与已完成行的绿勾徽标 `.fz3-td-mark` 都补上 `corner-shape:round!important` —— 眼徽那一圈当初就是这么修的 |

## 二、勾选与归档：当天不归档

| # | 内容 | 落地 |
|---|---|---|
| 1 | 勾一下留在待办 | `completeTask` 换成 `toggleTask`：勾一下只写 `done=true` + `doneAt`，行首圆环填实、文字加删除线；再点一下取消勾选（`done=false`） |
| 2 | 当天不进「已完成」 | 归档只在 `todoReadState()` 里发生 —— 也就是打开客户端读存档的那一刻，把 `items` 里 `done=true` 的行并进 `archive` 顶部 |
| 3 | 归档日期 | 用 `doneAt`（勾掉那天），不是重开 App 那天；进了归档就清掉 `doneAt` |
| 4 | 计数口径 | 卡片表头改数「没做完的」，与设置页「还有 N 条没做完」对齐；「已完成」那一行仍数归档条数 |
| 5 | 提示行 | 有勾掉未归档的任务时，列表底部加一行小字：「勾掉的 N 条先留在列表里，下次打开客户端时自动归档」 |

## 验证

- `node --check client.js`：通过
- `node test/tool-sets.test.mjs` 41 项、`node test/voice-narration.test.mjs` 19 项：仍全过
- 归档逻辑用桩跑过 16 项：读存档时勾掉的行进归档且日期取 `doneAt`、没勾的行不动、无存档给种子、勾一下不进归档、再点取消、提示行随勾选出现/消失
- 浏览器实拍没做：本机 GUI 需鉴权，无法从外部截图；改为把这版 CSS 抽成独立页面，用 headless Edge 渲染 1 / 1.5 / 2 / 3px 四档对比，定在 2px
- 圆角问题同样用独立页面复现：加一条 `*{corner-shape:squircle}` 模拟宿主主题层，确认「缺 round」会画成圆角方块（与主人截图一致）、补上 `corner-shape:round!important` 后是正圆

## 注意

- 刷新页面也算「重开客户端」（模块状态清空、重新读存档），勾掉的任务会立刻归档；要「跨天才归档」得再加日期判断
- 老存档里勾了没归档的行，这次打开就会按新规则归进「已完成」，不会卡在待办里

---

# 更新说明 · v1.2.0

- 基线：v1.1.9 · 日期：2026-11-27
- 改动文件：`client.js`、`README.md`、`CHANGELOG.md`、`package.json`
- 触发：主人「给学习任务的已完成列表加一条永久删除选项」

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 「已完成」每行加永久删除 | 行尾「←」（退回待办）右侧多一个「×」（`fz3-td-del`）：点完从清单与 `localStorage`（`dsh.learning-todo.v1`）一并删掉，不进任何回收站 |
| 2 | 删除要点两下 | 第一下只把按钮换成「确认删除」（`is-armed` 红框），第二下才真删；3 秒不动、或把「已完成」收起，确认态自动收回，误点不丢记录 |
| 3 | 深浅色都跟主题 | 深色悬停红字红底，浅色改深红描边；「×」与「确认删除」都进 `:focus-visible` 焦点环，键盘可达 |
| 4 | 文档同步 | README 学习代办段落补上「×」永久删除与两下确认的说明 |

## 验证

- `node --check client.js`：通过
- `node test/tool-sets.test.mjs`：41 项全过（本次未触碰工具链代码）

## 说明

- 只改客户端（`client.js`），刷新页面即生效，不用重启 DSH。
- 清单仍只住在本机浏览器的 `localStorage`，删除不联网、不可恢复 —— 这也是要两下确认的原因。

---

# 更新说明 · v1.1.9

- 基线：v1.1.8 · 日期：2026-11-27
- 改动文件：`client.js`、`test/voice-narration.test.mjs`（新增）、`README.md`、`CHANGELOG.md`、`package.json`
- 触发：主人「语音会读两遍，检查原因并修复」

## 根因（为什么同一句会念两遍）

| # | 现象 | 根因 |
|---|---|---|
| 1 | 每条回复开头那句被念两次 | `GET /fairy-zzz/analysis` 的 `text` 字段其实是**回复正文第一句**（`index.js` 的 `replyLeadText()`），不是分析正文。上一版把它当「分析结论」拼在正文前面，于是首句先念一次、正文开头又念一次 |
| 2 | 去重为什么没拦住 | 宿主给的句子来自流式原文，皮肤拿到的是 DOM `innerText`，空格/换行常有一两个字符的差异；旧代码用 `out.includes(text)` 逐字比较，认不出是同一句 |
| 3 | 偶尔还念出别的会话的内容 | 宿主的分析缓冲区（`analysisBlocks` / `answerBlocks`）是**跨会话共享**的，没有按 session 过滤；缓冲区里残留别的会话的首句时会被当成本轮「分析结论」拼进来 |
| 4 | 「一轮两次出声」的旧通道 | 旧版是「分析一结束念一段 + 回复弹完再念一段」；上一版虽然合并成 `pickTrio`，但删掉的分析轮询仍在（每个页面每 1.2 秒打一次），一旦页面还跑着旧模块就是两次 POST → 队列里两个 ticket，听感就是整段念两遍 |

## 修复

| # | 改法 | 落地 |
|---|---|---|
| 1 | 朗读只用「这一轮正文」 | `pickTrio(answerText)` 不再接收分析文本：开头约 50 字 + 结尾约 50 字，按**句子下标**分开、绝不重叠 |
| 2 | 同一句只念一次 | 句子先按「去掉空白与标点」的指纹去重（`trioKey`），标点/空格不同也认作同一句；整段上限 160 字，超长在标点处收口 |
| 3 | 删掉客户端 `/fairy-zzz/analysis` 轮询 | 连同 `lastAnalysis` 一起删除，页面少一条每 1.2 秒的请求，也不会再把别的会话的句子拼进来；宿主那条路由保留，仅作诊断 |
| 4 | 自动朗读再加一道闸 | `finish()` 投队列前过 `firstSight()`：同一段（指纹相同）90 秒内只投一次，重挂载 / 重复收尾不会再补一嘴。手动点朗读按钮走 `speakText`，不受影响 |
| 5 | 回归测试 | 新增 `test/voice-narration.test.mjs`：从 `client.js` 切出朗读函数段直接跑，锁死首句只念一次、重复句去重、长文首尾不重叠、160 字上限、投递闸只放行一次（19 项） |

## 验证

- `node --check client.js` / `node --check index.js`：通过
- `node test/voice-narration.test.mjs`：19 项全过
- 复现对照（同一段正文 + 带空格差异的宿主首句）：旧版输出里「语音通路已经查清」出现 **2 次**；新版 **1 次**，整段 76 字
- `test/tool-sets.test.mjs`：41 项仍全过（本次未触碰工具链代码）

## 说明

- 本次只改客户端（`client.js`）；宿主 `index.js` 未改，**刷新页面**即可生效，不用重启 DSH。
- 宿主 `/fairy-zzz/analysis` 的 `text` 仍是「正文第一句」——它现在只用于诊断，不再进朗读。

---

# 更新说明 · v1.1.8

- 基线：v1.1.7 · 日期：2026-11-27
- 改动文件：`client.js`、`index.js`、`toolgate.js`（新增）、`tool-sets.js`（新增）、`cordis.patch.yml`、`package.json`、`locale/*.json`、`README.md`、`CHANGELOG.md`
- 触发：主人「对 fairy 模式的工具链优化，对 tools 进行动态删除和添加，进行动态化管理减少 token。集成到主题皮肤插件和设置中自由打开」

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 新增 `toolgate.js`（profile 全局宿主插件） | 监听 `agent/created`，只对 `agentPresets.presetForSession(agent.session) === 'fairy'` 的会话调 `agent.ctx.tools.restrict({ allow })`；关掉的工具不进模型可见集合，schema token 直接消失 |
| 2 | 新增 `tool-sets.js` | 工具分组 / 中文短名 / 「精简」「推荐」预设、`~/.dsh/fairy-tools.json` 配置读写、gate 快照读写、token 粗估；纯 `node:fs`，可脱离宿主直接测 |
| 3 | 新增路由 `/fairy-zzz/tools` | `GET` 返回配置 + 真实工具清单（优先读 gate 快照）+ 节省合计；`POST { enabled?, mode?, allow? }` 写配置并 `emit('fairy-tools/changed')` 让 gate 立刻重算 |
| 4 | 设置页新增「工具链」卡片 | 总开关 + 「精简 / 推荐 / 全部」+ 分组勾选清单 + 全选/全不选；标题下直接显示「当前 N / 全部 M 个工具，约多少 token，每次省下多少（%）」 |
| 5 | 默认「推荐」+ 打开 | 默认就把插件管理、Cordis 检查、worktree、团队任务、工作流、Office 这些不常用的工具摘掉；要恢复旧行为点「全部」或关掉总开关 |
| 6 | 新增工具自动落位 | 名字没进 `TOOL_META` 的新工具显示原名、归到「其他」，不会被这张表过期误藏 |

## 三个必须写清的取舍

1. **限制写在 agent scope，不写进 preset 插件**：`ctx.tools.restrict()` 只接受「继承层」的工具名；preset 自己挂的工具注册在 preset 层，从 preset ctx 调会被判 unknown global tool，反而藏不掉。profile 全局插件拿 `agent.ctx` 调，才能同时盖住全局层与 preset 层。
2. **绝不打断会话创建**：`agent/created` 的监听器抛错会让会话创建失败；`applyTo()` 全程把异常收在内部，限制失败就按全量工具继续，并把错误写进快照给设置页看。
3. **没会话时保留清单**：没有在线 Fairy 会话时 gate 不写空目录（否则设置页会突然没东西可配），保留上一份快照里的工具清单，只把 `agents` 归零。

## 验证

- `node --check`：`client.js`、`index.js`、`toolgate.js`、`tool-sets.js` 全通过
- `test/tool-sets.test.mjs` 41 项全过（临时目录隔离运行，不碰主人真实配置）：默认配置、`lean/recommended/all/custom` 解析、allow 去重与长度上限、损坏 JSON 回退、原子写、快照去重、token 估算、合计节省、gate 的过滤/重试/释放路径
- 真实宿主里验证：`GET /fairy-zzz/tools` 返回 Fairy 会话的 57 个工具（约 1.45 万 token）；默认「推荐」下发 34 个（约 8.5k token，省 41%），gate 快照的 `visible` 与实际下发集合一致；`mode=lean` 时可见集合缩到 11 个，改回 `recommended` 立即恢复
- 原有设置项、语音链路、眼徽、学习代办均未改动

## 说明

- 新增全局行 `fairy-toolgate` **要重启一次 DSH 才会挂载**（bundle patch 新增了 insert 行）；之后改开关不用重启，刷新设置页即可。
- 客户端半侧（`client.js`）刷新页面即可看到新卡片。
- 默认按「推荐」裁剪；如果主人更想要「全部」，面板里一点即回，配置落在 `~/.dsh/fairy-tools.json`。

---

# 更新说明 · v1.1.7

- 基线：v1.1.6 · 日期：2026-11-27
- 改动文件：`client.js`、`index.js`、`memory-switch.js`（新增）、`package.json`、`CHANGELOG.md`
- 触发：主人「整合到 fairy 中做成设置 fairy 里的开关」

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 设置页新增「记忆系统」分组 | `设置 → Fairy` 多出两张卡片（dsh-mind 蓝、神经持久化记忆紫），开关直接写回两个宿主插件的真实配置，不用再手改 JSON / YAML |
| 2 | dsh-mind 五项开关 | 总开关 + 自我觉知 / 经验库 / 压缩前日记 / 月度生命索引；写 `~/.dsh/mind.json`，插件自己每 15 秒轮询 mtime，**最迟 15 秒热生效**；总开关关掉后插件完全停摆，重新打开要重启 App（它在 apply 阶段就 return 了） |
| 3 | 神经记忆三项开关 | 自动观察 / 自动联想注入 / 自动遗忘；写 profile 的 `cordis.patch.yml`，宿主只在启动时读，**改完必须重启 App** |
| 4 | 新增 host 路由 | `GET /fairy-zzz/memory` 读现状，`POST /fairy-zzz/memory` 写入；写完回读最新状态返回给皮肤，不会出现"点了但还显示旧值" |
| 5 | 新增 `memory-switch.js` | 读写逻辑从 `index.js` 抽出来，只依赖 `node:fs`、不依赖 Cordis ctx —— 可以用 `node -e` 直接测，不必启动宿主 |
| 6 | 块定位不用正则 | `cordis.patch.yml` 里用行扫描按缩进找 `- id: dsh-neural-memory` 段边界；正则整块匹配很容易把后面的注释一起吃进去 |

## 三个必须写清的取舍

1. **neural 覆盖必须写全量键**：Cordis 的 config 覆盖是整份替换，少写一个键等于把它重置回缺省（`dim` 从 128 掉回默认之类），且不会有任何提示。所以那一段每次都整段重写 21 个键，只改其中三个。
2. **不猜路径**：profile 目录按 `package.json` 里含 `dsh-fairy-zzz` 来认，找不到就报错。写错文件比写不进去更难查。
3. **两种生效语义分开写**：mind 是「15 秒热生效」，neural 是「重启生效」，UI 上分开标注，不混成一句「已保存」。

## 验证

- `node --check`：`client.js`、`index.js`、`memory-switch.js` 全通过
- 行为测试 24 项全过（临时 home 隔离运行，不碰主人真实配置）：未知键保留、`enabled`/`inject` 双写、块插在 roost 托管块之前、全量键齐全、重复写同值不落盘、块被整体替换不重复、改动前备份生成
- 原有 11 个设置项、语音链路、眼徽、学习代办逻辑均未改动

## 说明

- 宿主半侧（`index.js` / `memory-switch.js`）改动**要重启 App 才加载**；客户端半侧刷新页面即可。
- 两个插件仍作为独立 bundle 装着 —— 开关是控制面，不是替代品。要彻底从插件列表里消失得卸载插件，功能会一起消失。

---

# 更新说明 · v1.1.6

- 基线：v1.1.5 · 日期：2026-11-26
- 改动文件：`screenshots/00-greet-start.png`、`package.json`、`CHANGELOG.md`
- 触发：主人「把发布版本里我的 swt 相关隐私信息去掉」

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 开屏截图脱敏 | `screenshots/00-greet-start.png` 重做：左侧栏（工作区名、会话标题、左下账号名）与顶栏标签用该区域背景平均色抹平，肉眼不可读；内容列（眼徽、`START H.D.D.SYSTEM`、问候语、输入卡、`NOW LOADING`、`SKIP`）保持原样 |
| 2 | 旧版附件同步替换 | v1.1.5 的 Release 附件已用脱敏包覆盖（版本号仍为 1.1.5，差异只有这张图），旧下载不再带账号信息 |

## 说明

- 只动截图，`client.js` / `index.js` 与 v1.1.5 逐字节一致。
- 中央内容列里隐约可见的背景残影属于公开仓库信息（仓库地址、提交哈希），未做处理；如果主人要求连这些一起抹掉，说一声即可再出一版。

---

# 更新说明 · v1.1.5

- 基线：v1.1.4 · 日期：2026-11-26
- 改动文件：`client.js`、`README.md`、`package.json`、`CHANGELOG.md`
- 触发：主人「将今天的更新发布到 release」。今天的正文描边 / 字色实验（`__FAIRY_ZZZ_SUB_BODY__`）已按主人要求全部撤销，本版只收学习代办改造与仓库回补。

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 学习代办：勾选即完成 | 原来「先勾选、再点底栏『归档已完成』」两步合成一步 —— 勾一下任务直接从待办移进「已完成」并记归档日期；底栏那个归档按钮与 `doneCount` 一并撤掉 |
| 2 | 已完成可退回 | 每行「已完成」右侧新增「←」按钮（`fz3-td-restore`）：点一下任务回到待办顶部，误勾有回头路 |
| 3 | 旧存档自动迁移 | 读取 `dsh.learning-todo.v1` 时，待办里残留的 `done=true` 行直接并进「已完成」（补 `archivedAt`），不会顶着删除线卡在待办里又送不走 |
| 4 | 「已完成」默认收起 | 卡片与任务板打开时只列待办，展开归档要点「已完成」那一行的箭头；`设置 → Fairy` 新增「已完成默认展开」开关，偏好键 `fairy.zzz.todo-done-open`（缺省 `false`，只定初始态） |
| 5 | 文档同步 | README 学习代办段落改写为「勾一下即完成并直接落进已完成，行尾『←』可捡回待办」，并补上开关说明 |
| 6 | 回补 v1.1.4 漏入库的修复 | v1.1.4 那次浅色 ZZZ 视频修复只进了发布包、没进仓库：本版把那段 `data-phase` 选择器（会话根 / `conversation.content` / `conversation-scroll` 让开）补回 `client.js`，否则 1.1.5 会整块回退 1.1.4 的修复 |

## 撤销记录

今天上午的正文「游戏内字幕」体实验（白字 + 八向黑边，后改 `#ECECEC`）已按主人「撤销今天所有对字体进行的改动」全部删除：`client.js` 中 `fz3-sub` 残留 0 处、`ECECEC` 0 处、新增 `text-shadow` 0 处；正文回到 `--ct-body`（深色 `#B0B0B0` / 浅色 `#999999`），观感与 1.1.4 一致。

## 验证

- `client.js` 通过 `node --check`
- 与已发布的 v1.1.4 包逐行对比：本版独有 111 行（学习代办改造）、包内独有 34 行（被替换掉的旧「归档已完成」代码），其余逐行一致
- 包内 49 个文件与 v1.1.4 一致，`package.json` 版本 `1.1.5`

---

# 更新说明 · v1.1.4

- 基线：v1.1.3 · 日期：2026-11-25
- 触发：主人「浅色模式下的旋转 zzz 视频背景不加载了」
- 内容：浅色下宿主会话根整列不透明底衬把 `z-index:-1` 的视频整块盖住（元素在播、像素为零）—— 新增一组浅色规则，用宿主的语义属性 `data-phase` + `_root` 类名限定（不写死构建哈希），让会话根 / `conversation.content` / `conversation-scroll` 让开；深色 1.0.17 的旧规则原样未动。完整说明见 GitHub Release [v1.1.4](https://github.com/NomanLord/dsh-fairy-zzz/releases/tag/v1.1.4)。

---

# 更新说明 · v1.1.3

- 基线：v1.1.2 · 日期：2026-11-24
- 改动文件：`screenshots/00-greet-start.png`（新增）、`screenshots.json`、`README.md`、`package.json`、`CHANGELOG.md`
- 触发：主人「插件市场和 github 的展示图里把这张图放在第一个」

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 开屏问候实拍图进仓库 | 新增 `screenshots/00-greet-start.png`：START H.D.D.SYSTEM 那一屏 |
| 2 | 展示顺序置顶 | `screenshots.json` 第一项改为它 —— dsh-market 详情页按这个顺序展示，1–8 张，现在正好 8 张 |
| 3 | GitHub 首页预览 | README 的「界面预览」与英文 Screenshots 段都把这张图放到最前 |

---

# 更新说明 · v1.1.2

- 基线：v1.1.0 · 日期：2026-11-23
- 改动文件：`client.js`、`index.js`、`package.json`、`CHANGELOG.md`

## 这一版改了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 分析结束的朗读改念回复正文首句 | 宿主新增 `answerBlocks` 收集回复正文，`replyLeadText()` 取**正文第一句**；`/fairy-zzz/analysis` 的 `text` 改为「本轮正文首句 → 上轮正文首句」，**不再**退化成思考正文（思考挪到独立的 `analysis` 诊断字段） |
| 2 | 英文照念、地址只显示不朗读、代码块不读 | `stripUnspeakable` 去掉「整句无汉字就丢」和逐词删英文两步，只剔地址（网址 / 盘符 / UNC / 相对路径 / 带扩展名文件名）与代码块；`queueSay` 额外提交 `display`，宿主 `sayDisplayJobs` 按当前句反查，气泡优先显示 `state.display` |
| 3 | 首句判定与持久化 | `done` 改为首句出现 `。！？!?；;` 才算说完（attempt 收尾兜底）；`lastReplyLead` 落盘 `last-reply-lead.txt`，重启后仍能拿到上一轮首句；`ANALYSIS_CAP` 6000 → 24000 |
| 4 | 开屏问候大标题换字 | `.fz3-copy-title`（含 `data-text` 倒影/光泽层）由 `HOLLOW DEEP DIVE SYSTEM` 改为 `START H.D.D.SYSTEM`；中文副标题「空 洞 深 潜 系 统」保持不动。新建对话页 hero 的英文标题仍为 `HOLLOW DEEP DIVE SYSTEM`（那是另一个表面） |
| 5 | 设置 → Fairy 分页空白 | `useTodoShow()` 返回布尔值却按数组解构，`FairySettingsInner` 抛错被设置外壳吞掉；改为 `const todoShowOn = useTodoShow()`（1 行）。引入版本 1.0.22，影响 1.0.22–1.1.1 |

## 验证

- `client.js` / `index.js` 与安装副本 SHA256 一致，`node --check` 全绿
- 离线用例：正文首句截取、英文保留、地址剔除但显示、代码块跳过、围栏块在首行时仍能取到散文句
- 在线用例：`POST /fairy-zzz/say {text, display}` → `GET /fairy-zzz/say` 的 `state.display` 含地址，`state.text` 不含

---

# 更新说明 · v1.1.0

- 基线：v1.0.23 · 日期：2026-11-23
- 定位：把 1.0.18 → 1.0.23 这一串改动收成一个里程碑版本；代码与 1.0.23 完全一致，只改版本号

## 里程碑里有什么

| 区块 | 内容 |
|---|---|
| 背景与性能 | 背景视频去掉实时滤镜、按主题懒建（任意时刻只解码一条），卡顿自愈 |
| 眼徽 | 64px dock、淡蓝外扩散阴影、角落印章层级取 1（正文聊天区的上一层） |
| 学习代办 | 「绳匠满级之路」并入皮肤：侧栏脚部卡片 + 设置页「学习代办」显隐开关，`dsh.learning-todo.v1` 数据原样沿用 |
| 语音 | 分析结束念分析结果（宿主 `GET /fairy-zzz/analysis`）、回复弹完念约 100 字总结；朗读前滤掉网址 / 路径 / 文件名 / 英文（只留 Fairy / HDD） |
| 插件介绍 | 中文置顶：`locale/zh.json` + `locale/en.json`，插件管理与设置页按界面语言读取 |

---
# 更新说明 · v1.0.23

- 基线：v1.0.22 · 日期：2026-11-23
- 改动文件：`locale/zh.json`（新增）、`locale/en.json`（新增）、`package.json`、`CHANGELOG.md`
- 触发：主人「插件主题介绍把中文置顶」

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 插件卡片的中文介绍置顶 | 新增 `locale/zh.json`：`meta.title` = Fairy Ⅲ · 绝区零 H.D.D 皮肤，`meta.description` 为中文功能说明；插件管理与设置页按界面语言读 `meta.title` / `meta.description`，中文界面下不再落到英文兜底 |
| 2 | 英文界面照旧 | `locale/en.json` 提供英文 title / description；`package.json` 的英文描述只当 npm 元数据 |
| 3 | 打包规则 | `exports` 加 `"./locale/*.json"`，`files` 加 `locale`；`pnpm pack` 打出的 tgz 里带两个语言文件 |

- 验证：用 `createRequire` 从 profile 解析 `dsh-fairy-zzz/locale/zh.json` 成功，title / description 均为中文；tgz 内含 `locale/`。

---
# 更新说明 · v1.0.22

- 基线：v1.0.21 · 日期：2026-11-23
- 改动文件：`client.js`、`package.json`、`CHANGELOG.md`、`README.md`
- 触发：主人「地址不念、英文不念」

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 地址不念 | 朗读前统一过滤：URL、盘符路径（`C:\…`）、UNC、unix 路径、带扩展名的文件名整段删掉 |
| 2 | 英文不念 | 整句没有中文的直接丢；句内英文词删掉，只保留 `Fairy` / `HDD`（`H.D.D` 的各种写法都算），数字与中文标点保留 |
| 3 | 一刀切在哪 | 过滤放在 `speakableText()`：自动朗读（分析段 + 总结段）和消息旁的朗读按钮共用同一把筛子 |
| 4 | 副作用 | 英文思考会被整段滤掉——分析那格若全是英文就没有声音，只剩中文总结；这正是主人要的 |

- 验证：用 8 组样本（含路径、URL、文件名、纯英文句、中英混排、纯中文）跑过滤，输出符合预期；`node --check` 通过。

---
# 更新说明 · v1.0.21

- 基线：v1.0.20 · 日期：2026-11-23
- 改动文件：`client.js`、`index.js`、`package.json`、`CHANGELOG.md`、`README.md`
- 触发：主人两条口径 ——「1. 在分析完成后，立刻朗读分析结果；2. 在回复弹完后，播放总结 100 字左右」

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 分析（思考）一结束就念 | 宿主新听 `agent/assistant-stream`：`reasoning-delta` 累积分析正文，第一条 `text-delta` 视为分析结束（`end` 帧兜底），新路由 `GET /fairy-zzz/analysis` 返回 `{ turn, text, done, doneAt }`；皮肤每 1.2s 轮询，一轮只念一次（按 `turn:doneAt` 去重），整段超长时从最后一句往前取 400 字 |
| 2 | 回复弹完念约 100 字总结 | 自动朗读收尾改成 `pickSummary()`：仍只用回复原文里的句子（结论句 + 结尾段），目标 100 字、超过 130 字在句末收口，不足 40 字才硬切 |
| 3 | 为什么要宿主半 | 浏览器里思考面板默认折叠，收起后正文根本不进 DOM —— 页面读不到分析，只能从宿主帧取，所以这次连 `index.js` 一起改 |
| 4 | 开关不变 | 两段都受「自动朗读回复」管辖；关掉则分析、总结都不出声，消息旁的朗读按钮仍念全文 |

- 注意：`index.js` 属于宿主半，**必须重启 DSH 才会挂上 `/fairy-zzz/analysis`**；`client.js` 刷新页面即可生效。
- 验证：两份文件 `node --check` 通过；界面上的实际节奏（分析念多久、总结是否够 100 字）要跑一轮对话确认。

---

# 更新说明 · v1.0.20

- 基线：v1.0.19 · 日期：2026-11-23
- 改动文件：`client.js`、`package.json`、`CHANGELOG.md`、`README.md`
- 触发：主人要求「把学习代办插件并入皮肤，增加 fairy 的设置打开代办的按钮」

## 这一版做了什么

| # | 内容 | 落地 |
|---|---|---|
| 1 | 本地插件「绳匠满级之路」并入皮肤 | 清单 store、侧栏脚部卡片、归档逻辑整段写进 `client.js`，注册座位 `sidebar.footer.action`（order 10）。原插件是 profile 里的 `@dsh-local/view-a46a312b-…`，已从 bundles 里移除；不再需要单独安装 |
| 2 | 卡片外观与行为照旧 | 标题仍是「绳匠满级之路」；表头钉在侧栏最下缘，抽屉从表头**上方**展开；展开时把视口边缘切成半行的那一行整行藏掉；侧栏右缘的拖拽把手线保持隐藏（只去线，拖拽保留） |
| 3 | 设置页新增「学习代办」行（显隐开关） | 和「显示眼徽」同款拨杆：**打开 = 侧栏脚部显示「绳匠满级之路」卡片，关闭 = 整块不显示**；偏好记在 `fairy.zzz.todo-show`，刷新后保持 |
| 4 | 弹窗方案按主人反馈撤掉 | 早前那版「打开代办」会弹出居中任务板；主人要的是「开关侧栏那张卡」，所以弹窗组件、样式与 `shell.overlay` 挂载整段删除，只留开关 |
| 5 | 数据沿用原键名 | `localStorage` 的 `dsh.learning-todo.v1`：以前记过的清单原样接过来，不迁移、不丢 |
| 6 | 深浅色都跟随皮肤 | 卡片边框用 `--fz3-edge*`，开关与设置行沿用 `fz3-set-*` 的深浅色覆盖 |

- 排查记录：上一版页面里卡片右侧那道「多出来的弧」，是皮肤卡片和原插件**同时注册同一个座位**、被 flex 挤到容器外只露出一条描边造成的；插件卸载后只有一张卡，弧消失。
- 验证：两份 `client.js` 都过 `node --check`；界面效果要在刷新后的页面上确认（侧栏卡片随开关出现 / 消失）。

---

# 更新说明 · v1.0.19

- 基线：v1.0.17 · 日期：2026-11-23
- 改动文件：`client.js`、`assets/zzz-logo-bg.mp4`、`assets/zzz-logo-bg-light.mp4`（新增）、`package.json`、`CHANGELOG.md`
- 触发：主人反馈「后面的背景偶尔会卡住，界面还能点」——旋转背景（ZZZ Logo 视频）偶发停顿

## 这一版修了什么

| # | 现象 | 根因 | 修法 |
|---|---|---|---|
| 1 | 整窗背景视频每帧套一次全屏滤镜，画面偶发掉帧 | `filter:brightness(.62) saturate(.95)` 挂在铺满整窗的 `<video>` 上，等于每帧多一次全屏滤镜 pass，还把视频踢出合成器直出路径 | 亮度/饱和是固定值 → 用 ffmpeg 烘进素材（`eq=saturation=0.95` + `lutrgb ×0.62`），运行时 CSS 只剩 `opacity:.38`，观感不变 |
| 2 | 深色下浅色那条背景视频在后台空转 | 浅色那条（`video.fz3-logo-video`，插在中间栏）被 `display:none` 藏起来，**CSS 藏起来不等于停解码器**；深色那条同理靠 `opacity:0` 藏 | **按主题懒建**：深色下浅色那条连元素都不创建，浅色下深色那条也不创建；切主题时进来的建、离开的 `pause → 摘 src → load() → remove()`，解码器与缓冲一起释放。全局任何时刻只有一条背景视频在解码 |
| 3 | 解码头偶发停滞后只能等下一次 loop 自己恢复 | 没人看 `currentTime` | `videobg-health` 每秒采样：一秒不动 → `play()`；连拉两次不动 → `load()` 重挂。诊断口 `window.__fz3Bg → { ticks, resets, reloads, theme, last }` |
| 4 | 浅色那条在运行时套 `invert(1)+multiply` | 同 #1，多一次全屏滤镜 | 新增 `assets/zzz-logo-bg-light.mp4`（`negate` 烘进素材），运行时只剩 `opacity:.3` + `mix-blend-mode:multiply` |
| 5 | 素材带音轨、moov 在 mdat 之后、10s 一循环 | 背景静音却还带一条音轨；未 faststart | 去音轨、`+faststart`、30s 长循环（10s 原片拼 3 遍，循环接缝实测 PSNR 49.3dB ≈ 一帧步进，无跳变）。**保持 1080p60**（主人要求 60fps，不再降帧率） |

实测依据（`zzz-diag/mp4frames.mjs` 直接解 stts/stss，不依赖 ffmpeg）：原片 600 帧 / 60fps / 每 18 帧一个关键帧 / 帧间隔 16.7ms 无异常 → 卡顿不在素材帧表里，源头在上面的渲染与解码侧。重压后两版均为 1800 帧 / 30s / 60fps / 帧间隔无异常；体积 2.9MB → 1.17MB（深）/ 3.83MB（浅）。

---

# 更新说明 · v1.0.17

- 基线：v1.0.11 · 日期：2026-11-23
- 改动文件：`client.js`、`index.js`、`tools/fairy-say.ps1`、`package.json`、`README.md`、`CHANGELOG.md`
- 覆盖范围：v1.0.12–v1.0.16 的本地迭代 + 本轮语音/朗读修复，一并发布

## 这一版修了什么

| # | 现象 | 根因 | 修法 |
|---|---|---|---|
| 1 | 念「H.D.D」断成 H / D / D，段间约 0.4 秒静音，整句发涩 | 合成端把缩写里的点当断句 | 队列脚本、宿主清洗、皮肤清洗三处统一 `H.D.D → HDD`；紧跟单词时补空格（`H.D.D.System → HDD System`），避免拼成 `HDDSystem`。实测 5.36s → **4.80s**（本来就写 HDD 的对照 4.98s） |
| 2 | 改 `voice-speed.txt` 无效：写 0.93，自动朗读仍是 0.72 | 宿主 spawn `fairy-say.ps1` 时**没传 `-Speed`**，脚本一直吃默认 0.72 | 宿主 spawn 补 `-Speed readSpeed()`；脚本在未显式传参时读 `voice-speed.txt`——**不重启 DSH 也立刻生效** |
| 3 | 结尾结论「读得很慢」、一顿一顿 | 结论按 22 字一段切，每两句一次合成间隙 | 结论/摘要改 80 字一段；速度默认取 `voice-speed.txt`（本次 0.93） |
| 4 | 自动朗读只念 50 字摘要；有时回复还没写完就开始念 | 消息挂载即朗读 + 50 字摘要口径 | 改为「运行行消失 + 正文 900ms 不再变化」才算写完，**写完立刻**念；内容只挑**结论句 + 结尾总结段**（关键词：结论 / 总结 / 总之 / 所以 / 因此） |
| 5 | 长回复被截断 | 皮肤清洗写死 `.slice(0,420)`；宿主 `MAX_CHARS=500` | 放宽到 4000 字；长文按句切段（≤380 字/段）入队 |
| 6 | 眼徽复位走成两段折线 | 皮肤 `DOCK_Y_RATIO=0.5` 与 `dsh-fairy-eye-tweak` 的 `52vh` 抢同一个坐标 | 只留皮肤一处 `0.52`，过渡回到一条直线 |
| 7 | 角落印章压不到文字上层；朗读气泡在队列播放时不弹 | 层叠高度不足；`/say` 状态轮询在合成阶段放弃过早 | 印章 `--fz3-corner-z` 提到 900，并加 `GET /fairy-zzz/stack` 诊断；状态轮询只要 `queued>0` 就不收手 |

## 念什么（1.0.17 口径）

- `AUTO_READ = true`、`AUTO_READ_FULL = false`：每条回复只念**结论句 + 结尾总结段**，总长兜底 600 字。
- 想整篇念：把 `client.js` 的 `AUTO_READ_FULL` 改 `true`（会按 380 字切段串行播放）。
- 语速：`voice-speed.txt` 写数字（0.6–1.4，默认 0.72），每次合成现读。

## 验证方式

```text
GET  /fairy-zzz/say   -> { ok, queued, script, lastError, state }
POST /fairy-zzz/say   -> { ok, queued, pid, chars, chunk }
GET  /fairy-zzz/stack -> 印章层叠诊断（客户端 place() 后回报）
```

- 语音：手动 `/say` 一句含 `H.D.D` 的文本，音频时长应接近同句写 `HDD` 的版本（≤0.2s 差）。
- 朗读：在回复结束后约 1 秒内应听到「结论句 + 结尾」，且没有整篇念。

## 需要重启

`/fairy-zzz/say` 的 `-Speed`、`MAX_CHARS` 属宿主侧，**重启 DSH 生效**；`tools/fairy-say.ps1` 与 `client.js` 改完刷新即用。

---

# 更新说明 · v1.0.11

- 基线：v1.0.10 · 日期：2026-11-23
- 改动文件：`index.js`、`tools/fairy-say.ps1`、`package.json`、`CHANGELOG.md`

## 这一版修了什么

| # | 现象 | 根因 | 修法 |
|---|---|---|---|
| 1 | 1.0.10 的 `POST /fairy-zzz/say` 返回 `{ok:true,queued:true}`，但**一声不出**，队列深度永远是 0 | 宿主用 `detached:true` + `stdio:'ignore'` + `windowsHide` 拉子进程：Windows 上 `DETACHED_PROCESS` 与 `CREATE_NO_WINDOW` 同时设置时 CreateProcess 直接失败；而代码没接 `'error'` 事件，于是 HTTP 照样回 ok，用户端一片安静 | 改成与 SAPI 兜底一致的可用形状：**不 detached** + `-WindowStyle Hidden` + `stdio:'ignore'`；接上 `'error'` 写 `cache/say.log`；`child.pid` 为空时直接回 500 |
| 2 | 排查时看不出子进程死在哪 | `/say` 只回队列深度 | `GET /fairy-zzz/say` 增加 `lastError`（`cache/say.log` 尾 3 行）；POST 回 `pid` |
| 3 | `requests/say-*.txt` 只增不减 | 宿主落盘、脚本读完不删 | 脚本读完 `say-*` 请求文件即删 |
| 4 | 队列整体不可用时仍然全程静音 | 没有降级路径 | 皮肤侧 `queueSay` 在路由 404/500 或请求异常时回退浏览器直出（`fallback:false` 可关）。队列正常时这条永不执行，不会重造回声 |

## 验证方式

```text
GET  /fairy-zzz/say          -> { ok, queued, script, lastError }
POST /fairy-zzz/say {text}   -> { ok, queued, pid, chars, chunk }
```

投递后 `queued` 应在 1~2 秒内变成 ≥1，然后随播报结束回到 0。

---

# 更新说明 · v1.0.10

- 基线：v1.0.9 · 日期：2026-11-23
- 改动文件：`client.js`、`index.js`、`README.md`、`package.json`

## 这一版改了什么

| # | 现象 | 修法 |
|---|---|---|
| 1 | 1.0.6 里「每条回复念一段」的内容彻底没声音：皮肤那侧自动朗读被关（`AUTO_READ = false`），替代的队列脚本又没有入口 | 新增 `POST /fairy-zzz/say { text, chunk }`：宿主把文本写成 UTF-8 文件并拉起 `tools/fairy-say.ps1`，**回复内容从此进队列**，与手动播报排同一条队 |
| 2 | 两条语音通路会叠音（03:30 的回声事故） | 皮肤不再用浏览器 `new Audio` 自动播；`autoRead` 改成把文本 POST 给 `/fairy-zzz/say`，全系统只有一个嗓子 |
| 3 | 排障时看不出「有没有人在排队」 | 新增 `GET /fairy-zzz/say` → `{ queued, script }`：队列深度 + 脚本是否在包里 |

## 念什么

- `AUTO_READ = true`，`AUTO_READ_FULL = false` → 每条回复念 **50 字摘要**、22 字切段（**1.0.6 的口径**）。
- 想让她念整条回复：把 `client.js` 里的 `AUTO_READ_FULL` 改成 `true`，一行。
- 每条消息右侧的「朗读」按钮仍是浏览器直出（手动、即时、可打断），不影响队列。

## 需要重启

`/fairy-zzz/say` 是宿主侧路由，**重启 DSH 才生效**；`tools/fairy-say.ps1` 本身改完即用。

---

# 更新说明 · v1.0.9

- 基线：v1.0.8 · 日期：2026-11-23
- 改动文件：`tools/fairy-say.ps1`（新增）、`index.js`、`package.json`、`README.md`

## 这一版修了什么

| # | 现象 | 根因 | 修法 |
|---|---|---|---|
| 1 | **Fairy 完全不自动播报了** | 1.0.7 为治「同一句话念两遍」把皮肤的自动朗读关掉（`AUTO_READ = false`），注释说正式播报改走 `tools\fairy-say.ps1` 的队列——但这个脚本从没进过包，仓库全历史也搜不到它 | 新增 `tools/fairy-say.ps1`：调本地引擎 `/tts` 合成 + `SoundPlayer` 播放，**跨进程 FIFO 队列**（`%USERPROFILE%\.dsh\storages\fairy-voice\queue.txt`，按 pid 清理死票据），`-NoWait` 交给后台进程播完，不阻塞会话 |
| 2 | 某些句子永远播静音 | SAPI 兜底在本机产出 46 字节空壳（只有 RIFF 头），旧的缓存判定是 `sizeOf > 0` 就算命中，于是空壳被永久拿来播 | 缓存门槛提到 `MIN_WAV_BYTES = 2048`；低于门槛的文件删掉重合成；SAPI 产不出音频时也删文件并报错，不再留下毒缓存 |

## 队列怎么用

```powershell
powershell -ExecutionPolicy Bypass -File tools\fairy-say.ps1 -Text "说这句话"
powershell -ExecutionPolicy Bypass -File tools\fairy-say.ps1 -TextFile reply.md        # 整篇，UTF-8
powershell -ExecutionPolicy Bypass -File tools\fairy-say.ps1 -TextFile reply.md -NoWait  # 后台播，立即返回
```

- 串行：多个调用按票据顺序排队，不会叠音（实测两个并发调用，第二个在第一个播完后才开始合成）
- 分句：默认 80 字一段，在句末/逗号处切
- 退出码：`0` 已播/已交给后台，`2` 引擎不可达，`3` 没内容，`4` 排队超时
- 临时 wav 播完即删，不依赖插件目录，`pnpm install` 清了 `cache/` 也不影响

## 需要补一句的地方

皮肤的自动朗读仍是关的（`AUTO_READ = false`），避免和队列双声。想让每条回复自动开口，
把调用 `fairy-say.ps1 -NoWait` 写进 agent 的人设或收尾流程；手动「朗读」按钮不受影响。

---

# 更新说明 · v1.0.8

- 基线：v1.0.7 · 日期：2026-11-23
- 改动文件：`client.js`、`package.json`

## 这一版改了什么

| # | 现象 | 修法 |
|---|---|---|
| 1 | 右下角 NOW LOADING 印章**播放时**是 92% 不透明，黑字压在浅底上太实，动画一跑就抢视线 | 播放态降到 **72%**；定格态仍是 55%，两档都改成 CSS 变量 `--fz3-corner-opacity` / `--fz3-corner-opacity-paused`，改一行即生效 |

想更淡：把 `--fz3-corner-opacity` 调到 `.6` 左右；再低就开始糊了。

---

# 更新说明 · v1.0.7

- 基线：v1.0.6（仓库 `main`，commit `ad603ee`）
- 日期：2026-11-23
- 改动文件：`client.js`（+2279 / −2260 行）、`fonts/README.md`（+21 行）、`package.json`（1.0.6 → 1.0.7）
- 性质：纯浏览器端皮肤改动，无新增依赖、无构建产物

---

## 一、这一版修了什么

| # | 现象 | 根因 | 修法 |
|---|---|---|---|
| 1 | 浅色模式开屏问候的背景**糊不起来**，仍是干净渐变 | 磨砂靠 `backdrop-filter` 糊「背后的东西」，浅色背后是纯色渐变，糊白还是白；`.fz3-veil` 又只有 CSS、没有 DOM 节点 | `.fz3-hero` 自绘浅色渐变色块 + `blur(30px)`，`inset:-8%` 防边缘白边 |
| 2 | 浅色背景仍是宿主那只「翻越鲸鱼」，想要深色那只 ZZZ | 浅色分支没接管背景图 | 隐藏 `canvas[data-home-whale]`；把 `assets/zzz-logo-bg.mp4` 插进中间栏，`invert(1) + multiply + opacity .3`；中间栏补 `position:relative; isolation:isolate` 稳住负 z-index |
| 3 | 浅色正文与气泡文字偏深（#666） | 灰阶表里正文档位写成了中灰 | `--ct-body`、`--dsw-alias-label-primary/secondary`、气泡文字 → **#999999**；深色正文 `#9a9a9a` → **#B0B0B0** |
| 4 | 设置页那张「主题校验」卡片多余 | 旧 UI 残留 | 删掉 `.fz3-theme-status` 整套 CSS、报告订阅与重校验逻辑（自检函数保留，供内部用） |
| 5 | 皮肤偷写 `cache/greet.log` 的 `FZBADGE` 行 | 11-22 排障时的临时诊断代码 | 整段删除，`place()` 恢复无参调用 |
| 6 | 中文界面没走绝区零字体，字形仍是雅黑 | 系统里没装 `SDK_*` 四款字体，字体栈整条回退 | 字体不进包（版权），改为在 `fonts/README.md` 写清族名、游戏目录来源与 `install-zzz-fonts.ps1` 的安装/卸载方式 |

## 二、新增

- **浅色专用 ZZZ 背景视频**：`/fairy-zzz/assets/zzz-logo-bg.mp4` 插进中间栏（文字区域）内，不再是整窗固定层，滚动手感不变；宿主鲸鱼 `canvas[data-home-whale]` 在浅色下隐藏。
- **角落印章层叠变量** `--fz3-corner-z`（默认 `30`）：右下角 NOW LOADING 邦布印章压得住正文、任务条与输入卡片，又压不住宿主菜单与弹层。想调只改这一行，不必重打包。
- **`fonts/README.md` 补「本机来源」段**：四款字体的族名对照（`SDK_SC_Web / SDK_TW_Web / SDK_JP_Web / SDK_US_Web`）、游戏目录路径、校验与卸载命令。

## 三、升级方式

**A. 覆盖（最省事）**：换掉 `node_modules/dsh-fairy-zzz/client.js` → 刷新页面即生效，不用重启 DSH。

**B. 装包**：`plugins/dsh-fairy-zzz-1.0.7.tgz` 走 profile 的 `dsh.profile.bundles`，重装后重启。

**C. 本地 tgz（自持版本）**：把附件 `dsh-fairy-zzz-1.0.7.tgz` 放到 `%USERPROFILE%\.dsh\plugins\`，
profile 依赖写 `file:` 指向它，再 `pnpm install --no-frozen-lockfile` —— lockfile 会记住 tgz 的
integrity，以后重装安全。**不要**再手改 `node_modules` 里的 `client.js`：`pnpm install` 会按 tgz
整份还原，手改会蒸发且 lockfile 停在旧版本。眼徽补丁 `dsh-fairy-eye-tweak-1.0.1.tgz` 同理，
两者都挂在本仓库的 Release 上。

**字体（可选，单独一步）**：

```powershell
powershell -ExecutionPolicy Bypass -File .\install-zzz-fonts.ps1 `
  -Source "D:\ZenlessZoneZero Game\ZenlessZoneZero_Data\StreamingAssets\MiHoYoSDKRes\HttpServerResources\font"
# 卸载：加 -Uninstall
```

装完刷新页面，`F12 → getComputedStyle(document.body).fontFamily` 里应能看到 `SDK_SC_Web` 排在最前。

## 四、已知限制

- **字体不随仓库分发**：`SDK_*` 四款字体的权利归发行方，仓库只提供安装脚本与说明，请仅在本机自用。
- `zh-cn.ttf` 覆盖 6813 个汉字（≈ GB2312 全集），生僻字仍会回落到 `Microsoft YaHei UI`，属预期回退，不是缺字。
- 层叠变量默认 `30` 是「高于正文/任务条/输入卡片、低于菜单弹层」的中间值；宿主若哪天调整了菜单层级，改 `--fz3-corner-z` 即可，不必动 JS。
- 浅色与深色两套配色都只在 `html[data-fz3-theme]` 上生效，宿主结构类名（`_centerCol` / `_sidebarCol` / `_newSession` 等）一旦改名，浅色接管会失效——这属于已知的上游耦合。

## 五、校验

```text
client.js   sha256 见本页末尾与本仓库 CHANGELOG 的 Release 附件
```

---

## English summary

v1.0.7 is a light-mode pass over the v1.0.6 skin: the greeting now gets a real frosted backdrop (self-drawn gradient + `blur(30px)`), the host's whale canvas is replaced by the ZZZ logo video inside the center column, body/bubble text moves to `#999999` in light mode and `#B0B0B0` in dark, the leftover "theme check" card and the `FZBADGE` debug logger are removed, and the corner NOW LOADING stamp gains a `--fz3-corner-z` variable (default `30`) so it sits above content but under host menus. Fonts are still not shipped — `fonts/README.md` documents the four `SDK_*` families and `install-zzz-fonts.ps1` installs them per-user.
