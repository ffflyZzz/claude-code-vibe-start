# Subagents 参考手册

本文档维护项目中所有可用 subagents 的能力矩阵。

---

## 调用流程（扁平架构）

```
用户任务
    ↓
main conversation (协调器)
    ├─ 注入 Layer 1 + Layer 2 记忆
    └─ 转发任务给 agent-organizer
        ↓
agent-organizer (规划专家)
    ├─ 阅读记忆，减少重复探索
    ├─ 读取代码（隔离上下文）
    ├─ 识别任务类型
    └─ 返回 JSON 计划
        ↓
main conversation (根据计划调用)
    ├── research → Explore
    ├── coding → general-purpose × N
    └── claude-code → claude-code-guide
        ↓
任务完成
    ├─ change-recorder (记录变更)
    └─ context-manager (更新记忆)
```

---

## 记忆注入矩阵

| Agent | Layer 1 | Layer 2 | 说明 |
|-------|---------|---------|------|
| agent-organizer | ✅ 完整 | ✅ 完整 | 需要全部记忆来规划 |
| Explore | ✅ 完整 | ✅ 完整 | 需要了解已完成的任务 |
| general-purpose | ✅ 完整 | ✅ 完整 | 参考之前的决策和实现 |
| claude-code-guide | ❌ | ❌ | 只需任务描述 |
| change-recorder | ❌ | ❌ | 无需项目记忆 |
| context-manager | ✅ 完整 | ✅ 完整 | 管理记忆存储 |

> ℹ️ Layer 2 记录完整任务信息（描述、文件、子任务、决策、结果），便于后续任务参考

---

## Subagents 能力矩阵

| 名称 | 类型 | 简介 | 优先级 |
|------|------|------|--------|
| **agent-organizer** | 自定义 | 规划专家、上下文隔离器 | P0 |
| **Explore** | 内置 | 代码库探索专家 | P0 |
| **general-purpose** | 内置 | 通用执行 agent | P0 |
| **claude-code-guide** | 内置 | Claude Code 文档专家 | P1 |
| **context-manager** | 自定义 | 记忆管理器 | P1 |
| **change-recorder** | 自定义 | 变更审计专家 | P0 |

---

## 任务类型分流

### Research → Explore

**触发**：询问性（"如何"、"看看"、"分析"）

> agent-organizer **只做分类**，不生成 STAR

```json
{
  "task_type": "research",
  "original_request": "帮我看看如何改造 workspace"
}
```

**main conversation 收到后**：直接把原始需求 + Layer 1 传给 Explore

**⚠️ 重要**：展示方案后询问用户是否执行，不要自动开始编码

### Coding → general-purpose × N

**触发**：指令性（"实现"、"修复"、"添加"）

```json
{
  "task_type": "coding",
  "subtasks": [
    {"agent": "general-purpose", "star": {...}},
    {"agent": "general-purpose", "star": {...}}
  ]
}
```

### Claude Code → claude-code-guide

**触发**：工具配置问题（"MCP"、"hook"、"API"）

```json
{
  "task_type": "claude-code",
  "plan": {"agent": "claude-code-guide", "star": {...}}
}
```

---

## 注意事项

1. **main conversation 只协调** - 不直接读写代码
2. **agent-organizer 优先使用记忆** - 减少重复探索
3. **STAR 法则必须遵循** - 每个任务包含完整上下文
4. **change-recorder 最后调用** - 仅在整个需求完成后

---

**文档版本**: v2.0 | **最后更新**: 2026-01-08
