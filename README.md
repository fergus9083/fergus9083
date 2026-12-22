# fergus9083

平时折腾自托管小工具和静态前端，代码大多放在这里。

最近在做的两个东西：

- [intranet-nav](https://github.com/fergus9083/intranet-nav)：自托管工具的静态入口页，Astro 构建、nginx 直出。里面有个密码生成器（输入只在浏览器里算）和一个读本地数据的演唱会行程页，部署脚本带备份和回滚。MIT。
- [gh-pulse-collect](https://github.com/fergus9083/gh-pulse-collect)：把 GitHub Trending 月榜的抓取、按月增 Star 排序和去重整理成了 Python 标准库小工具，可以完全离线拿本地样例跑。MIT。

想本地看 intranet-nav：

```sh
git clone https://github.com/fergus9083/intranet-nav.git
cd intranet-nav
npm ci
npm run build
npm test
```

技术栈大概是 Astro、原生 CSS/TS、nginx，部署脚本用 bash；gh-pulse-collect 只用 Python 标准库，没有第三方依赖。

有问题直接在对应仓库开 Issue 或 PR；安全相关的按 [SECURITY.md](https://github.com/fergus9083/intranet-nav/blob/main/SECURITY.md) 私下告诉我。
