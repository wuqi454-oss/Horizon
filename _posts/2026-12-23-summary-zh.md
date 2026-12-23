---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

> 从 39 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [普通 Rust 优化 CPU 实现跑赢调优 CUDA](#item-tech-news-1) ⭐️ 8.0/10
2. [Shellvetica：不靠 HarfBuzz 与 WebAssembly 的字体 Shell](#item-tech-news-2) ⭐️ 7.0/10
3. [UTM 5.0.8 新增快照、一次性虚拟机与图形后端改进](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenAI 筹备 ChatGPT Business 数据换积分计划，已共享内容授权永久有效](#item-tech-news-4) ⭐️ 7.0/10
5. [从纯 IPv6 主机访问 GitHub 的变通方案](#item-tech-news-5) ⭐️ 6.0/10
6. [微软 GlobalMLBuildingFootprints：14 亿建筑轮廓的检测边界](#item-tech-news-6) ⭐️ 6.0/10
7. [SemiAnalysis 批评国会通过 S.6088 升级对华芯片管制](#item-tech-news-7) ⭐️ 6.0/10
8. [Anthropic 结构化输出不再保证 Claude 5.6 模式匹配](#item-tech-news-8) ⭐️ 6.0/10
9. [中国发布汽车强制性国标：转向灯、挡位等关键功能须保留实体操纵件](#item-tech-news-9) ⭐️ 6.0/10
10. [苹果修复可致流量被截获的证书验证漏洞 CVE-2026-114015](#item-tech-news-10) ⭐️ 6.0/10
11. [GitHub 仓库汇编 Hacker News 未公开功能](#item-tech-news-11) ⭐️ 5.0/10
12. [Ask HN：DeepSeek 编程智能体框架长期使用体验](#item-tech-news-12) ⭐️ 5.0/10
13. [Moonshot 上线 Kimi 3.2 Flash 快速入门页，架构与可用性细节未明](#item-tech-news-13) ⭐️ 5.0/10
14. [用 OpenTelemetry 追踪修复 Datasette 慢 SQL](#item-tech-news-14) ⭐️ 5.0/10
15. [datasette-export-database 0.3a3 修复恶意文件名导致的代码执行漏洞](#item-tech-news-15) ⭐️ 5.0/10
16. [北京互联网法院法官：AI 带货标注“AI 生成”不能免责](#item-tech-news-16) ⭐️ 5.0/10
17. [CNNIC：中国生成式 AI 用户达 7.11 亿，普及率 50.6%](#item-tech-news-17) ⭐️ 5.0/10

**科技博客**
1. [vLLM 首日支持 GLM-5.4 循环 MoE 模型](#item-tech-blog-1) ⭐️ 7.0/10

**财经新闻**
1. [国家发改委就虚拟货币“挖矿”释义公开征求意见，拟将矿机产销与矿池运营纳入](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [普通 Rust 优化 CPU 实现跑赢调优 CUDA](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

一篇技术博客展示了用普通 Rust 编写的优化 CPU 实现，在作者给出的基准中，其性能超过了经过调优的 CUDA 代码；目标读者是关注 SIMD 与跨语言性能移植的工程师。文章用具体代码和基准数据支撑这一比较，但这只是一项范围有限的基准结果，并不能作为 GPU 计算被普遍替代的证据。

hackernews · solaarphunk · 12月23日 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**「背景」** CUDA 采用 SIMT 模型：程序员按标量语义编写每个线程，而硬件实际以固定宽度（NVIDIA 硬件上为 32 线程）的 warp 锁步执行；CPU 的向量单元则是一组宽度固定的并行通道，两者的执行结构本来就高度相似。差别在于 CPU 侧要真正用上这些通道，通常必须显式做向量化：Rust 的可移植 SIMD 目前仍依赖 nightly 工具链和 \`\#\!\[feature\(portable\_simd\)\]\`，而 C++ 的 \`std::simd\` 已经进入 C++26 标准。

**「社区讨论」** 评论者 JonChesterfield 认为，文章的关键贡献是把 GPU warp 看作 CPU 向量单元，这比 CUDA 的“线程即 SIMT 通道”模型更直观；npalli 报告称，把实现移植到 C++26 std::simd 后得到了相同校验和，C++ 耗时 5.0–5.2 秒、Rust 为 5.2–5.8 秒，并指出 Rust 版本需要 nightly 的 \#\!\[feature\(portable\_simd\)\]。jacquesm 质疑对比图：图中号称 CPU 基线的 Hyalite 从 98 变化到 867 十亿次单元更新/秒，变化近 9 倍，而基线本应保持不变。

**标签**: `#Rust`, `#CUDA`, `#SIMD`, `#performance-engineering`, `#GPU-computing`

---

<a id="item-tech-news-2"></a>
### [Shellvetica：不靠 HarfBuzz 与 WebAssembly 的字体 Shell](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica 是一个新奇的 TrueType 字体项目，它把交互式 shell 的行为放进字体整形过程：据项目说明，状态计算和输出重新渲染都在字体渲染阶段完成，不依赖 HarfBuzz 或 WebAssembly。演示具有响应式特征，修改前面的命令后，后续命令的输出会随之更新。它并不是常规 shell 的完整替代品：浏览器演示不支持正常换行，多行写法会失败，需要把命令组织成单行。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景」** TrueType 字体本身并没有脚本能力：它的字形替换规则是确定性的，字体只能根据输入的字符序列，把一组字形映射或替换成另一组字形。2024 年的 llama.ttf 走了另一条路——借助 HarfBuzz 内置的 Wasm shaper 在字体里运行 TinyStories 语言模型做推理（tool-2-2）。Shellvetica 则直接把这些排版规则当作状态机使用，让文本自身成为可更新的状态，而不依赖 HarfBuzz 或 WebAssembly（tool-1-3）。

**「使用限制」** 想试用浏览器演示的人应把命令写成单行：有评论者报告，先用 \`echo hi &gt; example.txt\`、再另起一行执行 \`cat example.txt\` 时会得到找不到文件的错误，而把重定向和读取放进同一行后即可工作。因此它更适合展示字体内计算与响应式数据流，不能直接当作日常交互式 shell 使用。

**「社区讨论」** 评论者对不依赖 HarfBuzz 和 WebAssembly 的实现表示惊讶，ilaksh 还以 llama.ttf 为例指出，在字体中运行 WebAssembly、甚至执行 LLM 是另一条相关路线。xg15 描述了其响应式用法：在 \`ls \\echo foo &gt; bla.txt \\ls \\cat bla.txt\` 中把 \`foo\` 改成 \`foooo\`，或更改重定向的文件名，后续输出会立即更新；他将其称作伪装成 shell 的函数式响应式数据模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://technewsreel.com/software-and-development/shellvetica-the-unix-like-os-that-runs-entirely-inside-a-font-file">Shellvetica: The Unix-like OS That Runs Entirely Inside a ...</a></li>
<li><a href="https://fuglede.github.io/llama.ttf/">llama . ttf</a></li>

</ul>
</details>

**标签**: `#fonts`, `#TrueType`, `#esoteric-hacks`, `#state-machines`, `#systems`

---

<a id="item-tech-news-3"></a>
### [UTM 5.0.8 新增快照、一次性虚拟机与图形后端改进](https://github.com/utmapp/UTM/releases/tag/v5.0.8) ⭐️ 7.0/10

开源、基于 QEMU 的 Apple 平台虚拟化前端 UTM 发布 5.0.8，新增快照和一次性（disposable）虚拟机支持，并改进图形及多平台后端。新版本面向在 Mac、iOS 等 Apple 系统上运行虚拟机的用户；据随附分析摘要，更新覆盖 Apple Virtualization、iOS 及其他目标平台。目前提供的材料未列出各平台的具体限制或独立测试结果。

hackernews · BOOSTERHIDROGEN · 12月23日 04:44 · [社区讨论](https://news.ycombinator.com/item?id=51018472)

**「背景」** UTM 是面向 Apple 平台的开源虚拟化前端，虚拟机可运行在 QEMU 或 Apple Virtualization 后端上；快照功能需要在底层磁盘映像中保留虚拟机在某一时刻的状态，以便之后恢复。根据 UTM v5.0.8 的发布讨论，新增的 Snapshots 标签页在 macOS 和 iOS 26 上支持 QEMU 虚拟机，在 macOS 27 上支持 Apple Virtualization 虚拟机。

**「使用快照前需要注意的限制」** UTM 文档显示，快照功能要求使用 QEMU 后端，因此在 Apple Virtualization 后端上运行的虚拟机无法使用该功能；另外，每个快照都会保留虚拟机驱动器本身的内容，QEMU 文档指出单个快照占用的空间因扇区共享而难以准确估算。有用户反馈，创建快照后虚拟机磁盘占用持续增长，从界面删除历史快照后也未回收空间。用户若要启用该功能，建议先在小规模虚拟机中试用并预留磁盘空间，再用于关键环境。

**「社区讨论」** 有用户报告在 Mac 上用 UTM 虚拟化 macOS，并称快照“似乎可用”，但启用后虚拟机磁盘占用疑似持续增长，还会生成中间 .asif 磁盘映像；这是个人经验，所给材料中没有复现细节。另有用户表示自己只需要少量功能，因此另写了仅支持 macOS 和 arm64 Linux 虚拟机的简化替代方案 vetro。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/utmapp/UTM/discussions/7974">v5.0.8 · utmapp UTM · Discussion #7974 · GitHub</a></li>
<li><a href="https://newreleases.io/project/github/utmapp/UTM/release/v5.0.8">utmapp/UTM v5.0.8 on GitHub - NewReleases.io</a></li>
<li><a href="https://docs.getutm.app/advanced/snapshots/">Snapshots | UTM Documentation</a></li>
<li><a href="https://www.qemu.org/docs/master/system/images">Disk Images — QEMU documentation</a></li>
<li><a href="https://news.ycombinator.com/item?id=51018472">UTM 5 brings snapshots and disposable VMs to Apple ...</a></li>

</ul>
</details>

**标签**: `#virtualization`, `#apple-platforms`, `#open-source`, `#qemu`, `#developer-tools`

---

<a id="item-tech-news-4"></a>
### [OpenAI 筹备 ChatGPT Business 数据换积分计划，已共享内容授权永久有效](https://www.testingcatalog.com/openai-prepares-chatgpt-business-credits-for-data-sharing/) ⭐️ 7.0/10

据 TestingCatalog 报道，OpenAI 正在筹备一项 ChatGPT Business 计划：企业可按付费席位数、每席费率和参与周数获得积分，以此换取工作区内容，并将这些内容用于模型训练等开发用途。这些积分仅限在 ChatGPT 内使用，不可转让，也不能兑换现金；只有工作区所有者能开启或退出该计划，开启后成员会收到通知。该计划规定，积分奖励期结束后共享仍会继续，直到所有者主动退出；退出后虽停止收集新内容，但 OpenAI 对已共享内容的开发使用授权永久有效。计划还明确，敏感、机密及专有信息须先脱敏，受保护健康信息和儿童个人数据不得共享。上述内容来自第三方报道，并非 OpenAI 官方文档，具体条款在正式推出前可能调整。

telegram · zaihuapd · 12月23日 04:09

**「背景：ChatGPT Business 工作区与席位」** ChatGPT Business 是面向团队的自助式工作区方案，提供共享工作区、集中计费、管理员控制，以及均包含 ChatGPT 和 Codex 访问权限的 Standard 与 Premium 席位。这一结构说明了上述数据共享计划为何把开启与退出的权限交给工作区所有者，并以付费席位数作为积分计算的依据。

**「对企业的直接影响」** 按该报道的说法，企业若为换取积分而开启共享，退出机制并不能收回已共享内容：退出仅停止采集新内容，OpenAI 对已共享内容的开发使用授权仍然永久有效。因此，合规与信息安全团队需要在工作区所有者开启之前，先按报道提到的限制清理内容，即敏感、机密及专有信息须先行脱敏，受保护健康信息和儿童个人数据不得共享；此外只有工作区所有者可以开启或退出，普通成员仅会收到通知，这意味着数据授权决策实际由单一管理员角色承担，而非各成员自行决定。由于积分只能用于 ChatGPT 且不可转让或兑现，采购方还需把获得的积分价值与所提供的永久内容授权放在一起权衡。上述条款来自第三方报道而非 OpenAI 官方文档，落地细节仍可能调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/8542115-chatgpt-business-general-faq">ChatGPT Business : General FAQ | OpenAI Help Center</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#ChatGPT Business`, `#AI training data`, `#data privacy and governance`, `#enterprise AI`

---

<a id="item-tech-news-5"></a>
### [从纯 IPv6 主机访问 GitHub 的变通方案](https://bitblueten.de/posts/2026-01-24-github-ipv6/) ⭐️ 6.0/10

一篇博文记录了作者在自己的纯 IPv6 VPS 上无法访问 GitHub 后，如何寻找并尝试各类变通办法。文章梳理了 GitHub 缺少 IPv6 端点这一现状，并介绍了代理转发、地址转换等几类可选方案。作者是在分享个人实测的绕行方案，并非 GitHub 发布了任何新功能或路线图变更，文中也未给出普遍适用的性能或兼容性结论。

hackernews · mohaera · 12月23日 07:02 · [社区讨论](https://news.ycombinator.com/item?id=51019417)

**「背景」** 仅支持 IPv6 的主机无法直接访问只提供 IPv4 端点的服务，通常需要借助 NAT64/DNS64、HTTP 代理或跳板机等方式转发。GitHub 长期缺少 IPv6 接入；在 GitHub-hosted runners 的 IPv6 支持请求（actions/runner-images issue \#668）中，GitHub 方面曾以基础设施限制为由表示无法支持。

**「影响：依赖 GitHub 分发的工具链一并受限」** 由于 GitHub 没有提供 IPv6 端点，无法直接访问 GitHub 的 IPv6 主机不仅无法直接连接 GitHub 本身，也会连带失效那些把 GitHub 当分发渠道的安装流程。社区讨论中举的例子是 Astral 的 uv：其文档把独立安装器列为获取 uv 的方式，而发布物托管在 GitHub 上，所以当代码托管和发布只走 IPv4 时，安装 uv 以及下载 Python 版本这类步骤也会暴露在同样的问题下。这类环境的运维者要么通过 IPv4 代理、NAT64 等转换机制绕行，要么像评论中建议的那样，用一台同时具备 IPv4 和 IPv6 的服务器在某台 IPv6 主机上做 ProxyJump，才能正常使用 Git over SSH。

**「社区讨论」** Hacker News 评论把问题延伸到了依赖 GitHub 的生态：一位评论者指出，像 Astral 的 uv 这样从 GitHub 获取官方安装脚本和 Python 版本的工具有同样的问题。另一位评论者认为，如果手上有一台同时具备 IPv4 和 IPv6 的服务器，在 SSH 配置里加一行 ProxyJump 就足以处理 Git over SSH，IPv6-only 主机本身无需其他改动；也有人反问 GitHub 为何至今未补齐，并建议推动其至少把这件事列入路线图。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/actions/runner-images/issues/668">IPv 6 on GitHub -hosted runners · Issue #668 · actions/runner-images</a></li>
<li><a href="https://github.com/astral-sh/uv">GitHub - astral-sh/uv: An extremely fast Python package and ...</a></li>
<li><a href="https://docs.astral.sh/uv/getting-started/installation/">Installation | uv - Astral</a></li>
<li><a href="https://github.com/astral-sh/uv/releases">Releases · astral-sh/uv · GitHub</a></li>

</ul>
</details>

**标签**: `#IPv6`, `#GitHub`, `#networking`, `#NAT64`, `#infrastructure`

---

<a id="item-tech-news-6"></a>
### [微软 GlobalMLBuildingFootprints：14 亿建筑轮廓的检测边界](https://tech.marksblogg.com/ms-buildings-2026-11.html) ⭐️ 6.0/10

这篇技术分析针对微软开放的 GlobalMLBuildingFootprints 数据集，审视了其 14 亿个建筑轮廓在自动检测中的质量边界，而非宣布新的数据发布。博客指出并展示了同一栋建筑被识别为两栋、相邻两栋建筑被合并为一栋等具体错误。作者借此讨论，将简单检测算法扩展到十亿级规模时为何会遭遇瓶颈。

hackernews · marklit · 12月23日 07:44 · [社区讨论](https://news.ycombinator.com/item?id=51019777)

**「背景」** 微软的 GlobalMLBuildingFootprints 项目通过 Bing Maps 影像自动检测全球建筑足迹，覆盖 2014 至 2024 年间 Maxar、Airbus 和 IGN France 等影像源，共约 14 亿个建筑足迹，并以 CDLA Permissive 2.0 许可免费提供下载和使用。该项目定位是提供准确、全面且可免费获取的建筑足迹数据，服务于制图、人道援助、城市规划、人口估算和 AI 研究等用途。

**「影响」** 把这份 14 亿条足迹数据直接用于自动化制图或建筑统计的团队，不能把多边形数量等同于建筑数量：单个建筑被拆成多块、相邻建筑被合并成一个多边形等误检需要额外的后处理或人工复核流程。相比之下，Google 的 Open Buildings 为每个足迹附带置信度值并给出建议阈值，可作为设计质量筛选规则的参照，而针对微软数据集的错误类型仍需自行定义检测与修复策略。

**「社区讨论」** 有评论者质疑，示例图看起来很干净，为何连 OpenCV 加 Python 这类较老的方法也会错得如此明显。也有评论者认为，大规模场景仍依赖相对原始的算法，LLM 或许能改善结果，但重复处理 14 亿次在成本和速度上都不现实；另有评论者指出，处理边缘案例往往最终要靠大量人工判断或接受妥协。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepwiki.com/microsoft/GlobalMLBuildingFootprints">microsoft / GlobalMLBuildingFootprints | DeepWiki</a></li>
<li><a href="https://github.com/microsoft/GlobalMLBuildingFootprints">microsoft / GlobalMLBuildingFootprints : Worldwide building ...</a></li>
<li><a href="https://www.researchgate.net/publication/373681633_Building-Level_Comparison_of_Microsoft_and_Google_Open_Building_Footprints_Datasets">(PDF) Building -Level Comparison of Microsoft and Google Open ...</a></li>

</ul>
</details>

**标签**: `#geospatial`, `#datasets`, `#open-data`, `#computer-vision`, `#large-scale-systems`

---

<a id="item-tech-news-7"></a>
### [SemiAnalysis 批评国会通过 S.6088 升级对华芯片管制](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 6.0/10

美国参议院于 12 月 20 日以一致同意方式通过、众议院于 12 月 21 日以 331 比 0 通过 S.6088，并送交特朗普总统；该法案将远程访问管制写入法律，要求 BIS 在 60 天内发布最终规则，并纳入 MATCH、BLADE、AI OVERWATCH、Chip Security Act 及四倍 ECRA 处罚等条款。此前 BIS 已于 11 月 19 日发布远程访问临时最终规则，设定 2 月 17 日合规截止日，并对马来西亚、新加坡、泰国、印度尼西亚和巴西的芯片出货新增许可要求，随后在 11 月 23 日和 12 月 18 日两轮中合计将 54 家实体列入实体清单。SemiAnalysis 在 12 月 23 日的评论中认为，这些由国会推动的升级可能过度，且 BIS 缺乏执行新权力所需的预算和技术人员，并警告切断资源的出口管制可能增加冲突风险。作者承认美国在芯片、晶圆厂、模型和数据这四项 AI 要素上仍领先，但认为当前做法正在扩大对抗；该文属于观点性政策评论，而非新技术进展。

rss · Semianalysis · 12月23日 14:03

**「背景」** 此前的对华芯片管制主要依赖总统行政权，例如 2018 年的 301 条款关税，以及 2025 年 4 月的“解放日”关税；据 SemiAnalysis 所述，后者已在 2026 年 2 月被最高法院以 6 比 3 推翻。被 S. 6088 纳入法律的远程访问管制，其直接起点是 2026 年 11 月 19 日 BIS 发布的临时最终规则；该规则首次要求获取先进半导体的远程访问受到许可限制，合规截止日为 2 月 17 日。

**「对芯片与算力企业的影响」** 对依赖海外算力与先进芯片的云服务商和芯片厂商而言，最直接的变化是远程访问管控从行政规则上升为法律：据 SemiAnalysis 梳理，S. 6088 中的 Super RASA 把远程访问控制写入法条，并要求 BIS 在 60 天内发布最终规则；同时，11 月 19 日的临时最终规则所设 2 月 17 日合规期限，仍适用于远程访问，以及对马来西亚、新加坡、泰国、印度尼西亚和巴西的出货许可要求。由于该法案直到 12 月 21 日才送交总统，而特朗普已暗示对是否签署有所迟疑，相关企业需要同时启动合规准备，并留意生效时间的不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/china-will-surely-retaliate-congress-one-vote-away-handing-trump-chip-bill-could-blow-truce">&quot;China Will Surely Retaliate&quot;: House Votes 331 - 0 To Send... | ZeroHedg...</a></li>
<li><a href="https://finance.yahoo.com/markets/article/trump-signals-hesitation-over-signing-chip-export-control-bill-230811228.html">Trump signals hesitation over signing chip export control bill</a></li>

</ul>
</details>

**标签**: `#export controls`, `#semiconductors`, `#US-China policy`, `#AI hardware regulation`, `#BIS`

---

<a id="item-tech-news-8"></a>
### [Anthropic 结构化输出不再保证 Claude 5.6 模式匹配](https://www.notebookcheck.net/Anthropic-announced-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html) ⭐️ 6.0/10

据报道，Anthropic 更新了结构化输出文档，不再保证版本号高于 Claude 5.5 的模型（包括 Claude 5.6）按指定 JSON schema 输出，而 Claude 5.5 等较低版本不受影响。报道称，模式匹配失败时，直连 API 仍返回 HTTP 200，并通过 schema\_enforcement\_failed 标记失败，官方 SDK 不会自动重试。部分未返回给用户的输出 token 也会计费；Anthropic 建议将 max\_tokens 设为预期输出量（含思考 token）的约两倍，以降低截断风险。该信息来自二手转述，未附原始文档链接，具体适用范围尚待核实。

telegram · zaihuapd · 12月23日 06:15

**「背景」** Anthropic 的结构化输出包含两项功能：JSON outputs（通过 output\_config.format 指定响应格式）和 strict tool use，目的是让 Claude 的返回内容符合调用方给定的 schema，调用方可以直接解析，不必再自行处理解析、重试或后处理。按第三方技术文档对本次变更的描述，在 Claude Opus 5.6 与 Sonnet 5.6 上，按 schema 输出的请求可能以 HTTP 200 返回、stop reason 为 schema\_enforcement\_failed 的结果，这与该功能此前被视为可靠的 schema 保障形成对比。

**「对开发者的影响」** 依赖 schema 校验的团队需要把 schema\_enforcement\_failed 视为可重试的失败，在客户端完成校验，并为失败响应及未返回的 token 预留重试预算，不能假设 HTTP 200 或官方 SDK 会保证输出合规。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://platform.claude.com/docs/en/build-with-claude/structured-outputs">Structured outputs - Claude Platform Docs</a></li>
<li><a href="https://www.codewithkarani.com/blog/claude-5-6-structured-outputs-schema-enforcement-failed">Claude 5.6 structured outputs no longer guarantee JSON schema ...</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/claude-messages-structured-outputs.html">Structured outputs for Anthropic Claude models</a></li>

</ul>
</details>

**标签**: `#llm-apis`, `#structured-outputs`, `#anthropic`, `#api-billing`, `#developer-experience`

---

<a id="item-tech-news-9"></a>
### [中国发布汽车强制性国标：转向灯、挡位等关键功能须保留实体操纵件](https://mp.weixin.qq.com/s/cPX_HswsICoI9qaVDc4TRQ) ⭐️ 6.0/10

市场监管总局批准发布一项汽车强制性国家标准，要求转向灯、危险警告信号灯、喇叭、挡位、刮水器、除霜除雾、后雾灯、车载事故紧急呼叫系统（AECS）以及电动汽车驱动系统电源切断等关键功能必须保留实体操纵件。该标准于 2027 年 7 月 1 日起实施，适用于 M、N 类汽车，针对的是车载大屏卡顿、黑屏等失效风险。标准同时要求故障和警报信息始终显示在屏幕首层，并新增动力电池荷电状态、自动紧急制动关闭及故障等统一标志。目前公开转述未给出标准编号，也未说明具体条款细则或合规成本。

telegram · zaihuapd · 12月23日 10:35

**「标准背景」** 该标准全称为《汽车操纵件、指示器及信号装置的标志》（GB 4094—2026），由工业和信息化部归口、市场监管总局（国家标准委）批准发布，适用于 M、N 类汽车，自 2027 年 7 月 1 日起正式实施。它的规范对象是车辆操纵件、指示器和信号装置标志的样式、位置及颜色，此次发布的内容把转向灯、挡位、喇叭等关键功能须保留实体操纵件、故障与警报信息须位于显示首层等要求写入同一文本。

**「对车企的影响」** M、N 类车型的内饰与 HMI 设计需在 2027 年 7 月 1 日前完成调整：转向灯、挡位、喇叭、AECS 等关键功能必须保留独立实体操纵件，同时故障与警报信息要固定显示在屏幕首层，这意味着以单一中控大屏承载全部操作的设计无法继续沿用。此前针对同一要求的报道称，该强制要求预计仅适用于 2027 年 7 月 1 日起新生产的车辆，且工信部早期草案列入的受管控功能清单（如车窗升降、辅助驾驶激活）与本次批准的标准并不完全一致，企业需以正式标准文本确定最终范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.thepaper.cn/newsDetail_forward_34771218">又一汽车强制性国标发布：转向灯、挡位等必须保留实体操纵件_10%公司_...</a></li>
<li><a href="https://news.cctv.com/2026/12/23/ARTIT9fKmV4EHXF1VmIlOcOI261223.shtml">促进新技术规范应用 汽车强制性国家标准发布_新闻频道_央视网 (cctv.c...</a></li>
<li><a href="https://carnewschina.com/2026/02/16/china-to-require-physical-controls-for-vehicle-functions-reducing-reliance-on-central-control-screen/">China to require physical controls for vehicle functions ...</a></li>
<li><a href="https://paultan.org/2026/07/10/china-cracks-down-on-touchscreen-reliance-physical-controls-mandatory/">China cracks down on touchscreen reliance – physical controls ...</a></li>

</ul>
</details>

**标签**: `#automotive`, `#regulation`, `#hmi`, `#functional-safety`, `#hardware`

---

<a id="item-tech-news-10"></a>
### [苹果修复可致流量被截获的证书验证漏洞 CVE-2026-114015](https://support.apple.com/en-mide/150287) ⭐️ 6.0/10

苹果于 12 月 21 日发布 iOS 与 macOS 系列更新，修复证书验证漏洞 CVE-2026-114015。苹果表示，处于特权网络位置的攻击者可能借此截获网络流量，新版本通过改进证书验证机制完成修复，受影响的是 27.3.1 之前的 iOS 与 macOS 版本。次日，有 GitHub 用户向开源代理工具 mitmproxy 提交 \#8731 号拉取请求，拟加入对该漏洞的支持；材料未说明该请求是否已合并，也未给出漏洞评分或已确认的在野利用证据。

telegram · zaihuapd · 12月23日 15:58

**「背景」** 证书验证缺陷通常意味着客户端在建立 TLS 连接时未严格校验对端证书链，攻击者便可出示由自建 CA 签发的伪造证书；据提交 mitmproxy 适配代码的研究者描述，CVE-2026-114015 属于“畸形叶证书”（malformed-leaf）验证逻辑缺陷，OpenCVE 给出的 CVSS 3.1 评分为 8.1（高危），苹果安全公告称该问题已通过改进证书验证机制修复。开源代理工具 mitmproxy 的原理正是自行创建 CA，并为每个访问的站点即时签发证书，因此这类验证缺陷存在时，处于特权网络位置的攻击者可以用相同手法解密并转发流量。

**「影响与应对」** 仍运行 27.3.1 之前 iOS 或 macOS 版本的用户应尽快升级到最新安全版本，尤其是在会连接不可信或共享网络的场景下。mitmproxy 的拉取请求表明，针对该漏洞的中间人攻击支持正在进入开源工具环节，这会降低相关测试与利用的门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.apple.com/en-us/150281">About the security content of iOS 27.3.1 and iPadOS 27.3.1 ...</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-114015">CVE-2026-114015 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://x.com/__jeff_________/status/2135407485280239823">Jeff on X: &quot;Added mitmproxy support for CVE-2026-114015 (as ...</a></li>
<li><a href="https://docs.mitmproxy.org/stable/concepts/certificates/">About Certificates - mitmproxy</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#apple`, `#mitm-attack`, `#mitmproxy`, `#patch-management`

---

<a id="item-tech-news-11"></a>
### [GitHub 仓库汇编 Hacker News 未公开功能](https://github.com/minimaxir/hacker-news-undocumented) ⭐️ 5.0/10

一个名为 hacker-news-undocumented 的 GitHub 仓库汇编了 Hacker News 平台上未公开的功能，并在 Hacker News 社区引发讨论。材料未提供仓库正文，因此其具体收录范围和更新状态无法核实。评论者提到的例子包括 second chance pool 和 /active 等较少为人知的页面。

hackernews · matheusmoreira · 12月23日 13:18 · [社区讨论](https://news.ycombinator.com/item?id=51022690)

**「背景」** Hacker News 并未提供完整的官方功能说明，minimaxir/hacker-news-undocumented 因而整理站内未文档化的行为，包括版主管理、flag/vouch、second-chance pool、编辑和删除时限、shadowban 等。仓库 issue 中有人记录，进入 second-chance pool 的帖子会连同已有评论一起被重写时间戳；另有人在相关讨论中称，自己投稿次日收到入池通知，之后帖子被选入首页。

**「社区讨论」** 评论区中，whoisflavia 称 second chance pool 是自己最喜欢的功能，Brajeshwar 则表示多年活跃参与后直到前一天才发现 /active。bitrotlab 称这一 second chance pool 机制解释了其投稿在发布数日后访客突然增加的现象，lthi747 则称最怀念的是把站点添加为主屏幕书签后即可全屏运行的基础 PWA 体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/minimaxir/hacker-news-undocumented">GitHub - minimaxir/hacker-news-undocumented: Some of the ...</a></li>
<li><a href="https://github.com/minimaxir/hacker-news-undocumented/issues/79">More second-chance pool details · Issue #79 · minimaxir ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=38773957">A list of Hacker News&#x27;s undocumented features and behaviors ...</a></li>

</ul>
</details>

**标签**: `#Hacker News`, `#platform features`, `#documentation`, `#community discussion`, `#web applications`

---

<a id="item-tech-news-12"></a>
### [Ask HN：DeepSeek 编程智能体框架长期使用体验](https://news.ycombinator.com/item?id=51021542) ⭐️ 5.0/10

Hacker News 上一位用户发起 Ask HN，询问是否有人长期使用 DeepSeek harness 编程智能体框架并分享实际体验，帖子获得 155 分和 106 条评论。回复者主要报告个人工作流：有人自称自 0.1 版本起每日使用，认为 read、write、edit、glob 工具能更准确地定位搜索和编辑位置，并把它放进 Incus 容器中放开权限运行；也有人使用 DSH Web 搭配本地模型与 DeepSeek，看重其可远程访问和可改造性。上述内容均为使用者主观经验，帖子未提供基准测试、官方支持信息或可复现的安全结论。

hackernews · SweetSoftPillow · 12月23日 11:29

**「背景：DeepSeek Harness 是什么」** DeepSeek Harness（简称 dsh）是 DeepSeek 官方开源的 agent harness，采用 MIT 许可，目前处于开发者预览（developer preview）阶段。安装 Node.js 后运行 npx @deepseek-ai/dsh web，即可在浏览器中打开其 Web UI；用户需在设置中填入 DeepSeek API key，并手动添加一个工作区后才能开始使用。

**「社区讨论」** 讨论的焦点是工具效率、隔离方式与框架选择：v3ss0n 将 Incus 容器隔离作为放开智能体权限的配套做法，seanmcdirmid 更看重 DSH Web 能接入本地模型且便于改造。rubidium 则询问除 Anthropic、OpenAI 之外的选项并希望避免绑定单一模型供应商；abalashov 称 Reasonix 因前缀缓存对齐机制被并入 DeepSeek harness 而退役，但这是评论者的说法，帖中未给出独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepseek-harness.github.io/deepseek-harness/en/guide/quickstart">Use the Web UI | DeepSeek Harness</a></li>
<li><a href="https://deepseekagent.io/">DeepSeek Harness | Agent &amp; Plugins</a></li>
<li><a href="https://www.morphllm.com/deepseek-harness">DeepSeek Harness ( dsh ): Install, Plugins, Cost, vs Claude Code (2026)</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#developer tools`, `#DeepSeek`, `#agent harnesses`, `#Hacker News discussion`

---

<a id="item-tech-news-13"></a>
### [Moonshot 上线 Kimi 3.2 Flash 快速入门页，架构与可用性细节未明](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart) ⭐️ 5.0/10

Moonshot AI 在 platform.kimi.ai 上线了 Kimi 3.2 Flash 的快速入门页面，该条目在 Hacker News 上获得 408 分和 132 条评论。目前所见的公开信息未给出该模型的参数量、架构（例如是否为 MoE、活跃参数规模）、基准成绩或定价，也没有说明其面向哪些用户广泛开放。评论中有人（throwaway29313）直接追问其规模和架构，但未得到明确答复。

hackernews · ma2kx · 12月23日 06:27 · [社区讨论](https://news.ycombinator.com/item?id=51019176)

**「背景：首个 Flash 档位模型」** 据第三方报道，Kimi K3.2 Flash 是 Moonshot AI 的首个“Flash”档位模型，于 2026 年 12 月 21—22 日推出，定位为更小、更便宜、更快的版本，具备 100 万 token 上下文窗口和原生图像、视频输入能力。报道称它已在 Kimi Work、Kimi Code、Kimi.com 和 Kimi 应用上线，而 API 访问与开放权重被标注为“未来几周”提供，价格据报道为每百万 token 0.30 美元与 1.20 美元。这种“先在自家产品上线、后开放 API 与权重”的节奏，正是社区讨论中质疑其发布时间早于广泛可用的背景。

**「社区讨论」** 评论者 am17an 认为，模型在未广泛可用之前不应宣布，这是“基本要求”；thatsabadlook 则为“flash”定位辩护，认为这类模型的目标是提供消费者愿意付费的快速推理，而不是冲击前沿能力。minraws 则推测中国实验室正受到算力不足的拖累，并预计在获得更新的芯片和更好的 HBM 之后，2027 年第二、三波中国模型可能重新追平 SOTA，同时担心它们会转为闭源或带许可限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://xerj.org/science/kimi-k3-2-flash">Kimi K3.2 Flash benchmarks and pricing 2026 - xerj.org</a></li>
<li><a href="https://www.helloaihub.tech/news/moonshot-ai-kimi-k3-2-flash-official-rollout-december-2026">Moonshot AI Officially Rolls Out Kimi K3.2 | HelloAIHub News</a></li>
<li><a href="https://explainx.ai/blog/kimi-k3-2-flash-first-flash-model-1m-context-price-benchmarks-claimed-vs-verified-december-2026">Kimi K3.2 Flash: $0.30/$1.20 Price and Benchmarks - explainx.ai</a></li>

</ul>
</details>

**标签**: `#LLM releases`, `#Moonshot AI`, `#inference cost`, `#China AI labs`, `#model architecture`

---

<a id="item-tech-news-14"></a>
### [用 OpenTelemetry 追踪修复 Datasette 慢 SQL](https://simonwillison.net/2026/Dec/22/opentelemetry-traces/) ⭐️ 5.0/10

Simon Willison 在博客中链接了 Datasette Advent 第 22 天的视频演示：Alex Garcia 使用 Datasette 今年早些时候加入的 OpenTelemetry 支持，在一个拥有 700 万条航班记录的仪表盘中定位一条慢 SQL 查询，并通过添加索引完成修复。演示还展示了 Alex Garcia 开发的三个插件：用于本地调试追踪记录的 datasette-otel-viewer、将追踪记录发送到 OTLP 端点的 datasette-otel-otlp-exporter，以及把追踪记录导出为 JSON 或 Parquet（可保存在本地或 S3）的 datasette-otel-file-exporter。该帖子本身是简短的链接介绍，具体操作过程在视频中。

rss · Simon Willison · 12月22日 23:58

**「背景」** Datasette 的 OpenTelemetry 支持由 Alex Garcia 在今年早先加入，为数据库查询和 HTTP 请求等操作生成 trace 与指标数据。相关插件建立在这套内建埋点之上：例如 datasette-otel-viewer 会在管理员菜单中新增 OpenTelemetry 入口，用来查看哪些查询和请求确实变慢；另外两个插件负责把这些 trace 发送到 OTLP 端点，或导出为 JSON、Parquet 文件（本地或 S3）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://datasette.io/videos/day-22-opentelemetry-traces">Using OpenTelemetry Traces in Datasette to fix slow SQL</a></li>
<li><a href="https://simonwillison.net/2026/Dec/22/opentelemetry-traces/">Using OpenTelemetry Traces in Datasette to fix slow SQL ...</a></li>

</ul>
</details>

**标签**: `#OpenTelemetry`, `#Datasette`, `#SQLite`, `#observability`, `#SQL performance`

---

<a id="item-tech-news-15"></a>
### [datasette-export-database 0.3a3 修复恶意文件名导致的代码执行漏洞](https://simonwillison.net/2026/Dec/22/datasette-export-database/) ⭐️ 5.0/10

Datasette 插件 datasette-export-database 发布 0.3a3 版本，修复了导出文件名恶意的数据库时可能触发代码执行的问题（issue \#8）。该问题由 Claude Opus 5.6 在 Simon Willison 将该插件集成到另一个项目时发现。插件目前仍处于 alpha 阶段，此次更新属于针对该漏洞的增量修复。

rss · Simon Willison · 12月22日 23:57

**「背景」** datasette-export-database 是 Datasette 的一个插件，用于导出可变的 SQLite 数据库，当前版本号 0.3a3 表明它仍处于 alpha 阶段。该插件的更新日志指出，在导出数据库时使用恶意文件名可能会导致代码执行，这个问题是在作者 Simon Willison 将插件集成到另一个项目时由 Claude Opus 5.6 发现的。

**「影响」** 使用该插件的部署应升级至 0.3a3，尤其是需要导出文件名不受信任的数据库的环境，因为该漏洞在导出过程中由恶意文件名触发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freellmarena.com/blog/news-2026-12-23-datasette-export-database-0-3a3-released-fixes-malicious-filename-bug">datasette-export-database 0.3a3 released, fixes malicious ...</a></li>

</ul>
</details>

**标签**: `#security`, `#datasette`, `#vulnerability-fix`, `#release`, `#ai-assisted-development`

---

<a id="item-tech-news-16"></a>
### [北京互联网法院法官：AI 带货标注“AI 生成”不能免责](https://finance.sina.com.cn/china/2026-12-23/doc-inkfcifa7694218.shtml) ⭐️ 5.0/10

北京互联网法院法官毛春联在接受光明网专访时表示，AI 带货内容即便标注“AI 生成”也不能据此免责：该标识既不能替代肖像、声音授权，也不能免除商品质量与售后责任。他按责任类型作了区分：商品质量问题由销售者及符合法定条件的生产者承担，虚假广告则先由广告主负责。该院审理的一起 AI 伪造名人声音带货案中，商家因未尽审查义务，与带货达人被判承担连带责任，公开道歉并赔偿 12 万元。上述表态属于法官在采访中的释法说明，而非新出台的法规或司法解释。

telegram · zaihuapd · 12月23日 09:50

**「背景：此前已判决的 AI 伪造名人声音带货案」** 毛春联法官在专访中提到的案件，正是北京互联网法院 2025 年 8 月审结的一起 AI“深度伪造”名人声音带货人格权侵权案。据当时报道，法院认定，AI 合成声音只要具备可识别性，就属于权利人声音权益的保护范围；未经许可的使用构成侵权，委托平台“达人”共同推广的商家也要承担相应责任。此次专访是在该案判决的基础上，针对 AI 带货场景给出合规解读，并不是新出台的法律或司法解释。

**「合规影响」** 对使用数字人、AI 配音或合成名人形象做带货的商家和达人来说，按《人工智能生成合成内容标识办法》标注“AI 生成”是独立义务，并不能替代肖像、声音授权，也不能免除商品质量、售后及虚假广告责任。该案中未尽审查义务的商家已与带货达人承担连带责任并被判道歉、赔偿 12 万元，因此此前上线营销素材前需留存授权链条并核验货源与宣传口径。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sohu.com/a/926441338_120133310">AI“深度伪造”名人声音带货，侵权！法院判决委托推广商家担责</a></li>
<li><a href="https://www.ithome.com/0/876/828.htm">AI“深度伪造”名人声音带货被判侵权，商家赔礼道歉并赔偿 12 万元 - IT...</a></li>
<li><a href="https://peking.bjd.com.cn/content/s68a5aa83e4b0221b9bebbe29.html">e案e审丨AI“深度伪造”名人声音带货，侵权！法院判决委托推广商家担责</a></li>
<li><a href="https://www.gov.cn/lianbo/bumen/202503/content_7014283.htm">四部门联合发布《人工智能生成合成内容标识办法》_部门动态_中国政府...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China`, `#deepfakes`, `#AI liability`, `#e-commerce`

---

<a id="item-tech-news-17"></a>
### [CNNIC：中国生成式 AI 用户达 7.11 亿，普及率 50.6%](https://mp.weixin.qq.com/s/FmmYfuN9CcQZwCWQBE39Gg) ⭐️ 5.0/10

中国互联网络信息中心（CNNIC）12 月 23 日发布的报告称，截至 2026 年 9 月，我国生成式人工智能用户规模为 7.11 亿人，较 2025 年 12 月增加 1.09 亿人，普及率达 50.6%；同期网民规模为 11.34 亿人，互联网普及率为 80.7%。报告列出的最常见用途是搜索信息，其次是辅助学习，另有接近 2 亿网民使用人工智能辅助消费决策。该消息经 Telegram 与微信公众号转述，未给出报告全文链接、统计口径（如统计的是独立用户还是使用频次）、按模型或应用的分布，也未说明数据采集方式，因此上述数字只能按其作为官方统计发布来看待，无法核对样本与方法细节。

telegram · zaihuapd · 12月23日 14:34

**「同一统计序列的早期数据」** CNNIC 一直按半年期发布互联网发展状况统计报告；此前第 57 次《中国互联网络发展状况统计报告》给出的网民规模为 11.25 亿人、互联网普及率突破 80%，可作本次 11.34 亿人与 80.7% 的对照基线。围绕生成式 AI，此前有报道引用 CNNIC《生成式人工智能应用发展报告（2026）》称，截至 2026 年上半年，国内生成式 AI 用户已突破 7 亿、普及率超过 50%，本次则以 2026 年 9 月为时点给出 7.11 亿人与 50.6% 的更新数值。

**「剩余增量将来自现有网民」** 按报告自身数字推算，7.11 亿生成式 AI 用户约占 11.34 亿网民的 62.7%，即新增用户的主要来源已从新触网人群转为尚未使用生成式 AI 的存量网民，规模约 4.2 亿人。对厂商而言，这意味着后续增长更依赖转化既有网民而非等待互联网普及红利；但报告未拆分各模型与应用的份额，读者无法据此判断这 1.09 亿增量具体流向了哪些产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hao.cnyes.com/post/231542">CNNIC 最新报 告 ： 生 成 式 AI使 用 者规模已超6亿 | 科技 | 巨亨号 | Anue巨亨</a></li>
<li><a href="https://www.apollo.bj.cn/articles/from-traffic-to-answer.html">从买流量到进答案：为什么最会投广 告 的企业，反而最不会被 AI...</a></li>

</ul>
</details>

**标签**: `#generative-ai`, `#ai-adoption`, `#china`, `#industry-statistics`, `#tech-policy`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持 GLM-5.4 循环 MoE 模型](https://vllm.ai/blog/2026-12-23-glm54-day0) ⭐️ 7.0/10

rss · vLLM Blog · 12月23日 00:00

**「背景」** Z.ai 的 GLM-5.4 是 754B 总参数、约 32B 激活、支持 1M 上下文的 MoE 模型，但其解码器中段 28 层会执行两遍：只存 78 层权重，每个 token 实际经过 106 层。若不专门处理，第二遍会被当成新层，导致权重重复加载和完整 KV 开销，这正是 vLLM 需要解决的适配问题。

**「方案」** vLLM 在构建时将 78 层展开为 106 个执行槽，第二遍的槽共享第一遍权重，使量化与负载均衡只做一次，每个槽仅持有注意力与 KV，并在区域入口应用门控更新。第二遍跳过索引器，分别读取第一遍 top-2048 位置的前缀 KV 和自身最近 128 token 的窗口 KV，在 512 维潜空间、W\_UV 上投影前合并为单一 softmax，既等价于双 bank 联合注意力，又只做一次上投影并释放窗口外旧页。低并发时，Blackwell TP 专用解码把 all-reduce、残差、RMSNorm 与量化融进 CuTe DSL 内核；在 TP8、DFlash2、32K 提示与 NVFP4 KV 条件下，作者测得单会话步时从 12.80 ms 降至 8.90 ms，16 并发时步时仍缩短约 14%，每步超过 128 token 则回退常规路径。长上下文用 PCP4×DCP4 按 64 token 分片，并支持预填充/解码分离与 DFlash2；作者报告在 GB300 的 AgentX 负载上，单会话 P90 为 465 token/s，512 会话时每 GPU 达 65.6K token/s，并在 41 步 RL 中使 1860 万生成 token 的 vLLM 与 Megatron-LM log-prob 逐位一致。模型逻辑不变，ROCm 与升腾主要替换稀疏注意力、KV 格式和 MoE 内核。

**「启示」** 作者的核心论点是，把循环层的共享权重、按周期 KV 与稀疏注意力边界显式建模后，GLM-5.4 这类循环模型可以沿用现有推理栈，并通过专用内核与分布式策略获得可用吞吐；但这些性能和零误差结果来自厂商首日报告，仍需独立复现。

**标签**: `#vLLM`, `#looped transformer serving`, `#sparse MLA`, `#Mixture-of-Experts inference`, `#KV-cache management`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [国家发改委就虚拟货币“挖矿”释义公开征求意见，拟将矿机产销与矿池运营纳入](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

国家发展改革委会同有关部门起草通知，就虚拟货币“挖矿”活动的释义公开征求意见，意见反馈期为 2026 年 12 月 22 日至 2027 年 1 月 21 日；征求意见稿拟将“矿机”进口、生产、销售、使用、维修，“矿池”搭建、运营以及“挖矿”程序运行纳入该释义范围。该释义对应《产业结构调整指导目录（2024 年本）》相关条款，意在防范和处置虚拟货币风险。

telegram · zaihuapd · 12月23日 11:20

**「背景」** 这份释义对应的《产业结构调整指导目录（2024 年本）》于 2023 年 12 月 27 日公布、自 2024 年 2 月 1 日起施行，同时废止 2019 年本。

**「潜在影响」** 若草案按现文本定稿，中国境内从事矿机进口、生产、销售、维修的企业以及矿池运营方，将被与“挖矿”活动本身置于同一监管口径之下，一并纳入防范和处置虚拟货币风险的适用范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/202401/content_6924187.htm">产业结构调整指导目录（2024年本）_国家发展和改革委员会_中国政府网</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202312/content_6923472.htm">中华人民共和国国家发展和改革委员会令第7号（《产业结构调整指导目录...</a></li>
<li><a href="https://zfxxgk.ndrc.gov.cn/web/iteminfo.jsp?id=20305">产业结构调整指导目录（2024年本）_政府信息公开_政务公开-国家发展改...</a></li>
<li><a href="https://coinmarketcap.com/academy/article/china-crypto-mining-definition-rig-production">China Proposes Treating Mining Rig Sales as Crypto Mining</a></li>
<li><a href="https://cointelegraph.com/news/what-happened-in-crypto-today">Today in Crypto : China Mining , Christmas Cyber Threats, CoinDesk...</a></li>

</ul>
</details>

**标签**: `#cryptocurrency regulation`, `#China policy`, `#crypto mining`, `#NDRC`, `#public consultation`

---