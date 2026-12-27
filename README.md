# Xin98 的 Skills 收藏夹

按要完成的任务找 Skill。**外部**条目保留上游地址和安装命令，**原创**条目直接在对应分类下维护源码。

| 分类 | 什么时候用 | 条目与示例 |
| --- | --- | --- |
| [界面与交互（UI/UX）](skills/ui-ux/) | 设计网页、应用界面和组件，检查交互与可访问性 | [UI UX Pro Max](skills/ui-ux/#ui-ux-pro-max) · 外部 |
| [演示文稿（PPT）](skills/presentations/) | 梳理汇报逻辑、编写逐页内容、制作幻灯片 | [添加第一份原创 Skill](skills/presentations/#新建原创-skill) |

## 安装和更新

以下命令使用 [Skills CLI](https://github.com/vercel-labs/skills)，需要 Git 和 Node.js 22.20+。在**要使用 Skill 的项目目录**中执行。示例使用 Codex，`-p` 表示仅安装到当前项目。

```bash
# 首次安装，直接从上游选择这一个 Skill
npx skills@1.12.2 add nextlevelbuilder/ui-ux-pro-max-skill -s ui-ux-pro-max -a codex -p

# 检查当前项目已安装的 Skill
npx skills@1.12.2 check -p

# 只刷新这一项
npx skills@1.12.2 update ui-ux-pro-max -p
```

要批量刷新，运行 `npx skills@1.12.2 update -p`。范围包括当前项目中通过 CLI 安装的其他远程 Skill。更新前请确认来源可信，保留需要的本地修改。

命令中的 `1.12.2` 是 CLI 版本。外部 Skill 首次安装时读取上游默认分支，之后在执行 `update` 时刷新。目标项目的 `skills-lock.json` 记录实际安装的提交。用 `skills install` 从锁文件恢复会沿用原版本。仅克隆本收藏夹不会下载外部 Skill。

## 收录约定

1. 按主要产出选分类。例如，做一份产品发布会幻灯片归入 PPT，设计产品的注册页归入 UI/UX。新增分类时创建 `skills/<分类>/README.md`，再补上方导航。
2. **外部**条目参照 [UI UX Pro Max](skills/ui-ux/)，在分类页写明用途、上游链接、Skill 名称、运行要求和安装命令。一个仓库有多个 Skill 时用 `-s` 指定目标。
3. **原创**条目按 `skills/<分类>/<名称>/SKILL.md` 存放，可附带 `scripts/`、`references/` 和 `assets/`。名称在整个收藏夹内保持唯一。参见 [PPT 创作示例](skills/presentations/)。

在收藏夹根目录运行 `npx skills@1.12.2 add . --list` 可查看已写好的原创 Skill。只有分类说明时，列表为空是正常的。
