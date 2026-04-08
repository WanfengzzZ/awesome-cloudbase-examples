# Clawd on Desk — CloudBase CLI 桌面伴侣

一个能**实时感知腾讯云开发 CLI 操作状态**的桌面宠物。当你执行 `tcb` / `cloudbase` 命令时，桌宠会根据命令类型做出对应动画反应——部署时趴键盘打字、上传时搬箱子、删除时扫地、出错时惊慌、成功时开心。同时支持 CodeBuddy（腾讯云代码助手）的 Hook 集成。

> 基于开源项目 [clawd-on-desk](https://github.com/rullerzhou-afk/clawd-on-desk)（600+ Star，MIT License），本案例展示如何为 CloudBase CLI 和 CodeBuddy 开发桌面伴侣集成。

## 功能介绍

### CloudBase CLI 集成（双层检测）

**77 条 CLI 命令** 映射到 **9 种桌宠动画状态**：

| 命令类型 | 示例命令 | 桌宠状态 | 动画表现 |
|---------|---------|---------|---------|
| AI 相关 | `tcb ai` | juggling | 多球杂耍 🤹 |
| 部署/执行 | `tcb fn deploy` / `tcb deploy` | working | 趴键盘打字 ⌨️ |
| 查询/列表 | `tcb fn list` / `tcb env list` | thinking | 托腮思考 🤔 |
| 上传/下载 | `tcb storage upload` / `tcb fn copy` | carrying | 搬箱子 📦 |
| 删除/清理 | `tcb fn delete` / `tcb storage delete` | sweeping | 扫地清理 🧹 |
| 登录/授权 | `tcb login` / `tcb service auth` | notification | 铃铛通知 🔔 |
| 帮助/版本 | `tcb -h` / `tcb -v` | idle | 空闲待机 |
| 命令成功 | 退出码 0 | attention | 开心举手 😊 |
| 命令失败 | 退出码非 0 或输出含 ✖ | error | 惊慌报错 😱 |

**双层检测机制**：
- **第一层 · 进程轮询**：每 2 秒扫描系统进程，匹配 `tcb` / `cloudbase` 进程，解析命令参数映射到对应动画状态
- **第二层 · Shell Hook**：注入 `~/.zshrc`，通过 `tee` 捕获输出 + `grep '✖'` 检测错误标记，精确判定命令成功或失败

> 为什么需要两层？macOS 无法从外部获取进程退出码。进程轮询只能知道"进程在不在"，Shell Hook 通过捕获输出判定"成功还是失败"。两层分工互补，互不冲突。

### CodeBuddy 集成（Hook 模式）

**7 个 Hook 事件** 映射到桌宠状态：

| Hook 事件 | 桌宠状态 | 含义 |
|-----------|---------|------|
| `SessionStart` | idle | 会话开始，桌宠醒来 |
| `SessionEnd` | sleeping | 会话结束，桌宠入睡 |
| `UserPromptSubmit` | thinking | 用户提问，托腮思考 |
| `PreToolUse` | working | AI 执行工具，趴键盘打字 |
| `PostToolUse` | working | 工具执行完毕 |
| `Stop` | attention | 任务完成，开心举手 |
| `Notification` | notification | 系统通知 |

启动时自动将 Hook 注册到 `~/.codebuddy/settings.json`，采用 Claude Code 兼容的嵌套格式，幂等注册。

### 其他特性

- **12 种动画状态**：SVG 矢量动画，含睡眠序列、眼球追踪、点击反应
- **多 Agent 共存**：同时支持 Claude Code、Codex CLI、Copilot CLI、Gemini CLI、Cursor Agent
- **迷你模式**：拖到屏幕边缘隐藏，悬停时探头
- **权限气泡**：浮动卡片审批 AI 工具权限请求

## 技术栈

| 技术 | 用途 |
|------|------|
| Electron | 桌面应用框架，透明窗口 + 点击穿透 |
| Node.js | 主进程逻辑、HTTP 服务器、进程轮询 |
| SVG 动画 | 12 种状态的矢量动画 |
| HTTP Server | 端口 23333，接收 Hook 状态变更 |
| Shell Hook | Zsh 函数注入，捕获 CLI 退出状态 |

## 目录结构

```
tcb-demo-clawd-on-desk/
├── README.md                 # 本文件
├── package.json              # 项目配置
├── launch.js                 # 启动入口
├── LICENSE                   # MIT License
├── agents/                   # Agent 注册
│   ├── registry.js           # Agent 注册中心
│   ├── cloudbase-cli.js      # ⭐ CloudBase CLI Agent
│   ├── codebuddy.js          # ⭐ CodeBuddy Agent
│   ├── claude-code.js        # Claude Code Agent
│   └── ...                   # 其他 Agent
├── hooks/                    # Hook 实现
│   ├── cloudbase-hook.js     # ⭐ CloudBase CLI 双层检测（77条命令映射）
│   ├── cloudbase-install.js  # ⭐ CloudBase CLI 安装逻辑
│   ├── cloudbase-shell-hook.sh # ⭐ Shell Hook（退出态检测）
│   ├── codebuddy-hook.js     # ⭐ CodeBuddy Hook（7个事件映射）
│   ├── codebuddy-install.js  # ⭐ CodeBuddy Hook 注册
│   ├── install.js            # 统一安装入口
│   └── ...                   # 其他 Hook
├── src/                      # 核心源码
│   ├── main.js               # Electron 主进程
│   ├── server.js             # HTTP 服务器（端口 23333）
│   ├── state.js              # 状态机（优先级、会话管理）
│   ├── renderer.js           # 渲染器（SVG 动画切换、眼球追踪）
│   └── tick.js               # 主循环（光标追踪、闲置检测）
├── assets/                   # 资源文件
│   ├── svg/                  # SVG 动画文件
│   └── sounds/               # 音效
└── extensions/               # VS Code 扩展
```

## 部署和使用说明

### 环境要求

- Node.js >= 18
- macOS / Windows 11 / Ubuntu Linux

### 安装运行

```bash
# 克隆本案例
git clone <本仓库地址>
cd web/tcb-demo-clawd-on-desk

# 安装依赖
npm install

# 启动桌宠（自动注册 CloudBase CLI Hook 和 CodeBuddy Hook）
npm start
```

### 验证 CloudBase CLI 集成

```bash
# 桌宠启动后，在另一个终端执行：
tcb env list        # 桌宠进入"思考"状态
tcb fn deploy       # 桌宠进入"工作"状态
tcb storage upload  # 桌宠进入"搬箱子"状态
```

### 验证 CodeBuddy 集成

在 CodeBuddy IDE 中开始对话，桌宠会根据 AI 工具的操作自动切换动画状态。

## 核心代码说明

### CloudBase CLI 命令映射（hooks/cloudbase-hook.js）

```javascript
// 77 条命令映射到 9 种状态（按 key 长度降序匹配，长 key 优先）
const commandStateMap = {
  'ai': 'juggling',
  'fn deploy': 'working',
  'fn list': 'thinking',
  'storage upload': 'carrying',
  'fn delete': 'sweeping',
  'login': 'notification',
  '-h': 'idle',
  // ... 完整 77 条
};
```

### 双层检测分工

```
进程轮询层（每2秒）→ 只发运行状态（working/thinking/carrying...）
Shell Hook层（命令退出时）→ 只发退出状态（attention成功/error失败）
→ 两层不冲突，Shell Hook 优先级更高，自动覆盖
```

## 致谢

- 原项目：[clawd-on-desk](https://github.com/rullerzhou-afk/clawd-on-desk) by [@rullerzhou-afk](https://github.com/rullerzhou-afk)
- CloudBase CLI & CodeBuddy 集成：[@WanfengzzZ](https://github.com/WanfengzzZ)
- Clawd 像素艺术参考：[clawd-tank](https://github.com/marciogranzotto/clawd-tank) by [@marciogranzotto](https://github.com/marciogranzotto)

## 许可证

MIT License — 详见 [LICENSE](./LICENSE)
