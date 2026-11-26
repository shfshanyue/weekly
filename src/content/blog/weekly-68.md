---
title: "开发者 AI 周刊 #68: 并行十几条会话，难的是可见性"
description: "日常并行十几条会话时，难的是看清哪一条在等你，以及自己还能记清每条在干什么。"
pubDate: 2026-11-27
heroImage: "../../assets/blog/weekly-68/hero.svg"
---

## 卷首：并行十几条会话，难的是可见性

以前开几个终端窗口，就能跟着几个 Agent 轮转。任务还以分钟计的时候，转一圈回来，总有一份结果等着看。

任务变长以后，这个办法就不灵了。Bas Nijholt 在[这篇文章](https://www.nijho.lt/post/orchestrating-orchestrators/)里写，他交给 Agent 的单个任务，已经能自己跑一小时，甚至一天以上。

日常他能舒适地并行 15 个会话，状态好时最多到 40 个，每个下面还有若干 subagent。

再早一些，他是在终端里编排 agent，高峰时大概 30 个窗口或窗格。三十个窗格看起来都差不多，要知道某一格在干什么，只能点进去读。

现在他编排的是 orchestrator。单个任务能自己跑很久，会话数量才会顶到十几、甚至四十，看得见哪一条在等他，才成了主问题。

难的已经不是把这些会话开起来。他写得很直接：知道哪一条在等你，只是前提；真正难的，是自己脑子里还记不记得每条会话在干什么，才能干净地切过去。

累的时候，记不住那么多条。状态好的时候，只要界面把状态摊开，他仍能很快切换。

![编辑示意：把并行会话按是否在等你、是否还在跑来分组，先看清状态再切换](../../assets/blog/weekly-68/intro-visibility.svg)

我同意这个判断，但不把 15 或 40 当成该追的数字。那是他个人在状态好时能跟上的吞吐量，不是一条已经证明的工程定律，也不该直接写成团队指标。

看不见哪一条在等你，并行只会把打断推迟到更糟的时候。

他用 MindRoom 把会话做成卡片，分成 Needs you、Working、Later 和 Done。不必用同一套工具，但得有同等清晰的状态：哪一条在等你拍板，哪一条还在跑，哪一条可以先放下。

卡片上还要能一眼看出这条在做什么，否则分类只解决了“找哪一条”，没解决“切过去时还记不记得”。

如果已经并行到四五条以上，却要靠翻窗口、读滚动日志，才能判断谁在等你，我会先停在这个数量上，把可见性补上，再考虑加会话。先让自己在切换时说得出每条会话在干什么，这样的并行才有意义。

## 本周快讯

- [GLM-5.4 发布](https://z.ai/blog/glm-5.4) 这是智谱第一个 Loop Transformer 旗舰，把 GLM-5 基座中 28 层做两轮循环，已上 GLM Coding Plan 和 ZCode，API 尚未推出，权重计划在安全加固后开源。
- [Cognition 发布 SWE-2.1](https://cognition.com/blog/swe-2-1) 仍在 Kimi K3 上做纯强化学习，Terminal-Bench 4.1 从 24.2 升到 50.0，FrontierCode 2.0 从 24.1 升到 41.3，仍低于官方列出的 Gemini 4 Neon、GPT-6.2 Sol 和 Claude Opus 5.5。
- [Thinking Machines 发布 Inkling 2 Mini](https://thinkingmachines.ai/news/inkling-2-mini/) 开源权重循环 Transformer，总参 26.4B、每 token 激活 3.4B，显存约 20GB，官方称在 DeepSWE v1.1 和 Vals Index v2.2 上领先所有 100B 以下开源权重模型。
- [腾讯开源 Hy4 完整权重](https://huggingface.co/tencent/Hy4) 语言主干 770B 总参、每 token 激活 49B，上下文 100 万，并内置 3.3B 的 DFly2 投机解码草稿模块，使用前需核对 Tencent Hy License。
- [MCP 技能、Tasks 与 Elicitation 进入 Claude](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) MCP 服务器可随工具发布 skill，Tasks 和 Elicitation 已对 Pro、Max、Ultra 一般可用；同期 Claude Code 2.1.332 把来自 MCP 服务器的 skills（beta）写入 changelog。
- [Baseten 发布 bison-1 与 groundhog-1](https://www.baseten.co/blog/meet-bison-1-and-groundhog-1/) 两者都以 Gemma 4 为骨干、上下文 128k，bison-1（31B）在 Artificial Analysis Decision Index v2.1 上得分 76，API 价为每百万 token 0.10 美元，更小的 groundhog-1 为 0.035 美元。
- [PrismML 发布 Ternary Bonsai 2.5 27B](https://prismml.com/news/bonsai-2-5-27b) 体积仍为 5.9GB，SWE-bench Verified 从 Bonsai 2 的 60.8 升到 75.6，官方测得 RTX 4090 上为 204 tok/s，权重为 Apache 2.0。
- [AWS：Cairn Agent 在几乎无人值守下发现并利用 0-day](https://aws.amazon.com/blogs/security/chinese-nexus-actors-cairn-ai-agents-found-a-zero-day-on-their-own/) Amazon Threat Intelligence 披露，Agent 在一套开源医学影像应用上约 11 分钟内完成从 API 摸底到任意文件写入，后续会话拿到 root shell。
- [Gemini 应用在 Mac 上开放 computer use](https://blog.google/innovation-and-ai/products/gemini-app/computer-use-mac/) 目前面向美国、英语，要求 Apple Silicon 与 macOS Sequoia 15.0 以上，个人账号需年满 18 岁且为 Google AI Plus、Pro 或 Ultra。
- [OpenAI：GPT-6 只用推理和代码就能设计蛋白质](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/) 官方称不必调用专用生物模型也能设计新蛋白质，部分设计已在实验室确认有效，但筛选候选仍依赖专业工具。
- [Lean 社区确认黎曼猜想证明通过形式化验证](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) Levent Alpöge 发布约 1,700 万行 Lean 证明库，社区声明它只依赖 Mathlib，并满足 Xenaproject 的四条标准，解释新想法的工作还在后面。

## 技术文章

### [现在编排的是 orchestrator](https://www.nijho.lt/post/orchestrating-orchestrators/)

![Bas Nijholt 的 MindRoom 会话卡片，按 Needs you 和 Working 分组](../../assets/blog/weekly-68/nijholt-orchestrators.png)

Bas Nijholt 写他现在编排的是 orchestrator：每个会话里只跟一个父级 Agent 说话，具体改动和复查交给多个 subagent。

四十个会话很容易变成上百个正在运行的 Agent。父级 Agent 带着他的技能和工作习惯，subagent 用更短的系统提示，只做一件有边界的事。

落地建议：一条会话里若已有多个 Agent 同时改代码和复查，先固定只跟一个父级 Agent 对话，并让界面标出还在跑的 subagent，不要把他的 15 或 40 个会话当成团队指标。

### [同等 token 预算下，Swarm 还抬不高质量上限](https://www.paradigm3.org/research/swarms)

![Paradigm 3：团队用更多 token 换更短墙钟时间](../../assets/blog/weekly-68/paradigm-swarms.webp)

Paradigm 3 用超过 1,100 次运行、80 多种团队配置，把 2、4、8 个 Agent 的团队和总 token 预算相同的单 Agent 对照。

他们给出的数字是，Swarm 墙钟快 6 倍，质量低 7%。允许单 Agent 清掉上下文重开后，它再次赢过团队；在其中一项任务上扩到 16 和 32 人队，也没有超过 8 人队。

落地建议：要上 Swarm 的团队先固定总 token 预算，以及是否允许单 Agent 重启，再决定是为了墙钟还是为了分，不要只用增加 Agent 当扩展策略。

### [同样两小时，32 个 Agent 换来的是墙钟](https://frontier.replit.com/throwing-headcount-at-the-problem/)

Replit 在同样两小时墙钟里测性能工程：1 个 Claude Opus 5.5 把 NumPy 工作负载加快 3.7 倍，32 个 Opus 的 Swarm 达到 18.9 倍。

GPT-6.2 Astra 是他们测过最强的单 Agent，但它的 Swarm 随规模变差。表现好的队伍很少发私信，工人在公共板上认领任务并回写结果。

落地建议：只在任务可拆、仓库有多处独立热点时试大规模 Swarm，协调用共享板而不是中心收件箱，并与上一篇对照：一篇比墙钟，一篇比总 token。

### [Stripe evals：用真实集成场景衡量编码 Agent](https://stripe.dev/blog/stripe-integration-evals-methodology)

![Stripe 用真实支付集成场景评测编码 Agent](../../assets/blog/weekly-68/stripe-evals.png)

Stripe 用 69 个真实集成场景，测了 14 种模型与执行框架组合，并对照是否启用官方 plugin。

插件让全部 14 个组合提高 3 到 8 个百分点，联网搜索下降 96%。平均分 78.1% 看起来不低，但必须通过全部必要标准时，严格通过率降到 29.4%。

落地建议：用 Agent 接支付的团队先装官方 plugin，用严格通过率而不是平均分做门禁；有私有集成规范的，可复用他们开源的 Forge harness。

### [Harness adapters：在目标执行框架里给模型加 LoRA](https://huggingface.co/blog/harness-adapters-at-scale)

![Hugging Face：在目标 harness 里训练 LoRA adapter](../../assets/blog/weekly-68/harness-adapters.png)

Hugging Face 冻结 Qwen3.8-27B，分别在 pi、Hermes Agent、OpenCode 里做 LoRA 强化学习，训练时执行框架（harness）按发行版原样运行。

以 pi 为例，Terminal-Bench 2.1 的 pass@1 从 39% 升到 55%，每任务平均 token 从 2.9K 降到 1.5K。三个 LoRA 还可合并成一个在三种框架下都能跑的 super adapter。

落地建议：已经固定了模型和执行框架、也有可评分私有任务的团队，可按官方 recipe 先做一个小规模 adapter；框架还在频繁换版本的，先不要把它当长期资产。

### [用预训练困惑度比较实验室进度](https://openai.com/index/perplexity-and-intelligence/)

![OpenAI：用预训练困惑度讨论实验室进度](../../assets/blog/weekly-68/perplexity-intelligence.png)

OpenAI 首席科学家 Jakub Pachocki 把预训练的 log perplexity（交叉熵）当作比较实验室进度的候选公共尺度，并第一次公开内部主评估集上的数字。

GPT-3.5 为 0.99，GPT-4 为 0.91，低于 0.8 时出现网络安全和数学上的能力跃迁，0.76 时模型开始给出开创性的数学结果。作者估计下一步值得警惕的窗口在 0.68 到 0.7。

落地建议：这是讨论进度与安全节奏的框架，不是选 API 模型的排行榜；引用时写明是 OpenAI 内部代码评估集上的 log perplexity。

### [METR 2026 四季度：时间范围大约每 3.61 个月翻倍](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)

![METR 2026 年四季度能力更新](../../assets/blog/weekly-68/metr-q4.png)

METR 在 TH1.1 与 TH2 合并任务集上更新能力曲线，50% 时间范围大约每 3.61 个月翻倍，95% 置信区间为 2.08 到 4.94 个月。

生命周期成本每翻一倍，对同等人类耗时任务的难度惩罚，大致相当于把 Agent 的时间范围减半。METR 认为，公开证据还不足以排除未来一两年出现剧烈的 AI 研发加速。

落地建议：规划时同时看时间范围和时间成本，不要只看短任务通过率；对难以自动评分的任务，预设同样分数对应更短的有效时间范围。

### [一天开很多 Agent，项目仍会被搁置](https://alejandro-ao.com/blog/one-year-at-hugging-face/)

![Alejandro AO：在 Hugging Face 的一年](../../assets/blog/weekly-68/one-year-hf.png)

Hugging Face 布道师 Alejandro AO 回顾这一年：大多数日子同时开着 4 到 10 个 Agent，平行推 3 到 4 个项目，每天消耗数百万 token，却仍有项目被搁置。

他写到，可靠产品绝不是再写几个提示词就完成。那些看起来好做的小项目会膨胀，并挤掉更想做的事。

落地建议：把同时进行的项目数设硬上限，新点子先写进列表，而不是立刻开一个新的 Agent 会话。

### [Mirror Dimension：不把真实网站当浏览器 Agent 的考场](https://blog.google/security/mirror-dimension-for-agents/)

![Google Chrome 安全团队的 Mirror Dimension](../../assets/blog/weekly-68/mirror-dimension.png)

Chrome 安全团队介绍一套封闭的合成互联网：Agent 仍访问真实 URL，流量在 gVisor 沙箱里被转到本地代理，由动态签发的证书维持 TLS 观感。

官方称，这套流水线让每位安全工程师每天能产出 1,000 多个测试候选，大约是手工的 30 倍以上。红队把攻击载荷放进 HTTP 头，而不是 URL 参数。

落地建议：做浏览器或 computer-use Agent 评估的团队，优先自建可重置的合成站点；若只有真实站点，至少把测试账号、写操作和网络出口锁死。

## 工具推荐

### [Gemini API 的工具检索：先延迟加载长尾工具](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)

![Gemini API 的 Tool Retrieval](../../assets/blog/weekly-68/gemini-tool-retrieval.png)

给请求加上 `tool_search`，并对长尾工具设 `defer_loading: true`：模型先只看到名称和描述，需要时再在同一次请求里加载完整参数 schema。

也支持远程 MCP 整站延迟加载，以及 `execution: "client"` 的自建检索。不另收费，适用 Gemini 3.6 及之后（含 Gemini 4）。

落地建议：工具数已经到几十上百、或接了大型 MCP 服务器的团队，先把低频工具改成延迟加载，用自己的流量同时看输入 token 和工具选错率。

### [Claude Ship：面向团队仓库的一组 PR Agent](https://code.claude.com/docs/en/claude-ship)

![Claude Ship 文档：Code Review、PR Steward 和 Approvals](../../assets/blog/weekly-68/claude-ship.png)

面向 Team 和 Enterprise。Code Review 已正式可用，会按严重程度在对应行留言；PR Steward 和 Claude Approvals 为公开测试。

Steward 处理失败检查、冲突和评论并推送修复，设计上不负责批准或合并。Approvals 按仓库里的 `.claude/approvals.yml` 检查谁还需要批准；按 token 另计费，开启了 ZDR、HIPAA 或客户管理密钥的组织不可用。

落地建议：先在一个仓库只打开 Code Review，Steward 从手动 `@claude steward` 起，Approvals 先走 observe mode（观察模式也计费），并把 GitHub 分支保护留在自己手里。

### [把 Claude artifacts 安装成 Mac 和 Windows 应用](https://claude.com/resources/articles/install-as-app)

![把 Claude artifacts 安装成桌面应用](../../assets/blog/weekly-68/install-as-app.png)

在 Claude 桌面端测试，所有套餐滚动开放。安装后应用有独立图标和窗口，修改 artifact 会自动更新，请求会计入套餐用量。

权限分三档：默认仅相当于浏览器、应用级权限、完全计算机访问。完全访问只给自己做的应用，且每次更新后要重新授权；HIPAA 就绪组织和混合部署不可用。

落地建议：先把已经天天打开的内部小工具装成应用，权限停在默认或应用级，不要给来源不完全可控的 artifact 开完全访问。

### [Vercel AI Gateway 推出 Audited ZDR](https://vercel.com/blog/introducing-audited-zdr-on-ai-gateway)

![Vercel AI Gateway 的 Audited ZDR](../../assets/blog/weekly-68/audited-zdr.png)

只有独立安全公司对提供商的代码、基础设施和实时流量验证零数据留存并公开报告后，才会进入这一档。

启动伙伴是 Baseten、Modal 和 Wafer，合作伙伴报告预计于 2026 年 12 月 8 日前发布。Vercel 还会用带唯一 URL 的金丝雀请求做审计间隔监测。

落地建议：已经把源码或受监管数据打到 AI Gateway 的团队，等第一批报告公开后打开“只路由到 Audited ZDR”开关，在此之前不要把提供商自称的 ZDR 写成合规结论。

### [Vertex AI Agent Retrieval：托管摄入与 SearchDocuments](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/)

![Vertex AI Agent Retrieval 的托管摄入与检索](../../assets/blog/weekly-68/agent-retrieval.jpg)

公开预览。把 Cloud Storage 里的 PDF、Office、文本或视频交给 data store，服务用 Gemini Embedding 2 完成解析、切分和嵌入，一次 `SearchDocuments` 返回带页码或时间戳的片段。

官方试验里，18 份 Alphabet 投资者 PDF 约 9 分钟可检索。预览期仅 us-east4 或 europe-west4，托管摄入在预览期不单独收费，底层 Collection 仍按 Agent Retrieval 计费。

落地建议：还在自己维护切分和嵌入流水线的团队，先用一个桶做一次导入和带引用的检索；需要自有 schema 或预览区以外区域时，再退回直接查 Collection。

### [OpenAI 与 Cisco 开源 Shirudo](https://openai.com/index/introducing-shirudo/)

![OpenAI 与 Cisco 合作开源的 Shirudo](../../assets/blog/weekly-68/shirudo.png)

这是一个用 eBPF 在不停机的情况下，给运行中的 Linux 服务加临时防护（shield）的运行时。

官方叙述的对照测试里，由 Codex 生成的 shield 在无需重启的情况下，挡住了针对正在运行的 Elasticsearch 的 Java4Shell 利用尝试。Shield 需签名后加载，代码为 BSD 2-Clause（BPF 程序 BSD 与 GPL 双许可）。

落地建议：Linux 安全或平台团队先按官方 VM quickstart 在隔离环境加载示例 shield，再考虑是否用于补丁还没铺完的窗口，不要把研究演示理解成已经替代补丁管理。

### [Semantic governance policies：先问用户是否要过这个动作](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/)

![Google：用语义治理策略防止意图劫持](../../assets/blog/weekly-68/semantic-governance.png)

Gemini 平台预览功能，经 Agent Gateway 在工具调用执行前核对用户意图和自然语言策略。

在 AgentDojo 上，仅打开默认的用户意图匹配、不加自定义策略，攻击成功率从 48.7% 降到 0.9%，良性任务效用平均下降 2.6 个百分点。纯文本回复类攻击不在工具调用检查范围内。

落地建议：已把 Agent 放到 Gemini Agent Gateway 后面的团队，先开 dry run，对照 Cloud Logging 里的判决再切到强制执行，不要把它当成提示词过滤的替代品。

### [Cloudflare 更新并开源 Clairic 与 Clairic-flash](https://blog.cloudflare.com/open-clairic/)

![Cloudflare 开源更新后的 Clairic](../../assets/blog/weekly-68/clairic.png)

面向结构化抽取：新版 Clairic 为 27B，flash 为 9B，最多 4 张图或 PDF 页，返回置信度和字符跨度。

Workers AI 上，12 月 1 日前两者都按每百万输入 token 0.10 美元促销，之后 Clairic 为 0.24 美元、flash 仍为 0.10 美元，只收输入。

落地建议：票据、合同、PDF 抽取且对时延敏感的团队，用自己的样本对比当前通用模型；成本敏感路径直接走 flash，准确率优先的路径在促销期先试 27B。

### [Perplexity Computer 的自改进技能](https://www.perplexity.ai/hub/blog/self-improving-skills)

Brain 会根据用户记忆和历史会话，自动撰写、更新个人技能，并用同类循环维护内置技能。

循环分四步：从用过该技能、尤其是表现不佳的会话收集证据，改进 Agent 提出修改，校验后再激活。个性化改的是上下文和说明，不改模型权重。

落地建议：已经在用 Perplexity Computer 做重复流程的人，可以观察技能是否真的吸收了你的纠正；自建 Agent 不要照搬自动改 skill，除非也有验证关卡。
