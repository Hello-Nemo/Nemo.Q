<p align="center">
  <img src="public/logo.svg" width="160" alt="Nemo.Q Logo" />
</p>

<h1 align="center">Nemo.Q</h1>

<p align="center">
  <strong>精准问询，还原真相。</strong><br />
  一款专为高保真智能决策设计的工业级数据智能引擎。
</p>

<p align="center">
  <a href="#-核心特性">核心特性</a> •
  <a href="#-技术栈">技术栈</a> •
  <a href="#-快速开始">快速开始</a> •
  <a href="#-设计原则">设计原则</a>
</p>

---

Nemo.Q 将原始的数据库交互转化为“深空手术室”般的决策驾驶舱体验，提供透明、可溯源且具备极致精确性的数据洞察。

## ✨ 核心特性

- **智能推理流水线 (Agentic Pipeline)**：实时可视化 AI 代理从思维到行动的决策全过程，让每一步分析都清晰可见。
- **洞察画布 (Insight Canvas)**：动态、沉浸式的协作空间，用于可视化数据异常、趋势及复杂的分析逻辑。
- **问询流 (Ask Flow)**：交互式澄清机制，在执行前解决业务逻辑歧义，确保 100% 的决策准确率。
- **SQL 审计协议 (SQL Audit)**：严格的服务端 Schema 校验与透明的执行日志，满足企业级的审计与合规要求。
- **语义层架构 (Semantic Layer)**：自动化的语义引导技术，无缝衔接原始数据架构与自然语言意图。
- **手术级美学 (Surgical Aesthetics)**：极致极简的 UI 设计，融合了 **Safety Orange (警戒橙)** 专业配色、几何构架与高级感质感。

## 🚀 技术栈

- **前端**: Next.js 15+, React 19, TailwindCSS (Vanilla CSS 精调)
- **AI 编排**: Vercel AI SDK, ActFlow 多代理框架
- **数据层**: 支持异构数据库驱动 (PostgreSQL, MySQL, ClickHouse)
- **视觉设计**: 动态 SVG 图腾, 响应式流体布局, 工业级微交互

## 🛠 快速开始

### 1. 环境准备
确保您的设备已安装 `node >= 20` 及 `pnpm` 或 `npm`。

### 2. 安装依赖
```bash
pnpm install
```

### 3. 配置环境
在根目录创建 `.env.local` 文件并配置您的 AI 模型密钥及数据库连接：
```env
OPENAI_API_KEY=your_key_here
DATABASE_URL=your_db_connection_string
```

### 4. 启动开发服务器
```bash
pnpm dev
```

## ⚡ Quick Start：安装与启动 dsh super agent bot

**dsh super agent bot**（`dsh-superagent`）是运行在 [DeepSeek Harness](https://www.deepseek.com/en/harness/) 上的主动式编码 Agent：它监听一个 GitHub 仓库（可选接入 Feishu），把获得授权的请求转成 Ticket，在独立目录与 Agent Session 中执行，并在原对话交付结果。

> 上面的「快速开始」用于运行 Nemo.Q 应用本身；本节介绍如何安装并启动 dsh super agent bot。

### 前置条件

- Node.js `22.19+`（或 `24+`）、pnpm、git `2.32+`、Python `3.8+`、tmux
- [GitHub CLI](https://cli.github.com/) `gh` `2.48+`
- 一个已配置模型提供方的 DeepSeek Harness 运行环境（安装步骤会安装 `dsh`）
- 一个供 Agent 使用的 GitHub 账号，以及该账号有写权限的仓库
- 可选：Feishu 自建应用机器人（`lark-cli`）

### 1. 安装

```bash
# 安装 DeepSeek Harness
npm install -g @deepseek-ai/dsh@0.2.1-rc.3

# 获取 dsh-superagent 并构建
git clone https://github.com/deepseek-ai/dsh-superagent-prototype.git dsh-superagent
cd dsh-superagent
pnpm install && pnpm build

# 创建独立的 superagent profile，并安装插件
dsh superagent --from-default-profile web --dump-config > /dev/null
dsh plugin --profile superagent add "link:$PWD"
```

`--from-default-profile` 只用于首次创建；已有 profile 会连同其 `cordis.patch.yml` 一起被覆盖，升级时不要重复执行。

### 2. 配置

```bash
cp examples/profile.cordis.patch.yml ~/.dsh/profiles/superagent/cordis.patch.yml
```

编辑该文件，至少填充 `stateDir` 的绝对路径（例如 `/Users/you/.dsh/state/superagent`），并按需修改面板端口（默认 `3082`）。需要 Feishu 时，启用文件中的 `dsh-superagent-feishu`。完整的机器配置见 [docs/006-deployment.md](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/006-deployment.md#machine-configuration)。

### 3. 启动

```bash
scripts/dsh-superagent start
scripts/dsh-superagent status
```

打开面板 `http://127.0.0.1:3082`，在侧边栏选择 **Superagent**。首次启动会提示完成设置：

1. **Sources**：填写要监听的 GitHub 仓库（`owner/name`）和 Agent 账号的 `gh` CLI 路径（例如 `~/.local/bin/gh-agent`）。
2. **Policy**：把允许发起请求的 GitHub login 加入允许列表。
3. **Execution**：设置 Ticket 的检出目录与 prepare 命令。
4. **Prompts**：填写团队要求的提交身份、审查机器人等配置。

`status` 退出码 `0` 表示运行正常；`1`、`2`、`3` 分别表示进程异常、组件错误和等待设置，详见 [docs/006-deployment.md](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/006-deployment.md#start-and-stop)。

停止与重启：

```bash
scripts/dsh-superagent stop
scripts/dsh-superagent restart
```

也可以让编码 Agent 按 [SETUP.md](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/SETUP.md) 引导完成账号、Feishu 机器人和首次设置的配置。

## 📐 设计原则

Nemo.Q 的设计遵循 **“减法美学”**：
- **确定性 (Certainty)**：使用硬边缘与高对比度配色（警戒橙）。
- **通透感 (Transparency)**：通过悬浮布局与动态扫描线减少视觉压抑。
- **响应性 (Responsiveness)**：每一个交互都应具备物理级的丝滑反馈。

---

*Precision In, Truth Out.* — **Nemo.Q 团队**
