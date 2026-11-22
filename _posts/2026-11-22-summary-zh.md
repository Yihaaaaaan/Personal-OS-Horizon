---
layout: default
title: "Horizon Summary: 2026-11-22 (ZH)"
date: 2026-11-22
lang: zh
---

> 从 42 条内容中筛选出 12 条重要资讯。

---

1. [OpenAI 称 Perplexity 可预测智能，但真有这么简单？](#item-1) ⭐️ 8.0/10
2. [Anthropic 2028 年电力结构：87%天然气，11%煤炭，0%羞耻](#item-2) ⭐️ 8.0/10
3. [OpenRouter 的 MiniMax 风波：你的提示词被读取了](#item-3) ⭐️ 8.0/10
4. [Lean 进军 GPU Kernel：在 FlashAttention 和 DeepGEMM 中发现 38 个 bug](#item-4) ⭐️ 8.0/10
5. [日本三大车企标准化零件以对抗 BYD](#item-5) ⭐️ 7.0/10
6. [欧洲先眨眼：REACH 改革被搁置，科学证据却越来越响](#item-6) ⭐️ 7.0/10
7. [mod\_wsgi 之父携 AI 辅助 Rust 服务器 Muru 归来](#item-7) ⭐️ 7.0/10
8. [NVIDIA 2B 参数 Alpamayo 2 Edge 在 DRIVE Thor 上快速思考](#item-8) ⭐️ 7.0/10
9. [Gemini API Tool Retrieval：按需加载工具 Schema，节省 Token](#item-9) ⭐️ 7.0/10
10. [Signal 封锁截图，阻止 AI 偷看你的聊天记录](#item-10) ⭐️ 6.0/10
11. [Amazon 拟以 75 亿美元收购 Decart，押注实时 AI](#item-11) ⭐️ 6.0/10
12. [Carta Q3 2026：融资千亿美元，但三分之一 Series A 是 Bridge](#item-12) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [OpenAI 称 Perplexity 可预测智能，但真有这么简单？](https://openai.com/index/perplexity-and-intelligence/) ⭐️ 8.0/10

OpenAI 发布博客文章，展示在 held-out 数据上更低的 perplexity 与跨模型世代的更好 benchmark 表现相关，其中 GPT-4.5 是图上唯一的不连续点。该文章在 Hacker News 上引发 291 分、192 条评论的热议，讨论该指标的局限性。 这很重要，因为它表明一个简单、廉价的指标可能比我们不断发明的复杂 benchmark 更能预测模型质量。但老实说，社区的怀疑是有道理的——如果 perplexity 只是衡量领域知识，那我们又回到了原点。 GPT-4.5 的不连续点是最有趣的细节：这个超大怪物 LLM 在 benchmark 上表现不如 CoT 训练的 o1 和 o3，但其基础 perplexity 仍符合趋势。这表明预训练 perplexity 可能衡量的是某种独立于推理能力的“基础模型 IQ”。

hackernews · OpenAI Blog · 11月22日 17:06 · [社区讨论](https://news.ycombinator.com/item?id=50601525)

**背景**: Perplexity 是一个经典指标，衡量语言模型对文本的“惊讶”程度——更低的 perplexity 意味着模型给实际下一个 token 分配了更高概率。它几十年来一直用于评估语言模型，但许多人认为随着 RL 微调和推理模型的出现，它已不那么相关。OpenAI 的文章认为它仍与通用能力相关，这究竟是一种令人安心的简化，还是一种误导性的相关，取决于你问谁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.geeksforgeeks.org/nlp/perplexity-for-llm-evaluation/">Perplexity for LLM Evaluation - GeeksforGeeks</a></li>
<li><a href="https://mbrenndoerfer.com/writing/perplexity-evaluation-language-models/limitations-and-practical-implications">Limitations and Practical Implications — Perplexity ...</a></li>
<li><a href="https://arxiv.org/pdf/2602.04099">Rethinking Perplexity: Revealing the Impact of Input Length ...</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：一些人对 cross-entropy loss 在 RL 热潮中仍然重要感到震惊，而 tensor 和 x313 等人怀疑测试集只是困难的数学数据，使 perplexity 成为数学知识的代理而非通用智能。GPT-4.5 的异常也引发了关于 CoT+RL 是否在真实世界性能上胜过原始规模的辩论。

**标签**: `#perplexity`, `#language-models`, `#benchmarking`, `#openai`, `#machine-learning`

---

<a id="item-2"></a>
## [Anthropic 2028 年电力结构：87%天然气，11%煤炭，0%羞耻](https://betterdatacenterproject.com/2026/11/16/how-ai-is-powered-a-breakdown-of-byop-and-grid-power/) ⭐️ 8.0/10

Better Data Center Project 的一项新分析拆解了 Anthropic 2028 年的预计能源结构，显示其 87% 的电力将来自天然气，11% 来自煤炭，且在美国没有做出任何有意义的可再生能源承诺。 这很重要，因为 Anthropic 一直把自己包装成安全优先、伦理导向的 AI 实验室，但其基础设施选择却讲述了另一个故事——把环境成本转嫁给远离董事会的社区。如果这家“好”AI 公司都懒得购买可再生能源，那其他公司还有什么希望？ 数据对比鲜明：天然气和煤炭合计占 Anthropic 2028 年电力的 98%，而且据报道，该公司在美国没有做出任何可再生能源承诺，尽管它租赁了 Memphis 的 Colossus 1 等设施，后者已经造成了当地污染。相比之下，Alphabet 做出了大量可再生能源承诺，并组建了庞大团队来执行。

hackernews · happosai · 11月22日 08:57 · [社区讨论](https://news.ycombinator.com/item?id=50597612)

**背景**: AI 数据中心是能耗大户——不要把它们想象成一台笔记本电脑，而是一座小城市规模的电力需求，主要用于训练和运行大型模型。随着 AI 热潮加速，公用事业公司正忙于增加产能，而天然气是最快、最便宜的解决方案，尽管它是化石燃料。关于谁为环境外部性买单的争论正在升温：是公司、电费用户，还是数据中心所在的社区。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50597612">87% of the Anthropic power will come from gas and 11... | Hacker News</a></li>
<li><a href="https://www.technologyreview.com/2025/05/20/1116327/ai-energy-usage-climate-footprint-big-tech/">We did the math on AI ’s energy footprint. | MIT Technology Review</a></li>
<li><a href="https://grist.org/energy/data-centers-natural-gas-methane-behind-the-meter/">Data centers are scrambling to power the AI boom with natural gas</a></li>

</ul>
</details>

**社区讨论**: Hacker News 讨论帖（697 分，745 条评论）群情激愤：评论者称 Anthropic 是“名副其实的不良行为者”，因为它租赁了 Colossus 1，尽管在 Memphis 造成了当地污染；许多人认为，如果没有监管，外部性将继续被转嫁给远方的社区。一位评论者总结道：“如果我能在我家屋顶装太阳能板，用可再生能源跑 qwen3.8，Anthropic 至少也能做点什么。”

**标签**: `#AI infrastructure`, `#data centers`, `#energy`, `#climate change`, `#regulation`

---

<a id="item-3"></a>
## [OpenRouter 的 MiniMax 风波：你的提示词被读取了](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/) ⭐️ 8.0/10

OpenRouter 披露，推理提供商 MiniMax 正在读取用户提示词，且多家提供商（包括 AtlasCloud、Novita 和 StreamLake）在后台将请求静默转发至 MiniMax 的服务器。OpenRouter 随后将 125 个端点从零数据保留（ZDR）资格列表中移除。 这件事之所以重要，是因为它打破了 OpenRouter 这类路由平台提供统一隐私保证的幻想——你的隐私水平取决于链条中最不靠谱的提供商。如果你通过聚合器发送敏感数据，现在必须假设它可能被读取、转发，甚至更糟。 事件由一名安全研究员通过植入诱饵 URL 揭露，这些 URL 随后被 MiniMax 访问——一个巧妙的金丝雀陷阱。OpenRouter 的回应是取消 125 个端点的 ZDR 状态，但不清楚是否有提供商被彻底封禁，还是仅仅重新分类。

hackernews · sdko · 11月22日 02:14 · [社区讨论](https://news.ycombinator.com/item?id=50595554)

**背景**: OpenRouter 是一家路由服务商（隶属于 Stripe），让你通过单一 API 访问众多 LLM，并根据价格和速度自动选择提供商。MiniMax 是一家中国 AI 实验室，提供自己的模型。零数据保留（ZDR）意味着提供商承诺不存储你的提示词或输出——但正如这次事件所示，这一承诺的可靠性完全取决于提供商的实际行为，有时请求会被转发给你从未打算信任的第三方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/">Data Processing Incidents on Inference Providers</a></li>
<li><a href="https://en.wikipedia.org/wiki/OpenRouter">OpenRouter - Wikipedia</a></li>
<li><a href="https://www.minimax.io/">MiniMax</a></li>

</ul>
</details>

**社区讨论**: 评论者既愤怒又怀疑：一人表示这“彻底终结”了他们考虑使用 OpenRouter 的念头，因为其缺乏尽职调查；另一人指出，即使直接签订 ZDR 协议，仍然需要盲目信任。一名受影响的用户现在将路由限制在他们信任的精选提供商列表上。

**标签**: `#AI privacy`, `#inference providers`, `#OpenRouter`, `#data security`, `#LLM infrastructure`

---

<a id="item-4"></a>
## [Lean 进军 GPU Kernel：在 FlashAttention 和 DeepGEMM 中发现 38 个 bug](https://www.marktechpost.com/2026/11/21/columbia-certik-tensorlean-formal-verification-gpu-kernels/) ⭐️ 8.0/10

Columbia University 和 CertiK 的研究人员推出了 TensorLean，这是一个基于 Lean 的工具，可在 PTX 层面形式化验证生产级 GPU kernel。它检查了 149 个 kernel 实例，证明其中 83 个正确，并在 FlashAttention 和 DeepGEMM 等 kernel 中发现了 38 个 bug。 这很重要，因为 GPU kernel 是现代 AI 中脆弱且手工调优的核心，而 PTX 层面的形式化验证能捕获测试遗漏的 bug。如果 TensorLean 能够扩展，它可能成为整个高性能计算栈的安全网。 在 PTX 层面验证意味着 TensorLean 推理的是 NVIDIA GPU 实际执行的虚拟 ISA，而不仅仅是高层 CUDA 代码。它在 FlashAttention 和 DeepGEMM 等广泛使用的 kernel 中发现 38 个 bug，这表明即使是生产级代码也存在微妙的正确性漏洞。

rss · MarkTechPost · 11月22日 01:51

**背景**: GPU kernel 是在 NVIDIA GPU 上运行的低层程序，而 PTX 是它们在转换为实际硬件指令之前编译成的虚拟指令集。Lean 是一个定理证明器，允许你编写数学证明来证明代码行为正确。TensorLean 将两者结合：它将 GPU kernel 转换为 Lean，并证明它们符合高层规范，这就像为你的 kernel 提供数学保证，确保它按预期工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Parallel_Thread_Execution">Parallel Thread Execution - Wikipedia</a></li>
<li><a href="https://leanprover.github.io/theorem_proving_in_lean/introduction.html">1. Introduction — Theorem Proving in Lean 3 (outdated)...</a></li>
<li><a href="https://tensorlean.ai/">TensorLean: Formal Verification of Production GPU Kernels</a></li>

</ul>
</details>

**标签**: `#formal-verification`, `#GPU-kernels`, `#Lean`, `#PTX`, `#AI-systems`

---

<a id="item-5"></a>
## [日本三大车企标准化零件以对抗 BYD](https://www.caranddriver.com/news/a74490092/toyota-nissan-honda-standardize-parts-lower-costs/) ⭐️ 7.0/10

Toyota、Nissan 和 Honda 计划在各自车辆中标准化零件以降低成本，因为它们面临来自 BYD 等中国制造商日益激烈的竞争。此举是日本七家汽车制造商精简生产并降低价格的更广泛努力的一部分。 这很重要，因为它显示了中国电动汽车制造商给传统汽车制造商带来了多大压力。如果日本巨头能在不牺牲质量的情况下实现标准化，它们可能重获一些成本竞争力——但如果失败，那就是它们衰落的又一迹象。 该计划涉及在多个车型甚至跨品牌共享零件，这很棘手，因为每家公司都有自己的工程标准和供应商关系。真正的挑战将是在成本节约与保持品牌差异化和质量之间取得平衡。

hackernews · zdw · 11月22日 04:04 · [社区讨论](https://news.ycombinator.com/item?id=50596133)

**背景**: 日本汽车制造商一直在输给 BYD 等中国制造商，后者大部分零件自产，能在价格上压低对手。BYD 成立于 1995 年，最初是一家电池制造商，现在是全球最大的插电式电动汽车制造商。标准化零件是降低成本的经典举措，类似于 Ford 和 GM 在 2000 年代初合作开发 6 速自动变速箱。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/BYD_Auto">BYD Auto - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/BYD_Company">BYD Company - Wikipedia 比亚迪 (BYD)集团官网 BYD Auto - Wikipedia Technological Innovations for a Better Life | BYD USA BYD Manufacturing Locations: Where BYD Cars Are Made</a></li>

</ul>
</details>

**社区讨论**: 评论者持怀疑态度但积极参与：一些人指出 Ford 和 GM 以前做过类似的事情，结果好坏参半，而另一些人则认为这是对抗 BYD 垂直整合的必要生存策略。一位评论者甚至怀疑这是对财务困难的 Nissan 的变相救助。

**标签**: `#automotive`, `#manufacturing`, `#standardization`, `#competition`, `#Japan`

---

<a id="item-6"></a>
## [欧洲先眨眼：REACH 改革被搁置，科学证据却越来越响](https://www.lemonde.fr/en/opinion/article/2026/11/22/as-science-increasingly-shows-the-role-chemical-substances-play-in-lifestyle-diseases-europe-weakens-its-regulations_6786595_23.html) ⭐️ 7.0/10

Le Monde 一篇评论文章指出，就在研究越来越把化学物质暴露与所谓「生活方式疾病」联系起来之际，欧洲却在削弱化学品监管。时机相当尴尬：2026 年 4 月，欧洲立法者因竞争力担忧搁置了 REACH 的重大修订，而 Commission 更新的 Restrictions Roadmap 仍列出 2022 年以来已通过的 11 项限制和 6 项处于最终评估阶段的限制。 这很重要，因为它暴露了 EU 的核心矛盾：它想当全球化学品安全的警察，自家产业却在为竞争力叫苦。如果关于 endocrine disruptors 的科学站得住脚，搁置 REACH 改革就不是放松监管，而是一张递给未来纳税人的慢性公共卫生账单。 讨论中引用的 WHO-UNEP 报告数字相当扎眼：仅 organophosphates 的产前暴露，在 EU 每年就与超过 59,300 例智力障碍病例相关，2010 年出生的欧洲儿童平均损失约 2.5 个 IQ 点。与此同时，Commission 的 Restrictions Roadmap 仍在推进，2022 年以来已通过 11 项限制——所以这更像是对旗舰级改革的悄悄拖延，而非全面撤退。

hackernews · atmosx · 11月22日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=50600677)

**背景**: REACH 是 EU 的巨型化学品规则手册：企业必须注册物质、证明其安全，最危险的那些还要获得授权。可以把它想象成覆盖整个化工经济的安全检查制度。EU 曾在 Chemicals Strategy for Sustainability 下承诺进行重大改革，但 2026 年 4 月，因产业界警告会损害竞争力，这项修订被搁置。Endocrine disruptors 是这里的科学变数——这类化学物质会模拟或阻断激素，产前暴露与代谢和神经发育危害相关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cen.acs.org/policy/chemical-regulation/europe-reach-chemical-regulation-shelved/104/web/2026/04">European lawmakers shelve major revision of REACH chemical ...</a></li>
<li><a href="https://transition-pathways.europa.eu/chemicals/regulatory-roadmap/european-commission-unveils-revised-reach-restrictions-roadmap">European Commission unveils revised REACH restrictions ...</a></li>
<li><a href="https://health.nih.gov/health-topics-a-z/endocrine-disruptors">Endocrine Disruptors | Health</a></li>

</ul>
</details>

**社区讨论**: HN 上的讨论分裂且火药味十足。一派把 WHO-UNEP 的 IQ 损失数据当作铁证，另一派则抛出经典的虚伪指控：欧洲限制自家农民和产业，然后从没有此类规定的国家进口更便宜的食品。还有一派干脆称 EU 是「幌子」，其监管让整个产业付出代价，结果却只是勉强做做姿态。

**标签**: `#regulation`, `#public-health`, `#chemicals`, `#EU-policy`, `#environment`

---

<a id="item-7"></a>
## [mod\_wsgi 之父携 AI 辅助 Rust 服务器 Muru 归来](https://simonwillison.net/2026/Nov/21/muru/) ⭐️ 7.0/10

Graham Dumpleton，mod\_wsgi 的创造者，发布了 Muru，一个全新的 AI 辅助 Rust 服务器，用于在开发和 production 环境中运行 ASGI 和 WSGI Python 应用。他在短短三周内发布了 19 篇博客文章，以异常详细的公开系列记录了该项目。 这是一件大事，因为 Dumpleton 从 mod\_wsgi 中积累的 20 年宝贵经验正被融入一个现代 Rust 服务器，这可能最终为 Python Web 应用提供一个生产级的、一体化的替代方案，取代 Gunicorn、Uvicorn 和反向代理的碎片化技术栈。虽然还处于早期阶段，但其血统和透明度值得密切关注。 Muru 同时支持 WSGI 和 ASGI，采用“一次导入，多次 fork”的 worker 模型，并包含开发环境 HTTPS、无需 service mesh 的金丝雀发布、缩容到零以及带 tracing 的每页工具栏等功能。AI 辅助开发由 Dumpleton 对“什么还不够好”的判断来引导，而非盲目自动化。

rss · Simon Willison · 11月21日 23:56

**背景**: WSGI 和 ASGI 是 Python 规范，定义了 Web 服务器如何与 Python 应用通信——可以把它们看作让 Django 或 FastAPI 代码接收请求并发送响应的契约。mod\_wsgi 由 Graham Dumpleton 在 20 年前创建，是一个实现 WSGI 的 Apache 模块，一直是 Python 托管的主力。Muru 是他尝试用 Rust 从头重新思考这一技术栈，摆脱 Apache 的限制，同时利用 AI 作为开发加速器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Mod_wsgi">mod_wsgi - Wikipedia</a></li>
<li><a href="https://grahamdumpleton.me/posts/2026/11/twenty-years-of-mod-wsgi/">Twenty years of mod_wsgi, and what comes next - Graham Dumpleton</a></li>
<li><a href="https://www.geeksforgeeks.org/python/difference-between-asgi-and-wsgi-in-django/">Difference Between ASGI and WSGI in Django - GeeksforGeeks</a></li>

</ul>
</details>

**标签**: `#python`, `#asgi`, `#wsgi`, `#rust`, `#web-servers`

---

<a id="item-8"></a>
## [NVIDIA 2B 参数 Alpamayo 2 Edge 在 DRIVE Thor 上快速思考](https://www.marktechpost.com/2026/11/22/nvidia-alpamayo-2-edge-2b-reasoning-vla-drive-thor/) ⭐️ 7.0/10

NVIDIA 发布了 Alpamayo 2 Edge，这是一个 2B 参数的推理型 vision-language-action 模型，可在 DRIVE AGX Thor 上生成驾驶轨迹和因果解释，像素到轨迹延迟为 160–190 ms。 这很重要，因为它证明了你不需要 34B 的巨兽才能在车里实现推理——一个 2B 模型以接近实时的延迟解释其决策，可能最终让端到端驾驶既经济又可审计。如果它在量产中站得住脚，NVIDIA 就为每家车厂降低了交付可解释自动驾驶的门槛。 该模型基于 NVIDIA Cosmos 3 Edge 的 Nemotron 骨干构建，并支持针对车载部署的微调，但要注意参数量的出入：GitHub 仓库写 2B，而 Hugging Face 标为 3B——这个细节值得关注。160–190 ms 的延迟才是真正的亮点，因为它让推理循环保持在感知-动作周期之内，而不是拖在后面。

rss · MarkTechPost · 11月22日 18:37

**背景**: 传统的自动驾驶栈是模块化流水线：感知、预测、规划、控制。每个阶段交接给下一个，错误会级联放大。Vision-language-action（VLA）模型将其压缩成一个模型，直接看、用语言推理并输出动作——就像从一个专家委员会变成一个能解释自己思路的专家。NVIDIA 已有 Alpamayo 2 Super，一个用于 robotaxi 和训练的 34B 基础模型；Alpamayo 2 Edge 则是真正能装进车里的小型可部署版本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/NVlabs/alpamayo2-edge">GitHub - NVlabs/alpamayo2-edge: NVIDIA Alpamayo 2 Edge is a ...</a></li>
<li><a href="https://www.nvidia.com/en-us/solutions/autonomous-vehicles/alpamayo/">Open Models for Robotaxis and Autonomous Vehicles - NVIDIA</a></li>
<li><a href="https://huggingface.co/nvidia/Alpamayo2-Edge">nvidia/Alpamayo2-Edge · Hugging Face</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#autonomous-driving`, `#vision-language-action`, `#edge-AI`, `#DRIVE-Thor`

---

<a id="item-9"></a>
## [Gemini API Tool Retrieval：按需加载工具 Schema，节省 Token](https://www.marktechpost.com/2026/11/22/google-gemini-api-tool-retrieval/) ⭐️ 7.0/10

Google 预览发布了 Gemini API Tool Retrieval，让 agent 将大型工具库置于待命状态，仅在需要时加载每个参数的 schema，且全部在单个 Interactions API 请求内完成。 这很重要，因为工具膨胀正在悄悄吞噬 agent 的上下文窗口——把 200 个工具的 schema 塞进每个 prompt 既浪费又容易出错。Google 的按需加载直接针对这一扩展瓶颈，在其示例中，拥有 200 个工具的 agent 使用的 token 减少了近 7 倍。 巧妙之处在于延迟 schema 加载：模型先搜索相关工具，然后仅获取这些工具的 parameter schema，全部在单个 Interactions API 请求内完成。这意味着没有额外的往返通信，也没有庞大的前期工具负载——不过它仍处于预览阶段，所以预计会有一些粗糙之处。

rss · MarkTechPost · 11月22日 10:03

**背景**: 如果你构建过 LLM agent，你就知道痛点：你给它的每个工具都需要在 prompt 中提供 JSON schema，而面对数百个工具时，上下文窗口会迅速被填满。Tool Retrieval 就像有一位图书管理员，只取你需要的书，而不是把整个书架都倒在你桌上。这是 Google 对 agentic 系统中真实扩展问题的回应，并且它融入了用于构建 agent 的更广泛的 Interactions API。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/tool-retrieval">Tool retrieval - Gemini API | Google AI Studio</a></li>
<li><a href="https://neurohive.io/en/news/gemini-api-tool-retrieval-deferred-tool-loading/">Gemini API Tool Retrieval: How It Works and What It Saves</a></li>
<li><a href="https://aistudio.google.com/api-reference/interactions-api">Gemini Interactions API - Gemini API | Google AI Studio</a></li>

</ul>
</details>

**标签**: `#gemini-api`, `#ai-agents`, `#tool-use`, `#google-ai`, `#llm-infrastructure`

---

<a id="item-10"></a>
## [Signal 封锁截图，阻止 AI 偷看你的聊天记录](https://techcrunch.com/2026/11/21/signal-restricts-mobile-screenshots-as-it-confronts-existential-threat-of-ai-surveillance/) ⭐️ 6.0/10

Signal 正在限制其 Android 和 iOS 应用中的截图功能，该限制针对 iOS 27 以及部分 Android 设备，这些设备上的内置 AI 助手可以捕获屏幕内容。此举被 TechCrunch 称为对 AI 驱动监控这一“生存威胁”的回应。 这很重要，因为它划出了一条界线，恰好位于端到端加密保护失效的地方：屏幕本身。如果操作系统层面的 AI agent 能直接读取你可见的消息，Signal 的加密就成了摆设——现在每个加密通讯应用都必须回答是否跟进。 Android 端的保护只在 assistant 实际访问屏幕时触发，这意味着许多厂商设备可能仍未被覆盖——这是一个巧妙但不完整的修复。Signal 还在推动平台提供有文档记录的退出选项，这等于间接承认 confidential computing 仍然让服务提供商掌握着隐私保证。

rss · TechCrunch AI · 11月21日 21:37

**背景**: 把端到端加密想象成一个密封的信封：只有你和收件人能读到里面的内容。但手机内置的 AI assistant——Siri、Google 的 Gemini，或者你厂商预装的任何东西——不需要拆开信封；它们只在你打开信封后看屏幕就行。Signal 的截图封锁本质上是在那块屏幕上拉了一道小帘子，这也提醒我们：未来几年最大的隐私之战不会是破解加密，而是关于坐在加密之上的那些 AI agent。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybersecuritynews.com/signal-restricts-screenshots/">Signal Restricts Screenshots to protect User Privacy from AI ...</a></li>
<li><a href="https://www.unite.ai/signal-adds-screenshot-restrictions-to-limit-mobile-ai-data-capture/">Signal Adds Screenshot Restrictions to Limit Mobile AI Data ...</a></li>
<li><a href="https://cybernews.com/privacy/signal-restricts-screenshots/">Signal blocks screenshots to stop AI agents reading chats</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#Signal`, `#AI surveillance`, `#mobile apps`

---

<a id="item-11"></a>
## [Amazon 拟以 75 亿美元收购 Decart，押注实时 AI](https://news.google.com/rss/articles/CBMijgFBVV95cUxOYW1pRWNzR3AxOFYyVHRiYnZPU3lNUUdpQWJUU1FpbGg0d3dvNFZ1S0IwU2R4WkFBRHVuQ0dqVllaNUg0S1ZRS2VxMkt6czRuZHBFVkhfcGw1a2ZTcE1UUFBKX01mZmt1TUpvcnBaMkNkYXRRbzFteUlYekRUWFBfSDAxY1lwcm1RN1lxSVZ3?oc=5) ⭐️ 6.0/10

据报道，Amazon 正以高达 75 亿美元的价格收购以色列 AI 初创公司 Decart，后者专注于构建实时世界模型。该消息来自一个简短的聚合器片段，尚未得到官方确认。 如果属实，这将是 Amazon 迄今为止最大的 AI 收购，并在交互式实时生成视频的竞赛中直接挑战 Google 和 OpenAI。这标志着下一个战场不仅仅是聊天机器人，而是即时响应的模拟世界。 Decart 的成名之处在于极致的优化：其模型通过大幅降低计算需求，实现毫秒级延迟，这正是 Amazon 在云游戏、直播体育和互动购物方面所需要的。对于一家只有少数公开产品的初创公司来说，75 亿美元的价格很高，但这项技术可能成为护城河。

google\_news · shattered.io · 11月22日 03:19

**背景**: Decart 是一家以色列 AI 实验室，获得 Sequoia 和 Benchmark 投资，以 Oasis 闻名，这是一个实时逐帧生成视频的交互式世界模型。可以把它想象成一个不预先渲染任何内容的视频游戏引擎——它在你移动时即时创造世界。Amazon 在生成式 AI 领域一直在追赶，收购 Decart 将为其提供现成的团队和技术，用于在 AWS 和 Twitch 上实现低延迟的交互式体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Decart">Decart - Wikipedia</a></li>
<li><a href="https://decart.ai/">Decart - The Live AI Lab the World Runs On</a></li>
<li><a href="https://decart.ai/about">Decart AI Lab | About Our Mission &amp; Generative AI Research</a></li>

</ul>
</details>

**标签**: `#Amazon`, `#acquisition`, `#AI`, `#industry-news`, `#Decart`

---

<a id="item-12"></a>
## [Carta Q3 2026：融资千亿美元，但三分之一 Series A 是 Bridge](https://news.google.com/rss/articles/CBMi5wFBVV95cUxQdVNQb08wZXhRMVl3eHJPdGxSX0xsMlVFRWctN2M0WFdrYkRjVllhcXJsdzdJdDNMU1JDTVJnNUdTVkc2NGgtbF8yM0RxZXNIelRpZmdpVjlvSEVGc0V2c0dNVVVDSW5Ed3dtVHNVTWJxVmpQcUZIcWlqNjBqRjRFSXVtZHNGQko2WHdjaUZyYXYyQUx3aGFGWW40OC01alhBT3V3Wk9oMFVDdXNMNXlkUlNJX3NMWHhyck05X2lLQnBza3dJWUp5MDVKeThNZzRtTFdBMDhLdnVJanRuNWFPdDZkWnIzZEE?oc=5) ⭐️ 6.0/10

Carta 的 Q3 2026 数据显示，六个月内融资总额达 1000 亿美元，交易数量下降 21%，而令人震惊的是，每 3 个 Series A 轮中就有 1 个是 bridge round。 这很重要，因为它证实了风险投资市场正在整合：更少但更大的支票流向更少的公司，而 bridge round 正成为一种生存策略，而非危险信号。无法干净利落地完成 Series A 的创始人将越来越依赖内部人主导的 bridge，这可能导致痛苦的稀释和 down round。 交易数量下降 21% 而融资额达 1000 亿美元，意味着平均交易规模正在膨胀，而 Series A 中三分之一是 bridge 的比例，鲜明地表明许多公司未能达到进入下一轮所需的里程碑。

google\_news · www.saastr.com · 11月22日 14:18

**背景**: Carta 是管理 cap table 和基金行政的首选平台，因此其聚合数据是私募市场的可靠指标。Bridge round 本质上是紧急融资，用于延长 runway 直到公司能够进行正式融资，而 Series A 通常是 seed 之后的第一个主要机构融资轮。当三分之一的 Series A 轮是 bridge 时，意味着传统的融资阶梯正在断裂。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://carta.com/data/">Data Desk by Carta: Private Market Insights</a></li>
<li><a href="https://www.thefoundernation.com/bridge-rounds-when-running-out-of-runway-becomes-a-strategy/">Bridge Rounds : When Running Out Of Runway Becomes A Strategy</a></li>
<li><a href="https://www.linkedin.com/posts/pdacarta_bridge-rounds-got-a-boost-in-q2-activity-7378517963202678784-Tg7P">Bridge rounds are having a moment – and it&#x27;s not slowing down</a></li>

</ul>
</details>

**标签**: `#venture capital`, `#startups`, `#funding trends`, `#Carta`, `#SaaS`

---