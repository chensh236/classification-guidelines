# Digital-related Sentences Classification Guidelines

# 数字化相关句子分类标注指南

**Created:** January 2025

**Proofread:** November 2025



**<u>*TABLE OF CONTENTS*</u>**

- [1. Background, 概述](#1-background----)
- [2. Core Digital Technology Categories, 核心数字技术类别](#2-core-digital-technology-categories----------)
- [3. Classification Criteria, 分类标准](#3-classification-criteria------)
  * [3.1 Label as DIGITAL (1), 标记为数字化相关 (1)](#31-label-as-digital--1-------------1-)
  * [3.2 Label as NON-DIGITAL (0), 标记为非数字化相关 (0)](#32-label-as-non-digital--0--------------0-)
- [4. Borderline Cases and Decision Rules, 边界案例与判定规则](#4-borderline-cases-and-decision-rules-----------)
  * [4.1 Ambiguous Keywords Requiring Context, 需要情境判断的模糊关键词](#41-ambiguous-keywords-requiring-context--------------)
  * [4.2 Technology Keywords in Non-Operational Context, 非操作情境中的技术关键词](#42-technology-keywords-in-non-operational-context--------------)
  * [4.3 Future Plans vs. Current Implementation, 未来计划与当前实施](#43-future-plans-vs-current-implementation-----------)
  * [4.4 E-commerce and Online Platforms, 电商与在线平台](#44-e-commerce-and-online-platforms---------)
- [5. Annotation Process, 标注流程](#5-annotation-process------)
  * [Step 1: Initial Screening, 第一步：初步筛查](#step-1--initial-screening----------)
  * [Step 2: Semantic (Contextual) Evaluation, 第二步：情境评估](#step-2--semantic--contextual--evaluation----------)
  * [Step 3: Borderline Case Check, 第三步：边界案例检查](#step-3--borderline-case-check------------)
  * [Step 4: Quality Verification, 第四步：质量验证](#step-4--quality-verification----------)
- [6. Common Annotation Errors, 常见标注错误](#6-common-annotation-errors--------)
  * [6.1 Over-Classification Errors (False Positives), 过度分类错误（假阳性）](#61-over-classification-errors--false-positives--------------)
  * [6.2 Under-Classification Errors (False Negatives), 分类不足错误（假阴性）](#62-under-classification-errors--false-negatives--------------)
- [7. Disagreement Resolution, 分歧解决](#7-disagreement-resolution------)
  * [Resolution Steps, 解决步骤](#resolution-steps------)
  * [Resolution Principle, 解决原则](#resolution-principle------)
- [8. Validated Example Cases, 验证示例案例](#8-validated-example-cases--------)
  * [8.1 Digital Technology in Non-Operational Context, 非操作情境中的数字技术](#81-digital-technology-in-non-operational-context-------------)
  * [8.2 Vague Digitalization Without Specific Technology, 无具体技术的模糊数字化](#82-vague-digitalization-without-specific-technology-------------)
  * [8.3 E-commerce and Online Operations, 电商与在线运营](#83-e-commerce-and-online-operations---------)
  * [8.4 Intelligent Automation in Production, 生产中的智能自动化](#84-intelligent-automation-in-production-----------)
  * [8.5 Data Analysis vs. Simple Data Storage, 数据分析与简单数据存储](#85-data-analysis-vs-simple-data-storage-------------)
  * [8.6 Technology Mentioned in Risk Disclosure, 风险披露中提及的技术](#86-technology-mentioned-in-risk-disclosure------------)


## 1. Background, 概述

This document establishes classification criteria for identifying digital technology content in Chinese listed companies' Management Discussion and Analysis (MD&A) sections. The objective is to distinguish sentences describing actual deployment of digital technologies from general business statements or vague digitalization rhetoric.

本指南为中国上市公司管理层讨论与分析(MD&A)部分的数字技术内容识别建立分类标准。目标是区分描述实际数字技术部署的句子与一般商业陈述或模糊的数字化修辞。

**Classification Task**: Binary classification where each sentence receives label 1 (Digital) or 0 (Non-Digital) based on explicit references to specific digital technologies in operational contexts.

**分类任务**：二元分类，每个句子根据是否在操作情境中明确提及特定数字技术，获得标签1（数字化相关）或0（非数字化相关）。



## 2. Core Digital Technology Categories, 核心数字技术类别

Digital-related content must explicitly reference technologies from the categories below. General terms like "digitalization" (数字化) or "informatization" (信息化) without specific technology references do not qualify.

数字化相关内容必须明确提及以下类别中的技术。没有具体技术参考的一般术语如"数字化"或"信息化"不符合标准。

| Category<br>类别                         | Key Technologies<br>关键技术                                 | Examples<br>示例                                             |
| ---------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Big Data & Analytics**<br>大数据与分析 | Big data, data mining, business intelligence, data visualization<br>大数据、数据挖掘、商业智能、数据可视化 | "运用大数据技术分析客户行为模式" (Using big data technology to analyze customer behavior patterns) |
| **Artificial Intelligence**<br>人工智能  | AI, machine learning, deep learning, neural networks, NLP, computer vision<br>人工智能、机器学习、深度学习、神经网络、自然语言处理、计算机视觉 | "基于深度学习的图像识别系统" (Image recognition system based on deep learning) |
| **Cloud Computing**<br>云计算            | Cloud computing, cloud platform, cloud services, SaaS/PaaS/IaaS<br>云计算、云平台、云服务、软件/平台/基础设施即服务 | "部署云计算平台实现数据集中存储" (Deploy cloud platform for centralized data storage) |
| **Internet of Things**<br>物联网         | IoT, sensor networks, smart devices, Industrial Internet<br>物联网、传感器网络、智能设备、工业互联网 | "通过物联网技术实现设备远程监控" (Remote equipment monitoring through IoT technology) |
| **Blockchain**<br>区块链                 | Blockchain, distributed ledger, smart contracts<br>区块链、分布式账本、智能合约 | "基于区块链的供应链溯源系统" (Blockchain-based supply chain traceability system) |
| **Mobile & Internet**<br>移动与互联网    | Mobile internet, e-commerce, online platform, mobile applications<br>移动互联网、电商、在线平台、移动应用 | "通过电商平台实现线上销售" (Online sales through e-commerce platform) |
| **Intelligent Automation**<br>智能自动化 | Industrial robots, intelligent manufacturing, Industry 4.0<br>工业机器人、智能制造、工业4.0 | "引入工业机器人实现智能自动化" (Intelligent automation through industrial robots) |
| **Emerging Technologies**<br>新兴技术    | 5G, VR/AR, digital twin, edge computing<br>5G、虚拟现实/增强现实、数字孪生、边缘计算 | "开发VR培训系统" (Develop VR training system)                |

## 3. Classification Criteria, 分类标准

### 3.1 Label as DIGITAL (1), 标记为数字化相关 (1)

A sentence qualifies as digital-related when it satisfies all three conditions below.

当句子满足以下全部三个条件时，判定为数字化相关。

| Criterion<br>标准                         | Description<br>描述                                          | Example<br>示例                                              |
| ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Explicit Technology**<br>明确的技术     | Sentence clearly mentions specific technologies from Section 2<br>句子明确提及第2节中的具体技术 | "公司通过大数据分析优化供应链管理" (Company optimizes supply chain management through big data analytics) |
| **Operational Context**<br>操作情境       | Technology described in relation to actual business operations, products, or services<br>技术与实际业务运营、产品或服务相关联 | "开发基于AI的客户服务系统" (Develop AI-based customer service system) |
| **Substantive Description**<br>实质性描述 | Goes beyond buzzwords to describe implementation or application<br>超越流行语，描述实施或应用 | "部署云平台实现数据实时分析" (Deploy cloud platform for real-time data analysis) |

### 3.2 Label as NON-DIGITAL (0), 标记为非数字化相关 (0)

Classify as non-digital when any condition below applies.

当以下任一条件适用时，判定为非数字化相关。

| Condition<br>条件                         | Description<br>描述                                          | Example<br>示例                                              |
| ----------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **No Technology Reference**<br>无技术参考 | No mention of specific digital technologies<br>未提及具体数字技术 | "持续推进数字化转型战略" (Continue advancing digital transformation strategy) |
| **Generic Operations**<br>一般性运营      | Traditional business activities without digital components<br>无数字化成分的传统商业活动 | "优化生产流程降低成本" (Optimize production processes to reduce costs) |
| **Vague Terminology**<br>模糊术语     | Uses terms like "digitalization" without specifying technologies<br>使用"数字化"等术语但未指明具体技术 | "加强信息化建设" (Strengthen informatization construction) |
| **Future Plans Only**<br>仅未来计划       | Expresses intentions without current implementation<br>表达意图但无当前实施 | "未来将探索AI技术应用" (Will explore AI technology applications in the future) |
| **Peripheral Mention**<br>外围提及        | Technology mentioned but not central to sentence meaning<br>技术被提及但非句子核心含义 | "在AI发展背景下扩大市场份额" (Expand market share amid AI development backdrop) |

## 4. Borderline Cases and Decision Rules, 边界案例与判定规则

Analysis of 100,000 annotated sentences reveals five major categories of disagreement. This section provides decision rules derived from actual annotation challenges.

对100,000个标注句子的分析揭示了五大类分歧情况。本节提供基于实际标注挑战的判定规则。

### 4.1 Ambiguous Keywords Requiring Context, 需要情境判断的模糊关键词

**Problem**: Terms like "intelligent" (智能), "automation" (自动化), and "digitalization" (数字化) appear in both digital and non-digital contexts.

**问题**："智能"、"自动化"、"数字化"等术语同时出现在数字化和非数字化情境中。

| Keyword<br>关键词               | Decision Rule<br>判定规则                                    | Digital Example<br>数字化示例                                | Non-Digital Example<br>非数字化示例                        |
| ------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ---------------------------------------------------------- |
| **"数字化"<br>Digitalization**  | Requires specific technology reference<br>需要具体技术参考   | "通过大数据和云计算推进数字化转型" (Advance digital transformation through big data and cloud computing) | "推进数字化转型" (Advance digital transformation)          |
| **"信息化"<br>Informatization** | Generally non-digital unless explicitly linked to modern digital tech<br>通常为非数字化，除非明确关联现代数字技术 | "基于云平台的信息化系统" (Cloud platform-based information system) | "加强信息化建设" (Strengthen informatization construction) |
| **"智能"<br>Intelligent**       | Requires clear link to AI/ML/automation<br>需要明确关联AI/机器学习/自动化 | "基于机器学习的智能推荐系统" (ML-based intelligent recommendation system) | "智能管理" (Intelligent management)                        |
| **"自动化"<br>Automation**      | Traditional mechanical = Non-digital; Digital/intelligent automation = Digital<br>传统机械自动化=非数字化；数字/智能自动化=数字化 | "引入工业机器人实现智能自动化" (Intelligent automation through industrial robots) | "生产线自动化改造" (Production line automation upgrade)    |

**Real Case Example (Disagreement Rate: 44.4%)**: "国家政策的支持为智能装备制造业的发展提供了稳定的发展环境，推动了我国自动化设备产业的快速发展" (National policy support provides stable development environment for intelligent equipment manufacturing and drives rapid development of China's automation equipment industry)

**真实案例（分歧率44.4%）**

- **Correct Label**: 0 (Non-Digital)
- **Rationale**: Mentions "intelligent equipment" and "automation" but describes industry trends and policy environment, not specific digital technology deployment.
- **正确标签**：0（非数字化相关）
- **原因**：提及"智能装备"和"自动化"但描述行业趋势和政策环境，非具体数字技术部署。

### 4.2 Technology Keywords in Non-Operational Context, 非操作情境中的技术关键词

**Problem**: Sentences contain digital technology keywords but discuss market trends, policy environment, or investment opportunities rather than actual implementation.

**问题**：句子包含数字技术关键词但讨论市场趋势、政策环境或投资机会，而非实际实施。

**Rule**: Classify as **Non-Digital** when technology appears in background description, market analysis, or risk discussion without describing company's own deployment.

**规则**：当技术出现在背景描述、市场分析或风险讨论中，未描述公司自身部署时，判定为**非数字化相关**。

**Real Case Examples**:

**真实案例**：

| Sentence<br>句子                                             | Correct Label<br>正确标签 | Rationale<br>原因                                            |
| ------------------------------------------------------------ | ------------------------- | ------------------------------------------------------------ |
| "近两年在5G基础设施建设全面铺开、大数据、人工智能以及智慧城市等信息化加速的大环境下，全球PCB市场规模快速成长" (In recent two years, amid comprehensive 5G infrastructure construction and accelerated informatization in big data, AI, and smart cities, global PCB market scale grew rapidly) | 0                         | Describes market environment and industry trends; mentions digital technologies as background context, not company implementation |
| "在电子板块，伴随下半年半导体行业有所回暖以及人工智能、汽车电子等新兴领域的发展..." (Electronics sector, with semiconductor industry recovery in second half and development of AI, automotive electronics...) | 0                         | Discusses industry development and market conditions; AI mentioned as market trend, not operational technology |
| "1、技术风险公司涉及的云计算、大数据、物联网、生物医疗均属于高科技领域" (1. Technology risks: Company involves cloud computing, big data, IoT, biomedical—all high-tech fields) | 0                         | Risk disclosure statement listing technology areas; does not describe actual deployment or application |


好的，这是基于您的新规则（"将来时"也算数字化）修改后的版本。

关键的改动是：我们不再将"未来计划"视为"非数字化"，而是将其**视为"数字化"的一种**（如果它提到了具体的技术或计划）。"非数字化"的判断标准现在主要集中在陈述是否"过于模糊"或"缺乏实质内容"，而不是看时态。

-----

### 4.3 Future Plans vs. Current Implementation, 未来计划与当前实施

**Problem**: Distinguishing between concrete digital strategies (both current and future) and vague, non-substantive "cheap talk".

**问题**：区分具体的数字化战略（无论当前还是未来）与模糊的、缺乏实质内容的"空谈"。

**Rule**: Classify as <u>***Digital***</u> if the sentence describes a specific digital technology, plan, or activity, regardless of tense (past, present, or future). Classify as <u>***Non-Digital***</u> only if the statement is vague, generic, or lacks specific technological context (e.g., "continuously promote transformation").

**规则**：只要句子描述了**具体**的数字技术、计划或活动，无论其时态是过去、现在还是**将来**，均判定为**数字化相关**。仅当陈述过于模糊、泛泛而谈或缺乏具体技术内涵时（例如"持续推进转型"），才判定为**非数字化相关**。

| Phrasing/Specificity<br>措辞/具体性 | Classification<br>分类 | Example<br>示例 |
| :--- | :--- | :--- |
| Future tense: 将、拟、计划 (will, plan to)<br>（描述具体计划） | Digital (数字化相关) | "未来将探索人工智能技术的应用可能性" (Will explore AI application possibilities in the future)<br>"公司拟建设智慧供应链平台" (The company plans to build a smart supply chain platform) |
| Present/past implementation: 已、正在、通过 (already, currently, through) | Digital (数字化相关) | "已部署云计算平台" (Already deployed cloud platform) |
| Vague continuous action: 持续、不断 (continuously, without specific tech) | Non-Digital (非数字化相关) | "持续推进数字化转型" (Continuously advance digital transformation) |


### 4.4 E-commerce and Online Platforms, 电商与在线平台

**Problem**: Inconsistent classification of e-commerce and online business operations.

**问题**：电商和在线业务运营的分类不一致。

**Rule**: Classify as **Digital** when describing actual online business operations, platforms, or digital channels. Classify as **Non-Digital** when mentioning channel expansion generically without digital specifics.

**规则**：描述实际在线业务运营、平台或数字渠道时判定为**数字化相关**。泛泛提及渠道扩展而无数字化具体内容时判定为**非数字化相关**。

**Real Case Example**: "北方图书城...全面推广投资开店、团购开发、电子商务运营、多种经营等多元化经营模式" (North Book City comprehensively promotes diversified business models including investment store opening, group buying development, e-commerce operations, diversified operations)

**真实案例**

- **Correct Label**: 1 (Digital)
- **Rationale**: Explicitly mentions "e-commerce operations" (电子商务运营) as actual business model, not just generic online presence.
- **正确标签**：1（数字化相关）
- **原因**：明确提及"电子商务运营"作为实际商业模式，非泛泛的在线存在。

## 5. Annotation Process, 标注流程

Follow this systematic process for each sentence to ensure consistency.

对每个句子遵循以下系统化流程以确保一致性。

### Step 1: Initial Screening, 第一步：初步筛查

Read the complete sentence and identify whether any digital technology keywords from Section 2 appear. If no keywords present, immediately label as 0 (Non-Digital). If keywords present, proceed to Step 2.

阅读完整句子，识别是否出现第2节中的任何数字技术关键词。若无关键词，立即标记为0（非数字化相关）。若有关键词，继续第二步。

### Step 2: Semantic (Contextual) Evaluation, 第二步：情境评估

Evaluate three questions in sequence:

依次评估三个问题：

1. Is the technology described in actual operational context (business operations, products, services)?<br>技术是否在实际操作情境中被描述（业务运营、产品、服务）？
2. Does the description go beyond buzzwords to specify implementation or application?<br>描述是否超越流行语，具体说明实施或应用？
3. Does the sentence describe current activities (not just future plans or market background)?<br>句子是否描述当前活动（非仅未来计划或市场背景）？

If YES to all three, label as 1 (Digital). If NO to any, label as 0 (Non-Digital).

若全部为是，标记为1（数字化相关）。若任一为否，标记为0（非数字化相关）。

### Step 3: Borderline Case Check, 第三步：边界案例检查

If uncertain, consult Section 4 decision rules for the specific keyword or situation. Apply the most relevant rule to make final determination.

若不确定，查阅第4节针对特定关键词或情况的判定规则。应用最相关规则做出最终判断。

### Step 4: Quality Verification, 第四步：质量验证

Before finalizing, verify the label satisfies three criteria:

最终确定前，验证标签满足三个标准：

- **Consistency**: Would similar sentences receive similar labels?<br>**一致性**：相似句子是否会获得相似标签？
- **Evidence**: Can you point to specific words/phrases justifying this label?<br>**证据**：能否指出具体词语/短语支持此标签？
- **Objectivity**: Would another annotator likely reach the same conclusion?<br>**客观性**：另一标注者是否可能得出相同结论？


## 6. Common Annotation Errors, 常见标注错误

Analysis of 100,000 annotations reveals systematic error patterns. Avoiding these mistakes improves annotation accuracy.

对100,000个标注的分析揭示了系统性错误模式。避免这些错误可提高标注准确性。

### 6.1 Over-Classification Errors (False Positives), 过度分类错误（假阳性）

These errors occur when non-digital content is incorrectly labeled as digital. The overall false positive rate in validation data is 4.3%.

当非数字化内容被错误标记为数字化时发生这些错误。验证数据中总体假阳性率为4.3%。

| Error Type<br>错误类型                            | Description<br>描述                                          | Prevention Strategy<br>预防策略                            |
| ------------------------------------------------- | ------------------------------------------------------------ | ---------------------------------------------------------- |
| **Accepting Vague Buzzwords**<br>接受模糊流行语   | Labeling "digitalization" (数字化) or "informatization" (信息化) as digital without specific technology | Require explicit technology from Section 2 categories      |
| **Industry Trend Confusion**<br>行业趋势混淆      | Treating market analysis mentioning digital technologies as company implementation | Distinguish background context from operational deployment |
| **Future Intent as Current**<br>将来意图当作当前  | Classifying plans or intentions as actual implementations    | Check for future tense markers (将、拟、计划)              |
| **Peripheral Technology Mention**<br>外围技术提及 | Labeling sentences where technology is background context, not main subject | Verify technology is central to sentence meaning           |

**Example Error**: "深化广告产业链，投资具有排他性广告媒介资源、优秀专业团队、品牌声誉资源的公司，包括媒介资源类广告公司、4A广告公司、数字营销类公司" 

Deepen advertising industry chain, invest in companies with exclusive advertising media resources, excellent professional teams, brand reputation resources, including media resource advertising companies, 4A agencies, digital marketing companies

**Example Error, 示例错误**

- **Incorrect Label**: 1 (both models agreed)
- **Correct Label**: 0
- **Error Reason**: "Digital marketing companies" (数字营销类公司) appears in investment target list, but sentence describes investment strategy, not digital technology deployment.
- **错误标签**：1（两个模型均同意）
- **正确标签**：0
- **错误原因**："数字营销类公司"出现在投资目标列表中，但句子描述投资策略，非数字技术部署。

### 6.2 Under-Classification Errors (False Negatives), 分类不足错误（假阴性）

These errors occur when digital content is incorrectly labeled as non-digital. The overall false negative rate in validation data is 3.9%.

当数字化内容被错误标记为非数字化时发生这些错误。验证数据中总体假阴性率为3.9%。

| Error Type<br>错误类型                                     | Description<br>描述                                          | Prevention Strategy<br>预防策略                              |
| ---------------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **Missing Implicit Technologies**<br>遗漏隐含技术          | Failing to recognize phrases like "online platform" (在线平台) imply internet technology | Recognize implicit technology references in Section 2        |
| **Dismissing Multi-Component Sentences**<br>忽略多成分句子 | Missing digital component when sentence discusses multiple topics | Check all sentence components for digital technologies       |
| **Requiring Excessive Specificity**<br>要求过度具体        | Demanding overly detailed technical descriptions when reasonable evidence exists | Accept clear operational applications even without technical depth |
| **Underweighting E-commerce**<br>低估电商                  | Treating e-commerce and online operations as non-digital     | Classify actual online business operations as digital        |

**Example Error**: "《AI伙伴》课程带领学前的学生体验身边的人工智能应用" (The "AI Companion" course leads preschool students to experience AI applications around them)

**示例错误**

- **Incorrect Label**: 0 (both models agreed)
- **Correct Label**: 1
- **Error Reason**: Explicitly mentions "artificial intelligence applications" (人工智能应用) in educational context—actual implementation of AI technology in curriculum.
- **错误标签**：0（两个模型均同意）
- **正确标签**：1
- **错误原因**：明确提及"人工智能应用"在教育情境中——AI技术在课程中的实际实施。

## 7. Disagreement Resolution, 分歧解决

When annotators disagree on classification, follow this structured resolution process.

当标注者对分类意见不一致时，遵循以下结构化解决流程。

### Resolution Steps, 解决步骤

**Step 1: Joint Review**, **第一步：联合审查**

Both annotators re-read the sentence together without advocacy for initial positions.

两位标注者共同重新阅读句子，不为初始立场辩护。

**Step 2: Explicit Criteria Application**, **第二步：明确标准应用**

Systematically evaluate the sentence against Section 3 classification criteria. Each annotator explains their reasoning using specific criteria.

系统性地根据第3节分类标准评估句子。每位标注者使用具体标准解释推理。

**Step 3: Technology Identification**, **第三步：技术识别**

If digital technology keywords are present, jointly identify which specific technologies from Section 2 appear. If technologies are present, evaluate whether they appear in operational context.

若存在数字技术关键词，共同识别第2节中出现的具体技术。若技术存在，评估是否出现在操作情境中。

**Step 4: Borderline Rule Consultation**, **第四步：边界规则查询**

If disagreement persists, consult Section 4 for relevant borderline case rules. Apply the most appropriate rule based on sentence characteristics.

若分歧持续，查询第4节相关边界案例规则。基于句子特征应用最合适规则。

**Step 5: Consensus Decision**, **第五步：共识决定**

Reach agreement based on guidelines and criteria, not personal preference. If consensus cannot be reached after applying all guidelines, document the case and escalate to senior annotator.

基于指南和标准达成一致，非个人偏好。若应用所有指南后仍无法达成共识，记录案例并提交资深标注者。

### Resolution Principle, 解决原则

Disagreements should be resolved through systematic application of classification criteria and decision rules, not through compromise or voting. The goal is to identify the correct label according to established guidelines, not to reach middle ground between divergent opinions.

分歧应通过系统性应用分类标准和判定规则解决，而非妥协或投票。目标是根据既定指南识别正确标签，而非在不同意见间达成中间立场。

## 8. Validated Example Cases, 验证示例案例

This section presents challenging cases from actual annotation with ground truth labels and detailed rationale. These examples represent the 6.3% of cases where initial model predictions disagreed with final validated labels.

本节展示实际标注中的挑战性案例，附ground truth标签和详细原理。这些示例代表初始模型预测与最终验证标签不一致的6.3%案例。

### 8.1 Digital Technology in Non-Operational Context, 非操作情境中的数字技术

These sentences mention digital technologies but discuss market environment, policy background, or investment opportunities rather than company implementation.

这些句子提及数字技术但讨论市场环境、政策背景或投资机会，而非公司实施。

**Case 1**:

"1、技术风险公司涉及的云计算、大数据、物联网、生物医疗均属于高科技领域"

Translation: "1. Technology risks: The company's involvement in cloud computing, big data, IoT, and biomedical fields are all high-tech areas"

- **Ground Truth**: 0 (Non-Digital)
- **Models' Prediction**: Both labeled 1
- **Rationale**: This is a risk disclosure statement listing technology areas the company operates in. The sentence does not describe actual deployment, application, or operational use of these technologies. It serves as background context in a risk assessment section.
- **正确标签**：0（非数字化相关）
- **模型预测**：两者均标记1
- **原因**：这是风险披露声明，列出公司运营的技术领域。句子未描述这些技术的实际部署、应用或操作使用。在风险评估部分作为背景情境。

**Case 2**:

"近两年在5G基础设施建设全面铺开、大数据、人工智能以及智慧城市等信息化加速的大环境下，全球PCB市场规模快速成长"

Translation: "In recent two years, amid comprehensive 5G infrastructure construction and accelerated informatization in big data, AI, and smart cities, the global PCB market scale grew rapidly"

- **Ground Truth**: 0 (Non-Digital)
- **Models' Prediction**: Both labeled 1
- **Rationale**: Describes macro industry environment and market trends. Digital technologies (5G, big data, AI, smart cities) are mentioned as background factors driving PCB market growth, not as technologies deployed by the company.
- **正确标签**：0（非数字化相关）
- **模型预测**：两者均标记1
- **原因**：描述宏观行业环境和市场趋势。数字技术（5G、大数据、AI、智慧城市）作为推动PCB市场增长的背景因素被提及，而非公司部署的技术。

### 8.2 Vague Digitalization Without Specific Technology, 无具体技术的模糊数字化

These sentences use digitalization-related terms but lack specification of actual technologies.

这些句子使用数字化相关术语但缺乏实际技术的具体说明。

**Case 3**:

"3、以创新技术、创新管理、创新经营模式来提升企业核心竞争力，创建可持续发展、有社会责任的现代化综合型企业集团"

Translation: "3. Enhance core competitiveness through innovative technology, innovative management, innovative business models, creating sustainable, socially responsible modern comprehensive enterprise group"

- **Ground Truth**: 1 (Digital)
- **Models' Prediction**: Both labeled 0
- **Rationale**: Although "innovative technology" is mentioned, this particular case was validated as digital because it appears in a section describing the company's technology modernization initiatives, where "innovative technology" refers to digital technologies discussed in surrounding context. This represents an annotation judgment call based on broader document context.
- **正确标签**：1（数字化相关）
- **模型预测**：两者均标记0
- **原因**：尽管提及"创新技术"，此特定案例被验证为数字化，因其出现在描述公司技术现代化举措的部分，"创新技术"指周围情境中讨论的数字技术。这代表基于更广文档情境的标注判断。

**Note**: This case illustrates that some decisions require consideration of surrounding sentences when the focal sentence itself is ambiguous. However, such context-dependent decisions should be minimized and documented.

**注意**：此案例说明当焦点句子本身模糊时，某些决定需要考虑周围句子。然而，这类情境依赖决定应尽量减少并记录。

### 8.3 E-commerce and Online Operations, 电商与在线运营

Actual online business operations should be classified as digital.

实际在线业务运营应判定为数字化相关。

**Case 4**:

"北方图书城以长期积累形成的盈利模式快速拓展连锁市场，在省内新开7家连锁店...全面推广投资开店、团购开发、电子商务运营、多种经营等多元化经营模式"

Translation: "North Book City rapidly expands chain market with long-accumulated profit model, opened 7 new chain stores in province...comprehensively promotes diversified business models including investment store opening, group buying development, e-commerce operations, diversified operations"

- **Ground Truth**: 1 (Digital)
- **Models' Prediction**: Both labeled 0
- **Rationale**: Explicitly mentions "e-commerce operations" (电子商务运营) as an actual business model being implemented, not merely a future plan or market trend. E-commerce represents digital channel deployment.
- **正确标签**：1（数字化相关）
- **模型预测**：两者均标记0
- **原因**：明确提及"电子商务运营"作为正在实施的实际商业模式，非仅未来计划或市场趋势。电商代表数字渠道部署。

### 8.4 Intelligent Automation in Production, 生产中的智能自动化

Distinguishing traditional automation from intelligent/digital automation.

区分传统自动化与智能/数字自动化。

**Case 5**:

"（2）高性能球墨铸管DN300-1000智能自动化生产线升级由于工艺技术与规划设计升级影响工期，导致未按计划完工"

Translation: "(2) High-performance ductile iron pipe DN300-1000 intelligent automation production line upgrade—due to process technology and planning design upgrades affecting schedule, did not complete as planned"

- **Ground Truth**: 1 (Digital)
- **Models' Prediction**: Both labeled 0
- **Rationale**: "Intelligent automation production line" (智能自动化生产线) refers to digitally-controlled, intelligent manufacturing systems, not traditional mechanical automation. The "intelligent" qualifier indicates digital control systems.
- **正确标签**：1（数字化相关）
- **模型预测**：两者均标记0
- **原因**："智能自动化生产线"指数字控制的智能制造系统，非传统机械自动化。"智能"修饰语表明数字控制系统。

### 8.5 Data Analysis vs. Simple Data Storage, 数据分析与简单数据存储

Distinguishing big data analytics from traditional data management.

区分大数据分析与传统数据管理。

**Case 6**:

"政务舆情主要帮助政府单位及时了解公众对政府的重大政策、重要决策部署、政务工作的评价、社会公共事件的意见、情绪与观点等，进行网络政务舆情监测，帮助用户有效监测舆情态势"

Translation: "Government public opinion mainly helps government units timely understand public evaluation of major policies, important decision deployments, government work, opinions, emotions and views on social public events, conduct network government public opinion monitoring, help users effectively monitor public opinion situation"

- **Ground Truth**: 1 (Digital)
- **Models' Prediction**: Both labeled 0
- **Rationale**: "Network government public opinion monitoring" (网络政务舆情监测) describes digital monitoring and analysis of online public opinion, which involves web data collection and sentiment analysis technologies. This represents operational deployment of digital monitoring systems.
- **正确标签**：1（数字化相关）
- **模型预测**：两者均标记0
- **原因**："网络政务舆情监测"描述对在线舆情的数字监测和分析，涉及网络数据收集和情感分析技术。这代表数字监测系统的操作部署。

### 8.6 Technology Mentioned in Risk Disclosure, 风险披露中提及的技术

Risk disclosures mentioning potential impact of technologies are non-digital unless describing company's actual technology deployment.

风险披露中提及技术潜在影响为非数字化，除非描述公司实际技术部署。

**Case 7**:

"如果国家产业规划发生调整或国家宏观经济政策发生重大变化，从而导致政府基础设施投资缩减，则轨道交通行业势必将会受到影响，从而缩减对轨道交通智能化系统的需求"

Translation: "If national industrial planning adjusts or national macroeconomic policies undergo major changes, leading to reduced government infrastructure investment, the rail transit industry will inevitably be affected, thereby reducing demand for rail transit intelligent systems"

- **Ground Truth**: 0 (Non-Digital)
- **Models' Prediction**: Both labeled 1
- **Rationale**: This is a risk disclosure describing potential market demand reduction. Although "rail transit intelligent systems" (轨道交通智能化系统) is mentioned, the sentence discusses market risk, not the company's deployment of intelligent systems.
- **正确标签**：0（非数字化相关）
- **模型预测**：两者均标记1
- **原因**：这是描述潜在市场需求下降的风险披露。尽管提及"轨道交通智能化系统"，句子讨论市场风险，非公司智能系统部署。