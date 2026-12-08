<img src="assets/hero-verse.webp?v=5" width="100%" alt="S.A.T.I.O Verse —— 白光辉里的一枚红宝石，细线轨道绕了一圈" />

## 你好，我是 Tanora Vic。

我现在的主线是做一个**虚拟世界**：跟现实接轨，不做魔法，走大众路线；结构上是一个主世界，加很多各自私有的世界；住在里面的，是 AI 角色。
**S.A.T.I.O Verse** 是这个世界的客户端和角色层：一个 3D 客厅，一个住在里面、能对话的角色。它今天就能下载；世界本身还在搭，下面把已有、在做、计划分开写。
模型跑在本机，密钥不出门；没有模型的时候它退化成 mock，不假装自己很聪明。

<img src="assets/moment-dialogue.webp?v=6" width="100%" alt="黄昏客厅里，发光的对话胶囊在等你开口" />

*她就在客厅里，直接开口说话就行。这张是刚跑起来的窗口截图，不是渲染图。*

## 现在到哪了

三个词的意思：**已有**＝今天就能下载、能用；**在做**＝还没做完；**计划**＝只是方向，没有时间表，做不做、做成什么样都可能变。

### 已有

- **S.A.T.I.O Verse**：世界的客户端与角色层——3D 客厅 + 对话 + 只读控制台 + 插件契约；本机优先；已发布 v0.3.1（2026-11-25），此前还有 v0.2.0、v0.1.1、v0.1.0，共 4 个发布（2026-12-08 核对）。 → [satio-verse/satio-verse](https://github.com/satio-verse/satio-verse)
- **satio-plugins**：官方插件 / 世界目录，客户端「市场」读它的 `index.json`，提交走 PR + CI 契约校验。 → [satio-verse/satio-plugins](https://github.com/satio-verse/satio-plugins)

### 在做

- **三种共用的文件格式**：角色、资产、持有记录，让不同的程序读同一份东西。
- **进入测试小屋**：让角色通过世界接口，进到一个测试用的小屋世界；目前只用来测试。
- **500×500 米的测试岛**：先做一个这么大的测试世界；生成它的工具已有一个原型，还很粗。
- **跨世界携带规则**：角色和东西从一个世界带到另一个世界，哪些能带、带过去什么样，正在把规则写清楚。

### 计划

- **VR**：想让人能戴上头显，走进这个世界。
- **虚拟偶像直播**：想让虚拟偶像能在世界里开直播。
- **世界联邦**：把一个主世界和很多私有世界连起来；私有世界想接进主世界，要先符合主世界的规则。

以上三条只是方向，没有时间表，做不做、做成什么样都可能变。

### 其他在维护的项目

- **ai-agent-cli**：多 LLM 的 AI Agent 命令行（TypeScript，MIT），改一处配置就能切换模型，带工具系统、多智能体协作与 MCP。 → [Tanora001/ai-agent-cli](https://github.com/Tanora001/ai-agent-cli)
- **singbox-netlayer**：Windows 上 sing-box TUN 网络层模板（国内 IP 白名单直连、隧道内 DoH、主备回退、一键验证 / 回滚）；不提供任何节点或订阅。 → [Tanora001/singbox-netlayer](https://github.com/Tanora001/singbox-netlayer)

## 我想造的东西

三件事：

- **一个能住进去的世界**：跟现实接轨，不做魔法。
- **住在里面的人和 AI 角色**。
- **世界和世界之间能连起来**：一个主世界，加很多私有世界。

## 世界是怎么搭起来的

世界不是画出来的，是按契约拼起来的：能改的归服务器，好看的归客户端，同一份清单对账。

<img src="assets/pipeline.svg?v=6" width="100%" alt="资产管线：体素原生 / 网格原生 / 混合" />

<img src="assets/show-nexus.webp?v=6" width="100%" alt="Material Nexus：材质映射台" />

*材质映射台（演示界面）：把外部资产的表面对到自家调色板。拿不准的会打上记号，但从不阻断导入。*

## 控制台

她此刻在想什么、记忆里有什么、市场里有什么 —— 一块屏看完，只读不写。

<img src="assets/show-panopticon.webp?v=6" width="100%" alt="Panopticon：模型插槽、记忆编队、插件市场" />

*截图拍于 2026-11-23：模型插槽 1/4、插件市场 12 安装 / 11 启用 / 22 禁止，都是截图当时的运行态，不是现在的状态。*

## 一些数字

下面的数字都在 2026-12-08 用 GitHub 公开接口核对过。

| 项目 | 数字 | 来源 |
|---|---|---|
| 公开仓库 | 13（其中原创 4，其余 9 个为 fork） | GitHub 公开接口，2026-12-08 |
| S.A.T.I.O Verse 发布 | 共 4 个：v0.3.1（2026-11-25）、v0.2.0、v0.1.1、v0.1.0（2026-11-23） | satio-verse/satio-verse 发布列表，2026-12-08 |
| 组织 satio-verse 公开仓库 | 3（satio-verse、satio-plugins、.github） | GitHub 公开接口，2026-12-08 |
| ai-agent-cli 支持的模型提供商 | 10+ | 该仓库 README 的自述，2026-12-08 |

## 技术栈

<img src="assets/stack.svg?v=6" width="100%" alt="技术栈" />

文字版（以仓库里实际在用的为准）：

- **桌面与前端**：three.js（3D 客厅与角色）、VRM 角色格式、JavaScript / HTML
- **本机服务**：Python（`python -m wm.services up`）
- **本机模型**：llama.cpp 推理；语音合成 GPT-SoVITS；语音识别 SenseVoice
- **命令行与插件**：TypeScript（ai-agent-cli，含 MCP）、`wmworld.json` 插件契约 + CI 校验
- **网络层**：PowerShell + sing-box（singbox-netlayer）

## 三条底线

**本机优先** —— 对话、语音、记忆都留在你自己的机器上。自托管不是姿态，是默认路径。

**契约先行** —— 插件、世界、能力共用一份契约；往里加东西，不用改内核。

**不表演** —— 能力边界写清楚：能做什么、暂时不能做什么。宁可少说，也不装作会。

## 最近在折腾

- 世界这条线：三种共用文件格式、测试小屋、500×500 米测试岛的生成工具原型（细节见上面「在做」）
- 3D 客厅里的角色与动作 —— 先把观感跑通，再谈真实模型
- 插件市场与「装前契约报告」：先看清一个包要动什么，再决定装不装

## 怎么参与

- **想试用**：到 [satio-verse](https://github.com/satio-verse/satio-verse) 的发布页下载，或按 README 里的快速开始用 mock 引擎先跑起来（不需要模型）。Windows 有安装包；Linux / macOS 从源码运行。
- **想写插件 / 世界**：fork [satio-plugins](https://github.com/satio-verse/satio-plugins)，按 `wmworld.json` 契约写，提 PR，CI 会校验。
- **提问题、提想法**：到主仓库的 [Issues](https://github.com/satio-verse/satio-verse/issues) 或 [Discussions](https://github.com/satio-verse/satio-verse/discussions)；安全问题见主仓库的 SECURITY.md。
- **想商用**：见页脚许可，欢迎先到 Discussions 聊一声。

---

*代码 Apache-2.0 · 文字与设定 CC BY-NC 4.0 · 想商用，欢迎先来聊一声*
