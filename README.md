# DingTalk Auto Ops — 钉钉官方 CLI（DWS）全自动办公部署与安全守则

面向 AI Agent（Antigravity / Codex / Claude Code）的钉钉全自动办公轻量引导套件：一键调用钉钉官方开源 CLI [`DingTalk-Real-AI/dingtalk-workspace-cli`](https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli) 安装 `dws` 与全套 16 个官方产品技能，并配套实测沉淀的安全执行守则（审批、消息、AI 分身监听防刷屏、凭证隔离）。

> 本仓库不重复搬运钉钉官方二进制或第三方技能源码，所有安装均指向钉钉官方发布源与官方 OAuth 扫码登录。

---

## 覆盖场景
- **OA 审批**：查询个人/团队审批进度、提取表单 Schema、按模板制单、上传附件/凭证图、正式提交并服务端回读验真。
- **实时消息与 AI 分身监听**：通过 `dws event +listen-im` 实时监听私聊/指定联系人/群/@我消息，支持去重与按授权自主回复。
- **通讯录与主动触达**：通过 `dws aisearch person` 精准消歧收件人身份后再发消息并核验送达回执。
- **文档 / 知识库 / 钉盘 / AI 表格 / 日程 / 待办 / 听记**：原生结构化 `--format json` 读写。

---

## 快速使用

### 1. 一键交给 Agent 自动安装（推荐）
把 [`PROMPT_INSTALL.md`](PROMPT_INSTALL.md) 发给目标电脑上的 Agent，它会自动完成：
1. 安装钉钉官方 `dws` CLI 与全套 16 个官方 `dingtalk-*` 技能；
2. 发起官方 OAuth 设备码 / 扫码登录（全程不经手账号密码）；
3. 执行 4 项只读全链路验收；
4. 安装本仓库的 [`SKILL.md`](SKILL.md) 安全执行守则。

### 2. 手动安装官方 `dws` CLI
- **Windows（PowerShell）**：
  ```powershell
  irm https://raw.githubusercontent.com/DingTalk-Real-AI/dingtalk-workspace-cli/main/scripts/install.ps1 | iex
  ```
- **macOS / Linux**：
  ```bash
  curl -fsSL https://raw.githubusercontent.com/DingTalk-Real-AI/dingtalk-workspace-cli/main/scripts/install.sh | sh
  ```
- **安全扫码授权**：
  ```bash
  dws auth login --device
  dws auth status --format json
  ```
- **安装安全守则 Skill**：将 [`SKILL.md`](SKILL.md) 复制到 `~/.agents/skills/dingtalk-auto-ops/SKILL.md` 并重启 AI 客户端。
