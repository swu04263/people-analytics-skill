# 人力资本分析助手 · People Analytics Assistant

[四款助手](https://swu04263.github.io/jinhua-workplace/lab/) · [All four assistants](https://swu04263.github.io/jinhua-workplace/en/lab/)

[中文案例与安装](https://swu04263.github.io/jinhua-workplace/people/) · [English examples and installation](https://swu04263.github.io/jinhua-workplace/en/)

## English preview

Get a usable answer first. Ask for another case, make a call, and test your own rule against a counterexample.

Based on Steven Wu’s *Evolution: How HR Breaks through in the Age of AI*.

[Download the English ZIP](https://github.com/swu04263/people-analytics-skill/releases/download/v0.10.0-rc.4-practice.3/people-analytics-en.zip) · [Explore the English source](previews/people-analytics-en)

Upload the ZIP without extracting it in [ChatGPT Skills](https://chatgpt.com/skills). In a new regular chat outside a project, use **+** to select **people analytics en** before your first question. Follow up directly. The Chinese edition appears as **people analytics skill**.

Ask about a workforce decision involving staffing, payroll, attrition or AI adoption. Use de-identified figures and add a real constraint in your next message. Upload availability depends on your workspace.

<a id="rc4-体验版"></a>

## 人力资本分析助手 · 中文体验版

先拿到可以直接用的建议。想深入时，可以说“换个场景让我试试，等我判断后，再举一个反例检验我的规则”。

[中文体验版源码](previews/people-analytics-skill) · [双语版本说明](https://github.com/swu04263/people-analytics-skill/releases/tag/v0.10.0-rc.4-practice.3)

**首次使用，请在 ChatGPT 新聊天中主动选择 `people analytics skill`。** 只安装、直接提问可能不会触发。

[下载中文安装包](https://github.com/swu04263/people-analytics-skill/releases/download/v0.10.0-rc.4-practice.3/people-analytics-skill.zip) · [完整说明与体验示例](https://github.com/swu04263/people-analytics-skill/releases/tag/v0.10.0-rc.4-practice.3) · [反馈体验](https://github.com/swu04263/people-analytics-skill/issues/new?title=%E4%BD%93%E9%AA%8C%E5%8F%8D%E9%A6%88)

1. 打开 [ChatGPT 技能目录](https://chatgpt.com/skills)，选择「添加技能」→「从电脑上传」，直接上传上方 ZIP，确认已安装。
2. 在项目外打开普通新聊天，点击输入框旁的「＋」，搜索并选中 `people analytics skill`。看到技能名称后，再说你想解决的问题。
3. 同一对话直接追问。新开聊天时建议重新选择。若参考文件不可用，请确认账号支持 ChatGPT 工作功能，并避开「仅限项目的记忆」与「不个性化」临时聊天。

请使用脱敏信息。公开反馈时，欢迎说说哪条建议改变了你的行动，或哪一步没能帮上忙。



## 决策简报

> 战略上可接受的代价____，越界信号____。准备决定____，若不处理的代价____。同口径基准____，现状____。解释甲____，解释乙____，能区分二者的证据____。建议先____，看到____就撤回。由____在____复核业务结果。

## 新区扩张，离职率上升。要不要给所有团队下达降离职率指标？

**流动主要在试岗期，按期投产且带教稳定**　暂缓统一压降。对比同期开拓团队每位独立上岗者的总成本与达产时间，连同流失代价一起看。若成本越界，回查招入与带教。

> 请把“降离职率”改成“在不拖慢投产的前提下，减少哪类可避免的损失？”下轮带教结束时记下独立上岗日期和未通过原因。

**总率相同，离开的却是带教骨干，投产已延期**　先保交付，查哪批新人失去带教、替补多久到位。用相近团队核实延期与带教空档是否同步，若主因是设备，撤回留任建议。

> 请先确认下周无人带教的班次与替补安排。我们按恢复达产的天数判断是否继续投入，暂不把总离职率列为统一目标。

### 判断依据

若决策要求一刀切，明确表态并给可替代的业务指标。

第四章的扩张案例提醒我们，业务接受一定流动，以换取快速布点。先还原战略取舍，再检验代价是否越界。用户要求降低某指标时，先写“若把它降下来，哪项更重要的结果可能变差？”只有事实支持才提出战略取舍，不替业务合理化损失。

把显性要数与隐性决策分开。按第九章三步推理，澄清后快速假设、设计框架、清晰表达。先区分战略预期、非预期损失和统计假象，再找最便宜的判别证据。若结论相同，别再要数。定义决策人、替代行动、最迟可改变决定的时点。

第三章的三条线分开使用。交付从人工、提效到前置、自助，按决策频率选。分析只做到足以改变行动的深度。对标从系统比较、场景共鸣到动态引领、组织自驱，先找同阶段可比团队，定位可学动作，再看本队试后差距。禁止拿成熟区排名直接压新区。

按决定串三张表。例：效益表看每个如期开业网点的投入，资产表分清损失的是试岗人群还是不可替代的带教骨干，运营表追到招入、带教、独立上岗与空缺天数。检查总量和比例是否互相误导、指标是否代表目标、周期和样本是否偏移。输出“原问题 → 更值得分析的问题 → 证据如何改变行动 → 下次在哪个业务触点提前留下哪一条记录”。仅比较人数时仍先核分母。

|现场问题|交付与验证|
|---|---|
|离职率高，要发留任奖吗？|交付关键岗位缺口表，复核延期是否集中于空岗期。|
|业务要增编，先看哪项数据？|给出增员、调班、去返工三种方案的剩余缺口。|
|招聘周期慢，向谁对标？|按轮次列等待日及流失，先试改最长可控等待。|
|敬业度低就组织团建吗？|做一次小范围排班试验，对照复测并保护匿名。|
|人均产出上升意味着管理改善吗？|列同口径单位成本和质量，明确不可归因的部分。|
|培训究竟有没有用？|交付两组首办正确率及需要升级的例外比例。|
|为什么业务不看报表？|下一周期核对一次实际调整，剔除无行动字段。|
|加班很多就说明缺人吗？|按相同订单量比较高峰积压、总工时与差错。|

## 安装

以下命令安装 **v0.9.1 正式版**。体验中文版 请使用上方的[独立安装包](https://github.com/swu04263/people-analytics-skill/releases/download/v0.10.0-rc.4-practice.3/people-analytics-skill.zip)。

```bash
npx skills add swu04263/people-analytics-skill --skill people-analytics-skill
```

也可先解压 ZIP，把完整的 `people-analytics-skill` 目录放在项目的 `.agents/skills/` 下，另开对话。试问“离职率高，要发留任奖吗？”再给出一条相反事实，检查建议是否改变。若客户端未提示启用，可明确指定 `people-analytics-skill`。不收集本地对话。

SHA-256 · `d097b02f34e5a67dfc4d7da361358034af90e88088fea705fc54e2879f4a3d6f`

## 方法来源

吴涛《进化：AI时代HR的价值突围》第四章（从业务决策倒推分析）、第三章（数据交付与对标）、第一章（价值与贡献）、第九章（三步推理法）。场景为方法应用，独立编制。[十章导读](https://github.com/swu04263/jinhua-workplace/blob/main/BOOK.md) · 参照 [CIPD · People analytics](https://www.cipd.org/en/knowledge/factsheets/analytics-factsheet/) · [使用反馈](https://swu04263.github.io/jinhua-workplace/lab/people.html#jh9)
