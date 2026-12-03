<p align="center">
  <img src="assets/readme/paper-banner.jpg" alt="深蓝与象牙白构成的法学论文写作与证据链主题横幅" width="100%">
</p>

<h1 align="center">中国法学论文写作 Skill</h1>

<p align="center">
  <em>Chinese Legal Journal Writing Skill</em><br>
  从研究问题、学术论证到审稿修改，让观点有依据、章节有联系、引注有体例、反馈有落实。
</p>

<div align="center">

![Hermes: Local Skill](https://img.shields.io/badge/Hermes-Local%20Skill-193B5A?style=flat-square)
![Codex: Local Skill](https://img.shields.io/badge/Codex-Local%20Skill-0F4C5C?style=flat-square)
![Obsidian: Scoped Workflow](https://img.shields.io/badge/Obsidian-Scoped%20Workflow-483699?style=flat-square)
![Citation Integrity: Guardrails](https://img.shields.io/badge/Citation%20Integrity-Guardrails-315C8D?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-B08D57?style=flat-square)](LICENSE)

</div>

<p align="center">
  <a href="#为什么使用">为什么使用</a> ·
  <a href="#论证与审稿修改">论证与审稿修改</a> ·
  <a href="#快速安装">安装与更新</a> ·
  <a href="#使用指南">使用指南</a> ·
  <a href="#与-obsidian-配合">Obsidian</a> ·
  <a href="#适用范围">适用范围</a> ·
  <a href="#检验与能力边界">检验与边界</a>
</p>

## 当前版本：1.7

本版在 1.6.1 引注实质核验与多库边界基础上，系统强化**生成式写作痕迹清除、核心法条原文规范拆解与改稿三读三查防漏规程**：新增立场稀释语与万金油套句清理、模板连接词“删词检验法”与段尾三类新信息标准、生硬单字标点与冗余国号分寸、“只列考量因素缺区分标准”拦截、综述研究断裂点梳理、二次转引错归原作者防范、引注标号右边界校准（禁在注号前穿插作者自评）、核心争点法条关键原文入正文拆解（不因顾虑复制比而改作空泛转述），并配套纯标准库只读初筛脚本 `scripts/ai_trace_lint.py`。**各项规则保护法条文献直接引语、涉外法域区分、双边条约全称与外围规范简明转述。**

发布与验证范围见 [1.7 说明](docs/releases/1.7.md) 和 [更新记录](CHANGELOG.md)，下载见 [v1.7 Release](https://github.com/VictorTran1023/law-paper-writing-skill/releases/tag/v1.7)；先前版本说明见 [1.6.1 说明](docs/releases/1.6.1.md)、[1.6 说明](docs/releases/1.6.md) 与 [1.5 说明](docs/releases/1.5.md)。历史版本1.4.2曾重写历史，**重写前的旧克隆不要直接合并或推回**；升级仍须先读 [历史重写与迁移说明](docs/history-rewrite-1.4.2.md)。

## 为什么使用

| 研究问题先行 | 每项主张可回溯 | 交付前有门禁 |
|---|---|---|
| 从一个可论证的主问题出发，明确研究范围、反方观点和真正的学术增量。 | 将正文主张连接到来源编号、原始资料与精确位置，而非在文末堆砌文献。 | 区分工作稿与最终稿；法律时效、引注、匿名和期刊要求均须完成核验。 |

## 从哪里开始

| 你现在的任务 | 使用模式 | 主要得到什么 |
|---|---|---|
| 有选题，想确认值得研究什么 | `PLAN` / `RESEARCH` | 主问题、已有研究与待验证的增量、材料缺口 |
| 有材料，需要搭建论文结构 | `OUTLINE` | 提纲、章节功能、论点—证据—引注表 |
| 已提出一个理论框架，担心论证不充分 | `AUDIT` | 缺少的前提、竞争解释、适用边界及补充动作 |
| 收到审阅反馈 | `REVISE` | 原文与意见对照、具体修改、已落实和待核事项 |
| 需要起草一个章节 | `DRAFT` | 带引注标识和待核项的工作稿 |
| 准备投稿 | `AUDIT` / `ADAPT` | 引注与法律时效检查、按正式要求进行的期刊适配 |

完整论文可以经过 `PLAN → RESEARCH → OUTLINE → DRAFT → REVISE → AUDIT`，也可以根据材料情况返回前一步。只改一个标题或检查一节，不必重走全部流程。`ADAPT` 在目标期刊明确且相关要求已经核验后使用。

## 论证与审稿修改

1.5在既有四类检查上细化了理论根据、条件对应及程序衔接，让“有创新”“论证充分”“修改到位”对应到具体工作：

| 检查什么 | 怎样检查 | 典型输出 |
|---|---|---|
| **学术增量** | 对照既有解释、已解决的问题、尚存局限和本文新判断；不把概念改名当作创新 | 增量比较与待验证事项 |
| **理论框架** | 检查根据、解释增量及有相应关系时的理论承接；分别证明环节与次序，不以概念出处或案例分类代替框架证立 | 原文位置、推理缺口及补充路径 |
| **章节衔接** | 区分材料描述与作者主张；帽段简短承接，理论在承担证明的正文展开，同案复用须有不同任务 | 章节关系说明、重复内容及必要调整 |
| **反馈落实** | 把意见对应到原文、修改动作、完成标准和修改后证据；仅换标题或增加脚注数量不算完成实质修改 | 已落实、部分落实、待核或不采纳并说明理由 |

例如，稿件提出“三阶段判断”，反馈要求补充理论依据。修改需要说明为什么分成这三步、为什么按这个顺序、在哪些情形下适用；仅把名称改成“三阶段规范体系”，不能证明问题已经解决。

这些检查保留不同研究方式的空间：新材料、反例和适用边界也可以构成贡献；并列章节不必改成递进结构；纯理论任务不强制补裁判案例。字数、节数和标题偏好不会自动成为所有论文的通则。章节表和反馈表按需使用，单条意见可以直接用短段落说明。

核心结论须交代可复核的前提、理由和适用边界，允许先提出判断再证明；改稿交付时主动附新旧稿继承说明（沿用、修改、新增及各自依据）。

实际使用比较法时说明共同问题、制度差异和借鉴限度；解释现行法时区分法定要件、证明指标与作者工具，不能暗中免除要件，也不一律否定有依据的功能解释。讨论证明责任时交代程序、主体、待证事实与事实不明后果，程序性取证帮助不等于实体当然成立。

结语重点回应引言并提炼已证结论，展望按需而非必填；重要措辞必要时准确短引，重复引注核本次观点页码，待核脚注标记与定义成对保留。不为格式整齐设置直接引语比例。

收到多轮或来自多方的审读反馈（彼此可能互不知情）时，先分别登记、比对合并；对同一处的不同改法列出选项交由作者决定，不自行取舍；多方一致的意见标为共识、优先落实。

详细规则见 [论证诊断](references/argumentation-diagnostics.md)，记录模板见 [章节衔接](assets/templates/claim-evidence-matrix.md) 与 [反馈落实表](assets/templates/revision-response.md)。

## 研究与写作基础

- **材料核验**：区分法律规范、司法解释、会议纪要、案例、政策、数据和学术文献，记录身份、版本和核验状态。
- **论点与证据**：建立“主问题—分节主张—证据—引注—结论”链条，说明证据支持范围和反方材料。
- **同步引注**：起草时设置正文脚注标识，格式默认按《法学引注手册》体例（见 [引注格式规范](references/citation-format.md)），缺原文或页码时保留待核，生成可继续编辑的工作稿。
- **期刊适配**：依据目标期刊正式、现行要求调整篇幅、摘要、关键词、匿名和引注。
- **资料协作**：仅使用指定范围内的 Obsidian 或其他资料；读取授权不等于写回授权。
- **材料边界**：写作用料与查询纪律见下文「真实性与引用边界」。
- **需求拆解**：需求模糊或新项目启动时，先用五问确认任务（做什么、给谁用、解决什么、用什么资料、交付什么）。
- **论证理由**：按命题类型检查材料与结论之间的前提、理由和边界，处理重要竞争解释；不以统一归纳顺序约束所有正文。

详细任务路由和交付要求见 [SKILL.md](SKILL.md)。

## 真实性与引用边界

> 不得编造引用、页码、案号、法条或期刊要求。资料不完整时，保留 `[待核]`、缩窄表述或删除；不得把工作稿伪装成最终稿。

- 每一项他人观点、引语、数据、案例、法律规范和非一般常识的外部事实，都应在对应正文后设置引注标识。
- 最终稿中的来源性主张只能使用 `VERIFIED` 来源；`PARTIAL`、`LEAD_ONLY` 与 `UNUSABLE` 只能用于继续核查，不能静默升级。
- CSSCI 是来源期刊评价体系，不是统一投稿格式。未核验目标期刊正式要求时，只能交付通用工作稿。
- `[[Obsidian 双链]]`、文件名和本地路径只用于内部追踪，不能替代正式脚注，也不应出现在公开稿件中。
- 写作用料限于已提供或已核验登记的材料；材料未覆盖的问题如实说明并保留待核，不用模型记忆补全。

## 快速安装

### Hermes Agent

Hermes 的 Skills System 文档将 `~/.hermes/skills/`列为本地 Skill 目录。以下克隆命令以仓库地址可访问为前提；私有仓库须先为当前 Git 客户端配置相应 GitHub 读取权限。

PowerShell：

```powershell
git clone https://github.com/VictorTran1023/law-paper-writing-skill.git `
  "$HOME\.hermes\skills\chinese-law-paper-writing"
```

Bash：

```bash
git clone https://github.com/VictorTran1023/law-paper-writing-skill.git \
  ~/.hermes/skills/chinese-law-paper-writing
```

参考：[Hermes Skills System](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills)、[Working with Skills](https://hermes-agent.nousresearch.com/docs/guides/work-with-skills/)。

### OpenAI Codex

PowerShell：

```powershell
git clone https://github.com/VictorTran1023/law-paper-writing-skill.git `
  "$HOME\.codex\skills\chinese-law-paper-writing"
```

Bash：

```bash
git clone https://github.com/VictorTran1023/law-paper-writing-skill.git \
  ~/.codex/skills/chinese-law-paper-writing
```

新建任务后，直接要求使用 `chinese-law-paper-writing`。Codex 的项目级持久指令使用 `AGENTS.md`，不是 `CODEX.md`；参见 [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md)。

### 已经安装过，怎样更新

**从1.4.2历史重写前的旧克隆升级到1.7**：先按 [迁移说明](docs/history-rewrite-1.4.2.md) 保留旧目录并在新目录重新克隆，不直接运行下面的普通快进更新流程，也不合并旧分支。若要固定使用特定发布版，可按 [1.7说明](docs/releases/1.7.md)（或历史 [1.6.1说明](docs/releases/1.6.1.md)、[1.6说明](docs/releases/1.6.md)、[1.5说明](docs/releases/1.5.md)）克隆对应标签。

对于已经迁移到干净历史、且技能目录通过 `git clone` 创建的副本，在实际安装目录执行以下命令。路径应指向包含 `SKILL.md` 的仓库目录；更新另一个开发副本不会自动更新已安装版本。

```text
git -C "你的技能目录" status --short --branch
git -C "你的技能目录" pull --ff-only
git -C "你的技能目录" log -1 --oneline
```

先看第一条命令的结果：有本地修改时先备份或合并自己的改动；快进更新失败时先检查分支差异，不使用强制覆盖。若安装目录只是复制得到的文件夹或由其他安装器管理，应按原安装方式更新，不直接套用 `git pull`。更新后在新会话中指定使用该技能，并让代理确认读取的 `SKILL.md` 路径。

## 使用指南

### 1. 准备材料

按当前任务提供材料即可。处理审阅反馈时，优先提供原稿、带反馈的版本；有作者修改稿、行文思路或方法论材料，也可以一起提供并注明用途。保留 Word 中的批注和修订，避免在读取前接受全部修订。

Word 正文、批注和修订的提取依赖运行环境的文档工具，本仓库不自带 DOCX 解析程序。代理应先报告实际读取到了什么；无法提取的部分需补充为可读文本，不能仅凭正文就声称读完所有反馈。

对于完整论文，进一步明确以下信息；不完整但不改变方向的项目可以暂定：

- [ ] 一个可回答的研究问题，以及暂定题目、法域和明确不处理的范围
- [ ] 允许读取的资料范围：原始文件、正式网页、数据库导出或经批准的 Obsidian 项目入口
- [ ] 法律与事实资料的截止日期，以及需要核验的法律版本、案例和数据
- [ ] 目标期刊及其正式投稿要求；未指定时明确按通用工作稿处理
- [ ] 交付物：项目卡、提纲、分节工作稿、全文修订、审核报告或期刊适配稿

从 [论文项目卡](assets/templates/paper-project-brief.md) 和 [目标期刊卡](assets/templates/journal-profile.md) 开始记录这些边界；其中的 Obsidian 读取范围、写回授权和具体写回文件都应如实填写。需求表述模糊或尚未形成研究思路时，先按 [要求拆解](references/requirement-decomposition.md) 的五问澄清，再进入收集与写作。

### 2. 选择模式

| 模式 | 何时使用 | 主要输出 |
|---|---|---|
| `PLAN` | 选题仍宽泛或材料边界未定 | 研究问题、范围、项目卡 |
| `RESEARCH` | 需要识别材料类型、来源状态和证据缺口 | 分类结果、来源登记 |
| `OUTLINE` | 已有基础材料，需要形成主张链 | 章节功能、提纲、论点表 |
| `DRAFT` | 需要写一个章节或工作稿 | 带引注标识的草稿 |
| `REVISE` | 已有文本或审阅反馈 | 修订稿、反馈落实情况与待核项 |
| `AUDIT` | 检查论证，或准备定稿、提交 | 按范围给出论证缺口、引注、法律时效与投稿检查 |
| `ADAPT` | 目标期刊要求已核验 | 按已核验要求调整的稿件 |

### 3. 调用 Skill

在新会话中给 Hermes：

```text
使用 chinese-law-paper-writing 的 OUTLINE 模式。根据我提供的论文项目卡、来源登记和允许读取的资料，
为“行政公益诉讼中调查核实权的边界”建立三级提纲与论点—证据—引注表。
未定位原文页码的材料必须保留待核标记；不要读取或写入未指定的 Obsidian 文件。
```

在 Codex 新任务中给出同样清楚的范围：

```text
使用 chinese-law-paper-writing 的 AUDIT 模式，审核以下工作稿及其来源登记。
逐项列出正文引注断链、法律或案例版本待核项和不符合已核验期刊要求的地方；
不要补造脚注、页码或期刊规则，也不要写回任何资料库文件。
```

这些是自然语言任务说明，不是命令行接口；只提供你已批准的材料和路径。

### 4. 按任务组织记录

1. 用 [论文项目卡](assets/templates/paper-project-brief.md) 固定问题、资料范围、截止日期、目标期刊和交付格式。
2. 用 [来源登记](assets/templates/source-register.md) 为每项资料分配稳定的 `S001` 等来源编号，并记录原始位置、精确定位、核验日期和 `VERIFIED / PARTIAL / LEAD_ONLY / UNUSABLE` 状态。
3. 起草前用 [论点—证据—引注表](assets/templates/claim-evidence-matrix.md) 说明每一节主张由哪项证据支持、支持到什么程度，以及可能的反方材料。

来源登记记录“资料本身”，论点表记录“资料如何支持主张”；两者不能互相替代。结构诊断可按需使用论点表中的章节衔接记录，反馈修改可使用 [反馈落实表](assets/templates/revision-response.md)。局部任务只记录必要信息，不强制填写所有表格。

诊断结果应包含：原文位置、问题及其影响、建议动作、完成标准。尚未修改的建议不能标成已落实；尚未核验的来源，也不会因为改稿完成而自动升级。

### 5. 生成工作稿

起草前按 [论证诊断](references/argumentation-diagnostics.md) 区分归纳、规范解释、制度评价与建议等判断；交代材料为什么支持结论，不把“材料→规律→结论”作为统一行文顺序。用 [正文表达](references/legal-prose.md) 检查句段推进，并参考 [合成改写示例](assets/examples/legal-prose-examples.md)。有原稿时保留有效表达和立场强弱，避免整篇统一改成模型惯用语气。

在写作时同步插入脚注标识；未指定期刊时引注格式默认按《法学引注手册》（第二版）体例书写（见 [引注格式规范](references/citation-format.md)，外文文献另见 [引注格式规范·外文文献](references/citation-format-foreign.md)）。来源已定位时可先使用：

```markdown
相关研究提出，调查核实权的边界应受法定目的与程序保障共同约束。[^S001]

[^S001]: 作者：《题名》，载《期刊》年份第X期，第X页。
```

资料尚缺精确页码或原文时，宁可留下可见的待核项：

```markdown
该观点与现有规范的衔接仍需核对原文。[^待核引注-01]

[^待核引注-01]: [待核：已知材料线索，缺少原文页码；不得进入最终稿]
```

工作稿允许保留待核项、暂定参数和内部来源编号；最终稿不允许。将 Markdown 脚注转换为 DOCX 等投稿格式前，仍须服从目标期刊已经核验的要求。

### 6. 完成终检

先把工作稿中的每一个待核、待确认和断链项处理完，再称为最终稿。使用 [引注审核清单](assets/templates/citation-audit.md) 做正文—脚注—来源登记—原始资料的双向检查；再用 [投稿前检查清单](assets/templates/submission-checklist.md) 核对期刊要求、匿名、截止日期和公开信息风险。形成新一轮交付稿时，按版本管理纪律递增版本号并保留旧版，改动点记入修改记录。

### 7. 常用任务提示词

<details>
<summary>展开可直接改写的提示词</summary>

#### 选题诊断

```text
使用 chinese-law-paper-writing 的 PLAN 模式，诊断以下选题：……
请给出主问题、已有研究可能的不足、可验证的初步判断、重要反方观点与明确排除范围。
只能根据我提供的材料判断；不确定处标为待核。
```

#### 论文提纲

```text
使用 OUTLINE 模式。依据以下项目卡、来源登记和论点表，为论文生成三级提纲。
逐节写明功能、核心主张、所需证据、反方材料和引注缺口；不要为凑结构强行固定章节数。
```

#### 分节起草

```text
使用 DRAFT 模式，起草“……”一节。只使用以下 VERIFIED 来源与明确允许的 PARTIAL 线索；
在每个来源性主张后放入脚注标识，缺页码或原文定位时使用待核引注，不得补造信息。
```

#### 学术增量与框架诊断

```text
使用 chinese-law-paper-writing 的 AUDIT 模式，检查以下稿件的学术增量和核心框架。
只根据提供的稿件、文献原文和来源登记，比较既有解释与本文新增判断，检查各环节的根据、顺序和边界。
每项问题给出原文位置、推理缺口、补充动作与完成标准；先回查相关章节，不只凭标题下结论。
材料不足时说明待验证事项，不编造通说、反方观点或引注。暂不改写正文。
```

#### 根据审阅意见修改

```text
使用 chinese-law-paper-writing 的 REVISE 模式。
材料 A 是原稿，B 是带反馈的版本，C 是行文建议；请先核对各自内容及可读取的批注、修订。
根据反馈修改我指定的章节，另存修订稿并保留原文件。
逐项说明意见对应的原文、实际修改和完成证据；不采纳的意见说明理由，缺依据的事项保留待核。
不要把字数或表达偏好写成普遍规则，也不要仅换标题或增加脚注就认定实质问题已解决。
```

#### 章节衔接检查

```text
使用 chinese-law-paper-writing 的 OUTLINE 模式，检查以下提纲和相关正文。
说明各节的输入前提、论证所得及对后文或总结论的作用，指出缺失的中间理由和重复内容。
保留合理的并列或递进关系，只提出有原文依据的调整；必要时缩窄研究问题，不强行扩写。
```

#### 引注审核

```text
使用 AUDIT 模式，检查以下正文、脚注、来源登记与对应原始材料。
除检查正文与脚注双向对应外，请脱离起草印象逐条回翻原始文件，核对法条方向与款项、限定前提、案例栏目边界、样本口径及注位对应；输出断链、失真项、待核项与修复顺序。
```

#### 期刊适配

```text
使用 ADAPT 模式。依据以下目标期刊的正式要求及核验日期，调整稿件的篇幅、摘要、关键词、引注和匿名信息。
对没有正式来源或存在冲突的要求保留待确认，不得把通用惯例写成期刊规则。
```

</details>

## 与 Obsidian 配合

建议由 Obsidian 管理原始资料、来源笔记和项目索引，由 Skill 在用户指定范围内完成研究、写作与审核：

```text
项目索引
→ 来源笔记与原始资料
→ 来源登记与论点—证据—引注表
→ 带脚注标识的工作稿
→ 引用和法律时效审核
→ 投稿稿
```

每条正式引注都应能追溯到原始文件或正式网页及精确位置。默认不扫描整个 Vault，也不写回；只有用户明确授权且指定目标文件后，才可修改这些文件。公开稿件中不要暴露本地路径、私人笔记或仅供管理的双链。

![从资料、来源登记和论点到正式引注与论文稿件的证据链示意](assets/readme/paper-evidence-chain.jpg)

## 仓库结构

<details>
<summary>展开目录与用途</summary>

```text
law-paper-writing-skill/
├── SKILL.md                         # 任务路由与硬门禁
├── references/
│   ├── workflow.md                   # 论文工作流
│   ├── requirement-decomposition.md  # 需求拆解（五问）
│   ├── argumentation-diagnostics.md  # 学术增量、命题理由、章节与反馈诊断
│   ├── legal-prose.md                # 正文推进与作者表达保留
│   ├── evidence-and-legal-validity.md # 证据与法律资料核验
│   ├── citation-integrity.md         # 引注完整性
│   ├── citation-format.md            # 引注格式规范（默认体例·中文文献）
│   ├── citation-format-foreign.md    # 引注格式规范·外文文献（六语种）
│   ├── journal-adaptation.md         # 目标期刊适配
│   └── obsidian-hermes-workflow.md   # Obsidian 协作边界
├── assets/
│   ├── readme/                       # README 视觉资产
│   ├── examples/legal-prose-examples.md # 合成正文对照与改写说明
│   ├── examples/abstract-examples.md # 合成摘要示例（仅供诊断与修改时参考）
│   └── templates/
│       ├── claim-evidence-matrix.md  # 论点证据与章节衔接
│       ├── revision-response.md      # 审稿反馈落实
│       └── …                         # 项目卡、来源登记与检查清单
├── scripts/
│   └── ai_trace_lint.py              # 生成式表达痕迹与滞后挂注只读初筛（纯标准库）
├── evals/
│   ├── pressure-tests.md             # 边界压力测试
│   ├── argumentation-cases.md         # 论证诊断与避免误判的场景
│   ├── generic-fusion-cases.md       # 通用规则融合新增场景
│   ├── review-feedback-cases.md      # 审读反馈固化新增场景
│   ├── citation-format-cases.md      # 引注格式体例场景
│   ├── citation-fidelity-cases.md    # 引注实质忠实度与改稿防失真场景
│   ├── ai-writing-trace-cases.md     # AI写作痕迹清除、规范分析与引注边界场景
│   ├── writing-inputs.md             # 独立写作任务与封闭材料
│   ├── writing-evaluation.md         # 对照方法与评阅规则
│   ├── 2026-09-18-writing-review.md   # 本轮实际运行记录与局限
│   └── 2026-09-09-review.md           # 早期检验方法、结果与限制
├── docs/
│   ├── releases/1.7.md               # 本版变化、验证范围与升级方式
│   ├── releases/1.6.1.md             # 1.6.1变化与验证说明
│   ├── releases/1.6.md               # 1.6变化与验证说明
│   ├── releases/1.5.md               # 1.5变化与验证说明
│   ├── history-rewrite-1.4.2.md       # 旧历史迁移注意事项
│   └── superpowers/                  # 历史设计与实施记录
├── README.md
├── CHANGELOG.md                       # 版本与变更记录
└── LICENSE
```

</details>

<details>
<summary>维护者：在其他机器上配置推送权限</summary>

公开仓库可直接克隆；推送需要相应仓库写入权限，并在每台新机器上完成一次认证。不要把 Personal Access Token 写进仓库、脚本或终端命令历史。

Windows 推荐使用 Git for Windows 自带的 Git Credential Manager，在首次 HTTPS 推送时按浏览器提示登录；也可使用 GitHub CLI：

```bash
git config --global user.name "你的 GitHub 用户名"
git config --global user.email "你的邮箱"
gh auth login --web --git-protocol https
gh auth status
```

参考：[GitHub 凭据缓存说明](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git)、[GitHub CLI 登录说明](https://cli.github.com/manual/gh_auth_login)。

</details>

## 适用范围

适用于中国法学期刊论文的选题、研究材料组织、提纲、分节或全文工作稿、修订、引注审核和已核验的目标期刊适配。

不适用于：

- 法律专著、教材、评注或实务指南；请使用 [chinese-law-book-writing](https://github.com/VictorTran1023/chinese-law-book-writing-skill)；
- 法律意见书、合同、诉状或具体客户法律建议；
- 硕士、博士等学位论文；
- 英文期刊或其他学科论文；
- 自动生成无法核验的参考文献，或声称“保证录用”的稿件。

## 检验与能力边界

当前场景文件包括：[24个论证诊断场景](evals/argumentation-cases.md)（A1—A24）、[24个审读反馈场景](evals/review-feedback-cases.md)（H1—H24）、[16个引注实质忠实度与防失真场景](evals/citation-fidelity-cases.md)（C1—C16）、[10个AI写作痕迹与引注边界场景](evals/ai-writing-trace-cases.md)（T1—T10）、[9个边界压力场景](evals/pressure-tests.md)、[6个通用规则场景](evals/generic-fusion-cases.md)及[8个引注格式场景](evals/citation-format-cases.md)。这些是可复用的题面与观察标准，数量不等于单版全部实际重跑的数量。

1.7新增 T1—T10 共10个合成场景（8个问题识别场景与2个合理写法防误判场景）及只读初筛脚本验证，完成静态链接、脱敏检查与两路独立只读子会话复核，详细范围与局限见 [1.7发布与验证说明](docs/releases/1.7.md)。1.6.1新增 C13—C16 共4个合成场景（3个失真识别场景与1个合理写法防误判场景），完成静态链接、脱敏检查与独立只读子会话盲测核验，详细范围与局限见 [1.6.1发布与验证说明](docs/releases/1.6.1.md)。1.6新增 C1—C12 共12个合成场景（9个失真识别场景与3个合理写法防误判场景），完成静态链接与边界检查及独立只读子会话 C1—C12 盲测核验，详细范围与局限见 [1.6发布与验证说明](docs/releases/1.6.md)。

1.5新增16个场景，实际执行首轮57案及三轮定向重测，累计58个不同合成场景、71份答复、6个同模型新会话。首轮52通过、5部分通过；遗漏经修正和重测后均取得通过记录，最后3案边界检查通过。该结果按不同修正快照的逐案记录汇总，**不是最终快照全量重跑，也不是多模型稳定性验证**。详细阶段、未测范围及局限见 [1.5发布与验证说明](docs/releases/1.5.md)。

[检验记录](evals/2026-09-09-review.md) 是同一助手完成的桌面走查，不是独立模型盲测或多模型性能比较。它不证明特定模型能稳定识别所有论文问题，也不代表实际论文的法律、案例与文献已经核验。运行效果仍取决于材料完整性、模型和可用的检索、文档工具。

2026-09-18阶段补充的 [4 个写作与合理写法保护任务](evals/writing-inputs.md)，另列 [评阅方法](evals/writing-evaluation.md)。哪些实际执行、原始输出和检查局限见 [当时的运行记录](evals/2026-09-18-writing-review.md)。小样本试写、规则校验和完整论文盲评是不同层级的证据，不能互相代替；不承诺消除“AI味”或提高录用率。

1.4.2摘要修订另完成H8、H12、H18、H19、H20的合成材料行为测试及两份独立复核，见 [摘要实施与验证记录](docs/superpowers/plans/2026-11-02-abstract-rules-revision.md)。H18采用同一模型的两个独立会话，不是多模型稳定性验证；字数同时记录含标点的非空白字符数和汉字数，确定期刊后按其正式计数要求适配。场景文件的数量不代表整套场景均已实际运行。

## 编写说明与使用边界

本技能面向中文法学期刊论文的研究、写作与修改，将研究问题、学术论证、章节衔接、引注核验、摘要撰写和投稿适配组织为可执行、可检查的工作流程。各项规则按任务需要使用，目标期刊的正式要求优先。

引注体例参照《法学引注手册》（第二版）整理，保留必要条号以便核查。检验示例使用合成材料，不包含私人稿件全文、身份信息或原始审阅文件。

本技能是写作辅助工具，不是任何Hermes、OpenAI、Obsidian、CSSCI期刊或其他机构的官方指南、认证或录用承诺，也不能代替作者的学术判断与事实核查。
