# AI 真人剧本资产统计

一个独立发布的 Codex / Hermes Skill：阅读完整 AI 真人影视剧本，整理人物、场景和戏用道具资产，并按首次出现去重，输出带图片占位格的 Excel。

## 安装

```bash
hermes skills install lynnhly1115-oss/ai-live-action-asset-breakdown --yes
```

安装后可对智能体说：

```text
使用 $ai-live-action-asset-breakdown 读取这份完整剧本，生成资产统计表。
```

## 仓库内容

- `SKILL.md`：工作规则、表格结构和交付核查要求
- `references/`：资产数据结构
- `scripts/`：剧本提取、依赖准备和 Excel 生成工具
- `tests/`：自动化测试

工作流和输入格式详见 [SKILL.md](SKILL.md)。
