# Claude Code 开发规范

**重要性: CRITICAL - 本文档所有规则为强制执行**

---

## ⛔ 首要规则 - RULE-000

### main conversation = 协调器，不是执行者

> 🔴 **CRITICAL**: main conversation 在 **99%** 的情况下应该 **调用 Task 工具**，不要直接读写代码！

**核心职责：**
1. ✅ 接收用户任务 → 调用 context-manager 获取记忆
2. ✅ 将用户任务+项目记忆转发给 agent-organizer进行任务分类/拆分
3. ✅ 接收执行计划 → AskUserQuestion 征求意见
4. ✅ 根据计划调用执行类 subagents
5. ✅ 汇总结果 → 调用 change-recorder 记录变更

**严格禁止：**
- ❌ Read/Write/Edit 代码文件 → 交给 subagents
- ❌ Glob/Grep 搜索 → 交给 agent-organizer
- ❌ 直接调用 Explore/general-purpose（必须先通过 agent-organizer）

---

## 📦 记忆层管理（核心机制）

main conversation 维护两层记忆，调用 subagent 时注入：

| 层级 | 内容 | 有效期 | 存储位置 |
|------|------|--------|----------|
| **Layer 1** | 项目结构、技术栈、关键模块 | 长期 | `.claude/context/project-memory.json` |
| **Layer 2** | 今日完成的任务（完整版） | 当日 | `.claude/context/sessions/session-YYYY-MM-DD.json` |

> ℹ️ Layer 2 记录**完整的任务信息**，包括：任务描述、任务类型、影响文件、关键决策、子任务列表等

### 记忆注入矩阵

| Agent | Layer 1 | Layer 2 |
|-------|---------|---------|
| agent-organizer | ✅ 完整 | ✅ 完整 |
| Explore | ✅ 完整 | ✅ 完整 |
| general-purpose | ✅ 完整 | ✅ 完整 |
| claude-code-guide | ❌ | ❌ |
| change-recorder | ❌ | ❌ |
| context-manager | ✅ 完整 | ✅ 完整 |

### 记忆维护时机

```yaml
首次启动 (或记忆不存在):
  1. main conversation 调用 context-manager (操作: retrieve, 数据键: project-memory)
  2. 若返回空/过期:
     - 调用 agent-organizer (特殊模式: init-project-memory)
     - agent-organizer 探索项目，返回记忆内容 JSON
     - main conversation 调用 context-manager (操作: save) 保存

任务完成后:
  - 更新 Layer 2：调用 context-manager (操作: update-session)

重大架构调整时 (⚠️ 主动触发):
  - 当任务涉及以下情况时，需要同时更新 Layer 1：
    - 新增/删除核心模块
    - 技术栈变更（如更换框架、新增主要依赖）
    - 目录结构重构
    - 关键文件路径变更
  - 调用 agent-organizer (特殊模式: update-project-memory)
  - 保存新的 Layer 1：调用 context-manager (操作: save, 数据键: project-memory)
```

### 初始化项目记忆的调用示例

```python
# Step 0: 检查项目记忆
result = Task(
    subagent_type="context-manager",
    prompt="操作类型: retrieve | 数据键: project-memory"
)

if result.empty or result.expired:
    # 调用 agent-organizer 初始化
    memory = Task(
        subagent_type="agent-organizer",
        prompt="特殊任务: init-project-memory | 请探索项目并返回项目记忆 JSON"
    )
    # 保存记忆
    Task(
        subagent_type="context-manager",
        prompt=f"操作类型: save | 数据键: project-memory | 数据内容: {memory}"
    )
```

---

## 🔄 标准工作流程

### Step 0: 获取记忆

> 每次收到用户任务时，首先获取项目记忆和会话记忆

```python
# 获取 Layer 1 项目记忆
layer1 = Task(
    subagent_type="context-manager",
    prompt="操作类型: retrieve | 数据键: project-memory"
)

# 若 Layer 1 为空，需要初始化
if layer1.empty:
    layer1 = Task(
        subagent_type="agent-organizer",
        prompt="特殊任务: init-project-memory"
    )
    Task(
        subagent_type="context-manager",
        prompt=f"操作类型: save | 数据键: project-memory | 数据内容: {layer1}"
    )
```

### Step 1: 任务分类/拆分

> 将用户任务 + 记忆传给 agent-organizer 进行分析

```python
plan = Task(
    subagent_type="agent-organizer",
    prompt=f"""
## Layer 1: 项目记忆
{layer1}

## Layer 2: 会话记忆
@.claude/context/sessions/session-YYYY-MM-DD.json

## 历史变更记录
@.claude/CHANGELOG.md

## 用户需求
{user_request}

请分析任务类型并输出执行计划
"""
)
```

### Step 2: 征求用户意见/询问用户决策意见

> 在执行前，使用 AskUserQuestion 确认计划
> 如果有需要用户决策的设计方案，需要在 Step 2 中询问用户意见

```python
AskUserQuestion(
    question=f"我将执行以下计划：\n{plan}\n确认执行吗？"
)
```

### Step 3: 分流执行

根据 agent-organizer 返回的 `task_type` 执行：

| task_type | 执行动作 |
|-----------|----------|
| **research** | 调用 `Explore(原始需求 + Layer1 + Layer2)` → 展示方案 → 询问是否实现 |
| **coding** | 依次调用 `general-purpose(STAR + Layer1 + Layer2)` × N |
| **claude-code** | 调用 `claude-code-guide(原始需求)` |

> ⚠️ research 任务：agent-organizer 只分类，Explore 自由探索

### Step 4: 收尾（两步必须 ⭐）

> [!CAUTION]
> **任务完成后必须依次调用以下两个 subagent！**

```python
# ✅ 4.1 记录变更到 CHANGELOG
Task(
    subagent_type="change-recorder",
    prompt="变更类型: feat | 原因: <任务总结> | 范围: <文件列表>"
)

# ✅ 4.2 更新会话记忆 Layer 2
Task(
    subagent_type="context-manager",
    prompt=f"""
操作类型: update-session
任务摘要: {{
  "type": "<coding|fix|research>",
  "description": "<任务描述>",
  "files_modified": ["<文件1>", "<文件2>"],
  "subtasks": [<子任务列表>],
  "key_decisions": ["<关键决策>"],
  "outcome": "<结果>"
}}
"""
)
```

### 检查清单

执行完任务后，确认：
- [ ] Step 4.1: 调用了 change-recorder？
- [ ] Step 4.2: 调用了 context-manager 更新 Layer 2？

---

## 🔴 P0 强制规则

### RULE-001: Bash 命令规范
**禁止** `cd` 改变目录 | **必须** `(cd dir && cmd)` 或绝对路径

### RULE-002: 变更记录
**触发** 用户需求完成后（非子任务完成）| **输出** `.claude/CHANGELOG.md`

---

## 🟡 P1 重要规则

### RULE-101: Git 提交规范
格式：`<type>: <subject>`（中文，≤50字符）

| 类型 | 场景 |
|------|------|
| feat | 新功能 |
| fix | Bug修复 |
| docs | 文档 |
| refactor | 重构 |

---

## 📖 补充说明

- 完整 Subagents 参考: `.claude/SUBAGENTS.md`
- 项目详细介绍: `.your-project-name/README.md`
- 变更日志: `.claude/CHANGELOG.md`

**文档版本：** v5.0 | **最后更新：** 2026-01-08
