# EZip 合规文档托管页

EZip 上架用的隐私政策、用户协议与开源组件许可。每份文档都在**同一页内并列**提供简体中文与 English 全文，纯静态 HTML，不加载任何脚本、字体或外部图片，深浅色自适应。

## 目录

| 文件 | 内容 | 用途 |
|---|---|---|
| `index.html` | 三份文档的入口 | 备用，一般不用填到后台 |
| `privacy.html` | 隐私政策 / Privacy Policy | **App Store Connect 必填** |
| `terms.html` | 用户协议 / Terms of Service | 可填入自定义 EULA（可选） |
| `licenses.html` | 开源组件许可 / Open Source Licenses | 三方署名义务，不进后台 |

## 部署到 GitHub Pages

1. 仓库必须是 **Public**：App Store 审核员要能直接打开，私有仓库的 Pages 会要求登录，等同链接失效。
2. Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` + `/ (root)`，保存。
3. 推送后等约一分钟，页面地址形如：

   ```
   https://<你的用户名>.github.io/<仓库名>/ezip/privacy.html
   ```

仓库根目录的 `.nojekyll` 用来关闭 Jekyll 构建（GitHub Pages 默认会跑 Jekyll），不要删。

## App Store Connect 里填哪两条

| 字段 | 位置 | 填什么 | 必填性 |
|---|---|---|---|
| Privacy Policy URL（隐私政策） | App Information → General Information | `…/ezip/privacy.html` | **必填**，缺失无法提交版本 |
| Custom End User License Agreement（自定义许可协议） | App Information | `…/ezip/terms.html` | 可选；留空则自动适用 Apple 标准许可协议（Apple Licensed Application End User License Agreement），产品页会展示系统默认链接 |

两点提醒：

- 用 Pages 渲染出来的地址，不要用 `raw.githubusercontent.com` 的直链——那会以纯文本显示 HTML 源码，审核体验很差。
- 除了这两个链接，App Store Connect 的 **App Privacy**（数据收集问卷，即"营养标签"）是另一套独立的必填项，不在本仓库范围内；EZip 不联网收集个人资料，问卷基本可全勾"不收集"，但提交前请按最终版本再核一遍。

## 中国大陆访问风险

如果主市场含国区，注意 GitHub Pages 在部分网络环境下不稳定。隐私政策 URL 打不开会直接影响审核与用户投诉渠道。上线前实测一次国区访问，不放心就把同一批文件搬到自有域名或 CDN 后替换链接，内容无需改动。

## 与 App 内置文档的关系

正文与 App 内的协议是**逐字一致**的，源文件在 EZip 工程的 `EZip/Resources/` 目录：

- `privacy_zh-Hans.html` / `privacy_en.html`
- `terms_zh-Hans.html` / `terms_en.html`
- `ThirdPartyLicenses_zh-Hans.html` / `ThirdPartyLicenses_en.html`

改协议时先改 App 内的源文件（应用内「关于」页与网页必须一致，生效日期一并更新），再把新的正文替换到本目录对应语言的 `<section>` 里。不要只在本目录单独改文字，否则两处会悄悄分叉。

日语、韩语的协议版本只在应用内提供（其余语言缺译时回退简体中文），本托管页按中英两版维护。
