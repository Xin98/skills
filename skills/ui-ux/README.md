# 界面与交互（UI/UX）

[返回插件市场](../../README.md) · [演示文稿（PPT）](../presentations/)

## UI UX Pro Max

**外部** · [Next Level Builder](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · [查看 SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.claude/skills/ui-ux-pro-max/SKILL.md) · MIT

用于网页和应用界面设计。可以从产品类型出发选择配色、字体和组件样式，也可以检查现有页面的可访问性和交互细节。内置资料搜索需要 Python 3。

[添加市场](../../README.md#快速安装)后，在 Codex 执行 `codex plugin add ui-ux-pro-max@xin98-skills`，或在 Claude Code 执行 `claude plugin install ui-ux-pro-max@xin98-skills`。此插件只加载上游的 `ui-ux-pro-max`，同仓库的其他 Skill 不会一起启用。

> 用 UI UX Pro Max 评审这个数据看板。重点检查移动端的指标层级、图表可读性和键盘操作，按对用户的影响给出修改建议。

## 仅在当前项目安装

如果没有通过插件市场安装，可在目标项目用 Skills CLI 安装到 Codex。需要 Git 和 Node.js 22.20+。

```bash
npx skills@1.12.2 add nextlevelbuilder/ui-ux-pro-max-skill -s ui-ux-pro-max -a codex -p
python3 .agents/skills/ui-ux-pro-max/scripts/search.py "analytics dashboard" --domain chart -n 1
```

检查版本并更新当前项目的副本。

```bash
npx skills@1.12.2 check ui-ux-pro-max -p
npx skills@1.12.2 update ui-ux-pro-max -p
```
