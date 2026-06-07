# Matt Pocock Skills 规则

## 一、技能组织规范

### 技能分类
技能按照以下类别组织在 `skills/` 目录下：

- **engineering/**（工程类）— 日常代码工作
- **productivity/**（生产力类）— 日常非代码工作流工具
- **misc/**（杂项）— 保留但很少使用
- **personal/**（个人）— 与个人设置绑定，不对外推广
- **in-progress/**（进行中）— 尚未准备好发布的草稿
- **deprecated/**（已废弃）— 不再使用

### 注册要求
- `engineering/`、`productivity/`、`misc/` 中的每个技能必须在顶层 `README.md` 中有引用，并且在 `.claude-plugin/plugin.json` 中有条目
- `personal/`、`in-progress/`、`deprecated/` 中的技能不得出现在上述两个文件中

### README 规范
- 顶层 `README.md` 中的每个技能条目必须将技能名称链接到其 `SKILL.md`
- 每个分类文件夹都有一个 `README.md`，列出该分类中的所有技能及其一行描述，技能名称链接到其 `SKILL.md`

---

## 二、领域语言定义

### Issue tracker（问题追踪器）
托管仓库 Issues 的工具 — GitHub Issues、Linear、本地 `.scratch/` Markdown 约定或类似工具。`to-issues`、`to-prd`、`triage` 和 `qa` 等技能会从中读取和写入数据。

_避免使用_：backlog manager、backlog backend、issue host

### Issue（问题）
**Issue tracker** 中的单个追踪工作单元 — 一个 bug、任务、PRD 或由 `to-issues` 生成的切片。

_避免使用_：ticket（仅在引用外部系统时使用）

### Triage role（分类角色）
在分类过程中应用于 **Issue** 的规范状态机标签（例如 `needs-triage`、`ready-for-afk`）。每个角色通过 `docs/agents/triage-labels.md` 映射到 **Issue tracker** 中的实际标签字符串。

---

## 三、关系定义

- 一个 **Issue tracker** 包含多个 **Issues**
- 一个 **Issue** 每次携带一个 **Triage role**

---

## 四、已解决的歧义

- "backlog" 以前既指托管 issues 的*工具*，也指其中的*工作主体* — 现已解决：工具称为 **Issue tracker**；"backlog" 不再作为领域术语使用
- "backlog backend" / "backlog manager" — 现已解决：合并为 **Issue tracker**
