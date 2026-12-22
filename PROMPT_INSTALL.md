# 钉钉全自动办公一键部署提示词（跨平台通用）

将下面整段提示词发给任意电脑上的 AI Agent（Windows / macOS / Linux 通用），即可自动完成钉钉官方 CLI 安装、技能配置、扫码引导与全链路只读验收：

````text
请你帮我在当前这台电脑上，从零完成「钉钉 CLI（DWS）全自动办公工作流」的全部环境安装、技能配置、安全授权引导与全链路实机验收。

### 一、最终目标
让当前电脑上的 AI Agent 具备通过钉钉官方命令行工具 `dws` 合规读写钉钉的能力，覆盖：查询/提交 OA 审批、检索与收发消息、实时监听私聊/群/@我消息并按授权自动回复（AI 分身）、读写钉钉文档/知识库/钉盘/AI 表格、管理待办与日程。

### 二、请按以下 5 步自动执行（遇到需要我本人扫码或企业管理员开权限时，暂停并给出清晰操作指引，绝不索要账号密码，绝不伪造成功）

#### 第 1 步：识别系统并安装最新版钉钉官方 CLI（`dws`）与全套 16 个官方技能
- 识别当前操作系统（Windows / macOS / Linux）与 Shell，先检查是否已安装 `dws`（`dws --version`）。
- 若未安装或需要更新，严格使用钉钉官方仓库 `DingTalk-Real-AI/dingtalk-workspace-cli` 的安装脚本：
  - **Windows（PowerShell）**：
    ```powershell
    $script = Invoke-RestMethod -Uri "https://raw.githubusercontent.com/DingTalk-Real-AI/dingtalk-workspace-cli/main/scripts/install.ps1" -TimeoutSec 20
    $script | Out-File -FilePath "$env:TEMP\dws_install.ps1" -Encoding utf8
    & "$env:TEMP\dws_install.ps1"
    Remove-Item "$env:TEMP\dws_install.ps1" -ErrorAction SilentlyContinue
    ```
  - **macOS / Linux（Bash/Zsh）**：
    ```bash
    curl -fsSL https://raw.githubusercontent.com/DingTalk-Real-AI/dingtalk-workspace-cli/main/scripts/install.sh | sh
    ```
- 核验 `dws version --format json` 与 `~/.agents/skills/dingtalk-*` 16 套官方技能全部落盘。

#### 第 2 步：核查认证状态并引导 OAuth 安全扫码授权
- 执行 `dws auth status --format json` 检查是否已登录。
- 若尚未登录：严禁索要账号密码，运行 `dws auth login --device`（或 `dws auth login`），把官方授权链接与授权码展示给我扫码确认；如提示企业未开 CLI 权限，提醒普通成员点「立即申请」或管理员在钉钉开发者后台开启。
- 我完成授权后重跑 `dws auth status --format json` 确认认证有效。

#### 第 3 步：只读全链路功能验收（不发消息、不做写操作）
依次执行 4 项只读检查（均带 `--format json`）：
1. `dws contact user get-self --format json`
2. `dws schema oa --summary` 并只读查询本人近期审批列表
3. `dws schema event --summary` 验证实时消息监听能力
4. `dws schema todo --summary` 或查询本人待办列表

#### 第 4 步：安装本仓库的 `dingtalk-auto-ops` 安全守则
将安全守则写入 `~/.agents/skills/dingtalk-auto-ops/SKILL.md`（先查 Schema、身份消歧与写前确认、写后回读验真、AI 分身监听去重防刷屏、凭证保密）。

#### 第 5 步：汇报验收结果
简明汇报：`dws` 路径与版本、技能数量、登录组织与账号、4 项只读验收结果，并提醒重启 AI 客户端加载技能。
````
