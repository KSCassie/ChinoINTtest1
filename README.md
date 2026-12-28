# ChinoINTtest1

[中文](#中文) / [English](#english)

## 中文

这套工具会在 GitHub 上自动检查多个代码项目的安全问题，把重点问题放进一封邮件，完整结果放在网页附件里。**只想看报告？直接从第 2 步开始。**

1. **开始检查。** 已配置的项目可以等每周的自动检查。如果已配置邮件，且只检查代码（未设置 `TARGET_URL`），有写入权限的成员可以打开 [Actions](https://github.com/KSCassie/ChinoINTtest1/actions/workflows/scheduled-security-suite.yml)，点 **Run workflow**，选择 `KSCassie-patch-3`，再点 **Run workflow**。分支决定用哪个版本的工作流，检查范围可能包括多个项目。
2. **看邮件。** 搜索 `[Cybersecurity Digest]`。顶部三个数字依次表示需要复核的项目数、高危及严重的依赖问题数、Semgrep 和 Checkov 的问题总数。先看 **Priority Findings** 里的重点项。
3. **找具体位置。** 保存邮件附件 `security-digest.html`，用浏览器打开。在左侧 **Contents** 选项目和类别。比如点 **Checkov → FAILED**，看到 `Dockerfile:23-23`，就去看这个文件的第 23 行。
4. **确认修复。** 把项目名、规则名、文件位置交给负责人。修复后，在下次报告中核对同一条记录。需要原始文件时，点邮件底部 **View Full Run & Artifacts**，登录 GitHub，在 **Artifacts** 下载 `combined-security-reports` 并解压。

| 在哪里看 | 哪个工具查什么 |
| --- | --- |
| Dependencies | Trivy 和 Grype 检查第三方软件包，重复命中会合并。 |
| Code | Semgrep 检查代码写法，CodeQL 另外分析数据在代码里如何传递。 |
| Config | Checkov 检查部署和自动化配置。 |
| Web / API scans（可选） | OWASP ZAP 报告网站告警，Ffuf 列出有响应的接口。接口有响应不代表存在漏洞。 |

**Clean** 表示检查范围内没发现问题。**Partial** 表示只查了一部分。**Scan Failed** 表示检查失败。后两种情况请先核对任务日志，不能据此认定问题已修复。

## English

This GitHub workflow checks multiple projects for security issues, emails the highlights and attaches a detailed report. **Already have the email? Start at step 2.**

1. **Start a check.** Wait for the weekly run. For a code-only setup with email configured and `TARGET_URL` unset, members with write access can open [Actions](https://github.com/KSCassie/ChinoINTtest1/actions/workflows/scheduled-security-suite.yml), select **Run workflow**, choose `KSCassie-patch-3`, then select **Run workflow** again. This selects the workflow version. It can check multiple projects.
2. **Read the email.** Search for `[Cybersecurity Digest]`. The three numbers show projects needing review, high or critical dependency findings, and the combined Semgrep and Checkov count. Start with **Priority Findings**.
3. **Find the file.** Save `security-digest.html` and open it in a browser. Choose a project and category under **Contents**. For example, under **Checkov → FAILED**, `Dockerfile:23-23` means line 23 of the Dockerfile.
4. **Verify a fix.** Send the project, rule and file location to the owner. Check the same finding in the next report. For raw files, select **View Full Run & Artifacts** in the email, sign in to GitHub and download `combined-security-reports` under **Artifacts**. Unzip the archive.

| Where to look | What the tools check |
| --- | --- |
| Dependencies | Trivy and Grype check third-party packages. The report merges matching findings. |
| Code | Semgrep flags risky code patterns. CodeQL separately traces how data moves through code. |
| Config | Checkov checks deployment and automation settings. |
| Web / API scans (optional) | OWASP ZAP reports web alerts. Ffuf lists paths that responded. A response alone does not prove a vulnerability. |

**Clean** means no findings in scope. **Partial** means coverage was incomplete. **Scan Failed** means the check failed. For the last two, review the job logs before closing an issue.

[GitHub 手动运行说明 / Run a workflow](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow) / [下载报告 / Download artifacts](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)
