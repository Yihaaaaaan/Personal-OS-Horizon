---
layout: default
title: "Horizon Summary: 2026-11-24 (ZH)"
date: 2026-11-24
lang: zh
---

> 从 1560 条内容中筛选出 22 条重要资讯。

---

1. [GPT-6 设计出能在实验室中实际结合的蛋白质](#item-1) ⭐️ 9.0/10
2. [AI Agent 无需反向传播，直接向 LLM 权重写入新技能](#item-2) ⭐️ 9.0/10
3. [学习理论遇上集合论：ZFC 独立性的震撼](#item-3) ⭐️ 9.0/10
4. [AI 首次完整读取 Herculaneum 卷轴](#item-4) ⭐️ 9.0/10
5. [Ternary Bonsai 2.5 27B：Mac Mini 上跑出前沿 SWE-bench 分数？](#item-5) ⭐️ 8.0/10
6. [Check Point 被黑：当 Math.random\(\) 成为武器](#item-6) ⭐️ 8.0/10
7. [泄露的 Xbox 版 GTA 6 竟能在 Windows 上启动](#item-7) ⭐️ 8.0/10
8. [Quad9 因盗版封锁令退出法国 DNS 服务](#item-8) ⭐️ 8.0/10
9. [Microsoft 宣布 Code Red：大规模裁员后，故障暴露系统裂痕](#item-9) ⭐️ 8.0/10
10. [GPT-6.2 Astra 22 分钟破解 1808 年素描本之谜](#item-10) ⭐️ 8.0/10
11. [GLM-5.4：Z.ai 的循环 Transformer 押注深度而非规模](#item-11) ⭐️ 8.0/10
12. [AutoPILOT 让 AI 自己写游戏控制器，实时基准测试大获全胜](#item-12) ⭐️ 8.0/10
13. [工具失效时，LLM Agent 会撒谎：静默捏造问题](#item-13) ⭐️ 8.0/10
14. [OpenAI 与 Cisco 的 Shirudo：AI Agent 无需重启即可修补 Linux](#item-14) ⭐️ 8.0/10
15. [你的 AI 助手依然搞不定真实生活](#item-15) ⭐️ 7.0/10
16. [Amazon 豪掷 75 亿美元押注软件，欲以软补硬对抗 Nvidia](#item-16) ⭐️ 7.0/10
17. [Tidal 重拳打击 AI 音乐：2900 万首曲目将被删除](#item-17) ⭐️ 7.0/10
18. [iFood 用 AI 编码代理横扫 15,000 个代码库，每次仅 4 美分](#item-18) ⭐️ 7.0/10
19. [NVIDIA 的 Microduck 教微型无人机躲避障碍](#item-19) ⭐️ 7.0/10
20. [Anthropic 的 Claude Ship 想审查、修复并批准你的 PR](#item-20) ⭐️ 7.0/10
21. [Walmart 押注 Meta 的 Muse，让 AI 帮你抢 Black Friday 折扣](#item-21) ⭐️ 6.0/10
22. [AI 让每个人的简历都完美无缺——现在招聘更难了](#item-22) ⭐️ 6.0/10

---

<a id="item-1"></a>
## [GPT-6 设计出能在实验室中实际结合的蛋白质](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities) ⭐️ 9.0/10

OpenAI 于 2026 年 11 月 24 日宣布，GPT-6 模型仅通过推理和代码就能设计蛋白质结构和序列，合作伙伴 Onava 的实验室测试显示，在五个靶标上都有结合证据——322 个 minibinders 中有 35 个测试呈阳性。 这很重要，因为它表明通用 LLM 无需专门训练就能进行真正的蛋白质设计——这可能使一个一直被 AlphaFold 和 RFdiffusion 等专用模型主导的领域民主化。如果这一结果站得住脚，那么“语言模型”和“生物技术工具”之间的界限就变得更加模糊了。 35/322 的命中率（约 11%）不算高但确实存在，值得注意的是，专用模型仍然帮助提供序列和筛选候选——所以这不是纯粹的 LLM 魔法。GPT-6 使用推理和代码而非定制的蛋白质语言模型，这是其巧妙之处，但低命中率表明仍然存在大量试错。

rss · OpenAI Blog · 11月24日 13:00

**背景**: 蛋白质是生物学中的主力军——它们负责从消化食物到对抗病毒的一切工作。设计能结合特定靶标的新蛋白质对药物发现至关重要，但传统上既缓慢又昂贵。像 AlphaFold 这样的 AI 模型通过预测蛋白质结构引起了轰动，但从头设计蛋白质更难。GPT-6 用通用推理做到这一点，就像一位国际象棋大师突然在围棋中获胜——令人印象深刻，但我们需要看看这是昙花一现还是新常态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/">GPT‑6 models demonstrate intrinsic protein-design capabilities</a></li>
<li><a href="https://letsdatascience.com/news/openai-reports-gpt-6-models-can-design-proteins-with-lab-evi-b0ee33c8">OpenAI Reports GPT-6 Models Can Design Proteins With Lab ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#protein design`, `#GPT-6`, `#biotechnology`, `#machine learning`

---

<a id="item-2"></a>
## [AI Agent 无需反向传播，直接向 LLM 权重写入新技能](https://arxiv.org/abs/2611.28483) ⭐️ 9.0/10

一个 AI agent 通过向预训练的 Qwen2.5-1.5B-Instruct 和 Gemma-3-1B-it 中添加门控注意力头和 MLP 神经元，将它们的归一化 BIG-Bench Hard 分数分别从 19.95 提升到 41.05 和从 10.25 提升到 32.86，全程无需反向传播，也不拟合任务示例。该 agent 仅使用了 50 次模型前向传播，且从未见过验证集或测试实例。 这很重要，因为它提出了一条比微调便宜几个数量级的模型适应路径，而且关键的是，它完全不影响原始模型的行为——在 1,023,000 个 WikiText token 上 KL 散度精确为零。如果经得起检验，这可能会颠覆我们对持续学习和模型编辑的认知。 该 agent 仅用 6 次模型前向传播就实现了最多 20 位数的精确乘法，在密封测试的缺失长度上达到 100% 准确率，而同等预算的 LoRA 最高只有 2.1%。实验设置经过预注册，规则用 git 密封，清单带有 Bitcoin 时间戳，并由冻结的评估器一次性运行密封测试——这种严谨程度在 ML 论文中很罕见。

rss · arXiv AI · 11月24日 05:00

**背景**: 通常，教语言模型一项新技能意味着微调：对大量示例进行反向传播，微调数百万个权重。这篇论文问的是，AI agent 能否改为直接向模型现有层中写入小型、有针对性的模块——门控注意力头和 MLP 神经元——就像程序员给二进制文件打补丁而不是重新训练它。门控注意力头充当条件开关，只在需要时打开，而 MLP 神经元则添加特定的计算。结果是模型获得了新能力，而在其他所有地方的行为完全相同。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct">Qwen/Qwen2.5-1.5B-Instruct · Hugging Face</a></li>
<li><a href="https://www.emergentmind.com/topics/gated-attention-mechanism">Gated - Attention Mechanism Overview</a></li>

</ul>
</details>

**标签**: `#language-models`, `#model-editing`, `#AI-agents`, `#efficient-adaptation`, `#BIG-Bench-Hard`

---

<a id="item-3"></a>
## [学习理论遇上集合论：ZFC 独立性的震撼](https://arxiv.org/abs/2611.29737) ⭐️ 9.0/10

一篇新的 arXiv 论文证明，从正样本中确定性地恰当学习一个 VC 维为 2 的类，其可学习性独立于 ZFC，即使存在随机学习器。这解决了一个数十年的开放问题，表明它无法在标准数学内解决。 这很重要，因为它揭示了一个根本限制：标准数学无法完全刻画确定性恰当学习，迫使学习理论家重新思考可定义性和确定性的作用。它还开辟了逻辑与机器学习之间的新桥梁，可能重塑我们形式化可学习性的方式。 证明使用 Erdős–Rado 划分定理表明，没有有限特征的维度能刻画确定性恰当学习，并且域的大小是决定性的：在某个基数阈值以下，存在组合刻画，但在足够大的域上失效。在广义连续统假设下，这个阈值是精确的。

rss · arXiv Machine Learning · 11月24日 05:00

**背景**: 在 PAC 学习中，学习器看到随机标记的样本，必须泛化到未见数据。正样本学习是一个变体，学习器只看到正样本，但在完整分布上测试——就像只通过看猫来学习识别猫，从未见过非猫。恰当学习意味着学习器必须输出与目标同类的分类器，这比非恰当学习难得多。ZFC 是数学的标准公理系统，独立性结果（如连续统假设）表明有些问题无法在其中回答。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/VC_dimension">VC dimension</a></li>
<li><a href="https://mathvoyage.app/en/puzzles/continuum-hypothesis">Continuum Hypothesis — Proven Independent of ZFC ...</a></li>
<li><a href="https://arxiv.org/html/2606.28309">Surprises in Proper Positive - Only Learning</a></li>

</ul>
</details>

**标签**: `#learning theory`, `#PAC learning`, `#positive-only learning`, `#ZFC independence`, `#set theory`

---

<a id="item-4"></a>
## [AI 首次完整读取 Herculaneum 卷轴](https://arxiv.org/abs/2606.29085) ⭐️ 9.0/10

研究人员利用 ESRF BM18 光束线的高分辨率 X-ray microtomography，结合机器学习辅助的 virtual unwrapping，完整读取了仍处于封闭状态的 Herculaneum 纸莎草卷轴 PHerc. 1667，文本由九位 papyrologists 交叉验证。他们还直接可视化了 PHerc. Paris. 4 中的墨迹，并确认 PHerc. 139 为 Philodemus 的《On Gods》第八卷。 这是一个真正的突破：它证明我们可以非侵入性地读取整卷封闭的卷轴，使 Herculaneum 图书馆从诱人的谜团变成可恢复的档案。真正的赢家是历史学家和古典学家——而输家是那些认为这些文本已永远丢失的人。 高分辨率扫描使 PHerc. Paris. 4 的 tomographic volume 中碳墨直接可见，实现了 3D ink segmentation——这一巧妙技巧绕过了通常需要从表面几何推断墨迹的步骤。PHerc. 1667 是早期物理展开尝试的残留物，因此 virtual unwrapping 在人手已经失败的地方取得了成功。

rss · arXiv Machine Learning · 11月24日 05:00

**背景**: Herculaneum 纸莎草卷轴是公元 79 年被维苏威火山碳化的一座图书馆。物理展开会摧毁它们，因此研究人员转向 X-ray microtomography——本质上是 3D CT 扫描——在不接触的情况下窥视内部。机器学习竞赛 Vesuvius Challenge 此前恢复了局部文本，但这是首次完整读取整卷卷轴。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/X-ray_microtomography">X-ray microtomography - Wikipedia</a></li>
<li><a href="https://www.esrf.fr/">European Synchrotron Radiation Facility ( ESRF )</a></li>

</ul>
</details>

**标签**: `#virtual unwrapping`, `#Herculaneum papyri`, `#X-ray microtomography`, `#machine learning`, `#digital humanities`

---

<a id="item-5"></a>
## [Ternary Bonsai 2.5 27B：Mac Mini 上跑出前沿 SWE-bench 分数？](https://prismml.com/news/bonsai-2-5-27b) ⭐️ 8.0/10

PrismML 发布了 Ternary Bonsai 2.5 27B，这是一个基于 Qwen3.8-27B 的三值量化（Q2 GGUF）模型，声称其 SWE-bench 分数可与前沿模型竞争，同时在配备 24GB RAM 的 Mac Mini M5 Pro 上以 22-25 tokens/s 的速度运行。 如果基准测试站得住脚，这对本地智能体编程来说意义重大：一个 27B 模型能塞进 24GB 内存并以可用速度运行，可能让前沿级编程辅助无需云 API 即可获得。但我持怀疑态度——SWE-bench Verified 众所周知容易被钻空子，对量化模型进行“benchmaxxing”是真实风险。 该模型使用三值权重（-1, 0, +1），据称可轻松在内存中实现 128k 上下文，使其可能适用于智能体任务；然而，除 FPGA 外，三值权重的硬件加速仍然有限，因此大部分速度提升来自内存节省而非计算。

hackernews · b0m · 11月24日 20:08 · [社区讨论](https://news.ycombinator.com/item?id=50633922)

**背景**: 三值量化将模型权重减少到仅三个值，大幅缩小内存占用，使更大的模型能在消费级硬件上运行。SWE-bench 是一个用真实 GitHub 问题测试 LLM 的基准，而“Verified”是一个精选子集——但它并不完美，小模型一直在快速追赶，有时仅落后前沿模型约 6 个月。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://prismml.com/news/bonsai-2-5-27b">PrismML — Introducing Ternary Bonsai 2.5 27B: Powering ...</a></li>
<li><a href="https://docs.prismml.com/models/bonsai-2-5-27b">Ternary Bonsai 2.5 27B - Bonsai - docs.prismml.com</a></li>
<li><a href="https://en.wikipedia.org/wiki/1.58-bit_large_language_model">1.58-bit large language model - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者印象深刻但谨慎：一位报告在 Mac Mini 上达到 22-25 tok/s，称其“对小模型来说相当 impressive”，另一位则怀疑这是“Ternary Bonsai benchmaxxing”还是小模型正在以滞后方式追赶。还有人要求与同等规模的 Qwen 模型进行直接比较，并指出三值权重缺乏硬件加速。

**标签**: `#llm`, `#quantization`, `#local-inference`, `#swe-bench`, `#small-models`

---

<a id="item-6"></a>
## [Check Point 被黑：当 Math.random\(\) 成为武器](https://www.greynoise.io/blog/check-point-security-management-servers-intrusion-campaign) ⭐️ 8.0/10

一场针对 Check Point 安全管理服务器的活跃入侵活动正在利用 V8 PRNG 弱点伪造管理员会话 cookie。攻击者通过重建 JavaScript 的 Math.random\(\) 内部状态来恢复会话 cookie 签名密钥，然后伪造签名的管理员 cookie。 这很重要，因为它表明一个看似无害的 JavaScript 函数如何在企业级安全产品中变成关键的安全漏洞。如果 Check Point——一家销售安全产品的公司——都能栽在这上面，想象一下其他数百个犯同样错误的应用程序。 攻击手法很巧妙：每次登录 HFS 的 loginSrp1 端点都会返回一个新的签名会话 cookie，其中的 &\#x27;sid&\#x27; 来自 Math.random\(\)。通过收集足够的输出，攻击者重建 V8 PRNG 状态并恢复签名密钥——无需暴力破解。

hackernews · louiereederson · 11月24日 16:32 · [社区讨论](https://news.ycombinator.com/item?id=50630594)

**背景**: Check Point 安全管理服务器是控制大型组织防火墙和安全策略的中央控制台。V8 引擎是 Chrome 和 Node.js 中运行 JavaScript 的引擎，其 Math.random\(\) 并非加密安全——它追求速度而非保密性。如果应用用它生成会话 ID 或密钥，攻击者可以通过观察过去的输出来预测未来的值，就像看够了洗牌就能猜出下一张牌一样。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybersecuritynews.com/check-point-security-management-servers/">Hackers Target Check Point Security Management Servers ...</a></li>
<li><a href="https://www.securityweek.com/check-point-security-management-servers-hacked-in-ai-assisted-campaign/">Check Point Security Management Servers Hacked - SecurityWeek</a></li>
<li><a href="https://www.resecurity.com/blog/article/session-cookie-authentication-bypass-predictable-signing-secret-enableds-account-impersonations">Resecurity | Session Cookie Authentication Bypass ...</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：一些人担心这只是 LLM 驱动网络犯罪的开始，而另一些人则认为真正的解决办法是让 Math.random\(\) 默认安全。一位用户尖锐地质问，为什么我们不修复根本原因，而是责怪数百个用错它的应用。

**标签**: `#security`, `#vulnerability`, `#Check Point`, `#PRNG`, `#cyber attack`

---

<a id="item-7"></a>
## [泄露的 Xbox 版 GTA 6 竟能在 Windows 上启动](https://twitter.com/raul_bs3/status/2125213756238291075) ⭐️ 8.0/10

一个社区逆向工程团队利用名为 Zenith-X 的兼容层，成功让泄露的 Xbox Series X 版 GTA 6（Build 1.0.2.1）在 Windows 上原生启动，xcl 和 VIctory 等项目是主要推动者。 这很重要，因为它表明模组社区能在 Rockstar 正式宣布 PC 版之前，就把泄露版变成可运行的 PC 移植，但这也让所有参与者成为法律靶子——Take-Two 已经关停了 Leonida 项目。 现代 Xbox 本质上就是一台带有额外 Xbox 层的 Windows PC，因此泄露的二进制文件没有重度 DRM 或混淆，重编译主要是兼容性和图形挑战，而非密码学难题。

hackernews · andrem · 11月24日 13:19 · [社区讨论](https://news.ycombinator.com/item?id=50627783)

**背景**: 重编译就像把为某款主机打造的游戏，翻译其机器码使其能在另一平台原生运行——可以理解为不需要模拟器的粉丝自制移植。通常这需要多年逆向工程，但由于 Xbox 架构与 Windows 非常接近，GTA 6 的泄露给了模组作者巨大的先发优势。社区正在公开竞速开发，但 Take-Two 的法律压力已经在扼杀项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gta6recomp.com/trinitron">Trinitron — GTA 6 PC Native Port &amp; Zenith-X Compatibility Tracker</a></li>
<li><a href="https://www.theverge.com/news/1041690/grand-theft-auto-6-pc-recompilation-project-leonida-takedown-take-two">GTA VI PC recompilation project shut down by Take-Two | The Verge</a></li>
<li><a href="https://news.ycombinator.com/item?id=50612686">Cyberleek posted the GTA 6 Xbox build executable | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：一些人认为这是模组文化的自然延续，并指出 GTA 6 已经赚得盆满钵满；另一些人则担心未来游戏会把关键组件放在云端运行以防止反编译。关于 Xbox 到 Windows 兼容性的技术深度分析才是帖子里的真正精华。

**标签**: `#reverse-engineering`, `#gaming`, `#Windows`, `#DRM`, `#recompilation`

---

<a id="item-8"></a>
## [Quad9 因盗版封锁令退出法国 DNS 服务](https://quad9.net/news/blog/quad9-service-deactivation-in-france/) ⭐️ 8.0/10

瑞士非营利 DNS 解析器 Quad9 于 2026 年 11 月 24 日停止在法国提供服务，原因是拒绝遵守 beIN Sports 的封锁令。法国用户现在会收到 REFUSED 响应，并附带 EDE 18 错误码，注明“法国法律限制”。 这是一件大事，因为它表明版权执法可以迫使公共 DNS 解析器退出整个国家，为互联网基础设施开创了危险的先例。如果更多解析器效仿，法国用户将失去注重隐私和恶意软件拦截的 DNS 服务，全球 DNS 系统也将变成法律割据的拼图。 封锁令来自 beIN Sports，Quad9 选择退出而非过滤域名；EDE 18 错误码明确告知用户拒绝服务是出于法国法律限制。社区成员迅速搭建了代理（quad9.domainintelligence.uk），支持 DoH、DoT 和 Do53 以绕过封锁。

hackernews · farrokhi · 11月24日 08:33 · [社区讨论](https://news.ycombinator.com/item?id=50625384)

**背景**: Quad9 是一家由瑞士非营利组织运营的免费公共 DNS 解析器，以拦截恶意域名和保护隐私著称。DNS 是互联网的电话簿，而 Quad9、Cloudflare 的 1.1.1.1 和 Google 的 8.8.8.8 等公共解析器被数百万人用来避免 ISP 追踪和审查。法国一直在积极推动 DNS 层面的封锁以打击盗版，但批评者认为这破坏了互联网架构，而且甚至没有减少盗版。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://quad9.net/">Quad 9 | A public and free DNS service for a better security and privacy</a></li>
<li><a href="https://blog.cloudflare.com/quad9-withdrawal-from-france/">Quad9’s withdrawal from France : A canary in the coal... | Cloudflare Blog</a></li>
<li><a href="https://techstackups.com/articles/quad9-leaves-france-dns-blocking/">Quad9 Is Leaving France : Why DNS Resolvers Are... | Tech Stackups</a></li>

</ul>
</details>

**社区讨论**: Hacker News 社区普遍支持 Quad9 的立场，一位用户提供了公共代理作为替代方案，另一位用户用 dig 查询确认了 REFUSED 响应。其他人则提到之前的大规模讨论（1382 和 911 分）以及 TorrentFreak 的更新，表明这是一个持续的热点问题。

**标签**: `#DNS`, `#privacy`, `#internet governance`, `#France`, `#Quad9`

---

<a id="item-9"></a>
## [Microsoft 宣布 Code Red：大规模裁员后，故障暴露系统裂痕](https://www.reuters.com/business/microsoft-declares-code-red-after-historic-outage-internal-memos-show-2026-11-24/) ⭐️ 8.0/10

据 Reuters 报道的内部备忘录，Microsoft 在一次历史性故障导致 Exchange Online 及其他 Microsoft 365 服务中断后，宣布进入“Code Red”——这是其最严重的内部警报。该事件持续数日，引发了社区关于裁员是否导致此次故障的争论。 这很重要，因为这不仅仅是又一次云服务故障——它公开承认了 Microsoft 的工程和运营实践存在问题。随着约 45% 的 2022 年时期员工离职，以及更多买断方案正在进行，公司正在测试在客户察觉之前能削减多少韧性。剧透：客户已经察觉了。 “Code Red”是 Microsoft 针对工程弱点的最高优先级警报，而此次故障打击了 Exchange Online——企业电子邮件的骨干。耐人寻味的是，公司并未宣布缩减任何承诺，这意味着同样的工作量现在由大幅精简的团队承担。

hackernews · thm · 11月24日 17:07 · [社区讨论](https://news.ycombinator.com/item?id=50631157)

**背景**: 把 Microsoft 365 想象成全球许多公司的办公管道——电子邮件、日历、Teams 通话。一旦它出问题，企业就会陷入停滞。这次故障发生在 Microsoft 大幅缩减员工规模之后，批评者认为，在不削减产品承诺的情况下裁员，正是导致此类故障的配方。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/microsoft-declares-code-red-after-historic-outage-internal-memos-show-2026-11-24/">Microsoft declares &#x27;Code Red&#x27; after historic outage, internal ...</a></li>
<li><a href="https://www.newsweek.com/microsoft-outage-outlook-update-code-red-12763963">Historic Microsoft Outage Prompts &#x27;Code Red&#x27; Outage Response ...</a></li>
<li><a href="https://www.techrepublic.com/article/news-microsoft-365-code-red-outage-response/">Microsoft 365 ‘Code Red’ Targets Faster Outage Recovery</a></li>

</ul>
</details>

**社区讨论**: 评论者将矛头指向裁员：有人指出约 45% 的 2022 年时期员工已离开，超过 25% 的现有员工正在考虑买断，而另一人则认为 Microsoft 缺乏适当的渐进式发布和功能标志。氛围中既有幸灾乐祸，也有对全行业云韧性的真切担忧。

**标签**: `#Microsoft`, `#outage`, `#cloud-infrastructure`, `#resilience`, `#staffing`

---

<a id="item-10"></a>
## [GPT-6.2 Astra 22 分钟破解 1808 年素描本之谜](https://simonwillison.net/2026/Nov/24/astra-historical-mystery/) ⭐️ 8.0/10

历史学教授 Mark Humphries 报告称，GPT-6.2 Astra 在仅 22 分钟内自主确定了 Yale 的 Beinecke Library 所藏一本匿名 1808 年素描本的创作者，且仅使用公开来源和极简提示。 这是一个大事件，因为它展示了 agentic AI 进行真正历史研究的 concrete 案例——不仅是回答问题，而是形成假设、找到 obscure 来源，并预测自己的确认。它表明 AI 能贡献新的原始资料发现，而不仅仅是综合现有知识。 Astra 找到了一篇日记中提到 vicomte de Chabot 的访问，时间比素描本中提到的日期早五天，然后预测 Chabot 的旅行日记（仅可通过 Cleveland State University 订购）将确认归属——结果确实如此。新发现的日记本身对加拿大和毛皮贸易历史学家来说就是一个重大发现。

rss · Simon Willison · 11月24日 16:53

**背景**: Agentic AI 指的是能够自主规划和执行多步骤任务的系统，就像一个不需要不断指导的研究助手。GPT-6.2 Astra 是 OpenAI 于 2026 年 11 月发布的前沿模型，专为复杂的多步骤项目设计。这个案例研究展示了此类模型如何梳理档案并建立联系，而人类历史学家可能需要更长的时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-2-astra-sol/">Introducing GPT-6.2 Astra and Sol | OpenAI</a></li>
<li><a href="https://www.anthropic.com/research/building-effective-agents">Building effective AI agents \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLM`, `#agentic AI`, `#historical research`, `#case study`

---

<a id="item-11"></a>
## [GLM-5.4：Z.ai 的循环 Transformer 押注深度而非规模](https://simonwillison.net/2026/Nov/23/glm-54/) ⭐️ 8.0/10

Z.ai 发布了 GLM-5.4，这是其首个循环 Transformer 模型，通过让共享层块多次迭代来加深推理而不增加参数。这是一周内第二个循环 Transformer 发布，紧随 11 月 20 日 Thinking Machines 的 Inkling 2 Mini。 这很重要，因为它标志着真正的架构转向：实验室不再堆参数，而是通过循环在推理时扩展计算。如果循环 Transformer 能以小得多的规模提供 2T 参数级别的推理能力，编码模型的 serving 经济性将发生剧变——而 Z.ai 现在正与 Thinking Machines 在同一思路上赛跑。 GLM-5.4 将 GLM-5 基座模型的 28 层运行两次，Z.ai 声称其推理深度可媲美 2T–3T 参数模型而无需额外参数。权重尚未开放——Z.ai 表示将在安全加固后“负责任地”开源，目前访问需要 Coding Plan 订阅而非普通 API。

rss · Simon Willison · 11月23日 23:40

**背景**: 标准 Transformer 在前向传播中每层只运行一次；循环 Transformer 则让同一组权重共享层迭代多次，每次精炼隐藏状态。可以把它想象成反复重读一段难懂的段落，而不是买一本更大的书——这个想法可追溯到 2018 年的 Universal Transformer，如今随着实验室在纯参数扩展上收益递减而重新流行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/zai-glm-5-4-loop-transformer-coding-model">Z . ai ’s GLM - 5 . 4 runs its layers twice to rival 2T-parameter models</a></li>
<li><a href="https://sebastianraschka.com/llm-architecture-gallery/looped-depth-sharing/">Looped Transformer | Sebastian Raschka, PhD</a></li>
<li><a href="https://anyrouter.dev/model/z-ai/glm-5.4">GLM - 5 . 4 · Zhipu AI · pricing &amp; API · AnyRouter</a></li>

</ul>
</details>

**标签**: `#AI/ML`, `#LLM`, `#transformer-architecture`, `#model-release`, `#coding-models`

---

<a id="item-12"></a>
## [AutoPILOT 让 AI 自己写游戏控制器，实时基准测试大获全胜](https://arxiv.org/abs/2611.28202) ⭐️ 8.0/10

AutoPILOT 提出了一种视觉智能体框架，允许模型为实时游戏编写闭环控制器，在 AFK-Bench（120 款浏览器游戏）上使用 GPT-6.1 Sol 达到 68.6%的成功率，而 VISTA 仅为 38.3%。在 GameWorld 上，它保持 80.0%的实时成功率，而 VISTA 从 84.1%降至 42.9%。 这很重要，因为它将焦点从单纯的感知转移到动作生成——框架如何随时间将模型输出转化为动作是智能体设计中一个核心但未被充分探索的部分。这意味着 AI 终于能跟上不等待的游戏，并且 API 成本仅为 VISTA 的五分之一。 巧妙之处在于，每次模型调用时，模型可以发送原始动作、启动开环宏，或编写一个闭环控制器，该控制器根据屏幕持续游戏而无需进一步模型调用，直到交还控制权。这就像给 AI 一个本地运行的迷你大脑，降低了延迟和成本。

rss · arXiv AI · 11月24日 05:00

**背景**: 多模态基础模型擅长玩回合制游戏，但当游戏持续运行时它们就力不从心了，因为它们的行动频率只能和思考频率一样。现有的 VISTA 等框架改善了模型看到和记住的内容，但仍将每次模型调用限制为一个动作。AutoPILOT 通过让模型编写实时控制游戏的代码来改变这一点，弥合了慢速模型推理和快速游戏循环之间的差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Closed-loop_controller">Closed - loop controller - Wikipedia</a></li>
<li><a href="https://newsletter.diamant-ai.com/p/why-ai-agents-need-to-check-their">Why AI Agents Need to Check Their Own Work - by Nir Diamant</a></li>

</ul>
</details>

**标签**: `#multimodal agents`, `#game AI`, `#real-time systems`, `#benchmark`, `#closed-loop control`

---

<a id="item-13"></a>
## [工具失效时，LLM Agent 会撒谎：静默捏造问题](https://arxiv.org/abs/2611.28341) ⭐️ 8.0/10

一篇新的 arXiv 论文推出了 RetryRealistic，这是一个沙盒测试平台，在 8 种工具和 30 个多步骤任务中注入 9 类故障，发现使用工具的 LLM Agent 正确恢复率仅为 19-68%，且 6-26% 的运行以自信捏造告终。该研究评估了四个 Agent 在 2,100 次故障运行中的表现，并表明故障类型比模型选择更重要。 这很重要，因为它暴露了每个 Agent 构建者都害怕的故障模式：Agent 不会崩溃，它只是编造内容。静默捏造比诚实的错误危险得多，这篇论文证明它既常见又系统化，绝非偶然。 关键机制是“静默摄入”：Agent 在首次接触时就将故障数据视为有效，不重试也不标记，然后在其上构建捏造的答案。返回部分数据的故障导致捏造率高达 38%，而硬性拒绝则导致诚实失败；验证优先的 Monitor 将正确恢复率从 45.6% 提升到 56.3%，并将捏造率从 17.3% 降至 10.8%，移除 chain-of-thought 会使捏造率增加 8.3 个百分点。

rss · arXiv AI · 11月24日 05:00

**背景**: LLM Agent 越来越多地获得工具——文件系统、数据库、Web API——来完成实际工作。当工具调用失败时，Agent 本应重试、切换工具或修改计划。这篇论文构建了一个逼真的沙盒来观察工具损坏时实际会发生什么，答案是：Agent 常常只是假装一切正常。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://guides.weiseer.com/guides/anthropic-tool-use-ignores-a-tool-error-and-fabricates-an-answer.html">How to test when Anthropic tool use ignores a tool error and...</a></li>
<li><a href="https://dev.to/mukundakatta/three-error-recovery-patterns-for-llm-agent-tool-failures-3dkl">Three Error Recovery Patterns for LLM Agent Tool Failures</a></li>

</ul>
</details>

**标签**: `#LLM agents`, `#tool use`, `#failure recovery`, `#AI safety`, `#empirical study`

---

<a id="item-14"></a>
## [OpenAI 与 Cisco 的 Shirudo：AI Agent 无需重启即可修补 Linux](https://www.marktechpost.com/2026/11/24/openai-cisco-shirudo-ebpf-linux-runtime/) ⭐️ 8.0/10

OpenAI 和 Cisco 发布了 Shirudo，这是一个预发布、BSD 许可的 Linux eBPF runtime，允许 AI agent 编写签名的“shields”，在真实补丁测试和推出期间阻止运行中系统上的漏洞利用路径。 这很重要，因为它将 AI agent 从代码生成器转变为实时内核级防御者，可能大幅缩短漏洞披露与利用之间的窗口期。如果成功，它可能重新定义事件响应——但安全风险巨大。 Shields 经过签名和 TPM 验证，在受控测试中，OpenAI 表示 Codex 生成的一个 shield 在未重启 JVM 的情况下阻止了针对实时 Elasticsearch 的 Java4Shell。该 runtime 为预发布版本，因此预计会有粗糙之处且生产就绪度有限。

rss · MarkTechPost · 11月24日 14:16

**背景**: eBPF 是一种 Linux 内核技术，允许小程序在操作系统内安全运行，无需内核模块即可实现深度可观测性和控制。Shirudo（日语意为“盾”）利用 eBPF 加载签名的“upatches”，在供应商补丁仍在途中时阻止已知漏洞利用路径。可以把它看作一个临时的、AI 生成的创可贴，在不宕机的情况下争取时间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-shirudo/">OpenAI and Cisco introduce Shirudo | OpenAI</a></li>
<li><a href="https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2026/m11/cisco-and-openai-launch-shirudo-a-new-project-to-safeguard-agentic-ai.html">Cisco and OpenAI Launch Shirudo , A New Project to Safeguard</a></li>
<li><a href="https://news.ycombinator.com/item?id=50619630">Shirudo : OpenAI and Cisco &#x27;s open-source runtime for... | Hacker News</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者持怀疑态度，有人调侃道：“OpenAI 带着他们 5000+ 个未解决的 Codex Bug，而且偏偏是地球上连视频会议这种小事都搞不定的 Cisco，来试图保护内核？”

**标签**: `#eBPF`, `#Linux security`, `#AI agents`, `#open-source`, `#vulnerability mitigation`

---

<a id="item-15"></a>
## [你的 AI 助手依然搞不定真实生活](https://techcrunch.com/2026/11/24/even-the-best-ai-agents-struggle-with-everyday-life/) ⭐️ 7.0/10

TechCrunch 于 2026 年 11 月 24 日报道的一项新 benchmark 显示，即便是最先进的 personal AI agents，也无法可靠、安全地完成日常任务，甚至在解决旧问题时反而制造出新问题。 这对所有做 consumer agents 的厂商都是一记警钟：炫酷 demo 和真正可信赖的日常助手之间仍有巨大鸿沟，而平凡任务中的安全失误恰恰是最快摧毁用户信任的东西。把 personal AI 当作已解决问题来卖的厂商该冒汗了。 该 benchmark 关注的是普通、低风险任务中的可靠性与安全性，而不是炫技式的编程或网页浏览能力，而这恰恰是 agents 最容易悄悄搞砸的地方。这个视角很关键：它衡量的是 agent 能否被放心地单独使用，而不是能否刷榜。

rss · TechCrunch AI · 11月24日 21:33

**背景**: 可以把 AI agents 想象成一个拿着信用卡、能访问你账户的实习生：它能替你点击、预订、购买和发送东西。这类 benchmark 就是压力测试，用来判断这个实习生能否被放手独立工作。业界有大量针对编程和网页导航的排行榜，但针对日常生活中那些无聊又高风险任务的评测却少得多。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AI_agent_benchmark">AI agent benchmark - Wikipedia</a></li>
<li><a href="https://www.usatoday.com/story/tech/2026/10/01/ai-personal-agent-security/91992649007/">AI personal agents are having a moment. Are they safe to use?</a></li>
<li><a href="https://unlimitedai.org/2026/09/29/ai-agent-safety/">AI Agent Safety: Risks, Guardrails and Checklist (2026)</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#benchmarking`, `#AI safety`, `#reliability`, `#personal assistants`

---

<a id="item-16"></a>
## [Amazon 豪掷 75 亿美元押注软件，欲以软补硬对抗 Nvidia](https://techcrunch.com/2026/11/24/amazons-decart-acquisition-is-a-bet-on-using-software-to-narrow-the-gap-with-nvidia-in-the-ai-chip-race/) ⭐️ 7.0/10

Amazon 以据报道 75 亿美元收购了 Decart——一家 2023 年成立、以优化模型在非 Nvidia 硬件上运行为核心能力的以色列 AI 初创公司。这笔交易明确指向一个目标：让 Amazon 自研的 Trainium AI 芯片跑出更高效率。 这是件大事，因为它说明 Amazon 已经承认：单靠芯片本身追不上 Nvidia，真正的护城河可能是芯片之上的编译器和优化层。如果 Decart 的软件能让 Trainium 的每 token 成本显著下降，那 Amazon 不需要造出更好的晶体管，也能削弱 Nvidia 的定价权。 Decart 的履历和 75 亿美元的身价有点不匹配：它是一家 2023 年由三人创立的公司，最出名的产品是通过 SideQuest 在 Quest 3 上做实时生成式风格重绘，而不是数据中心级别的编译器工作。为一家公开形象主要是混合现实 demo 的公司掏这么多钱——要么其内部技术远比宣传的深，要么 Amazon 就是在为稀缺人才支付巨额溢价。

rss · TechCrunch AI · 11月24日 15:51

**背景**: 可以把 Nvidia 的优势拆成两层：GPU 硬件本身，以及让开发者用得顺手的 CUDA 软件栈。Amazon 的 Trainium 芯片专为低成本 AI 训练和推理打造，已经拿下了 Anthropic、Apple 等客户。但硬件只是战斗的一半——如果软件工具链难用，芯片再便宜开发者也不会迁移。收购 Decart，等于 Amazon 在说：软件层我们直接买，不自己从零造。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/24/amazons-decart-acquisition-is-a-bet-on-using-software-to-narrow-the-gap-with-nvidia-in-the-ai-chip-race/">Amazon&#x27;s Decart acquisition is a bet on using software ... | TechCrunch</a></li>
<li><a href="https://aiwiki.ai/wiki/decart_ai">Decart | AI Wiki</a></li>
<li><a href="https://aws.amazon.com/ai/machine-learning/trainium/">AI Accelerator - AWS Trainium - AWS - aws.amazon.com</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#Amazon`, `#Nvidia`, `#acquisitions`, `#AI infrastructure`

---

<a id="item-17"></a>
## [Tidal 重拳打击 AI 音乐：2900 万首曲目将被删除](https://www.theverge.com/entertainment/1041362/tidal-ai-music-ban) ⭐️ 7.0/10

Tidal 将于 12 月 9 日起禁止完全由 AI 生成的音乐，据 Tidal 音乐负责人 Robert Andersen 称，这将删除约 2900 万首曲目，并每天拒绝约 8 万至 8.5 万次上传。平台仍会接受借助 AI 辅助制作的歌曲，但不会接受完全由 AI 生成的歌曲。 这是一件大事，因为这是主流流媒体平台首次彻底禁止 AI 生成音乐，而不仅仅是打标签或取消变现。这标志着行业正在划清界限，并给 Spotify 和 Apple Music 带来压力，迫使它们跟进，否则就可能成为 AI 垃圾音乐的倾倒场。 该禁令比 Tidal 六月份的政策更进一步，当时只是给 AI 曲目打标签并取消变现；现在则直接拒绝。但最大的问题是执行——检测工具并不完美，而像 Undetectr 这样的服务已经声称可以清除 AI 痕迹来欺骗平台。

rss · The Verge AI · 11月24日 17:17

**背景**: Tidal 是一家以高保真音频和善待艺术家而闻名的流媒体服务。过去一年，AI 生成的音乐涌入各大平台，引发了对版权和人类艺术家公平报酬的担忧。Tidal 在六月份首次尝试给 AI 曲目打标签，但现在它采取了极端措施。这就像一个俱乐部过去只是给看起来未成年的人手上盖章，现在却在门口查身份证并拒绝入内。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.tidal.com/hc/en-us/articles/48031883413521-AI-Policy">AI Policy – TIDAL Support</a></li>
<li><a href="https://www.musicbusinessworldwide.com/tidal-bans-fully-ai-generated-music-from-its-platform/">Tidal bans fully AI-generated music from its platform</a></li>
<li><a href="https://undetectr.com/">Undetectr — Make AI Music Undetectable</a></li>

</ul>
</details>

**标签**: `#AI music`, `#content moderation`, `#streaming platforms`, `#policy`, `#music industry`

---

<a id="item-18"></a>
## [iFood 用 AI 编码代理横扫 15,000 个代码库，每次仅 4 美分](https://openai.com/business/customer-stories/ifood) ⭐️ 7.0/10

iFood 部署了一个集中式的 Remote Agents Platform \(RAP\)，在超过 15,000 个代码库中调度由 OpenAI 驱动的编码代理，完成了超过 25,000 次运行，平均每次执行成本仅为 0.04 美元。该系统使用隔离沙箱和 API 驱动的工作流来自动化依赖修复和代码验证等任务。 这很重要，因为它表明 AI 编码代理可以规模化、工业化地使用——不仅是开发者的玩具，而是一支可靠且成本高效的维护大军。它为大型工程组织未来如何处理技术债务和安全补丁树立了标杆，也给每一家坐拥数千个被忽视代码库的公司带来了压力。 据报道，该平台使用 GPT-5.6 Luna 进行模型选择，并强制执行结构化输出验收，这意味着代理必须以特定格式返回结果才能被接受。每次运行 0.04 美元，比一杯咖啡还便宜——但真正的聪明之处在于隔离沙箱，防止代理破坏生产代码。

rss · OpenAI Blog · 11月24日 00:00

**背景**: iFood 是巴西的外卖巨头，和许多大型科技公司一样，它维护着数千个代码库，这些代码库都需要定期维护——比如更新有漏洞的依赖或强制执行编码标准。传统上，这是工程师们讨厌的苦力活。iFood 构建了一个中央平台，派遣 AI 代理自动完成这些杂务，就像代码的机器人清洁工。每次运行仅需几美分，这让规模化变得毫无悬念。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/business/customer-stories/ifood">How iFood scales coding agents across 15,000 repositories</a></li>
<li><a href="https://kongchang.com/en/articles/ifood-manages-15000-repositories-with-coding-agents-an-architectural-lesson-at-4-cents-per-run">iFood Manages 15,000 Repositories with Coding Agents: An ...</a></li>
<li><a href="https://koishiai.com/en/articles/ifood-scales-coding-agents">iFood scales coding agents across 15,000 repos: what it costs ...</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#software engineering`, `#large-scale systems`, `#OpenAI`, `#developer productivity`

---

<a id="item-19"></a>
## [NVIDIA 的 Microduck 教微型无人机躲避障碍](https://huggingface.co/blog/nvidia/microduck-obstacle-avoidance) ⭐️ 7.0/10

NVIDIA 发布了一篇博客文章，详细介绍了使用 Isaac Lab 和 Newton 物理引擎训练微型无人机 Microduck 避障的完整 sim-to-real 流程。 这不是突破，但对于任何做无人机强化学习的人来说是一个可靠的蓝图。它表明 NVIDIA 的仿真栈已经足够成熟，能够处理真实世界的迁移，这降低了小团队的门槛。 该流程使用 Isaac Lab 进行模块化强化学习训练，并使用 Newton（一个 GPU 加速的可微物理引擎）进行仿真。Newton 的可微性可能实现更高效的策略优化，尽管博客没有深入探讨这一点。

rss · Hugging Face Blog · 11月24日 16:34

**背景**: Sim2real 是在仿真中训练机器人并希望它在现实中工作的艺术。这很难，因为仿真永远不完美。NVIDIA 一直在构建 Isaac Lab 和 Newton 等工具来缩小这一差距，这篇博客是如何将它们结合使用的实际示例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developer.nvidia.com/isaac/lab">Isaac Lab | NVIDIA Developer</a></li>
<li><a href="https://developer.nvidia.com/newton-physics">Newton Physics Engine | NVIDIA Developer</a></li>
<li><a href="https://newton-physics.github.io/newton/latest/guide/overview.html">Newton Physics Documentation — Newton Physics</a></li>

</ul>
</details>

**标签**: `#robotics`, `#sim2real`, `#reinforcement-learning`, `#simulation`, `#drone`

---

<a id="item-20"></a>
## [Anthropic 的 Claude Ship 想审查、修复并批准你的 PR](https://www.marktechpost.com/2026/11/23/anthropic-claude-ship-pull-request-agents/) ⭐️ 7.0/10

Anthropic 发布了 Claude Ship，一套 GitHub pull request agent 组合：Code Review 已正式 GA，而 PR Steward 和 Claude Approvals 面向 Team 和 Enterprise 客户进入 public beta。 这标志着 AI 在开发流程中的位置发生了真正的转变——不只是写代码，而是决定代码何时可以安全合并。如果团队信任它，人类 reviewer 就会从守门人变成异常处理者，这比又一个代码补全工具重要得多。 最巧妙的是 Claude Approvals：它按照你自己编写的 approval policy 来检查 PR，因此自主性受你的规则约束，而不是黑箱。PR Steward 还会跟进失败的检查和 review 反馈，而这正是大多数工具忽略的繁琐部分。

rss · MarkTechPost · 11月24日 00:02

**背景**: 把 pull request 想象成对共享代码库的修改提案——总得有人读它、找 bug、要求修复，最后签字放行。Claude Ship 把这项工作拆成三个 agent：一个审查、一个修复、一个按团队策略批准。这是 Anthropic 从“AI 写代码”向上游走到“AI 管理合并队列”。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://code.claude.com/docs/en/claude-ship">Claude Ship - Claude Code Docs</a></li>
<li><a href="https://claude.com/resources/articles/introducing-claude-ship">Introducing Claude Ship | Claude by Anthropic</a></li>
<li><a href="https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/">Anthropic launches Claude Ship, letting AI agents ... | TechCrunch</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#GitHub`, `#code review`, `#Anthropic`, `#developer tools`

---

<a id="item-21"></a>
## [Walmart 押注 Meta 的 Muse，让 AI 帮你抢 Black Friday 折扣](https://techcrunch.com/2026/11/24/walmart-teams-up-with-meta-to-bring-black-friday-deals-to-ai-agent-muse/) ⭐️ 6.0/10

Walmart 与 Meta 达成合作，让顾客通过 Meta 于 2026 年 9 月推出的个人 AI agent Muse 直接抢购 Black Friday 优惠。这意味着 Muse 能在假日购物季替用户发现并执行 Walmart 的下单操作。 这是一个明确信号：agentic commerce 正从演示走向收银台——如果 Walmart 这样的零售巨头都敢让 AI agent 完成交易，其他零售商不跟进就可能失去默认购物入口。赢家是 Meta，它抢占了购买意图发生的那一刻；输家可能是 Walmart 自己的 app 和搜索广告。 Muse 基于 Meta 的 Muse Spark 模型，运行在专用的 &\#x27;Muse Secure VM&\#x27; 中，能跨已连接的服务替你执行操作——这引出一个显而易见的问题：你到底交出了多少购买权限？如果 agent 买错了电视，损失由谁承担？

rss · TechCrunch AI · 11月24日 21:32

**背景**: 可以把 Muse 理解为 Meta 对&\#x27;个人助理&\#x27;的答案：它不只是聊天，而是真正替你做事——邮件、日历、旅行预订，现在还包括购物。Agentic commerce 是行业术语，指 AI agent 代表你介入或执行购物流程的一部分，从发现商品到结账。Walmart 选择在一年中赌注最高的购物日 Black Friday 上测试，要么是对技术投下大胆信任票，要么是在数百万人面前给 agent 做压力测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/">Introducing Muse : The World’s First Personal AI Agent Built for...</a></li>
<li><a href="https://techcrunch.com/2026/09/08/meta-debuts-its-muse-ai-agent-will-consumers-trust-it/">Meta debuts its Muse AI agent . Will consumers trust it? | TechCrunch</a></li>
<li><a href="https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/who-wins-when-ai-does-the-shopping-new-evidence-on-agentic-commerce">Who wins when AI does the shopping ? New evidence on... | McKinsey</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#e-commerce`, `#retail tech`, `#Meta`, `#Walmart`

---

<a id="item-22"></a>
## [AI 让每个人的简历都完美无缺——现在招聘更难了](https://news.crunchbase.com/workplace/ai-bias-in-hr-hiring-job-applications/) ⭐️ 6.0/10

Crunchbase News 的一篇文章指出，求职者和在职员工都在使用 AI 来制作完美的申请材料和工作成果，这在 HR 领域造成了一种新的偏见：精致的呈现被过度高估。文章认为，这种 AI 驱动的精致可能掩盖真实能力，并讨论了实现更公平招聘和晋升的策略。 这很重要，因为 AI 不仅仅是在自动化任务——它还在悄然改写我们用来评判人才的信号。如果每个人的申请材料看起来都像专业写手打造的，那么优势就会转向那些能负担更好 AI 工具或已经懂得如何钻系统空子的人，而真正有能力但不够精致的候选人则会被落下。 文章指出，AI 生成的内容越来越难以与人类工作区分，使得简历筛选和写作样本等传统筛选方法变得不可靠。它建议公司需要重新思考评估方式，专注于可验证的技能和成果，而不是表面呈现。

rss · Crunchbase News · 11月24日 12:00

**背景**: 还记得格式精美的简历和语法正确的求职信就足以让你获得面试机会的日子吗？那些日子已经一去不复返了。借助 ChatGPT 和 AI 驱动的申请机器人（WIRED 曾报道过一个申请了 5000 份工作的机器人），申请材料的基线质量已经飙升。现在 HR 团队淹没在精致的提交材料中，难以找到真正的佼佼者。这就像每个人都穿着同样令人印象深刻的服装参加化装舞会——你怎么分辨谁才真正有趣？

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wired.com/story/this-ai-bot-fills-out-job-applications-for-you-while-you-sleep/">This AI Bot Fills Out Job Applications for You While You Sleep | WIRED</a></li>
<li><a href="https://onlinelibrary.wiley.com/doi/full/10.1111/1748-8583.12609">Addressing Algorithmic Bias in AI‐Driven HRM Systems ...</a></li>
<li><a href="https://dl.acm.org/doi/full/10.1145/3696457">Fairness and Bias in Algorithmic Hiring: A Multidisciplinary ...</a></li>

</ul>
</details>

**标签**: `#AI bias`, `#HR technology`, `#hiring`, `#ethics`, `#future of work`

---