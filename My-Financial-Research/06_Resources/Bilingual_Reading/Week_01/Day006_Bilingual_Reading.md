# Day 006 中英文对照阅读｜两种收入分类口径与 Item 1A 风险因素

> 对应任务：Finance-Workspace / Week 01 / Day 006（资料 40 分钟）
> 研究问题：同一笔收入，为什么有两张不一样的分类表？写研究简报时，风险应该引哪里的原文？
>
> **怎么读这份文件**
> 1. 先读 Part 0 的定位地图，知道三处原文分别在 10-K 的什么位置；
> 2. Part 1 只抓一个概念：**reportable segments（报告分部）**和 **end market（终端市场）**是同一笔收入的两种切法；
> 3. Part 3 的四条风险，就是下午写 800–1200 字研究简报时「两项主要风险」的候选来源，读的时候留意每条下面的「简报怎么引」。
>
> **来源**
> - NVIDIA FY2026 Form 10-K, Item 7. MD&A — Reportable Segments / Concentration of Revenue（印刷页 40–41）
> - NVIDIA FY2026 Form 10-K, Item 8 财报附注 Note 16 - Segment Information（印刷页 76–79）
> - NVIDIA FY2026 Form 10-K, Item 1A. Risk Factors（印刷页 12–26）
>   - https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm
>
> 说明：本文件是**精选段落对照**，不是逐节逐字翻译。文中所有收入数字均已与原文表格核对，并注明出处页码；标注「摘要，非逐字原文」的段落是压缩整理，不得当作原文引用。Item 1A 全文有 20 页，本文件只选与研究简报最相关的 4 条风险。

---

# Part 0｜定位地图：今天要找的三处原文

| 要找什么 | 在哪里 | 印刷页 |
|---|---|---|
| Revenue by Reportable Segments（按报告分部） | Item 7 MD&A 的「Reportable Segments」小节；附注 Note 16 也有同一张表 | 40；77 |
| Revenue by End Market（按终端市场） | Item 8 财报附注 Note 16 - Segment Information，原文标题是 “revenue by specialized markets” | 79 |
| Item 1A 风险因素 | Part I, Item 1A，先看页 12–13 的 Risk Factors Summary（风险清单）再挑条目细读 | 12–32 |

📌 先说清一个容易找错的地方：**End Market 表不在 Item 7 里**，它在财报附注 Note 16 的后半部分。Item 7 里只有分部表和紧随其后的 Concentration of Revenue（收入集中度）。

---

# Part 1｜两种收入分类口径：同一笔钱，两种切法

## 1.1 什么是 reportable segment：管理层自己怎么分工，就怎么报告

> Our Chief Executive Officer is our **chief operating decision maker, or CODM**, and reviews financial information presented on an **operating segment** basis for purposes of making decisions and assessing financial performance. Our CODM assesses operating performance of each segment based on regularly provided **segment revenue** and **segment operating income**.（Note 16，印刷页 76）

我们的首席执行官是我们的**首席运营决策者（chief operating decision maker, CODM）**，他按**经营分部（operating segment）**口径审阅财务信息，用于作出决策和评估财务业绩。CODM 依据定期提供的**分部收入（segment revenue）**和**分部经营利润（segment operating income）**评估每个分部的经营业绩。

> The **Compute & Networking** segment includes our Data Center accelerated computing and networking platforms and AI solutions and software, and Automotive platforms and autonomous and electric vehicle solutions including software.
>
> The **Graphics** segment includes GeForce GPUs for gaming and PCs, and Quadro/NVIDIA RTX GPUs for enterprise workstation graphics.（Note 16，印刷页 77；与 Item 1 的表述相同）

**计算与网络（Compute & Networking）**分部包括我们的数据中心加速计算与网络平台、AI 解决方案与软件，以及汽车平台与自动驾驶和电动汽车解决方案（含软件）。

**图形（Graphics）**分部包括面向游戏与 PC 的 GeForce GPU，以及面向企业工作站图形的 Quadro / NVIDIA RTX GPU。

📌 注意分部里藏着的「错位」：**Automotive（汽车）在分部口径里被装进了 Compute & Networking**，专业可视化用的工作站 GPU 则装在 Graphics 里。这正是两张表对不上的原因，见 1.3。

## 1.2 分部收入表（Item 7，印刷页 40；单位：百万美元）

原文表头为 “Revenue by Reportable Segments”，FY2026（截至 2026-01-25）与 FY2025 对照：

| 分部 | FY2026 | FY2025 | 同比 |
|---|---:|---:|---:|
| Compute & Networking | $193,479 | $116,193 | +67% |
| Graphics | $22,459 | $14,304 | +57% |
| **Total revenue** | **$215,938** | **$130,497** | **+65%** |

## 1.3 终端市场表（附注 Note 16，印刷页 79；单位：百万美元）

> The following table summarizes revenue by **specialized markets**:（Note 16，印刷页 79）

下表按**专业市场（specialized markets）**汇总收入：（这张表就是任务里说的 “Revenue by End Market”）

| 终端市场 | FY2026 | FY2025 |
|---|---:|---:|
| Data Center | $193,737 | $115,186 |
| — 其中 Compute | 162,361 | 102,196 |
| — 其中 Networking | 31,376 | 12,990 |
| Gaming | 16,042 | 11,350 |
| Professional Visualization | 3,191 | 1,878 |
| Automotive | 2,349 | 1,694 |
| OEM and Other | 619 | 389 |
| **Total revenue** | **$215,938** | **$130,497** |

## 1.4 两张表的关系：只能对照，不能相加

把 1.2 和 1.3 放在一起看，有三个事实（都可由上面的原文表格直接验证）：

1. **合计完全相同**：两张表的 Total revenue 都是 $215,938M。它们切的是同一笔总收入，只是切法不同。
2. **近似值不相等**：Compute & Networking 分部是 $193,479M，Data Center 终端市场是 $193,737M，数字很接近但**并不相等**，不能互相替代。原因看定义就明白：分部里含汽车平台、终端市场里 Data Center 只算数据中心；Graphics 分部 $22,459M 里含工作站图形，而终端市场把 Gaming（$16,042M）和 Professional Visualization（$3,191M）分开列。
3. **相加就是重复计算**：193,479 + 22,459 已经等于总收入；16,042 + 3,191 + 2,349 + … 也等于同一个总收入。把两张表的行加在一起，等于把每一美元收入算了两遍。

📌 这就是 Week_01 任务里那句警告的含义：**“两种分类不同，不能加总两张分类表。”** 下午做 Excel 时，`Segments` 表只录分部口径；验证标准只有一个——分部合计必须等于合并收入 $215,938M。终端市场口径如要用，另建一张表，不要混行。

---

# Part 2｜Item 7 MD&A：管理层如何解释分部收入的变化

> 读法提示：MD&A 是管理层用自己的话解释「为什么变」。下面 3 段紧跟在分部表之后（印刷页 40），是简报「财务表现 / 收入结构」部分可以直接引用的解释性原文。

## 2.1 Compute & Networking 为什么增长

> **Compute & Networking revenue** – The year over year increase was driven by the major platform shifts – **accelerated computing and AI**. Revenue from Data Center computing grew 59% driven by demand for our **Blackwell** computing platform. Revenue from Data Center networking grew 142% driven by the introduction and continued ramp of **NVLink** compute fabric for GB200 and GB300 systems and the growth of Ethernet and InfiniBand platforms.

**计算与网络分部收入**——同比增长由重大的平台转移所驱动，即**加速计算与 AI**。数据中心计算收入增长 59%，由对我们 **Blackwell** 计算平台的需求驱动。数据中心网络收入增长 142%，由面向 GB200 和 GB300 系统的 **NVLink** 计算织构的推出与持续爬坡，以及以太网与 InfiniBand 平台的增长驱动。

## 2.2 Graphics 为什么增长

> **Graphics revenue** – The year over year increase was driven by sales of our **Blackwell architecture**.

**图形分部收入**——同比增长由我们 **Blackwell 架构**产品的销售驱动。

📌 对照着读：两个分部的增长，管理层给的原因都指向同一个新平台周期（Blackwell）。这是**事实（管理层的归因）**；「英伟达的增长高度依赖单一产品周期」则是你的**推论**，简报里要分开写。

## 2.3 分部经营利润与 H20 的 45 亿美元费用

> **Reportable segment operating income** – The year over year increase in Compute & Networking segment operating income was driven by growth in revenue, partially offset by a **$4.5 billion charge** associated with **H20 excess inventory and purchase obligations** in the first quarter of fiscal year 2026. The year over year increase in Graphics segment operating income was driven by the growth in revenue.

**报告分部经营利润**——计算与网络分部经营利润的同比增长由收入增长驱动，但被 2026 财年第一季度一笔与 **H20 过剩库存和采购义务（excess inventory and purchase obligations）**相关的 **45 亿美元费用（$4.5 billion charge）**部分抵消。图形分部经营利润的同比增长由收入增长驱动。

📌 这笔 45 亿美元是理解 FY2026 毛利率下降的关键之一，也是 Part 3 风险 4（出口管制）落到报表上的实证：先在 Part 2 记下「发生了什么」，再到 Item 1A 看「为什么会发生、还会不会再发生」。

---

# Part 3｜Item 1A 风险因素精选：简报「两项主要风险」的候选池

> Item 1A 开头先给了一页 Risk Factors Summary（风险因素摘要，印刷页 12–13），把全部风险按四组列成清单：行业与市场、需求/供应/制造、全球经营、监管/法律/股票等。挑风险时先看摘要定方向，再去正文找可引用的句子。下面 4 条按与本周简报的相关性排序。

## 风险 1｜竞争：对手更便宜、更强，而且客户自己也在造芯片

原文标题（印刷页 14）：

> **Competition could adversely impact our market share and financial results.**

**竞争可能对我们的市场份额和财务业绩产生不利影响。**

> Our competitors' products, services and technologies… may be cheaper or provide better functionality or features than ours, which has resulted and may in the future result in lower-than-expected selling prices or demand for our products.

我们竞争对手的产品、服务与技术……可能比我们的更便宜，或提供更好的功能或特性，这已经并可能在未来导致我们产品的售价或需求低于预期。

> Some of our customers have in-house expertise and internal development capabilities similar to some of ours and can use or develop their own solutions to replace those we are providing.

我们的一些客户拥有与我们部分能力相似的内部专长和内部开发能力，可以使用或开发他们自己的解决方案，来替代我们所提供的产品。

**简报怎么引**：事实层引第二句——「部分客户具备自研替代方案的能力」是公司自己披露的；推论层再写「因此大客户自研芯片是英伟达中长期最值得跟踪的风险」——这是你的判断，须标明是推论，并给出验证方法（如跟踪云厂商自研芯片的部署规模）。

## 风险 2｜供应链：依赖第三方制造，供应商数量有限且地域集中

原文标题（印刷页 17）：

> **Dependency on third-party suppliers and their technology to manufacture, assemble, test, or package our products reduces our control over product quantity and quality, manufacturing yields, and product delivery schedules and could harm our business.**

**对第三方供应商及其制造、组装、测试或封装我们产品的技术的依赖，削弱了我们对产品数量与质量、制造良率和产品交付进度的控制，并可能损害我们的业务。**

> We depend on **foundries** to manufacture our semiconductor wafers using their fabrication equipment and techniques. We do not assemble, test, or package our products, but instead contract with independent subcontractors.

我们依赖**代工厂（foundries）**使用其制造设备与技术来生产我们的半导体晶圆。我们不自行组装、测试或封装产品，而是与独立分包商签约完成。

该条列出的风险清单中，与「集中」直接相关的一项（印刷页 17）：

> **limited number and geographic concentration** of global suppliers, foundries, contract manufacturers, assembly and test providers and memory manufacturers;

全球供应商、代工厂、合同制造商、组装与测试服务商和存储器制造商**数量有限且地域集中（limited number and geographic concentration）**；

**简报怎么引**：与 Day 003 的 Item 1 事实（fabless、供应链主要集中在亚洲）拼成完整的「事实链」：模式是事实（Item 1）、风险是公司自述（Item 1A）。不要写成「台积电停产英伟达就完了」这类原文没有的极端推论；要写后果，先引标题里公司自己的措辞——控制力下降、良率与交付不受控。

## 风险 3｜客户集中：两个直接客户占了总收入的 36%

原文标题（印刷页 23）：

> We receive a significant amount of our revenue from a **limited number of partners and distributors** and we have a **concentration of sales** to customers who purchase directly or indirectly from us, and our revenue could be adversely affected if we lose or are prevented from selling to any of these customers.

我们有相当大一部分收入来自**数量有限的合作伙伴与分销商（limited number of partners and distributors）**，我们对直接或间接从我们这里购买的客户存在**销售集中（concentration of sales）**；如果我们失去任何这些客户，或被阻止向其销售，我们的收入可能受到不利影响。

支撑这一条的数字，在 Item 7 的 Concentration of Revenue 和附注 Note 16 中各出现一次（印刷页 40–41、78）：

> For fiscal year 2026, sales to **one direct customer represented 22% of total revenue** and sales to **another direct customer represented 14% of total revenue**, all of which were primarily attributable to the Compute & Networking segment.

2026 财年，对**一个直接客户的销售占总收入的 22%**，对**另一个直接客户的销售占总收入的 14%**，且这些销售主要归属于计算与网络分部。

同一条风险在正文中还提醒（印刷页 23，摘要表述，非逐字原文）：多数销售以采购订单（purchase order）方式进行，客户通常可以很少提前通知、无罚金地取消、更改或延迟采购承诺；间接客户中，有的单个客户估计占收入 10% 以上。

**简报怎么引**：这是四条里最容易写好的一条，因为有原文数字：事实 = 「22% + 14%，主要来自 Compute & Networking 分部」；推论 = 「收入对少数大客户的议价与资本开支节奏敏感」。注意：原文没有披露这两个客户是谁，**不要猜名字写进简报**。

## 风险 4｜出口管制与 AI 监管：H20 的教训与中国数据中心市场

所属组别标题（印刷页 24）：

> **We are subject to complex laws, rules, regulations, and political and other actions, including restrictions on the export of our products, which may adversely impact our business.**

**我们受制于复杂的法律、规则、法规以及政治和其他行动，包括对我们产品出口的限制，这些可能对我们的业务产生不利影响。**

已经实际发生的损失（印刷页 26）：

> In April 2025, the USG informed us that it requires a license for export to China (including Hong Kong and Macau) and D:5 countries, or to companies headquartered or with an ultimate parent therein, of our **H20** integrated circuits… As a result of these requirements, we incurred a **$4.5 billion charge** in the first quarter of fiscal year 2026 associated with H20 for **excess inventory and purchase obligations**, as the demand for H20 products diminished.

2025 年 4 月，美国政府（USG）通知我们，向中国（包括香港和澳门）和 D:5 国家、或总部（或最终母公司）位于其中的公司出口我们的 **H20** 集成电路需要许可证……由于这些要求，我们在 2026 财年第一季度确认了一笔与 H20 **过剩库存和采购义务**相关的 **45 亿美元费用**，原因是 H20 产品的需求萎缩。

公司对中国市场的判断（印刷页 26）：

> Under the current rules and geopolitical landscape, we are unable to create and deliver a competitive product for China's data center market that receives approval from both the USG and the Chinese government. As of the end of fiscal year 2026, we were **effectively foreclosed** from competing in China's data center computing/compute market…

在当前规则与地缘政治格局下，我们无法打造并交付一款能同时获得美国政府与中国政府批准的、面向中国数据中心市场的有竞争力产品。截至 2026 财年末，我们实际上已被**排除（effectively foreclosed）**在中国数据中心计算市场之外……

**简报怎么引**：这条风险的写法要点是「已发生」与「可能再发生」分开：45 亿美元费用是已发生的事实（且与 Part 2 的 MD&A 互相印证）；「管制范围可能扩大到更多产品与地区」是公司提示的未来风险。引用时注明它属于 Item 1A 的「监管、法律」组，不要与风险 2 的供应链风险混为一谈——一个是「造不出来」，一个是「卖不出去」。

📌 四条风险的取舍建议：简报只写两项主要风险。优先组合是**风险 3（客户集中，有硬数字）+ 风险 4（出口管制，有已发生的损失）**；风险 1、2 在 Day 003 已经打过基础，可各用一句话在简报中带过并注明出处。

---

# 术语表 Glossary（Day 006 新增）

| 英文 | 中文 | 一句话理解 |
|---|---|---|
| reportable segment | 报告分部 | 公司按内部管理口径对外报告的分部，英伟达只有 2 个 |
| operating segment | 经营分部 | CODM 定期审阅其业绩的业务单元 |
| CODM (chief operating decision maker) | 首席运营决策者 | 决定资源分配的人，英伟达是 CEO 本人 |
| segment revenue / segment operating income | 分部收入 / 分部经营利润 | 判断分部表现的两个核心指标 |
| end market | 终端市场 | 按产品最终用在哪切分：数据中心、游戏等 |
| specialized markets | 专业市场 | 附注里对终端市场表的原文叫法 |
| MD&A (Management's Discussion and Analysis) | 管理层讨论与分析 | Item 7，管理层解释业绩变化的原因 |
| revenue concentration | 收入集中度 | 收入压在少数客户/市场上的程度 |
| direct / indirect customer | 直接 / 间接客户 | 直接向英伟达买 / 通过渠道间接买 |
| purchase order basis | 采购订单方式 | 无长期承诺，客户可改单、撤单 |
| export controls | 出口管制 | 政府限制特定产品/技术卖到特定地区 |
| export license | 出口许可证 | 受管制产品出口前要拿到的批准，H20 就栽在这 |
| USG (United States Government) | 美国政府 | 10-K 里出口管制语境下的常用缩写 |
| excess inventory and purchase obligations | 过剩库存与采购义务 | 需求突变后，卖不掉的库存 + 必须履约的采购承诺 |
| charge | （一次性）费用/减记 | 如 H20 的 $4.5 billion charge，直接压低利润 |
| foundry | 代工厂 | 替 fabless 公司生产晶圆，如台积电 |
| manufacturing lead time | 制造交付周期 | 从下单到出货的时间，英伟达曾超过 12 个月 |
| year over year (YoY) | 同比 | 与上年同期相比，MD&A 解释变化时的基本口径 |

---

# 读完自检与简报指引（对应 Day 006 后续任务）

## 1. Excel 自检（`Segments` 表录完后逐项打勾）

- [ ] 只录了分部口径：Compute & Networking 193,479、Graphics 22,459（FY2026，百万美元）
- [ ] 公式验证：两分部之和 = 215,938 = 合并收入；FY2025 同理 = 130,497
- [ ] 同比和占比都用公式算，不手填结果；占比的分母是总收入，不是某个分部
- [ ] 没有把终端市场的行（Gaming 16,042 等）混进分部表——如需终端市场口径，另建一页并注明来源是附注 Note 16（印刷页 79）

## 2. 研究简报结构提示（800–1200 字，`Week_01_NVDA_Brief.md`）

| 简报小节 | 今天的材料从哪来 |
|---|---|
| 研究范围与财年 | FY2026（截至 2026-01-25），样本为本 10-K |
| 商业模式、客户和价值链 | Day 003 的 Item 1 对照（平台战略、fabless、直接/间接客户） |
| 财务表现 | Day 004 的三表数据 + Part 2 的管理层归因（Blackwell 驱动） |
| 收入结构 | Part 1：分部口径为主，终端市场口径为辅，两者不得相加 |
| 两项主要风险 | Part 3 选两条，每条按「原文事实 → 我的推论」两段写 |
| 三项待验证问题 | 例：大客户自研芯片的替代进度；H20/H200 许可的后续变化；Blackwell 之后下一代平台的爬坡节奏 |
| 结论及来源 | 只下与证据等重的结论；每个数字后标 Item 与页码 |

## 3. 快速复述题

1. 用一句话说清 reportable segment 和 end market 的区别，并各举一个英伟达的例子。
2. 为什么 Compute & Networking（193,479）和 Data Center（193,737）数字接近却不能划等号？
3. MD&A 说两个分部的增长都由什么驱动？这对「增长可持续性」意味着什么（注意区分事实与推论）？
4. 四条精选风险中，哪一条已经造成了实际的财务损失？金额多少、出自哪一 Item？
5. 如果简报只能写两项主要风险，你选哪两条？说出你的取舍理由。
