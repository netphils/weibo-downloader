---
name: browse-tab-keepalive
description: 通过 browse 驱动用户浏览器中借用的标签页执行长时间任务（例如自动下载、持续滚动加载、批量处理）时，在页面内持有 Web Lock 防止 Chrome 冻结后台标签页，保证定时器、XHR 下载与懒加载持续运行。适用于用 browse 触发长时间下载后需要保活页面直至完成、Chrome 后台标签页冻结/定时器暂停、页面隐藏后任务停滞、AudioContext 音频保活不生效等场景。
---

# browse 标签页 Web Lock 保活

当用 `browse` 在用户真实浏览器标签页里触发长时间任务（如下载器自动下载）后，页面一旦进入后台或隐藏就可能被 Chrome 冻结，所有定时器、回调、`XHR`、懒加载全部暂停。本技能通过页面脚本持有 **Web Lock** 防止冻结，并持续监控至任务完成。

## 原理

- Chrome 页面冻结策略会把「当前持有 Web Lock 或 IndexedDB 事务」的页面视为不可冻结（其他豁免条件包括正在播放音频、WebUSB、屏幕捕获等）。
- Web Locks 不需要用户手势，`document.visibilityState === 'hidden'` 时也能持有。
- **不要依赖 AudioContext 静音保活**：页面没有用户手势激活（`navigator.userActivation.hasBeenActive === false`）时，新建的 `AudioContext` 会停在 `suspended`，`resume()` 的 Promise 一直挂起。实测无效。
- Web Lock 只能防冻结，**不能阻止后台标签页的定时器限流**（约 1 秒一次），也不要依赖 `requestAnimationFrame` / 渲染。保活期间业务应只依赖 `setTimeout`、XHR 等。

## 操作步骤

### 1. 找到借用的标签页

调用 `browse.status` 或 `browse.tabs({ action: "list" })`，找到 `lent: true` 的标签页，记下 `tab` id 和 `browser`。不要操作列表之外的标签页。

### 2. 注入保活脚本

用 `browse.eval` 在 `world: "main"` 中执行（带唯一标记防重复注入）：

```js
(() => {
  const ka = (window.__tabKeepAlive = window.__tabKeepAlive || {});
  if (ka.requested) return { already: true };
  ka.requested = true;

  // 可选：保存 AbortController，任务结束后可主动释放锁
  const ctrl = new AbortController();
  const lockName = 'gm-tab-keepalive';
  navigator.locks
    .request(lockName, { signal: ctrl.signal }, () => new Promise(() => {}))
    .catch(() => {});
  ka.abort = ctrl;
  ka.lockName = lockName;
  ka.release = () => ctrl.abort();

  return { requested: true, lockName };
})()
```

验证锁已真正持有（等待约 100ms 后查询）：

```js
(async () => {
  await new Promise((r) => setTimeout(r, 100));
  const q = await navigator.locks.query();
  return {
    held: q.held.map((l) => l.name),
    pending: q.pending.map((l) => l.name),
    visibility: document.visibilityState,
  };
})()
```

`held` 中应包含 `gm-tab-keepalive`。锁在页面刷新、跳转或关闭时自动释放；若保存了 `AbortController`，也可执行 `window.__tabKeepAlive.release()` 主动释放。

### 3. 用真实 UI 触发任务

优先用 `browse.click`（`ref` 或 `selector`）执行真实点击，而不是在 `eval` 里直接 `btn.click()`。例如点击 `#gm-weibo-dl-auto-download-btn`。点击后用 `browse.eval` 读一次 DOM 状态确认任务已启动（按钮文字变化、进度面板出现等）。

### 4. 页内等待并监控进度

用 `browse.eval` 在页面内轮询，直到完成条件满足或到达等待窗口。注意：

- **`browse.eval` 的超时上限为 300000ms**，页内等待请控制在约 250–270 秒，并用 `timeout` 留出余量；超时后脚本文本可能仍在页面中运行但不再返回结果。
- 可以在一次 `execute` 中顺序多次调用 `browse.eval` 等待（例如循环 2–3 轮），减少往返。
- 等待前后记录关键 DOM 状态（任务按钮文字、进度面板、滚动高度、失败计数、`visibilityState`、锁是否仍持有）。
- 如需失败明细，可在保活脚本里顺带挂一个 `MutationObserver` 记录进入「失败」状态的列表项及其 id。
- 需要看业务日志时，可先 `browse.console({ action: "start", tab })` 再在之后用 `action: "read"` 配合 `filter` 过滤关键前缀；结束后用 `action: "stop"` 停止抓取（此功能会开启控制台流，任务结束应关闭）。

页面内等待骨架：

```js
(async () => {
  const deadline = Date.now() + 250000;
  while (Date.now() < deadline) {
    await new Promise((r) => setTimeout(r, 2000));
    // 替换为你的完成条件，例如自动下载按钮恢复为「自动下载」
    const done = /* ... */ false;
    if (done) break;
  }
  return { /* 采集当前状态 */ };
})()
```

### 5. 确认完成并验收

任务结束条件满足后，不要只看按钮状态，还要验证结果：

- 业务日志出现完成日志（例如 `自动下载完成，无更多卡片`）。
- DOM 确认（例如页面底部出现「没有更多」、剩余卡片按钮均为「完成」且无未处理的「下载」按钮）。
- 外部产物确认（例如检查下载目录新增文件数量、是否还有 `.crdownload` / 0 字节文件）。

最后可选调用 `window.__tabKeepAlive.release()` 释放锁（不释放也会在页面刷新/关闭时自动释放），并停止 `browse.console` 抓取。

## 常见坑

- **CDP 调用会临时唤醒页面**：`browse.eval` / `snapshot` 本身可能短暂唤醒被冻结的页面，让任务看起来在跑；不要据此判断保活生效，务必通过 `navigator.locks.query()` 确认锁处于 `held`。
- **后台标签页定时器被限流**：隐藏但未冻结时 `setTimeout` 会降到约 1 秒一次，`requestAnimationFrame` 停止。保活脚本只解决冻结，不解决限流；依赖渲染/懒加载的逻辑在隐藏时仍可能停滞，必要时依赖页内轮询在恢复可见时继续。
- **`AudioContext` 不可靠**：无用户手势时 `new AudioContext()` 状态为 `suspended`，`resume()` 不 resolve，不要用 await 它（会让 `eval` 直接超时）。
- **页面在同一标签内跳转**会丢失注入的保活脚本与锁，需要重新注入。
