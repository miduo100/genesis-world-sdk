# 创世开发者 SDK

[English](./README.md) · 简体中文

**让一个普通网页记住每位访客的进度。** 在自己的电脑或服务器上运行[创世](https://github.com/miduo100/3d-virtual-world)，把你或 AI 写的 HTML 作品接进来，就能沿用世界里的账号和角色。作品通过浏览器里的 `window.Genesis` 读写存档、查询排行榜，或带访客前往其他场景。

![网页通过 Genesis.save 保存灯光状态，下次打开通过 Genesis.load 恢复](./images/save.svg)

**[安装创世](./INSTALL_CN.md)**　这个仓库包含完整的创世核心程序，可以在个人电脑或服务器上独立部署。把下面的庭院灯示例上传到你的站点后，就能通过浏览器 SDK 保存进度。

## 第一次接入，点亮一盏灯

试试让同一个人下次进来时，灯还亮着。准备一个已运行的创世世界、能上传作品的管理员账号和一个用于体验的普通账号。示例只需一个 `index.html`，上传时平台会在页面脚本之前插入 SDK。

[下载庭院灯示例 ZIP](./garden-lamp-cn.zip)

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>庭院灯</title>
  <style>
    body { margin:0; min-height:100vh; display:grid; place-content:center;
           text-align:center; background:#162434; color:white }
    button { padding:1rem 2rem; font-size:1.2rem; border-radius:2rem }
    button[aria-pressed="true"] { background:#ffd47a; box-shadow:0 0 60px #ffb83d }
  </style>
</head>
<body>
  <button disabled aria-pressed="false">庭院灯</button>
  <p role="status">正在连接…</p>
  <script type="module">
    const lamp = document.querySelector('button')
    const note = document.querySelector('p')
    const sdk = window.Genesis
    let online = false
    let lit = false
    function render(message) {
      lamp.setAttribute('aria-pressed', String(lit))
      lamp.textContent = lit ? '关灯' : '开灯'
      lamp.disabled = false
      note.textContent = message
    }
    try {
      if (sdk && !(await sdk.ready).standalone) {
        lit = (await sdk.load('lamp'))?.lit === true
        online = true
      }
    } catch { /* 读取失败时保留本地体验，避免覆盖旧存档 */ }
    render(online ? '已连接创世' : '仅本次预览')
    lamp.onclick = async () => {
      lit = !lit
      if (!online) return render('仅本次预览')
      lamp.disabled = true
      try {
        await sdk.save('lamp', { lit })
        render('已保存')
      } catch {
        render('未保存，请稍后再试')
      }
    }
  </script>
</body>
</html>
```

## 验证云存档

1. 将上面的代码保存为 `index.html`。双击打开可以开关灯，页面会提示「仅本次预览」。
2. 把 `index.html` 放在 ZIP 根目录。在创世后台的「AI 作品接入」上传，填写一个未使用的 slug，例如 `garden-lamp`。选择「必须登录」，保持作品启用。首页无需改动。
3. 用普通账号访问本站的 `/play/garden-lamp`。点击「开灯」，看到「已保存」后刷新。灯应亮着，按钮显示「关灯」。换一个从未打开此作品的账号，灯应是灭的。

存档按作品和账号分别保存。这里的 `lamp` 是存档名，`{ lit: true }` 是你定义的进度。接入自己的作品时，可以改存上次到达的房间或已收集的物品。两次写入至少间隔一秒。

## 接到自己的作品里

把构建好的静态文件打包，资源使用相对路径。创世负责登录和会话，作品只调用 `Genesis.*`，无需读取登录令牌或直接请求 `/api/*`。

[作品接入规范](https://github.com/miduo100/3d-virtual-world/blob/master/docs/创世作品接入规范.md) · [浏览器 SDK 源码](https://github.com/miduo100/3d-virtual-world/blob/master/public/sdk/genesis-sdk.js) · [平台如何处理存档](https://github.com/miduo100/3d-virtual-world/blob/master/public/js/playShell.js)

[创世平台许可](https://github.com/miduo100/3d-virtual-world/blob/master/LICENSE)
