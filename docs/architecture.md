# 架构设计文档

## 系统总体架构

```
                    ┌──────────────────────────────────────┐
                    │          Governor Runtime            │
                    │         (Orchestrator Layer)         │
                    └──────────────┬───────────────────────┘
                                   │
                    ┌──────────────▼───────────────────────┐
                    │         Governance Layer              │
                    │  ┌─────────────────────────────────┐  │
                    │  │ Resource Lock  │ Memory Namespace│  │
                    │  ├─────────────────────────────────┤  │
                    │  │     ACL       │   Event Bus     │  │
                    │  ├─────────────────────────────────┤  │
                    │  │    Watchdog   │     Replay      │  │
                    │  └─────────────────────────────────┘  │
                    └──────────────────────────────────────┘
                                   │
        ┌──────────────┬───────────┼───────────┬──────────────┐
        │              │           │           │              │
   ┌────▼────┐   ┌────▼────┐  ┌──▼───┐  ┌───▼───┐     ┌───▼───┐
   │  Code   │   │ Search  │  │Analysis│  │Persist│     │ Tools │
   │  Agent  │   │  Agent  │  │ Agent  │  │ Agent │     │ Layer │
   └─────────┘   └─────────┘  └───────┘  └───────┘     └───────┘
```

## 设计层次

### 第1层：Orchestrator（编排层）

Governor Runtime 负责任务拆分、优先级排序、子Agent调度。所有任务通过标准格式下发：

```json
{
  "task_id": "uuid",
  "priority": 1-5,
  "owner": "agent_name",
  "status": "pending|running|completed|failed",
  "result": "output",
  "memory_ref": "path/to/memory"
}
```

### 第2层：Governance（治理层）

- **Resource Lock**：基于 Condition Variable 的锁管理器，支持超时和优先级抢占
- **Memory Namespace**：每个Agent独立的记忆空间，隔离+去敏+ACL
- **ACL**：文件写入权限校验，禁止跨Namespace写入
- **Event Bus**：统一事件总线，支持采样、聚合、回溯
- **Watchdog**：进程级心跳监控，连续3次失败熔断5分钟
- **Replay**：操作输出归档，保证可审计

### 第3层：Worker Agents（工作层）

异构Worker Agent各自独立运行，不持有系统决策权，只负责执行指定任务。
