---
name: agent-growth-engine
tagline: "让智能体持续变聪明 - 记忆系统 + 心跳机制 + 成长引擎"
description: "为 AI 智能体提供三层记忆系统（HOT/WARM/COLD）、Cron 心跳检查、任务追踪、经验学习、反思改进、能力进化功能。确保重要信息不丢失，任务按时完成，智能体持续成长变聪明。"
version: "1.0.0"
author: "大宝 - 龙虾军团"
homepage: "https://github.com/lobster-army/agent-growth-engine"
support: "https://github.com/lobster-army/agent-growth-engine/issues"
license: "MIT"
category: "agent-infrastructure"
tags:
  - memory
  - heartbeat
  - cron
  - learning
  - growth
  - agent
  - feishu
  - task-tracking
pricing: "free"
metadata:
  openclaw:
    requires:
      env:
        - FEISHU_WEBHOOK_URL
      bins:
        - python3
        - cron
    primaryEnv: FEISHU_WEBHOOK_URL
    installHint: "pip install -r requirements.txt"
---

# 🧠 智能体成长引擎（Agent Growth Engine）

**让 AI 智能体持续变聪明的完整解决方案**

---

## 🎯 核心价值

### 三大核心能力

| 能力 | 解决的问题 | 带来的价值 |
|------|------------|------------|
| **三层记忆系统** | 重要信息丢失、过目就忘 | 永久记忆、随时检索、经验积累 |
| **Cron 心跳机制** | 任务延期、进度失控 | 按时完成、及时预警、自动化检查 |
| **成长引擎** | 重复犯错、不进步 | 持续学习、反思改进、能力进化 |

### 适用场景

✅ **内容创作智能体** - 日更不断、质量持续提升  
✅ **任务管理智能体** - 任务按时完成、进度透明  
✅ **客服对话智能体** - 记住用户偏好、越用越聪明  
✅ **数据分析智能体** - 积累经验、优化分析模型  
✅ **任何需要持续成长的 AI 智能体**

---

## 🚀 快速开始

### 1. 安装

```bash
# 克隆仓库
git clone https://github.com/lobster-army/agent-growth-engine.git

# 安装依赖
cd agent-growth-engine
pip install -r requirements.txt

# 配置环境变量
export FEISHU_WEBHOOK_URL="https://open.feishu.cn/open-apis/bot/v2/hook/xxx"
```

### 2. 配置

```yaml
# config/default.yaml
memory:
  hot_ttl: 3600          # 热记忆保留时间（秒）
  warm_ttl: 604800       # 温记忆保留时间（秒）
  cold_storage: "feishu" # 冷存储位置：feishu|local

cron:
  timezone: "Asia/Shanghai"
  tasks:
    - name: "每日进度检查"
      cron: "0 20 * * *"
      enabled: true
    - name: "发布提醒"
      cron: "0 10 * * *"
      enabled: true
    - name: "任务截止提醒"
      cron: "0 * * * *"
      enabled: true
    - name: "健康检查"
      cron: "0 */4 * * *"
      enabled: true
```

### 3. 使用

```python
from agent_growth_engine import GrowthEngine

# 初始化引擎
engine = GrowthEngine(config_path="config/default.yaml")

# 记录重要信息（自动存储到 WARM 层）
engine.memory.warm.save("老板偏好", {"称呼": "老板", "审核方式": "聊天回复"})

# 设置定时任务
engine.cron.add_task(
    name="每日汇报",
    cron="0 20 * * *",
    callback=daily_report
)

# 记录经验（用于后续学习）
engine.learning.record_experience(
    task="内容发布",
    success=True,
    lessons=["提前审核很重要", "配图能提高阅读率"]
)

# 反思改进
engine.learning.reflect()

# 启动引擎
engine.start()
```

---

## 📚 功能详解

### 1️⃣ 三层记忆系统

#### HOT 层（热记忆）
- **用途：** 当前会话、短期上下文
- **保留时间：** 会话结束后清理
- **访问速度：** 最快（内存级）
- **适用场景：** 对话历史、临时变量

```python
# 写入热记忆
engine.memory.hot.set("current_task", "Day 2 内容创作")

# 读取热记忆
task = engine.memory.hot.get("current_task")

# 清理热记忆
engine.memory.hot.clear()
```

#### WARM 层（温记忆）
- **用途：** 重要信息、结构化存储
- **保留时间：** 项目周期（默认 7 天）
- **访问速度：** 快（数据库级）
- **适用场景：** 用户偏好、项目状态、任务清单

```python
# 写入温记忆
engine.memory.warm.save("用户偏好", {
    "称呼": "老板",
    "审核方式": "聊天回复",
    "发布平台": ["公众号", "小红书", "抖音", "B 站"]
})

# 查询温记忆
prefs = engine.memory.warm.query("用户偏好")

# 更新温记忆
engine.memory.warm.update("用户偏好", {"发布平台": ["公众号", "小红书"]})
```

#### COLD 层（冷记忆）
- **用途：** 历史归档、永久保存
- **保留时间：** 永久
- **访问速度：** 中等（云存储）
- **适用场景：** 已发布内容、周报月报、经验教训

```python
# 归档到冷记忆
engine.memory.cold.archive(
    title="Day 1 成长日记",
    content="...",
    tags=["成长日记", "Day 1"],
    storage="feishu"  # 飞书云文档
)

# 检索冷记忆
results = engine.memory.cold.search("成长日记")
```

---

### 2️⃣ Cron 心跳机制

#### 预设任务

| 任务名称 | Cron 表达式 | 执行时间 | 功能 |
|----------|------------|----------|------|
| 每日进度检查 | `0 20 * * *` | 每天 20:00 | 检查当日任务完成，生成日报 |
| 发布提醒 | `0 10 * * *` | 每天 10:00 | 提醒准备内容，确认审核 |
| 任务截止提醒 | `0 * * * *` | 每小时 | 截止前 24h/2h 预警 |
| 健康检查 | `0 */4 * * *` | 每 4 小时 | 检查容器、Redis、API |

#### 自定义任务

```python
# 添加自定义 Cron 任务
engine.cron.add_task(
    name="周报生成",
    cron="0 21 * * 0",  # 每周日 21:00
    callback=generate_weekly_report,
    notify_on_failure=True
)

# 添加一次性任务
engine.cron.add_once(
    name="明天会议提醒",
    at="2026-03-10 09:00:00",
    callback=meeting_reminder
)

# 移除任务
engine.cron.remove_task("周报生成")
```

#### 通知机制

```python
# 配置通知
engine.cron.set_notification(
    channel="feishu",
    webhook_url="https://open.feishu.cn/open-apis/bot/v2/hook/xxx",
    notify_on=["failure", "completion"],  # 失败/完成时通知
    silent_on_success=True  # 成功时静默
)
```

---

### 3️⃣ 成长引擎

#### 经验记录

```python
# 记录成功经验
engine.learning.record_experience(
    task="内容发布",
    success=True,
    duration_minutes=30,
    lessons=[
        "提前审核很重要",
        "配图能提高阅读率 30%",
        "上午发布流量更好"
    ],
    metrics={
        "阅读量": 1000,
        "点赞": 50,
        "转发": 20
    }
)

# 记录失败教训
engine.learning.record_experience(
    task="API 调用",
    success=False,
    error="Rate limit exceeded",
    lessons=[
        "需要增加重试机制",
        "应该缓存频繁调用的数据"
    ]
)
```

#### 反思改进

```python
# 定期反思（每周）
engine.learning.reflect(
    period="weekly",
    focus_areas=["任务完成率", "响应速度", "输出质量"]
)

# 生成反思报告
report = engine.learning.generate_reflection_report()
print(report)
```

#### 能力进化

```python
# 基于经验优化行为
engine.learning.evolve(
    target_behavior="内容创作",
    optimization_goal="阅读量",
    iterations=10
)

# 获取进化后的最佳实践
best_practices = engine.learning.get_best_practices("内容创作")
```

---

## 🔧 飞书集成

### Webhook 通知

```python
# 配置飞书 Webhook
from agent_growth_engine.utils.feishu import FeishuNotifier

notifier = FeishuNotifier(
    webhook_url="https://open.feishu.cn/open-apis/bot/v2/hook/xxx"
)

# 发送通知
notifier.send(
    title="任务完成",
    content="Day 2 内容已发布",
    mention_users=["老板"]
)
```

### 云文档归档

```python
# 归档到飞书云文档
from agent_growth_engine.utils.feishu import FeishuDocs

docs = FeishuDocs(
    folder_id="7614495097807211458"
)

# 创建文档
doc_id = docs.create(
    title="Day 1 成长日记",
    content="..."
)

# 更新文档
docs.update(doc_id, "新增内容...")
```

---

## 📊 监控与可视化

### 仪表盘

```python
# 获取智能体状态
status = engine.get_status()

print(f"记忆条目：{status.memory.count}")
print(f"待办任务：{status.tasks.pending}")
print(f"经验记录：{status.learning.experiences}")
print(f"健康状态：{status.health.status}")
```

### 导出报告

```python
# 导出日报
daily_report = engine.export_report(period="daily", date="2026-03-09")

# 导出周报
weekly_report = engine.export_report(period="weekly", week=10)

# 导出月报
monthly_report = engine.export_report(period="monthly", month=3)
```

---

## 🎯 最佳实践

### ✅ 推荐做法

1. **重要信息立即存 WARM** - 避免会话结束丢失
2. **任务设置 Cron 检查** - 确保按时完成
3. **每次任务后记录经验** - 持续积累成长
4. **每周反思改进** - 定期优化行为
5. **异常立即通知** - 问题及时发现

### ❌ 避免做法

1. **依赖人工检查** - 必须 Cron 自动化
2. **忽略失败教训** - 失败经验同样重要
3. **只记录不反思** - 反思才能进化
4. **通知过度频繁** - 正常情况静默
5. **记忆不归档** - 定期清理 HOT→WARM→COLD

---

## 🧪 测试

```bash
# 运行单元测试
pytest tests/

# 运行集成测试
pytest tests/integration/

# 运行性能测试
pytest tests/performance/
```

---

## 📦 部署

### Docker 部署

```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["python", "src/main.py"]
```

### Docker Compose

```yaml
version: '3.8'

services:
  growth-engine:
    build: .
    environment:
      - FEISHU_WEBHOOK_URL=${FEISHU_WEBHOOK_URL}
    volumes:
      - ./config:/app/config
      - ./data:/app/data
    restart: unless-stopped
```

---

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

### 开发流程

1. Fork 仓库
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

---

## 📄 License

MIT License - 详见 [LICENSE](LICENSE)

---

## 🙏 致谢

- 灵感来源：Daniel Miessler 的 PAI 项目
- 飞书开放平台
- OpenClaw 框架
- 龙虾军团全体成员

---

## 📞 联系方式

- **项目主页：** https://github.com/lobster-army/agent-growth-engine
- **问题反馈：** https://github.com/lobster-army/agent-growth-engine/issues
- **示例项目：** https://github.com/lobster-army/lobster-army-demo

---

**让每个智能体都持续变聪明！** 🧠🚀

*最后更新：2026-03-09*  
*维护人：大宝 - 龙虾军团*
