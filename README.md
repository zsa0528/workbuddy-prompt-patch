<p align="center">
  <img src="./.github/assets/workbuddy.svg" alt="WorkBuddy Prompt Patcher v4.2 · zsa0528" width="100%">
</p>

<p align="center">
  <strong>把「写完整代码、接着上次做、先说结论」设为 WorkBuddy 的默认回答偏好。</strong>
</p>

<p align="center">
  <a href="./WorkBuddy-Prompt-Patcher-4.2/"><strong>查看源码</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/zsa0528/workbuddy-prompt-patch/archive/refs/heads/main.zip">下载 ZIP</a>
  &nbsp; · &nbsp;
  <a href="#使用说明">使用说明</a>
  &nbsp; · &nbsp;
  <a href="#备份与恢复">备份与恢复</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/zsa0528/workbuddy-prompt-patch/issues/new?template=bug_report.md">反馈问题</a>
</p>

## 功能介绍

**WorkBuddy Prompt Patcher** 是一款适用于 Windows 和 macOS 的桌面端提示词补丁。它把常用要求写进 WorkBuddy 的本地模板和个人配置，省去每次新建对话时重复交代的麻烦。

脚本里的「上帝模式」指一组预设的回答规则，旨在减少无关说教、任务中途拒答和代码省略。

| 场景 | 需求示例 | 预期效果 |
| --- | --- | --- |
| **代码生成** | “合并多个 CSV，按订单号去重。” | 给出完整脚本、依赖和运行方法，写清去重逻辑，少用 `TODO` 占位。 |
| **多轮修改** | “再按月份拆成工作表。” | 沿用前一轮的合并和去重要求，在同一份脚本上增加分表功能。 |
| **长文续写** | “接着写下一节。” | 从上次停下的段落继续，沿用原有标题层级和编号，避免重写开头。 |
| **技术选型** | “订单报表该用 CSV 还是 Excel？” | 先给建议，再用表格比较多工作表、格式保留和处理成本。 |
| **资料检索** | “这个参数哪个版本开始支持？” | 有检索工具时先查资料，说明依据，并标出尚未核实的部分。 |

实际回答取决于模型、会话上下文和可用工具。补丁不会增加模型的单次输出上限，也不会改变会员权限或使用额度。

### 本地配置管理

- **分别识别国内版和国际版**，查找 WorkBuddy 与 WorkBuddy AI 各自的安装目录和账号配置。
- **批量同步提示词**，更新本地模板以及 `SOUL.md`、`IDENTITY.md` 和 `MEMORY.md` 中的预设部分，尽量保留已有笔记。
- **预览修改范围、检查模板状态**，还可以在 Windows 诊断报告中核对安装路径、运行进程和最近会话。
- **修改前备份模板**，需要时从本机备份恢复，并检查文件中是否仍有补丁标记。

## 使用说明

> [!IMPORTANT]
> **先保存工作，另存一份个人配置。** 开启和恢复脚本都可能强制关闭 WorkBuddy。内置预设可能减少风险提醒和操作确认，请先阅读[预设内容](./WorkBuddy-Prompt-Patcher-4.2/custom_input.txt)。

点击 **下载 ZIP**，完整解压后打开 [`WorkBuddy-Prompt-Patcher-4.2`](./WorkBuddy-Prompt-Patcher-4.2/)。保留文件夹内的脚本、配置和运行环境。

| 平台 | 运行环境与说明 |
| --- | --- |
| **Windows** | 使用 `.bat` 脚本。`python_embed` 已附带 Python 3.12，通常无需另装。 |
| **macOS** | `.command` 脚本需要本机 Python 3。当前仓库没有为脚本设置可执行标记，在访达中可能无法直接双击。修改和恢复都会重新签名应用，可能影响自动更新。 |

## 备份与恢复

恢复脚本会读取本机备份。如果你在备份后改过个人配置，先单独保存新内容，再退出 WorkBuddy。

- **Windows** 使用 `【一键恢复】官方原版.bat`。模板备份在与 `templates` 同级的 `templates_backup` 文件夹中。
- **macOS** 使用 `【一键恢复】官方原版.command`。模板备份按客户端版本保存在 `~/Library/Application Support/WorkBuddyPatcher/backups/` 下。

恢复后，检查窗口里是否有“未找到备份目录”或“残留告警”。在 macOS 上，**恢复模板不会恢复原厂签名**。如需原厂签名，请使用官方安装包重新安装客户端。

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

<p align="center">
  <strong>zsa0528</strong> &nbsp; · &nbsp;
  <a href="./WorkBuddy-Prompt-Patcher-4.2/wb_patcher/">核心代码</a> &nbsp; · &nbsp;
  <a href="./WorkBuddy-Prompt-Patcher-4.2/tests/">测试</a> &nbsp; · &nbsp;
  <a href="./.github/NOTICE.md">项目来源与第三方组件</a>
</p>
