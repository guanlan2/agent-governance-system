# 治理层设计文档

## 设计理念

传统多Agent系统的痛点：

| 问题 | 表现 | 后果 |
|:----|:-----|:-----|
| Agent 互相污染 | Token耗尽、模型错乱 | 系统崩溃 |
| 无权限控制 | 任意Agent可写系统文件 | 配置损坏 |
| 无审计追踪 | 问题复现困难 | 无法排查 |
| 无资源隔离 | 高负载下互相抢占 | 服务降级 |

**Governance Layer** 通过6个核心组件解决这些问题。

## 核心组件

### 1. Resource Lock（资源锁）

```python
class ResourceLock:
    """基于 Condition Variable 的锁管理器"""
    
    def acquire(self, agent_id, resource, timeout=30):
        # 请求锁，超时自动放弃
        # 支持优先级抢占
        
    def release(self, agent_id, resource):
        # 释放锁，唤醒等待队列
```

### 2. Memory Namespace（记忆命名空间）

```
记忆分区：
冰儿 🧊   → memory/          （全权限）
小冰 🧊   → memory/xiaobing/ （只读他人，写自己）
小电 ⚡   → memory/xiaodian/ （只读他人，写自己）
小火 🔥   → memory/xiaohuo/  （只读他人，写自己）
小K 💻    → memory/xiaoK/    （只读他人，写自己）
```

- 隔离：各个Agent**只能写自己的命名空间**
- 去敏：写入前自动过滤敏感信息
- ACL：文件路径级权限校验

### 3. ACL（访问控制）

```json
{
  "rules": [
    {
      "agent": "xiaobing",
      "action": "write",
      "path": "memory/xiaobing/**",
      "allow": true
    },
    {
      "agent": "xiaohuo",
      "action": "write",
      "path": "memory/core/**",
      "allow": false
    }
  ]
}
```

### 4. Event Bus（事件总线）

统一事件通道，所有操作生成事件：

```python
class EventBus:
    def emit(self, event_type, payload):
        # 类别：resource_lock / memory_write / fault / heartbeat
        # 采样率：高频率事件自动降采样
        # 聚合：同类事件合并统计
        
    def subscribe(self, agent_id, event_types):
        # 按需订阅感兴趣的事件
```

### 5. Watchdog（守护进程）

详见 [fault-tolerance.md](./fault-tolerance.md)

### 6. Replay（重放系统）

- 所有Agent输出自动归档
- 支持按时间/Agent/事件类型回溯
- 用于故障排查和审计

## 上下文熔断

当满足以下任一条件：
- 上下文 > 70%
- 连续失败 > 3 次
- 输出重复
- Agent 开始自言自语
- Token 消耗异常

→ 立即：总结当前状态 → 关联记忆 → 重启 Session

## Worker 禁令

- ❌ 禁止绕过 Governance Layer
- ❌ 禁止自治决策（只执行，不治理）
- ❌ 禁止修改系统核心文件
- ❌ 禁止自由扩散任务
- ❌ 禁止跨 Namespace 写入

✅ Worker 的职责是**执行**，不是治理。
