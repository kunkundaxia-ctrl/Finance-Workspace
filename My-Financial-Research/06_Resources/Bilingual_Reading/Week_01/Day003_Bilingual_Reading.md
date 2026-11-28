# Day 003 中英文对照阅读｜NVIDIA 的商业模式、客户与价值链

> 对应任务：Finance-Workspace / Week 01 / Day 003（理论 25 分钟 + 真实资料 45 分钟）
> 研究问题：英伟达卖什么、为谁创造价值、如何赚钱？它的价值链长什么样？
>
> **怎么读这份文件**
> 1. 先读 Part 0 的分析框架（5 个问题），带着问题去读；
> 2. 再只读中文，画出价值链草图：谁供货 → 英伟达做什么 → 卖给谁 → 谁最终用；
> 3. 最后对照英文原文，重点看加粗的专业术语。不要逐字读完整份 10-K，Day 003 只读 Item 1 指定的段落。
>
> **来源**
> - NVIDIA FY2026 Form 10-K, Item 1. Business（印刷页 4–8）
>   - https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm
> - SEC, *How to Read a 10-K*, Item 1 介绍（Day 001 已对照过，这里只复用框架）
>
> 说明：本文件是 Item 1 的**精选段落对照**，不是整节逐字翻译。Patents and Proprietary Rights、Employees 等与 Day 003 目标无关的段落未收录，需要时直接看原文。标注「摘要」的段落是压缩整理。

---

# Part 0｜分析框架：读 Item 1 时问这 5 个问题

> 按 SEC《How to Read a 10-K》的 Item 1 介绍，读这一节要找的是：主要产品与服务（main products and services）、子公司、经营的市场（markets it operates in），以及近期事件、面临的竞争（competition）、适用的法规（regulations）、劳工问题、特殊经营成本或季节性因素（seasonal factors）。

| 问题 | 对应 Day 003 的任务 |
|---|---|
| 卖什么？ | 产品与服务：芯片、系统、软件、平台 |
| 卖给谁？ | 直接客户：云厂商、OEM/ODM、系统集成商；最终用户：模型厂商、企业、玩家、设计师、车企 |
| 谁供货、谁制造？ | 供应商与制造：台积电、三星、SK 海力士、美光、鸿海等；英伟达自己不建厂（fabless） |
| 和谁竞争？凭什么赢？ | 竞争者与竞争要素：性能、产品广度、软件生态、渠道、成本 |
| 哪些是自己的推论？ | 笔记里必须注明：原文没写的，不要写成事实 |

📌 笔记 `003_Business_Model.md` 要分清四个词：**商业模式（business model）**≠**产品（product）**≠**客户（customer）**≠**价值链（value chain）**。商业模式回答“如何为客户创造价值、如何获得收入”；产品是卖的东西；客户是付钱的人；价值链是价值从上游到下游流动的整条链。

---

# Part 1｜Our Company 公司概况

> NVIDIA pioneered **accelerated computing** to help solve the most challenging computational problems. NVIDIA is now a **data center scale AI infrastructure company** reshaping all industries.

英伟达开创了**加速计算（accelerated computing）**，以帮助解决最具挑战性的计算问题。如今，英伟达已成为一家**数据中心规模的 AI 基础设施公司（data center scale AI infrastructure company）**，正在重塑所有行业。

> Our technology stack includes the foundational **NVIDIA CUDA** development platform that runs on all NVIDIA GPUs, as well as hundreds of domain-specific software libraries, frameworks, algorithms, **software development kits (SDKs)**, and **application programming interfaces (APIs)**. This deep and broad software stack accelerates the performance and facilitates the deployment of NVIDIA accelerated computing for computationally intensive workloads such as artificial intelligence (AI) model training and inference, data analytics, scientific computing, robotics, and 3D graphics, with vertical-specific optimizations to address industries ranging from healthcare and telecom to automotive and manufacturing.

我们的技术栈包括基础性的 **NVIDIA CUDA** 开发平台（运行于所有英伟达 GPU 之上），以及数百个面向特定领域的软件库、框架、算法、**软件开发工具包（SDK）**和**应用程序编程接口（API）**。这一深厚而广泛的软件栈，加速了英伟达加速计算的性能，并便利了它在计算密集型工作负载中的部署，例如人工智能模型训练与推理、数据分析、科学计算、机器人和 3D 图形，并针对医疗、电信、汽车、制造等行业做了垂直优化。

> Introduced with the Blackwell architecture, our data-center-scale offerings feature extreme **co-design** where the infrastructure's chips, networking, systems, software, and algorithms are holistically architected and optimized to maximize performance and scale. Hundreds of thousands of GPUs can be interconnected to function as a single giant computer.

随 Blackwell 架构推出的我们的数据中心规模产品，采用极致的**协同设计（co-design）**：基础设施的芯片、网络、系统、软件和算法被整体架构和优化，以实现性能与规模的最大化。数十万个 GPU 可以互联起来，像一台巨型计算机那样工作。

> The GPU was initially used to simulate human imagination, enabling the virtual worlds of video games and films. Today, it also simulates human intelligence, enabling a deeper understanding of language, science, and the physical world. Its **parallel processing** capabilities, supported by tens of thousands of computing cores, are essential for deep learning algorithms.

GPU 最初用于模拟人类的想象力，支撑电子游戏和电影中的虚拟世界。如今，它也用于模拟人类智能，帮助更深入地理解语言、科学和物理世界。它由数万个计算核心支撑的**并行处理（parallel processing）**能力，是深度学习算法所必需的。

> NVIDIA has a **platform strategy**, bringing together hardware, systems, software, algorithms, libraries, AI models and training data sets, and services to create unique value for the markets we serve. While the computing requirements of these end markets are diverse, we address them with a unified underlying programmable architecture allowing us to support several multi-billion-dollar end markets with the same underlying technology by using a variety of software stacks developed either internally or by third-party developers and partners. The large and growing number of developers and installed base across our platforms strengthens our ecosystem and increases the value of our platform for our customers.

英伟达采用**平台战略（platform strategy）**，把硬件、系统、软件、算法、库、AI 模型与训练数据集、服务结合起来，为我们服务的市场创造独特价值。尽管这些终端市场的计算需求各不相同，我们用统一的底层可编程架构，借助内部或第三方开发者与合作伙伴开发的多种软件栈，以同一项底层技术支撑多个数十亿美元规模的终端市场。平台上庞大且不断增长的开发者数量与装机量，强化了我们的生态系统，也提升了我们平台对客户的价值。

📌 关键句：**同一底层技术 + 不同软件栈 = 多个大市场。** 这是理解英伟达商业模式的核心。

> Innovation is at our core. We have invested over $76.7 billion in research and development since our inception… Our invention of the GPU in 1999 sparked the growth of the PC gaming market and redefined computer graphics. With our introduction of CUDA in 2006, we opened the parallel processing capabilities of our GPU to a broad range of compute-intensive applications, paving the way for the emergence of modern AI.

创新是我们的核心。自成立以来，我们在研发上已投入超过 767 亿美元……我们于 1999 年发明 GPU，点燃了 PC 游戏市场的增长，并重新定义了计算机图形学。2006 年推出 CUDA 后，我们把 GPU 的并行处理能力开放给广泛的计算密集型应用，为现代 AI 的出现铺平了道路。

> All major **cloud service providers (CSPs)**, AI model makers, and enterprises use our data center-scale infrastructure and computing platforms to accelerate the services and offerings they deliver to billions of end users and customers, including AI solutions and assistants, AI foundation models, advertising, search, recommendation systems, social networking, data processing, online shopping, live video, and translation.

所有主要的**云服务提供商（CSP）**、AI 模型厂商和企业，都使用我们的数据中心规模基础设施与计算平台，来加速他们向数十亿终端用户和客户提供的服务与产品，包括 AI 解决方案与助手、AI 基础模型、广告、搜索、推荐系统、社交网络、数据处理、在线购物、直播视频和翻译。

> Gamers choose NVIDIA GPUs to enjoy immersive, increasingly cinematic virtual worlds… Professional artists, architects and designers use NVIDIA partner products accelerated with our GPUs and software platform for a range of creative, engineering, and design use cases, such as creating visual effects in movies or designing buildings and products.

玩家选择英伟达 GPU，以享受沉浸式、日益电影化的虚拟世界……专业艺术家、建筑师和设计师使用经我们 GPU 与软件平台加速的英伟达合作伙伴产品，用于一系列创意、工程与设计场景，例如为电影制作视觉特效，或设计建筑与产品。

> Headquartered in Santa Clara, California, NVIDIA was incorporated in California in April 1993 and reincorporated in Delaware in April 1998.

英伟达总部位于加州圣克拉拉，1993 年 4 月在加州注册成立，1998 年 4 月改在特拉华州重新注册。

---

# Part 2｜Our Businesses 业务分部与四大市场

> We report our business results in two segments.
>
> The **Compute & Networking** segment includes our Data Center accelerated computing and networking platforms and AI solutions and software, and Automotive platforms and autonomous and electric vehicle solutions including software.
>
> The **Graphics** segment includes GeForce GPUs for gaming and PCs, and Quadro/NVIDIA RTX GPUs for enterprise workstation graphics.

我们按两个业务分部报告经营业绩。

**计算与网络（Compute & Networking）**分部包括我们的数据中心加速计算与网络平台、AI 解决方案与软件，以及汽车平台与自动驾驶和电动汽车解决方案（含软件）。

**图形（Graphics）**分部包括面向游戏与 PC 的 GeForce GPU，以及面向企业工作站图形的 Quadro / NVIDIA RTX GPU。

> We specialize in markets where our computing and AI infrastructure platforms can provide tremendous acceleration for applications. Our platforms address four large markets where our expertise is critical: **Data Center, Gaming, Professional Visualization, and Automotive**.

我们专注于那些我们的计算与 AI 基础设施平台能为应用带来巨大加速的市场。我们的平台面向四个我们专长至关重要的大市场：**数据中心（Data Center）、游戏（Gaming）、专业可视化（Professional Visualization）和汽车（Automotive）**。

## Data Center 数据中心

> The NVIDIA Data Center platform is focused on accelerating compute-intensive workloads, such as AI, data processing, graphics, robotics, and scientific computing, delivering superior **total cost of ownership** relative to conventional CPU-only approaches. It is deployed in cloud, hyperscale, on-premises and edge data centers. The platform consists of data center compute and networking infrastructure offerings typically delivered to customers as rack-scale systems, subsystems, or modules, along with software and services.

NVIDIA 数据中心平台专注于加速计算密集型工作负载，如 AI、数据处理、图形、机器人和科学计算，相对于传统的纯 CPU 方案，提供更优的**总拥有成本（total cost of ownership）**。它部署于云端、超大规模、本地和边缘数据中心。该平台由数据中心计算与网络基础设施产品组成，通常以机架级系统、子系统或模块的形式交付给客户，并附带软件与服务。

> Our networking offerings include **NVLink** interconnects and switches, end-to-end platforms for InfiniBand and Ethernet, consisting of network adapters, cables, **DPUs**, switch chips and systems, as well as software. This has enabled us to architect data center-scale computing platforms that can interconnect up to hundreds of thousands of compute nodes with high-performance networking.

我们的网络产品包括 **NVLink** 互连与交换机，以及 InfiniBand 和以太网的端到端平台，由网络适配器、线缆、**数据处理单元（DPU）**、交换芯片与系统，以及软件组成。这使我们能够构建数据中心规模的计算平台，用高性能网络互联多达数十万个计算节点。

> Our customers include all major public and private cloud providers, AI model makers, enterprises and startups, and public sector entities. We work with industry leaders to help build or transform their applications and data center infrastructure. Some of our direct customers include **original equipment manufacturers (OEMs)**, **original device manufacturers (ODMs)**, system integrators and distributors which we partner with to help bring our products to market.

我们的客户包括所有主要的公有云与私有云提供商、AI 模型厂商、企业与初创公司，以及公共部门实体。我们与行业领军者合作，帮助他们建设或改造其应用与数据中心基础设施。我们的部分直接客户包括**原始设备制造商（OEM）**、**原始设计制造商（ODM）**、系统集成商和分销商，我们与他们合作把产品推向市场。

> In addition to software delivered to customers as an integral part of our data center computing and networking platform, we offer paid licenses to **NVIDIA AI Enterprise**, a comprehensive suite of enterprise-grade AI software and NVIDIA vGPU software for graphics-rich virtual desktops and workstations.

除了作为数据中心计算与网络平台组成部分交付给客户的软件，我们还提供 **NVIDIA AI Enterprise** 的付费许可，这是一套全面的企业级 AI 软件，以及面向图形密集型虚拟桌面与工作站的 NVIDIA vGPU 软件。

> In fiscal year 2026, we unveiled the **NVIDIA Rubin** platform, which is expected to commence production shipments in the second half of fiscal year 2027. Built for agentic AI and reasoning, it excels at processing multi-step problem-solving and massive long-context workflows, delivering up to a 10x reduction in cost per token compared to Blackwell.

在 2026 财年，我们发布了 **NVIDIA Rubin** 平台，预计于 2027 财年下半年开始量产出货。它为智能体 AI 与推理而建，擅长处理多步骤问题求解与超长上下文工作流，与 Blackwell 相比，每个 token 的成本最多可降低 10 倍。

## Gaming 游戏

> Gaming is the largest entertainment industry, with PC gaming as the predominant platform… Our products for the gaming market include **GeForce RTX** GPUs for gaming desktop and laptop PCs, GeForce NOW cloud gaming service, as well as SoCs and development services for game consoles.

游戏是最大的娱乐产业，PC 游戏是其中的主导平台……我们面向游戏市场的产品包括用于游戏台式机与笔记本电脑的 **GeForce RTX** GPU、GeForce NOW 云游戏服务，以及面向游戏主机的系统级芯片（SoC）与开发服务。

> Our gaming platforms leverage our GPUs and sophisticated software to enhance the gaming experience with smoother, higher quality graphics. NVIDIA RTX features **ray tracing** technology for real-time, cinematic-quality rendering, and **deep learning super sampling (DLSS)**, our AI technology that boosts frame rates while generating high-quality images for games.

我们的游戏平台利用 GPU 与精密软件，以更流畅、更高质量的图形提升游戏体验。NVIDIA RTX 具备**光线追踪（ray tracing）**技术，可实现实时的电影级渲染，以及**深度学习超级采样（DLSS）**——我们的 AI 技术，在为游戏生成高质量图像的同时提升帧率。

## Professional Visualization 专业可视化（摘要）

> We serve the Professional Visualization market by working closely with **independent software vendors (ISVs)** to optimize their offerings for NVIDIA GPUs. Our GPU computing platform enhances productivity and introduces new capabilities for critical workflows in many fields, such as design, engineering, and digital content creation… Additionally, the increasing number of generative and agentic AI applications is giving rise to the need for the enhanced AI and data processing capabilities of our RTX PRO GPUs.

摘要：我们通过与**独立软件厂商（ISV）**密切合作、优化其产品以适配英伟达 GPU，来服务专业可视化市场。我们的 GPU 计算平台提升了设计、工程、数字内容创作等众多领域关键工作流的生产力，并引入新能力……此外，日益增多的生成式与智能体 AI 应用，正在催生对我们 RTX PRO GPU 更强的 AI 与数据处理能力的需求。

## Automotive 汽车（摘要）

> Automotive is comprised of platform solutions for automated driving from the cloud to the car… we are delivering a full stack end-to-end solution for the AV market under the **DRIVE Hyperion** platform. This platform consists of development infrastructure, high-performance, energy efficient DRIVE AGX computing hardware running an in-vehicle operating system (**DRIVE OS**), a reference sensor set that supports full self-driving capability as well as an open, modular DRIVE software platform for autonomous driving, mapping, and parking services, and intelligent in-vehicle experiences.

摘要：汽车业务由从云端到车端的自动驾驶平台解决方案组成……我们在 **DRIVE Hyperion** 平台下，为自动驾驶汽车（AV）市场提供全栈端到端解决方案。该平台包括开发基础设施、高性能且节能的 DRIVE AGX 计算硬件（运行车载操作系统 **DRIVE OS**）、支持完全自动驾驶能力的参考传感器套件，以及开放、模块化的 DRIVE 软件平台，用于自动驾驶、地图、泊车服务与智能车内体验。

---

# Part 3｜Business Strategies 业务战略（第 1 条逐字，其余摘要）

> Advancing the NVIDIA accelerated computing platform. Our accelerated computing platform can solve complex problems in significantly less time and with lower power consumption than alternative computational approaches. It can help solve problems that were previously deemed unsolvable. We work to deliver continued performance leaps that outpace **Moore's Law** by leveraging innovation across the architecture, chip design, system, interconnect, algorithm, and software layers.

推进英伟达加速计算平台。我们的加速计算平台能以显著更短的时间、更低的功耗解决复杂问题，超过其他计算方法。它能帮助解决过去被认为无法解决的问题。我们致力于通过架构、芯片设计、系统、互连、算法与软件各层面的创新，持续实现超越**摩尔定律（Moore's Law）**的性能飞跃。

其余四条战略摘要：

1. **在 AI 领域延伸技术与平台领导地位**：提供覆盖训练与推理的完整端到端加速计算平台，包括 GPU、CPU、DPU 三类 AI 服务器处理器，以及 NVIDIA AI Enterprise 软件套件（NIM、NeMo、AI Blueprints）。全球有超过 750 万开发者使用 CUDA 及其他软件工具。
2. **在计算机图形学领域延伸领导地位**：将 AI 融入图形学，推动游戏、设计与创意产业发展；Omniverse 是实时 3D 设计协作与虚拟世界仿真软件。
3. **推进领先的自动驾驶平台**：认为自动驾驶与电动汽车正在变革交通行业，提供基于 AI 的软硬件解决方案，并通过与汽车 OEM、出行服务商、Robotaxi、Tier-1 供应商及初创企业的合作推向市场。
4. **利用知识产权（IP）**：通过许可与开发协议，让客户与合作伙伴把英伟达技术直接内置到自己的产品中。

## Sales and Marketing 销售与营销（摘要）

> Our worldwide sales and marketing strategy is key to achieving our objective of providing markets with our high-performance and efficient computing platforms and software… Our partner network incorporates global, regional and specialized CSPs, OEMs, ODMs, ISVs, global system integrators, **add-in board manufacturers (AIBs)**, distributors, automotive manufacturers and tier-1 automotive suppliers, and other ecosystem participants.

摘要：全球销售与营销战略，是实现向市场提供高性能、高效计算平台与软件这一目标的关键……合作伙伴网络包括全球、区域与专业 CSP、OEM、ODM、ISV、全球系统集成商、**板卡制造商（AIB）**、分销商、汽车制造商与 Tier-1 汽车供应商，以及其他生态参与者。销售团队具备技术专长，应用工程师与解决方案架构师在售前协助合作伙伴设计、测试与验证系统方案。

## Seasonality 季节性

> Our computing platforms serve a diverse set of markets such as data centers, gaming, professional visualization, and automotive. Our desktop gaming products typically see stronger revenue in the second half of our fiscal year. Historical seasonality trends may not repeat.

我们的计算平台服务于数据中心、游戏、专业可视化、汽车等多个市场。我们的桌面游戏产品通常在财年下半年收入更强劲。历史季节性趋势未必会重演。

---

# Part 4｜Manufacturing 制造：自己不建厂

> We utilize a **fabless** and contracting manufacturing strategy, whereby we employ and partner with key suppliers for all phases of the manufacturing process, including wafer fabrication, assembly, testing, and packaging. We use the expertise of industry-leading suppliers that are certified by the International Organization for Standardization in such areas as fabrication, assembly, quality control and assurance, reliability, and testing. Additionally, we can avoid many of the significant costs and risks associated with owning and operating manufacturing operations.

我们采用 **fabless（无晶圆厂）**与合同制造战略，即在制造过程的所有阶段——包括晶圆制造、组装、测试与封装——都雇佣并与关键供应商合作。我们利用获得国际标准化组织（ISO）认证的行业领先供应商在制造、组装、质量控制与保证、可靠性、测试等方面的专长。此外，我们可以避免拥有和运营制造业务所伴随的许多重大成本与风险。

> While we may directly procure certain raw materials used in the production of our products, such as memory, substrates, and a variety of components, our suppliers are responsible for procurement of most raw materials used in the production of our products. As a result, we can focus our resources on product design, quality assurance, marketing, and customer support.

虽然我们可能直接采购生产产品所用的某些原材料，如存储器、基板和各种元器件，但供应商负责采购生产产品所用的大部分原材料。因此，我们可以把资源集中于产品设计、质量保证、营销与客户支持。

> We have expanded our supplier relationships to build redundancy and resilience in our operations to provide long-term manufacturing capacity aligned with growing customer demand. While currently our supply chain is mainly concentrated in Asia, we are expanding into the U.S. and Latin America. We utilize foundries, such as **Taiwan Semiconductor Manufacturing Company Limited (TSMC)** and **Samsung Electronics Co., Ltd.**, to produce our semiconductor wafers. We purchase memory from **SK Hynix Inc.**, **Micron Technology, Inc.**, and Samsung. We utilize **CoWoS** technology for semiconductor packaging. We engage with independent subcontractors and contract manufacturers such as **Hon Hai Precision Industry Co., Ltd.**, **Wistron Corporation**, and **Fabrinet** to perform assembly, testing and packaging of our final products.

我们已扩大供应商关系，以在运营中建立冗余与韧性，提供与不断增长的客户需求相匹配的长期制造产能。虽然目前我们的供应链主要集中在亚洲，但我们正在向美国和拉丁美洲拓展。我们利用**台积电（TSMC）**和**三星（Samsung）**等代工厂生产半导体晶圆；向 **SK 海力士、美光、三星**采购存储器；采用 **CoWoS** 技术进行半导体封装；并与**鸿海精密、纬创、Fabrinet**等独立分包商与合同制造商合作，执行最终产品的组装、测试与封装。

📌 价值链上游一句话：**设计在英伟达，制造在别人手里。** 这既是轻资产、高毛利的来源，也是供应链集中的风险来源——Day 004 / Item 1A 会用到。

---

# Part 5｜Competition 竞争

> The market for our products is intensely competitive and is characterized by rapid technological change and evolving industry standards. We believe that the principal competitive factors in this market are performance, breadth of product offerings, access to customers and partners and distribution channels, software support, conformity to industry standard APIs, manufacturing capabilities, processor pricing, and total system costs.

我们的产品市场竞争非常激烈，其特点是技术快速变化、行业标准不断演进。我们认为，该市场的主要竞争因素是性能、产品种类的广度、接触客户与合作伙伴及分销渠道的能力、软件支持、是否符合行业标准 API、制造能力、处理器定价与系统总成本。

> We expect competition to increase from both existing competitors and new market entrants with products that may be lower priced than ours or may provide better performance or additional features not provided by our products. In addition, it is possible that new competitors or alliances among competitors could emerge and acquire significant market share.

我们预计，来自现有竞争对手与新进入者的竞争都将加剧，他们的产品可能比我们的更便宜，或性能更好，或提供我们产品没有的额外功能。此外，新的竞争对手或竞争对手之间的联盟也有可能出现，并获得显著的市场份额。

> A significant source of competition comes from companies that provide or intend to provide GPUs, CPUs, DPUs, embedded SoCs, and other accelerated, AI computing processor products, and providers of semiconductor-based high-performance interconnect products… Some of our competitors may have greater marketing, financial, distribution and manufacturing resources than we do and may be more able to adapt to customers or technological changes.

竞争的一个重要来源，是提供或打算提供 GPU、CPU、DPU、嵌入式 SoC 及其他加速 AI 计算处理器产品的公司，以及提供基于半导体的高性能互连产品的公司……我们的一些竞争对手可能拥有比我们更强的营销、财务、分销与制造资源，也可能更能适应客户或技术变化。

> Our current competitors include:
> - suppliers and licensors of hardware and software for discrete and integrated GPUs, custom chips and other accelerated computing solutions, including solutions offered for AI, such as **Advanced Micro Devices (AMD)**, **Huawei**, and **Intel**;
> - large cloud services companies with internal teams designing hardware and software that incorporate accelerated or AI computing functionality as part of their internal solutions or platforms, such as **Alibaba, Alphabet, Amazon, Baidu, Huawei, and Microsoft**;
> - suppliers of Arm-based CPUs and companies that incorporate hardware and software for CPUs as part of their internal solutions or platforms, such as Amazon, Huawei, and Microsoft;
> - suppliers of hardware and software for SoC products that are used in servers or embedded into automobiles, autonomous machines, and gaming devices, such as Ambarella, AMD, Broadcom, Intel, Qualcomm, Renesas, and Samsung, or companies with internal teams designing SoC products for their own products and services, such as **Tesla**; and
> - networking products consisting of switches, network adapters (including DPUs), and cable solutions (including optical modules) include such as AMD, Arista Networks, Broadcom, Cisco, Hewlett Packard Enterprise, Huawei, Intel, Lumentum, and Marvell, as well as internal teams of system vendors and large cloud services companies.

我们当前的竞争对手包括：
- 提供分立式与集成式 GPU、定制芯片及其他加速计算解决方案的硬件与软件供应商与许可方，包括面向 AI 的解决方案，如 **AMD、华为、英特尔**；
- 拥有内部团队、自行设计包含加速或 AI 计算功能的硬件与软件并纳入内部解决方案或平台的大型云服务公司，如**阿里巴巴、Alphabet、亚马逊、百度、华为、微软**；
- 提供 Arm 架构 CPU 的供应商，以及把 CPU 硬件与软件纳入内部解决方案或平台的公司，如亚马逊、华为、微软；
- 提供用于服务器或嵌入汽车、自主机器、游戏设备的 SoC 产品硬件与软件的供应商，如 Ambarella、AMD、博通、英特尔、高通、瑞萨、三星，或拥有内部团队为自家产品与服务设计 SoC 产品的公司，如**特斯拉**；
- 提供交换机、网络适配器（含 DPU）与线缆解决方案（含光模块）等网络产品的公司，如 AMD、Arista、博通、思科、慧与、华为、英特尔、Lumentum、Marvell，以及系统厂商与大型云服务公司的内部团队。

📌 注意：**最大的客户同时也是竞争对手。** 云厂商既买英伟达的芯片，也在自研芯片——这是写商业风险时最值得引用的一条原文。

---

# 术语表 Glossary（Day 003 新增）

| 英文 | 中文 | 一句话理解 |
|---|---|---|
| accelerated computing | 加速计算 | 用 GPU 并行算力加速计算密集型任务 |
| data center scale AI infrastructure | 数据中心规模 AI 基础设施 | 成千上万 GPU 互联成一台巨型计算机 |
| CUDA | CUDA | 英伟达的并行计算开发平台，是软件护城河 |
| platform strategy | 平台战略 | 硬件+软件+服务打包成平台，同一技术卖多个市场 |
| co-design | 协同设计 | 芯片、网络、系统、软件、算法一起设计优化 |
| parallel processing | 并行处理 | 很多核心同时算，适合深度学习 |
| cloud service provider (CSP) | 云服务提供商 | 既是最大客户，也是自研芯片的竞争者 |
| total cost of ownership | 总拥有成本 | 不只看买价，看全生命周期成本 |
| DPU (data processing unit) | 数据处理单元 | 卸载网络/存储/安全任务的专用处理器 |
| NVLink / InfiniBand | NVLink / InfiniBand | GPU 之间、服务器之间的高速互连技术 |
| OEM / ODM | 原始设备/设计制造商 | 帮英伟达把产品做成整机、推向市场的直接客户 |
| ISV | 独立软件厂商 | 开发运行在英伟达平台上的应用软件的公司 |
| fabless | 无晶圆厂 | 自己设计芯片、不自己建厂生产 |
| foundry | 代工厂 | 如台积电、三星，负责生产晶圆 |
| CoWoS | CoWoS | 先进封装技术，把芯片叠在一起 |
| value chain | 价值链 | 从供应商到最终用户，价值流动的整条链 |
| business model | 商业模式 | 如何为客户创造价值、如何获得收入 |
| moat / competitive advantage | 护城河 / 竞争优势 | 对手难以复制的东西，如 CUDA 生态 |
| Moore's Law | 摩尔定律 | 芯片性能/密度随时间提升的经验规律 |

---

# 读完自检与练习指引（对应 Day 003 练习）

## 1. 价值链草图（写进笔记 003_Business_Model.md）

按下面顺序画，箭头上写“谁给谁什么”：

**上游供应商**（台积电/三星代工晶圆；SK 海力士/美光/三星供存储器；鸿海/纬创/Fabrinet 组装测试封装）→ **英伟达**（设计芯片、系统、CUDA 与软件栈、AI Enterprise 许可）→ **直接客户**（CSP、OEM/ODM、系统集成商、分销商）→ **最终用户**（AI 模型厂商、企业、玩家、设计师、车企）

在图旁注明：哪些是原文写的，哪些是你自己的推论。例如“英伟达靠卖硬件+软件许可赚钱”是原文支持的；“CUDA 生态让客户难以迁移”就是推论，要标出来。

## 2. 200 字练习（03_Practice/Finance/003_Exercises.md）

用 200 字解释：英伟达如何为客户创造价值、如何获得收入；列两个潜在商业风险，每条引用对应原文；再提一个待验证假设。

可用的两条风险原文（直接引用，别凭印象写）：
- 供应链集中：“While currently our supply chain is mainly concentrated in Asia…”（Part 4）
- 客户即竞争者：大型云厂商“with internal teams designing hardware and software that incorporate accelerated or AI computing functionality”（Part 5）

待验证假设举例（写你自己的）：如果云厂商自研芯片的性价比持续提升，英伟达数据中心收入增速是否会放缓？验证方法：下一份 10-K / 财报里看 Data Center 收入增速与主要客户资本开支的变化。

## 3. 快速复述题

1. 英伟达的两个业务分部是什么？四个终端市场是什么？
2. “平台战略”一句话怎么说？为什么同一技术能卖给多个市场？
3. 英伟达自己造芯片吗？谁在造？这对毛利和风险分别意味着什么？
4. 说出三类竞争者，并说出其中一类为什么既是客户又是对手。
