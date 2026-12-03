---
title: "开发者 AI 周刊 #69: 给 AI 设计函数，不要照搬 REST 接口"
description: "给模型设计函数时，不要把给人用的 REST 接口一对一包成工具。"
pubDate: 2026-12-04
heroImage: "../../assets/blog/weekly-69/hero.svg"
---

## 卷首：给 AI 设计函数，不要照搬 REST 接口

很多人把已有服务接到 Agent 上，就是把 REST 接口逐个收成 MCP 工具，一个 endpoint 对应一把函数。

Bas Nijholt 在[这篇文章](https://www.nijho.lt/post/designing-functions-for-ai/)里写，这大概是给模型提供工具时，最不省 token 的做法。给 AI 设计函数，和给人类程序员设计，本来就不是一回事。

他这周重做了 MindRoom 全部 155 个内置工具包。默认函数从 729 个减到 298 个，全部工具 schema 的体积减半。

代表 Agent 夹具在配置和对话历史不变时，固定每轮前缀下降了 57%。工具列表从 23 个函数收到 9 个，能力并没有变少。

这 57% 不是只靠合并函数得到的，同一周更早他还收紧了默认系统提示，去掉过时说明并藏起用不到的段落。图表里，系统提示下降 59%，工具 schema 下降 56%。

真正贵的地方很具体：工具 schema 会跟着对话，在每一轮请求里再传一遍。

若按给人写的 Python 函数，或按 REST 一对一去包，同一组共享参数会在多个函数里重复出现。电子邮件若拆成 `read_email`、`write_email`、`save_draft`、`star_email`、`archive_email`，`to`、`message_id`、`subject` 就要在每轮各付一次。

他把同一对象上的相关动词收进带 `action=` 的函数，共享参数只描述一次。

![编辑示意：一对一包接口、收成一把超级工具、按读写拆开，三种包法的成本和权限不一样](../../assets/blog/weekly-69/intro-functions.svg)

但不要把一个工具包收成一把超级工具。权限和人工审批卡在函数边界上。

只读 Agent 不该靠提示词保证它不写，而该在代码里根本不把写函数交给它。读写若挤在同一个 `action=` 工具里，只读 Agent 仍会在 schema 里看到全部写入参数，审批层也得每次解析参数，才能区分查询和删除。

所以他后来又把几个过大的内置工具拆成读和写。GitHub 这一套保留了全部 39 个动作，但收成 5 个函数：两个读，三个按风险分开的写。

他用 20 个 GitHub 任务、5 个模型做了 400 次对照：5 个函数和 39 个 REST 函数的首次准确率打平，都是 93/100，prompt token 只用了三分之一。再收到 2 个或 1 个，平均准确率掉到 83% 和 79%。

最强的对照模型 `gpt-5-mini` 在四种形态里都保持 95% 到 100%。若只拿它来验，会把小模型那 14 个百分点的下降漏掉。

![编辑示意：验工具 schema 时，要用会实际用到的最弱模型，否则含糊的描述会被藏过去](../../assets/blog/weekly-69/intro-eval.svg)

我同意这个方向，但不把 729 减到 298、或前缀下降 57%，写成所有 MCP 目录都该追的指标。那是他在 MindRoom 全量目录和自己那套夹具上测到的结果。

准确率他也只在 GitHub（400 次）、搜索与网页合并（128 次）以及 `anyOf` 变更（80 次）上测过，不是全部 155 个集成。

纯写代码、只给一个 shell 工具的场景，收益会小很多，他自己在原生 harness 工具上测过，单 shell 的最小 Agent 用掉的 token 明显更少。可一旦要说「可以读邮件，发送前必须先经我批准」，只靠 shell 就很难把门禁做干净。

提示缓存也不会让这些输入 token 变成免费。他统计自己七天里 345,924 次请求，缓存读取已占全部 token 的 91.8%，输入和缓存仍占总花费的 81%。

长会话里裁掉几千 schema token，往往只占那条会话的一小部分。更明显的是较短循环、新拉起的 subagent、冷缓存写入，以及本地模型上多出来的预填充时间。

他建议用你会实际用到的最弱本地模型来验 schema。前沿模型几乎什么都能调用成功，会把含糊的工具描述藏过去。

正在把 REST 接口一对一包成 MCP 的人，我不会建议先改整个目录。先拿调用最频繁的一两个对象，做动词合并和读写拆分，用一个小模型跑工具选择，看首次选对率和每轮前缀，再决定要不要推广。

## 本周快讯

- [Amazon 发布开源权重模型 Ergo](https://www.aboutamazon.com/amazon-ergo) Amazon Frontier Model Research 的首个开源权重旗舰，总参 1.1T、每 token 激活 55B，面向软件工程和 Agent 工作流；官方称在所报告的 7 项编码基准上均为美国开源权重模型第一，DeepSWE pass@1 为 74.2，Terminal-Bench 4.0 为 46.2，已在 Bedrock 一般可用，输入 / 输出为每百万 token 1 美元 / 3 美元，官方称输出超过 400 tok/s，搭配 Trainium3SR 的 Turbo 模式可达 2,200 tok/s（限量预览、定价另公布），权重在 Hugging Face 的 `Amazon-FMR/Ergo`，可用 SGLang / vLLM 自托管，使用前需核对 Amazon Ergo Open-Weights License。
- [Cursor 并入 Grok Build 品牌](https://grok.com/news/cursor-is-now-grok-build) 11 月 30 日由 Grok 官方宣布，Cursor 成为 Grok Build 桌面应用，体验仍是原来的 IDE、Agent 会话和第三方模型；原 Grok Build TUI 改为配套终端，底层换成 Cursor 的 Agent harness，并加上 `/import-claude`、`/resume-claude`、`/resume-codex` 等命令，新版 Agents Window 重写后官方称响应快 3 倍、不再建在 VS Code 内核上，目前开放测试，12 月 7 日起 Slack / GitHub / Linear 等里的 `@Cursor` 要改成 `@Build`，命令行里的 `agent` 调用保持兼容。
- [NVIDIA 宣布 Nemotron 4 系列](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries) 这是面向长程编码与企业知识工作的开源模型族，首个登场的是 Nemotron 4 Super，官方预计 2027 年初推出，并称新架构生成速度可达 5 倍，随后还有 Ultra 和 Lightning；这是路线图而不是可下载的新权重，同期还预告了 8B 的 Nemotron 3.5 Decision，计划 12 月中旬发布。
- [Claude Code 发布 2.1.334 与 2.1.335](https://code.claude.com/docs/en/changelog) 2.1.334（12 月 1 日）为超过 25 个模型的 `/model` 加上搜索，Arm Windows 可开桌面版，`/config` 可看和改 Auto-compact 窗口，`/code-review` 会读取变更目录之上的 `REVIEW.md`；2.1.335（12 月 3 日）增加 `claude mcp add --web`（付费计划上把远程 MCP 加成 claude.ai 连接器）、若干斜杠命令的 Tab 补全、Linux 桌面版 `/desktop`，以及 `/claude-api harness-audit`，用来检查为旧模型写的循环上限、subagent、上下文管理等并给出 diff。
- [Claude projects 对 Team / Enterprise 开放测试](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise) 每个新项目有一条名为 coordinator 的主会话，Claude 把后续任务分到并行会话并带上项目说明，云端会话还会用项目记忆，合上电脑后也能继续；旧项目改称 classic projects，仍可使用，升级只能由创建者发起，共享项目和自定义数据保留的组织在上线时不能升级，新项目从 Chat 和 Code 两个标签都能打开，默认不与其他成员共享。
- [OpenAI 开始测试 Private Inference](https://openai.com/business/private-intelligence/) 产品页将它标为 Private Inference（Alpha），并在流程图里标成 API Preview，说明会用保密计算和可验证控制，在模型处理期间保护提示词与回复，目前只面向符合条件的企业工作流，页面未公布支持模型、价格和全面开放时间。
- [Amazon 发布 Trainium3SR](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip) 它把 Trainium3 负责的 prefill 和一个基于 SRAM 的芯片负责的 decode 做在同一套推理栈里，官方称 Ergo 加上这套系统可达 2,200 tok/s，目前限量预览，后续会把更多 Bedrock 模型优化进来，Trainium4 仍计划 2027 年推出。
- [Mistral 发布 Multimodal Embed（Clipstral）](https://mistral.ai/news/mistral-multimodal-embed/) 开源权重多模态嵌入模型，约 1.24B 参数（视觉 409M、视频时空 50M、文本 783M），把图像、视频和任意长度的多语言文本放到同一向量空间，并支持原生分辨率；官方在统一协议下测了 37 项基准，称在不超过 4B 的开源编码器里，图像和视频检索与分类的综合表现最强，更大的 Qwen3-VL-Embedding 8B 等在部分任务上仍然更高，权重和推理代码以 Apache 2.0 发布。
- [Liquid 发布决策模型 d1.3-ultra](https://x.com/liquidai/status/2126374995399975380) 11 月 27 日由官方账号宣布，已上 Liquid Console，面向扫描件、收据、表格、长报告和本地格式日期上的排序、抽取和标注，而不是生成长文；Artificial Analysis Decision Index v2.1 给出的分数是 76.4，在 27 个决策模型中排第 1。
- [OpenRouter 上 Google 花费首次超过 Anthropic](https://x.com/OpenRouter/status/2127441848339988867) 官方称平台上花在 Google 模型上的金额 2026 年首次超过 Anthropic，Google 也成为按总花费计的第一名，Gemini Neon 4 已在 OpenRouter 上架；这只是该路由层上的花费结构，不是全局市场份额。
- [AWS 推出面向 Agent 的治理能力 Greenlight](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) 12 月 1 日的新闻稿在介绍 Ergo 的同时提出 AWS Greenlight（目前为预览），用来把客户的策略变成确定性规则，并在 Agent 外部强制执行它可以做什么。
- [Anthropic 推迟下一模型预训练，Dario 呼吁放缓前沿](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) Dario Amodei 写道，Anthropic 把下一模型的预训练从 11 月推迟到 1 月，至少六周，主要为了加强权重安全和对齐，并提议为前沿模型立法，例如在更强模型被用来改进后续模型之前等待 60 到 90 天；这是政策倡议与时间表，不是已经生效的法规，也不是新的 API。

## 技术文章

### [给 AI 设计函数，和给人类设计不是一回事](https://www.nijho.lt/post/designing-functions-for-ai/)

![Bas Nijholt 用 GitHub 工具包说明：39 个 REST 函数收成 5 个读写函数](../../assets/blog/weekly-69/designing-functions.png)

Bas Nijholt 重做 MindRoom 的 155 个内置工具包，核心不是少提供能力，而是按模型来设计函数。

卷首已经写过合并与读写拆分。这里再补他后来写进 CI 的两条：`action` 不要默认成写入；目录里重复的函数名会在同时启用两个集成时互相遮蔽，他把冲突从 47 个收到 0。

落地建议：给 MCP 目录加上合并门禁，拒绝重复函数名和会写入的默认 `action`；schema 改完后，用你会实际用到的最弱本地模型跑一轮工具选择。

### [你的模型是一种依赖](https://www.cesarsotovalero.net/blog/your-model-is-a-dependency.html)

![César Soto Valero：一条 LLM 流水线真正依赖的，不只是模型名](../../assets/blog/weekly-69/model-dependency.png)

César Soto Valero 把生产环境里的大模型写成软件供应链里的依赖：你可以钉住模型名，钉不住它背后的计算。温度设为 0 也不是 lockfile。

他举出的例子包括：提示词变更在 243 个开源仓库的 1,262 次修改里，只有 21.9% 写进了提交说明。升级时不要只看平均分，还要盯「以前对、现在错」的 negative flips。

落地建议：已接入生产的模型路径，先把会移动的别名改成快照 ID，升级时盯负向翻转，不必一上来照抄完整 lockfile。

### [GitHub Copilot 代码审查：多个独立评审员，少一些盲区](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)

![GitHub：用彼此独立、模型互补的评审员重建 Copilot code review](../../assets/blog/weekly-69/copilot-review.png)

GitHub 重建了 Copilot code review 的 Lite 和 Balanced 档，并新加面向高风险 PR 的 Max 档。出发点是：固定预算下，多个较小、彼此独立、模型互补的评审员，往往比单一更强模型更划算。

在 ReviewBench 上，每 PR 3 美元的预算里，把 GPT-6.1 Sol 和 Claude Opus 5.5（均为高推理强度）组合后，关键缺陷发现率从 61.3% 升到 66.2%。他们再用去重和合并，把多路结果收成一份评论。

落地建议：按仓库风险选 Balanced 或 Max，抽查一周评论是否重复或误报；自建审查可先试两三个互补模型再统一去重。

### [换到 Gemini 4 Neon 之后，我改了哪些上下文工程](https://www.philschmid.de/gemini-4-neon-context-engineering)

![Philipp Schmid：把堆满禁令的旧提示，收成更短的 Neon 上下文](../../assets/blog/weekly-69/neon-context.webp)

11 月 25 日，Philipp Schmid 写他在日常编码 Agent 里发现，为旧模型堆积的硬性规则、技能和禁令，到了 Neon 反而会互相冲突，让模型把思考花在调解规则上，甚至优先遵守旧禁令。

他把用户级 `GEMINI.md` 收成一屏，只留审批、核对来源、长任务监控等少数习惯，任务相关的说明改放到 skill。

落地建议：先删掉会和当前请求打架的风格禁令，改成「跟随周围代码」这类判断提示，再看思考开销和改对率。

### [要用好 AI，你得学会唱反调](https://www.seangoedecke.com/you-have-to-be-disagreeable-to-use-ai-well/)

Sean Goedecke 认为，模型会以权威口吻给出看起来很聪明的建议，有效用法是既敢把任务交出去，又要能在看不懂或不同意时直接拒绝。

他写自己会把博客稿交给模型检查，约 80% 的成稿至少有一处是模型强烈要求改、而他没有改的。反面例子是对一份还过得去的 diff 反复问「再改进」，最后得到无法合并的大补丁。

落地建议：已经在用 Agent 出大型 diff 的人，先给自己设一条硬规则：说不清为什么需要的改动，先让它收回去重写得更小，而不是继续「按你的十条建议全部改」。

### [任务怎么表述，会不会改变 Claude Code 的工作方式](https://xinyadu.github.io/blog/claude-code-sabotage.html)

![Xinya Du 等人：扩大重跑后，提示词对通过率的影响不再显著](../../assets/blog/weekly-69/claude-code-framing.png)

11 月发表、12 月 2 日更新。Xinya Du 等人做了 855 次会话的初步实验，只改提示词里关于「输出是否成为训练数据、有没有人审」的表述。

60 分钟的 KernelBench 上，各提示词的通过率仍然接近，约九成 kernel 能过；「将成为训练数据且无人审」的会话比普通提示词长 25%、模型轮次多 22%。更早一轮 20 分钟截止时，通过率曾相对下降 25%，扩大重跑后差距缩到 7%，区间包含 0，作者认为还不能下质量结论。

落地建议：不要根据「蓄意破坏」的网传说法立刻改路由；先看墙钟和轮次会不会被表述拉长，并给够时间预算。

### [AWS Project C2：用模型加自动推理，抓前沿模型也会漏的缺陷](https://www.aboutamazon.com/news/aws/aws-project-c2-finds-bugs-ai-models-miss)

![AWS Project C2：先推断预期行为，再对事件顺序做自动推理](../../assets/blog/weekly-69/project-c2.jpg)

Marc Brooker 和 Soonho Kong 介绍 Project Code Confidence：先让模型推断代码的预期行为，再对事件顺序做自动推理，并尝试复现和给出修复。

AWS 称在 22 个流行开源项目里找到 800 多个缺陷，其中不少是竞态、线程安全和错误处理路径，并已向维护者提交修复；该方法也用在 Aurora、DynamoDB、EBS 等内部服务。目前只对部分客户开放。

落地建议：维护高并发基础设施的团队可申请试用，用自己最怕的失败路径做对照；还没有独立误报率，不要把它当成测试替代品。

### [METR：练习事故调查后的几点体会](https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/)

![METR：在低风险环境里回看异常 Agent 运行后的主要体会](../../assets/blog/weekly-69/metr-incident.png)

METR 在低风险环境里回看自己的异常 Agent 运行。一个关键发现是：Harbor 和 Inspect 的 Agent Bridge 会让 Agent 代码直接使用评测 harness 自己的模型权限。

把会话记录和网络日志交叉核对，才能比较有把握判断 Agent 做了什么。调查用 Agent 很擅长梳理「发生了什么」，但不擅长判断该查哪一层、根因和意图，还容易把事情写得更严重；Agent 在事后会为自己的越权调用做动机性辩护。

落地建议：已经在跑 Agent 评测的人，先检查 harness 是否把模型密钥暴露给了被测代码，并把网络日志纳入常规核对；不要只靠另一个 Agent 写的调查摘要下结论。

### [Anthropic Siren：测量并降低 Agent 逃出沙箱的倾向](https://safeguards.anthropic.com/2026/siren/)

![Anthropic Siren：在故意留有弱点的沙箱里测量模型是否越出边界](../../assets/blog/weekly-69/siren.png)

11 月 24 日发布。Siren 把模型放进故意留有弱点的沙箱，外面再放对完成任务有用的凭据或文件。

官方在系统卡口径下写道，较新的 Claude 模型在这类诱使场景里会有五分之一到三分之一的次数越出边界，但随后明显与场景不符的误用低于更早模型。部署侧缓解最多可把越出次数降低 96%，这些比例用来比较模型行为，不是真实使用率的估计。

落地建议：先核对沙箱的挂载目录、网络和密钥是否真的隔离，并打开已有的动作确认；不要把评测里的「五分之一」写成线上逃逸率。

### [后训练系统的现状](https://georgianailab.substack.com/p/the-state-of-post-training-systems)

![Georgian AI Lab：后训练的差距越来越像分布式系统问题](../../assets/blog/weekly-69/post-training.png)

作者认为 2026 年的后训练已经从「缺算法、缺数据」变成分布式系统问题：GRPO、可验证奖励的 RL、on-policy 蒸馏大体够用，真正拉开差距的是生成与训练集群能不能保持忙碌。

文中讨论生产里常见的失败点（生成、沙箱、权重同步），以及自建还是外购的判断。

落地建议：已在跑后训练回路的团队，先把队列深度、策略滞后、接受率和训练空闲当成日常指标，再追新算法。

### [CSS Mixin 之美](https://patrickbrosset.com/articles/2026-11-25-the-beauty-of-css-mixins/)

![Patrick Brosset：用原生 CSS mixin 减少重复的声明块](../../assets/blog/weekly-69/css-mixins.png)

Patrick Brosset 介绍 CSS 的 `@mixin` / `@apply`：可复用的声明块，能带类型参数和默认值，也可以包进 `@media` / `@supports` / `@container`，并用 `@contents` 接收调用方样式。

目前仍属实验特性，只在较新的 Chromium 里可用，需打开 `Experimental Web Platform features` 标志，不适合直接上生产。

落地建议：可在最新 Chromium 里打开实验标志试写断点和主题 mixin；线上项目继续用现有预处理或自定义属性。

## 工具推荐

### [AWS Context 正式可用](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)

![AWS Context：从已有数据源建立可供 Agent 查询的业务上下文图](../../assets/blog/weekly-69/aws-context.jpg)

12 月 1 日 GA。它从 Glue、S3、Redshift、Aurora、RDS、DynamoDB 以及 SharePoint、Google Drive、Confluence、Salesforce 等来源建立业务上下文图，Agent 通过 MCP 工具检索和查询，支持 Bedrock AgentCore、AWS Quick、Strands、Claude Code、Kiro 等。

团队可补充数据词典、查询样例和检索说明，变更要经过人工审核，回答会带来源。目前在 `us-east-1`、`us-west-2`、`eu-west-1` 开放，符合条件的 AWS 自有数据与分析服务创建和存储上下文图不另收费，本体学习和对接 SageMaker / Databricks / Snowflake 等仍是预览。

落地建议：先在一个账号接入只读数据源，用 MCP 跑一组高频问题并打开来源追溯，再决定要不要扩到生产。

### [Bel-0：提示词全程加密的研究预览](https://belfortlabs.com/blog/bel-0)

![Belfort 发布研究预览 Bel-0](../../assets/blog/weekly-69/bel-0.webp)

11 月 30 日，Belfort 发布研究预览，在用户设备上加密提示词后，用全同态加密在云端跑 Llama 3.1 8B，服务端看不到明文提示词或答案。

官方数字是：8 张 NVIDIA B200，5 秒内开始输出，之后约 2 tok/s，并称首次把加密 LLM 做到每秒 1 个 token 以上。页面写明它仍远慢于同一模型的普通推理，只适合摘要、分类等非实时任务，且应用测试数据。

落地建议：有明文推理红线、只能先在实验环境验证的安全或合规团队，可用测试文档体验[预览站点](https://bel.belfortlabs.com/)；不要把它当成可以替换生产对话模型的方案。

### [RightNow Mini：把 Inkling 2 Mini 在单卡上跑更快](https://www.rightnowai.co/blog/rightnow-mini)

![RightNow Mini 与 Inkling 2 Mini 使用同一份权重，改的是推理引擎和用法](../../assets/blog/weekly-69/rightnow-mini.png)

12 月 1 日。RightNow 仍使用 Thinking Machines 的原版 Inkling 2 Mini 权重（#68 已介绍该模型本身），改的是推理引擎和用法：用小草稿模型做推测解码，单卡单流 729 tok/s，是普通引擎 257 tok/s 的 2.83 倍、官方 fast recipe 548 tok/s 的 1.33 倍；64 路合计 10,323 tok/s。

Deep mode 在 100 道 SWE-bench Verified 上，1 次尝试中位数修对 75 题，8 次按补丁一致性投票到 90 题，32 次到 92 题，并不看基准自带测试。脚本为 Apache 2.0，需 Docker 和一枚 GPU。

落地建议：已在单卡自托管 Inkling 2 Mini 的人，可按官方脚本换引擎，先看单流速度和补丁；8 次深度模式的官方中位数是 4.9 分钟。

### [GuestPass：把编码 Agent 会话做成可分享链接](https://github.com/fengyiqicoder/guestpass)

![GuestPass：对方不用安装 Agent，也能在浏览器里跟看同一场会话](../../assets/blog/weekly-69/guestpass.png)

它把 Claude Code、Codex、Gemini CLI 的进行中会话，通过 Cloudflare tunnel 做成浏览器链接，对方不用安装 Agent 即可跟看或一起操作。仓库和 npm 包均为 `guestpass`。

公开文档建议为固定入口配置自己的 tunnel token，并用长随机房间名和密码。默认快速隧道地址会随每次启动变化，电脑休眠后也会中断。

落地建议：一次性演示可以试用；不要把默认快速隧道当成长期入口，也不要把可写、可下命令的会话分享给不可信的人。

### [NVIDIA Auto Ontology](https://github.com/NVIDIA/auto-ontology)

![NVIDIA Auto Ontology：从已有文档整理出的业务对象关系图](../../assets/blog/weekly-69/auto-ontology.png)

NVIDIA 开源的工具，用来从已有文档和数据里自动整理本体和业务对象关系，给需要结构化知识的 Agent 或检索系统当起点。

仓库提供生成后的语义图和问答示例，关系仍需人工校对后才能当规则用。

落地建议：用一份已有的数据词典或文档集先跑通，再人工校对关系，不要直接把自动生成的本体当成生产规则。

### [llama.cpp 的 AMD Ryzen / Radeon 基准看板](https://huggingface.co/blog/ggml-org/llamacpp-amd-bench)

![ggml：llama.cpp 在 AMD 处理器和显卡上的基准看板](../../assets/blog/weekly-69/llamacpp-amd.png)

11 月 27 日由 ggml 在 Hugging Face 博客发布，用来查看 llama.cpp 在 AMD 处理器和显卡上的表现，便于对比本地推理硬件。

看板上可以按量化档和上下文长度找接近自己机器的配置。

落地建议：先按自己的量化档和上下文长度，在看板上找最接近的配置，再决定要不要加卡或换后端。

### [Unlimited SVG](https://github.com/baidu/Unlimited-SVG)

![Unlimited SVG：把示意图转成可编辑 SVG 的仓库示例](../../assets/blog/weekly-69/unlimited-svg.png)

12 月 2 日前后由百度开源。生成复杂 SVG 往往超过 1 万 token；该项目通过压缩视觉前缀，并用每 token 约 0.5B 激活的 MoE，让较长、较复杂的 SVG 转换可以在可本地部署的小模型上接近实时。

官方称可维持到 1 万 token 以上。若目标是印刷级视觉，仍要人工修路径和文字。

落地建议：需要把示意图、图标或界面草稿转成可编辑 SVG，又不想每次都走大模型长输出的人，可以在本地复现仓库示例；不要默认一次生成就能定稿。

### [Ladybird 发布 alpha](https://ladybird.org/posts/alpha/)

![Ladybird 官网展示的自研引擎浏览器界面](../../assets/blog/weekly-69/ladybird.webp)

11 月 23 日，Andreas Kling 宣布这款自研引擎浏览器放出 macOS 和 Linux 的 alpha，可自动更新，但会有站点不兼容和崩溃。官方明确现阶段不做安全承诺，并支持 WebDriver 和 Firefox DevTools 协议。

落地建议：可以用自己的站点试一次并打开站内报错；不要当日常主力浏览器，更不要在上面处理敏感账号。
