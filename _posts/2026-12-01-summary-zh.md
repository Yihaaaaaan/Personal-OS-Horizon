---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01
lang: zh
---

> 从 1366 条内容中筛选出 20 条重要资讯。

---

1. [Anthropic 的 AI 刚刚破解了“量子安全”密码——真的吗？](#item-1) ⭐️ 9.0/10
2. [AI Agent 用反例引导推理证明 Le Gall 圆堆积猜想](#item-2) ⭐️ 9.0/10
3. [TabPFN-3 在百万行数据上碾压梯度提升，无需真实数据](#item-3) ⭐️ 9.0/10
4. [GPT-6-Astra 横扫 12 项具身基准，但真实机器人仍掉链子](#item-4) ⭐️ 9.0/10
5. [Rust 新秀声称净室 Nvidia 驱动，质疑者蜂拥而至](#item-5) ⭐️ 8.0/10
6. [Roc 0.1.0：八年磨一剑，值得等待](#item-6) ⭐️ 8.0/10
7. [AI 真的“炒”出了一个化学反应——欢迎来到“外星科学”](#item-7) ⭐️ 8.0/10
8. [Anthropic 暂停前沿模型，Amodei 却呼吁立法减速](#item-8) ⭐️ 8.0/10
9. [TRIDENT：三个 LLM 走进酒吧，prompt injection 被查身份证](#item-9) ⭐️ 8.0/10
10. [LLM Agent 攻克无界 RTL 证明，基线方法望尘莫及](#item-10) ⭐️ 8.0/10
11. [Gemini 4 将神经网络权重写成代码：酷炫技巧还是死胡同？](#item-11) ⭐️ 7.0/10
12. [Anthropic 的 Mythos 将 AI 漏洞挖掘带入 GovCloud](#item-12) ⭐️ 7.0/10
13. [Google 让步：AI 训练政策在压力下逆转](#item-13) ⭐️ 7.0/10
14. [Amazon 推出 Quick Docs、Sheets 和 Slides，用 AI agent 挑战 Microsoft 和 Google](#item-14) ⭐️ 7.0/10
15. [Allen AI 的 Olmicro：小型混合模型，完全开源](#item-15) ⭐️ 7.0/10
16. [NVIDIA 的 AutoFA：让 AI 自我诊断失败](#item-16) ⭐️ 7.0/10
17. [OpenAI 的 GPT-6.2 Astra 破解了 200 年艺术谜案](#item-17) ⭐️ 6.0/10
18. [Apple 付费新闻出版商，让 Siri 更智能](#item-18) ⭐️ 6.0/10
19. [Nuvacore：成立 8 个月的 CPU 初创公司估值达 22 亿美元](#item-19) ⭐️ 6.0/10
20. [OpenAI 反击 Apple，商业秘密法律战升级](#item-20) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [Anthropic 的 AI 刚刚破解了“量子安全”密码——真的吗？](https://twitter.com/justalexoki/status/2127397764250456277) ⭐️ 9.0/10

据报道，Anthropic 宣布了一项密码分析成果，破解了一种旨在实现量子安全的基于格的加密方案，论文标题泄露后，消息在 Hacker News 和 Twitter 上迅速传播。据称该成果来自 Anthropic 尚未发布的先进模型 Claude Mythos，已引发超过 700 条评论讨论其有效性。 如果属实，这对后量子密码学来说是一场地震：基于格的方案是 NIST PQC 标准的支柱，破解其中一个将迫使全球重新思考“量子安全”的含义。但细节决定成败——该攻击可能需要量子计算机，这意味着它是一个理论结果，而非实际破解。不过，真正的故事在于：一个 AI 模型发现了它。 社区已经在剖析这一声明：一位评论者指出，NIST 选择了一种较弱的格变体以保持密钥较小，类似于将 RSA 限制为梅森素数，这一选择可能适得其反。另一位指出，论文标题本身据称是由 Michael DeBono 使用 Gemini 和 Fable“猜出”的 127 个字符的字符串——这一元密码分析壮举几乎与主要结果一样疯狂。

hackernews · aklein · 11月30日 15:41 · [社区讨论](https://news.ycombinator.com/item?id=50701252)

**背景**: 多年来，密码学家一直警告量子计算机最终将破解 RSA 和椭圆曲线密码学，因此他们一直在设计“后量子”替代方案。基于格的密码学是主要候选方案，因为其底层数学——在高维网格中寻找短向量——似乎连量子机器也难以解决。NIST 在 2024 年标准化了几种基于格的方案，世界一直在缓慢迁移。现在，据报道 Anthropic 的 AI 在这个基础上发现了裂缝，所有人都在争先恐后地理解这是真实威胁还是理论好奇。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lattice-based_cryptography">Lattice-based cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://news.ycombinator.com/item?id=50701252">Cryptanalytic result from Anthropic : paper title leaked | Hacker News</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论帖混合了敬畏和怀疑：一些人称这是通过提示 Claude 发现的“极其非凡”的结果，而另一些人指出该方法需要量子计算机，并且早期的多项式时间量子攻击后来因错误而被撤回。还有一场关于论文标题是否由 AI“猜出”的激烈辩论，一位评论者称这“即使缩小到所有有效密码学研究论文标题的集合，也似乎是不可能的”。

**标签**: `#cryptography`, `#post-quantum`, `#lattice-cryptography`, `#AI`, `#security`

---

<a id="item-2"></a>
## [AI Agent 用反例引导推理证明 Le Gall 圆堆积猜想](https://arxiv.org/abs/2611.37608) ⭐️ 9.0/10

一篇新的 arXiv 论文（2611.37608）提出了一种反例引导的双向推理 agent，它同时运行前向、后向和反例推理来解决开放数学问题。它证明了 Le Gall 的圆堆积猜想，用尖锐的几乎必然传输定律回答了 Yukic 的问题，并证明了 Grad 关于无场环面体积正测度的猜想。 这很重要，因为它不只是又一个定理证明器——它是一个模仿人类数学家实际工作方式的 agent，在卡住时修订目标。如果这能扩展，它可能改变数学研究的方式，让 AI 成为真正的合作者，而不是暴力求解器。 该 agent 记录了每个目标为何改变以及它依赖什么，使推理过程可审计——这是让数学家信任并在此基础上构建的关键特性。它还为九个先前已解决的 Erdős 问题开发了替代证明和扩展，表明它并非只会一招。

rss · arXiv AI · 11月30日 05:00

**背景**: 自动定理证明传统上专注于在形式逻辑中验证证明，但开放式数学发现是另一回事。数学家通常从假设向前推进、从目标向后回溯，用反例来修剪死胡同——这篇论文试图将这种辩证过程编码到 AI 工作流中。它处理了像 Le Gall 圆堆积（共形映射的离散模拟）和等离子体物理中的 Grad 猜想这样的著名猜想，表明它目标远大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Circle_packing">Circle packing - Wikipedia</a></li>
<li><a href="https://theses.hal.science/tel-04865970v1/document">Magnetic confinement in stellarators: harmonic fields and shape...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Satisfiability_modulo_theories">Satisfiability modulo theories - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI for Mathematics`, `#Automated Theorem Proving`, `#Counterexample-Guided Reasoning`, `#Mathematical Discovery`, `#Agent Workflow`

---

<a id="item-3"></a>
## [TabPFN-3 在百万行数据上碾压梯度提升，无需真实数据](https://arxiv.org/abs/2605.13986) ⭐️ 9.0/10

TabPFN-3 是一个完全基于合成数据预训练的新表格基础模型，可扩展到 100 万训练行和 200 个特征，单次前向传播就在 TabArena 基准上击败所有调优和集成基线。后续报告还推出了 TabPFN-3.5，进一步支持非独立同分布划分、文本/图像列，其 Thinking 模式比 TabPFN-3-Thinking 快最多 12 倍。 这很重要，因为表格数据才是大多数生产级 ML 的真正战场，而一个无需调参就能在速度/性能前沿上帕累托占优的预训练模型，直接威胁了梯度提升树长达十年的统治地位。如果这些声明站得住脚，AutoML 流水线和 XGBoost/LightGBM 的默认配置突然就显得像过时技术了。 最巧妙的地方是表格上的测试时计算扩展：TabPFN-3-Plus \(Thinking\) 在 TabArena 上以超过 200 Elo 击败所有非 TabPFN 模型，在最大数据子集上达到 420 Elo，性能超过 AutoGluon 1.5 extreme 且快 10 倍——全程不用 LLM、真实数据或互联网搜索。缩减的 KV cache 加上行分块让它能在单张 H100 上处理 100 万行，SHAP 值计算快最多 120 倍。

rss · arXiv Machine Learning · 11月30日 05:00

**背景**: 来自 Prior Labs 的 TabPFN 证明了在合成表格数据上预训练的 Transformer 能在小数据集上击败经典方法——它登上了 Nature，并掀起了表格基础模型浪潮。TabArena 是该领域活的、Elo 评级的表格 ML 基准，所以登顶它是最接近真实记分牌的事情。TabPFN-3 的诀窍是预训练期间从不接触真实数据；它从合成先验中学习，从而完全绕开了隐私和许可的麻烦。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41586-024-08328-6">Accurate predictions on small data with a tabular foundation ...</a></li>
<li><a href="https://arxiv.org/abs/2506.16791">[2506.16791] TabArena: A Living Benchmark for Machine ... TabArena (TabArena) - Hugging Face GitHub - autogluon/tabarena: A Living Benchmark for Machine ... Tabular Machine Learning 2026: TabArena Leaderboard — TabPFN ... TabArena - a Hugging Face Space by TabArena TabArena benchmark: what it tests | Benchmark Almanac TabArena: A Living Benchmark for Machine Learning on Tabular Data</a></li>
<li><a href="https://github.com/autogluon/tabarena">GitHub - autogluon/tabarena: A Living Benchmark for Machine ...</a></li>

</ul>
</details>

**标签**: `#tabular-data`, `#foundation-models`, `#machine-learning`, `#TabPFN`, `#benchmarking`

---

<a id="item-4"></a>
## [GPT-6-Astra 横扫 12 项具身基准，但真实机器人仍掉链子](https://arxiv.org/abs/2610.22471) ⭐️ 9.0/10

由 Dahua Lin、Chen Change Loy、Xiaogang Wang、Dacheng Tao 等重量级研究者组成的团队，在涵盖桌面操作、人形机器人、移动平台和灵巧手的 12 项具身基准上评估了 GPT-6-Astra，采用统一的 in-context learning \(ICL\) 协议并大幅增加执行步数。他们报告了前所未有的操作与导航性能，但也指出在 8 种机器人配置的真实部署中存在显著差距。 这很重要，因为它直接挑战了机器人领域“每个任务一个专用模型”的教条——如果单个前沿 LLM 能通过 ICL 跨具身泛化，整个机器人技术栈会变得更简单，价值将转向数据和 harness 设计。但论文自己的真实世界结果是一盆冷水：基准测试的胜利尚未转化为实际的具身智能。 巧妙之处在于“System 2”（GPT-6-Astra）+“System 1”（π0.5）的闭环 harness——代价高昂但有效——以及发现 ICL 演示数据收集昂贵，而用更长执行时间换取更高成功率会撞上物理硬墙。团队还原型化了一个下一代基准：从真实需求派生任务、不提供域内演示，并用一个在智能体思考时仍持续走动的 world clock 来评判。

rss · arXiv Machine Learning · 11月30日 05:00

**背景**: 具身智能（Embodied AI）是给模型一个身体的探索——让机器人能看、能移动、能操作物理世界。旧剧本：为每个任务和每个机器人训练一个窄模型。新赌注：拿一个巨型多模态 LLM，让它从 prompt 中的少量演示学习新任务，即 in-context learning，这和让 GPT 式模型成为文本 few-shot 学习者的技巧相同。本文追问这个赌注在大规模下是否奏效——答案是“基准上基本是，混乱的真实世界中还不是”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.roboticscenter.ai/glossary/in-context-learning-robot">In - Context Learning — Robotics Glossary | Robotics Center of...</a></li>
<li><a href="https://www.almond.bot/glossary/in-context-learning">What is In - Context Learning ? | Robotics Glossary | Almond</a></li>
<li><a href="https://embodiedbench.github.io/">EmbodiedBench: Comprehensive Benchmarking Multi-modal Large ...</a></li>

</ul>
</details>

**标签**: `#embodied-ai`, `#robotics`, `#large-language-models`, `#in-context-learning`, `#benchmark-evaluation`

---

<a id="item-5"></a>
## [Rust 新秀声称净室 Nvidia 驱动，质疑者蜂拥而至](https://github.com/QuixiAI/nvdriver) ⭐️ 8.0/10

QuixiAI 发布了 nvdriver（nvidia\_rs.ko），这是一个净室、开源的 Rust Linux 内核驱动，声称是 Nvidia 专有驱动的直接替代品，并提供了 43 款 GPU 架构矩阵和已验证的 parity 表。 如果这哪怕有一半是真的，那就是对 Nvidia 专有 blob 的一记中指，也是 Linux 用户夺回硬件控制权的巨大胜利。但鉴于 Nvidia 逆向工程失败案例的坟场，在独立基准测试出来之前，我把它归类为“如果属实就很厉害”。 仓库中包含对 Nvidia 闭源驱动中“人为限制”的深入分析以及完整的反汇编笔记，但社区指出 Rust Nvidia 驱动通常只是加载专有二进制 blob——所以“净室”可能指的是净室加载器，而非净室硅片控制。

hackernews · rreyes1979 · 11月30日 12:24 · [社区讨论](https://news.ycombinator.com/item?id=50698903)

**背景**: Nvidia 的 Linux 驱动几十年来一直是闭源 blob，开源 Nouveau 项目花了多年时间逆向工程，结果喜忧参半。Rust 最近作为比 C 更安全的驱动开发语言进入 Linux 内核，因此 Rust Nvidia 驱动是自然的下一步。净室逆向工程是指一个团队研究原始实现并编写规格，另一个团队根据规格实现而不复制代码——这是对抗版权主张的法律盾牌。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/QuixiAI/nvdriver">GitHub - QuixiAI/nvdriver</a></li>
<li><a href="https://news.ycombinator.com/item?id=50698903">Nvdriver is a clean-room, open-source Rust Linux kernel driver for...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Nouveau_%28software%29">nouveau (software) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: HN 上的讨论呈两极分化：前 GPU 驱动开发者怀疑，没有内部知识，那些未文档化的“chicken bits”和微缓存使能位根本无法逆向工程；而另一些人则认为 LLM 非常擅长爬坡式 parity 任务。一位拥有 8 块 GV100 卡的评论者只是兴奋于终于能控制自己的硬件，另一位则指出 Nvidia 已经有开源内核模块——那这有什么区别？

**标签**: `#Rust`, `#Linux kernel`, `#Nvidia`, `#GPU drivers`, `#open-source`

---

<a id="item-6"></a>
## [Roc 0.1.0：八年磨一剑，值得等待](https://rtfeldman.com/roc-0.1.0) ⭐️ 8.0/10

Roc，一门注重速度和开发者体验的函数式编程语言，在开发八年后发布了 0.1.0 版本。这是首个带编号的发布，标志着稳定性的提升和实际应用的准备就绪。 这是一个大事件，因为 Roc 以其独特的错误处理和快速编译为函数式编程带来了新方法，吸引了那些对其他语言的复杂性感到沮丧的开发者。它证明了长期开源奉献的力量，尤其是在 AI 炒作的时代。 Roc 的错误处理使用联合类型来传播错误，而不强制开发者处理所有可能的错误，其热重载和快速编译实现了流畅的开发体验。该语言还将纯函数式代码与副作用分离，使程序更容易推理。

hackernews · DrDeadCrash · 11月30日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=50698834)

**背景**: Roc 是一门纯函数式编程语言，旨在快速且友好，并强调开发者体验。它由 Richard Feldman 和贡献者开发了八年，这个 0.1.0 版本是第一个稳定版本，尽管还不是 1.0。可以把它看作是一门试图结合 Elm 的安全性和 Rust 的性能的语言。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://rtfeldman.com/roc-0.1.0">Roc version 0 . 1 . 0 , eight years in the making</a></li>
<li><a href="https://www.roc-lang.org/">The Roc Programming Language</a></li>
<li><a href="https://github.com/roc-lang/roc">GitHub - roc -lang/ roc : A fast, friendly, functional language . · GitHub</a></li>

</ul>
</details>

**社区讨论**: 社区非常兴奋：开发者称赞 Roc 的编译速度、热重载和错误处理，有些人已经将其用于客户工作和编剧软件的生产中。也有人对在 AI 炒作中构建新语言的努力表示赞赏。

**标签**: `#programming languages`, `#Roc`, `#functional programming`, `#release`, `#Hacker News`

---

<a id="item-7"></a>
## [AI 真的“炒”出了一个化学反应——欢迎来到“外星科学”](https://techcrunch.com/2026/11/30/new-ai-driven-chemistry-discovery-points-the-way-to-alien-science/) ⭐️ 8.0/10

Google 和 Molecule.one 利用 AI 发现了一个具有商业价值的化学反应，这是自动化实验室的一个具体里程碑，可能重塑药物发现和材料科学。 这很重要，因为它把 AI for Science 从玩具基准推进到了真实、可售卖的化学——如果自动化实验室能可靠地产出有商业价值的反应，瓶颈就会从人类直觉转向机器吞吐量。“外星科学”的说法有点炒作味，但底层转变是真实的：化学家可能很快会成为机器生成发现的策展人，而不再是唯一的作者。 这一发现来自 Molecule.one 的 Maria 平台与 Google 的合作，“外星”标签暗示 AI 提出了人类化学家可能不会凭直觉尝试的化学——这既是重点也是风险。真正的考验将是可重复性，以及这些反应能否在严格控制的自动化实验室之外规模化。

rss · TechCrunch AI · 11月30日 17:00

**背景**: 把药物发现想象成一个巨大的搜索问题：你要找一个有用的分子，而可能分子的空间大得天文数字。传统上，人类化学家用直觉和经验缩小搜索范围，这既慢又偏向我们已经知道的东西。AI 模型可以快得多地提出候选分子，自动化实验室可以在没有人工操作的情况下测试它们——于是从想法到实验的循环变得紧密得多。Molecule.one 正是为自主发现构建这类化学 AI 的公司，把它和 Google 的算力配对是自然的下一步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://molecule.one/">molecule.one - Chemistry AI for Autonomous Discovery</a></li>
<li><a href="https://en.wikipedia.org/wiki/Oseltamivir">Oseltamivir - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI for Science`, `#Chemistry`, `#Automated Laboratories`, `#Drug Discovery`, `#Materials Science`

---

<a id="item-8"></a>
## [Anthropic 暂停前沿模型，Amodei 却呼吁立法减速](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/) ⭐️ 8.0/10

Anthropic 将其下一代 AI 模型的 pretraining 推迟了六周，与此同时 CEO Dario Amodei 发布提案，呼吁立法为 frontier AI 发展设定节奏，包括对使用 AI 开发下一代模型施加“速度限制”。 这很重要，因为这是首次有顶级实验室在 CEO 游说监管的同时公开对 frontier 模型踩刹车——但批评者嗅到了虚伪，而如果泄露的草案成为法律，可能会重创训练自定义模型的小型初创公司。赢家是能负担合规成本的在位者，输家是其他所有试图竞争的人。 延迟具体发生在 pretraining 阶段——即模型从海量数据中吸收通用知识的庞大第一阶段——而非 fine-tuning，这表明 Anthropic 正在重新思考其基础模型策略。Amodei 的提案还呼吁引入具有类似员工权限的嵌入式评估员，独立评估安全实践，这种透明度很少有实验室会自愿接受。

rss · TechCrunch AI · 11月30日 15:59

**背景**: Pretraining 是一个昂贵且长达数月的过程，AI 模型在此期间从海量文本和数据中学习——可以把它想象成模型在专业训练之前的通识教育。Anthropic 是顶级“frontier”实验室之一，意味着它构建的是最前沿的先进模型。Amodei 多年来一直主张 AI 可能带来生存风险，公司应主动减速，但这是他迄今最具体的立法推动。一边延迟模型一边呼吁立法，这时机引人侧目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">Dario Amodei — We Must Pace the Frontier, Part 2</a></li>
<li><a href="https://www.ibm.com/think/topics/pretrained-model">What is a pretrained model? - IBM</a></li>
<li><a href="https://aigovernance.com/news/amodei-anthropic-ai-slowdown-independent-monitoring-governance">Amodei Calls for Slower AI Development and Independent Model...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上充满怀疑：一位评论者翻着白眼只说了句“\[delayed\]”，另一位预测“新模型很快就会跟进”，因为竞争太激烈。最尖锐的观点是：如果泄露的法案是真的，“所有当前训练自定义模型的 AI 初创公司都将被重创”——还有几位用户希望非美国实验室继续快速推进。

**标签**: `#AI policy`, `#Anthropic`, `#AI regulation`, `#frontier models`, `#industry news`

---

<a id="item-9"></a>
## [TRIDENT：三个 LLM 走进酒吧，prompt injection 被查身份证](https://arxiv.org/abs/2611.35150) ⭐️ 8.0/10

TRIDENT 提出把一个 AI agent 拆成三个 LLM：一个从不读取原始不可信文本的 Planner、一个能读但没有任何权限的 Data LLM，以及一个负责写策略的 Policy LLM，并用一个确定性的 reference monitor 通过 influence budget β 和 feedback budget σ 来限制不可信数据对规划的影响。作者证明了这些保证，并在 Lean 中机器验证，还在新基准 ReplanInject 上测试：攻击下 TRIDENT 完成 54%–74% 的任务，优于所有对比防御，有人工介入时没有攻击成功。 这是对 LLM 头号漏洞——间接 prompt injection——一个真正有意思的架构级回应：它不再假装单个模型能自我监管，而是借用操作系统安全里的经典 reference monitor 思想。它不会出现在你周末的 side project 里，但这种有原则的设计才可能让 agentic AI 在生产环境中真正可信。 最巧妙的是 influence budget：在固定可信输入和随机性下，攻击者最多只能在 2^\(β+σ\) 条可观测轨迹中选择，而且每次执行的调用都必须通过 root policy——这是可证明的硬边界，不是靠感觉的过滤器。但要注意，零攻击成功的结果仍依赖人工介入，而攻击下 54%–74% 的任务完成率意味着你为安全付出了实实在在的效用代价。

rss · arXiv AI · 11月30日 05:00

**背景**: 间接 prompt injection 相当于 AI 界的 SQL 注入：agent 读取的网页、邮件或文档里藏着隐藏指令，模型分不清数据和指令，就乖乖照做。OWASP 把 prompt injection 列为 LLM 头号漏洞，而现有防御——输入过滤、工具白名单、人工审批——大多是启发式方法，自适应攻击一打就破。TRIDENT 的思路是在系统层而非模型层做安全：reference monitor 是操作系统安全里每个访问请求都必须经过的可信检查点，TRIDENT 把同样的思想用在了每个 LLM 输出上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2403.02691">[2403.02691] InjecAgent: Benchmarking Indirect Prompt ... Adaptive Attacks Break Defenses Against Indirect Prompt ... How Prompt Injection Attacks Compromise AI Agents in 2026 InjecAgent: Benchmarking Indirect Prompt Injections in Tool ... Indirect Prompt Injection: The LLM Supervisor Blind Spot Fooling AI Agents: Web-Based Indirect Prompt Injection ... Indirect prompt injection in large language models</a></li>
<li><a href="https://en.wikipedia.org/wiki/Reference_monitor">Reference monitor - Wikipedia</a></li>
<li><a href="https://atlan.com/know/prompt-injection-attacks-ai-agents/">How Prompt Injection Attacks Compromise AI Agents in 2026</a></li>

</ul>
</details>

**标签**: `#AI security`, `#prompt injection`, `#agentic AI`, `#LLM architecture`, `#reference monitor`

---

<a id="item-10"></a>
## [LLM Agent 攻克无界 RTL 证明，基线方法望尘莫及](https://arxiv.org/abs/2611.35233) ⭐️ 8.0/10

一篇新的 arXiv 论文（2611.35233）提出了一种 agentic LLM 方法，利用 proof graphs、行为建模和 spurious-loop search 构建 helper assertions，将有界 RTL 证明扩展到无界证明。在 13 个设计家族的 587 个目标属性中，平均证明率达到 80.5%，而最强基线仅为 36.4%，并且是唯一一个能证明 68.4K 行生产设计中全部 104 个目标的方法。 这很重要，因为形式验证长期受限于编写 helper assertions 这一依赖专家手工的瓶颈任务，而 LLM 在大型设计上大多失败。如果该方法能够泛化，将大幅缩短验证周期，使复杂芯片的形式签核变得可行，为采用它的 EDA 团队带来显著优势。 巧妙之处在于将问题表述为捕获目标属性与 helper assertions 之间依赖关系的 proof graph，然后利用该图上的进度度量作为 dense reward 来训练定制模型。在生产目标上，helper 增强的证明中位检查时间为 7.3 分钟，而仅靠证明引擎运行 12 小时后仍无法解决——这种鲜明对比凸显了所构建 helper 的价值。

rss · arXiv AI · 11月30日 05:00

**背景**: 形式验证检查芯片设计在所有可能输入下是否行为正确，但常常遇到瓶颈：有界证明只能保证在特定时钟周期数内的正确性，要使其无界则需要 helper assertions 来引导证明引擎。编写这些 helper 通常是由资深验证工程师完成的一门“黑暗艺术”，而 LLM 由于缺乏深层设计理解且容易产生虚假循环而难以胜任。本文通过为 LLM agent 提供一种结构化方式来逐步构建证明，利用 proof graphs 跟踪进度并避免死胡同，从而解决了这一难题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.35233">From Bounded to Unbounded RTL Proofs via Agentic Construction ...</a></li>
<li><a href="https://dvcon-proceedings.org/wp-content/uploads/sign-off-with-bounded-formal-verification-proofs.pdf">Sign-off with Bounded Formal Verification Proofs Formal Proof Convergence: Unproven and Bounded Results Sign-off with Bounded Formal Verification Proofs Formal Verification of RTL Implementation - 6.5950/6.5951 Formal Verification - ChipVerify From Bounded to Unbounded RTL Proofs via Agentic Construction ...</a></li>
<li><a href="https://alpinumconsulting.com/blogs/verification/formal-proof-convergence-unproven-bounded-results/">Formal Proof Convergence: Unproven and Bounded Results</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#RTL`, `#LLM-agents`, `#EDA`, `#proof-graphs`

---

<a id="item-11"></a>
## [Gemini 4 将神经网络权重写成代码：酷炫技巧还是死胡同？](https://weights-as-code.pages.dev/) ⭐️ 7.0/10

一位开发者构建了一个 LLM 实验，让 Gemini 4 以代码形式生成神经网络的初始权重，在 Hacker News 上引发了 491 分、164 条评论的热烈讨论。 这是一个有趣的的概念验证，但并非某些人炒作的那种范式转变。社区很快指出，生成的权重对梯度下降过于敏感，且与标准训练的比较并不公平——所以别指望它很快取代反向传播。 生成的网络在 98% 的情况下与蒙特卡洛模拟结果一致，但由于敏感性无法进一步微调，而且该方法仅在主语逐字出现时有效，会遗漏别名和多跳问题。

hackernews · umjunsik132 · 11月30日 13:00 · [社区讨论](https://news.ycombinator.com/item?id=50699217)

**背景**: Hypernetworks 是生成另一个网络权重的网络，而 Gödel machine 是假设性的自我改进程序。这个实验正处于两者的交叉点：使用 LLM 将权重写成代码是一种权重空间编程，其中 LLM 充当 hypernetwork。想法很巧妙，但实际障碍确实存在。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2306.06955">[2306.06955] A Brief Review of Hypernetworks in Deep Learning A brief review of hypernetworks in deep learning - Springer HyperNetworks - OpenReview (PDF) A brief review of hypernetworks in deep learning HyperNetworks - Google Research Hypernetwork modeling and topology of high-order interactions ...</a></li>
<li><a href="https://rikiyat.github.io/blog/weight-space-programming/">Sparks of Weight-Space Programming: LLMs can natively read ...</a></li>

</ul>
</details>

**社区讨论**: 评论者持怀疑态度：有人指出生成的网络对梯度下降过于敏感，另一个人说在相同可训练参数下的比较忽略了不可训练参数，还有第三个人指出了仅限逐字匹配的局限性。整体氛围是‘有趣但被过度炒作’。

**标签**: `#LLM`, `#neural-networks`, `#hypernetworks`, `#machine-learning`, `#hacker-news`

---

<a id="item-12"></a>
## [Anthropic 的 Mythos 将 AI 漏洞挖掘带入 GovCloud](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud) ⭐️ 7.0/10

Anthropic 宣布其漏洞发现工具 Mythos 以及 Opus 5.5 和 Sonnet 5.5 现已面向经过验证的美国公共部门网络防御者在 AWS GovCloud 中提供。这标志着该受限访问的安全模型首次在有限测试之外向政府团队开放。 这是一件大事，因为它将真正有能力的 AI 漏洞发现工具直接交到资源不足的政府防御者手中，可能有助于拉平与攻击者之间的差距。但真正的瓶颈不是发现漏洞，而是修复漏洞，这可能会带来更多麻烦而非英雄。 Mythos 绝非玩具——据报道，它以仅 50 美元的成本和六小时的计算时间，在广泛部署的安全软件中发现了一个存在 27 年的漏洞。GovCloud 部署在物理和逻辑上与标准 AWS 区域隔离，这正是敏感政府工作负载所需要的。

hackernews · lumpa · 11月30日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50701430)

**背景**: 把 Mythos 想象成一个永不休眠的 AI 漏洞赏金猎人。Anthropic 最初将其保密，因为它太擅长发现可利用的漏洞——那种可以被串联成供应链攻击的漏洞。现在，通过在 AWS GovCloud 中提供该工具，Anthropic 押注好人需要这个工具，而坏人无法滥用它。GovCloud 本身是 AWS 专为美国政府机构构建的专用区域，由美国公民运营，旨在满足严格的合规要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud">Verified U . S . public sector cyber defenders can... | Claude by Anthropic</a></li>
<li><a href="https://spoonai.me/posts/2026-05-04-anthropic-mythos-27year-vulnerability-en">Anthropic Mythos finds a 27-year-old vulnerability for $50 | spoonai</a></li>
<li><a href="https://aws.amazon.com/govcloud-us/">AWS GovCloud (US) - Amazon Web Services</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：一些人认为这对 CISA 是巨大胜利，并朝着将网络安全宣布为战略国家资产迈出了一步，而另一些人则担心供应商锁定以及修复数千个 AI 发现的漏洞的实际噩梦。一位用户打趣说“无知是福”，因为发现问题容易——修复问题才是难点。

**标签**: `#security`, `#AI`, `#government`, `#vulnerability-research`, `#cloud`

---

<a id="item-13"></a>
## [Google 让步：AI 训练政策在压力下逆转](https://techcrunch.com/2026/11/30/google-backtracks-on-controversial-ai-training-policy/) ⭐️ 7.0/10

Google 在消费者倡导者和一家律师事务所对其 AI 训练实践进行调查并提出批评后，逆转了一项有争议的 AI 训练政策。摘要未详细说明具体政策变化，但这一逆转标志着该公司在 AI 数据问题上罕见的公开让步。 这是一件大事，因为它表明公众压力和法律审查确实能迫使大型科技公司改变其 AI 数据实践——这在没有监管的情况下很少发生。如果 Google 在这里让步，其他用用户数据训练 AI 的公司应该对自己的政策感到紧张。 逆转发生在律师事务所调查之后，这表明真正的触发因素是法律风险，而不仅仅是公关危机。值得注意的是，据报道 Google 的 AI 训练退出控制并不影响 Search、AI Overviews 或 AI Mode，因此该公司仍保留了许多例外条款。

rss · TechCrunch AI · 11月30日 16:44

**背景**: 像许多 AI 公司一样，Google 使用大量数据训练其模型，包括公开的网络内容和用户交互。消费者倡导者认为，用户应该对自己的数据是否用于 AI 训练拥有更多控制权，律师事务所也开始调查这些做法是否违反隐私法。这不是 Google 第一次在 AI 隐私问题上头疼——过去像 AI Overviews 建议在披萨上涂胶水这样的失误已经损害了信任。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://futurism.com/google-ai-trained-humans">It Turns Out That Google &#x27;s AI Is Being Trained by an Army of Poorly...</a></li>
<li><a href="https://szymaniakdigital.co.uk/google-new-ai-training-opt-out/">Google &#x27;s New AI Training Opt-Out Could Also Remove Your Website...</a></li>
<li><a href="https://www.forbes.com/sites/jackkelly/2024/05/31/google-ai-glue-to-pizza-viral-blunders/">Google &#x27;s AI Recommends Glue on Pizza: What Caused These Viral...</a></li>

</ul>
</details>

**标签**: `#AI training`, `#Google`, `#privacy`, `#policy`, `#consumer advocacy`

---

<a id="item-14"></a>
## [Amazon 推出 Quick Docs、Sheets 和 Slides，用 AI agent 挑战 Microsoft 和 Google](https://techcrunch.com/2026/11/30/amazon-launches-ai-native-docs-sheets-and-slides-to-challenge-microsoft-and-google/) ⭐️ 7.0/10

AWS 周一发布了 Quick Docs、Quick Sheets 和 Quick Slides，这是一套围绕 &\#x27;Quick&\#x27; AI agent 构建的 AI 原生生产力套件，agent 可以主动参与文档、电子表格和演示文稿。这些工具旨在让人类和 agent 在云端从初稿到最终版本全程协作。 这是对 Microsoft 365 和 Google Workspace 的一次真正竞争冲击，但 Amazon 进入的是一个切换成本极高的市场，而且来得有点晚。agent 优先的架构是差异化所在——如果 Quick agent 真能持续更新项目并在文件内回复评论，那就比在 Word 上外挂一个 chatbot 有意义得多。 该套件采用 agent 优先架构和实时数据连接，让连接的 agent 持续更新项目并在文件内留下或回复评论。值得注意的是，Amazon 用 AI coding agent 帮助构建这些应用本身——这是不错的 dogfooding，但也让人好奇代码中有多少人工审查。

rss · TechCrunch AI · 11月30日 13:47

**背景**: 把 Microsoft 365 和 Google Workspace 想象成大家办公的两大园区。Amazon 已经拥有许多公司运行的云基础设施（AWS），但一直没有真正的文档应用。Quick 是它改变这一点的尝试：让 AI agent 成为办公套件的一等公民，而不只是侧边栏助手。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work">AWS Quick : One AI workspace for work, starting on your PC</a></li>
<li><a href="https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides">Amazon launches AI office apps to challenge Microsoft... | The Verge</a></li>
<li><a href="https://noti.group/aws-enters-productivity-software-market-with-ai-powered-apps/">AWS Enters Productivity Software Market with AI -Powered Apps</a></li>

</ul>
</details>

**标签**: `#AI`, `#productivity`, `#Amazon`, `#cloud`, `#competition`

---

<a id="item-15"></a>
## [Allen AI 的 Olmicro：小型混合模型，完全开源](https://huggingface.co/blog/allenai/olmicro) ⭐️ 7.0/10

Allen AI 发布了 Olmicro，一套五个完全开源的混合基础语言模型，参数从 275M 到 2.7B，并在 Hugging Face 上提供了所有中间 checkpoint、训练代码和评估结果。 这对预算有限的研究者来说是个大新闻：Olmicro 提供了小型模型的完整训练生命周期，而不仅仅是最终模型，因此你可以在不烧钱的情况下研究语言模型如何学习。 这里的“混合”可能指的是混合架构或训练目标，但真正的亮点是完整的训练状态——每个中间 checkpoint 和优化器状态——这在开源发布中也很罕见。

rss · Hugging Face Blog · 11月30日 16:17

**背景**: Allen AI \(Ai2\) 是一家非营利研究机构，一直通过 OLMo 等项目推动开源 AI。Olmicro 是他们最新的努力，旨在让整个模型开发过程透明化，从数据到训练再到评估。可以把它看作小型语言模型的“食谱书”，而不仅仅是做好的蛋糕。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://allenai.org/blog/olmicro">Introducing Olmicro : Small, efficient hybrid models built in the open</a></li>
<li><a href="https://huggingface.co/collections/allenai/olmicro">Olmicro - a allenai Collection</a></li>
<li><a href="https://github.com/allenai/olmicro">GitHub - allenai / olmicro · GitHub</a></li>

</ul>
</details>

**标签**: `#machine-learning`, `#models`, `#efficiency`, `#open-source`, `#hugging-face`

---

<a id="item-16"></a>
## [NVIDIA 的 AutoFA：让 AI 自我诊断失败](https://huggingface.co/blog/nvidia/autofa) ⭐️ 7.0/10

NVIDIA 发布了 AutoFA，这是一个研究预览工具，通过自顶向下的分类法分析评估运行结果以诊断已知的失败模式，详情见 Hugging Face 博客文章。GitHub 仓库警告称该工具尚未生产就绪，其 AI 生成的发现可能不完整或不准确。 这很重要，因为调试 AI 模型仍然是一门玄学，而一种系统化定位失败模式的方法可以为团队节省无数小时。但由于它只是研究预览版且存在准确性警告，所以先别急着扔掉你手动评估的流程。 AutoFA 使用两个互补的视角：针对已知失败模式的自顶向下分类法，以及（推测）针对未知模式的自底向上方法（尽管内容未明确说明）。NVIDIA 坦诚承认发现由 AI 生成且可能出错，这一点令人耳目一新。

rss · Hugging Face Blog · 11月30日 13:56

**背景**: 把 AutoFA 想象成 AI 模型的拼写检查器：它不只是告诉你模型失败了，还试图归类失败的原因。NVIDIA 将其定位为研究工具，所以这更像是窥探他们内部调试流程的窗口，而非成熟产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/blog/nvidia/autofa">AutoFA : Towards Targeted AI Improvement</a></li>
<li><a href="https://github.com/NVIDIA/AutoFA">GitHub - NVIDIA / AutoFA : Research preview: Diagnose known failure...</a></li>

</ul>
</details>

**标签**: `#AI`, `#machine learning`, `#fine-tuning`, `#NVIDIA`, `#Hugging Face`

---

<a id="item-17"></a>
## [OpenAI 的 GPT-6.2 Astra 破解了 200 年艺术谜案](https://techcrunch.com/2026/11/30/openais-latest-model-cracked-a-historical-mystery-thats-a-warning-for-the-future/) ⭐️ 6.0/10

历史学家 Mark Humphries 让 OpenAI 最新模型 GPT-6.2 Astra 识别耶鲁馆藏的一本 1808 年匿名速写本的作者，模型仅用 22 分钟就锁定法国贵族 Louis-Guy-Charles-Guillaume de Rohan-Chabot。随后 Humphries 通过笔迹、日期、地点以及一本日记中对 Fort St. Joseph 素描的描述，确认了这一归属。 这是 LLM 作为档案研究助手的一次真正令人印象深刻的演示——不是因为模型“理解”历史，而是因为它能以远超人类的速度暴力交叉比对冷门档案。真正的重点不是谜案被破解，而是 AI 正在悄然成为人文学科的工具，忽视它的历史学家会被善用它的同行甩在身后。 模型不只是猜出一个名字——它还引导 Humphries 找到一本被遗忘的旅行日记来佐证匹配，这种横向的档案跳跃通常需要研究者花费数月。但要注意前提：模型仍需要人类历史学家来验证结论，所以这是增强，不是自动化。

rss · TechCrunch AI · 11月30日 20:09

**背景**: 匿名历史艺术品的归属鉴定是经典的侦探工作：比对笔迹、纸张、日期、旅行记录和来源，直到一个名字浮现。通常这需要数月翻查档案。而这次，一个 LLM 在不到半小时内完成了繁琐的交叉比对，这正是“对未来的警告”这一框架的由来——如果 AI 能做这个，人文学科还有什么即将被自动化？

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/30/openais-latest-model-cracked-a-historical-mystery-thats-a-warning-for-the-future/">OpenAI&#x27;s latest model cracked a historical mystery. That&#x27;s a ...</a></li>
<li><a href="https://applescoop.org/story/gpt-6-2-astra-historical-mystery-solved-what-it-found">GPT-6.2 Astra solved a historical mystery: what it found</a></li>
<li><a href="https://tech.news.am/en/news/8233">AI helped a historian solve the mystery of an 1808 sketchbook ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLM`, `#historical research`, `#OpenAI`, `#AI capabilities`

---

<a id="item-18"></a>
## [Apple 付费新闻出版商，让 Siri 更智能](https://techcrunch.com/2026/11/30/apple-strikes-deals-with-news-publishers-to-make-siri-ai-more-useful/) ⭐️ 6.0/10

Apple 宣布与包括 Associated Press、CNN、BBC、The Washington Post 和 The Atlantic 在内的主要新闻出版商达成商业合作，授权 Siri AI 使用其过往和实时报道内容。 这是一步聪明的防御性举措：当 OpenAI 等公司陷入版权诉讼时，Apple 通过付费授权绕开问题，并将 Siri 定位为可信赖的新闻助手。这虽然不能单独赢得 AI 竞赛，但相比在法庭上缠斗的竞争对手，Apple 获得了更清晰的法律路径和更好的用户体验。 这些协议涵盖全球出版商的存档和实时报道，Siri AI 的回复将直接引用授权内容。值得注意的是，Apple 将其定位为“商业合作”而非合理使用，从而避开了困扰其他 AI 公司的法律模糊性。

rss · TechCrunch AI · 11月30日 15:05

**背景**: 多年来，AI 公司一直在未经许可的情况下抓取新闻内容来训练模型和生成答案，这引发了备受瞩目的诉讼，例如 The New York Times 起诉 OpenAI 和 Microsoft。Apple 的做法不同：它不是在法庭上抗争，而是向出版商开支票，这可能为 AI 公司未来如何授权内容开创先例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.apple.com/newsroom/2026/11/apple-partnerships-expand-access-to-news-content-in-siri-ai-responses/">Apple partnerships expand access to news content in Siri AI ...</a></li>
<li><a href="https://www.techbuzz.ai/articles/apple-signs-news-licensing-deals-to-power-siri-ai-responses">Apple Signs News Licensing Deals to Power Siri AI Responses</a></li>
<li><a href="https://www.theverge.com/tech/1046453/apple-siri-ai-associated-press-cnn-bbc">Apple’s improving Siri AI responses through licensing ... | The Verge</a></li>

</ul>
</details>

**标签**: `#Apple`, `#Siri`, `#AI`, `#news media`, `#content licensing`

---

<a id="item-19"></a>
## [Nuvacore：成立 8 个月的 CPU 初创公司估值达 22 亿美元](https://techcrunch.com/2026/11/30/next-gen-cpu-startup-nuvacore-hits-2-2b-valuation/) ⭐️ 6.0/10

Nuvacore，一家成立仅 8 个月的 CPU 初创公司，由前 Apple、Qualcomm 和 Nuvia 工程师创立，在 Coatue 领投的 Series A 轮融资中筹集了 2 亿美元，估值达到 22 亿美元。 这是一个大事件，因为它表明投资者仍然愿意在未经证实的硬件初创公司上押注巨额资金——尤其是那些拥有明星团队背景的公司。但由于芯片仍处于“设计早期阶段”，这也提醒人们：在芯片行业，炒作往往比产品早了好几年。 Nuvacore 承诺打造高能效 CPU，并采用非传统的“Core First”IP 设计策略，但公司仍处于设计早期阶段，尚无流片成功的芯片。创始团队包括 Gerard Williams III、John Bruno 和 Ram Srinivasan——正是 Qualcomm 以 14 亿美元收购的 Nuvia 背后的同一批人。

rss · TechCrunch AI · 11月30日 14:11

**背景**: Nuvia 是一家由前 Apple 芯片架构师创立的 CPU 初创公司，Qualcomm 于 2021 年以 14 亿美元收购了它；其技术现在用于 Qualcomm 的 PC 芯片。Nuvacore 本质上是该团队的重聚，旨在从头构建一种新型 CPU。Series A 通常是种子轮之后的首次重大融资，但成立仅 8 个月就以 22 亿美元估值筹集 2 亿美元，即使对热门 AI 初创公司来说也极为罕见。Coatue 是一家知名的科技投资公司，曾投资 ByteDance 和 DoorDash 等公司。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/pc-components/cpus/legendary-qualcomm-apple-and-nuvia-alumni-form-new-cpu-startup-nuvacore-promises-to-rewrite-the-rules-of-silicon">Legendary Qualcomm, Apple, and Nuvia alumni form new CPU startup ...</a></li>
<li><a href="https://techcrunch.com/2026/11/30/next-gen-cpu-startup-nuvacore-hits-2-2b-valuation/">Next-gen CPU startup Nuvacore hits $2.2B valuation | TechCrunch</a></li>
<li><a href="https://en.wikipedia.org/wiki/Coatue_Management">Coatue Management - Wikipedia</a></li>

</ul>
</details>

**标签**: `#startups`, `#semiconductors`, `#CPU`, `#venture-capital`, `#hardware`

---

<a id="item-20"></a>
## [OpenAI 反击 Apple，商业秘密法律战升级](https://www.theverge.com/ai-artificial-intelligence/1046922/openai-apple-trade-secrets-countersuit) ⭐️ 6.0/10

OpenAI 周五在 California 对 Apple 提起反诉，指控 Apple 通过一名前 OpenAI 员工窃取机密信息，并从事反竞争行为，包括使用“威胁和胁迫”破坏供应商关系。 这很重要，因为它表明 AI 人才和知识产权战争正在演变成全球两家最有价值公司之间的公开法律战。这也让 Apple 自身的竞争策略受到审视，可能招致监管审查。 反诉特别声称 Apple 使用“威胁和胁迫”来损害 OpenAI 的供应商关系——这一辛辣指控超出了典型的商业秘密纠纷。值得注意的是，该文件在 Apple 最初诉讼几个月后提交，表明 OpenAI 是在进攻，而不仅仅是防守。

rss · The Verge AI · 11月30日 19:14

**背景**: 商业秘密诉讼本质上是公司之间关于被盗配方的争斗——在科技领域，这意味着机密代码、算法或商业计划。Apple 几个月前起诉 OpenAI 声称其窃取秘密；现在 OpenAI 说“你也干了”，并加入反垄断角度。反垄断反诉是一种常见的法律策略：如果你无法击败原始索赔，就辩称诉讼本身是反竞争武器。这是一场经典的公司法律争斗，而非技术突破。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.justice.gov/archives/atr/strategic-abuse-antitrust-laws">Antitrust Division | The Strategic Abuse Of The Antitrust Laws</a></li>
<li><a href="https://www.academia.edu/96052574/Anticompetitive_Litigation_and_Antitrust_Liability">(PDF) Anticompetitive Litigation and Antitrust Liability</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#Apple`, `#trade secrets`, `#legal`, `#antitrust`

---