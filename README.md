# People Analytics Skill · 人员与经营分析

**老板只问了一个数字，你能看见他要做的决定吗？**

[English field guide and 8 worked decisions](skills/people-analytics-skill/references/english.md) · [Install](#安装)

[打开即用](https://swu04263.github.io/jinhua-workplace/lab/people.html) · [下载 v0.9.0 独立包](https://github.com/swu04263/people-analytics-skill/raw/main/people-analytics-skill.zip) · [八个判断分支与模板](skills/people-analytics-skill/references/cases.md)

先问自己，指标高低会改变哪项行动？若只是取数，按原口径交数。若用来作决策，先写出两个竞争解释，各找一条能区分它们的证据。

把人力资本三张表连成一个问题。HR 资产表定位人在哪、有何能力；HR 效益表检验投入换来什么业务结果；HR 运营表回查哪个动作能改变它。先描述，再用可比基准诊断。只有预测能提前改变行动才做预测；处方同时交代验证窗口与撤回条件。

人数差不能证明风险差。先核期间、分母、流动定义、岗位组合和小样本波动。留任资源看关键岗位空缺、替补与交付风险，不凭总量分配。涉及个人隐私只用合规汇总，不做个人去留、晋升或薪酬裁定。

交付一页决策笺。开头写下一步，再列可证事实、尚缺证据、何时改判。若用户只要一句话，直接给可发送的版本。Answer in the user's language. For English requests, frame the decision, test comparable exposure and state what would reverse the recommendation.

## 决策简报

> 准备决定____，若不处理的代价____。同口径基准____，现状____。解释甲____，解释乙____，能区分二者的证据____。建议先____，看到____就撤回。由____在____复核业务结果。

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

```bash
npx skills add swu04263/people-analytics-skill --skill people-analytics-skill
```

也可先解压 ZIP，把完整的 `people-analytics-skill` 目录放在项目的 `.agents/skills/` 下，另开对话。试问“离职率高，要发留任奖吗？”再给出一条相反事实，检查建议是否改变。若客户端未提示启用，可明确指定 `people-analytics-skill`。不收集本地对话。

SHA-256 · `6b621e80320ee3a973ea6d51ccbe64640bc6d01b5c0f18361aa76952bc86be91`

## 方法来源

吴涛《进化：AI时代HR的价值突围》第四章（从业务决策倒推分析）、第三章（数据交付与对标）、第一章（价值与贡献）。场景为方法应用，独立编制。[十章导读](https://github.com/swu04263/jinhua-workplace/blob/main/BOOK.md) · 参照 [CIPD · People analytics](https://www.cipd.org/en/knowledge/factsheets/analytics-factsheet/) · [使用反馈](https://swu04263.github.io/jinhua-workplace/lab/people.html#jh9)
