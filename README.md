# SeekOne 官网（v8.6.0）

SeekOne 个人 AI 工作台官方网站静态页，已通过 GitHub Pages 独立托管。

- 官网地址：https://seekon20715.github.io/seekone-website/
- 安卓 APK v8.6.0（versionCode 77，已签名）：https://aka.doubaocdn.com/s/05QVSOn0yy
- 网页版（免安装）：https://ocnmrqaz6ch5.doubao.link/app/app_17mbzxt1mxr
- 产品源码仓库（私有）：https://github.com/seekon20715/seekone
- Release（APK / 网关包）：https://github.com/seekon20715/seekone/releases/tag/v8.6.0

## 本仓库内容

- `index.html`：官网单页（响应式、SEO 结构化数据、下载区、更新日志、FAQ、隐私与协议链接）
- `update.json`：安卓端检查更新元信息（v8.6.0 / versionCode 77）
- `SeekOne-iOS.mobileconfig`：iPhone / iPad 主屏幕 WebClip 配置
- `robots.txt`、`sitemap.xml`、`CNAME`、`.nojekyll`

## v8.6.0 主要更新

1. 服务端安全网关：模型密钥只留服务端，匿名设备令牌 + 每日额度防刷，上游忙时不扣额度
2. 内容安全审核：违规表述拦截并返回友好提示
3. 云账号注册 / 登录与多端云同步，支持注销账号并删除云端数据
4. 匿名崩溃与稳定性上报
5. 首次启动隐私同意，隐私政策与用户协议更新，新增举报反馈入口

## 自定义域名

`seekone.duckdns.org` 已在 DNS 解析到 GitHub Pages，但该域名目前被旧 GitHub 账号（3142395，已暂停）在 GitHub Pages 中占用。需在 DuckDNS 添加 GitHub 验证 TXT 记录并在新账号验证域名所有权（或旧账号删除自定义域名）后，才能绑定到本仓库。

## 发布

推送 `main` 分支后 GitHub Pages 自动构建，通常 1 分钟内生效。
