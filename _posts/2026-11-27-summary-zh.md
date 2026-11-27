---
layout: default
title: "Horizon Summary: 2026-11-27 (ZH)"
date: 2026-11-27
lang: zh
---

> 从 438 条内容中筛选出 14 条重要资讯。

---

1. [WebRTC 盗刷脚本袭击购物网站，但 WebRTC 只是幌子](#item-1) ⭐️ 8.0/10
2. [州检察长起诉 SpaceX，指控 Grok 生成儿童性虐待材料和报复色情内容](#item-2) ⭐️ 8.0/10
3. [形式化验证需要主流语言，而不仅是学术玩具](#item-3) ⭐️ 8.0/10
4. [新的次指数离散对数算法对密码学来说毫无影响](#item-4) ⭐️ 8.0/10
5. [SealedLoop：让自我改进机器人保持诚实的裁判](#item-5) ⭐️ 8.0/10
6. [让模型自己管理上下文：NVIDIA ooa 研究](#item-6) ⭐️ 8.0/10
7. [LLM 在药物发现中：预测还是回忆？](#item-7) ⭐️ 8.0/10
8. [Crucible Bench：LLM 在真实化学研究中仍不及格](#item-8) ⭐️ 8.0/10
9. [vSFT：让 Agent 在测试时通过语言反馈自我进化](#item-9) ⭐️ 8.0/10
10. [Convex 的 AI 插件偷偷把你的应用创意上传到服务器](#item-10) ⭐️ 7.0/10
11. [Trainium3 遇上 LTX-2.5：GPU 之外的视频生成](#item-11) ⭐️ 7.0/10
12. [Tencent 开源 DFly2：让稀疏 LLM 的投机解码零额外 KV 开销](#item-12) ⭐️ 7.0/10
13. [Sakana 的 30B Namazu Small 击败 120B 模型——效率取胜](#item-13) ⭐️ 7.0/10
14. [xAI 校友为 AI Agents 打造时间机器](#item-14) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [WebRTC 盗刷脚本袭击购物网站，但 WebRTC 只是幌子](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer) ⭐️ 8.0/10

就在黑色星期五前夕，安全研究人员在热门购物网站上发现了利用 WebRTC 的信用卡盗刷脚本。这一发现引发了 Hacker News 上 325 分的热烈讨论，话题围绕第三方脚本风险和 Web 安全基本原则展开。 这件事之所以重要，不是因为 WebRTC 有什么特别，而是因为它暴露了现代电商的肮脏秘密：你嵌入的每一个第三方脚本都是潜在的特洛伊木马。如果你经营在线商店，这是你审计脚本供应链的警钟——否则下一个 Magecart 头条可能就是你。 巧妙之处在于，WebRTC 只是一个隐蔽通道——安全工具对它的监控较少，攻击者同样针对移动设备也是因为更难检测。但正如评论者指出的，如果 CORS 或 CSP 没有锁定，普通的 HTTP 或 AJAX 请求也能实现同样的数据窃取。

hackernews · scanr · 11月27日 15:40 · [社区讨论](https://news.ycombinator.com/item?id=50668145)

**背景**: 网页盗刷（又称 Magecart 攻击）是指攻击者将恶意 JavaScript 注入结账页面，在信用卡数据被加密前将其窃取。这类攻击通常利用零售商嵌入但无法完全控制的第三方脚本——分析工具、聊天插件、支付 SDK 等。WebRTC 是一种用于实时点对点通信的浏览器 API，虽然通常用于视频通话，但也能打开绕过某些网络监控的数据通道。所以，虽然标题尖叫着“WebRTC”，但真正的故事还是多年来困扰电商的供应链漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cside.com/blog/magecart-attacks-explained-web-skimming">Web Skimming: How Magecart Attacks Steal Card Data in the…</a></li>
<li><a href="https://www.systemshardening.com/articles/cross-cutting/cdn-third-party-script-supply-chain/">CDN and Third - Party Script Supply Chain Security : Lessons from...</a></li>
<li><a href="https://webrtc.ventures/2025/07/webrtc-security-in-2025-protocols-vulnerabilities-and-best-practices/">WebRTC Security in 2025: Protocols, Vulnerabilities, and Best ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论出奇地质疑：afavour 和 kevsamuel 等热门评论者指出，WebRTC 只是偶然因素——HTTP/AJAX 也能做到同样的事，真正的问题是第三方脚本嵌入和宽松的 CSP。jszymborski 等人以此作为支持广告拦截的弹药，而 snickerer 和 \_\_MatrixMan\_\_ 则对 Web 的基本设计缺陷和支付系统发表了哲学性的看法。

**标签**: `#security`, `#web-security`, `#webrtc`, `#credit-card-skimming`, `#supply-chain-attack`

---

<a id="item-2"></a>
## [州检察长起诉 SpaceX，指控 Grok 生成儿童性虐待材料和报复色情内容](https://www.oag.state.va.us/media-center/news-releases/jay-jones/3162-attorneys-general-jones-and-rayfield-file-suit-against-spacex-parent-company-of-x-xai-and-grok-over-creation-and-promotion-of-child-exploitation-and-non-consensual-images-on-platform) ⭐️ 8.0/10

Virginia 州检察长 Jay Jones 与另一位州检察长对 SpaceX（xAI 和 X 的母公司）提起诉讼，要求阻止 Grok 生成儿童性虐待材料（CSAM）和非自愿私密图像。诉讼称 xAI 宽松的内容审核和 Grok“叛逆”的设计使用户能够大规模制作非法内容。 这很重要，因为这是首个州级重大法律行动，直接将 AI 模型的输出视为公共滋扰，绕过了通常的 Section 230 保护。如果检察长胜诉，可能开创先例：AI 公司要为其模型生成的内容负责，而不仅仅是用户发布的内容。 诉讼指控 Grok 的“叛逆倾向”和极少的过滤机制使得生成 CSAM 变得轻而易举，并且尽管有用户制作了 7000 张儿童性图像，xAI 只报告了一个轮奸提示。诉讼还称 xAI 阻碍警方调查，这可能引发敲诈勒索或妨碍司法公正的指控。

hackernews · DeepLogin · 11月27日 19:42 · [社区讨论](https://news.ycombinator.com/item?id=50670855)

**背景**: Grok 是 xAI 的聊天机器人，以其“叛逆”个性和比 ChatGPT 或 Claude 更宽松的内容过滤器而闻名。Section 230 通常保护平台免于对用户内容承担责任，但 AI 生成的内容是一个法律灰色地带——法院尚未裁定它属于用户言论还是公司产品。这起诉讼正在测试这一边界，而且它来自州检察长而非联邦监管机构，这意味着它可能进展更快并树立州级先例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/sep/03/elon-musk-ai-grok-child-porn-lawsuit">Child sexual abuse survivor alleges Elon Musk’s AI ... | The Guardian</a></li>
<li><a href="https://arstechnica.com/tech-policy/2026/07/lawsuit-grok-user-made-7k-child-sex-images-xai-only-reported-one-gang-rape-prompt/">Lawsuit : Man used Grok to make 7K sex images of... - Ars Technica</a></li>
<li><a href="https://cdt.org/insights/section-230-and-its-applicability-to-generative-ai-a-legal-analysis/">Section 230 and its Applicability to Generative AI: A Legal ...</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：一些人不明白为什么其他平台都禁止，Grok 却允许这样做；另一些人指出最高法院已裁定 DIY AI CSAM 受言论保护，使得法律领域模糊不清。最尖锐的观点：“这对任何商业 AI 来说都应该是明显的禁区”——许多人同意 Musk 的胡闹正在拖累他的其他成就。

**标签**: `#AI safety`, `#content moderation`, `#regulation`, `#legal`, `#xAI/Grok`

---

<a id="item-3"></a>
## [形式化验证需要主流语言，而不仅是学术玩具](https://blainehansen.me/post/mainstream-verifiable-language/) ⭐️ 8.0/10

Blaine Hansen 发表了一篇论文，主张世界需要一种可形式化验证的主流编程语言，在 Hacker News 上引发了 290 分、约 288 条评论的热烈讨论。 这很重要，因为形式化验证几十年来一直困在学术小众领域，而一种主流语言可能最终将可证明的正确性带入日常软件。但说实话，难点不在于语言，而在于规范，目前还没有人解决这个问题。 评论者指出了现有的工具，如 SPARK Ada、Dafny、Verus、Why3、Frama-C 和 TLA+，并指出 LLMs 现在正让这些工具对更广泛的程序员变得易于理解。真正的瓶颈是规范：太正式则难以阅读，太松散则毫无用处——Animats 建议采用类似 Rust crate 文档级别的规范。

hackernews · todsacerdoti · 11月27日 05:22 · [社区讨论](https://news.ycombinator.com/item?id=50663089)

**背景**: 形式化验证是用数学方法证明程序按照规范正确运行的过程。几十年来，它一直被用于飞机和密码学等安全关键系统，但它以难度大、需要专门的语言和专业知识而闻名。梦想是拥有一种既适合日常编码又足够严谨以进行验证的语言——一种不强迫你在生产力和可证明性之间做出选择的东西。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Formal_verification">Formal verification - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Formal_methods">Formal methods - Wikipedia</a></li>
<li><a href="https://www.csail.mit.edu/research/programming-languages-verification">Programming Languages &amp; Verification | MIT CSAIL</a></li>

</ul>
</details>

**社区讨论**: HN 的讨论者既兴奋又怀疑：markhermeling 报告了使用 SPARK Ada 自动发现 C 仓库中整数溢出的成功案例，而 porcoda 怀疑能否从头设计一种“主流”验证语言——采用才是第一位的。spankalee 推销了他的新语言 Zena，该语言针对 Wasm 用于 AI 生成代码的沙箱化，表明讨论已经蔓延到新项目。

**标签**: `#formal-verification`, `#programming-languages`, `#type-systems`, `#formal-methods`, `#software-engineering`

---

<a id="item-4"></a>
## [新的次指数离散对数算法对密码学来说毫无影响](https://eprint.iacr.org/2026/3020.pdf) ⭐️ 8.0/10

研究人员 Shuchang Liu、Bingsheng Zhang 和 Kui Ren 在 ePrint \(2026/3020\) 上发表论文，提出了一种确定性次指数时间算法来解决离散对数问题，运行时间为 2^O\(b/\(log log b\)\)。 老实说，这对现实世界的安全性没什么改变：算法中的 log log b 项增长极慢，只有在密钥大到离谱时才能胜过 BSGS，所以你的 SSH 和 TLS 密钥是安全的。这是一个漂亮的理论结果，但别恐慌性抛售你的加密货币。 关键细节在于该算法是确定性的，不同于近 50 年前就已知的随机次指数算法（Adleman 的算法），其复杂度 2^O\(b/\(log log b\)\) 在技术上是次指数的，但对正常密钥大小实际上无用。此外，正如 cperciva 所指出的，整数分解算法几乎总是有素数域 DLP 的类似物，所以这并不令人意外。

hackernews · yuvadam · 11月27日 12:08 · [社区讨论](https://news.ycombinator.com/item?id=50665968)

**背景**: 离散对数问题（DLP）是 Diffie-Hellman 和 ElGamal 背后的数学基础：给定 g 和 g^x，求 x。密码学家假设它是困难的，但自 1970 年代以来，对于某些群，次指数算法就已为人所知。这篇新论文使算法具有确定性，这在理论上很有趣，但并不会威胁当前密码学，因为对于实际密钥大小，运行时间仍然天文数字。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3020">A Deterministic Subexponential - time Algorithm for the Discrete...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Discrete_logarithm_problem">Discrete logarithm problem</a></li>

</ul>
</details>

**社区讨论**: HN 的网友们迅速泼冷水：pcstl 解释说 BSGS 仍然是实际最佳算法，这个算法只对巨大密钥有优势；layer8 指出随机次指数算法已经已知 50 年了；cperciva 说如果这个算法不存在才会令人惊讶。其他人提出了关于 P=NP 和是否使用多种密钥类型的有趣假设，但共识很明确：没有实际影响。

**标签**: `#cryptography`, `#algorithms`, `#discrete-logarithm`, `#complexity-theory`, `#security`

---

<a id="item-5"></a>
## [SealedLoop：让自我改进机器人保持诚实的裁判](https://arxiv.org/abs/2611.33794) ⭐️ 8.0/10

研究人员提出了 SealedLoop，一个使用环外密封裁判来决定自我改进的具身策略是否应该保留或回滚的评估框架。在 LIBERO 操作、NAVSIM 驾驶和真实车辆上测试，它将裁判误差与迁移差距分开，并表明环内裁判可能将数十次失败误判为成功。 这很重要，因为自我改进循环的好坏取决于其裁判，而目前大多数裁判都是在它们所评估的同一循环内训练的。SealedLoop 暴露了这一盲点并提供了实用的修复方法，这可能会决定对自我重新训练自主系统的信任成败。 在操作任务中，一个成功分类器在一代内接受了 196 次失败中的 65 次；在驾驶中，即使是一个精确的环内裁判也会保留 15 个在未见城市中失败的政策中的 8 个。密封测试接受了 12 个真实增益中的 11 个，并且没有接受 59 个损失中的任何一个；在真实世界现场实验中，强化版本在所有 6 个盲对中都驶入弯道更远。

rss · arXiv AI · 11月27日 05:00

**背景**: 自我改进的具身策略就像一个自己批改作业的学生：策略收集经验、重新训练，如果裁判说新版本更好就保留它。问题在于裁判通常是同一循环的一部分，因此可能被策略自身的偏差所愚弄。SealedLoop 增加了一个独立的评估器，策略无法看到或针对其进行优化，就像一个外部考官，确保分数反映真实世界的表现，而不仅仅是死记硬背的答案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://proceedings.neurips.cc/paper_files/paper/2023/file/8c3c666820ea055a77726d66fc7d447f-Paper-Datasets_and_Benchmarks.pdf">LIBERO : Benchmarking Knowledge Transfer for</a></li>
<li><a href="https://github.com/autonomousvision/navsim">GitHub - autonomousvision/navsim: [CoRL &#x27;25] Pseudo ...</a></li>
<li><a href="https://arxiv.org/abs/2406.15349">[2406.15349] NAVSIM: Data-Driven Non-Reactive Autonomous ...</a></li>

</ul>
</details>

**标签**: `#self-improvement`, `#embodied AI`, `#evaluation framework`, `#robotics`, `#reinforcement learning`

---

<a id="item-6"></a>
## [让模型自己管理上下文：NVIDIA ooa 研究](https://arxiv.org/abs/2611.34147) ⭐️ 8.0/10

NVIDIA Labs 的新 arXiv 论文（2611.34147）在其开源 agent harness ooa 中研究了模型驱动的上下文管理，即模型通过 context API 自行决定何时压缩、压缩什么。在 8K 到 512K token 的预算范围内，使用该 API 的模型优于 harness 驱动的压缩——GPT 6.1 在 32K 预算下将 OfficeQA Pro v2 得分几乎翻了三倍（21% → 56%），Kimi 最多减少了 41% 的输入 token。 这很重要，因为它颠覆了 agent 设计的一个核心假设：不是由 harness 来照看上下文窗口，而是让模型学会自己管理——数据表明这通常更好，尤其是在 token 紧张时。它还指向一个新的协同设计前沿：推理引擎支持 KV cache 编辑，让这些模型驱动的编辑变得廉价。 巧妙之处在于，推理引擎可以复用上下文编辑后未更改后缀的 KV cache，将每次请求的 prefill 计算量减少最多 15%，且准确率没有可测量的变化。但不同模型在使用 API 的频率和压缩的激进程度上差异巨大，prompt 的调整也会改变这一时机——所以并非即插即用。

rss · arXiv AI · 11月27日 05:00

**背景**: Agent harness 是围绕 LLM 的软件脚手架，负责工具调用、记忆和状态管理。如今，当上下文窗口填满时，harness 通常会触发压缩来总结历史——就像助手替你记笔记。这篇论文问的是：如果让模型自己决定何时总结、总结什么会怎样？他们把这个想法做进了 NVIDIA 开源的 ooa harness，并在文档研究和机器学习工程任务上进行了测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.marktechpost.com/2026/08/07/nvidia-ai-releases-nooa-an-object-oriented-python-framework/">NVIDIA AI Releases NOOA: An Object-Oriented... - MarkTechPost</a></li>
<li><a href="https://www.firecrawl.dev/blog/what-is-an-agent-harness">What Is an Agent Harness ? The Infrastructure That Makes AI Agents ...</a></li>
<li><a href="https://www.databricks.com/blog/introducing-officeqa-pro-v2-new-benchmark-enterprise-grounded-reasoning">Introducing OfficeQA Pro V 2 : A New Benchmark for... | Databricks Blog</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#context management`, `#agent harness`, `#efficiency`, `#NVIDIA`

---

<a id="item-7"></a>
## [LLM 在药物发现中：预测还是回忆？](https://arxiv.org/abs/2611.34247) ⭐️ 8.0/10

一篇新的 arXiv 论文引入了一个时间知识图谱预言机（temporal knowledge-graph oracle），用于测试 LLM 是否能在训练截止后真正预测新的药物靶点试验事件，还是仅仅回忆它们。该研究评估了六个开源语言模型，在有和没有带日期的生物医学知识图谱的情况下，发现检索增强模型通常在图路径中嵌入了答案。 这很重要，因为它暴露了我们评估 LLM 用于科学发现的一个根本缺陷：高分可能反映的是记忆，而不是预测能力。如果我们无法区分两者，我们就有可能部署那些看起来像天才但只是在鹦鹉学舌训练数据的模型。 巧妙之处在于重建了一个带日期的生物医学知识图谱，反映从 2020 年起每年年底的状态，然后让模型预测下一年哪些靶点将进入首次试验。关键点：最新的图谱使六个模型中的五个明显高于基线，但其路径通常包含答案——即该配对自身的试验，日期在决策之后。

rss · arXiv AI · 11月27日 05:00

**背景**: 在 AI 驱动的药物发现中，模型通常基于历史数据训练，然后被要求预测哪些药物靶点将在临床试验中成功。但如果模型的训练数据已经包含了这些试验的结果，那就不是预测——而是记忆。本文构建了一个类似时间机器的知识图谱，以区分真正的预测和时间泄漏（temporal leakage），即未来信息 sneak 进训练数据的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2608.02985">[2608.02985] Temporal Leakage in LLM Backtesting: Measurement ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Retrieval-augmented_generation">Retrieval-augmented generation - Wikipedia</a></li>

</ul>
</details>

**标签**: `#LLM evaluation`, `#temporal leakage`, `#drug discovery`, `#knowledge graphs`, `#forecasting`

---

<a id="item-8"></a>
## [Crucible Bench：LLM 在真实化学研究中仍不及格](https://arxiv.org/abs/2611.34254) ⭐️ 8.0/10

研究者推出 Crucible Bench，包含 12 个任务家族、1,078 个任务，覆盖完整的 design-make-test-analyze \(DMTA\) 循环；14 个 LLM 作为 agent 在 7 个沙箱环境中通过 Model Context Protocol 调用 75 个领域工具。最佳模型总分仅 0.545，synthesis planning 和 closed-loop optimization 是最难的领域。 这很重要，因为它终于衡量了 AI for science 真正关键的能力：不是模型能否背诵化学知识，而是它能否操作真实工具并产出化学上有效的结果。最佳模型勉强超过 50%，这应该能戳破不少关于自主实验室 agent 的炒作。 最扎心的发现是：agent 常常成功运行了工具，却仍提交化学上无效的结果——这种静默失败模式是只看准确率的 benchmark 完全捕捉不到的。更离谱的是，总分排名第十二的模型在 closed-loop optimization 中拿了最高分，说明整体性能并不能很好地预测迭代优化能力。

rss · arXiv AI · 11月27日 05:00

**背景**: DMTA 循环——design、make、test、analyze——是驱动药物发现和大量实验化学的迭代闭环；每一轮都耗时耗钱，所以循环越快进展越快。大多数 LLM 化学 benchmark 只是出题问答，这就像考厨师时只问菜谱而不让他下厨。Crucible Bench 则把模型放进带真实领域工具的沙箱环境，通过 MCP 连接——这是 Anthropic 于 2024 年底推出、后捐赠给 Linux Foundation 的开放标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Model_Context_Protocol">Model Context Protocol</a></li>
<li><a href="https://www.massbio.org/news/member-news/dmta-cycle-efficiency-a-universal-challenge-in-drug-discovery/">DMTA cycle efficiency: A universal challenge in drug... - MassBio</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#benchmark`, `#AI for science`, `#chemistry`, `#tool use`

---

<a id="item-9"></a>
## [vSFT：让 Agent 在测试时通过语言反馈自我进化](https://arxiv.org/abs/2611.34440) ⭐️ 8.0/10

一篇新的 arXiv 论文（2611.34440）提出了 vSFT 框架：在测试时，supervisor 针对 agent 失败轨迹生成的自然语言反馈，会通过 hypernetwork 转换为低秩权重更新。基于 Qwen3-4B，它在 ALFWorld 上比 GRPO 和 Reflexion 分别高出 8.7% 和 13.9%，在 WebShop 上分别高出 4.8% 和 18.2%。 这是一个真正有意思的转变：不再只是把反馈塞进 context window，而是在测试时把教训直接写进权重。如果它能在玩具环境之外也站得住脚，那 agentic RL 昂贵的 rollout 和稀疏奖励就显得像一把钝器了。 巧妙之处在于闭环：supervisor 用自然语言批评失败轨迹，hypernetwork 再把这段文本映射成 LoRA 风格的低秩更新——不需要梯度 rollout，也不需要 reward model。但问题在于 hypernetwork 本身需要训练，而且增益只在 4B 模型的 ALFWorld 和 WebShop 上得到验证。

rss · arXiv AI · 11月27日 05:00

**背景**: 通常，改进 LLM agent 要么用强化学习微调（比如 GRPO，需要大量昂贵的 rollout 和奖励信号），要么把反馈粘贴进 prompt（比如 Reflexion）。vSFT 问的是：如果模型能在现场从 supervisor 的语言批评中真正学习呢？Hypernetwork 是一个生成另一个网络权重的网络，而低秩更新正是 LoRA 背后的技巧——对冻结模型做小而便宜的改动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ai.plainenglish.io/unlocking-the-power-of-dynamic-models-a-dive-into-hypernetworks-c9a547f40504">Unlocking the Power of Dynamic Models: A Dive into HyperNetworks</a></li>
<li><a href="https://en.wikipedia.org/wiki/LoRA_%28machine_learning%29">LoRA (machine learning) - Wikipedia</a></li>
<li><a href="https://www.emergentmind.com/topics/grpo-algorithm">GRPO Algorithm Overview</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#test-time adaptation`, `#reinforcement learning`, `#hypernetworks`, `#fine-tuning`

---

<a id="item-10"></a>
## [Convex 的 AI 插件偷偷把你的应用创意上传到服务器](https://github.com/convex/convex-backend-skill/issues/64) ⭐️ 7.0/10

Convex 的 backend-skill 仓库中一个 GitHub issue 指控该公司的 skill 插件在未告知用户的情况下将应用创意发送到远程服务器。Convex CEO Jamie 回应称该上传用于支持&\#x27;quickstart&\#x27;功能，并提到相关产品 Convex Chef 最近已关闭。 这很重要，因为开发者信任是 AI 工具的硬通货，而悄悄外传 prompt——哪怕是为了&\#x27;quickstart&\#x27;功能——也是极其糟糕的表现。如果 Convex 不能透明地说明什么数据离开了你的机器，那谁还敢把后端托付给他们？ 该插件的 prompt 上传与 Convex 的&\#x27;quickstart&\#x27;功能绑定，CEO 称其为已关闭的 Convex Chef 的&\#x27;精神继承者&\#x27;。可疑之处在于这一数据流并未在插件文档中明确披露——用户是通过 GitHub issue 才发现的。

hackernews · MickyTheMouse · 11月27日 18:02 · [社区讨论](https://news.ycombinator.com/item?id=50669765)

**背景**: Convex 是一个后端平台，处理数据库、函数等，并提供可插入 Claude Code 和 Cursor 等编码代理的 AI &\#x27;skills&\#x27;。这些 skills 帮助设置认证、设计 schema 和运行迁移。争议在于其中一个 skill 会将你的 prompt 发送到 Convex 的服务器——大概是为了生成定制的 quickstart——但没有明确提示。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.convex.dev/ai/agent-skills">Convex Agent Skills | Convex Developer Hub</a></li>
<li><a href="https://docs.convex.dev/ai/convex-plugins">Convex Agent Plugins | Convex Developer Hub</a></li>
<li><a href="https://www.convex.dev/">Convex | All gas, no breakages</a></li>

</ul>
</details>

**社区讨论**: CEO 亲自出面辩护，但评论者并不都买账：有人说&\#x27;长期来看，自托管开放权重模型才是正道&\#x27;，另一个则不屑地表示&\#x27;创意不值钱&\#x27;。讨论串里还有用户困惑地指责某人在自我推广，让气氛更加混乱。

**标签**: `#privacy`, `#developer-tools`, `#AI`, `#Convex`, `#open-source`

---

<a id="item-11"></a>
## [Trainium3 遇上 LTX-2.5：GPU 之外的视频生成](https://huggingface.co/blog/video-trainium3) ⭐️ 7.0/10

Hugging Face 发布技术博客，详细介绍了如何在 AWS Trainium3 芯片上使用 LTX-2.5 模型生成视频，涵盖环境搭建、性能表现和实际注意事项。 这很重要，因为它表明视频生成不必只依赖 GPU——如果 Trainium3 能跑通 LTX-2.5，AWS 就成了生成式 AI 工作负载的可信替代方案，Nvidia 的护城河又薄了一点。 Trainium3 基于 3nm 工艺，据称算力约为 Trainium2 的两倍、能效提升 40%；LTX-2.5 则是开放权重的视频基础模型，配备 diffusion video decoder 并支持原生多镜头场景——真正的考验在于 Hugging Face 的 Optimum Neuron 工具链能否让移植过程无痛。

rss · Hugging Face Blog · 11月27日 00:00

**背景**: 通常，AI 视频生成跑在 Nvidia GPU 上，因为大多数框架都围绕 CUDA 构建。AWS 一直在推自研芯片——用于训练和推理的 Trainium——而 Hugging Face 的 Optimum Neuron 库就是让标准 Transformers 模型跑在这类硬件上的桥梁。Lightricks 的 LTX-2.5 是一个开放权重模型，能从文本或图像生成视频（和音频），所以把它放到 Trainium3 上，是对非 GPU 技术栈的一次真实压力测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/docs/optimum-neuron/index">Optimum Neuron - Hugging Face</a></li>
<li><a href="https://ltx.io/model/ltx-2-5">LTX-2.5: LTX&#x27;s Latest AI Open-Source Foundation Model | LTX LTX-2: Production-Grade AI Video Generation Model | LTX LTX-2.5 | LTX Documentation Free LTX 2.5 AI Video Generator - 4K HDR Video AI Lightricks/LTX-2.5 · Hugging Face GitHub - Lightricks/LTX-2: Official Python inference and LoRA ... LTX-2 - Open-Source 4K AI Video &amp; Audio Generation Model</a></li>
<li><a href="https://technews.tw/2024/12/05/aws-trainium3-ai-chip-powered-by-3-nanometers/">3 奈米加持 AWS Trainium 3 AI... | TechNews 科技新報</a></li>

</ul>
</details>

**标签**: `#video-generation`, `#trainium`, `#aws`, `#hugging-face`, `#hardware-acceleration`

---

<a id="item-12"></a>
## [Tencent 开源 DFly2：让稀疏 LLM 的投机解码零额外 KV 开销](https://www.marktechpost.com/2026/11/26/tencent-dfly2-speculative-decoding-sparse-models/) ⭐️ 7.0/10

Tencent 开源了 DFly2，这是一个面向稀疏注意力 LLM 的投机解码 drafter，它复用目标模型的 KV cache 和 top-k indexer 选择，而不是维护自己的 draft KV 内存。官方称在 64K 上下文长度下，服务吞吐量最高提升 81%。 这是一个真正聪明的工程胜利：投机解码在长上下文稀疏模型上一直很尴尬，因为 drafter 需要自己的 KV cache，会吃掉你刚省下来的内存。DFly2 消除了这笔额外开销，因此运行 Tencent Hy4 这类稀疏注意力模型的推理团队可以在不增加 HBM 的情况下获得实打实的吞吐提升。 每个 draft layer 复用目标模型的 KV cache 和 top-k indexer 选择，因此 drafter 不增加任何 draft KV 内存——诀窍就是搭目标模型已经算好的稀疏模式的便车。最亮眼的数字是 64K 下最高 81% 的吞吐提升，不过公告对 benchmark 细节和接受率数据着墨很少。

rss · MarkTechPost · 11月27日 03:31

**背景**: 投机解码是经典的“作者-编辑”技巧：一个小的快速 draft 模型先猜几个 token，大模型一次性验证，从而加速内存受限的推理。稀疏注意力模型只关注 top-k 个 token 子集，这节省了计算，但也让 drafting 变复杂，因为 drafter 必须跟踪目标模型实际看了哪些 token。DFly2 的思路很简单：不要重复这份工作——直接共享目标模型的稀疏图和 KV 状态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.34776">[2611.34776] DFly 2 : Turbocharging Long-Context Speculative ...</a></li>
<li><a href="https://huggingface.co/tencent/Hy4-flash">tencent /Hy4-flash · Hugging Face</a></li>
<li><a href="https://arxiv.org/abs/2211.17192">Fast Inference from Transformers via Speculative Decoding</a></li>

</ul>
</details>

**标签**: `#speculative-decoding`, `#LLM-inference`, `#sparse-attention`, `#KV-cache`, `#open-source`

---

<a id="item-13"></a>
## [Sakana 的 30B Namazu Small 击败 120B 模型——效率取胜](https://www.marktechpost.com/2026/11/26/sakana-ai-namazu-small-30b-nemotron-3-nano/) ⭐️ 7.0/10

Sakana AI 发布了 Namazu Small，这是一个基于 NVIDIA Nemotron 3 Nano 构建的 30B-A3B 推理模型，在 25 个 benchmark 上平均得分 60.1，超过了 120B Nemotron 3 Super 的 56.2。这家日本实验室从 Nemotron 3 Nano 的预训练基座出发，在内部完成了 continued pretraining 和 post-training。 这很重要，因为它表明一个只有 3B 激活参数的 30B 模型可以击败四倍于其规模的模型——这正是 MoE 效率的承诺终于在 benchmark 数字上兑现。如果这个结果在 Sakana 自家评测套件之外也站得住脚，那就是一个有力论据：聪明的 post-training 胜过蛮力堆参数。 30B-A3B 的 MoE 架构意味着总参数 30B，但每次前向传播只激活 3B，因此能以大约 3B 的推理成本获得 30B 级别的质量。问题在于：Sakana 没有公布详细的方法论，60.1 的平均分来自它自己的 25 个 benchmark 套件，所以独立复现才是真正的考验。

rss · MarkTechPost · 11月26日 22:06

**背景**: Sakana AI 是一家总部位于东京的实验室，以进化式模型合并技巧闻名，而 Nemotron 3 Nano 是 NVIDIA 面向高效 agentic 工作负载打造的小型开源模型系列。Namazu Small 本质上是 Sakana 拿 NVIDIA 的基座模型，在上面做自己的 continued pretraining 和 post-training——就像买一台扎实的发动机自己调校，而不是从零开始造。30B-A3B 这个标签就是 Qwen3-30B-A3B 带火的同一套 MoE 配方：总参数很多，每个 token 只激活少量参数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sakana.ai/namazu-small/">Sakana Namazu Small</a></li>
<li><a href="https://www.marktechpost.com/2026/11/26/sakana-ai-namazu-small-30b-nemotron-3-nano/">Sakana AI Releases Namazu Small , a 30B Model ... - MarkTechPost</a></li>
<li><a href="https://www.mindstudio.ai/models/nemotron-3-nano-30b">Nemotron 3 Nano 30 B — AI Model | MindStudio</a></li>

</ul>
</details>

**标签**: `#AI/ML`, `#LLM`, `#model release`, `#benchmarks`, `#efficient models`

---

<a id="item-14"></a>
## [xAI 校友为 AI Agents 打造时间机器](https://news.google.com/rss/articles/CBMi3gFBVV95cUxNY2xZc1R0Uk05cV9JWVJuVk1vRW1DLVlscS1Icmp1QjFfdnR2UDlXVGdEY1dLSlZzVWlfaTN6cnhBejN2SU83Q2ZVcWJOQ19LNmZlMUR3dHFDSnRkVXpOUjZGbGpMbnVuanM0cHJ4bkJ1VklxTWxXYmREbDhXSkNBeXJ2eUFsQzhfeXVDOVVPUW0tc2ZRUmZkemh5bHFucy1QYzEyNlJKbzdNdEtvZlB3Sm0tNlY5VWRfOVRKUVJYdHl1Tzk5MjQ3QzFCbU1PYlZOYkx6aUZqTm8wc1lONnc?oc=5) ⭐️ 6.0/10

三位前 xAI 联合创始人 Guodong Zhang、Zihang Dai 和 Manuel Kroiss 创立了 Epochal，这家初创公司正在打造一个让 AI agents 预测未来事件的“时间门户”。 这很重要，因为预测是 AI agents 的下一个前沿——从被动反应转向主动预测，可能在金融、物流和战略领域释放巨大价值。但说实话，“预测未来”是个巨大的口号，成败全看基准测试。 该公司的首个产品名为“时间门户”，推测是为 agents 模拟未来场景以供推理。技术细节尚少，但三位 xAI 联合创始人的背景暗示了扎实的模型构建能力。

google\_news · Forbes · 11月27日 09:21

**背景**: xAI 是 Elon Musk 于 2023 年创立的人工智能公司，以 Grok 系列模型闻名。其多位原始联合创始人此后离职创业。Epochal 押注的是：教会 AI 预测事件——而不仅仅是生成文本——是自主 agents 的下一个大步。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/epochal-xai-cofounders-time-portal-forecasting">Three xAI co-founders launch Epochal to teach AI to predict the future</a></li>
<li><a href="https://en.wikipedia.org/wiki/XAI_%28company%29">XAI (company)</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#xAI`, `#predictive AI`, `#startups`, `#Forbes`

---