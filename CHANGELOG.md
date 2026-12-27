# CHANGELOG

## v0.3.0 — 2026-12-28

适配 DeepSeek Harness 0.4.0-rc.1。

### 修复

- **工作区目录读取**：0.4.0-alpha.1 起 `Workspace.path` 和 `Workspace.status()` 被移除
  （工作区改为拥有一个环境，目录在默认环境的资源里）。`/api/sessions` 的分组改用
  `registry.environments.mainDirectory(workspace.defaultEnvironmentId)` 取主目录，
  再用 `fs.statSync` 判断目录是否缺失；旧版本（0.2/0.3）仍回退到 `workspace.path`。
- **版本声明**：`engines.dsh`（以及 `@deepseek-ai/dsh-llm` peer）追加
  `|| >=0.4.0-rc.1 <0.5.0-0`，同时继续支持 0.2.x / 0.3.x。
- **客户端配置改为同步引用**：DSH 0.4 起传给客户端插件的 `config` 是同步引用 Proxy，
  任意字段访问都会返回带 `get()` 的对象（即使未配置）。原先 `config.clientPollMs` 被当成数字，
  `Math.max(800, 对象)` 得到 `NaN`，`setInterval` 退化成 0ms 空转（实测约 250 次/秒的
  `client-alive` 请求）。现在先解包引用再取 `clientPollMs` 与 `server.clientHost`/`server.port`，
  非法值回退 2000ms。
- **HMR 重新加载**：0.4 的 HMR 在 invalidate 后会重新执行客户端 bundle，原来的
  `window.__dshPhonephotoClientRegistered` 全局自锁会让重载后的模块无法重新注册。
  改为启动队列去重 + `load` 抛重复注册错误时只告警；`apply` 也改为可重复调用（先清旧定时器、
  每次 apply 独立的清理函数）。
- `tick` 读取 `ctx.get("conversation")` 加了 try/catch，避免 0.4 受限上下文抛错时中断轮询。

### 说明

- 0.4.0-rc.1 上逐项核对过插件用到的宿主接口：`sessionController.list`、
  `sessionTitle.get`、`ctx.sessions.get`、`agents.get`/`agents.resume`、
  `agent.inject`/`steer`/`followup`、`attachments.saveImages`、`createUserMessage`、
  `webServer.register`，以及客户端的 `settings.section` 槽位与
  `window.__ModuleLoader__.load`，均无破坏性变更。

## v0.2.0 — 2026-12-14

适配 DeepSeek Harness 0.3.0-rc.1。

### 修复

- **在 DSH 0.3 上装不上**：0.1.0 的 `peerDependencies` 把 `@deepseek-ai/dsh-llm` 封顶在
  `<0.3.0-0`，DSH 0.3.0-rc.1 判定 `incompatible-version` 后**整包跳过**（`rows: []`），
  设置面板和手机页都不会出现。
  现在改用 `engines.dsh`——它存在时单独决定，`peerDependencies` 不再参与判定：
  `>=0.2.1-rc.1 <0.3.0-0 || >=0.3.0-rc.1 <0.4.0-0`，同时支持 0.2.x 与 0.3.x。
- **版本号写死**：`lib/index.js` 顶部是 `const VERSION = "0.1.0"`，装成 0.2.0 之后
  `/api/health`、设置面板、手机页仍然报 0.1.0。现在改为从 `package.json` 读，不再和 manifest 漂移。

### 说明

- 为什么写两段式，而不是图省事的 `>=0.2.1-rc.1 <0.4.0-0`：DSH 的判定是
  `semver.satisfies(runtime, range, { includePrerelease: true })`（见
  `@deepseek-ai/dsh-app-boot` 的 `plugin-compatibility.ts`），在它眼里一个宽范围也能匹配
  `0.3.0-rc.1`；但 pnpm、npm 等按标准规则解析的工具，默认**不会**让任何 `0.3.0-*`
  预发布落进这个范围。两段式在两种规则下结论一致，也顺带排除了 `0.3.0-alpha.*`。
- 0.3.0-rc.1 上逐项核对过插件用到的宿主接口，均无破坏性变更：
  `webServer.register`、`sessionController.list`、`SessionSummary` 字段、`ctx.sessions.get`、
  `sessionTitle.get`、`agents.get`/`agents.resume`、`agent.inject`/`steer`/`followup`、
  `attachments.saveImages`、`createUserMessage`、`workspaceRegistry`，以及
  `insert: [{id, name, config}]` 补丁方言。因此本版**除版本声明外没有代码改动**。

## v0.1.0 — 2026-11-02

首个可用版本：手机扫码拍照 → 直接投递到指定对话。

### 功能

- **局域网服务**：默认 `0.0.0.0:8788`；端口被占时先在原端口重试（应用重启时上一个进程可能还没释放），仍失败才 +1，最多 10 次。
- **配对**：二维码（8 位 token，15 分钟）+ 6 位备用码 + 设备 cookie；**已配对 IP 免 token**，有效期 1/3/7/30 天可调，滑动续期。
- **手机页**：无 App、纯 HTTP；拍照 / 相册两个入口；客户端压缩（长边 2048、JPEG 0.85、EXIF 方向修正）；预览、删除、重拍；上传进度条与取消。
- **对话选择器**：最近 10 分钟 + 运行中置顶；「其他会话」按工作区分组、目录缺失标 ⚠️；记忆上次选择。
- **投递**：默认 `inbox`，图片挂成**待发送**消息，不触发模型，等下一轮输入一起提交。
  另可通过配置切换 `display`（写入不唤醒）/ `followup` / `steer` / `draft`（当前版本不渲染）。
- **来源标注**：投递的消息正文带一行 `发送自 <手机 IP>`（`inject.noteTemplate` 可改，留空则不插入）。
- **设置面板**：`设置 → 手机照片便捷输入`，含二维码、链接、已配对设备（有效期 / 逐条删除 / 全部撤销）、运行统计。

### 修复

- **启动崩溃**：client bundle 被重复执行时会触发 `duplicate factory registration`，
  进而让 `web boot` 的 entry 激活失败、整个应用起不来。现在 bundle 自锁，重复执行只保留第一次注册。
- client bundle 的模块 id 与包名统一为 `dsh-phonephoto-ezinput`（原先残留旧名 `phone-shoot`）。

### 修复（第二轮）

- **重启后端口漂移**：应用重启时上一个进程的监听套接字还没释放，插件会立刻把端口往后挪
  （实测 8788 → 8790），手机上的旧链接和二维码随即失效。现在先在原端口上重试 5 次（间隔 200ms），
  真的被占用才 +1。
- **面板端口缓存**：设置面板和轮询半边都会把探测到的端口永久缓存，插件换端口后一直报错。
  现在请求失败即清缓存，下一轮自动重新探测。
- **超大图压缩失败**：canvas.toBlob 在极端尺寸下会返回 null，之前会把空 blob 塞进上传表单；
  现在明确报错提示换一张。
- 清掉 client.js 里重复定义的 ageText（早前替换留下的残骸）。

### 修复（第三轮）

- **插件重载后同源路由失联**：`/phone-shoot/*` 只在进程里注册一次，插件被重载后旧 handler
  仍指向已销毁的实例——心跳计数、草稿队列全部写进“僵尸”对象（表现为面板一直显示
  `clientPolls: 0`、重载后报 duplicate exact route）。现在路由只注册一次，统一转发到当前实例。
- `/phone-shoot/status` 去掉从未被使用的 `modeSwitchable` 字段。

### 修复（第四轮）

- **面板不再依赖跨端口请求**：设置面板原先直连 `http://127.0.0.1:8788/api/panel`，在 DSH 的页面
  CSP / 私有网络策略下会被拦成 `Failed to fetch`（浏览器直接打开该地址却正常，因为导航不受
  `connect-src` 限制）。现在面板**优先走同源路由** `/phone-shoot/status`，失败才回退到直连端口。
- 新增同源路由 `/phone-shoot/ttl`、`/phone-shoot/revoke`，配对有效期与设备删除也能同源完成。
- `/phone-shoot/status` 补齐 `deviceTtlDays`、`lastUpload` 字段，与 `/api/panel` 返回结构一致。

### 修复（第五轮）

- **停用插件后同源路由仍在回话**：路由注册后无法反注册，之前会继续用已销毁实例的状态应答
  （改有效期甚至会写盘）。现在桥带实例标记，停用时清空，路由改回 `503 plugin-offline`；
  重载时只清自己那份，不会误清新实例。

### 安全

- **草稿队列鉴权**：`/api/pending`、`/api/pending/ack` 现在只允许回环或已配对设备访问；
  之前任何人只要能连到端口就能读到未发送的原图。

- 仅私网来源；管理类接口与二维码页仅回环。
- 页面 CSP（nonce，无 `unsafe-inline`）、`no-referrer`、`no-store`、`nosniff`。
- 上传按 magic bytes 复核，限速 12 次/分钟/IP；图片仅内存处理。

### 已知限制

- `draft` 模式（图片进输入框）在当前 DSH 版本不渲染：`conversation.createDrafts()` 只登记字节，渲染依赖未暴露的组件内部 `addFiles()`。
- client 半边要求以**真实目录**安装（`link:` 联接不加载）。
- 设备按 IP 识别，同一 NAT 后多设备会合并。
- 草稿队列为内存态，重启即丢。
