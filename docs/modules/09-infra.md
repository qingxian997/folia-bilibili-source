# 09 · 基础设施（`store` / `memoCache` / `asar` / `update` / `link`）

## `lib/store.cjs`（101 行，主进程）

### 职责

Cookie 落在哪。三级顺序：

```text
1. 宿主的 secret 设置字段（加密存储）
2. 模组自己的数据文件（明文，兜底）
3. 内存
```

### 导出

| 导出 | 作用 |
| --- | --- |
| `createCookieStore(api, options)` | 返回 `{ read, write, clear }` |

### 为什么不能只用数据文件

`filesystem.data` 是明文的，`SESSDATA` 等于账号密码。

### 为什么要回读校验

宿主有些版本的 `secrets.set` 是**静默 no-op**（字段被当成未知类型丢掉），
只看「没抛异常」会以为存上了，重启就掉登录。所以写完必须读回来比对。

### 已知坑

- 宿主版本差异：`secrets` 在某些版本不认 `type: 'secret'`，写在 `mod.json` 里要
  确保字段声明正确，否则会静默失败。
- 切换账号时先 `clear()` 再写，否则旧 `buvid3` 会带进新会话。

### 测试

`test/store.test.mjs`。

---

## `lib/memoCache.cjs`（34 行，主进程）

### 职责

主进程「短期记忆」的写入规则。

宿主的墙一刷新就会连着问好几次同一件事，每次都真打 bilibili 既慢又容易吃 `-412`。
但 key 里带着搜索词、收藏夹分页和字幕 id，一个开着的窗口能攒下几百上千条，
值往往是整页歌曲数组（每首带封面 URL）。

0.9.0 之前只有 `clearCache` 兜底，等于没有上限。现在写入时先入先出。

### 导出

| 导出 | 作用 |
| --- | --- |
| `MEMO_MAX` | 上限条数 |
| `remember(map, key, value, max = MEMO_MAX)` | 写入并压制上限 |

### 要点

- 超上限丢**最旧**的（Map 迭代顺序即插入顺序），不是随机。
- 只缓存「成功结果」。失败不要写进去，否则一次风控会毒化半小时。
- 值如果很大（整页歌曲），考虑只缓存 id 列表。

### 测试

`test/memoCache.test.mjs`。

---

## `lib/asar.cjs`（44 行，主进程）

### 职责

按格式直接读 Electron asar：16 字节头，offset 12 起是 uint32 的 JSON 长度，
紧跟着目录树。

不用 Electron 的 `fs` 补丁，因为模组主进程不一定跑在那样的环境里；
纯 Node 也能用，所以测试可跑。

### 导出

| 导出 | 作用 |
| --- | --- |
| `readAsarIndex(archive)` | 读目录树 |
| `listAsarDir(archive, segments)` | 列某个目录下的文件 |

### 用途

歌词源注册的兜底：入口 chunk 文本里找不到 `loginDiagnosticReport-*.js` 时，
直接用 `listAsarDir` 在 `assets` 目录里按文件名找。

### 测试

`test/asar.test.mjs`。

---

## 更新：交给宿主模组市场（2.1.0 起）

`lib/update.cjs` 和 `lib/afterInstall.mjs` 已删除，`update.*` RPC 也一并移除。

Folia 0.8.4 的模组市场（`electron/modSystem/market.cjs`）读 folium-compound 的
`catalog.json`。Awesome-Folia 条目带 `download`：

```js
{ url: 'https://github.com/<owner>/<repo>/releases/download/<tag>/<id>-<version>.zip',
  version, sha256, size }
```

市场只认「仓库 Release 资产 + 目录钉住的 size / sha256」，下载后交给
`zipInstall` 的 `expect: { id, version, unsigned: true }` 安装。装完照例是 disabled，
由用户在模组管理里确认信任。

模组自己下载 zip 会绕过这套校验，所以在 2.1.0 删掉；界面上只留一句「去市场更新」。

### 为什么不再自己装

- 目录里钉了 size 和 sha256，市场下载的是同一份包，不必重复校验逻辑
- 自带更新要访问 `api.github.com`，受限网络下经常失败（本机实测过）
- 两条更新路径会让用户看到两套「有新版本」提示

## `lib/link.mjs`（44 行）

### 职责

把用户粘进输入框的东西认成「某个人的收藏夹列表」或「某一个收藏夹」。

### 导出

| 导出 | 作用 |
| --- | --- |
| `parseFavInput(raw)` | → `{ kind: 'user' \| 'fav', ... }` 或 null |

### 认得的形态

```text
https://space.bilibili.com/2267573/favlist?fid=63692673&ftype=create
https://www.bilibili.com/medialist/detail/ml63692673
@fav/63692673
2267573          （纯数字按 UID 处理）
```

### 已知坑

UID 和 media_id 都是数字，无法自动分辨，所以 media_id 必须用链接或 `@fav/` 前缀。

### 测试

`test/link.test.mjs`。
