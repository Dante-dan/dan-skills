# 微信小游戏分享系统与冷启动模板（可直接复用）

本参考文档沉淀自《视差之幕》与《绒豆工坊》的实战代码，重点覆盖**分享卡片直达关卡、群挑战文案、5:4 封面裁切、右上角菜单动态分享、通关页添加小程序引导卡、We分析首关漏斗**以及**微信运营规范合规红线**。

---

## 一、微信分享合规红线（2.5.1 运营规范）

1. **绝不诱导分享**：分享按钮永远是纯可选操作，绝不能把「分享给好友/群」设为继续下一关、复活、解锁关卡或领核心道具的前提。
2. **绝不假装系统弹窗**：不要伪造微信官方提示框或虚构中奖/红包。
3. **分享即直达**：玩家点开聊天里的分享卡片，必须**直接进入对应关卡**（即使该玩家平时还没解锁到那一关，也允许作为挑战关直接试玩），绝不能点开后只停在首页。
4. **不展示空好友榜**：纯单机阶段（未完成小程序备案与联网改造前）不要放空荡荡的好友排行榜；先用 `withShareTicket: true` + 群挑战文案打通群裂变，等备案联网后再接入开放数据域 `wx.getGroupCloudStorage`。

---

## 二、平台层模板：`src/platform.js`（关键片段）

```js
let shareTicket = '', shareProvider = null;

function initWxShare(mg) {
  try {
    const lo = mg.getLaunchOptionsSync ? mg.getLaunchOptionsSync() : null;
    if (lo && lo.shareTicket) shareTicket = lo.shareTicket;
  } catch (e) {}
  try {
    mg.showShareMenu && mg.showShareMenu({
      withShareTicket: true,
      menus: ['shareAppMessage', 'shareTimeline'],
    });
    mg.updateShareMenu && mg.updateShareMenu({ withShareTicket: true });
    mg.onShareAppMessage && mg.onShareAppMessage(() => {
      const custom = typeof shareProvider === 'function' ? shareProvider() : null;
      return custom || { title: '一句话描述核心玩法' };
    });
    mg.onShareTimeline && mg.onShareTimeline(() => ({ title: '游戏名：核心品类关键词' }));
  } catch (e) {}
}

// 暴露给业务层：
// platform.launchOptions() -> { query, scene, shareTicket }
// platform.shareTicket     -> string
// platform.setShareProvider(fn)
// platform.onShow(res => ...) -> 自动刷新 shareTicket
```

---

## 三、分享模块模板：`src/share.js`

### 1. 群挑战直达卡片（`wx.shareAppMessage`）
- **封面尺寸**：严格输出 **5:4（500×400）**，避免微信聊天气泡裁切变形。
- **Query 格式**：
  - 单模式游戏：`lv=<0-based index>&from=challenge&ops=<ops>&stars=<stars>`
  - 多模式游戏：`mode=<yarn|bead|puzzle>&lv=<0-based index>&from=challenge`
- **群挑战文案模板**：
  - 3 星 / 最优解：`「<关名>」我只用 <ops> 步过关，本群第 1，来超我`
  - 常规通关：`「<关名>」本群第 3，来超我`
  - 卡关求助：`「<关名>」这关我卡住了，点开直接帮我试试？`（`from=help`）

```js
export function challengeShare({ levelIndex, levelName, ops = 0, stars = 3, coverCanvas }) {
  const rank = stars >= 3 ? 1 : stars === 2 ? 2 : 3;
  const title = ops > 0
    ? `「${levelName}」我只用 ${ops} 步过关，本群第 ${rank}，来超我`
    : `「${levelName}」本群第 ${rank}，来超我`;
  const query = `lv=${levelIndex}&from=challenge&ops=${ops}&stars=${stars}`;
  let imageUrl = '';
  try {
    if (coverCanvas) imageUrl = coverCanvas.toTempFilePathSync({ destWidth: 500, destHeight: 400 });
  } catch (e) {}
  if (platform.isWx) {
    wx.shareAppMessage({ title, query, ...(imageUrl ? { imageUrl } : {}) });
  }
}
```

### 2. 晒图 / 朋友圈 / 设状态（`wx.showShareImageMenu`）
- 单机小游戏**无需申请相册权限**，直接调 `wx.showShareImageMenu({ path, needShowEntrance: true })`，玩家可自由选择发好友、发朋友圈、收藏或设为微信状态。
- 朋友圈图片不能放普通网页二维码，但**允许放官方小游戏码**。

### 3. 启动参数解析与冷/热启动直达（`src/main.js`）
```js
export function parseShareLaunch(q, maxLevels) {
  if (!q || q.lv == null || q.lv === '') return null;
  const i = Number(q.lv);
  if (!Number.isInteger(i) || i < 0 || i >= maxLevels) return null;
  return {
    i,
    ops: Math.max(0, Number(q.ops) | 0),
    stars: Math.max(0, Math.min(3, Number(q.stars) | 0)),
    from: typeof q.from === 'string' ? q.from.slice(0, 24) : 'share',
  };
}

// 冷启动（boot）
const launch = platform.launchOptions();
const hit = parseShareLaunch(launch.query, LEVEL_COUNT);
analytics.gameEnter({
  sceneId: launch.scene || 0,
  fromShare: !!hit,
  entryLevel: hit ? hit.i + 1 : 0,
  hasShareTicket: !!launch.shareTicket,
  isNew: isNewPlayer(),
});
if (hit) {
  analytics.shareOpen({ channel: hit.from, level: hit.i + 1, hasShareTicket: !!launch.shareTicket });
  app.go('play', { index: hit.i, fromShare: true, challengeOps: hit.ops }, { instant: true });
}

// 热启动（onShow）
app.onShareShow = (res) => {
  const next = parseShareLaunch(res && res.query, LEVEL_COUNT);
  if (!next) return;
  analytics.shareOpen({ channel: next.from, level: next.i + 1, hasShareTicket: !!(res && res.shareTicket) });
  app.sheet = null;
  app.go('play', { index: next.i, fromShare: true, challengeOps: next.ops });
};
```

---

## 四、通关页「添加到我的小程序」引导卡模板（`src/favGuide.js`）

设计要点：
- **时机**：仅在前 3 关通关结算页出现，避免首屏打扰，抓牢玩家刚通关时的正向情绪。
- **频控**：本地存档记录 `{ shows, dismissed }`，最多展示 3 次，用户点一次关闭后永久不再打扰。
- **定位**：读取 `platform.capsule`（`wx.getMenuButtonBoundingClientRect()`），卡片顶边落在 `capsule.bottom + 12`，箭头横坐标对准 `capsule.left + capsule.width * 0.28`（即 `···` 按钮正下方）。
- **文案**：主行 `点右上角 ··· 添加到我的小程序`，副行 `下次微信下拉直接接着玩`。

---

## 五、We分析首关漏斗最小集（`src/analytics.js`）

在 We分析「数据管理 → 元事件」优先建好这 3 个事件，即可直接建出首关转化漏斗：

| 漏斗步骤 | `eventId` | 关键属性 | 决策意义 |
|---|---|---|---|
| 1. 进入游戏 | `game_enter` | `scene_id`, `from_share`, `entry_level`, `has_share_ticket`, `is_new` | 区分搜索、种子、分享来源 |
| 2. 开始第 1 关 | `level_1_start` | `from_share`, `mode` | 检查首页是否把人挡在了门外 |
| 3. 通关第 1 关 | `level_1_complete` | `stars`, `ops`/`steps`, `elapsed_s`, `used_hint` | 判断首关是否足够顺滑，决定能否开「新游种子」 |

---

## 六、群排行升级路径（完成小程序备案 + 联网后）

1. 在 `wechat/game.json` 增加：
   ```json
   "openDataContext": "openDataContext"
   ```
2. 通关时把玩家最好成绩写入微信托管云存储：
   ```js
   wx.setUserCloudStorage({
     KVDataList: [{ key: 'cleared', value: String(totalCleared) }],
   });
   ```
3. 当 `platform.shareTicket` 非空时，在结算页或首页提供「本群排行」入口，向开放数据域发送 `shareTicket`，由子域调用 `wx.getGroupCloudStorage({ shareTicket, keyList: ['cleared'] })` 渲染群榜。
