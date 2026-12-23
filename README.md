# irx.feok.uk · 域名可用性探测页

给 SEUS / 其他巡检系统用的极简健康页：无外部依赖、无追踪脚本，请求即 200。托管于 GitHub Pages（全球 CDN + 自动 Let's Encrpyt 证书）。

## 当前状态

- 仓库：`lovejc0821/irx`（Public）
- 自定义域名：`irx.feok.uk`（见 `CNAME` 文件）
- 页面：`index.html`（单文件，自包含 CSS/JS）

## 一次性开通步骤

1. DNS：在 `feok.uk` 的 DNS 面板新增记录 → `CNAME`，主机记录 `irx`，记录值 `lovejc0821.github.io`
2. GitHub：`Settings → Pages → Build and deployment`，Source 选 `Deploy from a branch`，Branch 选 `main`、目录 `/(root)`，Save
3. 等待 1–10 分钟：GitHub 自动识别 `CNAME` 文件、签发证书；DNS 未生效前会提示 DNS check unsuccessful，生效后自动好

验证：`https://irx.feok.uk/` 返回 200，页面显示“站点在线”。

## 加一个新域名（多域名巡检）

不需要新开仓库：

1. 把 `CNAME` 改成新域名（如 `abc.feok.uk`）会改动本仓库域名 —— **推荐**新建一个仓库，从本仓库 Fork 或 Import，只改 `CNAME` 内容；
2. 新域名 DNS 加 `CNAME` → `lovejc0821.github.io`（所有项目页共用同一条记录值）；
3. 新仓库 Settings → Pages 同样选 `main` / `(root)`。

或者用项目页路径而非独立域名：`https://lovejc0821.github.io/<repo>/`，无需任何 DNS 记录。
