<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-banner-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-banner-zh.svg" />
    <img src="./assets/hero-banner-zh.svg" alt="backtrack — agent 记忆的反向传播" width="100%" />
  </picture>
</p>

<p align="center">
  <strong>简体中文</strong> · <a href="./README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/jiangan-code/backtrack/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/jiangan-code/backtrack/ci.yml?style=flat-square&label=ci&color=2F6F4E" /></a>
  <a href="./docs/guide.md#limitations"><img alt="Platform" src="https://img.shields.io/badge/platform-macOS%20%7C%20Linux-52525B?style=flat-square" /></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-52525B?style=flat-square" /></a>
</p>

---

`backpass` 对你的 agent 记忆做一次“反向传播”。
它找出真正在本仓库里跑过的 agent 会话，读懂其中发生了什么，然后在 **token 预算之内**，为 `AGENTS.md`、`CLAUDE.md` 和项目 skills 提出**有原文证据支撑**的修改；只有你逐条确认后，修改才会写入。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/three-commands-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/three-commands-zh.svg" />
    <img src="./assets/three-commands-zh.svg" alt="一轮训练的三条命令：backpass init、backpass、backpass apply" width="100%" />
  </picture>
</p>

| 特性             | 说明                                                                                                                                                                                                       |
| :--------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **本地优先**     | 直接从磁盘读取 7 种 agent harness 的会话记录（`claude`、`codex`、`pi`、`opencode`、`grok`、`cursor` CLI、`hermes`），也可通过 SSH 读取你自己的其他机器。没有 API、不上传；明显的密钥在交给模型前会被脱敏。 |
| **证据门槛**     | 每条修改都附带真实会话的原文引用；`add`、`rewrite`、`remove` 至少需要来自 2 个不同会话的证据。                                                                                                             |
| **预算受控**     | 常驻上下文（记忆文件加每个 skill 的描述行）默认上限 5,000 token；超出预算时，新增必须说明靠删除或抽成 skill 来抵消。                                                                                       |
| **Skill 作溢出** | 只在少数会话里用得上的长流程，会被提议抽成 skill：常驻部分只剩一行描述，正文在触发时才加载。                                                                                                               |
| **不挑 Agent**   | 自己不持有任何 API key，所有模型调用都经由 [`acpx`](https://github.com/openclaw/acpx) 交给你已登录的 harness，并自动挑选可用的模型。                                                                       |
| **人始终说了算** | 分析阶段从不写仓库；`backpass apply` 是唯一会写文件的命令，被拒绝的修改会被记住。                                                                                                                          |

完整文档见仓库内 [docs/guide.md](./docs/guide.md)（英文）。

---

## 工作原理

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/backward-pass-flow-zh-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/backward-pass-flow-zh.svg" />
    <img src="./assets/backward-pass-flow-zh.svg" alt="backpass 工作原理：agent 会话经过采样、蒸馏、计算 loss、聚合梯度、梯度下降，再由你在 apply 把关后写回记忆文件" width="100%" />
  </picture>
</p>

把记忆文件和 skills 看作模型的**权重**：agent 每跑一次会话就是一次前向传播，留在磁盘上的会话记录就是 loss 信号。
`backpass` 跑一轮就是一次**有界的梯度步**：

1. **采样**：按工作目录、兄弟克隆和记录下的 git remote，把会话关联到本仓库；会话多时按时间加权抽样，抽样结果确定且稳定。
2. **蒸馏**：确定性地压缩每条会话（工具调用折成一行、脱敏、去掉注入的脚手架），通常缩小 96–99%。
3. **计算 loss**：每条会话一次低成本模型调用，找出哪些指令起了作用、缺了什么；每条引用都必须能在原会话里找到。
4. **聚合梯度**：按指令汇总正负证据和相关度，把跨会话的重复缺口聚类。
5. **梯度下降**：高推理模型在 `.backpass/synthesis/` 的暂存副本里直接改文件，`backpass` 再测量 diff，并执行证据、预算和每轮编辑数的硬性门槛。

修改只有在你 **accept** 后才会写回仓库；下一批 agent 会话读到新的权重，循环继续。

---

## 安装

```sh
npm install -g backpass
# 或者不安装，直接运行
npx backpass
```

也可以从本仓库源码安装（零运行时依赖）：

```sh
git clone https://github.com/jiangan-code/backtrack.git
cd backtrack
npm install -g .
```

需要 **Node >= 22.5**，并且 `PATH` 里有 [`acpx`](https://github.com/openclaw/acpx)。
默认的 `backpass apply` 审查界面还需要 [`lavish-axi`](https://github.com/kunchenguid/lavish-axi)（`npm install -g lavish-axi`）；想在终端里审查，运行 `backpass apply --no-ui`。

---

## 快速上手

```sh
$ cd your-repo
$ backpass init
· wrote .backpassrc.json

AGENTS.md      [................................] 3 / 5,000 tok · 0 instructions

Next: `backpass` to run a backward pass, or `backpass scan` to see what it would read.

$ backpass scan     # 先看看会读哪些会话（只采样，不调用模型）
$ backpass          # 采样 → 计算 loss → 聚合梯度 → 梯度下降（从不写仓库）
$ backpass apply    # 逐条审查修改，accept 或 reject，然后写入
```

`backpass init` 会写入 `.backpassrc.json`，并把 `.backpass/` 加进 `.git/info/exclude`（只在本地生效，不会提交）。
`backpass apply` 默认在浏览器里打开审查界面：每条修改一张卡片，包含 diff、原文证据及其来源和实时预算条。
只想训练一个文件或一个 skill，用 `--target`；想训练跨项目的用户级记忆，用 `--scope user`。详见[完整文档](./docs/guide.md#user-level-memory)。

---

## 本地开发

```sh
pnpm install --frozen-lockfile
pnpm run check          # 运行全部校验（lint、格式、类型检查、测试）
pnpm test               # 运行 node:test 测试
pnpm run lint           # 运行 ESLint
pnpm run format:check   # 检查 Prettier 格式
pnpm run typecheck      # 运行 TypeScript checkJs 校验
```

贡献流程见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

---

## 致谢

本仓库基于上游开源项目 [backpass](https://github.com/kunchenguid/backpass)（[MIT License](./LICENSE)）整理构建，特此向原作者致谢。
