<div align="center">

# Hi, I'm Willie Zou 👋

**Game Client Engineer · Tooling & Compiler Builder · AI Workflow Explorer**

[![GitHub followers](https://img.shields.io/github/followers/williezou?style=flat-square&logo=github)](https://github.com/williezou)
[![GitHub stars](https://img.shields.io/github/stars/williezou?affiliations=OWNER&style=flat-square&logo=github)](https://github.com/williezou?tab=repositories)

</div>

---

### 🧑‍💻 关于我

- 🎮 专注于游戏客户端架构、渲染管线与跨平台底层研发
- 🛠️ 喜欢造轮子：写过原生桌面编辑器、二进制序列化工具链和 IDE 语言服务插件
- 🤖 持续探索 AI Agent 与自动化工具在实际研发与信息分析中的落地

---

### ✨ 精选开源项目

#### 🎨 [csd-studio](https://github.com/williezou/csd-studio) · 跨平台原生 UI 编辑器与二进制编译工具链
> 用现代 **C++17 + Qt 6** 从零重构的跨平台（macOS / Windows）Cocos Studio 工作台，彻底告别老旧编辑器卡顿、崩溃与平台限制。
- **字节级无损编辑引擎**：仅精确替换变更片段，未改动节点的属性顺序、缩进与 XML 实体逐字节保留，全操作支持撤销/重做
- **内置 `csd2csb` 编译器**：进程内直接输出与引擎行为完全对齐的 FlatBuffers `.csb` 与多版本 JSON，支持全工程批量校验与回归比对
- **全功能可视化工作台**：涵盖多标签画布、Spine 3.x 骨骼动画与事件轨道预览、类 Spine 关键帧时间轴、像素级九宫格编辑器、多分辨率适配预览与 `.csi` 图集打包

#### ⚡ [cocos-ts-plugin](https://github.com/williezou/cocos-ts-plugin) · 面向 Cocos 项目的 TypeScript 语言服务插件
> 深入 **tsserver / TypeScript Language Service** 底层，为传统 `cc.Class.extend({...})` 语法注入现代 IDE 智能感知能力。
- 打破动态原型继承导致的 `this.xxx` 类型黑盒，让 VS Code 原生支持跨文件**定义跳转（Go-to-Definition）**与**类型悬浮提示（Hover）**
- 零侵入接入现有工程，无需改写历史业务代码即可显著提升大型客户端项目的阅读与重构效率

#### 🤖 [cocos-studio-skills](https://github.com/williezou/cocos-studio-skills) · 面向游戏 UI 研发的 AI Agent Skills
> 将游戏客户端工程经验沉淀为可复用的 **Claude Code / Codex Agent Skills**，打通设计稿到工程资产的自动化闭环。
- **`cocos-editor-diagnostics`**：自动化定位 `.csd` 解析异常与字段污染，支持联动远程 32 位原生数据模型获取真实异常栈
- **`cocos-ui-rebuild`**：基于 UI 散图与设计稿自动生成可编辑的 `.csd`、`.csi`、图集贴图及离线可视化预览校验

#### 📈 [stock-agent](https://github.com/williezou/stock-agent) · A 股全市场实时异动监控与龙虎榜情报系统
> 集多策略选股、游资席位画像与盘中资金流监测于一体的自动化投研助手，通过 **Telegram Bot** 实时触达。
- **盘中秒级监控**：持续追踪全市场主力资金净流入异动与 5 分钟放量脉冲，支持自定义监控时段与自选股星标提醒
- **龙虎榜与游资画像**：自动抓取每日龙虎榜并生成可视化图表，聚合营业部席位历史胜率，支持 Bot 内交互式查询个股席位明细
- **全自动收盘复盘**：每个交易日定时汇总自选股行情、公告与新闻信号，自动归档并维护本地缓存周期

#### 📦 [intranet_app_manager](https://github.com/williezou/intranet_app_manager) · 企业级内网移动应用分发平台
> 基于 **Spring Boot** 打造的私有化测试包托管与分发平台（对标 fir / 蒲公英）。
- 彻底摆脱第三方分发平台的下载次数限制、实名审核与外网依赖，支持内网多版本归档、更新日志管理与一键扫码安装

---

### 🧰 技术栈

**语言**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

**框架与工具**

![Qt](https://img.shields.io/badge/Qt_6-41CD52?style=flat-square&logo=qt&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

### 📊 GitHub 概览

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=williezou&show_icons=true&theme=tokyonight&hide_border=true" alt="Willie Zou's GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=williezou&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</div>
