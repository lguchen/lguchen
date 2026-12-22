<!-- ============================================================ -->
<!--  GitHub Profile README · lguchen                             -->
<!--  用法：放入 lguchen/lguchen 仓库的 README.md 即渲染在主页顶部    -->
<!-- ============================================================ -->

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&pause=1200&color=2F81F7&center=true&vCenter=true&width=760&lines=Python+%2F+Java+Backend+Engineer;Vue3+%2F+React+%2F+Node.js+Full-Stack;Data+Analytics+%26+Cluster+Builder;AIGC+Video+Toolchain+Explorer" alt="typing" />

### 你好，我是 lguchen 👋

**写后端，也写前端；做数据分析，也搭集群。** 更在意「能不能稳定跑起来」，而不是「看起来有多炫」。

[![Profile Views](https://komarev.com/ghpvc/?username=lguchen&label=Profile%20Views&color=2F81F7&style=flat-square)](https://github.com/lguchen)
[![Followers](https://img.shields.io/github/followers/lguchen?label=Followers&style=flat-square&color=3FB950)](https://github.com/lguchen?tab=followers)
[![Repos](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Flguchen&query=%24.public_repos&label=Public%20Repos&style=flat-square&color=8B5CF6)](https://github.com/lguchen?tab=repositories)
[![Focus](https://img.shields.io/badge/Focus-AIGC%20%C2%B7%20Data%20%C2%B7%20Infra-FF7A45?style=flat-square)](https://github.com/lguchen)

</div>

---

## 🧭 关于我

- **工程方向**：以 Python / Java 为主力做服务端，用 Vue3 / React / Node.js 把东西做成别人能点开就用得上的产品。
- **数据方向**：做过数据采集 → 清洗 → 建模 → 可视化的一整条链路，指标口径和可复现性比「跑出个数字」更要紧。
- **基础设施**：搭过多机 Linux 集群，容器化部署、资源隔离、日志与监控是标配，不喜欢「服务挂了才想起来看日志」。
- **内容方向**：长期折腾 AIGC 与视频工具链（剧本 → 分镜 → 素材 → 成片），把重复的活儿交给流水线。
- **时区**：UTC+8，异步沟通优先，Issue / PR 都会看。

> 我的三条底线：**接口可预测、数据可追溯、部署可回滚。**

---

## 🛠 技术栈

<div align="center">

<img src="https://skillicons.dev/icons?i=py,java,ts,js,vue,react,nodejs,spring,mysql,redis,docker,kubernetes,linux,git&perline=14" alt="stack" />

</div>

| 层次 | 常用组合 |
| :--- | :--- |
| **语言** | `Python` · `Java` · `TypeScript` · `JavaScript` · `SQL` · `Shell` |
| **后端** | `Spring Boot` · `FastAPI` · `Flask` · `Node.js / Express` · `MyBatis` · `RESTful / WebSocket` |
| **前端** | `Vue3` · `React` · `TypeScript` · `Vite` · `Element Plus / Ant Design` · `ECharts` |
| **数据** | `Pandas` · `NumPy` · `MySQL / PostgreSQL` · `Redis` · `ClickHouse`（按场景选） |
| **集群与运维** | `Linux` · `Docker` · `Kubernetes` · `Nginx` · `GitLab CI / GitHub Actions` · `Prometheus + Grafana` |
| **桌面与多媒体** | `Tauri` · `FFmpeg` · `OpenCV` · `ComfyUI / Diffusion 工作流` |

---

## 🗺 能力地图

```mermaid
flowchart LR
    A["多源数据<br/>API · 日志 · 库表"] --> B["采集与清洗<br/>Python · SQL"]
    B --> C["建模与分析<br/>Pandas · 统计 · 特征"]
    C --> D["服务化<br/>Java / FastAPI"]
    D --> E["可视化与交互<br/>Vue3 · React · ECharts"]
    D --> F["集群部署<br/>Linux · Docker · K8s"]
    F --> G["可观测性<br/>日志 · 指标 · 告警"]
```

| 能力块 | 我实际做的事 |
| :--- | :--- |
| **服务端工程** | 领域建模、接口设计、鉴权与权限体系、批处理与定时任务、缓存与幂等设计 |
| **数据分析** | 数据源对接与增量同步、脏数据治理、指标定义、多维分析、结论可视化 |
| **集群与交付** | 多机环境搭建、容器编排、镜像与配置分离、灰度与回滚、基础监控告警 |
| **产品化** | 需求拆解、原型到上线、前端交互打磨、桌面端打包分发、文档与使用引导 |

---

## 📦 精选项目

### 🎬 AIGC 与视频工具链

| 项目 | 一句话说明 | 主要技术 |
| :--- | :--- | :--- |
| [`dramaclaw`](https://github.com/lguchen/dramaclaw) | 通用 AIGC 视频引擎：剧本进、成片出，一条流水线覆盖短剧 / 广告 / 商品视频 / 乙女向内容 | `TypeScript` |
| [`Toonflow-app`](https://github.com/lguchen/Toonflow-app) | 开源一站式 AI 短剧创作：小说剧本 → 动画短剧，AI 编剧 + 智能分镜 + 角色与视频生成，桌面端轻量部署 | `Node.js` `HTML` |
| [`overlay-studio`](https://github.com/lguchen/overlay-studio) | 短视频动效叠加工作台：1080p 预览、时间轴编排、按 SRT 自动生成动效卡、透明 MOV 导出 | `TypeScript` |
| [`Clypra`](https://github.com/lguchen/Clypra) | 基于 Tauri + React 的桌面视频编辑器，把付费剪辑软件的常用能力做成开源免费版 | `Tauri` `React` `TS` |
| [`ian-xiaohei-illustrations`](https://github.com/lguchen/ian-xiaohei-illustrations) | 中文「小黑」风格正文配图生成 Skill：16:9 白底手绘 + 少量红橙蓝批注 | `Prompt / Skill` |

### 🧰 后端 · 数据 · 工具

| 项目 | 一句话说明 | 主要技术 |
| :--- | :--- | :--- |
| [`wms-ruoyi`](https://github.com/lguchen/wms-ruoyi) | 基于若依（RuoYi）二次开发的仓库管理系统：出入库、库存、单据流转 | `Java` `Spring Boot` |
| [`music-geshizhuanhuan`](https://github.com/lguchen/music-geshizhuanhuan) | 全平台加密音乐格式转换（网易云 NCM / QQ 音乐 QMC / 酷狗 KGM / 酷我 KWM），网页版 + CLI，代码从零自研 | `Python` |
| [`social-auto-upload`](https://github.com/lguchen/social-auto-upload) | 视频一键分发到抖音 / 小红书 / 视频号 / TikTok / YouTube / B 站 | `Python` |
| [`blind_watermark`](https://github.com/lguchen/blind_watermark) | 图片盲水印：嵌图不可见，提取时无需原图 | `Python` `OpenCV` |
| [`pentagi`](https://github.com/lguchen/pentagi) | AI 驱动的自动化渗透测试编排 | `Go` |
| [`qzone-history`](https://github.com/lguchen/qzone-history) | QQ 空间历史重建：基于活动记录推断并还原已删除的说说与留言 | `Go` |

> 说明：部分仓库为基于上游项目的二次开发或 fork 学习版，具体状态以各仓库 README 与提交记录为准。

---

## 📊 GitHub 数据

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=lguchen&show_icons=true&theme=transparent&hide_border=true&locale=cn&rank_icon=github&include_all_commits=true" alt="stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=lguchen&layout=compact&theme=transparent&hide_border=true&locale=cn&langs_count=8" alt="langs" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=lguchen&theme=github-compact&hide_border=true&area=true&custom_title=%E8%BF%91%E6%9C%9F%E6%8F%90%E4%BA%A4%E8%B6%8B%E5%8A%BF" alt="activity" />

</div>

---

## 📌 最近在折腾

- 🎞 把「剧本 → 分镜 → 素材 → 成片」的链路上更多环节自动化，减少人工搬运。
- 🧩 让剪辑类工具的动效与字幕生成更懂中文语境。
- 📈 把数据分析的产出从「一次性脚本」变成可复用的服务与看板。
- 🖥 集群侧的持续调优：资源配额、镜像瘦身、指标与告警的可用性。

## 🤝 一起做点事

- 有想法 / 有 Bug：直接在对应仓库开 **Issue**，附上复现步骤和环境信息，我基本都会回。
- 想改代码：先开 Issue 对齐方案，再提 **PR**，小步提交、说明改动理由。
- 用得上我的项目：欢迎 **Star** ⭐，这是最直接的鼓励。

---

<div align="center">

**「把复杂留给系统，把简单留给使用者。」**

<sub>Last updated · 2026-12-22</sub>

</div>
