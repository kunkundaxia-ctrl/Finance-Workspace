# Day 002 中英文对照阅读｜股票、股价、市值

> 对应任务：Finance-Workspace / Week 01 / Day 002（教材 30 分钟 + 真实资料 25 分钟）
> 研究问题：股价高低和公司大小是一回事吗？市值到底在量什么？
>
> **怎么读这份文件**
> 1. 先只读中文，5 分钟建立框架；
> 2. 再读英文原文，重点看加粗的专业术语，不必逐词查字典；
> 3. 读完试着用中文复述：普通股和优先股的区别、市值公式、公司制为什么能大规模融资。
>
> **来源与许可**
> - U.S. SEC Investor.gov, *Stocks*（美国政府公开资料）
>   - https://www.investor.gov/introduction-investing/investing-basics/investment-products/stocks
> - U.S. SEC Investor.gov, *Market Capitalization* 术语表
>   - https://www.investor.gov/introduction-investing/investing-basics/glossary/market-capitalization
> - OpenStax, *Principles of Finance*, 2.1 Business Structures（CC BY 4.0，可翻译、改编，保留出处；本文件只收其中 corporation 段落，另加一小段导读对照）
>   - https://openstax.org/books/principles-finance/pages/2-1-business-structures
>
> 说明：Part 1、Part 2、Part 3 为指定范围的逐段对照；Investor.gov 页面中「如何买卖股票、费用、防欺诈」等操作性内容不在 Day 002 的学习目标内，本文件未收录，需要时直接看原文链接。Part 4 是在 NVIDIA 10-K 封面找数据的定位指引，不含具体数字——数字以你打开的年报封面为准。

---

# Part 1｜Investor.gov: Stocks 股票

## What are stocks? 什么是股票？

> **Stocks** are a type of security that gives stockholders a **share of ownership** in a company. Stocks also are called "**equities**." Investors buy stocks for various reasons. Here are some of them:
> - **Capital appreciation**, which occurs when a stock rises in price
> - **Dividend payments**, which come when the company distributes some of its earnings to stockholders
> - Ability to **vote shares** and influence the company

**股票（stocks）**是一种证券，它给予股东（stockholders）一家公司的**一份所有权（share of ownership）**。股票也叫“**权益（equities）**”。投资者买股票有各种原因，例如：
- **资本增值（capital appreciation）**，即股价上涨带来的收益；
- **股利支付（dividend payments）**，即公司把一部分盈利分配给股东；
- **投票权（vote shares）**，可以影响公司。

> Companies issue stock to get money for various things, which may include:
> - Paying off debt
> - Launching new products
> - Expanding into new markets or regions
> - Enlarging facilities or building new ones

公司发行股票来筹钱，用途可能包括：偿还债务、推出新产品、扩张到新的市场或地区、扩建厂房或新建厂房。

📌 呼应 Day 001：这就是一级市场——公司发新股，钱进入公司。

## What kinds of stocks are there? 股票有哪些种类？

> There are two main kinds of stocks, **common stock** and **preferred stock**.
>
> **Common** stock entitles owners to vote at shareholder meetings and receive dividends.
>
> **Preferred** stockholders usually don't have voting rights but they receive dividend payments before common stockholders do, and have priority over common stockholders if the company goes bankrupt and its assets are **liquidated**.

股票主要有两种：**普通股（common stock）**和**优先股（preferred stock）**。

**普通股**赋予所有者在股东大会上投票并获得股利的权利。

**优先股**股东通常没有投票权，但他们比普通股股东先拿到股利；如果公司破产、资产被**清算（liquidated）**，优先股股东也比普通股股东优先受偿。

> Common and preferred stocks may fall into one or more of the following categories:
> - **Growth stocks** have earnings growing at a faster rate than the market average. They rarely pay dividends and investors buy them in the hope of capital appreciation. A start-up technology company is likely to be a growth stock.
> - **Income stocks** pay dividends consistently. Investors buy them for the income they generate. An established utility company is likely to be an income stock.
> - **Value stocks** have a low **price-to-earnings (PE) ratio**, meaning they are cheaper to buy than stocks with a higher PE. Value stocks may be growth or income stocks, and their low PE ratio may reflect the fact that they have fallen out of favor with investors for some reason. People buy value stocks in the hope that the market has overreacted and that the stock's price will rebound.
> - **Blue-chip stocks** are shares in large, well-known companies with a solid history of growth. They generally pay dividends.

普通股和优先股还可以归入以下一类或多类：
- **成长股（growth stocks）**：盈利增长速度快于市场平均水平，很少分红，投资者买它们是希望获得资本增值。初创科技公司很可能就是成长股。
- **收益股（income stocks）**：持续支付股利，投资者买它们是为了获得股利收入。成熟的公用事业公司很可能是收益股。
- **价值股（value stocks）**：**市盈率（price-to-earnings ratio, PE）**较低，也就是说买起来比高市盈率的股票便宜。价值股可能是成长股或收益股，低市盈率可能反映了它们因某种原因失宠于投资者。人们买价值股，是希望市场反应过度了、股价会反弹。
- **蓝筹股（blue-chip stocks）**：大型知名公司的股票，有稳健的增长历史，一般会分红。

> Another way to categorize stocks is by the size of the company, as shown in its **market capitalization**. There are **large-cap**, **mid-cap**, and **small-cap** stocks. Shares in very small companies are sometimes called "**microcap**" stocks. The very lowest priced stocks are known as "**penny stocks**." These companies may have little or no earnings. Penny stocks do not pay dividends and are highly speculative.

另一种分类方法是按公司规模，也就是按**市值（market capitalization）**划分：**大盘股（large-cap）**、**中盘股（mid-cap）**和**小盘股（small-cap）**。非常小公司的股票有时叫“**微盘股（microcap）**”。价格最低的股票被称为“**仙股（penny stocks）**”，这些公司可能几乎没有盈利。仙股不分红，投机性极强。

## What are the benefits and risks of stocks? 股票的收益与风险

> Stocks offer investors the greatest potential for growth (capital appreciation) over the long haul. Investors willing to stick with stocks over long periods of time, say 15 years, generally have been rewarded with strong, positive returns.
>
> But stock prices move down as well as up. There's no guarantee that the company whose stock you hold will grow and do well, so you can lose money you invest in stocks.

长期来看，股票给投资者提供了最大的增长（资本增值）潜力。愿意长期持有股票的投资者，比如持有 15 年，通常都获得了强劲的正回报。

但股价有涨也有跌。你持有的公司不保证一定会成长、做得好，所以投资股票可能会亏钱。

> If a company goes bankrupt and its assets are liquidated, common stockholders are the last in line to share in the proceeds. The company's bondholders will be paid first, then holders of preferred stock. If you are a common stockholder, you get whatever is left, which may be nothing.

如果公司破产、资产被清算，普通股股东是最后分钱的人。先还债券持有人（bondholders），再还优先股股东。普通股股东只能拿剩下的，**可能什么都拿不到**。

> Even when companies aren't in danger of failing, their stock price may fluctuate up or down. Large company stocks as a group, for example, have lost money on average about one out of every three years. If you have to sell shares on a day when the stock price is below the price you paid for the shares, you will lose money on the sale.

即使公司没有倒闭的危险，股价也可能上下波动。例如，大公司股票整体来看，平均大约每三年就有一年是亏损的。如果不得不在股价低于买入价的那天卖出，你就会亏钱。

> Market fluctuations can be unnerving to some investors. A stock's price can be affected by factors inside the company, such as a faulty product, or by events the company has no control over, such as political or market events.

市场波动会让一些投资者不安。股价可能受公司内部因素影响，比如产品有缺陷，也可能受公司无法控制的事件影响，比如政治或市场事件。

> The risks of stock holdings can be offset in part by investing in a number of different stocks. Investing in other kinds of assets that are not stocks, such as bonds, is another way to offset some of the risks of owning stocks.

持有股票的风险，可以通过投资多只不同的股票来部分抵消。投资债券等非股票类资产，也是抵消一部分持股风险的方法。

📌 记住清偿顺序：**债券持有人 → 优先股股东 → 普通股股东**。普通股权利最大（投票），但破产时排最后。

---

# Part 2｜Market Capitalization 市值

## 定义（Investor.gov 术语表，逐字对照）

> **Market capitalization** is the value of a corporation determined by multiplying the current public market price of one share of the corporation by the number of total **outstanding shares**.

**市值（market capitalization）**是一家公司的价值，等于该公司一股股票当前的公开市场价格，乘以**在外流通股总数（total outstanding shares）**。

## 公式

> **市值 = 股价 × 在外股数（shares outstanding）**
>
> Market capitalization = current share price × total shares outstanding

📌 三个容易错的点：
1. **股价高 ≠ 公司大。** 100 美元 × 1 亿股 = 100 亿美元；20 美元 × 10 亿股 = 200 亿美元。后者股价低，公司反而更大。
2. **市值 ≠ 现金余额，也 ≠ 营业收入。** 市值是市场给全部股权的定价；现金在资产负债表上，收入在利润表上，是三个不同的数。
3. **分拆不改变市值。** 1 拆 2 后，股价减半、股数翻倍，相乘的结果不变（忽略市场波动）。

---

# Part 3｜OpenStax 2.1: Corporations 公司制企业

> Day 002 只要求读 2.1 中 corporation 段落。下面先用一小段导读说明为什么本章聚焦公司制，再逐段对照 corporation 部分。

## 导读：为什么聚焦公司制？

> The vast majority of businesses take the form of a proprietorship. However, based on the total dollar value of combined sales, more than 80 percent of all business in the United States is conducted by a corporation. Because corporations engage in the most business, and because most successful businesses eventually convert into corporations, we will focus on corporations in this chapter.

绝大多数企业采取独资企业（proprietorship）的形式。但按销售额总金额算，美国 80% 以上的商业活动是由公司（corporation）完成的。因为公司从事的商业活动最多，而且大多数成功的企业最终都会转为公司制，所以本章聚焦公司制。

## Corporations 公司制

> The most common type of organizational structure for larger businesses is the corporation. A **corporation** is a legal business entity that is created under the laws of a state. This entity operates separately and distinctly from its owners and managers. It is the **separation** of the corporate entity from its owners and managers that **limits stockholders' losses to the amount they originally invest** in the firm. In other words, a corporation can lose all of its money and go bankrupt, but its owners will only lose the funds that they originally invested in the company.

大型企业最常见的组织形式是公司制。**公司（corporation）**是根据州法律设立的**法律实体（legal business entity）**。这个实体与它的所有者和管理者分开、独立运作。正是公司实体与所有者和管理者的这种**分离（separation）**，把股东的损失**限制在他们最初投入的金额之内**。换句话说，公司可以赔光所有的钱、破产，但它的所有者最多只会损失当初投入公司的资金。

📌 这就是**有限责任（limited liability）**：股东最坏的情况是投进去的钱归零，不会再被追索个人财产。这是独资企业和合伙企业没有的。

> Unlike other forms of organization, corporations have **unlimited lives** as business entities. It is far easier to transfer shares of stock in a corporation than it is to transfer one's interest in an unincorporated business. These factors make it much easier for corporations to **raise the capital** necessary to operate large businesses. Many companies, such as Microsoft and Hewlett-Packard, originally began as proprietorships or partnerships, but at some point, they found it more advantageous to adopt a corporate form of organization as they grew in size and complexity.

与其他组织形式不同，公司作为商业实体拥有**无限存续期（unlimited lives）**。转让一家公司的股票，远比转让非公司制企业中的权益容易得多。这些因素让公司更容易**筹集（raise）经营大型企业所需的资本**。许多公司，如微软和惠普，最初是独资企业或合伙企业，但在规模和复杂程度增长到某个阶段后，发现采用公司制更有利。

> An important disadvantage to corporations is income taxes. The earnings of most corporations in the United States are subject to something referred to as **double taxation**. First, the corporation's earnings are taxed; then, when its after-tax earnings are paid out as dividend income to shareholders (stockholders), those earnings are taxed again as personal income.

公司制的一个重要缺点是所得税。美国大多数公司的盈利要面临所谓**双重征税（double taxation）**。首先，公司的盈利要缴税；然后，当税后盈利以股利形式分配给股东时，这些盈利又要作为个人收入再缴一次税。

> It is important to note that after recognizing this problem of double taxation, Congress created the **S corporation**, designed to aid small businesses in this area. S corporations are taxed as if they were proprietorships or partnerships and are exempt from corporate income tax. In order to qualify for S corporation status, a company can have no more than 100 stockholders. Thus, this corporate form is useful for relatively small, privately owned firms but precludes larger, more diverse organizations. A larger corporation is often referred to as a **C corporation**.

值得注意的是，国会意识到双重征税问题后，设立了 **S 公司（S corporation）**，以帮助小企业。S 公司像独资企业或合伙企业一样纳税，免缴公司所得税。要获得 S 公司资格，一家公司最多只能有 100 名股东。因此，这种公司形式适用于相对较小的私人企业，但不适合更大、更多元的组织。较大的公司通常被称为 **C 公司（C corporation）**。

📌 对照 NVIDIA：NVIDIA 是在美国上市的大型 C 公司，适用双重征税的讨论框架；它发行的普通股就是你在 10-K 封面上要找的那一类股票。

---

# Part 4｜在 NVIDIA 10-K 封面找数据：定位指引

> Day 002 的资料任务不是读完整份 10-K，而是**定位**。按下面顺序找，不要凭记忆填数。

1. 打开 NVIDIA FY2026 10-K（财年截至 2026-01-25）：
   https://www.sec.gov/Archives/edgar/data/1045810/000104581026000021/nvda-20260125.htm
2. 在**封面（cover page）**找三样东西，并抄下原文和对应日期：
   - 交易代码（trading symbol）与上市交易所；
   - 普通股的类别（class of common stock）；
   - 截至某一具体日期的**在外股数（shares outstanding）**——注意这个日期通常不是财年截止日，而是封面注明的一个临近日期。
3. **区分两个股数，不要混用：**
   - **Shares outstanding（在外股数）**：某一时点上已发行且在外流通的股数，用于算市值（市值 = 股价 × 在外股数）。
   - **Weighted-average shares（加权平均股数）**：计算每股收益（EPS）时用的平均股数，出现在利润表或附注中。Day 002 暂不必会算 EPS，只需知道它和在外股数是两个不同的数。

📌 做练习 Q1–Q2 时，股价 × 在外股数用的是第一种；在 10-K 里看到 EPS 相关股数时，先停一下，确认它是不是加权平均数。

---

# 术语表 Glossary（Day 002 新增）

| 英文 | 中文 | 一句话理解 |
|---|---|---|
| common stock | 普通股 | 有投票权，破产清偿排最后 |
| preferred stock | 优先股 | 无投票权，但股利和清偿优先 |
| share of ownership | 一份所有权 | 买股票 = 拥有一小部分公司 |
| capital appreciation | 资本增值 | 股价上涨带来的收益 |
| dividend | 股利 | 公司分给股东的一部分盈利 |
| liquidation | 清算 | 公司破产后变卖资产还债 |
| bondholder | 债券持有人 | 借钱给公司的人，清偿排最前 |
| growth / income / value / blue-chip stock | 成长股 / 收益股 / 价值股 / 蓝筹股 | 按盈利、分红、估值、规模分类 |
| large-cap / mid-cap / small-cap | 大盘 / 中盘 / 小盘股 | 按市值划分的公司规模 |
| market capitalization | 市值 | 股价 × 在外股数 |
| shares outstanding | 在外股数 | 已发行且在外流通的股数 |
| weighted-average shares | 加权平均股数 | 算 EPS 用的平均股数，别和在外股数混用 |
| corporation | 公司（公司制企业） | 独立法律实体，股东有限责任 |
| limited liability | 有限责任 | 股东最多损失投入的钱 |
| unlimited life | 无限存续期 | 公司不随股东去世而终结 |
| double taxation | 双重征税 | 公司盈利缴税，分红到个人再缴税 |
| S corporation / C corporation | S 公司 / C 公司 | 小公司免公司所得税 / 大公司常规公司制 |
| transferability | 可转让性 | 股票比非公司制权益更容易转手 |

---

# 读完自检（对应 Day 002 练习，先自己答）

1. A 公司股价 20 美元、在外股数 10 亿，B 公司股价 100 美元、在外股数 1 亿，哪家公司市值更大？大多少？
2. A 公司按 1 拆 2 分拆，其他条件不变，理论股价、股数和市值各变成多少？
3. 市值是否等于企业现金余额或营业收入？为什么不是？（提示：市值是市场定价，现金和收入分别是资产负债表和利润表上的数）
4. 普通股股东在公司破产清算时为什么排在最后？优先股和债券持有人又排在哪里？
5. 公司制相比独资企业和合伙企业，最关键的两个优势是什么？（提示：有限责任 + 更容易大规模融资）
