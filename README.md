# NovelFork 写作模板市场

> 社区共享的流派预设、文风配置和创作基底包

任何人都可以提交模板，经审核后合入主分支，所有 NovelFork 用户即可在「模板市场 → 远程」标签页一键下载使用。

---

## 什么是模板

一个模板是一组写作配置的打包，包含：

| 字段 | 说明 | 必填 |
|------|------|------|
| `id` | 唯一标识（英文短横线命名） | 是 |
| `name` | 显示名称（中文） | 是 |
| `genre` | 适用流派（如 xuanhuan/xianxia/dushi/scifi） | 是 |
| `description` | 一句话描述 | 是 |
| `author` | 作者名/GitHub ID | 是 |
| `bundle` | 模板内容（见下方结构） | 是 |
| `tags` | 标签数组 | 否 |
| `version` | 版本号 | 否 |

### bundle 结构

```json
{
  "promptInjection": "注入 AI 写作 prompt 的指令文本",
  "toneId": "文风 ID",
  "settingBaseId": "时代基底 ID",
  "logicRiskIds": ["逻辑风险检查项 ID 列表"],
  "compatibleGenres": ["适用流派列表"],
  "difficulty": "easy / medium / hard",
  "prerequisites": ["使用前提条件"],
  "suitableFor": ["适合的故事类型"],
  "notSuitableFor": ["不适合的故事类型"]
}
```

---

## 如何贡献模板

### 方式一：提交 PR（推荐）

1. Fork 本仓库
2. 在 `templates/` 目录下创建你的模板 JSON 文件
3. 在 `index.json` 的 `templates` 数组中添加你的模板
4. 提交 PR

### 方式二：提 Issue

不熟悉 Git 可以直接开 Issue，按模板格式贴上配置，维护者会帮你合入。

---

## 审核机制

提交的模板需要满足：

1. **格式正确** — 符合 JSON 结构，`id` 唯一
2. **内容有意义** — `promptInjection` 有具体写作指令
3. **不含敏感内容** — 不含政治敏感、色情、暴力煽动
4. **不重复** — 不与已有模板高度雷同

审核由仓库维护者人工完成，通常 1-3 天内处理。

---

## License

MIT
