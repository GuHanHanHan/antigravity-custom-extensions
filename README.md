# Antigravity 个人效率扩展包 (`antigravity-custom-extensions`)

这是专为 [antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer) 打造的**零第三方依赖、单一挂载点隔离**的独立扩展包。  
所有个人功能代码均独立存放在本仓库 `modules/` 中，仅通过 **1 个单文件 + 3 行钩子**接入宿主仓库，让你在随时拉取上游新版时几乎零合并冲突。
直接让你的Agent读取 AGENTS.md 文件安装。

## 包含功能模块（共 11 个模块，9 项可独立开关）

| 模块文件 | 功能 | 可开关 Key |
| :--- | :--- | :--- |
| `custom-suite-manager.js` | **插件总控 & 一键 JSON 数据备份/恢复** | 核心总控 |
| `sidebar-quick-prompts.js` | **快捷提示词 & `{{变量}}` 表单模板库** | `quickPrompts` |
| `sidebar-pomodoro.js` | **左侧专注番茄钟** | `pomodoro` |
| `chat-outline-toc.js` | **右侧长对话问题大纲导航**（首页自动隐藏） | `chatOutline` |
| `chat-enhancements.js` | **公式双击复制 LaTeX + 长代码一键折叠** | `chatEnhancements` |
| `right-bubble-workspace.js` | **右侧「口袋」可挤占分屏工作台**（默认收起，点击左栏展开） | `pocket` |
| `task-completion-notifier.js` | **任务完成轻量桌面提示音** | `taskNotifier` |
| `export-studio.js` | **对话导出工作室**（Markdown / LaTeX / 高清长图 / PDF） | `exportStudio` |
| `citation-assistant.js` | **对话内文献与 BibTeX 助手**（DOI / arXiv / PMID / APA / GB/T 7714） | `citationAssistant` |
| `focus-analytics.js` | **专注与对话统计看板**（GitHub 风格热力图、趋势图） | `focusAnalytics` |
| `sidebar-utility-dock.js` | **左侧单行无框细线 SVG 图标栏 + 回答空星标收藏** | 主入口坞 |

## 目录结构

```text
antigravity-custom-extensions/
├── AGENTS.md                 # AI 助手一键挂载/安装说明
├── README.md
├── manifest.json             # 模块加载顺序与托管配置
├── package.json              # 零依赖 Node 脚本入口
├── modules/                  # 11 个独立源码模块
├── scripts/
│   ├── build-bundle.js       # 打包为单一 dist/custom-extensions-bundle.js
│   └── apply.js              # 单一挂载点接入 / 卸载 / 预检 / 宿主安装
└── test/
    └── extensions.test.js    # 独立单元测试
```

## 快速命令（无需 `npm install`）

```bash
# 1. 运行扩展包独立测试
node --test test/extensions.test.js

# 2. 检查与宿主的挂载状态
node scripts/apply.js --check --host ../antigravity-context-viewer

# 3. 一键挂载 + 重新构建宿主 + 持久化注入 Antigravity
node scripts/apply.js --install --host ../antigravity-context-viewer

# 4. 仅从宿主无损移除挂载（还原宿主 git diff，方便升级上游）
node scripts/apply.js --unapply --host ../antigravity-context-viewer
```

## 宿主升级防冲突工作流

当上游 `antigravity-context-viewer` 发布新版时：

```bash
# 第一步：无损摘除扩展包钩子（让宿主回到干净状态）
node scripts/apply.js --unapply --host ../antigravity-context-viewer

# 第二步：进入宿主目录拉取上游更新
cd ../antigravity-context-viewer && git pull

# 第三步：重新挂回扩展包并安装到 Antigravity
cd ../antigravity-custom-extensions
node scripts/apply.js --install --host ../antigravity-context-viewer
```

> 安装完成后，**完全退出 Antigravity（包括右下角系统托盘图标）并重新打开**即可生效。
