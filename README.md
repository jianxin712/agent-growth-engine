# 🧠 Agent Growth Engine

**让 AI 智能体持续变聪明的完整解决方案**

三层记忆系统 + Cron 心跳机制 + 成长引擎

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/lobster-army/agent-growth-engine)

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
cd agent-growth-engine

# 安装依赖
pip install -r requirements.txt
```

### 2. 配置

```bash
# 配置环境变量
export FEISHU_WEBHOOK_URL="https://open.feishu.cn/open-apis/bot/v2/hook/xxx"
```

编辑 `config/default.yaml` 配置你的参数。

### 3. 使用

```python
from agent_growth_engine import GrowthEngine, MemorySystem, HeartbeatScheduler

# 初始化记忆系统
memory = MemorySystem({
    "hot_ttl": 3600,
    "warm_storage": "memory/warm/core.json",
    "warm_ttl": 604800,
    "cold_storage": "memory/cold"
})

# 初始化心跳调度器
scheduler = HeartbeatScheduler({
    "timezone": "Asia/Shanghai",
    "check_interval": 60
})

# 添加定时任务
def daily_check():
    print("Running daily progress check...")

scheduler.add_task(
    name="每日进度检查",
    cron="0 20 * * *",
    callback=daily_check
)

# 启动调度器
scheduler.start()

# 初始化成长引擎
engine = GrowthEngine()

# 记录经验
engine.record_experience(
    task="内容发布",
    success=True,
    lessons=["提前审核很重要", "配图能提高阅读率"]
)

# 进行反思
report = engine.reflect(period="weekly")
print(report)
```

---

## 📚 功能详解

### 1️⃣ 三层记忆系统

#### HOT 层（热记忆）
- **用途：** 当前会话、短期上下文
- **保留时间：** 会话结束后清理
- **访问速度：** 最快（内存级）

```python
# 写入热记忆
memory.hot.set("current_task", "Day 2 内容创作")

# 读取热记忆
task = memory.hot.get("current_task")
```

#### WARM 层（温记忆）
- **用途：** 重要信息、结构化存储
- **保留时间：** 项目周期（默认 7 天）
- **访问速度：** 快（数据库级）

```python
# 写入温记忆
memory.warm.save("用户偏好", {
    "称呼": "老板",
    "审核方式": "聊天回复"
}, tags=["重要", "偏好"])

# 查询温记忆
prefs = memory.warm.query("用户偏好")
```

#### COLD 层（冷记忆）
- **用途：** 历史归档、永久保存
- **保留时间：** 永久
- **访问速度：** 中等（云存储）

```python
# 归档到冷记忆
archive_id = memory.cold.archive(
    title="Day 1 成长日记",
    content="今天是第一天...",
    tags=["成长日记", "Day 1"]
)
```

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
scheduler.add_task(
    name="周报生成",
    cron="0 21 * * 0",  # 每周日 21:00
    callback=generate_weekly_report
)
```

### 3️⃣ 成长引擎

#### 经验记录

```python
# 记录成功经验
engine.record_experience(
    task="内容发布",
    success=True,
    duration_minutes=30,
    lessons=["提前审核很重要", "配图能提高阅读率 30%"]
)

# 记录失败教训
engine.record_experience(
    task="API 调用",
    success=False,
    error="Rate limit exceeded",
    lessons=["需要增加重试机制"]
)
```

#### 反思改进

```python
# 每周反思
report = engine.reflect(period="weekly")
print(f"成功模式：{report['success_patterns']}")
print(f"失败模式：{report['failure_patterns']}")
print(f"改进建议：{report['improvements']}")
```

#### 能力进化

```python
# 进化指定领域的能力
result = engine.evolve(area="内容发布", iterations=10)

# 获取最佳实践
best_practices = engine.get_best_practices("内容发布")
```

---

## 🔧 飞书集成

### Webhook 通知

```python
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
from agent_growth_engine.utils.feishu import FeishuDocs

docs = FeishuDocs(folder_id="7614495097807211458")

# 创建文档
doc_id = docs.create(
    title="Day 1 成长日记",
    content="..."
)
```

---

## 📊 监控与可视化

### 获取状态

```python
# 记忆系统状态
memory_status = memory.get_status()
print(f"热记忆条目：{memory_status['hot_count']}")
print(f"温记忆分类：{memory_status['warm_categories']}")
print(f"冷记忆归档：{memory_status['cold_archives']}")

# 调度器状态
scheduler_status = scheduler.get_status()
print(f"任务数量：{scheduler_status['task_count']}")

# 成长引擎状态
growth_status = engine.get_status()
print(f"经验记录：{growth_status['total_experiences']}")
print(f"成功率：{growth_status['success_rate']:.2%}")
```

### 导出报告

```python
# 日报
daily_report = engine.export_report(period="daily", date="2026-03-09")

# 周报
weekly_report = engine.export_report(period="weekly", week=10)

# 月报
monthly_report = engine.export_report(period="monthly", month=3)
```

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
*版本：1.0.0*
