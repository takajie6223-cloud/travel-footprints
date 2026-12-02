<div align="center">

# travel-footprints

**把去过的景区、住过的酒店、吃过的餐厅，点亮在一张中国地图上**

[![License: MIT](https://img.shields.io/github/license/takajie6223-cloud/travel-footprints)](LICENSE)
[![Language](https://img.shields.io/github/languages/top/takajie6223-cloud/travel-footprints)](https://github.com/takajie6223-cloud/travel-footprints)
[![GitHub Stars](https://img.shields.io/github/stars/takajie6223-cloud/travel-footprints?style=social)](https://github.com/takajie6223-cloud/travel-footprints/stargazers)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://takajie6223-cloud.github.io/travel-footprints/)

**简体中文** | [English](README.en.md)

</div>

![全国足迹地图](docs/preview.png)

![省市县下钻视图](docs/preview-drilldown.png)

> 纯前端旅行手账，零构建、零后端。Fork 一份、换上你的数据，就是你自己的足迹地图。

## 一分钟上手

1. 点击仓库右上角 **Use this template**（或 Fork）复制到你的账号；
2. 打开仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，分支选 `main / (root)`，保存；
3. 把仓库下载到电脑，**双击 `index.html`** 即可开始录入；
4. 录入完成后导出备份，用 `tools/publish.html` 转成发布文件，覆盖 `data/records.js` 后推送上线。

> 仓库里现有的 `data/records.js` 是作者本人的景区清单（仅含景点名称），使用前请按第 4 步替换成你自己的数据。

## 功能亮点

- **地图逐级下钻**：全国 → 省 → 市 → 县，点击省份层层放大，去过的省份自动按记录数涂色，县级视图附小地图方便返回
- **三类记录**：景区、酒店、餐厅分别管理，每条可填评分（星级）、人均消费（景区为门票、酒店为每晚、餐厅为人均）、电话、地址、标签、照片链接与推荐理由
- **双模式运行**：本地双击 `index.html` 为录入模式，数据保存在浏览器 `localStorage` 中，支持导入 / 导出 JSON 备份；发布到 GitHub Pages 后为只读快照，访客无法修改
- **零构建、开箱即用**：原生 HTML / CSS / JavaScript，ECharts 已内置在 `lib/`，无需安装任何依赖、无需联网加载库文件
- **地图边界双通道**：优先读取本地 `data/geo/` 缓存，缺失时自动调用阿里 DataV 在线接口兜底，网络波动时已缓存省份仍可正常渲染
- **发布助手**：`tools/publish.html` 将导出的备份 JSON 一键转换为 `data/records.js`，含字段校验与自动补全
- **一键换名**：编辑 `data/config.js` 即可修改站点标题、副标题与 Logo
- **模板化使用**：支持 Use this template / Fork，适合作为个人旅行主页长期维护

## 在线体验

👉 **https://takajie6223-cloud.github.io/travel-footprints/**

线上站点为作者的只读快照，可直接点击省份体验下钻与县级记录浏览。本地预览录入效果时，可在网址后加 `?edit` 临时进入编辑模式。

## 部署安装

适合零基础用户，全程无需安装开发工具。

### 方式一：发布到 GitHub Pages（推荐）

1. **复制仓库**：在本仓库页面点击 **Use this template → Create a new repository**，或点击 **Fork**；
2. **开启 Pages**：进入你仓库的 **Settings → Pages**，在 Build and deployment 中将 Source 设为 **Deploy from a branch**，Branch 选择 `main`、目录选择 `/ (root)`，点击 Save。约 1 分钟后，`https://你的用户名.github.io/travel-footprints/` 即为你的站点；
3. **本地录入**：在仓库页面点击 **Code → Download ZIP**（或使用 `git clone`）下载到电脑，解压后双击 `index.html`。点选省份逐级下钻到区县，点击「＋ 添加记录」填写信息；
4. **导出与发布**：点击页面右上角「导出备份」得到 JSON 文件，打开仓库里的 `tools/publish.html`，按提示生成新的 `records.js`，用它替换 `data/records.js`，将改动提交并推送到 `main` 分支，GitHub Pages 会自动更新；
5. **修改标题**：编辑 `data/config.js` 中的 `siteName`、`tagline`、`logo` 三项，保存后推送即可。

更详细的主题配色、图床建议与常见问题见 [docs/CUSTOMIZE.md](docs/CUSTOMIZE.md)；数据字段说明见 [docs/DATA-FORMAT.md](docs/DATA-FORMAT.md)。

### 方式二：仅本地使用

下载仓库 ZIP 并解压，双击 `index.html` 即可在浏览器中使用。数据保存在当前浏览器中，请定期点击「导出备份」保存 JSON 文件，以防清除浏览器数据后丢失。

## 技术栈

| 类别 | 技术 |
| --- | --- |
| 前端 | 原生 HTML / CSS / JavaScript（无框架、无构建工具） |
| 地图可视化 | ECharts（本地副本位于 `lib/echarts.min.js`，Apache-2.0） |
| 地图边界 | 本地缓存 `data/geo/` + 阿里 DataV GeoAtlas 在线接口 |
| 数据存储 | 浏览器 `localStorage`（录入模式）/ 静态快照 `data/records.js`（发布模式） |
| 托管 | GitHub Pages |

## 目录结构

```
travel-footprints/
├── index.html              # 页面入口（本地双击 = 录入模式）
├── css/
│   └── style.css           # 样式（:root 变量控制全站配色）
├── js/
│   ├── app.js              # 主逻辑：导航、下钻、表单、导入导出
│   ├── map.js              # 地图渲染：本地边界优先，DataV 在线兜底
│   └── store.js            # 数据层：localStorage / 快照双模式
├── data/
│   ├── records.js          # 足迹数据快照（替换为你自己的数据）
│   ├── config.js           # 站点标题 / 副标题 / Logo
│   ├── regions.js          # 全国区划树（含 adcode，请勿修改）
│   └── geo/                # 本地地图边界缓存
├── lib/
│   └── echarts.min.js      # ECharts 本地副本
├── tools/
│   └── publish.html        # 备份 JSON → records.js 发布助手
└── docs/
    ├── CUSTOMIZE.md        # 自定义指南
    ├── DATA-FORMAT.md      # 数据格式文档
    ├── preview.png         # 全国地图截图
    └── preview-drilldown.png  # 下钻视图截图
```

## 致谢

- [ECharts](https://echarts.apache.org/) —— 地图可视化（Apache-2.0）
- [阿里 DataV GeoAtlas](https://datav.aliyun.com/portal/school/atlas/area_selector) —— 行政区划数据与地图边界

## 许可证

本项目采用 [MIT](LICENSE) 许可证开源。

## 支持一下

如果这个项目对你有帮助，欢迎点个 Star ⭐，也欢迎 Fork 一份记录你自己的足迹。

遇到问题或有改进建议，请通过 [GitHub Issues](https://github.com/takajie6223-cloud/travel-footprints/issues) 反馈。

---

作者：Jason（[@takajie6223-cloud](https://github.com/takajie6223-cloud)）
