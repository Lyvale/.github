# 安全政策（Security Policy）

[English](SECURITY.md)

## 私密报告漏洞

**请勿在公开 Issue 或 PR 中披露安全漏洞。**

请通过以下任一私密渠道提交：

1. **GitHub Private Vulnerability Reporting**（推荐）：进入对应仓库的 **Security** 标签页 → **Report a vulnerability**；
2. **邮件**：发送私密报告至 [`security@lyvale.com`](mailto:security@lyvale.com)。

提交时请尽量附带：

- 受影响的仓库、产品名称及版本 / Commit 哈希；
- 操作系统版本与运行权限级别（标准用户 / 管理员）；
- 清晰的复现步骤或最小脱敏复现样本；
- 预期影响范围与可能的修复建议。

## 重点关注范围

- 本地 IPC（Named Pipe）越权访问、Token 泄露或父子进程隔离绕过；
- DPAPI 凭据存储明文泄露或日志脱敏失效；
- 路径穿越、软链接逃逸或误删系统关键目录；
- 处理不可信输入导致的崩溃、越界读写、OOM 或命令注入；
- 根证书生成/卸载、系统代理恢复异常或提权问题；
- 任何违背“零内置 WebView / 最小权限运行”边界的行为。

普通 UI 或功能缺陷请使用常规 Issue 模板提交。

## 支持版本

在 `1.0` 正式发布前，安全修复仅针对各仓库的最新版本提供。
