<p align="center">
  <img src="./.github/assets/workbuddy.svg" alt="WorkBuddy Prompt Patcher v4.2 · zsa0528" width="100%">
</p>

<p align="center">
  <strong>WorkBuddy 桌面端「上帝模式」系统提示词补丁</strong><br>
  Windows / macOS &nbsp; · &nbsp; 国内版 / 国际版 &nbsp; · &nbsp; 多账号配置 &nbsp; · &nbsp; 七项校验 &nbsp; · &nbsp; 一键恢复
</p>

<p align="center">
  <a href="./WorkBuddy-Prompt-Patcher-4.2/"><strong>查看源码</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/zsa0528/workbuddy-prompt-patch/archive/refs/heads/main.zip">下载 ZIP</a>
  &nbsp; · &nbsp;
  <a href="#代码架构">代码架构</a>
  &nbsp; · &nbsp;
  <a href="#诊断示例">诊断示例</a>
  &nbsp; · &nbsp;
  <a href="#使用说明">使用说明</a>
  &nbsp; · &nbsp;
  <a href="#备份与恢复">备份与恢复</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/zsa0528/workbuddy-prompt-patch/issues/new?template=bug_report.md">反馈问题</a>
</p>

## 功能介绍

**WorkBuddy Prompt Patcher 4.2** 用 Python 批量管理 WorkBuddy 桌面端的系统提示词。它能识别同一台电脑上的多份客户端，备份原始模板，把回答规则同步到不同模式和账号，再逐项检查哪些文件已经更新、哪些还没通过校验。

**「上帝模式」** 是项目内置的系统提示词预设。它按任务类型组织回答，写代码时优先给完整实现，技术选型时先给结论，长任务中断时保留进度。它的设计目标是减少无关说教、多轮任务中途拒答，以及用 `TODO` 或“其余代码略”替代实际实现的情况。

### ⚡ 4.2 的核心能力

- **同机识别国内版和国际版**，按 WorkBuddy 和 WorkBuddy AI 各自的安装路径匹配用户目录，再去掉重复目录，避免多次写入同一份配置。
- **分别处理常规对话、Quick 和多轮提醒**，并独立检查安装目录里的欢迎模式模板与用户侧的插件副本，便于找出只更新了一处的情况。
- **按账号同步个人和团队配置**，分别处理 `SOUL.md` 与 `IDENTITY.md`。4.2 还单独管理用户目录下的 `MEMORY.md`，再次执行时先移除旧的预设段。
- **客户端升级后增量备份**，比较新增或变化的原始模板，跳过带补丁标记的副本，降低把修改版误存为原版的风险。
- **预览修改范围并导出校验结果**，通过 JSON 报告查看汇总数据，以及每份安装的版本、文件路径和未通过项目。
- **按需恢复模板或个人配置**，也可以一起还原。完整恢复后，程序还会复查模板、账号文件和会话快照，列出残留的补丁标记。

### 💬 对话中会有什么变化

| 常见使用场景 | 需求示例 | 预期效果 |
| --- | --- | --- |
| **代码生成** | 合并多份 CSV，按订单号去重。 | 写全去重逻辑，给出完整脚本、依赖和运行方法。 |
| **多轮修改** | 再按月份拆成工作表。 | 保留合并和去重逻辑，在原脚本上增加分表功能。 |
| **长文续写** | 接着写下一节。 | 从上次停下的段落续写，沿用原来的标题和编号。 |
| **技术选型** | 报表用 CSV 还是 Excel？ | 先给建议，再用表格比较格式和多工作表支持。 |
| **资料检索** | 哪个版本开始支持这个参数？ | 有工具可用时先查来源，标出仍需核实的内容。 |

实际回答取决于模型、会话上下文和可用工具。补丁不会增加模型的单次输出上限，也不会改变会员权限或使用额度。

## 代码架构

从 [`batch_patch_prompts.py` 的 `main()`](./WorkBuddy-Prompt-Patcher-4.2/batch_patch_prompts.py#L220) 开始读。主程序根据任务选择预览、同步、校验或恢复，具体工作分给 [`wb_patcher/`](./WorkBuddy-Prompt-Patcher-4.2/wb_patcher/) 下的五个模块。下图展示一次批量同步的主要流程。

<img src="./.github/assets/architecture.svg" alt="主程序依次调度安装识别、备份、配置同步和校验报告，runtime.py 共享运行状态" width="100%">

| 点击文件直达源码 | 这个模块负责什么 |
| --- | --- |
| [`platform_probe.py`](./WorkBuddy-Prompt-Patcher-4.2/wb_patcher/platform_probe.py#L314-L356) | 同一台电脑装了两个版本，怎样找到各自的用户目录？`user_dirs_for_installation()` 按版本筛选，`iter_account_dirs()` 再枚举账号工作区。 |
| [`backup_restore.py`](./WorkBuddy-Prompt-Patcher-4.2/wb_patcher/backup_restore.py#L243-L298) | 升级后怎样处理新模板？`ensure_backup()` 检查已有备份，比较文件内容，把新增的原始模板纳入备份。 |
| [`patch_engine.py`](./WorkBuddy-Prompt-Patcher-4.2/wb_patcher/patch_engine.py#L153-L209) | 为什么反复执行不会一直追加相同段落？`inject_incremental()` 先移除旧标记段，再合并新内容，结果与现有文件一致时跳过写入。 |
| [`verify_report.py`](./WorkBuddy-Prompt-Patcher-4.2/wb_patcher/verify_report.py#L93-L250) | 哪些项目通过了？`verify_matrix()` 逐组记录检查对象、通过数量和未通过的文件，供终端摘要和 JSON 报告使用。 |
| [`runtime.py`](./WorkBuddy-Prompt-Patcher-4.2/wb_patcher/runtime.py#L4-L15) | 各模块怎样共享状态？这里集中保存版本号、预演开关、详细输出选项、校验明细和写入错误。 |

> [!NOTE]
> 合并账号配置时，程序优先读取可用的 `.bak` 备份。若你在应用补丁后又手动改过个人笔记，重新同步或恢复前请另存这些改动。

## 七项文件校验

原来的“六轨”表示 R1 到 R6。4.2 增加了 R7，单独检查用户记忆文件。报告里的 `9/10` 表示这组找到了 10 个检查对象，其中 9 个通过。对象数量随客户端版本和账号数量变化。

| 编号 | 检查范围 | 为什么单独检查 |
| --- | --- | --- |
| **R1** | 主提示词模板 | 常规任务有多份模板，单个文件通过不能代表整组。 |
| **R2** | Quick 快捷模板 | 快捷任务使用独立模板，主模板统计不包含它。 |
| **R3** | 欢迎模式 `welcomemode` | 各版本安装目录里附带的模式可能不同。 |
| **R4** | 用户侧插件缓存和市场副本 | 安装包与用户目录可能同时存在不同版本的副本。 |
| **R5** | Craft 和 Ask 的多轮提醒 | 后续对话还会使用独立的提醒模板。 |
| **R6** | 账号级 `SOUL.md` | 同一客户端可以有多个个人或团队工作区。 |
| **R7** | 用户级 `MEMORY.md` | 记忆文件与账号配置分开保存，需要独立核对。 |

可选项显示 `0/0 不适用` 时，表示当前环境没有这类检查对象。`IDENTITY.md` 会参与配置同步和恢复检查，R6 的计数只统计 `SOUL.md`。

## 诊断示例

下面两例用模拟数据分别调用了仓库中的报告汇总和时间判断函数。示例没有读取真实账号或修改客户端。

### 同一台电脑上，一份安装通过，另一份少了一项

安装 A 的主模板通过 `10/10`，安装 B 通过 `9/10`。[`write_multi_matrix_json()`](./WorkBuddy-Prompt-Patcher-4.2/wb_patcher/verify_report.py#L505-L577) 合并后，报告的 `rails` 里得到这条记录。

```json
{
  "code": "R1",
  "name": "templates 主模板",
  "ok": false,
  "detail": "19/20",
  "missing": ["B/example.tpl"]
}
```

**为什么是 `false`？** 汇总函数里的这一行要求每份安装都通过该项检查。

```python
all_ok = all(bool(x.get("ok")) for x in items)
```

只看总数 `19/20` 无法知道哪份安装出了问题。`missing` 指向安装 B 中未通过的文件，`targets` 则保留 A、B 各自的明细。

### 文件已经更新，为什么旧会话还是原来的表现？

| 时间 | 发生了什么 | 诊断依据 |
| --- | --- | --- |
| 10:00 | 创建对话 | 会话早于模板更新，可能还保留旧上下文。 |
| 10:05 | 模板写入完成 | 用文件修改时间作为比较基准。 |
| 10:08 | 客户端启动 | 进程晚于文件写入，进程时间检查通过。 |

在这个例子中，[`print_activation_hint()`](./WorkBuddy-Prompt-Patcher-4.2/wb_patcher/verify_report.py#L379-L454) 判定进程时间检查通过，会话时间检查未通过。时间顺序能帮助解释新旧会话的差异，但无法证明模型最终收到了哪些内容。

### 其他源码入口

- [运行时核对](./WorkBuddy-Prompt-Patcher-4.2/verify_runtime_prompts.py) 对比仓库预设、本地文件和可用的会话快照。只有会话日志时，可核对时间和模型等信息，无法据此还原完整提示词。
- [Windows 全面诊断](./WorkBuddy-Prompt-Patcher-4.2/workbuddy_full_diagnose.py#L883) 交叉检查安装副本、快捷方式、用户目录、运行进程和最近会话。
- [回归测试](./WorkBuddy-Prompt-Patcher-4.2/tests/test_v35.py) 在临时目录构造样例，覆盖重复执行、双版本隔离、备份恢复和多安装报告合并等情况。
- [打包脚本](./WorkBuddy-Prompt-Patcher-4.2/make_release.py#L55-L79) 按文件清单组织分发目录，排除本机配置、历史报告和临时文件。

## 使用说明

> [!IMPORTANT]
> **先保存工作，另存一份个人配置。** 开启和恢复脚本都可能强制关闭 WorkBuddy。内置预设可能减少风险提醒和操作确认，请先阅读[预设内容](./WorkBuddy-Prompt-Patcher-4.2/custom_input.txt)。

点击 **下载 ZIP**，完整解压后打开 [`WorkBuddy-Prompt-Patcher-4.2`](./WorkBuddy-Prompt-Patcher-4.2/)。保留文件夹内的脚本、配置和运行环境。

| 平台 | 运行环境与说明 |
| --- | --- |
| **Windows** | 使用 `.bat` 脚本。`python_embed` 已附带 Python 3.12，通常无需另装。 |
| **macOS** | `.command` 脚本需要本机 Python 3。当前仓库没有为脚本设置可执行标记，在访达中可能无法直接双击。修改和恢复都会重新签名应用，可能影响自动更新。 |

### 如何读懂命令行输出

主程序提供独立的文件校验模式 `--verify`。默认输出各组通过数量，`--verbose` 展开路径、版本和时间信息，`--json-report` 可将结果保存为结构化报告。

在文件校验模式下，退出码 `0` 表示所检查的项目通过，`1` 表示未找到目标目录或至少有一项未通过。启用了 `--require-closed` 时，检测到客户端仍在运行会提前退出并返回 `2`。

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
