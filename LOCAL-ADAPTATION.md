# 本地适配说明：DSH 0.4.0-rc.1

## 来源与状态

- 上游：[ABING1111/dsh-codex-model-effort-selector](https://github.com/ABING1111/dsh-codex-model-effort-selector)，**v1.1.5**，commit `9f969c6`（2026-12-09）。
- 本地版本：`1.1.5-dsh0.4.1`。
- 适配目标：DSH Desktop **0.4.0-rc.1**（Windows，当前 `desktop` profile）。
- 本目录是独立的本地副本，未修改上游仓库，也未向上游发布。
- 安装方式：通过 DSH 插件管理器按本地目录安装（`plugin_manager install_bundle`）；profile 中的 `dsh-codex-model-effort-selector` 是指向本目录的符号链接，**安装期间不要移动或删除本目录**。

## 兼容改动

1. **版本声明**（`package.json`）
   - 版本改为 `1.1.5-dsh0.4.1`。
   - 新增 `engines.dsh: "^0.4.0-rc.1"`。
   - 移除会拒绝 0.4 的旧 `peerDependencies`（原为 `@deepseek-ai/dsh: >=0.2.0-rc.2 <0.3.0`）。
2. **Cordis 服务注入**（`client.js`）
   - DSH 0.4 的关联服务键改为冒号形式。本插件改为注入 `remote:session`、`remote:models`、`remote:subagents`，Agent Teams 改为延迟注入 `remote:agentTeams`。
   - 与 0.4 官方 `ModelSelect` / `ModelDirectoryResolver` 的注入合同对齐，避免 `directoryFor()` / `select()` 访问 Remote 服务时报“without inject”。
3. **会话类型**（`client.js`）
   - 按 0.4 官方 `modelSelectable()` 规则：根会话以及 `mode === 'continuable'` 的可继续子会话都可使用模型选择；`one-shot` / `unknown` 子会话仍禁用。
4. **DeepSeek 提供方的 Off 档**（`client.js`）
   - 与 0.4 官方菜单一致：对 `deepseek-account` / `deepseek-official` 隐藏非默认的 `off` 档（模型默认档为 `off` 时保留）。
   - 原因：已有思考历史的会话切到 `off` 后，下一次请求可能被接口拒绝（`content[].thinking ... must be passed back to the API`）。已在当前会话实际遇到并确认。
5. **测试期望**（`test/verify.mjs`、`test/slots-integration.mjs`）
   - 更新为 0.4 冒号服务键、可继续子会话规则，并补充 Off 隐藏规则的静态断言。

视觉样式、滑条交互、模型列表、Fast 开关、重置等上游功能保持不变。

## 实际验证（2026-12-29）

![DSH 0.4.0-rc.1 实际弹层：Ultra 档、Codex 风格滑条与多团队协作按钮](docs/local/dsh-0.4-popover.png)

- **安装**：`install_bundle` 返回 `application: applied`、`enabled: true`、`version: 1.1.5-dsh0.4.1`；profile 依赖与 bundle 列表均出现本插件。
- **槽位接管**：`cordis_inspect` 查询 `conversation.input.model`：本插件以 `priority: -1`、`active: true` 占用，官方条目 `priority: 0` 变为 `inactive`。
- **实际界面**：
  - 模型选择位显示 Codex 风格弹层，包含模型名 `DeepSeek-V4.1-Flash`、`Ultra` 标题、紫罗兰星尘滑条、重置按钮；
  - 左侧显示插件自带的“多团队协作”按钮（说明 `remote:agentTeams` 延迟注入成功）；
  - 可进入按 provider 分组的模型列表视图（含搜索框与模型档位徽标）。
- **真实切换**：在 DSH 窗口将推理强度从 **Ultra → Off → Ultra**，界面与选择均提交并生效；关闭弹层后恢复为 Ultra。
- **测试中遇到的一次错误**：切到 `Off` 时，当前带思考历史的会话出现一次 `INVALID_REQUEST: The content[].thinking in the thinking mode must be passed back to the API`；恢复 `Ultra` 后会话继续正常。随后按官方 0.4 规则隐藏 DeepSeek 提供方的非默认 `off`，并通过 `set_plugin` 触发插件重新加载（`application: applied`）。**这是接口对关闭思考的限制，不是插件渲染或提交失败。**
- **离线检查**（`DSH_ASAR=E:\deepseek\resources\app.asar`）：
  - `test/verify.mjs`：49/49
  - `test/palette.mjs`：24/24
  - `test/encoding.mjs`：27/27
  - `test/collapse-regression.mjs`：6/6
  - `test/slots-integration.mjs`：9/9（1 项因当前构建中 SlotCore 不是构造函数而 SKIP）
  - `test/seat-lifecycle.mjs`：0/0（2 项因 0.4 中 registry 区域无法提取而 SKIP）

## 已知限制 / 未验证

- 本插件接管整个 `conversation.input.model` 槽位，因此 0.4 官方菜单新增的子槽位内容（模型名角标 `label`、团队图标 `teamIcon`、其他插件的 `options` / `pane`）不会出现在此弹层内；Agent Teams 由插件自带按钮提供。
- Fast（⚡）是上游定义的视觉开关，不改变真实速度或用量。
- 界面词汇仅内置中文与英文；其他 DSH 界面语言未验证。
- 尚未逐一验证：切换具体模型、搜索、重置、Fast、暗色主题、新会话与子会话中的显示；未验证最终 Off 隐藏改动在重载后通过界面重新打开弹层的效果（代码与静态检查已更新，重载返回 `applied`）。
- 这是针对 0.4.0-rc.1 的非官方本地适配；DSH 后续升级可能再次改动槽位或 Remote 接口，需要重新核对。
- `test/verify.mjs`、`test/slots-integration.mjs` 已针对 0.4 修改；其余旧测试的跳过来源见上。

## 回退与卸载

- 在 DSH 的“插件”页面停用/移除本插件，或调用 `plugin_manager` 的 `remove_bundle`（目标 `dsh-codex-model-effort-selector`）。
- 移除后再删除本目录；不要在仍安装时直接删除，因为 profile 使用符号链接指向这里。
- 安装前的 profile 配置文件备份：`../.tmp/profile-backup-before-codex-0.4-20261229/`（`package.json`、`pnpm-lock.yaml`、`cordis.patch.yml`、`cordis.yml`、`pnpm-workspace.yaml`）。
