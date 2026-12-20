---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> 从 42 条内容中筛选出 11 条重要资讯。

---

1. [OpenAI Math 预印本声称证明 BSD 秩猜想](#item-1) ⭐️ 9.0/10
2. [Claude Opus 5.5 误拦合法生物代码，科研人员怒了](#item-2) ⭐️ 8.0/10
3. [OpenAI 宣称再下一城 Millennium Prize——先验证再说](#item-3) ⭐️ 8.0/10
4. [George Hotz 称 AI 已经不可逆地改变了劳动力市场](#item-4) ⭐️ 7.0/10
5. [封杀 Anthropic 爬虫？AI 抓取内容之争再升温](#item-5) ⭐️ 7.0/10
6. [TypeScript 7.1 的 Content Mapper API：非 TS 文件的一等公民插件系统](#item-6) ⭐️ 7.0/10
7. [AI 的代码/文本鸿沟：实践者与批评者](#item-7) ⭐️ 6.0/10
8. [FAA 的 AI 部署让空管员困惑，举报人称](#item-8) ⭐️ 6.0/10
9. [Anthropic 限制研究访问：安全考量还是打压对手？](#item-9) ⭐️ 6.0/10
10. [Google 的 Model Specializer 让 Agent 决定：微调还是优化 Prompt？](#item-10) ⭐️ 6.0/10
11. [Ceres 融资 6500 万美元，用光做 AI Inference](#item-11) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI Math 预印本声称证明 BSD 秩猜想](https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

2026 年 12 月 19 日发布在 OpenAI math GitHub 仓库的一份预印本声称，对每一条定义在 Q 上的 elliptic curve E，E\(Q\) 的 rank 等于 L\(E, s\) 在 1 处的零点阶数，即 Birch and Swinnerton-Dyer 的秩猜想。 如果这个证明站得住脚，那将是 Clay Millennium Problems 之一上的真正突破；而它似乎出自 OpenAI 关联仓库，说明 AI 辅助数学可能已经跨过了一个重要门槛。但要注意：预印本在被社区反复拆解而未被击倒之前，还不能算证明。 这是秩猜想，而不是完整的 BSD 猜想：它只断言 rank\(E\(Q\)\) = ord\_\{s=1\} L\(E, s\)，并不包含对 Taylor 展开首项系数的精确预测。论文托管在 openai/math/preprints 下某个具体 GitHub commit 中，对于这种量级的数论结果来说，发布渠道相当不寻常。

hackernews · aghuang · 12月20日 00:59 · [社区讨论](https://news.ycombinator.com/item?id=50972208)

**背景**: Elliptic curve 是形如 y² = x³ + ax + b 的方程，其有理点解构成一个有限生成群，其中的“rank”衡量有多少个独立无限阶点。Birch 和 Swinnerton-Dyer 在 1960 年代注意到，这个 rank 似乎与某个 L-function 在 s = 1 处的消失速度相匹配——这是代数与分析之间一座惊人的桥梁。完整的 BSD 猜想是 Clay Millennium Problems 之一，而即便只是秩猜想版本，也已经抵抗了六十多年的证明努力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture">Birch and Swinnerton-Dyer conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Rank_of_an_elliptic_curve">Rank of an elliptic curve - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: HN 讨论区一半人在恳求大家聊聊数学本身，另一半人在惊叹 AI 推动进展的速度。有评论者澄清这只是最初的秩猜想而非完整 BSD，还有人调侃说只剩 Yang-Mills、Hodge 和 P vs NP 了——“我们已经离开山麓，进入只有借助人工辅助才能导航的稀薄空气。”

**标签**: `#mathematics`, `#number-theory`, `#elliptic-curves`, `#AI-for-math`, `#research`

---

<a id="item-2"></a>
## [Claude Opus 5.5 误拦合法生物代码，科研人员怒了](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

一位生物医学博士后研究员在 Hacker News 上报告，Claude Opus 5.5 现在拒绝协助任何“与生物学相关”的代码，会话会被标记为神秘的“\[bio\]”生物安全错误，即使只是分析健康供体血液数据这类无害任务也不例外。该帖迅速获得 1,723 分和 513 条评论，多位研究人员证实了类似的误报情况。 这很重要，因为它表明粗暴的安全护栏会严重阻碍合法的科学研究，使前沿 AI 成为 Anthropic 声称要支持的科学家们的负担。如果你是生物领域的研究人员，你现在就得听命于一个黑盒过滤器，它分不清蛋白质折叠作业和生物武器。 拒绝是由一个模糊的“\[bio\]”标记触发的，没有任何解释，而且表现不一致：同一用户使用较旧的 Fable 5.2 模型仍然正常，而 Opus 5.5 甚至阻止为通用生物信息学工具撰写基金申请的研究。一位评论者指出，Anthropic 旨在解除生物/化学护栏的“认证研究员”计划“实际上是个黑洞”。

hackernews · f6v · 12月19日 18:29

**背景**: Anthropic 推出了 AI for Science 计划，为研究人员提供折扣或免费的 API 访问，尤其是针对生物学和生命科学领域。但随着模型能力增强，实验室正在收紧生物安全过滤器以防止滥用——而这些过滤器往往网撒得太宽。这就是典型的误报问题：拦截无害内容的护栏在技术上是一种失败，但这种失败在你撞上它之前是看不见的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/11199177-anthropic-s-ai-for-science-program">Anthropic &#x27;s AI for Science Program | Claude Help Center</a></li>
<li><a href="https://unit42.paloaltonetworks.com/comparing-llm-guardrails-across-genai-platforms/">How Good Are the LLM Guardrails on the Market? A Comparative...</a></li>

</ul>
</details>

**社区讨论**: HN 上的讨论在愤怒和讽刺之间分裂：一位高赞评论者认为 Anthropic 故意将有价值的能力锁在企业合同后面，而一位 R1 大学的 AI IT 工作人员表示，自 Fable 5 以来 Claude 对生物/化学领域的人“不可用”，而 OpenAI 基本能用，除非真的涉及 CBRN。其他人分享了荒谬的例子，比如 Claude 拒绝审阅一份关于用 RNN 预测蛋白质二级结构的本科课程作业。

**标签**: `#AI safety`, `#LLM guardrails`, `#biomedical research`, `#Anthropic`, `#developer experience`

---

<a id="item-3"></a>
## [OpenAI 宣称再下一城 Millennium Prize——先验证再说](https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem) ⭐️ 8.0/10

OpenAI 宣称解决了七大 Millennium Prize Problems 之一，这个难题已经困扰顶尖数学家数十年。The Verge 的报道只是一段被截断的预告，没有技术细节、没有说明是哪道题，也没有验证状态。 如果这事站得住脚，那确实是真正的科学里程碑——机器攻克了人类最聪明的大脑几十年都没搞定的问题。但“OpenAI 说”不等于证明，在独立数学家和 Lean 这类形式化验证系统点头之前，这只是一个标题，不是一个结果。 关键在于：我们甚至不知道是七道题中的哪一道，而且文章在句子中间就断了。Clay Mathematics Institute 为每个正确解答悬赏 100 万美元，但门槛是数学界认可的证明——不是一份新闻稿。

rss · The Verge AI · 12月20日 11:59

**背景**: 2000 年，Clay Mathematics Institute 挑出数学界最难啃的七个未解问题，每个悬赏 100 万美元。至今只有一道——Grigori Perelman 解决的 Poincaré conjecture——被认领。AI 最近确实在往这个领域渗透：Anthropic 的 Levent Alpöge 让 MIT 检查了 41 个 AI 生成的证明，1450 万行 Lean 代码通过了独立验证器，所以“AI 做真数学”这个故事已经不再是纯粹的幻想。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Millennium_Prize_Problems">Millennium Prize Problems - Wikipedia</a></li>
<li><a href="https://www.claymath.org/millennium-problems/">The Millennium Prize Problems - Clay Mathematics Institute</a></li>
<li><a href="https://www.youtube.com/watch?v=PT7rOZZX5HQ">His Hidden Proofs Are Out. MIT Checked All 41 - YouTube</a></li>

</ul>
</details>

**标签**: `#AI`, `#mathematics`, `#OpenAI`, `#research`, `#Millennium Prize`

---

<a id="item-4"></a>
## [George Hotz 称 AI 已经不可逆地改变了劳动力市场](https://geohot.github.io//blog/jekyll/update/2026/12/20/its-already-too-late.html) ⭐️ 7.0/10

George Hotz 发布了一篇题为《It&\#x27;s already too late》的博客文章，认为 AI 驱动的自动化已经不可逆地重塑了劳动力市场。这篇文章在 Hacker News 上引发了 240 分、183 条评论的广泛讨论，焦点集中在模型可靠性、责任归属和经济后果上。 这件事重要，是因为 Hotz 是 AI 圈内有分量的知名工程师，他声称这一转变已经不可逆，迫使人们进行比“AI 会不会抢工作”的常规猜测更严肃的讨论。无论你是否同意，这场辩论都暴露了真正的分歧点：关键不在于模型能做什么，而在于它们能可靠到什么程度，才值得托付金钱和责任。 这篇文章是观点驱动的，而非技术突破，最尖锐的反驳来自评论者指出的可靠性边界：模型或许能处理简单任务，但你会给它自主支配你支票账户资金的权限吗？另一位评论者指出，数字产品现在可以被极低成本地克隆，并预测真正的洗牌会在下一次经济衰退时到来。

hackernews · aghuang · 12月20日 16:41 · [社区讨论](https://news.ycombinator.com/item?id=50978627)

**背景**: George Hotz（网名 geohot）是黑客、comma.ai 创始人，近来成为 agentic AI 在软件开发中的直言不讳的怀疑者，他认为 agent 不是程序员，代码量的激增与质量无关。围绕 AI 与就业的更大争论正在升温，a16z 最近将“AI 就业末日”叙事称为“无益的营销、糟糕的经济学和更糟的历史”，并援引了 lump-of-labor fallacy。Hotz 的文章正好落在这场争论的中心，而 HN 讨论串显示，人们争论的不只是炒作，还有责任归属：自动化系统可以建议行动，但无法承担道德或法律责任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/ai-automated-workflows-why-humans-remain-essential-eric-9l1uc">AI in Automated Workflows: Why Humans Will Remain Essential</a></li>
<li><a href="https://enapragma.co/blog/audit-trails-keep-automation-accountable">Audit trails are what keep automated work accountable · Ena Pragma</a></li>

</ul>
</details>

**社区讨论**: 讨论串内容扎实，而非站队互喷。一位评论者分享说，把准备好的报税表喂给 ChatGPT 后发现了五个严重错误，结论是明年你会雇一个用 ChatGPT 复核工作的会计师。另一位则反驳“人人都能以 100 倍更低成本雇到工程师”的前提，认为善用这项技术的资深工程师仍会比普通人领先一个数量级。

**标签**: `#AI`, `#labor-market`, `#automation`, `#economics`, `#opinion`

---

<a id="item-5"></a>
## [封杀 Anthropic 爬虫？AI 抓取内容之争再升温](https://github.com/LEXUGE/robotic) ⭐️ 7.0/10

GitHub 项目 robotic（作者 LEXUGE）提供了一种阻止 Anthropic 爬虫访问网站的方法，在 Hacker News 上引发了 1017 分、422 条评论的激烈讨论。 这其实不只是一个小众工具的问题，而是一场关于谁能从开放网络中获利的代理战争。内容创作者对 AI 公司免费抓取他们的作品感到愤怒，但依赖 AI 曝光度的企业又不敢屏蔽爬虫，这种矛盾只会越来越尖锐。 Anthropic 实际上文档化了多个爬虫 user agent（包括 ClaudeBot 和 Claude-SearchBot），它们遵守 robots.txt，甚至支持非标准的 Crawl-delay 扩展——所以技术上屏蔽很简单，但真正的军备竞赛涉及蜜罐链接和针对违规爬虫的 fail2ban 规则等技巧。

hackernews · ashbreaker · 12月20日 12:37 · [社区讨论](https://news.ycombinator.com/item?id=50976255)

**背景**: AI 公司通过抓取网络来训练模型，网站所有者对此越来越敌视。标准的防御手段是 robots.txt——一个告诉爬虫可以访问哪些内容的简单文本文件——但它是自愿遵守的，并非每个抓取者都守规矩。像 robotic 和 ai-drop 这样的工具应运而生，同时人们也在争论：屏蔽 AI 爬虫到底是保护了内容，还是损害了搜索可见度。

**社区讨论**: HN 上的讨论是真正的观点碰撞：一位评论者出于无奈考虑把一半文章藏在“我是人类”按钮后面，另一位则直言“不了谢谢，我希望 AI 能找到我的内容”。最犀利的一条评论质问 HN 上有没有人真正在做生意——因为如果你做生意，你就承受不起被 AI 忽视的代价。

**标签**: `#AI crawlers`, `#web scraping`, `#content protection`, `#robots.txt`, `#privacy`

---

<a id="item-6"></a>
## [TypeScript 7.1 的 Content Mapper API：非 TS 文件的一等公民插件系统](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

TypeScript 7.1 引入了 Content Mappers，这是一个直接内置于 tsc 的第一方插件系统，让你可以把 SQL、CSS Modules、Vue 和 GraphQL 等非 TypeScript 文件当作原生 TS 模块来类型检查。该 API 实现了 TypeScript 类型与外部数据格式之间的类型安全映射，官方文档现已涵盖实现与配置细节。 这很重要，因为它让 TypeScript 从一个仅仅容忍非 TS 文件的语言，变成了一个原生理解这些文件的平台，可能使 TS 成为技术栈中所有数据格式的粘合层。真正的赢家是 AI 工具生态：严格的类型加上内置的验证循环，为 AI 编码代理生成 SQL、GraphQL 或组件代码时提供了更紧密的反馈闭环。 巧妙之处在于，content-mapped 文件通过和普通 TS 文件相同的机制成为 TypeScript 程序的一部分，而配套扩展可以自定义超出核心 API 范围的语言服务器功能。这意味着你无需离开 tsc 就能在 SQL 和 CSS Modules 上获得完整的类型检查、跳转定义和重构能力。

hackernews · colinmcd · 12月20日 07:48 · [社区讨论](https://news.ycombinator.com/item?id=50974454)

**背景**: TypeScript 一直可以导入 JSON，但更奇特的文件——比如 .sql 文件或 .vue 组件——需要第三方工具或笨拙的变通方案。Content Mappers 本质上把这件事正式化为 tsc 内部的第一方插件系统，类似于 Java 的 Manifold 提供内联的类型安全 SQL、GraphQL 和 JSON。可以把它看作给 TypeScript 装上了一座通往项目所涉每种外部格式的原生桥梁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://colinhacks.com/essays/typescript-content-mappers">TypeScript&#x27;s new Content Mapper API is a big deal</a></li>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/introduction.html">TypeScript: Documentation - Content mappers</a></li>
<li><a href="https://www.typescriptlang.org/docs/handbook/content-mappers/implementation.html">TypeScript: Documentation - Implementing content mappers</a></li>

</ul>
</details>

**社区讨论**: 社区在兴奋与存在主义焦虑之间分裂：一位评论者设想 TypeScript 凭借严格类型和验证循环成为“AI 时代的赢家语言”，另一位则坦言第一反应是“也许我的 AI 会用它”，并怀疑类型标注这门手艺是否正在被自动化。还有人指出 Java 的 Manifold 是先行者，并提醒当上下文不一致时，全局共享类型可能是一种反模式。

**标签**: `#TypeScript`, `#API`, `#type-safety`, `#developer-tools`, `#AI`

---

<a id="item-7"></a>
## [AI 的代码/文本鸿沟：实践者与批评者](https://simonwillison.net/2026/Dec/19/maciej-ceglowski/) ⭐️ 6.0/10

Maciej Cegłowski 在 AI 峰会的笔记中指出一个明显分歧：在工作中使用 AI coding assistants 的参与者完全相信 AI 具有变革性，而只通过文本与 AI 互动的人文学科和社会科学参与者则倾向于将其斥为炒作和大规模版权侵权。 这很重要，因为它解释了为什么 AI 争论常常各说各话：用 coding agents 构建东西的人看到的是真实杠杆，而只接触文本的人看到的是抄袭机器，双方都很难在不显得居高临下或像邪教徒的情况下说服对方。 关键细节在于分歧的机制：亲手使用 AI coding assistants——写代码或处理数据——会让人信服，而纯文本互动则产生怀疑；Cegłowski 指出，跨越这条代码/文本界线争论几乎不可能不显得居高临下或像邪教成员。

rss · Simon Willison · 12月19日 21:53

**背景**: AI coding assistants 和 agentic coding tools 可以自主编写、修改、调试和重构代码，跨多个文件规划变更并执行开发步骤——这些能力远超聊天机器人建议代码片段。文本聊天机器人与真正在你的代码库中干活的工具之间的差距，正是 Cegłowski 所描述的经验差距。如果你只在聊天窗口里输入过 prompt，很容易把 AI 看成高级自动补全；如果你看过 agent 修好失败的测试套件，就很难再回头。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/resources/articles/introduction-to-agentic-coding">Introduction to agentic coding | Claude by Anthropic</a></li>
<li><a href="https://agentic.ai/best/coding-agents">38 Best AI Coding Agents in 2026 — Agentic.ai</a></li>

</ul>
</details>

**标签**: `#ai-adoption`, `#coding-agents`, `#ai-discourse`, `#culture`, `#commentary`

---

<a id="item-8"></a>
## [FAA 的 AI 部署让空管员困惑，举报人称](https://techcrunch.com/2026/12/19/faa-whistleblower-says-ai-rollout-is-leaving-air-traffic-controllers-confused-and-frustrated/) ⭐️ 6.0/10

一名 FAA 空管员向国会公开举报，称该机构仓促部署名为 SMART 的 AI 工具，导致空管员困惑和沮丧，并危及航空旅客安全。截至 2026 年 11 月，FAA 已将 SMART 的 AI 建议扩展至覆盖整个国家空域系统。 这件事很重要，因为航空是终极的安全关键领域；如果空管员不信任或不理解为他们提供建议的 AI，这个工具就会变成负担而非资产。这是 AI 部署速度快于操作人员消化能力的典型案例，也是对所有正在这样做的机构和公司的警告。 SMART 是一个基于云端的平台，将天气模式、飞行路径、到达/起飞统计数据以及空管员人员配置指标集中到一个共享的、数据驱动的国家空域视图中。举报人的投诉不是 AI 出错，而是仓促整合让处于回路中的人类困惑和沮丧——在安全关键系统中，这可以说更糟。

rss · TechCrunch AI · 12月19日 20:43

**背景**: 由于天气和人员短缺给系统带来压力，FAA 一直面临减少延误的压力，因此转向 SMART——一个旨在更早发现拥堵并改善改航的工具。可以把它想象成天空中的交通应用，只不过赌注是满载乘客的飞机，而用户是需要立即信任它的空管员。2026 年 11 月将 AI 建议扩展至整个国家空域是一次巨大飞跃，现在一名举报人正在质疑人类一方是否跟上了。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/18/nx-s1-6082261/faa-whistleblower-ai-safety-risk">Whistleblower warns FAA ’s ‘hasty’ rollout of AI tool puts flying... : NPR</a></li>
<li><a href="https://www.faa.gov/newsroom/SMART_One-Pager.pdf">SMART One Page Fact Sheet - Federal Aviation Administration</a></li>
<li><a href="https://arstechnica.com/features/2026/11/faa-expands-ai-advice-to-manage-air-traffic-congestion-across-entire-us-airspace/">FAA expands AI advice to manage air traffic congestion across ...</a></li>

</ul>
</details>

**标签**: `#AI deployment`, `#aviation safety`, `#AI governance`, `#safety-critical systems`, `#whistleblower`

---

<a id="item-9"></a>
## [Anthropic 限制研究访问：安全考量还是打压对手？](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/) ⭐️ 6.0/10

Anthropic 联合创始人 Sam McCandlish 宣布了关于公司模型如何用于 AI 研究的新限制，并坦承“我们预计这种做法不会受欢迎”。 这件事很重要，因为它考验“安全”话术能否经得起竞争现实的检验——如果 Anthropic 只是在对手追赶时收紧访问权限，那它整个“安全优先”的品牌形象就会受损。无论真相如何，研究人员都是输家，而开放与封闭之争又多了一个难看的案例。 该声明由联合创始人 Sam McCandlish 在周五发布，公司还预先承认该政策不会受欢迎——这种罕见的坦诚，既可以解读为有原则，也可以解读为公关护盾。Anthropic 的 Safeguards Team 已经通过检测、监控以及限流或终止访问来执行其 Usage Policy，因此这些针对研究的新规只是扩展了现有的执行机制。

rss · TechCrunch AI · 12月19日 20:05

**背景**: Anthropic 一直把自己定位为痴迷安全的实验室，其 Usage Policy 每年更新以跟上模型能力的发展。但该公司也被指责采取竞争性强硬手段——据报道，它在 GPT-5 发布前几周以违反服务条款为由切断了 OpenAI 对 Claude 模型的访问。因此，当 Anthropic 限制研究访问时，人们有理由追问：这道护城河到底是用伦理砌成的，还是只是混凝土？

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/">Is Anthropic restricting AI research for safety — or to... | TechCrunch</a></li>
<li><a href="https://www.anthropic.com/news/2026-usage-policy-update">2026 Usage Policy update \ Anthropic</a></li>
<li><a href="https://www.implicator.ai/anthropic-cuts-openais-claude-access-amid-tensions-over-gpt-5-testing/">Anthropic Cuts OpenAI&#x27;s Claude Access Before GPT-5 Launch</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Anthropic`, `#AI safety`, `#competition`, `#research access`

---

<a id="item-10"></a>
## [Google 的 Model Specializer 让 Agent 决定：微调还是优化 Prompt？](https://www.marktechpost.com/2026/12/19/oogle-research-model-specializer-agentic-llm-fine-tuning/) ⭐️ 6.0/10

Google Research 推出了 Model Specializer，这是一个实验性 Agent，可在 supervised fine-tuning（SFT）与 prompt optimization 之间自动路由 LLM 微调任务，并审计每一项指标。据报道，它在 76% 的模拟运行中提升了 held-out 性能。 这个方向确实有价值，因为大多数团队至今仍凭直觉在 fine-tuning 和 prompt engineering 之间做选择，而一个能审计指标并选择更便宜路径的 Agent 可能真能省钱。不过，76% 的模拟运行结果只是一个较弱的声明——没有论文或真实 benchmark，我暂时把它归为“有前景但未证实”。 巧妙之处在于路由循环：这个 Agent 不是一次性选定方法，而是审计指标并在 SFT 与 prompt optimization 之间切换。问题在于，我们掌握的所有信息都来自一篇简短的宣传式文章，没有链接论文、没有数据集细节，也没有 baseline 对比。

rss · MarkTechPost · 12月20日 06:17

**背景**: Supervised fine-tuning（SFT）是用带标签的样本训练预训练模型，让它更好地遵循指令和输出格式；而 prompt optimization 则是在不改动模型权重的情况下调整输入文本以获得更好的输出。实践中，SFT 昂贵且慢，但能把行为“固化”进模型；prompt optimization 便宜且快，但受限于模型已有能力。Model Specializer 本质上是一个 Agent，它决定该拉哪根杠杆——并检查是否真的有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/learn/llm-course/chapter11/3">Supervised Fine-Tuning - Hugging Face</a></li>
<li><a href="https://www.promptingguide.ai/techniques">Prompting Techniques | Prompt Engineering Guide</a></li>
<li><a href="https://www.geeksforgeeks.org/artificial-intelligence/supervised-fine-tuning-sft-for-llms/">Supervised Fine-Tuning (SFT) for LLMs - GeeksforGeeks</a></li>

</ul>
</details>

**标签**: `#LLM fine-tuning`, `#agentic AI`, `#Google Research`, `#prompt optimization`, `#supervised fine-tuning`

---

<a id="item-11"></a>
## [Ceres 融资 6500 万美元，用光做 AI Inference](https://news.google.com/rss/articles/CBMiU0FVX3lxTFBXTFZvRHJiQjAyaW9ZTk5jWkJkYm9EZUVJQURzX19SM042bUR0RUZXdFctRFNkOHBhaDQwbUNwbUhxTGlkRUI3TzRhN2hTcTVRNUpB?oc=5) ⭐️ 6.0/10

Ceres 是一家开发用于 AI inference 的光子硬件的初创公司，已结束 stealth 状态并宣布获得 6500 万美元融资。该公告只有一条标题，没有披露投资方、产品规格或性能基准。 这是一次真正的押注：在 inference 瓶颈上，光能否胜过电子。但 6500 万美元加一条标题什么都证明不了。赢家是光子生态和那些受够 GPU 电费的人；如果 Ceres 不能尽快拿出超越硅基的数字，输家就是炒作贩子。 唯一确凿的数字是 6500 万美元融资；没有说明 Ceres 瞄准的是云数据中心还是边缘设备，也没有架构或能效方面的说法。技术细节的缺失本身就是这次公告最值得注意的地方。

google\_news · Wowtale · 12月20日 01:02

**背景**: 光子计算在芯片的部分环节用光子替代电子，承诺为 AI 工作负载带来大幅更低的功耗和更高的带宽。这是个几十年的老想法，随着 GPU 能源成本飙升不断被重新提起，Microsoft 已在原型化光子 AI inference，Q.ANT 和 Sekkari 等初创公司也在追逐同一目标。问题在于：光擅长矩阵乘法这类线性运算，却不擅长存储和控制，所以光子芯片通常需要和传统硅芯片搭配使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://agora-intelligence.com/en/blog/photons-instead-electrons-microsoft-ai-inference/">Photonic Computing 2026: Microsoft Prototypes Demonstrate AI ...</a></li>
<li><a href="https://qant.com/photonic-computing/">The photonic AI accelerator - Q.ANT</a></li>
<li><a href="https://www.sekkari.ai/">Sekkari — Photonic AI Inference</a></li>

</ul>
</details>

**标签**: `#photonic-computing`, `#AI-inference`, `#startup-funding`, `#hardware-acceleration`

---