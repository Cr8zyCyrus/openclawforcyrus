# OpenClaw 飞书配置备份

**备份日期**: 2026-03-02
**用途**: 飞书 Bot 配置完整备份，支持一键回滚

## 📋 配置概览

### 飞书账号列表

| 账号ID | Agent | App ID | 状态 |
|--------|-------|--------|------|
| default | 冈格博士(main) | cli_a9038f586cb89bb3 | ✅ |
| writer | 凉宫春日 | cli_a92b3baff7b8dbd1 | ✅ |
| xiaoxiao | 潇潇 | cli_a92b1cd248785bef | ✅ |
| misaka | 御坂美琴 | cli_a9287a32eef5dbc9 | ✅ |
| tonya-feishu | Tonya | cli_a92f9f59b6e21bd2 | ✅ |

### Agent 模型配置

| Agent | 模型 |
|-------|------|
| main | kimi-coding/k2p5 |
| writer | kimi-coding/k2p5 |
| xiaoxiao | kimi-coding/k2p5 |
| misaka | **minimax/default** |
| tonya | **minimax/default** |

### 飞书 Bindings

- xiaoxiao → feishu:xiaoxiao
- misaka → feishu:misaka
- tonya → feishu:tonya-feishu

## 🔒 安全配置

- `dmPolicy`: pairing (私聊需配对)
- `groupPolicy`: open (群聊开放)
- `blockStreaming`: true

## 📁 文件说明

- `feishu-config.json` - 完整飞书配置（含敏感信息，私有仓库）
- `feishu-config-template.json` - 配置模板（AppSecret 已移除，可公开）
- `agents/` - Agent 人设文件备份

## 🔄 回滚方法

```bash
# 1. 克隆仓库
git clone https://github.com/Cr8zyCyrus/openclawforcyrus.git
cd openclawforcyrus

# 2. 恢复配置
cp feishu-config.json ~/.openclaw/openclaw.json

# 3. 重启 Gateway
openclaw gateway restart
```

## 📝 更新记录

- 2026-03-02: 添加 Tonya 飞书 Bot (tonya-feishu)
- 2026-03-02: misaka/tonya 切换到 MiniMax 模型
- 2026-03-02: 验证飞书文件发送功能（Word/Excel/图片/视频/音频）

## ⚠️ 注意事项

- 此备份包含敏感的 AppSecret，请保持仓库私有
- 不要将 AppSecret 提交到公开仓库
- 定期更新备份以保留最新配置
