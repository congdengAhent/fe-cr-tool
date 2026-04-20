# 前端 CR — 参考清单（Vue 与通用加深）

主流程与输出格式见 [SKILL.md](SKILL.md)。审查时先确认代码面向 **Vue 2** 还是 **Vue 3**（或混用），再打开对应小节。

### 分文件参考（与本文互补）

| 文件 | 用途 |
|------|------|
| [references/git-workflow.md](references/git-workflow.md) | `git diff`、暂存、大 diff、抽样策略 |
| [references/styling-and-build.md](references/styling-and-build.md) | 样式作用域、资源、构建与环境变量进 bundle |
| [references/network-and-data.md](references/network-and-data.md) | 请求竞态、错误、缓存、API 契约与类型 |

---

## 代码质量（通用）

与「能否跑通」正交：**可读性、结构、规范与类型**，便于长期演进与协作。

- **可读性与控制流**：单函数/单文件是否过长；嵌套过深是否可用早返回、抽取函数或卫语句收敛；命名是否表达意图（布尔、副作用、异步）。
- **复杂度**：分支与特殊 case 是否可测；是否把业务规则散落在多处 `if` 而缺少单一事实来源。
- **TypeScript（若使用）**：滥用 `any`、无依据的 `as` / 非空断言 `!`；公共 API（组件 props、store、工具函数）类型是否对外清晰；`strict` 相关告警是否被静默绕过。
- **Lint / 格式**：与仓库 ESLint、Prettier、Stylelint 等是否一致；禁用规则是否附带理由（避免全局关规则掩盖问题）。
- **重复与边界**：复制粘贴逻辑是否应提取；组件/ composable / 工具分层是否合理。
- **死代码与噪声**：未使用导入、变量、导出；大段注释掉的代码；与行为无关的过时注释。
- **错误与日志**：`catch` 是否吞错；`console.log` 是否误进生产路径；用户可见错误与开发者日志是否区分。

与 **可维护性**（[SKILL.md](SKILL.md) 维度表）：可维护性偏「业务与模块边界是否清晰」；代码质量偏「工程卫生与静态可维护信号」。二者常一起出现，分级时「影响协作与演进成本」可标为 **建议** 或 **重要**（若类型/规范缺口会放大缺陷面）。

---

## 共用（Vue 2 / Vue 3）

以下与主版本无关，两栈都要查。

- **`v-html`**：等同信任字符串，必须消毒或仅限可信来源；富文本需审查后端与 XSS 策略。
- **列表 `key`**：稳定、可预期；避免用索引作为唯一标识（重排/插入时状态错乱）。
- **异步与生命周期**：请求回调在组件销毁后是否仍 `setState` / 赋值（两版都需防内存泄漏与用户态错乱）。

---

## Vue 2 专项

典型栈：`vue@2` + **Vuex 3** + **vue-router@3**（Options API 为主）。

- **Options API**：`data` / `computed` / `watch` / `methods`；注意 `data` 必须是函数返回对象。
- **响应式限制**：不能通过普通赋值给已创建实例**新增根级响应式属性**，需 **`Vue.set` / `this.$set`**；数组下标与 `length` 有直接限制时需用封装方法或 `$set`。
- **过滤器 `filters`**：Vue 2 常用；Vue 3 已移除，迁移时注意等价实现。
- **Mixins**：命名冲突与隐式依赖，审查时追溯来源。
- **`Vue.observable`（2.6+）**：轻量共享状态，边界与 Vuex 重复时是否应收敛。
- **异步组件**：无内置 Suspense，加载/错误态是否在父级或路由层显式处理。
- **无 `v-memo` / Teleport / 内置 Suspense**：不要用 Vue 3 专属心智模型硬套 Vue 2 代码。

### Vue 2 — Vuex 3

- **模块与命名空间**：`namespaced`、getter 缓存；避免在 mutation 外改 state。
- **异步**：**action** 里做请求；mutation 保持同步。

### Vue 2 — vue-router 3

- **导航守卫**：`beforeRouteEnter` 等钩子与全局/组件守卫顺序；`next()` 误用导致重复导航或死循环。
- **`meta`、懒加载、历史模式部署**：与下文 Vue Router 共通思路一致，API 以 3.x 文档为准。

---

## Vue 3 专项

典型栈：`vue@3` + **Pinia**（或 Vuex 4）+ **vue-router@4**，Composition API 常见。

- **`ref` vs `reactive`**：`reactive` 仅对对象有效；解构会丢响应式，需 **`toRefs`** / 在 `setup` 中返回完整对象或使用 **`storeToRefs`**（Pinia）。
- **`computed`**：应无副作用；副作用用 `watch` / `watchEffect` 并写清依赖。
- **`watch`**：默认浅层；深度与 `immediate` 开销；异步清理（`onInvalidate`）避免卸载后更新。
- **`v-memo`**：用于静态或条件稳定子树；误用会导致不更新。
- **`<Suspense>` 与异步组件**：错误与加载态是否对用户可见。
- **`<Teleport>`**：目标节点是否存在、SSR hydration 是否匹配。

### Vue 3 — Pinia（推荐）

- **Store 拆分**：按域划分；getters 保持偏纯。
- **Actions**：异步错误处理；避免假设 UI 已挂载。
- **`storeToRefs`**：从 store 解构响应式状态，避免丢响应式。
- **持久化**：敏感 token、PII 不进 `localStorage` 明文；SSR 注水与用户私有数据不泄漏到 HTML。
- *说明：Vue 2.7+ 项目也可选用 Pinia，审查时以项目实际依赖为准。*

### Vue 3 — Vuex 4（若未用 Pinia）

- 与 Vue 3 组合式 API 混用时，注意 `useStore` 与类型；长期维护可评估迁 Pinia。

### Vue 3 — vue-router 4

- **守卫与 `next`**：API 与 3.x 有差异，以 4.x 文档为准；异步守卫中错误须妥善处理。
- **`meta`、懒加载 chunk、历史模式与 `base`**：与 Vue 2 路由同类风险（权限、开放重定向、部署回退）。

---

## Vue Router（两版共通关注点）

- **导航守卫顺序**：全局 → 路由独享 → 组件内；未授权须在路由层拦截，不能仅靠隐藏 UI。
- **懒加载**：chunk 与预加载；避免守卫内重复重型请求。
- **开放重定向**：`redirect` / `returnUrl` 等 query 须白名单校验。

---

## 安全（通用加深）

- **CSP**：内联脚本与 `unsafe-inline`；nonce/hash 是否合理。
- **CSRF**：cookie 会话下变更请求是否有防护（token、SameSite 等）。
- **开放重定向**：`window.location`、路由 query 与第三方回跳。
- **依赖**：已知漏洞（可提示 `npm audit`，不作为唯一依据）。

## i18n 与日期

- 字符串与 RTL；插值转义。
- 日期/时区与 `Intl`、SSR 与客户端一致性。

## 可访问性（加深）

- 自定义组件 `role` / `aria-*`；模态焦点与 `aria-modal`。
- 仅用颜色传达状态时辅以文字或图标。
