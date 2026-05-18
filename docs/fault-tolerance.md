# 三防死机系统设计

## 概述

本系统设计了3层容错保护机制，每一层覆盖不同的故障范围，层层递进，确保系统在极端条件下仍能存活。

```
故障范围：     工具调用循环  →  进程级故障  →  无限等待
保护层：       L1 loopDetection  →  L2 Watchdog  →  L3 runTimeoutSeconds
熔断方式：     自动熔断      →  杀进程+冷却  →  Gateway 原生超时
```

## L1: loopDetection（调用循环检测）

由 Gateway 内置，实时监控工具调用模式：

- `genericRepeat`：同一工具反复调用
- `knownPollNoProgress`：轮询无进展
- `pingPong`：Agent之间来回转圈

→ 检测到以上模式，**自动熔断**，返回错误。

## L2: Guardian Watchdog（守护进程）

运行在 8901 端口的独立守护进程：

- 所有子 Agent 定期发送心跳
- 超时未心跳 → 标记 suspect
- 连续 3 次心跳缺失 → 标记 dead → 触发熔断
- 熔断持续 5 分钟 → 自动恢复

```python
class GuardianWatchdog:
    def __init__(self):
        self.agents = {}  # agent_id → {last_heartbeat, status, fault_count}
        self.fault_threshold = 3
        self.cooldown_seconds = 300

    def heartbeat(self, agent_id):
        self.agents[agent_id].last_heartbeat = now()
        if self.agents[agent_id].status == 'suspect':
            self.agents[agent_id].status = 'alive'

    def check(self):
        for agent_id, info in self.agents.items():
            if now() - info.last_heartbeat > 30:
                info.fault_count += 1
                if info.fault_count >= self.fault_threshold:
                    self.fuse(agent_id)
```

## L3: runTimeoutSeconds（原生超时）

Gateway 层面的子 Agent 超时控制，配置在 `openclaw.json`：

```json
{
  "subagents": {
    "runTimeoutSeconds": 90,
    "maxConcurrent": 4
  }
}
```

所有子 Agent 任务执行超过 90 秒将被 Gateway 强制杀死，防止无限等待。

## 熔断恢复流程

```
故障检测 → 熔断标记 → 冷却等待 → 状态恢复 → 重新分配
   ↑                                        │
   └──────── 新任务尝试 ─────────────────────┘
```

## 测试结果

- ✅ 6小时持续运行：零崩溃
- ✅ 8种故障注入：全部存活
- ✅ Context Isolation 20轮：零泄漏
- ✅ 多任务锁竞争：零冲突
