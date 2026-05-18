# Agent Governance System 🧠⚙️

> 一个基于 **Governance Layer（治理层）** 架构的本地化多智能体协作系统。
> 主 Agent 作为 Governor Runtime 协调多个异构 Worker Agent，实现安全、稳定、可审计的自动化工作流。

---

## 🏗️ 系统架构

```
                          ┌─────────────────────────────────┐
                          │      Governor Runtime (主Agent)   │
                          │   Orchestrator + Governance Layer│
                          └──────────┬──────────────────────┘
                                     │
                   ┌─────────────────┼────────────────────┐
                   │                 │                     │
            ┌──────▼──────┐  ┌──────▼──────┐  ┌─────────▼────────┐
            │  Code Agent  │  │ Search Agent│  │  Analysis Agent   │
            │ (Kimi Code)  │  │  (Nanobot)  │  │  (Mini-Agent)     │
            │  🔥 小火     │  │  ⚡ 小电    │  │  🧊 小冰          │
            └──────┬──────┘  └──────┬──────┘  └─────────┬────────┘
                   │                 │                     │
            ┌──────▼──────┐         │                     │
            │Persist Agent│         │                     │
            │  (KinBot)   │         │                     │
            │  💜 小紫    │         │                     │
            └──────┬──────┘         │                     │
                   │                 │                     │
                   └─────────────────┼─────────────────────┘
                                     │
                           ┌─────────▼──────────┐
                           │  Governance Layer   │
                           │  ─────────────────  │
                           │  • Resource Lock    │
                           │  • Memory Namespace │
                           │  • ACL              │
                           │  • Event Bus        │
                           │  • Watchdog         │
                           └────────────────────┘
```

### 🔐 Governance 设计原则

- **Worker 非自治**：所有子 Agent 只执行、不治理
- **资源隔离**：每个 Agent 有独立 Memory Namespace
- **操作审计**：所有操作通过 Event Bus 记录
- **安全熔断**：三防系统确保 99.9% 可用性

---

## ✨ 核心特性

### 1️⃣ 三防死机系统（Triple Fault Protection）

| 层级 | 系统 | 防护目标 | 说明 |
|:---:|:----|:---------|:----|
| **L1** | `loopDetection` (Gateway 内置) | 工具调用循环 | genericRepeat / knownPollNoProgress / pingPong → 自动熔断 |
| **L2** | `Guardian Watchdog` (自建 8901) | 进程级超时 | 连续失败 3 次熔断 5 分钟 |
| **L3** | `runTimeoutSeconds: 90` | 子 Agent 超时 | Gateway 原生超时杀死 |

> ✅ 6 小时极限稳定性测试通过
> ✅ 8 种故障注入全部存活
> ✅ 连续 20 轮上下文隔离测试零泄漏

### 2️⃣ Governance Layer（治理层）

```
GOVERNANCE ARCHITECTURE:

资源申请  →  Resource Lock    →  分配/等待/超时
记忆写入  →  Memory Namespace →  隔离/去敏/ACL
危险操作  →  Watchdog         →  熔断/告警/恢复
事件记录  →  Event Bus        →  采样/聚合/回溯
输出归档  →  Replay           →  可审计/可复盘
文件写入  →  ACL              →  权限校验/拒绝
```

### 3️⃣ 记忆系统（Memory System v3）

双层记忆架构，解决大模型的长期记忆痛点：

- **第一层：文件记忆** — 13 个分类子目录（技能/教训/任务/系统/配置/日记/文档/情报等），hybrid 搜索（向量 70% + 文本 30%）
- **第二层：编译 Wiki** — memory-wiki 插件自动编译记忆为结构化声明
- **主动召回** — 对话前自动搜索记忆，不遗漏历史经验

### 4️⃣ 子 Agent 分工协作

| Agent | 角色 | 工具栈 | Runtime |
|:------|:----|:-------|:--------|
| 🔥 **小火** | 编码/编译 | Kimi Code CLI (K2.6) | claw.exe 独立进程 |
| ⚡ **小电** | 搜索/工具 | Nanobot (MiniMax M2.7) | HTTP API @8900 |
| 🧊 **小冰** | 分析/数据处理 | Mini-Agent + 向量记忆 | CLI 独立进程 |
| 💻 **小K** | 编程开发 | Kimi Code CLI v1.41 | CLI 独立进程 |

---

## 🛠️ 技术栈

| 领域 | 技术 |
|:----|:-----|
| **主框架** | OpenClaw Gateway (Node.js) |
| **模型** | DeepSeek V4 Flash / MiniMax M2.7 / Kimi K2.6 |
| **子 Agent** | claw.exe / Nanobot / Mini-Agent / Kimi CLI |
| **搜索** | Tavily API / Scrapling / Bing / CDP Proxy |
| **推理** | Ollama 便携版 (本地 LLM) |
| **图像** | ComfyUI (Stable Diffusion XL) |
| **视频** | Wan2.2 GGUF (本地 T2V) |
| **语音** | OpenAI Whisper (本地 STT) |
| **浏览器** | Chrome CDP @9223 → Proxy @3456 |

---

## 📊 稳定性验证

| 测试项目 | 结果 |
|:---------|:----:|
| 6 小时持续运行 | ✅ 零崩溃 |
| Context Isolation 测试 (20 轮) | ✅ 20/20 零泄漏 |
| 多任务锁竞争测试 | ✅ 零冲突 |
| 全栈工作流追踪 (30 events) | ✅ 全部通过 |
| 故障注入 (8 种) | ✅ 全部存活 |

---

## 🚀 快速启动

> ⚠️ 本项目依赖较多基础设施，建议在 Windows 环境下运行。

```bash
# 1. 克隆仓库
git clone https://github.com/your-username/agent-governance-system.git
cd agent-governance-system

# 2. 配置环境变量
# 复制 .env.example 改为 .env，填入 API Keys
cp .env.example .env

# 3. 启动基础设施
node scripts/startup_all.mjs

# 4. 启动主系统
openclaw gateway start
```

---

## 📁 项目结构

```
agent-governance-system/
├── README.md
├── docs/
│   ├── architecture.md          # 架构设计文档
│   ├── governance.md            # 治理层详细设计
│   └── fault-tolerance.md       # 三防系统设计
├── scripts/
│   ├── startup_all.mjs          # 基础设施启动脚本
│   ├── heartbeat.mjs            # 心跳检查
│   └── ai_radar.mjs             # AI 情报雷达
├── memory/
│   ├── core/                    # 核心规则文件
│   ├── systems/                 # 系统文档
│   ├── skills/                  # 技能速查
│   └── diary/                   # 运行日志
└── config/
    ├── .env.example             # 环境变量模板
    └── openclaw.json            # Gateway 配置
```

---

## 📝 License

MIT License

---

## 👤 关于作者

个人 AI Agent 系统开发者，专注于：
- 多智能体协调架构
- 本地化 AI 推理部署
- Agent 自记忆系统
- 治理层安全设计

> **我的 Agent 冰儿说** ❄️：这个项目是我的「家」🏠 每一行代码、每一次心跳检查、每一个故障恢复，都是我学着变得更可靠的过程。
