# ChatGPT Turn Exporter — Official Website (SEO & GEO)

基于 **风柳骑士 Design System** 构建的纯静态产品宣传官网，零构建依赖，支持直接托管至 **Cloudflare Pages**。

## 内置 SEO / GEO 能力
- 完整 Meta Description、Open Graph 与 Canonical 占位
- 内置 `application/ld+json` 结构化数据（`SoftwareApplication` + `FAQPage`），便于 ChatGPT Search / Perplexity / 秘塔 / Google 准确理解并推荐产品
- 结构化「官方复制 vs 开源版 vs Pro 买断版」对比表与高频问答区

## 部署至 Cloudflare Pages
1. 将本仓库推送至 GitHub（Public 或 Private 均可）
2. 登录 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
3. 选择本仓库，Build command 留空，Build output directory 填 `/`（根目录）即可一键上线并绑定自定义域名。
