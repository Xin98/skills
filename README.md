# Xin98 的 Skills 插件市场

在 Codex 或 Claude Code 中添加一次 `xin98-skills`，就能按需安装下列插件。每个插件只加载一个 Skill。外部条目直接从上游获取，原创 Skill 在本仓库维护。

| 分类 | 插件 | 适合的任务 | 运行要求 |
| --- | --- | --- | --- |
| 演示文稿（PPT） | [PPT Master](skills/presentations/#ppt-master) | 把材料做成可编辑的 PowerPoint，优化已有幻灯片 | [Python 3.10–3.14 和依赖](skills/presentations/#安装-python-依赖) |
| 界面与交互（UI/UX） | [UI UX Pro Max](skills/ui-ux/#ui-ux-pro-max) | 选择配色、字体和图表，评审网页和应用 | Python 3 |

## 快速安装

选择你使用的客户端。先添加市场，再执行需要的插件安装命令。安装 **PPT Master** 后还需[安装 Python 依赖](skills/presentations/#安装-python-依赖)。

### Codex

```bash
codex plugin marketplace add https://github.com/Xin98/skills.git
codex plugin list --marketplace xin98-skills

codex plugin add ppt-master@xin98-skills
codex plugin add ui-ux-pro-max@xin98-skills
```

### Claude Code

```bash
claude plugin marketplace add https://github.com/Xin98/skills.git
claude plugin list --available --json

claude plugin install ppt-master@xin98-skills
claude plugin install ui-ux-pro-max@xin98-skills
```

安装后开启新会话，试试「用 PPT Master 把这份周报整理成 5 页可编辑的 PPT」或「用 UI UX Pro Max 评审这个注册页的移动端体验」。

只想在当前项目使用时，也可按 [PPT](skills/presentations/#仅在当前项目安装) 或 [UI/UX](skills/ui-ux/#仅在当前项目安装) 分类页的说明使用 Skills CLI。同一 Skill 选一种安装方式即可，避免重复加载。

## 刷新插件

市场清单决定能找到哪些插件。外部插件跟随上游默认分支，安装或刷新时获取新内容。只需刷新你已安装的插件，下例以 PPT Master 为例，更新另一个时将 `ppt-master` 换成 `ui-ux-pro-max`。

| 客户端 | 刷新市场清单 | 刷新插件内容 |
| --- | --- | --- |
| Codex | `codex plugin marketplace upgrade xin98-skills` | `codex plugin add ppt-master@xin98-skills` |
| Claude Code | `claude plugin marketplace update xin98-skills` | `claude plugin update ppt-master@xin98-skills` |

更新前请检查上游变化。更新后重新打开会话。PPT Master 的依赖如有变动，请在原 Python 环境里重新安装新版依赖。

如果用的是项目级 Skills CLI，运行 `npx skills@1.12.2 check -p` 检查更新，`npx skills@1.12.2 update -p` 批量更新项目中的远程 Skill。这里的版本号只固定 CLI。项目的 `skills-lock.json` 记录安装的提交，`skills install` 按锁文件恢复。

## 添加收藏与原创作品

两个客户端共用 [marketplace.json](.claude-plugin/marketplace.json)。收录前检查来源、许可和脚本，选择对应的分类页，并在上表补一行。

- **外部 Skill** · 参照现有条目，在 `plugins` 数组中添加 `git-subdir` 来源。`url` 指向 Git 仓库，`path` 指向包含 `SKILL.md` 的子目录。无需复制上游源码或手动追踪版本。
- **原创 Skill** · 按 `skills/<分类>/<名称>/SKILL.md` 存放源码，在清单里用相对路径注册。见 [原创 PPT Skill 示例](skills/presentations/#新建原创-skill)。
- **新分类** · 创建 `skills/<分类>/README.md`，写明用途、来源和使用方法。插件名称在整个市场内保持唯一。

这里的 `"strict": false` 允许用市场条目描述没有独立插件清单的 Skill。`"skills": ["./."]` 指向所选目录本身。Codex 会忽略仅写成 `"./"` 的路径。

提交前可在仓库根目录运行 `claude plugin validate .claude-plugin/marketplace.json --strict` 检查清单。还需实际安装并确认客户端加载了目标 Skill，尤其是上游目录变动后。
