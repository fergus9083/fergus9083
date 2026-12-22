# fergus9083

> 数字来自公开可核验的 GitHub 数据与仓库内已记录的实测；仓库内实测标注日期，本轮未重跑本地构建与 Lighthouse。

## 一句话定位

自托管小工具与静态前端维护者：用严格 CSP、零内联零外链与构建门禁交付可核验、可回滚的静态站点。

## 3 个置顶项目

| 置顶位 | 项目 | 可核验内容 |
| --- | --- | --- |
| 1 | [intranet-nav](https://github.com/fergus9083/intranet-nav) | 自托管工具内网导航门户（Astro 静态 MPA + nginx）：统一入口页、输入不离浏览器的密码生成器、只读本地数据的演唱会行程页、带自动备份与失败自动回滚的部署脚本；MIT License。 |
| 2 | [guizhou-trip](https://github.com/fergus9083/guizhou-trip) | 贵阳 5 日行程静态单页（单文件 HTML、内联 CSS、无外链资源），附 Cloudflare Pages 配置 `wrangler.jsonc`；仓库 README 记录「当前尚未发布」，无 CI、无 LICENSE。 |
| 3 | [gh-pulse-collect](https://github.com/fergus9083/gh-pulse-collect) | 把生产环境的 GitHub 增速榜增量采集脚本工程化为 Python 标准库零依赖 CLI 与库：多语言 Trending 解析、原子去重状态、`--dry-run` 与离线夹具，19 项单测与 CI 门禁；MIT License。 |

一句话跑起来（主项目）：`git clone https://github.com/fergus9083/intranet-nav.git && cd intranet-nav && npm ci && npm run build && npm run check:dist && npm test`。

## 技术栈

- 前端与构建：Astro 7.5.2（静态 MPA）、原生 CSS/TS、系统字体栈、无 UI 库/CDN/遥测；同源外链 CSS + 严格 CSP（不放宽 `unsafe-inline` / `unsafe-eval`）。
- 部署与质量门禁：nginx 静态直出（生产无 Node 进程）、`npm run check:dist` 产物门禁、shell 语法检查、`bash scripts/check-secrets.sh`、gitleaks、SBOM、部署沙箱故障注入。
- GitHub Languages API 记录的仓库语言构成：JavaScript、HTML、CSS、Astro、Shell、Python、TypeScript。

## 可核验的公开工程证据

- 提交与协作（[intranet-nav](https://github.com/fergus9083/intranet-nav)）：**129 次提交**、**13 个已合并 PR**（如 [PR #6 主机绝对路径脱敏](https://github.com/fergus9083/intranet-nav/pull/6)、[PR #11 页脚时效机制同步](https://github.com/fergus9083/intranet-nav/pull/11)、[PR #13 依赖升级](https://github.com/fergus9083/intranet-nav/pull/13)）、**15 个 Release**（[v0.1.0](https://github.com/fergus9083/intranet-nav/releases/tag/v0.1.0) → [v0.7.7](https://github.com/fergus9083/intranet-nav/releases/tag/v0.7.7)）。
- 持续集成：[`.github/workflows/ci.yml`](https://github.com/fergus9083/intranet-nav/blob/main/.github/workflows/ci.yml) 共 **60 次运行**；最近一次 [run 50944300261](https://github.com/fergus9083/intranet-nav/actions/runs/50944300261) 全部步骤成功（gitleaks、SBOM、覆盖率测试、构建、`check:dist`、shell 语法、密钥扫描、部署沙箱）。
- 仓库已记录的实测（来源：[intranet-nav README](https://github.com/fergus9083/intranet-nav#readme)，2026-12-18 macOS / Node 24.24.0，本轮未重跑）：`npm test` **61/61**、构建 **3 个页面 / 13 个文件**、核心资源 **158.7 KB gzip**、入口 HTML **1,243 B gzip**；Lighthouse 13.8.0 移动端入口页 **100/100**、演唱会行程页 **94/100**，原始报告在 [`docs/screenshots/`](https://github.com/fergus9083/intranet-nav/tree/main/docs/screenshots)。
- 安全与隐私治理：[`SECURITY.md`](https://github.com/fergus9083/intranet-nav/blob/main/SECURITY.md) 私密报告入口、[PR #6](https://github.com/fergus9083/intranet-nav/pull/6) 去除主机绝对路径、[PR #2](https://github.com/fergus9083/intranet-nav/pull/2) Contributor Covenant 2.1 与 CODEOWNERS、CI 每次运行执行 gitleaks 与本地密钥扫描。
- 外部开源 Issue（账号 `fergus9083` 名下共 **6 条**，3 条 open、3 条 closed，其中 2 条 `completed`、1 条 `not_planned`）：例如 [Fei-Craft/DS-Bot#2097](https://github.com/Fei-Craft/DS-Bot/issues/2097)（已修复闭环）、[Fei-Craft/DS-Bot#2094](https://github.com/Fei-Craft/DS-Bot/issues/2094)（已修复闭环）、[gabrimatic/qwen3-asr-mlx#2](https://github.com/gabrimatic/qwen3-asr-mlx/issues/2)（open）。
- 开源工具（[gh-pulse-collect](https://github.com/fergus9083/gh-pulse-collect)）：Python 标准库零依赖，19 项单测与 CI 门禁（`.github/workflows/ci.yml`），全合成脱敏夹具、无需 token、无遥测；MIT License。
- 公开账号现状照录：**4 个公开仓**、**0 followers**、**0 following**、**0 Star**、**0 Fork**、**0 置顶**（截至 2026-12-22；不作美化，也不主动求 Star/Watch/Follow）。

## 公开联系方式位

- 一般技术问题：在对应仓库开 [Issue](https://github.com/fergus9083/intranet-nav/issues) 或 Pull Request。
- 安全漏洞：使用仓库 [`SECURITY.md`](https://github.com/fergus9083/intranet-nav/blob/main/SECURITY.md) 的私密报告渠道，不公开披露。
- 公开邮箱 / 个人站点：暂无（GitHub 资料 `email: null`、`blog: ""`；数据不足，不臆造）。
- 透明声明：本账号部分维护工作由 AI 助手协助完成，并经人工审核。
