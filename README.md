# Claude Code 分层记忆工作流脚手架

一个基于分层记忆架构的 Claude Code 工作流模板，提供 `.claude/` 目录结构与 Subagent 协作规则，适合作为 vibe coding 的起步脚手架。

## 特性

- **分层记忆架构**：Layer 1 (项目级) + Layer 2 (会话级) 记忆管理
- **上下文隔离**：通过 agent-organizer 在隔离环境中分析代码，节省 main conversation
- **任务分类**：自动识别 research / coding / claude-code 任务类型
- **完整记录**：自动记录变更日志和会话记忆

## 前置条件

- 已安装并可使用 Claude Code
- 准备好 Anthropic API Key

## 截图展示

### 启动时的上下文占用 (/context)

![启动时的上下文占用](docs/images/start_claude_code.png)

### 可用的 Subagents 列表 (/agents)

![Subagents 列表](docs/images/subagents.png)

### 完成任务后的上下文占用 (/context)

![完成任务后的上下文占用](docs/images/after_some_tasks.png)

## 目录结构

```
example_claude_workflow/
├── CLAUDE.md              # 主配置文件，定义工作流规则
├── SUBAGENTS.md           # Subagent 能力矩阵
├── CHANGELOG.md           # 变更日志（自动维护）
├── README.md              # 使用说明
├── settings.json          # Claude Code 环境配置（需要填入你的 API Key）
├── agents/                # Subagent 定义
│   ├── agent-organizer.md # 规划专家
│   ├── context-manager.md # 记忆管理器
│   └── change-recorder.md # 变更记录器
├── context/               # 记忆存储
│   ├── project-memory.json           # Layer 1: 项目记忆
│   └── sessions/
│       └── session-YYYY-MM-DD.json   # Layer 2: 会话记忆
└── docs/
    └── images/            # 截图
        ├── start_claude_code.png
        ├── subagents.png
        └── after_some_tasks.png
```

## 工作流程

```
用户任务
    ↓
Step 0: 获取记忆 (context-manager)
    ↓
Step 1: 任务分类/拆分 (agent-organizer)
    ↓
Step 2: 征求用户意见 (AskUserQuestion)
    ↓
Step 3: 分流执行
    ├── research → Explore
    ├── coding → general-purpose × N
    └── claude-code → claude-code-guide
    ↓
Step 4: 收尾
    ├── change-recorder (记录变更)
    └── context-manager (更新会话记忆)
```

## 使用方法

1. 将此目录复制到你的项目根目录，重命名为 `.claude`
2. 编辑 `.claude/settings.json`，填入你的 Anthropic API Key（建议将该文件加入 `.gitignore`）
3. 编辑 `.claude/CLAUDE.md` 中的项目信息（例如：`- 项目详细介绍: <你的项目 README 路径>`）
4. 处理示例记忆文件（任选其一）：
   - 修改 `.claude/context/project-memory.json` 为你的项目信息；或
   - 删除该文件，让 `context-manager` 首次运行时自动初始化
5. 删除 `.claude/context/sessions/session-example.json`（避免示例内容干扰）
6. 开始使用 Claude Code

## 自定义

- 修改 `CLAUDE.md` 中的规则以适应你的项目
- 调整 `agents/` 下的 Subagent 定义以改变行为
- 根据需要添加新的 Subagent

## 优点

1. 充分利用 Subagent 的隔离能力，降低上下文污染/膨胀
2. 提供自动持久化记忆管理，减少重复探索，节省 Token
3. 提高 main conversation 的有效性，减少 /compact 和 /clear 的使用频率
4. 执行中遵循 STAR 法则，任务拆解清晰，可追踪可验证

## 副作用/限制

1. Subagent 执行期间 Terminal 可能出现闪屏（原因待排查），输出细节可能不易阅读
2. 内存占用可能偏高，极端情况下 Terminal Session 可能卡死
3. API 调用次数明显提升

## 许可

MIT License
