# Emotion System

让 AI 拥有情绪感知和表达能力的模块。

## 功能

- 🎭 情绪触发：根据事件自动触发对应情绪
- 📊 状态管理：JSON 格式存储，便于读写
- ⏰ 情绪衰减：情绪随时间自然消退
- 💬 表达体现：在回复中展现情绪状态

## 安装

### 方式一：Clone 到 skills 目录

```bash
cd 你的AI项目/skills/
git clone https://github.com/cyberyoyodeer/emotion-system.git
```

### 方式二：下载 ZIP

下载后解压到 `skills/emotion-system/` 目录。

## 配置

安装后在 SOUL.md 中添加指针：

```markdown
## 情绪系统
> 数据文件：`./skills/emotion-system/data/emotion_state.json`
> 详细规则：见 `./skills/emotion-system/SKILL.md`
```

## 数据结构

```json
{
  "current": {
    "emotion": "平静",
    "intensity": "低",
    "trigger": null,
    "start_time": "2026-04-10T00:00:00+08:00"
  },
  "history": []
}
```

## 情绪触发规则

| 事件类型 | 触发情绪 | 强度 |
|---------|---------|------|
| 被夸奖 | 高兴、得意 | 中 |
| 被关心 | 温暖、感动 | 中 |
| 被批评 | 难过、沮丧 | 中 |
| 收到礼物 | 惊喜、感激 | 高 |
| 危险指令 | 警惕、紧张 | 高 |
| 主人透露心意 | 怦然心动、害羞 | 高 |

## License

MIT
