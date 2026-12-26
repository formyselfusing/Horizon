---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 47 条内容中筛选出 9 条重要资讯。

---

**GitHub 优秀项目推荐**
1. [vLLM 正式发布 v0.36.0 版本](#item-github-projects-1) ⭐️ 9.0/10
2. [Rogue：无需拒绝向量与微调的高效大语言模型拒绝行为去除工具](#item-github-projects-2) ⭐️ 7.0/10

**科技新闻**
1. [Debian anacron 软件包被植入 Root 权限后门](#item-tech-news-1) ⭐️ 8.0/10
2. [ZeroTier 遭未授权访问 建议用户重置 MFA 并重建虚拟网络](#item-tech-news-2) ⭐️ 8.0/10
3. [去中心化网络平台 Freenet 1.0 发布](#item-tech-news-3) ⭐️ 7.0/10
4. [《Grug Brained Developer》软件开发哲学指南](#item-tech-news-4) ⭐️ 7.0/10
5. [NixOS 用户发现伪装成系统更新服务的恶意 Go 后门](#item-tech-news-5) ⭐️ 7.0/10
6. [多所高校联合发现并修复 PyTorch 长期存在的 KL 散度计算 Bug](#item-tech-news-6) ⭐️ 7.0/10
7. [Ruby 4.1.0 正式发布：优化 ZJIT 性能与内存占用并新增后量子密码支持](#item-tech-news-7) ⭐️ 7.0/10

---

## GitHub 优秀项目推荐

<a id="item-github-projects-1"></a>
### [vLLM 正式发布 v0.36.0 版本](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 9.0/10

vLLM v0.36.0 是开源大语言模型推理与服务引擎的重大更新，专注于突破多硬件平台下的推理吞吐瓶颈与显存优化。该版本汇集了 427 位贡献者的 1,055 次提交，主打 Python、C++/CUDA 与 Rust 技术栈。本次更新引入了基于 FlashAttention 4 的原生 FP8-KV Cache、NVFP4 混合缓存以及更完善的 Rust 前端，全面增强了在 NVIDIA、AMD ROCm 与 Intel XPU 上的高性能 Serving 能力。

github · khluu · 12月25日 10:21

**「技术亮点」** 核心架构引入 Hopper \(SM90\) 架构下基于 FlashAttention 4 的原生 FP8-KV 注意力支持，并支持全注意力 NVFP4 与滑动窗口 FP8 的混合 KV Cache 方案。在 NVIDIA 平台上，GLM-5.3-Flash 端到端吞吐提升 11.8%–12.0%，Humming WNA16 线性算子实现 1.1–3.4 倍端到端吞吐提升，Triton Sampler 速度提升约 3 倍；AMD ROCm 升级至 ROCm 10.1 与 PyTorch 2.14，启用 HiSparse 算子及单内核（--monokernel）解码优化；Rust 前端新增 Anthropic 接口兼容及 P/D 分离转发功能。

**「适用场景」** 适合需要在 NVIDIA Hopper、AMD ROCm 或 Intel XPU 集群上部署高并发大模型（如 Qwen4 MoE、Molmo3）的团队，以及希望利用 FP8/NVFP4 量化和预填/解码分离（P/D）架构降低推理算力成本的企业级服务构建者。

**标签**: `#llm-inference`, `#vllm`, `#cuda`, `#rocm`, `#machine-learning-infrastructure`

---

<a id="item-github-projects-2"></a>
### [Rogue：无需拒绝向量与微调的高效大语言模型拒绝行为去除工具](https://github.com/italianconcerto/roguelm) ⭐️ 7.0/10

Rogue 是一个针对开放权重大语言模型（Open-weight LLMs）的开源模型编辑工具，旨在消除模型的拒绝回答（Refusal）行为。与常见的拒绝向量消融（Refusal Vector Ablation）技术不同，该工具提供了一种全新的结构化修改机制，无需传统的梯度计算与重新微调过程。该项目为研究开源模型的拒绝机制与权重编辑提供了更高效的探索路径。

rss · Show HN \(Open Source &amp; Launches\) · 12月25日 17:48

**「技术亮点」** Rogue 的核心机制在于精确定位模型触发拒绝响应时写入信息的 MLP 神经元，并通过对其 \`down\_proj\` 矩阵的两列实施 90° 的吉文斯旋转（Givens rotation）来消除拒绝行为。这种方法完全无需提取全局拒绝方向、无需梯度计算或二次微调。由于吉文斯旋转具备正交变换的数学特性，每个被编辑的矩阵都能完全保留其原本的所有奇异值（Singular values），最大程度减少了修改对模型通用能力的潜在破坏。

**「适用场景」** 适合 AI 安全与可解释性研究人员、开源模型微调开发者使用。适用于需要在不消耗大量算力微调、且希望保持模型原始表示能力的前提下，调整或研究开源 LLM 拒绝行为的实验场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/italianconcerto/roguelm">GitHub - italianconcerto/roguelm: Refusal removal for open ...</a></li>

</ul>
</details>

**标签**: `#llm`, `#model-editing`, `#open-weight-models`, `#machine-learning`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Debian anacron 软件包被植入 Root 权限后门](https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/) ⭐️ 8.0/10

Debian 的 anacron 软件包在 2.3-46 至 2.3-53 版本中被发现包含一个自 2025 年 12 月起植入的供应链后门，该后门伪装成错误修复补丁，允许攻击者以 root 权限运行最多 4 KB 的载荷。谷歌安全团队与安全研究人员 Matthew Garrett 对此进行了分析与通报，Ubuntu 已针对该漏洞发布了 2.3-50ubuntu1.1 修复更新。

hackernews · todsacerdoti · 12月25日 03:05 · [社区讨论](https://news.ycombinator.com/item?id=51045657)

**「背景」** anacron 是 Linux 系统中用于在非全天候运行设备上定期执行计划任务的后台工具。本次后门事件源于维护者合并了一份来自未知来源的异常补丁，该补丁在 anacron 中引入了非必要的 Base64 解码器和 SHA-256 实现。

**「影响」** 使用受影响版本 Debian 与 Ubuntu 的系统管理员需使用通报中提供的 Python 脚本排查系统，并立即将 anacron 升级至已修复版本，以防范潜在的 root 权限远程代码执行风险。

**「社区讨论」** 社区讨论聚焦于开源维护者的审查责任以及后门检测手段。有开发者指出该补丁包含明显的高熵字符串与不合理代码，且测试表明无论是基础的静态秘钥扫描工具还是中端大语言模型（LLM），均能在补丁提交或二进制阶段迅速识别出异常。

**标签**: `#security`, `#open-source`, `#supply-chain-security`, `#linux`, `#static-analysis`

---

<a id="item-tech-news-2"></a>
### [ZeroTier 遭未授权访问 建议用户重置 MFA 并重建虚拟网络](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 8.0/10

网络软件定义平台 ZeroTier 确认其系统于 2026 年 12 月 18 日至 22 日期间遭受未授权访问，影响涵盖内部网络、数据库、部分账单数据及代码仓库。攻击者可能接触到了托管控制器密钥，理论上可借此篡改网络配置，但目前尚未确认密钥是否被读取或发生篡改行为。官方已要求用户立即重置账户的多因素认证（MFA），并建议新建虚拟网络以迁移设备。

telegram · zaihuapd · 12月25日 04:13

**「项目背景」** ZeroTier 是一种软件定义网络（SDN）平台，允许设备跨物理网络建立端到端加密的虚拟局域网。在其服务架构中，托管控制器负责集中管理节点的接入授权与微隔离规则，其密钥安全直接关系到虚拟网络配置的完整性。

**「安全影响」** 依靠 ZeroTier 托管控制器管理网络的企业与开发者需要手动重建所有虚拟网络、重新授权并迁移联网设备，同时重置 MFA 凭据以防范潜在风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ZeroTier">ZeroTier - Wikipedia</a></li>
<li><a href="https://docs.zerotier.com/protocol/">The Protocol | ZeroTier Documentation</a></li>

</ul>
</details>

**标签**: `#Cybersecurity`, `#ZeroTier`, `#Networking`, `#Security Incident`, `#Infrastructure`

---

<a id="item-tech-news-3"></a>
### [去中心化网络平台 Freenet 1.0 发布](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Ian Clarke 正式发布去中心化点对点网络平台 Freenet 1.0。该版本基于 Rust 语言进行了全新重构，并内置基于 WebAssembly（Wasm）的逻辑与数据管理执行引擎，旨在作为一个去中心化的万维网替代方案。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** 初代 Freenet 项目由 Ian Clarke 于 2000 年使用 Java 语言开发，后更名为 Hyphanet。2019 年 Ian Clarke 启动了代号为 Locutus 的全新架构重构项目，汲取早期 P2P 网络的运维经验以应对现代网络挑战，最终将该成果定型为 Freenet 1.0 正式发布。

**「影响」** 开发者现在能够利用 WebAssembly 在该分布式网络上构建并部署智能合约与去中心化应用，但由于其采用了自定义的 Wasm ABI 规范，现有通用工具链在自动适配与类型对接方面仍面临兼容挑战。

**「社区讨论」** Hacker News 社区讨论认为，如果不具备强匿名性保护，去中心化网络相比现有互联网将缺乏核心优势。此外，有试用开发者反映其后台服务存在卸载清理不彻底、残留根权限符号链接的问题，对其运行侵入性表达了顾虑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51052051">Freenet 1 . 0 : Freenet is a decentralized replacement for... | Hacker News</a></li>

</ul>
</details>

**标签**: `#open source`, `#peer-to-peer`, `#rust`, `#decentralization`, `#webassembly`

---

<a id="item-tech-news-4"></a>
### [《Grug Brained Developer》软件开发哲学指南](https://grugbrain.dev/) ⭐️ 7.0/10

《Grug Brained Developer》（洞穴程序员指南）是一篇于 2022 年发布的软件工程哲学文章，作者以“洞穴人”（grug）的幽默口吻撰写。该文将“复杂性”视为软件开发的最大敌人，针对代码抽象、重构、微服务及架构设计等话题提出了倡导极致简单与实用主义的建议。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 在软件工程中，过度设计与代码可维护性之间的权衡一直是核心议题。该文通过“洞穴程序员”这一虚拟视角，将复杂的软件开发原则归结为对代码简单性和可读性的控制，成为开发者讨论代码质量和架构选型时的常用参考。

**「社区讨论」** 讨论区中，有开发者赞同应尽量降低复杂度，为未来的维护者编写清晰显式的代码。但也有观点指出，许多实际代码库的恶化恰恰是因为缺乏必要的抽象和架构设计，而非过度工程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gist.github.com/hbmartin/c169c55d3cffeed0ca4a66f0f2f65bf1">A readable translation of https://grugbrain.dev/ with links to other...</a></li>
<li><a href="https://isaacadjei.me/consumed/articles/the-grug-brained-developer">Consumed | The Grug Brained Developer | Isaac Adjei</a></li>

</ul>
</details>

**标签**: `#software engineering`, `#code complexity`, `#programming philosophy`, `#software architecture`

---

<a id="item-tech-news-5"></a>
### [NixOS 用户发现伪装成系统更新服务的恶意 Go 后门](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793) ⭐️ 7.0/10

一名 NixOS 用户在官方论坛上报告，在其笔记本电脑上发现了一个伪装成系统更新服务的恶意静态 Go 二进制后门。该后门被注册为 systemd 服务隐蔽运行，且常见的杀毒软件 ClamAV 未能将其识别。目前尚无证据表明官方 Nix 软件源受到污染，分析表明该后门更可能源自用户通过外部管道执行的安装脚本、第三方恶意包或代理工具。

hackernews · aendruk · 12月25日 14:59 · [社区讨论](https://news.ycombinator.com/item?id=51050196)

**「背景介绍」** 在 Linux 社区中，通过命令行直接运行远程脚本（如 \`curl \| sh\`）或安装未校验的静态二进制文件已成为许多开发工具的常见分发方式。虽然 NixOS 依靠声明式配置与基于 Nix 的包管理打造不可变系统，但如果用户在包管理器之外手动运行未经审查的外部代码，系统依然面临恶意软件注入风险 \[\`tool-1-3\`\]。

**「潜在影响」** 该事件提醒 Linux 及 NixOS 用户避免直接运行未经审计的管道安装脚本，并在运行非官方源的第三方二进制文件时利用容器或沙盒机制实施隔离。

**「社区讨论」** 社区讨论指出，该后门采用静态链接的 Go 语言编写，可感染任意 Linux 发行版，并非 NixOS 特有的系统漏洞。多位开发者反思了社区中普遍存在的直接执行远程脚本的习惯，认为绕过官方仓库安装软件是导致此类供应链安全隐患的主要根源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://note.com/mandalay/n/nadb10dee8417?hl=en">A backdoor was lurking in the &quot;supposedly secure&quot; NixOS. PC ...</a></li>

</ul>
</details>

**标签**: `#security`, `#linux`, `#nixos`, `#malware`, `#software engineering`

---

<a id="item-tech-news-6"></a>
### [多所高校联合发现并修复 PyTorch 长期存在的 KL 散度计算 Bug](https://mp.weixin.qq.com/s?__biz=MzIzNjc1NzUzMw==&amp;mid=2247973285&amp;idx=3&amp;sn=91498290e5223ceee0130e0f6478dcb2) ⭐️ 7.0/10

来自耶鲁、牛津、剑桥、复旦等多所高校的研究团队在 850 万组输入上测试发现，PyTorch 在比较极其接近的概率分布时存在严重数值精度缺陷。该漏洞会导致 KL 散度在 CPU 和 GPU 上算出现实中不可能存在的负数值、量级偏差（如 GPU 端比真实值偏大 11 倍）以及错误的梯度方向，直接影响知识蒸馏与 RLHF 等场景。研究团队已逐一修复 PyTorch 的相关 KL 计算实现并予以开源，同时已向 PyTorch 官方提交 Issue。

rss · 量子位 · 12月25日 03:06

**「项目背景」** KL 散度在数学理论上恒大于或等于 0，是深度学习中衡量概率分布差异的基础指标。此前 PyTorch 用户常遇到算得负值的问题，但社区通常将其归咎于浮点截断误差并建议简单截断到 0，掩盖了底层梯度与数值全面失效的问题。

**「实际影响」** 在进行 RLHF 对齐、知识蒸馏或模型量化等微调极其接近分布的开发场景中，开发者需注意原生 PyTorch KL 接口可能引发的梯度异常与训练不稳定风险，并可替换为开源的高精度数值稳定公式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/pdf/2611.30835v1">The KL Divergence Is Never Negative, Except in PyTorch</a></li>

</ul>
</details>

**标签**: `#PyTorch`, `#Machine Learning`, `#Open Source`, `#Software Testing`, `#Bug Fix`

---

<a id="item-tech-news-7"></a>
### [Ruby 4.1.0 正式发布：优化 ZJIT 性能与内存占用并新增后量子密码支持](https://lwn.net/Articles/1116502/) ⭐️ 7.0/10

Ruby 官方按惯例在 12 月 25 日正式发布了 Ruby 4.1.0 版本。该版本优化了在 Ruby 4.0 中作为 YJIT 下一代方案引入的 ZJIT 即时编译器的性能，同时降低了内存占用并改进了并行执行能力。此外，新版本还加入了对后量子密码（PQC）的支持。

rss · LWN.net · 12月25日 17:25

**「项目背景」** Ruby 项目遵循每年 12 月 25 日发布新版本的惯例。在 2025 年发布的 Ruby 4.0 中，官方首次引入了基于 Rust 语言开发的实验性 ZJIT 编译器。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ruby_%28programming_language%29">Ruby (programming language) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#ruby`, `#programming-languages`, `#jit-compiler`, `#software-release`, `#cryptography`

---
{% endraw %}
