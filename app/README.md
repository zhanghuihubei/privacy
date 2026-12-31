# 落地页（docs/app/）

固定地址：`https://zhanghuihubei.github.io/privacy/app/`

改动内容不影响地址，二维码长期有效。

## 发布到公网（GitHub Pages）

公网站点是 GitHub 仓库 `zhanghuihubei/privacy`（Pages 从该仓库根目录发布）。本目录要变成仓库里的 `app/` 子目录：

1. 把本目录整个 `docs/app/` 复制成 `zhanghuihubei/privacy` 仓库根下的 `app/`
2. 提交并推送该仓库
3. 打开 `https://zhanghuihubei.github.io/privacy/app/` 确认

不要动仓库根目录的 `index.html`（那是隐私政策页）。所有商店后台登记的隐私政策网址是 `https://zhanghuihubei.github.io/privacy/`，改根目录会让它失效。

## 上架后怎么改

商店页面出来以后，把对应那一行改成真链接：

```html
<a class="store live" href="https://appgallery.huawei.com/app/C120274241">华为应用市场 · 安装</a>
```

华为 AppGallery 已上架，appId `C120274241`（2026-12-31 更新到落地页）。

`class="store wait"` 换成 `class="store live"`，把 `span` 换成 `a`，写上 `href`。页面其余部分不用动。

## 素材

`assets/` 里的图片由 `tools/build_app_assets.js` 生成，不要手改：

```bash
cd tools && npm i        # 首次
node build_app_assets.js
```

- `shot-1.jpg` / `shot-2.jpg`：应用截图，540×960
- `shot-3.jpg`：体重趋势图，1200×540
- `icon-256.png`：应用图标 256×256
- `qr.png`：本页地址的二维码，内容写在脚本里的 `LANDING`。**地址一旦变了，要重新生成并重印所有二维码**

## 校对渲染

```bash
cd tools && node shot_landing.js   # 输出 tools/_lp_mobile.png 和 tools/_lp_desktop.png
```
