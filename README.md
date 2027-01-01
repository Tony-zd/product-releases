# product-releases · 产品发布下载页

自研工具的统一发布下载入口，托管在 GitHub Pages：
**https://tony-zd.github.io/product-releases/**

## 定位

- 各产品的版本、Release、附件仍在**各自仓库**管理（GitHub + Gitee 双平台）。
- 本仓库**只承载下载导航页**（GitHub Pages），不存放任何安装包。
- 下载按钮统一双源：**Gitee 主源**（国内直连）+ **GitHub 备用**。

## 收录产品

| 产品 | 平台 | 源码仓 |
|---|---|---|
| 信息卡包 CardWallet | Android APK / Windows 桌面端 | `zhongda-st/card-wallet` · `Tony-zd/CardWallet` |
| ReadKeep | Android APK | `zhongda-st/readkeep` · `Tony-zd/ReadKeep` |

## 如何新增 / 更新

全部页面内容由 `site/index.html` 内的 `PRODUCTS` 配置数组渲染：

- **发新版**：改对应产品的版本号、下载 URL、大小与校验值、`updated` 日期。
- **加平台**：在产品 `platforms` 数组追加一项（自动生成平台 tab）。
- **加产品**：追加一个产品对象（`logo` 为单个衬线汉字，`cls` 选 `cw`/`rk` 配色，或自行加一组颜色）。

提交到 `main` 后 Actions（`pages.yml`）自动发布到 Pages。

## 页面能力

- 深浅色主题（跟随系统 + 手动切换）
- 平台 tab 切换（多端产品）
- 每个资产双源下载（主源/备用）
- MD5 / SHA-256 一键复制，校验与说明折叠展示
