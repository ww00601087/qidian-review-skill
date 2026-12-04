# 起点审核编辑 · 零安装技能包

「编辑X口径审稿」的**纯文本技能包**：没有 Python、没有 Node、没有任何运行时依赖，丢进 AI 工具就能用。

这是[主项目 qidian-review-editor](https://github.com/ww00601087/qidian-review-editor)（Python 引擎版）的零依赖姊妹项目。两个仓库用同一套口径、同一份 100 项评分卡，只是跑法不同。

---

## 为什么单独做一个

主项目的 `editorx/` 是 Python 引擎，能精确算 26 项机器体检和 100 项评分卡。但装 Python 本身就是门槛——很多人已经装好了 AI 工具，不愿意为一个审稿技能再装一套语言环境。

这一版把 Python 干的活拆成两部分：

- **数得出来的指标** → 写成人能照着数的计数规程，或给一段可选的 JS 片段借工具自带环境算
- **要判断的部分** → 写成模型能直接执行的判定口径（100 项清单，每项带阈值）

代价是数值精度不如 Python 版（会标「约」），收益是零安装、任何工具都能跑。

## 包含内容

```
qidian-review-skill/
├── plugin.json                            # 插件元信息
├── LICENSE                                # MIT
├── skills/
│   └── qidian-review-editor/
│       ├── SKILL.md                       # 技能主体（约 19KB，自包含）
│       └── docs/
│           └── report_template.md         # 诊断报告模板
└── README.md
```

`SKILL.md` 是自包含的：角色边界、七步流程、计数规程、100 项评分卡、总分算法、报告格式、语言风格、合规边界，全在里面。`docs/` 只是给会读子目录的工具准备的副本。

## 三种部署方式

> 不想 clone？直接下整包：
> [qidian-review-skill-v1.0.0.zip](https://github.com/ww00601087/qidian-review-skill/releases/download/v1.0.0/qidian-review-skill-v1.0.0.zip)（约 14KB，解压后下面三种方式照样适用）

### 方式一：放进技能的 skills 目录（最省事）

把 `skills/qidian-review-editor/` 整个文件夹复制到你的 AI 工具的技能目录：

| 工具 | 存放位置 |
|---|---|
| Claude Code / 兼容 Agent Skill 的工具 | `~/.claude/skills/` 或项目内 `.claude/skills/` |
| 通用 Agent Skill 约定 | `skills/` 目录下任意一级子目录 |
| 自带插件市场的工具 | 走该工具的「导入插件」入口，整个仓库目录导入 |

放完重启工具，说一句「帮我审稿」就会触发。

### 方式二：直接贴提示词（什么工具都能用）

打开 `skills/qidian-review-editor/SKILL.md`，全选，粘到工具的「系统提示词 / 自定义指令 / 角色设定」里。不需要文件系统权限。

### 方式三：克隆到本地，让工具自己读

```bash
git clone https://github.com/ww00601087/qidian-review-skill.git
```

然后说：「读 skills/qidian-review-editor/SKILL.md，然后审我的稿」。

## 用法

不用记命令，说人话就行：

- 「帮我审稿」
- 「看看我这章哪里不行」
- 「给我做个诊断报告」
- 「这稿能不能过签」

技能会自己去找工作区里的大纲、人设和正文，按七步流程走完，最后落盘一份 `<书名>_诊断报告.md`。

**建议**：模型最好用 Claude 或 Gemini 这类长上下文、推理稳的；弱模型可能撑不住 99 项逐项打分。

## 两个项目的分工

| | 本项目（零安装） | qidian-review-editor（Python 版） |
|---|---|---|
| 需要装东西 | 不需要 | 需要 Python 3.9+ |
| 机器体检数字 | 估算，标「约」 | 精确计算 |
| 100 项打分 | 模型逐项判 | 约 60 项代码判 + 40 项模型判 |
| 多章结构检查 | 靠模型读 | `chapters` 命令 |
| 审稿单落盘 | 模型写文件 | `audit` 命令，带 front matter 和版本对比 |
| 适用场景 | 别人手上的 AI 工具直接用 | 自己机器上批量跑 |

## 边界

- 「编辑X」是匿名代号，不对应任何真实编辑或平台职位；本项目与阅文、起点无隶属或合作关系。
- 分数是本项目自建的模拟评分卡，不是平台官方分数。
- 合规项只做粗筛，命中不等于违规，以平台审核为准。
- 只审稿，不代写正文。
- 仅供参考，如果和你的意向违背，就当我抽风了。

## 许可

MIT，见 [LICENSE](LICENSE)。
