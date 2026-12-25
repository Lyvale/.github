# 贡献指南（Contributing to Lyvale）

[English](CONTRIBUTING.md)

感谢你关注并参与 [`Lyvale`](https://github.com/Lyvale) 开源组织！除非具体仓库另有 `CONTRIBUTING.md`，本指南适用于组织下所有仓库。

## 工程底线

1. **零内置 WebView / 零 Electron**：拒绝在原生应用中引入 WebView2、Chromium、Node.js 或脚本运行时依赖。
2. **保护上游只读目录**：上游框架缺陷优先向上游仓库提 Issue/PR；平台扩展原语统一封装在内部指定模块。
3. **最小改动半径**：每个 PR 只解决一个内聚问题，不顺手重排无关代码或越界重构。
4. **安全与隐私红线**：严禁提交真实密钥、Token、私钥或用户隐私数据；所有外部输入与文件路径须严格校验。
5. **许可证与合规声明**：对外分发保留 `LICENSE` 与 `NOTICE`，遵循上游商标规范。

## 分支与提交规范

- **分支命名**：`<type>/<short-kebab-slug>`（关联 Issue 时使用 `<type>/<issue-id>-<short-slug>`）
  - `type` 取值：`feat | fix | refactor | perf | docs | test | chore | ci`
  - 示例：`feat/12-clipboard-pin`、`fix/empty-filter`、`docs/update-roadmap`
- **Commit 规范**：遵循 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)：
  ```text
  <type>(<optional scope>): <简短描述>

  <可选正文：说明动机与关键权衡>

  Fixes #123
  ```
- 每个 Commit 保持单一内聚变更。

## Pull Request 流程

1. 从仓库默认分支（`main`）拉取最新代码并创建特性分支。
2. 同步更新相关文档与相对链接。
3. 如实填写 PR 模板：
   - **动机与改动（Why & What）**：背景、核心改动、关联 Issue（`Fixes #id` / `Refs #id`）。
   - **影响面**：涉及的模块、IPC 协议、持久化 Schema 或权限边界。
   - **验证结果**：明确区分 **已实际运行通过 / 仅静态检查 / 因环境限制未验证**。
4. 确保 CI 检查全部通过后再请求评审。

## 代码与测试纪律

- 优先用类型系统、lint 与编译期检查封死错误；纯算法、解析器与状态机逻辑下沉到无 UI、无重 I/O 模块。
- 针对以下高危边界编写聚焦测试：
  1. **防数据丢失**（保存、覆盖、编码、回滚）
  2. **防操作错目标**（路径、表、分支、环境）
  3. **防状态损坏**（状态机转换、异步竞态、解析边界）
  4. **防崩溃与死锁**（越界、深度嵌套、资源泄漏、取消）
  5. **安全与契约边界**（鉴权、注入、路径穿越、限额、跨平台差异）
- 不留 `TODO` 注释、临时调试输出或吞异常逻辑。

## 文档与语言

- 组织级与公共治理文档保持 **英文 + 简体中文** 双语维护。
- 代码标识符、CLI 参数与 API 名称保持英文。
- 注释中性简洁，只说明“做什么与为什么”，不写历史演进。

## 有疑问？

见 [SUPPORT.md](SUPPORT.md) 或发送邮件至 [`hello@lyvale.com`](mailto:hello@lyvale.com)。
