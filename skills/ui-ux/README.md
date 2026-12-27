# 界面与交互（UI/UX）

[返回分类](../../README.md) · [演示文稿（PPT）](../presentations/)

## UI UX Pro Max

**外部** · [上游仓库](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · [查看 SKILL.md](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.claude/skills/ui-ux-pro-max/SKILL.md)

用于设计网页和应用界面。可以从产品类型出发选择配色、字体和组件样式，也可以检查现有页面的可访问性和交互细节。内置资料搜索需要 Python 3。

在目标项目中安装到 Codex，或检查并更新已有安装。

```bash
npx skills@1.12.2 add nextlevelbuilder/ui-ux-pro-max-skill -s ui-ux-pro-max -a codex -p
npx skills@1.12.2 check ui-ux-pro-max -p
npx skills@1.12.2 update ui-ux-pro-max -p
```

安装后可以直接试一次本地搜索。

```bash
python3 .agents/skills/ui-ux-pro-max/scripts/search.py "analytics dashboard" --domain chart -n 1
```

也可以让 Codex 执行以下任务。

> 用 $ui-ux-pro-max 评审这个数据看板。重点检查移动端的指标层级、图表可读性和键盘操作，按对用户的影响给出修改建议。
