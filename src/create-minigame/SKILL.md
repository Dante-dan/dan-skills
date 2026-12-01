---
name: create-minigame
description: 从零创建或优化微信小游戏（兼容 Web 调试、抖音小游戏、小红书小工具）的全栈工程与冷启动增长模板。沉淀自《视差之幕》与《绒豆工坊》实战：UNIX 单源码多端架构、零服务器单机合规、点开直达关卡的群挑战分享系统、通关页「添加到我的小程序」引导卡、We分析首关漏斗埋点、群排行演进路径、搜一搜优化与 15 秒真机高光营销流水线。当用户说「创建小游戏」「新建微信小游戏」「优化小游戏留存/分享」「做个小游戏模板」「create minigame」时使用。
---

# create-minigame — 微信小游戏全栈架构与冷启动增长模板

本 Skill 沉淀自《视差之幕》（3D WebGL 空间解谜）与《绒豆工坊》（2D Canvas + 物理手作解谜）两款上线微信小游戏的共性工程架构与冷启动增长实战，既可用于**从零脚手架搭建新小游戏**，也可用于**给现有小游戏补齐分享裂变、留存引导、We分析漏斗与上线流水线**。

---

## 一、核心原则（UNIX 哲学 + 微信冷启动 ROI 排序）

### 工程四原则
1. **单源码多端隔离**：`src/` 为唯一源码，Web 调试（`web/game.js`）与微信小游戏（`wechat/js/bundle.js`，可扩展 `douyin/`）通过唯一的 `src/platform.js` 隔离平台 API，严禁在业务场景里散落 `typeof wx !== 'undefined'`。
2. **纯函数内核与渲染解耦**：`src/core/` 零渲染依赖，所有关卡规则、物理稳态、求解器均为纯函数；新增或修改任何关卡必须先过自动化验算脚本（`tools/test-levels.js`）。
3. **离线冒烟先行**：每次构建必须通过 `node tools/wx-smoke.cjs`（在 Node 中模拟 `wx` 运行环境跑完核心场景、分享、广告、埋点、字体降级，0 报错再上传）。
4. **纯单机合规基线**：默认不发自建 HTTP 请求、不配置服务器域名，埋点走官方 `wx.reportEvent`（We分析），分享走 `wx.shareAppMessage` / `wx.showShareImageMenu`。

### 冷启动增长优先级（按投入产出比排序）
> **铁律**：先别花钱买量，也**先别急着开「新游种子」**。官方新游种子每款游戏只有 1 次机会（且窗口可能短至 1 天），务必等前三关打磨完毕、首关漏斗健康后再开。

1. **打磨前三关**：前 3 关决定留存生死——首关 30 秒内让玩家理解核心操作并产生爽感；前 3 关**禁止弹全屏插屏广告**；新手提示停留足够久且不遮挡操作区。
2. **接入 We分析首关漏斗**：至少埋好 `game_enter → level_1_start → level_1_complete`（外加 `level_start` / `level_complete` / `share_action` / `share_open` / `fav_guide`），第一时间看出玩家卡在哪一关。
3. **重做分享卡片（直达关卡 + 群挑战钩子 + 零诱导分享）**：点开卡片直接进入对应关卡，文案采用群比拼钩子（如「本群第 3，来超我」），**绝不把分享设成继续玩的前提**。完整模板见 [references/share-playbook.md](references/share-playbook.md)。
4. **通关页加「添加到我的小程序」引导卡**：前 3 关通关时在右上角指向微信 `···` 胶囊，最多展示 3 次、轻点即关、绝不遮挡主按钮。
5. **用群排行代替空的好友榜**：单机阶段先开启 `withShareTicket: true` 并捕获 `shareTicket`，**绝不展示空荡荡的好友榜**；待完成**小程序备案并切为联网模式**后，再开启 `openDataContext` + `wx.getGroupCloudStorage` 接入真实群排行。
6. **补齐搜一搜**：游戏简介明确写入高搜索品类词（如「3D 解谜 / 空间解谜」「拆毛线 / 拼豆 / 解压」），配 650×250 合规封面图（无违禁词、无外部二维码）。
7. **视频号 & 小红书 15 秒真机高光**：剪出 15 秒竖版 9:16 纯实机高光，文案极简去硬广，只写「`微信搜：<游戏名>`」。

---

## 二、标准项目目录结构

创建新小游戏时，直接按以下结构生成：

```text
<game-repo>/
├── package.json              # build / test / fortify 脚本（esbuild + bun/node）
├── src/
│   ├── main.js               # 入口：解析启动参数（?lv= / ?mode=&lv=）、上报 game_enter、绑定 onShow 热跳转
│   ├── app.js                # 主循环、场景切换、浮层管理、onShow/onHide 生命周期
│   ├── platform.js           # 唯一平台适配层（Canvas、触摸、音频、存储、shareTicket、动态分享提供者）
│   ├── save.js               # 本地存档（进度、星级、引导状态、playerId）
│   ├── analytics.js          # We分析（wx.reportEvent）单机埋点封装（含首关漏斗）
│   ├── share.js              # 群挑战直达分享、晒图/朋友圈、卡关求助、URL 参数解析
│   ├── favGuide.js           # 通关页「添加到我的小程序」引导卡（指向右上角 ··· 胶囊）
│   ├── ads.js                # 激励视频（按需）+ 结算页原生模板（20:7）+ 关间插屏（新手前 3 关豁免）
│   ├── gameclub.js           # 微信游戏圈入口与发帖（可选）
│   ├── recorder.js           # 对局录屏与视频号挂载分享（可选）
│   ├── ui.js                 # 轻量 Canvas UI 组件（Button / UILayer / 圆角卡片）
│   ├── core/                 # 纯函数规则、关卡数据与求解器（零渲染依赖）
│   └── scenes/               # home.js / select.js / play.js
├── web/                      # Web 调试与自动化截图/录屏宿主
│   ├── index.html
│   └── game.js               # esbuild 产物
├── wechat/                   # 微信小游戏工程目录
│   ├── game.js               # 仅一行 require('./js/bundle.js')
│   ├── game.json             # deviceOrientation / showStatusBar
│   ├── project.config.json   # appid / es6:false / enhance:false / minified:false
│   └── js/bundle.js          # esbuild 产物（target: es2017）
├── tools/
│   ├── build.js              # esbuild 同时打包 web/game.js 与 wechat/js/bundle.js
│   ├── test-levels.js        # 关卡可解性与难度校验
│   ├── wx-smoke.cjs          # Node 下微信桩环境冒烟测试
│   └── fortify.mjs           # （可选）微信小游戏代码加固 -> .dist/wechat
├── docs/
│   └── WE_ANALYTICS_EVENTS.md # We分析后台元事件配置表 + 搜一搜文案 + 群排行升级说明
└── marketing/
    ├── wechat/               # cover-650x250.jpg、竖版/横版图、推广视频
    └── social/               # highlight-15s.mp4、highlight-15s-cover.jpg、视频号/小红书去硬广文案
```

---

## 三、核心模块实现规范（可直接复用模板）

### 1. 分享与直达关卡（重点模块）
详细代码模板与避坑清单见 **[references/share-playbook.md](references/share-playbook.md)**，核心包含：
- **双通道分享**：
  - `challengeShare`（主按钮「挑战群友」）：调 `wx.shareAppMessage({ title, query: "lv=<idx>&from=challenge&ops=<ops>", imageUrl })`，5:4 封面图（500×400），文案如 `「关名」我 2 步过关，本群第 1，来超我`。
  - `shareImage`（次按钮「晒图 / 朋友圈」）：调 `wx.showShareImageMenu({ path, needShowEntrance: true })`，无需相册权限即可发好友/朋友圈/设状态。
- **冷启动 + 热启动双端直达**：`main.js` 同时处理 `platform.launchOptions().query` 和 `platform.onShow(res)`，点开分享卡直接进入 `play` 场景对应关卡，不受常规解锁门槛卡住。
- **右上角 `···` 动态跟随**：`platform.setShareProvider(() => ...)`，在任意关卡点右上角转发也会带上当前关 `lv=` 参数。
- **合规红线**：分享绝不作为继续游玩/解锁/复活的前提；不设「分享得奖励」；不伪造系统弹窗。

### 2. 通关页「添加到我的小程序」引导卡（`src/favGuide.js`）
- 触发条件：仅微信小游戏环境（Web 支持 `?guide=fav` 预览）、前 3 关通关结算页、累计展示 `< 3` 次且未被关闭。
- 定位：紧贴 `platform.capsule.bottom + 12` 右对齐，顶部小三角精准指向胶囊左侧 `···` 按钮（`cap.left + cap.width * 0.28`）。
- 交互：轻点卡片或 `×` 立即永久关闭，上报 `analytics.favGuide({ action: 'show' | 'dismiss', level })`。

### 3. We分析首关漏斗埋点（`src/analytics.js`）
所有事件 ID 严格 `snake_case`，参数清洗为纯 String/Number（Boolean 自动转 0/1）：
- `game_enter`：`{ scene_id, from_share, entry_level, has_share_ticket, is_new }`
- `level_1_start`：`{ from_share, mode? }`
- `level_1_complete`：`{ stars, ops/steps, elapsed_s, used_hint, is_first, mode? }`
- `level_start` / `level_complete` / `level_retry` / `level_fail`
- `share_action` / `share_open` / `fav_guide`

### 4. 群排行准备与演进路径
- **单机期**：`initWx()` 调用 `wx.showShareMenu({ withShareTicket: true, menus: ['shareAppMessage', 'shareTimeline'] })` 与 `wx.updateShareMenu({ withShareTicket: true })`，并在 `launchOptions()` 与 `onShow()` 中保存 `shareTicket`。**不要放空的好友榜入口**。
- **联网期（完成小程序备案 + 切联网后）**：在 `wechat/game.json` 添加 `"openDataContext": "openDataContext"`，通关时 `wx.setUserCloudStorage` 上报成绩，收到 `shareTicket` 时向开放数据域 `postMessage({ type: 'groupRank', shareTicket })` 调用 `wx.getGroupCloudStorage` 绘制群排行。

---

## 四、构建、冒烟、加固与提审流水线

1. **构建与校验**：
   ```bash
   bun run build && bun run test
   ```
   - `esbuild` 务必指定 `target: 'es2017'`，且 `wechat/project.config.json` 中 `es6: false`、`enhance: false`、`minified: false`，避免微信开发者工具二次 Babel 导致体验版启动卡死。
2. **代码加固（如已接入）**：
   ```bash
   bun run fortify   # 输出到 .dist/wechat
   ```
3. **CLI 上传体验版**：
   ```bash
   /Applications/wechatwebdevtools.app/Contents/MacOS/cli upload \
     --project ./wechat \            # 若启用加固则填 ./.dist/wechat
     --version 1.0.0 \
     --desc "版本更新说明" \
     --port <IDE端口>
   ```
4. **MP 后台提审与配置**：
   - 版本管理：确认最新版为体验版 → 提交审核。**版本更新说明必须从玩家视角撰写**（只写玩法/体验改进，绝不出现埋点、We分析、引导卡等内部运营术语）。
   - 搜一搜：基本信息填入含核心品类词的简介，运营素材管理上传 650×250 封面与推广图/视频。
   - We分析：在「数据管理 → 元事件」创建 `game_enter`、`level_1_start`、`level_1_complete`，用「上报测试」验证 1 局数据。
5. **15 秒高光视频生成（ffmpeg）**：
   ```bash
   ffmpeg -y -i raw-gameplay.mp4 -t 15 \
     -vf "scale=1080:1920:force_original_aspect_ratio=decrease,pad=1080:1920:(ow-iw)/2:(oh-ih)/2,fade=t=out:st=14.5:d=0.5" \
     -af "afade=t=out:st=14.4:d=0.6" \
     -c:v libx264 -profile:v high -pix_fmt yuv420p -crf 23 -movflags +faststart \
     -c:a aac -b:a 128k marketing/social/highlight-15s.mp4
   ```
   视频号与小红书发布文案统一极简去硬广：`微信搜：<游戏名>`。

---

## 五、执行工作流

当用户请求创建新小游戏或改造现有小游戏时，按以下顺序推进：
1. **判断场景**：新建项目 → 生成标准骨架（含 `platform.js`、`analytics.js`、`share.js`、`favGuide.js`、`wx-smoke.cjs`）；优化老项目 → 逐项审计上述 7 条增长清单并补齐缺失项。
2. **优先落盘代码与测试**：改完后必须跑通 `build` + 关卡校验 + `wx-smoke.cjs`，零报错。
3. **补齐文档与营销资产**：生成/更新 `docs/WE_ANALYTICS_EVENTS.md` 与 `marketing/social/`（15s 高光视频 + 封面 + 去硬广文案 + 搜一搜简介）。
4. **交付上线**：提交并 push 到 `main` → CLI 上传体验版 →（如需要）在 MP 后台提审与配置。
