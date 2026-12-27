# 演示文稿（PPT）

[返回分类](../../README.md) · [界面与交互（UI/UX）](../ui-ux/)

用于汇报结构、逐页文案、幻灯片排版和演讲备注。暂未收录成品，下面以原创的 `my-deck` 为例。

## 新建原创 Skill

在收藏夹根目录执行以下命令，将 `my-deck` 换成自己的名称。

```bash
cd skills/presentations
npx skills@1.12.2 init my-deck
```

编辑生成的 `my-deck/SKILL.md`。目录名和 `name` 保持一致，`description` 写清使用场景和预期产出。

```markdown
---
name: my-deck
description: 当用户提供项目材料并需要制作汇报 PPT 时，整理为逐页大纲、图表建议和演讲备注。
---

# 项目汇报

1. 确认听众、汇报时长，以及希望听众做出的决定。
2. 先写结论，再为每个结论选择材料中的证据。缺失的数据标为待补充。
3. 按页输出标题、一句核心观点、支撑材料、建议图表和演讲备注。
4. 检查每一页是否支持最终决策，合并重复内容。
```

## 试用和刷新

在另一个项目中运行以下命令。把 `/path/to/skills` 换成收藏夹仓库根目录的绝对路径。

```bash
npx skills@1.12.2 add /path/to/skills -s my-deck -a codex -p
```

修改本地源文件后，再运行同一条 `add` 命令刷新安装副本。CLI 1.12.2 的 `update` 会跳过本地路径来源。

将原创目录推送到 GitHub 后，即可按仓库来源安装和更新。

```bash
npx skills@1.12.2 add Xin98/skills -s my-deck -a codex -p
npx skills@1.12.2 update my-deck -p
```
