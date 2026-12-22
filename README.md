# Hi，我是 fergus9083

做自托管小工具和静态前端。喜欢把东西做小、做干净：严格 CSP、零内联零外链、构建门禁，出了问题能一条命令回滚。

## 最近在做的

- **[intranet-nav](https://github.com/fergus9083/intranet-nav)** — 自托管工具的内网导航门户（Astro 静态 MPA + nginx）。首页放常用入口，密码生成器全在浏览器本地算，演唱会行程只读本地 JSON，部署脚本带备份和失败自动回滚。MIT。
- **[gh-pulse-collect](https://github.com/fergus9083/gh-pulse-collect)** — 把平时跑的 GitHub 增速榜采集脚本整理成了零依赖的 Python CLI：多语言 Trending 解析、原子去重、`--dry-run`，还带离线夹具和 19 个单测。MIT。
- **[guizhou-trip](https://github.com/fergus9083/guizhou-trip)** — 贵阳 5 日行程单页，一个 HTML 文件，双击就能看，无外链资源。

想跑主项目：

```bash
git clone https://github.com/fergus9083/intranet-nav.git
cd intranet-nav
npm ci && npm run build && npm run check:dist && npm test
```

## 技术栈

Astro、原生 CSS/TS、nginx、Python、Shell，CI 里跑 gitleaks、SBOM 和产物门禁。不挂 CDN、不加遥测，能用静态文件解决的就不上服务。

## 联系

- 技术问题、bug 或想法：在 [intranet-nav](https://github.com/fergus9083/intranet-nav/issues) 开 Issue，或者直接提 PR。
- 安全漏洞：走 [SECURITY.md](https://github.com/fergus9083/intranet-nav/blob/main/SECURITY.md) 的私密报告，别公开贴。
- 也给上游项目报过问题、提过文档修正，例如 [withastro/docs#15346](https://github.com/withastro/docs/pull/15346)、[withastro/astro#19146](https://github.com/withastro/astro/pull/19146)、[gabrimatic/qwen3-asr-mlx#2](https://github.com/gabrimatic/qwen3-asr-mlx/issues/2)。
