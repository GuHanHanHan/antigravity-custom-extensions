# AGENTS.md — `antigravity-custom-extensions` 操作规范

当用户要求你「挂载 / 更新 / 安装这个扩展包到 `antigravity-context-viewer`（或 Antigravity 客户端）」时，请严格按以下步骤执行：

## 环境约束
- 本扩展包为 **零第三方依赖**（纯 Node.js 标准库），**禁止执行 `npm install`**。
- **严禁从会话内结束或重启正在运行的 `Antigravity.exe` 进程**；全部完成后提醒用户手动完全退出客户端（包含右下角系统托盘图标）并重新打开即可生效。

## 标准执行步骤

1. **运行扩展包自身测试**：
   ```bash
   node --test test/extensions.test.js
   ```
2. **定位宿主仓库 `antigravity-context-viewer`**（通常位于同级目录 `../antigravity-context-viewer`），先预检：
   ```bash
   node scripts/apply.js --check --host "<宿主仓库路径>"
   ```
3. **单一挂载点注入并构建宿主渲染层**：
   ```bash
   node scripts/apply.js --host "<宿主仓库路径>"
   ```
   该步骤只会在宿主写入 `src/renderer/custom-extensions-bundle.js`，并在 `src/renderer/main.js`（1 行）与 `scripts/build-renderer.js`（2 行带 `// @AG_EXT_HOOK` 标记）植入单一挂载钩子，随后自动执行宿主的 `build-renderer.js` 与 `node --check meter-renderer.js`。
4. **在宿主仓库运行回归测试**（如环境允许）：
   ```bash
   node --test meter-renderer.test.js
   ```
5. **完成 ASAR 持久化注入**（在宿主仓库执行，如沙箱因互斥锁超时则使用提权执行）：
   ```bash
   node cli.js install
   ```
   确认输出包含 `ASAR 持久化注入完成`，且已开启的模块（如客户端界面汉化）保持 `[配置: 已开启]`。

## 如何无损卸载以便拉取上游更新
```bash
node scripts/apply.js --unapply --host "<宿主仓库路径>"
```
执行后宿主的 `src/renderer/main.js` 与 `scripts/build-renderer.js` 将恢复零修改状态，可安全执行 `git pull`。
