<div align="center">

# 🌌 Ovov Here! · Project Wiki

**零构建、单文件驱动的 3D 交互个人主页与无尽黑洞 404 视界**

[![Live Demo](https://img.shields.io/badge/Demo-Online-1497FC?style=flat-square&logo=githubpages&logoColor=white)](https://ovovco.github.io/homepage/)
[![404 Horizon](https://img.shields.io/badge/404-Black_Hole-F97316?style=flat-square)](https://ovovco.github.io/homepage/404.html)
[![Three.js](https://img.shields.io/badge/Three.js-r128-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![GLSL](https://img.shields.io/badge/Shaders-Custom_GLSL-7C3AED?style=flat-square)]()
[![License](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](https://github.com/ovovco/homepage/blob/main/LICENSE)

[在线预览](https://ovovco.github.io/homepage/) · [404 黑洞视界](https://ovovco.github.io/homepage/404.html) · [GitHub 仓库](https://github.com/ovovco/homepage)

</div>

---

## 📑 目录导航

1. [项目概览与架构](#1-项目概览与架构)
2. [404 无尽黑洞视界 (`404.html`)](#2-404-无尽黑洞视界-404html)
3. [3D 交互个人主页 (`index.html`)](#3-3d-交互个人主页-indexhtml)
4. [极客 CLI 终端命令手册](#4-极客-cli-终端命令手册)
5. [双栈 IP 与网络遥测原理](#5-双栈-ip-与网络遥测原理)
6. [快速部署与自定义指南](#6-快速部署与自定义指南)

---

## 1. 项目概览与架构

`ovovco/homepage` 是一个面向静态托管的极客风 3D 个人站点合集。项目采用**原生 HTML + Tailwind CSS + Three.js + 自定义 GLSL 着色器**编写，所有贴图、星空、天体、黑洞与粒子均通过代码实时或离线程序化生成，无需外部图片素材与构建打包流程。

### 核心页面一览

| 文件 | 定位 | 核心亮点 |
| :--- | :--- | :--- |
| **`index.html`** | 3D 交互个人主页 | GPU 粒子变形星云、写实太阳/地球/月球、中国空间站「天宫」、远景黑洞、双栈 IPv4/IPv6 实时遥测、70+ Linux 命令终端 |
| **`404.html`** | 无尽黑洞视界 404 页 | GLSL 黑洞事件视界与漩涡吸积盘、爱因斯坦引力透镜、无限时空引力井隧道、加速坠落跃迁、实时深度与时间膨胀遥测 |

### 零白屏容灾渲染架构

```mermaid
graph TD
    A[访客浏览器打开页面] --> B{首帧双引擎启动}
    B -->|0ms 即时渲染| C[2D Canvas 兜底引擎<br/>确保永不白屏]
    B -->|3 路 CDN 容灾加载| D[Three.js r128 WebGL 引擎]
    D -->|就绪后平滑淡出 2D 画布| E[自定义 GLSL 着色器管线]
    E --> F[404.html: 无尽黑洞 + 时空隧道]
    E --> G[index.html: 粒子星云 + 写实深空宇宙]
    G --> H[双栈 IPv4/IPv6 + RTT/Jitter 遥测]
    G --> I[VFS 极客终端 + 高危整蛊彩蛋]
```

---

## 2. 404 无尽黑洞视界 (`404.html`)

当访客访问不存在的路径时，`404.html` 会呈现一个不断向奇点坍缩的沉浸式 3D 黑洞时空隧道，在保持视觉震撼的同时提供清晰的一键返航入口。

### 🌌 6 层 3D 视觉构成

1. **事件视界与光子环（`horizonMat`）**：纯黑视界内核叠加高次幂菲涅尔边缘光，模拟黑洞边界剧烈弯曲的锐利光子环与呼吸脉动。
2. **漩涡主吸积盘（`diskMat`）**：在极坐标中结合 4 层 fBM 噪声生成沸腾等离子流纹，包含 **ISCO（最内稳定圆轨道）高亮环**与**相对论多普勒增亮**效果。
3. **爱因斯坦引力透镜光环（`lensMat`）**：Billboard 平面始终正对相机，呈现强引力弯曲背面吸积盘光线形成的上下弧光。
4. **相对论双极喷流（`jetTop` / `jetBot`）**：沿黑洞自转轴向南北两极延伸的半透明加色混合能量光束。
5. **无限时空引力井隧道（`tunnelRings`）**：多层发光圆环从相机外围持续向奇点收缩，两端柔和淡入淡出，形成永无尽头的空间折叠纵深感。
6. **弯曲流光星轨与吞噬余烬（`streakLines` / `emberPoints`）**：高速坠落星尘随接近黑洞自动向中心弯曲收缩；吸积盘外围余烬螺旋下坠并循环重生。

### 🎨 三套黑洞光谱主题

底部控制栏支持在三套主题间通过 `THREE.Color.lerp` 平滑过渡：

| 主题 Key | 名称 | 光谱主色调 |
| :--- | :--- | :--- |
| `gargantua` | 星际烈焰（默认） | 炽白 $\rightarrow$ 熔橙 $\rightarrow$ 深红 |
| `sagittarius` | 深空幽蓝 | 冰白 $\rightarrow$ 电光蓝 $\rightarrow$ 深海蓝 |
| `singularity` | 虚空紫渊 | 霓虹白 $\rightarrow$ 幻紫 $\rightarrow$ 暗品红 |

### ⚡ 无尽遥测与跨端交互

- **实时遥测 HUD**：
  - 左上角自动捕获 `window.location.pathname` 显示迷失路由（`LOST ROUTE`）。
  - 右上角实时滚动**坠落深度**（常态 $4{,}200\ \text{km/s}$，加速坠落 $684{,}200\ \text{km/s}$，自动在 万 km $\rightarrow$ AU $\rightarrow$ 光年 间换算）、**奇点距离**（$\infty$ 永无尽头）与**时间膨胀率**。
- **操作方式**：
  - **电脑端**：左键拖拽环视、滚轮缩放、鼠标景深视差、按住 `Space` 空格键或点击「⚡ 加速坠落」触发视场拉伸（FOV $56^\circ \rightarrow 74^\circ$）与镜头微震。
  - **移动端**：单指拖拽环视、双指捏合缩放、单手点击底部控制条与返航按钮。

### 📱 移动端性能分级与安全区适配

页面针对 `window.innerWidth <= 768` 的移动设备自动进行性能与布局优化，并采用 `100dvh` 与 `env(safe-area-inset-*)` 适配全面屏刘海与底部手势条：

| 渲染指标 | 桌面端 ($> 768\text{px}$) | 移动端 ($\le 768\text{px}$) |
| :--- | :---: | :---: |
| 时空隧道圆环数 | 28 层 | 20 层 |
| 坠落流光星轨数 | 950 条 | 480 条 |
| 吸积盘等离子余烬 | 1,350 颗 | 650 颗 |
| 深空背景远星 | 1,100 颗 | 500 颗 |
| 渲染像素比上限（DPR） | `2.0` | `1.5` |
| 默认相机距 / 纵轴偏移 | `13.5` / `-0.65` | `17.5` / `-1.35`（自动避开底部文案） |

---

## 3. 3D 交互个人主页 (`index.html`)

主页在明亮通透的深空星云背景下，将前景可变形粒子系统与远景写实天体系统融为一体。

### ✨ 前景：GPU 粒子星云

- **规模自适应**：桌面端 `9,600` 颗 GLSL 自定义粒子，移动端自动调整为 `5,000` 颗。
- **四种 3D 形态无缝变形**：
  1. `ring`（流体光环）：多频波动 3D 光环与轨道高亮彗星光球。
  2. `globe`（赛博地球）：斐波那契球面点阵搭配 10 条动态全球骨干飞线。
  3. `infinity`（无限星核）：3D 空间双纽线能量流。
  4. `text`（OVOV 铭牌）：离屏 Canvas 采样的立体粒子文字雕塑。
- **物理交互**：支持鼠标**排斥波 / 引力场**切换、双击触发**超新星爆发**、`WASD` / 方向键与 `Q` / `E` 自由移动 3D 核心。

### 🪐 远景：写实深空宇宙天体

所有远景天体均关闭场景雾效（`fog: false`），始终保持高对比度清晰呈现：

1. **写实太阳**：GLSL 3D 域扭曲 fBM 实时渲染沸腾米粒对流、黑子、耀斑与临边昏暗效应，叠加色球光晕、放射状旋转日冕与真实点光源。
2. **写实地球与月球**：程序化离线生成 $1024 \times 512$ 七大洲地表反照率、海洋高光遮罩与全球城市夜景灯光贴图，GLSL 实时计算晨昏线晚霞、海洋波光、瑞利大气散射与独立旋转 3D 云层，并伴随带环形山与真实月相的月球公转。
3. **中国空间站「天宫」（Tiangong）**：沿 $41.5^\circ$ 倾角近地轨道绕地飞行，还原天和核心舱、节点舱、问天/梦天实验舱 T 字构型、神舟/天舟飞船、程序化金色柔性太阳翼、机械臂与三色频闪航行灯。
4. **深空黑洞、旋涡星系与流星**：左下方远景悬浮与 `404.html` 呼应的星际黑洞；高空点缀三旋臂彩色旋涡星系与周期性深空流星。

---

## 4. 极客 CLI 终端命令手册

在主页点击右上角 **`>_ 终端 CLI (~)`** 或按 `~` 键即可呼出内置的 `OvovOS 2026.12 LTS` 终端。

### 核心特性与快捷键
- 内置内存虚拟文件系统（VFS：`/home/ovov`、`/etc`、`/var/log`、`/proc`、`/tmp`）。
- 支持 `|` 管道（如 `ps aux | grep nginx`、`ls -la | wc -l`）及 `;` / `&&` 串行命令。
- 快捷键：`Tab` 智能补全、`↑`/`↓` 历史记录、`Ctrl + C` 中断流式输出、`Ctrl + L` 清屏、`Esc` 关闭终端。

### 常用命令速查

| 分类 | 代表命令 | 功能说明 |
| :--- | :--- | :--- |
| **文件与目录** | `ls` `ll` `cd` `pwd` `tree` `cat` `head` `tail -f` `find` `touch` `mkdir` `cp` `mv` `rm` | 完整的虚拟文件系统读写操作 |
| **文本与工具** | `grep` `wc` `sort` `uniq` `rev` `nl` `base64` `bc` `date` `cal` `history` `echo` | 支持配合管道过滤与运算 |
| **系统监控** | `uname -a` `ps aux` `top` `htop` `free -h` `df -h` `lscpu` `lsblk` `uptime` `systemctl` | 模拟 Linux 系统状态输出 |
| **网络与遥测** | `netinfo` `myip` `latency` `curl ip.sb` `ip` `ss -tulnp` `ping` `traceroute` `tcpdump` | 查看真实双栈 IP 与延迟；`ping 404` 可跳转 404 黑洞页 |
| **3D 宇宙巡游** | `tiangong focus` / `blackhole focus` / `solar focus` / `solar fast\|slow\|pause\|reset` | 镜头丝滑推近并追踪空间站、黑洞或太阳系 |
| **粒子与主题** | `morph ring\|globe\|infinity\|text` / `theme aurora\|matrix\|cyber` / `field repel\|attract` / `boom` | 命令行实时切换主页视觉状态 |
| **趣味彩蛋** | `neofetch` `hack` `sl` `disco` `barrel` `gravity` `cowsay` `coffee` `sudo` | 蒸汽小火车、8 秒霓虹蹦迪、360° 翻滚、重力弹跳等 |

### ⚠️ 高危命令崩塌整蛊彩蛋
输入 `rm -rf *`、`rm -rf /`、`:(){ :|:& };:`、`dd if=/dev/zero of=/dev/sda`、`mkfs.ext4 /dev/sda`、`format c:` 或 `drop database`（均支持 `sudo` 前缀），会触发红色警报、屏幕剧烈震动、HUD 面板开裂坠落、粒子失控下坠及 `SYSTEM DESTROYED` 故障演出，随后自动满血恢复并弹出 **`😜 哈哈，逗你玩呢！`**。

---

## 5. 双栈 IP 与网络遥测原理

主页左上角的 **`NET TELEMETRY`** 卡片完全在浏览器端运行，无需独立后端服务：

1. **IPv4 / IPv6 双栈并行探测**
   - **IPv4 容灾链**：`api4.ipify.org` $\rightarrow$ `ipapi.co` $\rightarrow$ `ipinfo.io`（同时反查归属地与运营商 ISP）。
   - **IPv6 容灾链**：`api6.ipify.org` $\rightarrow$ `v6.ident.me`（无 IPv6 时友好提示 `未分配 / 仅 IPv4`）。
   - 支持点击一键复制、`👁` 隐私打码，以及移动端（$\le 640\text{px}$）默认折叠为单行摘要条。
2. **访问延迟（RTT）测量**
   - 每隔 `2.8s` 使用高精度 `performance.now()` 发起绕过缓存（`cache: 'no-store'` + 随机时间戳）的轻量 `HEAD` 探测（离线或本地预览时自动降级为 Cloudflare 边缘节点 `no-cors` 探测）：
   $$\text{RTT} = t_{\text{response}} - t_{\text{request}}$$
3. **网络抖动（Jitter）计算**
   - 维护最近 $N = 24$ 次延迟采样滑动窗口 $[r_1, r_2, \dots, r_n]$，采用相邻采样差值均值法（IPDV）：
   $$\text{Jitter} = \frac{1}{n - 1} \sum_{i=2}^{n} |r_i - r_{i-1}|$$
   - 同步渲染跟随主题变色的 24 点实时迷你波形图与健康度徽章（极佳 / 良好 / 较高）。

---

## 6. 快速部署与自定义指南

### 🚀 部署方式

- **GitHub Pages**：将 `index.html` 与 `404.html` 推送到仓库根目录，进入 `Settings` $\rightarrow$ `Pages`，选择 `main` 分支根目录保存即可生效。若使用 Jekyll 且需显式声明 404 路由，可在 `404.html` 首行 `<!DOCTYPE html>` 之前添加：

```yaml
---
permalink: /404.html
---
```

- **Vercel / Cloudflare Pages**：直接导入 `ovovco/homepage` 仓库，构建命令留空、输出目录保持根目录 `.` 即可自动部署。

### 🛠️ 常见自定义修改项

| 修改需求 | 目标文件 | 定位关键字 |
| :--- | :--- | :--- |
| 更改 404 返回主页链接 | `404.html` | `<a href="/" class="escape-btn ...">` |
| 更改 404 默认黑洞配色 | `404.html` | `theme-gargantua` 及 `state.theme` |
| 调整 404 坠落速度与星轨数 | `404.html` | `speedKmPerSec` / `TUNNEL_RING_COUNT` / `STREAK_COUNT` |
| 更改主页标题与 GitHub 链接 | `index.html` | `Ovov Here!` / `https://github.com/ovovco` |
| 更改 3D 粒子铭牌文字 | `index.html` | `buildTextMorph()` 中的 `tctx.fillText('OVOV', ...)` |
| 调整地球公转默认速度 | `index.html` | `appState.solarOrbitSpeed`（默认 `0.14`） |