# Velotric Skills 安装指南（v0.9.1）

以下步骤面向 AI Agent。macOS 是主支持路径；Windows 10/11 提供原生 PowerShell 安装路径，自动同步到 Codex / WorkBuddy / Claude Code 的 skill 加载目录。

> ⚠️ AI 注意：每一步开始前**用一句话告诉用户在做什么、为什么、还有多久**，不要闷头跑命令。这是建立信任的关键。

> ⚠️ 更重要：不要把这份指南整段丢给用户读。用户只需要完成当前一个动作；AI 必须自己读指南、自己执行命令、自己判断下一步。

---

## 第 -2 步：AI 安装向导协议

AI 必须按"一次一个动作"推进，不要让用户自己理解全流程。

每个需要用户配合的步骤都按这个格式说：

```text
我现在需要你做一件事：<动作>。
为什么：<一句话原因>。
完成标志：<你看到什么就算完成>。
做完告诉我"好了"，我会继续检查。
```

执行规则：

1. **不要让用户读步骤**：AI 自己读本文档，用户只看当前动作。
2. **不要连续抛多个要求**：注册、登录、OAuth、收邮件、重启 AI 要拆开。
3. **每步都要验证**：用户说"好了"后，用命令确认，再继续下一步。
4. **不要要求用户解释技术错误**：失败时跑检查命令，给用户一个下一动作。
5. **不要索要 token**：GitHub token / PAT 不得进入 AI 聊天、飞书、文档或截图。
6. **用户卡住时降级为最小动作**：例如"只点 Authorize"，不要解释 OAuth 原理。

用户必须亲手完成的只有这些系统级动作：

| 动作 | AI 应该怎么说 |
|---|---|
| GitHub OAuth | "浏览器会打开 GitHub，请点 Authorize。不要把 token 发给我。" |
| GitHub 组织邀请 | "打开邮箱，点 GitHub 邀请里的 Accept invitation。" |
| macOS 密码 / sudo | "输入你的 Mac 登录密码，屏幕不显示字符是正常的。" |
| Windows UAC / winget | "Windows 会弹确认框，请点允许或安装。" |
| 重启 AI | "关闭当前 Codex / WorkBuddy / Claude Code 窗口后重新打开，让它加载 skill。" |

如果用户说"我不知道做完没有"，AI 直接重新运行当前步骤的验证命令，不要让用户猜。

## 第 -1 步：先识别操作系统

AI 先根据自身宿主环境判断用户机器是 macOS / Windows / Linux，再严格走对应平台的原生命令分支。**严禁**在 Windows PowerShell 中执行含 `/dev/null`、`|| true`、Homebrew、`xcode-select` 或 `.zshrc` 的 Bash 语法。

如需命令确认：

**macOS / Linux（Bash / Zsh）**：

```bash
uname -s
```

**Windows（PowerShell）**：

```powershell
[System.Environment]::OSVersion.Platform
```

- `Darwin` → 走 macOS 分支
- `Win32NT`（或宿主标识 Windows）→ 走 Windows PowerShell 分支
- `Linux` → 可试 macOS/Linux bash 分支，但先提醒"实验性"

---

## 第 0 步：确认仓库访问权（最快路径）

先尝试自己检查，不要先让用户读说明。跟用户说：

> "你需要能访问 velotricai 的私有 skill 仓库才能装公司 skill。我先帮你检查并申请——只要 30 秒。"

按平台获取当前 GitHub CLI 登录用户名：

**macOS（Bash / Zsh）**：

```bash
USERNAME=$(gh api /user --jq .login 2>/dev/null || true)
echo "${USERNAME:-}"
```

**Windows（PowerShell）**：

```powershell
$Username = if (Get-Command gh -ErrorAction SilentlyContinue) { gh api /user --jq .login 2>$null } else { $null }
$Username
```

**情况 A：拿到了用户名 + 已有私有仓库访问权**

优先检查私有仓库是否可读，不要为了"组织成员检查"额外刷新 GitHub scope。真实安装需要的是 `velotricai/velotric-skills` 访问权；如果这里可读，就直接跳到第 1 步确认基础工具链。

**macOS（Bash / Zsh）**：

```bash
gh repo view velotricai/velotric-skills --json name --jq .name 2>/dev/null
```

**Windows（PowerShell）**：

```powershell
gh repo view velotricai/velotric-skills --json name --jq .name 2>$null
```

返回 `velotric-skills` → 跳到第 1 步。

**情况 B：拿到了用户名但私有仓库不可读 → 引导用户提交申请**

直接给用户一个**预填好的 issue URL**：

> "我现在需要你做一件事：打开下面的加入申请页面（不要在公开页面填写姓名或部门），直接点底部 **Submit** 提交申请，然后在内部飞书把你的 **GitHub 用户名**发给平台维护者确认。
>
> 为什么：私有 skill 仓库只对 velotricai 组织成员开放，平台维护者确认是公司同事后会自动发放邀请。
>
> 完成标志：页面上出现一个新的 issue 并看到机器人回复已收到你的加入申请，且你已在内部飞书把 GitHub 用户名或该 Issue 链接发给平台维护者。
>
> https://github.com/velotricai/skills-install/issues/new?template=join-org.yml&title=%5B%E5%8A%A0%E5%85%A5%E7%94%B3%E8%AF%B7%5D
>
> 等平台维护者批准、你收到邮件或 issue 显示'已向你发出组织邀请'后告诉我'好了'，我会继续检查。"

用户说"好了"后，AI 等 30 秒，再按平台检查：

**macOS（Bash / Zsh）**：

```bash
gh repo view velotricai/velotric-skills --json name --jq .name 2>/dev/null
```

**Windows（PowerShell）**：

```powershell
gh repo view velotricai/velotric-skills --json name --jq .name 2>$null
```

如果仍不能访问私有仓库，继续给用户一个动作：

> "我现在需要你做一件事：打开 GitHub 注册邮箱，找到 velotricai 的邀请邮件，点 **Accept invitation**。
>
> 为什么：提交申请只是发出邀请，必须接受后才有私有仓库权限。
>
> 完成标志：GitHub 页面显示你已加入组织。做完告诉我'好了'。"

用户说"好了"后再检查私有仓库访问权。2 分钟内仍失败，才让用户把 GitHub username 和申请 issue 链接发给平台维护者。

**情况 C：用户还没登录 GitHub / 没安装 gh**

告诉用户：
> "你的 GitHub 账号还没准备好。我先帮你检查并装好基础工具再登录（约 5 分钟）。"

跳到第 1 步，做完第 1 步与第 2 步后再回到第 0 步检查访问权。

---

## 第 1 步：环境准备（Git + GitHub CLI + Python 3）

> 说明：除 `git` 与 `gh` 外，还需确认 `python3` / `python` 可用，确保跨平台零阻塞版本提醒脚本 `check_update.py` 能在后台正常工作。

### macOS 分支

先检查三项基础工具是否已就绪：

```bash
git --version
gh --version
python3 --version
```

若三项全部返回版本号，且已完成第 0 步访问权确认，直接跳到第 3 步；若尚未登录 `gh`，跳到第 2 步。

若有缺失，先跟用户说：

> "我接下来会补齐缺失的命令行工具（如 GitHub CLI 或 Python 3）。装的时候**可能会要你输一次 macOS 登录密码**——这是 macOS 自己的安全机制，不是我要你的密码。一次性事件，再也不会要了。"

```bash
git --version >/dev/null 2>&1 || xcode-select --install   # macOS 自带或弹窗装 Xcode CLT（含 git 与 python3）
BREW="$(command -v brew || true)"
[ -z "$BREW" ] && [ -x /opt/homebrew/bin/brew ] && BREW=/opt/homebrew/bin/brew
[ -z "$BREW" ] && [ -x /usr/local/bin/brew ] && BREW=/usr/local/bin/brew
if ! command -v gh >/dev/null 2>&1 || ! command -v python3 >/dev/null 2>&1; then
  if [ -z "$BREW" ]; then
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    BREW="$(command -v brew || true)"
    [ -z "$BREW" ] && [ -x /opt/homebrew/bin/brew ] && BREW=/opt/homebrew/bin/brew
    [ -z "$BREW" ] && [ -x /usr/local/bin/brew ] && BREW=/usr/local/bin/brew
  fi
  command -v gh >/dev/null 2>&1 || "$BREW" install gh
  command -v python3 >/dev/null 2>&1 || "$BREW" install python
fi
git --version
gh --version
python3 --version
```

⚠️ 用户配合点：
- Xcode CLT 系统弹窗（如果出现）：点"安装"，等 5-10 分钟
- Homebrew sudo 密码：输 macOS 登录密码（**不是 GitHub 密码**）

如果 Homebrew 安装卡在 sudo 密码，但当前 AI 终端没有可见输入点，不要反复让用户在看不见的地方输入密码。改用 macOS Terminal 打开可见窗口：

```bash
osascript -e 'tell application "Terminal" to do script "/bin/bash -c \"$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)\""'
```

跟用户说：

> "我现在需要你做一件事：在新弹出的 Terminal 窗口里完成 Homebrew 安装。
>
> 为什么：Homebrew 要写入系统目录，macOS 必须由你本人输入登录密码。
>
> 完成标志：Terminal 显示安装完成，或回到命令提示符。不要提前关闭窗口；做完告诉我'好了'。"

用户说"好了"后，AI 必须验证 `/opt/homebrew/bin/brew` 和 `/usr/local/bin/brew`，不要只看当前 shell 的 PATH：

```bash
command -v brew || test -x /opt/homebrew/bin/brew || test -x /usr/local/bin/brew
```

如果只创建了 `/opt/homebrew` 目录但没有 `bin/brew`，说明安装没完成。重新打开 Terminal 再跑一次，并明确让用户等到回到提示符再说"好了"。

### Windows PowerShell 分支

跟用户说：

> "我接下来会检查 Windows 上有没有 Git、GitHub CLI 和 Python 3。如果没有，我会用 winget 安装。Windows 可能会弹一次安装确认或 UAC 授权。"

在 PowerShell 里独立检查三项基础工具（注意 Windows 未装 Python 时 `python` 可能指向 Microsoft Store 占位符，因此需确认真实输出 `Python 3.`，或回退检查 `py -3 --version`）：

```powershell
git --version
gh --version
$PythonOk = $false
if (Get-Command python -ErrorAction SilentlyContinue) {
  $pyOut = try { & python --version 2>&1 } catch { "" }
  if ("$pyOut" -match "^Python 3\.") {
    $pyOut
    $PythonOk = $true
  }
}
if (-not $PythonOk -and (Get-Command py -ErrorAction SilentlyContinue)) {
  $pyOut = try { & py -3 --version 2>&1 } catch { "" }
  if ("$pyOut" -match "^Python 3\.") {
    $pyOut
    $PythonOk = $true
  }
}
if (-not $PythonOk) {
  Write-Host "Python 3 未安装（将通过 winget 安装，供 check_update.py 版本提醒使用）"
}
```

按实际缺失项使用 `winget` 补齐：

```powershell
# 缺失 Git 时：
winget install --id Git.Git -e --source winget

# 缺失 GitHub CLI 时：
winget install --id GitHub.cli -e
# 若因 msstore 源证书、网络或商店源报错，不要让用户自己排查，直接改用 winget 官方源：
winget install --id GitHub.cli -e --source winget

# 缺失 Python 3 时（确保跨平台零阻塞更新提醒 check_update.py 在 Windows 上也能运行）：
winget install -e --id Python.Python.3.12 --source winget
```

如果安装完成后当前 PowerShell 仍提示 `gh` 找不到，通常只是当前会话 PATH 没刷新。AI 只在**当前机器标准可信安装路径**中定位 `gh.exe`（**严禁**递归扫描其他系统用户目录），不要要求用户重启电脑：

```powershell
$GhPath = (Get-Command gh.exe -ErrorAction SilentlyContinue).Source
if (-not $GhPath) {
  $TrustedGhCandidates = @(
    "$env:ProgramFiles\GitHub CLI\gh.exe",
    "${env:ProgramFiles(x86)}\GitHub CLI\gh.exe",
    "$env:LOCALAPPDATA\Programs\GitHub CLI\gh.exe"
  )
  $GhPath = $TrustedGhCandidates | Where-Object { $_ -and (Test-Path -LiteralPath $_) } | Select-Object -First 1
}
if (-not $GhPath) { throw "GitHub CLI 已安装但当前会话找不到 gh.exe，请打开新 PowerShell 后重试。" }
& $GhPath --version
```

后续本页里的 `gh ...` 命令，在 Windows 上如果当前会话找不到 `gh`，就用 `& $GhPath ...` 代替。

⚠️ 用户配合点：
- Windows 可能弹出安装确认 / UAC 授权
- 如果系统没有 `winget`，让用户先从官网安装 Git for Windows、GitHub CLI 与 Python 3.12，再继续

---

## 第 2 步：GitHub 认证（HTTPS 默认）

若第 0 步已确认 `gh` 登录有效且能访问私有仓，可跳过本步直接去第 3 步。

### 登录命令（macOS / Windows PowerShell 相同）

```bash
# 默认走 HTTPS（避免 SSH 22 端口屏蔽问题，国内网络更稳）
gh auth login --git-protocol https --web
gh auth setup-git
```

跟用户说：

> "我现在需要你做一件事：浏览器会打开 GitHub，请点 **Authorize**。
>
> 为什么：GitHub CLI 需要得到你本人授权，才能 clone 公司私有仓库。
>
> 完成标志：终端显示 Logged in 或我这边能读到你的 GitHub 用户名。
>
> 不要把 GitHub token 发给我。做完告诉我'好了'。"

⚠️ 安全红线：不要把 GitHub token / PAT 粘贴到 AI 聊天、飞书、文档或截图里。`gh auth login` 的授权应该在浏览器或终端里的 GitHub CLI 提示中完成。如果网络或浏览器回传超时，先重试 `gh auth login --git-protocol https --web`，并按命令输出的 device code 到 GitHub 页面完成授权；不要把 token 发给 AI。

如果用户已经把 token 发进聊天或文档，立刻停止继续使用该 token，并让用户去 GitHub 撤销后重新授权。

用户说"好了"后，AI 必须按平台分别验证：

**macOS（Bash / Zsh）**：

```bash
gh auth status
gh api /user --jq .login
gh repo view velotricai/velotric-skills --json name --jq .name 2>/dev/null || true
```

**Windows（PowerShell）**：

```powershell
gh auth status
gh api /user --jq .login
gh repo view velotricai/velotric-skills --json name --jq .name 2>$null
```

如果浏览器授权没有回传，不要让用户生成 token。只给一个动作：

> "这次授权没有回传。我会重新发起登录；如果终端显示 8 位 device code，你只需要复制这个 code 到 GitHub 页面，不要生成 token。"

如果 `gh auth login --web` 输出 device code 但浏览器没有自动打开，AI 可以主动打开设备授权页：

**macOS**：

```bash
open https://github.com/login/device
```

**Windows PowerShell**：

```powershell
Start-Process "https://github.com/login/device"
```

然后只让用户输入当前这一次 code。不要复用旧 code；如果 GitHub 提示找不到 code，立即重新发起 `gh auth login --git-protocol https --web` 生成新 code。

如果第二次仍然因为 `github.com/login/device/code` 网络超时，不要切到 PAT。按这个顺序处理：

1. 让用户换网络、开手机热点或公司可访问 GitHub 的网络后重试。
2. 仍失败时，让用户把 GitHub username 发给平台维护者，由维护者协助完成登录或现场处理。
3. 普通用户安装流程禁止引导创建 classic PAT；PAT 只允许平台维护者在受控环境里使用，且不得进入聊天记录。

登录后不要为了组织成员检查额外触发第二次 GitHub scope 授权。若 `gh repo view velotricai/velotric-skills` 不可读，回到第 0 步走申请/邀请流程。

---

## 第 3 步：克隆并运行安装脚本（区分首次克隆与已有仓库更新）

> ⚠️ **保留已装业务 Skill 原则**：若本地 `~/velotric-skills`（Windows 为 `$HOME\velotric-skills`）已经存在，**直接运行 `--update` / `-Update`**，在拉取最新代码的同时完整保留用户已选装的所有业务 Skill，不要手工 `git pull` 后再跑重置动作。

### macOS 分支

```bash
# 默认装到 ~/velotric-skills（不问用户，避免增加心智成本）
if [ -d ~/velotric-skills/.git ]; then
  # 已有本地仓库：保留用户已选装的所有业务 Skill 并同步最新代码
  bash ~/velotric-skills/velotric-skill-meta/scripts/install.sh --update
else
  if [ -e ~/velotric-skills ]; then
    mv ~/velotric-skills ~/velotric-skills.velotric-bak.$(date +%Y%m%d-%H%M%S)
  fi
  gh repo clone velotricai/velotric-skills ~/velotric-skills
  bash ~/velotric-skills/velotric-skill-meta/scripts/install.sh
fi
```

首次安装时，`install.sh` 默认只装 **velotric-skill-meta**。业务 skill 按需安装，避免新同事一上来装一堆暂时用不到的东西；若本地此前已有安装清单，重跑安装也会保留既有业务 skill。

如果用户当前需要参与招聘、看简历或做面试准备（各部门业务面试官与 HR 通用），继续执行：

```bash
bash ~/velotric-skills/velotric-skill-meta/scripts/install.sh --add velotric-ops-hiring-workflow
```

### Windows PowerShell 分支

若本地 `$HOME\velotric-skills` 已存在，直接运行 `& "$HOME\velotric-skills\velotric-skill-meta\scripts\install.ps1" -Update`（若自定义了 `VELOTRIC_SKILLS_HOME` 则沿用该路径）：

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
$DefaultHome = if ($env:VELOTRIC_SKILLS_HOME) { $env:VELOTRIC_SKILLS_HOME } else { "$HOME\velotric-skills" }
if (Test-Path (Join-Path $DefaultHome ".git")) {
  # 已有本地仓库：保留用户已选装的所有业务 Skill 并同步最新代码
  if (-not $env:VELOTRIC_SKILLS_HOME) {
    & "$HOME\velotric-skills\velotric-skill-meta\scripts\install.ps1" -Update
  } else {
    & "$DefaultHome\velotric-skill-meta\scripts\install.ps1" -Update
  }
} else {
  if (Test-Path $DefaultHome) {
    Move-Item -Path $DefaultHome -Destination "$DefaultHome.velotric-bak.$(Get-Date -Format 'yyyyMMdd-HHmmss')" -Force
  }
  gh repo clone velotricai/velotric-skills $DefaultHome
  & "$DefaultHome\velotric-skill-meta\scripts\install.ps1"
}
```

首次安装时，`install.ps1` 默认只装 **velotric-skill-meta**，并注册 PowerShell profile 函数：`vsk-update` / `vsk-list` / `vsk-add` / `vsk-remove` / `vsk-status`。

如果用户当前需要参与招聘、看简历或做面试准备（各部门业务面试官与 HR 通用），继续执行：

```powershell
& "$DefaultHome\velotric-skill-meta\scripts\install.ps1" -Add velotric-ops-hiring-workflow
```

> ℹ️ **Junction 与副本回退说明**：Windows 安装优先创建目录 Junction（仓库更新即时反映到宿主目录）；若无权限或跨卷输出 `junction failed, falling back to copy`，安装器会自动回退为独立副本。副本模式下无需管理员重装——后续运行 `vsk-update`、`& "$HOME\velotric-skills\velotric-skill-meta\scripts\install.ps1" -Update`，或直接对 AI 说"更新一下公司 skill"，都会自动拉取最新代码并同步刷新各宿主目录中的副本。

---

## 第 4 步：验证

### macOS 分支

```bash
ls -la ~/velotric-skills/.git >/dev/null && echo "✓ 仓库已就位"
ls ~/.agents/skills/velotric-skill-meta >/dev/null && echo "✓ velotric-skill-meta 已链接 (.agents)"
ls ~/.workbuddy/skills/velotric-skill-meta >/dev/null && echo "✓ velotric-skill-meta 已链接 (.workbuddy)"
python3 --version && echo "✓ Python 3 已就绪（支持后台更新提醒）"
test -e ~/.agents/skills/velotric-ops-hiring-workflow && echo "✓ velotric-ops-hiring-workflow 已链接（如果你选择安装招聘 skill）" || true
```

### Windows PowerShell 分支

```powershell
$DefaultHome = if ($env:VELOTRIC_SKILLS_HOME) { $env:VELOTRIC_SKILLS_HOME } else { "$HOME\velotric-skills" }
Test-Path "$DefaultHome\.git"
Test-Path "$env:USERPROFILE\.agents\skills\velotric-skill-meta\SKILL.md"
Test-Path "$env:USERPROFILE\.workbuddy\skills\velotric-skill-meta\SKILL.md"
if (Test-Path "$env:USERPROFILE\.agents\skills\velotric-ops-hiring-workflow\SKILL.md") { "✓ velotric-ops-hiring-workflow 已安装（如果你选择安装招聘 skill）" }
Get-Content "$env:USERPROFILE\.velotric-skills\installed.txt"
```

---

## 第 5 步：让用户立即体验（aha moment）

⚠️ 重要：**重启 Codex / WorkBuddy / Claude Code 会话**让它加载新装的 skill。macOS 可以 Cmd+Q；Windows 直接关闭窗口后重新打开。

跟用户说：

> "🎉 装好了，<用户名字>！
>
> 你现在已经装好 Velotric 的 skill 管理入口。接下来先让 AI 列出公司可用 skill，再按你的角色安装具体 skill。
>
> **请你做两件事**：
> 1. 关掉当前 Codex / WorkBuddy / Claude Code 窗口（macOS 按 Cmd+Q，Windows 关闭窗口），重开
> 2. 跟它说一句话试试看：
>
>    \`\`\`
>    公司有什么 skill？我是做财务分析的，推荐我装哪个。
>    \`\`\`
>
> 这是你今天接下来 30 秒能验证装上是否成功的最快方式。"

不要把 `[你的岗位/场景]` 这种占位符原样交给用户复制。若不知道用户岗位，安装完成后问一句"你主要做什么岗位/场景？"，再给他一条带真实岗位的提示词。

如果用户想把自己的工作流程沉淀为团队 skill（业务领域贡献者），首装后的第一句不要让他先看仓库，也不要让他先学 GitHub。让他直接验证两件事：公司 skill 目录能不能出现，以及他自己的工作流程如何进入公司机制。

跟他说：

> "如果你想把自己的工作经验整理成团队 skill，重开 AI 后直接说这句：
>
> \`\`\`
> 公司有什么 skill？我想把自己的一个工作流程整理成团队 skill 发到公司仓库。
> \`\`\`
>
> 预期结果：AI 应该先说明现在默认只装了 `velotric-skill-meta`，然后告诉你可以把本地文件夹、截图、文档或一段流程说明交给它；AI 会帮你整理成 `SKILL.md`、补版本和 owner、跑脱敏审计并开 PR。你不需要先懂 Git、YAML 或 PR。"

如果用户偶尔需要参与面试、看简历或做招聘评估（各部门业务面试官与 HR 均可使用），让他试这个：
> "用 velotric-ops-hiring-workflow 帮我对比这几份简历并给几个提问思路"

---

## 故障排查

| 现象 | 怎么办 |
|---|---|
| 2 分钟内没收到 GitHub 邀请 | 在内部飞书联系平台维护者，提供你的 GitHub username 和申请 issue 链接 |
| `gh: command not found` | macOS 检查 Homebrew；Windows 用 `winget install --id GitHub.cli -e` |
| Windows 未安装 Python 3 | 运行 `winget install -e --id Python.Python.3.12 --source winget`，确保 `check_update.py` 版本提醒可用 |
| Homebrew 只创建了 `/opt/homebrew` 但没有 `bin/brew` | 安装窗口提前中断；重新用 Terminal.app 跑安装，等回到提示符后再验证 |
| Windows 安装 gh 时 msstore 源报错 | 改用 `winget install --id GitHub.cli -e --source winget` |
| Windows 安装 gh 后当前窗口仍找不到 | 仅在标准可信安装路径（`$env:ProgramFiles\GitHub CLI\gh.exe`、`${env:ProgramFiles(x86)}\GitHub CLI\gh.exe`、`$env:LOCALAPPDATA\Programs\GitHub CLI\gh.exe`）查找，或打开新 PowerShell |
| `gh auth login` 浏览器没弹 | 打开 `https://github.com/login/device`，复制命令输出的当前 8 位 device code；旧 code 失效就重新生成 |
| GitHub 登录后又要求补 scope | 不为组织成员检查补 scope；改用 `gh repo view velotricai/velotric-skills` 判断私有仓库访问权 |
| `github.com/login/device/code` 网络超时 | 换网络/热点后重试；仍失败时找平台维护者，不走普通用户 PAT 路径 |
| 用户把 GitHub token 发进聊天 | 立即去 GitHub 撤销该 token；重新用 `gh auth login --git-protocol https --web` 登录，不要在聊天里传 token |
| Codex / WorkBuddy / Claude Code 收不到 skill | 关掉 AI 窗口（macOS 按 Cmd+Q，Windows 关闭窗口）重开，让它重新加载 skill |
| Windows 上 `vsk-list` 不存在 | 开新 PowerShell，或运行 `. $PROFILE` |
| Windows 上链接失败回退为副本 | `install.ps1` 自动回退为复制；后续运行 `-Update`、`vsk-update` 或对 AI 说"更新一下公司 skill"会自动同步刷新副本 |
| 重复执行安装指南担心覆盖已选装 skill | 已有仓库直接运行 `install.sh --update` / `install.ps1 -Update`，保留 `installed.txt` 中所有已选装业务 skill |
| 装到一半报错 | 在终端 / PowerShell 跑 `vsk-status` 一行命令，把输出发给平台维护者 |

完整诊断：跟你的 AI 说"刚才报错了"，velotric-skill-meta 的 J 分支会引导。

---

**版本**：v0.9.1
**更新**：2026-12-17
**仓库**：https://github.com/velotricai/velotric-skills（私有，需 org 成员资格）
**维护**：@velotricai/platform-maintainers
