---
name: fe-code-review
description: >-
  Reviews frontend changes for correctness, security, performance, a11y, code quality,
  and maintainability, with Vue ecosystem focus. Uses git diff when available, structured
  output, and optional follow-up. Use when the user asks for 前端 CR, code review,
  code quality, PR/MR review, or a merge-ready check on Vue/TS/CSS changes, diffs, or file paths.
---

# 前端代码审查（fe-code-review）

## 何时使用

- 用户明确要求：代码审查、CR、`review this PR`、贴 diff、给变更文件路径。
- 合并前自检：需要按统一格式输出问题与级别时。

## 输入（尽量先补齐）

- **范围**：优先用 **Git 改动**（见 [references/git-workflow.md](references/git-workflow.md)）；否则为相关文件路径、`git diff` 文本、或 PR/MR 描述与关键片段。
- **上下文**：是否 SSR、目标浏览器、设计/接口约定、是否涉及权限或支付等敏感流。

若信息不足，先列出假设并说明；仍缺关键上下文时，用最少问题向用户确认。

## 审查流程

1. **预检改动范围**：有仓库时执行 `git status -sb` 与 `git diff` 或 `git diff --cached` / 分支对比；空 diff 或大 diff 按 [references/git-workflow.md](references/git-workflow.md) 处理。
2. **建立心智模型**：入口、数据从哪来、用户主路径、错误与空态如何处理。
3. **按维度扫描**（见下表）：并按需阅读 [reference.md](reference.md) 与 `references/` 下分主题文件（Vue 版本、代码质量、样式与构建、网络与数据）。
4. **分级归类**：每条必须带级别；合并前必须修 vs 可跟进项分开写。
5. **输出**：使用下方模板；避免堆砌无关 nitpick。
6. **审查后**：呈现「下一步」选项；**在用户明确同意前不要擅自改业务代码**（本技能默认「先结论、后实现」）。

## 维度速查（摘要）

| 维度 | 关注什么 |
|------|----------|
| 正确性与边界 | 空值/NaN、异步竞态、错误边界、类型收窄、表单与校验 |
| 安全 | XSS、`v-html` 与富文本、开放重定向、敏感信息进日志或 URL、客户端环境变量 |
| 性能 | 列表 `key`、不必要重渲染、大列表/图表、懒加载与拆包线索 |
| 可访问性 | 语义与标签、键盘与焦点、表单与错误提示的可感知性 |
| **代码质量** | 可读性与复杂度、TypeScript/Lint 与类型安全、规范一致性、死代码与注释（见 [reference.md](reference.md)） |
| 可维护性 | 模块边界、重复与抽象是否得当、魔法值、业务规则是否集中可溯 |
| 测试与可验证性 | 关键路径是否有测试或明确手动验证步骤 |
| **样式与构建** | 作用域样式、资源与 CLS、构建与 bundle（见 [references/styling-and-build.md](references/styling-and-build.md)） |
| **网络与数据** | 请求取消/竞态、错误处理、缓存与鉴权（见 [references/network-and-data.md](references/network-and-data.md)） |

**Vue 专项（摘要）**：先区分 Vue 2 / Vue 3；响应式误用、`computed`/`watch` 副作用、`v-html`、状态与路由守卫。详见 [reference.md](reference.md)。

## 严重级别与对照

| 本技能 | 常见等价（团队可混用） |
|--------|------------------------|
| **阻塞** | P0 / Critical / 必须阻止合并 |
| **重要** | P1 / High / 合并前应修复 |
| **建议** | P2 / Medium / 本 PR 或跟进项 |
| **可选** | P3 / Low / 可选改进 |

## 输出模板

使用 Markdown；**摘要**中建议包含已审范围与结论（无问题时须写「零问题」说明，见下节）。

```markdown
## 摘要

**已审范围**：[例如：工作区未暂存 diff，共 N 个文件，约 ±M 行 / 或：用户粘贴片段，未跑全仓]
**总体结论**：[通过 / 需修改后合并 / 仅评论不阻塞]
[1–3 句：变更目的 + 总体风险]

## 阻塞
- **[文件:行或符号]** …

## 重要
- …

## 建议
- …

## 可选
- …

## 验证建议
[建议的测试步骤或需补的用例]
```

每条问题建议包含：**位置** → **现象** → **原因** → **建议**（必要时附短代码片段）。

## 零问题（未发现阻塞/重要项）时

必须显式写出：

- **已检查**：哪些维度或文件类型（例如：Vue SFC、样式、请求层）。
- **未覆盖 / 残留风险**：例如未跑 E2E、未读后端契约、仅抽样文件。
- **可选后续**：建议的回归点或监控项。

## 审查后：下一步

呈现结论后，可询问用户（按需删减）：

```markdown
---

## 下一步

共 **N** 条（阻塞：_，重要：_，建议：_，可选：_）。

1. **按建议改代码** — 指定优先级或条目
2. **仅处理阻塞/重要**
3. **审查结束** — 不改动代码

请选择或说明。
```

## 与其他工作流

若需要基于 **git 提交区间** 派生独立 reviewer 子任务（与当前会话历史隔离），可结合 **requesting-code-review** 类流程；本技能负责 **前端视角清单与报告格式**。

## 延伸阅读

| 资源 | 内容 |
|------|------|
| [reference.md](reference.md) | Vue 2/3、代码质量、安全、i18n、a11y |
| [references/git-workflow.md](references/git-workflow.md) | Git 预检、大 diff、空 diff |
| [references/styling-and-build.md](references/styling-and-build.md) | 样式、资源、构建与 bundle |
| [references/network-and-data.md](references/network-and-data.md) | HTTP、竞态、缓存、API 契约 |
