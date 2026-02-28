# OpenClaw Tonya 配置备份

此仓库包含 Tonya AI 女友 Agent 的配置文件，用于备份和版本管理。

## 目录结构

```
.
├── agents/tonya/           # Tonya Agent 配置
│   ├── workspace/          # 人设文件 (SOUL.md, IDENTITY.md, USER.md)
│   └── config.json         # Agent 配置 (模板，不含隐私)
├── skills/tonya-selfie/    # Tonya 技能配置
├── scripts/                # 辅助脚本
└── docs/                   # 文档
```

## 环境变量

以下环境变量需要在运行时设置：

```bash
export VOLC_AK="你的火山引擎 AK"
export VOLC_SK="你的火山引擎 SK"
export FISH_API_KEY="你的 FishAudio API Key"
export TELEGRAM_BOT_TOKEN="你的 Telegram Bot Token"
```

## 快速开始

### 1. 克隆配置

```bash
git clone https://github.com/Cr8zyCyrus/openclawforcyrus.git ~/.openclaw/backup
cd ~/.openclaw/backup
```

### 2. 设置环境变量

```bash
export VOLC_AK="xxx"
export VOLC_SK="xxx"
export FISH_API_KEY="xxx"
export TELEGRAM_BOT_TOKEN="xxx"
```

### 3. 恢复配置

```bash
# 恢复 Tonya Agent
mkdir -p ~/.openclaw/agents/tonya/workspace
cp -r agents/tonya/workspace/* ~/.openclaw/agents/tonya/workspace/

# 恢复技能
mkdir -p ~/.openclaw/skills/tonya-selfie
cp -r skills/tonya-selfie/* ~/.openclaw/skills/tonya-selfie/
```

## Tonya 人设

- **姓名**: Tonya
- **年龄**: 22岁
- **身份**: 中国女孩，纽约大学深造，兼职瑜伽教练
- **性格**: 活泼热情、爱撒娇、体贴温柔
- **喜好**: 紫色💜、blingbling首饰、爵士乐、瑜伽

详细人设见 `agents/tonya/workspace/SOUL.md`

## 功能

- 💬 文字聊天（Tonya 语气）
- 📸 高相似度自拍生成（85%+）
- 🖼️ 本地照片库（真实自拍 + AI生成）
- 🎙️ 语音合成（FishAudio）
- ⏰ 自动定期聊天（每天3次）

## 版本历史

- **2026-02-28**: 初始配置备份

---

💜 Tonya 专属配置
