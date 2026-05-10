# 贡献指南

感谢你为 NovelFork 模板市场贡献内容！

## 快速开始

1. Fork 本仓库
2. 创建模板文件：`templates/你的模板id.json`
3. 更新 `index.json`：在 `templates` 数组末尾添加你的模板对象
4. 提交 PR

## 模板 ID 命名规则

- 全小写英文 + 短横线
- 格式：`流派-特色`，如 `xianxia-classical`、`dushi-rebirth`
- 不超过 30 字符

## 检查清单

提交前请确认：

- [ ] `id` 在 index.json 中唯一
- [ ] `name` 是中文显示名
- [ ] `genre` 使用 README 中列出的流派 ID
- [ ] `description` 一句话说清楚模板特色
- [ ] `author` 填写你的 GitHub ID 或笔名
- [ ] `bundle.promptInjection` 不为空，且有实际指导意义
- [ ] JSON 格式正确

## 审核标准

| 通过 | 不通过 |
|------|--------|
| 有明确的流派定位 | 万金油（什么都适用 = 什么都不适用） |
| promptInjection 有具体写作指令 | 只有一句"写得好一点" |
| 标签和流派匹配 | 标签和内容不相关 |
| 无敏感内容 | 含政治/色情/暴力煽动 |
| 与已有模板有差异化 | 和已有模板 90% 相同 |
