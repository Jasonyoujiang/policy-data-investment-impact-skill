---
name: 政策与数据投资影响评价
description: Use when the user provides a macro policy, economic data release, central-bank decision, fiscal policy, inflation/growth/employment/credit/property/trade/commodity/currency data, or asks to analyze its impact on stocks, bonds, commodities, FX, A-shares, RMB assets, or a Markdown investment impact report. Triggers include 政策与数据投资影响评价, 宏观投资派, 大类资产影响, 股票债券商品外汇影响, 最新数据影响.
---

# 政策与数据投资影响评价

## Purpose

Use this skill to turn a macro policy or economic data point into a structured investment impact report. The report follows the macro-investing chain:

`数据/政策 -> 口径确认 -> 宏观含义 -> 传导机制 -> 股票/债券/商品/外汇影响 -> 机会与风险 -> 后续跟踪指标`

Always label dates, data period, source, assumptions, and uncertainty. This is investment research support, not investment advice.

## Required Reference

Read `references/macro_asset_framework.md` when the user asks for a full report, a saved Markdown file, or an unfamiliar data/policy type. For quick chat analysis, use the same structure without loading the full reference if the mapping is obvious.

## Workflow

1. **Confirm the data or policy**
   - If the user says “最新”, “刚刚”, “今天”, “昨天”, or gives a market-moving current datapoint, verify it with current sources.
   - Prefer official sources first: 国家统计局、央行、财政部、海关总署、发改委、交易所、央行/财政/统计部门原文。
   - If official source is not easily available, use reputable financial media and clearly mark the source.
   - Record exact release date, data period, headline number, prior value, consensus/expectation if available, and important subcomponents.

2. **Classify the macro variable**
   - Monetary policy: policy rate, reserve ratio, QE/QT, liquidity operations.
   - Fiscal policy: deficit, bond issuance, tax/subsidy, industrial policy.
   - Inflation: CPI, PPI, core inflation, wages, commodity-price shock.
   - Growth: GDP, PMI, industrial production, retail sales, fixed-asset investment.
   - Employment: jobs, unemployment, wages, participation.
   - Credit: social financing, loans, M1/M2, credit spreads, defaults.
   - Property/infrastructure: sales, prices, new starts, land, special bonds, projects.
   - Trade/FX: exports, imports, current account, capital flows, FX reserves, dollar cycle.
   - Commodities: oil, metals, gold, agriculture, inventory and supply shock.
   - Geopolitics/regulation: war, sanctions, tariffs, regulatory tightening/easing.

3. **Judge the macro regime**
   - Growth: improving / weakening / recessionary / recovering.
   - Inflation: rising / falling / sticky / deflationary.
   - Policy: easing / tightening / waiting / pivoting.
   - Credit: expanding / contracting / stress.
   - Risk appetite: improving / deteriorating / crowded / fragile.

4. **Decompose asset impact**
   - Stocks: total market, style, sectors, earnings, valuation, risk appetite.
   - Bonds: rates, yield curve, duration, credit spreads, government vs credit bonds.
   - Commodities: demand, supply, inventories, inflation premium, dollar effect.
   - FX: interest-rate differential, growth differential, current account, capital flows, dollar cycle.

5. **Separate first-order and second-order effects**
   - First-order: direct beneficiaries and losers.
   - Second-order: policy reaction, inflation reaction, earnings revision, capital flow, positioning.
   - Note cases where a “good data point” can be bad for markets because it reduces easing expectations or raises rate pressure.

6. **Produce the report**
   - If the user asks to save a file, save Markdown in the current workspace unless they specify another path.
   - Use a concise Chinese report by default.
   - Include source links when web/current data was used.

## Report Template

```markdown
# 政策与数据投资影响评价：<主题>

## 1. 数据/政策摘要

| 项目 | 内容 |
|---|---|
| 发布时间 |  |
| 数据期间 |  |
| 发布机构/来源 |  |
| 核心数据 |  |
| 前值/预期 |  |
| 关键分项 |  |

## 2. 宏观含义

- 增长：
- 通胀：
- 政策：
- 信用/流动性：
- 风险偏好：

## 3. 传导机制

`<数据或政策变化> -> <增长/通胀/政策/信用变化> -> <盈利/利率/汇率/商品供需变化> -> <资产价格影响>`

## 4. 大类资产影响

| 资产 | 方向 | 影响强度 | 核心逻辑 | 主要受益/受损方向 |
|---|---|---:|---|---|
| 股票 | 利好/利空/结构性 | 1-5 |  |  |
| 债券 | 利好/利空/中性 | 1-5 |  |  |
| 商品 | 利好/利空/结构性 | 1-5 |  |  |
| 外汇 | 利好/利空/中性 | 1-5 |  |  |

## 5. 股票市场拆解

| 方向 | 影响 |
|---|---|
| 总体市场 |  |
| 风格 | 成长/价值/周期/防御/高股息 |
| 行业 |  |
| 需要回避 |  |

## 6. 债券市场拆解

| 方向 | 影响 |
|---|---|
| 利率债 |  |
| 信用债 |  |
| 久期 |  |
| 收益率曲线 |  |

## 7. 商品市场拆解

| 品类 | 影响 |
|---|---|
| 能源 |  |
| 工业金属 |  |
| 黑色系 |  |
| 黄金 |  |
| 农产品 |  |

## 8. 外汇与跨境资金

- 本币影响：
- 美元周期：
- 外资流入/流出：
- 商品货币/避险货币：

## 9. 投资结论

- 一句话判断：
- 直接受益：
- 间接受益：
- 主要风险：
- 需要继续跟踪：

## 10. 免责声明

本报告为宏观研究框架下的资产影响分析，不构成投资建议。
```

## Output Rules

- Use exact dates, especially for “今天/昨天/最新”.
- Distinguish data direction from market expectation. A strong number is not automatically bullish if it tightens policy expectations.
- Distinguish structural impact from broad macro impact.
- For China data, explicitly separate A股、人民币债券、商品链、人民币汇率.
- For US data, explicitly separate美股、美债、美元、黄金、新兴市场影响.
- When data is preliminary, revised, seasonal, or base-effect-heavy, state it.
- If no expectation/consensus is available, say “未取得一致预期数据”.

