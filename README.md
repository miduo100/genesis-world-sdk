# Genesis World SDK

English · [简体中文](./README_CN.md)

**Give a web page a memory for each visitor.** Run [Genesis](https://github.com/miduo100/3d-virtual-world) on your computer or server and connect a static HTML project you built yourself or with AI. Visitors use their existing accounts and characters. Your page can use `window.Genesis` to save progress, read leaderboards, or take visitors to another scene.

![A web page saves its lamp state with Genesis.save and restores it with Genesis.load](./images/save.svg)

**[Install Genesis](./INSTALL.md)** This repository includes the complete Genesis core, which you can run on your own computer or server. Once you upload the garden lamp example below, it uses the browser SDK to save progress on your site.

## Start with a garden lamp

Turn on a light and come back later to find it still glowing. You'll need a running Genesis world, an administrator who can upload projects, and a regular account to test with. This example uses one file, `index.html`. Genesis inserts the SDK before your scripts during upload.

[Download the garden lamp ZIP](./garden-lamp.zip)

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Garden lamp</title>
  <style>
    body { margin:0; min-height:100vh; display:grid; place-content:center;
           text-align:center; background:#162434; color:white }
    button { padding:1rem 2rem; font-size:1.2rem; border-radius:2rem }
    button[aria-pressed="true"] { background:#ffd47a; box-shadow:0 0 60px #ffb83d }
  </style>
</head>
<body>
  <button disabled aria-pressed="false">Garden lamp</button>
  <p role="status">Connecting…</p>
  <script type="module">
    const lamp = document.querySelector('button')
    const note = document.querySelector('p')
    const sdk = window.Genesis
    let online = false
    let lit = false
    function render(message) {
      lamp.setAttribute('aria-pressed', String(lit))
      lamp.textContent = lit ? 'Turn off' : 'Turn on'
      lamp.disabled = false
      note.textContent = message
    }
    try {
      if (sdk && !(await sdk.ready).standalone) {
        lit = (await sdk.load('lamp'))?.lit === true
        online = true
      }
    } catch { /* Keep the demo interactive and leave the existing save untouched. */ }
    render(online ? 'Connected to Genesis' : 'Preview only')
    lamp.onclick = async () => {
      lit = !lit
      if (!online) return render('Preview only')
      lamp.disabled = true
      try {
        await sdk.save('lamp', { lit })
        render('Saved')
      } catch {
        render('Save failed. Try again later.')
      }
    }
  </script>
</body>
</html>
```

## Verify the save

1. Save the example as `index.html`. Open it directly and toggle the lamp. The page should say “Preview only.”
2. Put `index.html` at the root of a ZIP file. Upload it in the Genesis admin panel under **AI 作品接入**. Choose an unused slug such as `garden-lamp`, require sign-in (**必须登录**), and keep the project enabled. Leave the home page as it is.
3. Sign in with a regular account at `/play/garden-lamp` on your server. Select **Turn on**, wait for **Saved**, then refresh. The light should still glow and the button should say **Turn off**. An account visiting for the first time should see the light off.

Each project has separate saves for each account. Here, `lamp` names a save slot and `{ lit: true }` records the state you chose. In your project, you could save the last room visited or a list of collected items. Allow at least one second between writes.

## Connect your own project

Package the built static files with relative asset paths. Genesis handles sign-in and session credentials. Use `Genesis.*` for platform calls and leave tokens and direct `/api/*` requests to the host page.

[Integration guide (Chinese)](https://github.com/miduo100/3d-virtual-world/blob/master/docs/创世作品接入规范.md) · [Browser SDK source](https://github.com/miduo100/3d-virtual-world/blob/master/public/sdk/genesis-sdk.js) · [How the host handles saves](https://github.com/miduo100/3d-virtual-world/blob/master/public/js/playShell.js)

[Genesis platform license](https://github.com/miduo100/3d-virtual-world/blob/master/LICENSE)
