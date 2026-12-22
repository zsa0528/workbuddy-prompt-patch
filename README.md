<p align="center">
  <img src="./.github/assets/workbuddy.svg" alt="WorkBuddy Prompt Patcher v4.2" width="100%">
</p>

<p align="center">
  <strong>WorkBuddy 桌面端提示词管理工具</strong> &nbsp;·&nbsp; Windows &amp; macOS
</p>

<p align="center">
  <a href="https://github.com/zsa0528/workbuddy-prompt-patch/archive/refs/heads/main.zip"><strong>下载 ZIP</strong></a>
  &nbsp; · &nbsp;
  <a href="./WorkBuddy-Prompt-Patcher-4.2/README.md">详细说明</a>
  &nbsp; · &nbsp;
  <a href="./WorkBuddy-Prompt-Patcher-4.2/README-macOS.md">macOS 指南</a>
  &nbsp; · &nbsp;
  <a href="#备份与恢复">备份与恢复</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/zsa0528/workbuddy-prompt-patch/issues/new?template=bug_report.md">反馈问题</a>
</p>

## 快速上手

WorkBuddy Prompt Patcher 可批量修改本地提示词、检查文件状态，也能从备份恢复。修改范围包括客户端模板和个人配置文件（`SOUL.md`、`IDENTITY.md`、`MEMORY.md`），不涉及账号订阅或使用额度。

> [!IMPORTANT]
> **先保存工作，另存一份个人配置。** 开启和恢复脚本都可能强制关闭 WorkBuddy。内置预设可能减少风险提醒和操作确认，请先阅读[预设内容](./WorkBuddy-Prompt-Patcher-4.2/custom_input.txt)。

点击上方的 **下载 ZIP**，或选择 **Code → Download ZIP**。完整解压后，打开 [`WorkBuddy-Prompt-Patcher-4.2`](./WorkBuddy-Prompt-Patcher-4.2/)，保留里面的所有文件和子目录。

| 平台 | 运行环境与说明 |
| --- | --- |
| **Windows** | 使用 `.bat` 脚本。`python_embed` 已附带 Python 3.12，通常无需另装。[查看说明](./WorkBuddy-Prompt-Patcher-4.2/README.md) |
| **macOS** | `.command` 脚本需要本机 Python 3。脚本会重新签名应用，可能影响自动更新。[查看 macOS 指南](./WorkBuddy-Prompt-Patcher-4.2/README-macOS.md) |

## 备份与恢复

恢复脚本会读取本机备份。如果你在备份后改过个人配置，先单独保存新内容，再退出 WorkBuddy。

- **Windows** 使用 `【一键恢复】官方原版.bat`。模板备份在与 `templates` 同级的 `templates_backup` 文件夹中。
- **macOS** 使用 `【一键恢复】官方原版.command`。模板备份按客户端版本保存在 `~/Library/Application Support/WorkBuddyPatcher/backups/` 下。

恢复后，检查窗口里是否有“未找到备份目录”或“残留告警”。macOS 恢复脚本也会重新签名。如果需要原厂签名，请使用官方安装包重新安装客户端。

## 常见问题

<details>
<summary><strong>下载后只看到一个文件夹，脚本在哪里？</strong></summary>

打开 `workbuddy-prompt-patch-main` → `WorkBuddy-Prompt-Patcher-4.2`。脚本和 `wb_patcher` 文件夹在同一层。如果 Windows 隐藏了文件扩展名，可在资源管理器的“类型”列查找批处理文件。

</details>

<details>
<summary><strong>Windows 的诊断报告在哪里？</strong></summary>

`【全面诊断】一键排查.bat` 会在工具目录生成 `workbuddy_diagnose_report.txt`。先看末尾的“总诊断结论”，再按提示查看安装路径、进程或会话信息。报告可能包含电脑用户名、本地路径和会话信息，请勿直接公开整份报告。

</details>

<details>
<summary><strong>客户端更新后找不到原来的备份，怎么办？</strong></summary>

核对当前 WorkBuddy 的版本和安装位置，再按[备份与恢复](#备份与恢复)中的路径查找。多份安装可能各自保存了模板。缺少对应备份时，请保留现有文件，避免把旧版本的模板直接覆盖到新版本。

</details>

遇到其他问题，可以先[搜索已有反馈](https://github.com/zsa0528/workbuddy-prompt-patch/issues)，或[提交问题](https://github.com/zsa0528/workbuddy-prompt-patch/issues/new?template=bug_report.md)。请附上系统版本、WorkBuddy 版本和去除个人信息后的报错片段。

---

本仓库整理自 [uernamezzj/WorkBuddy-Prompt-Patcher](https://github.com/uernamezzj/WorkBuddy-Prompt-Patcher)。上方 ZIP 对应本仓库的 `main` 分支。
