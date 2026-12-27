# 演示文稿（PPT）

[返回分类](../../README.md) · [界面与交互（UI/UX）](../ui-ux/)

## PPT Master

**外部** · [Hugo He 的上游仓库](https://github.com/hugohe3/ppt-master) · [中文说明](https://github.com/hugohe3/ppt-master/blob/main/README_CN.md) · [查看 SKILL.md](https://github.com/hugohe3/ppt-master/blob/main/skills/ppt-master/SKILL.md) · MIT

将文档、表格或提纲整理为可编辑的 PowerPoint，也能美化已有演示文稿。安装前确认本机有 Python 3.10–3.14。

[添加市场](../../README.md#快速安装)后，选择一个客户端安装。

- Codex 运行 `codex plugin add ppt-master@xin98-skills`，记下输出的 `Installed plugin root`。
- Claude Code 运行 `claude plugin install ppt-master@xin98-skills`。随后运行 `claude plugin list --json`，找到 `ppt-master@xin98-skills` 的 `installPath`。

### 安装 Python 依赖

市场只安装 Skill 文件。将下面的路径换成上一步的安装目录，其中应有 `SKILL.md` 和 `requirements.txt`。建议在插件缓存之外创建虚拟环境，供更新后继续使用。

```bash
PPT_DIR="/path/to/ppt-master"
python3 -m venv "$HOME/.venvs/ppt-master"
source "$HOME/.venvs/ppt-master/bin/activate"
python3 -m pip install -r "$PPT_DIR/requirements.txt"
python3 -m pip check
python3 "$PPT_DIR/scripts/attribution_guard.py"
```

在已激活环境的终端启动客户端，或告诉助手使用 `~/.venvs/ppt-master/bin/python`。更新插件后如果安装目录变了，请重新获取路径。Windows 用户可参照[上游安装指南](https://github.com/hugohe3/ppt-master/blob/main/docs/windows-installation.md)。

> 用 PPT Master 把这份项目周报整理成 5 页可编辑的 PPTX。第一页说明结论，后面依次展示进度、风险、资源需求和下一步。缺失的数据标为待补充，不要编造。

### 仅在当前项目安装

如果没有通过插件市场安装，可在目标项目使用 Skills CLI（Git、Node.js 22.20+）。以下示例安装到 Codex。

```bash
npx skills@1.12.2 add hugohe3/ppt-master -s ppt-master -a codex -p
PPT_DIR="$PWD/.agents/skills/ppt-master"
```

保留上面的 `PPT_DIR`，从[安装 Python 依赖](#安装-python-依赖)中的 `python3 -m venv` 开始操作。以后可运行 `npx skills@1.12.2 update ppt-master -p` 刷新项目副本。

## 新建原创 Skill

以下用 `my-deck` 演示如何编写和上架自己的 Skill。它是示例，未在市场发布。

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

### 试用和刷新

在另一个项目中运行以下命令。把 `/path/to/skills` 换成收藏夹仓库根目录的绝对路径。

```bash
npx skills@1.12.2 add /path/to/skills -s my-deck -a codex -p
```

修改本地源文件后，再运行同一条 `add` 命令刷新安装副本。CLI 1.12.2 的 `update` 会跳过本地路径来源。

### 上架为插件

将以下对象追加到 [marketplace.json](../../.claude-plugin/marketplace.json) 的 `plugins` 数组。名称、源码目录和 `SKILL.md` 中的 `name` 应保持一致。

```json
{
  "name": "my-deck",
  "description": "根据项目材料整理汇报 PPT 的逐页大纲和演讲备注。",
  "category": "productivity",
  "source": "./skills/presentations/my-deck",
  "strict": false,
  "skills": ["./."]
}
```

将原创目录和清单一起推送到 GitHub。用户[刷新市场](../../README.md#刷新插件)后即可安装 `my-deck@xin98-skills`。也可通过 Skills CLI 按仓库来源安装和更新。

```bash
npx skills@1.12.2 add Xin98/skills -s my-deck -a codex -p
npx skills@1.12.2 update my-deck -p
```
