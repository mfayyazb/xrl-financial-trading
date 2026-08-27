# Literature Report for TOC Design

**Status: PARTIAL.** This is an evidence-led synthesis of the supplied PDFs, earlier triage, and direct verification of the six papers placed in `01_Core_XRL_Trading`. It is sufficient to design a defensible Table of Contents, but final citations and venue checks remain necessary for the two unverified recent manuscripts.

## 1. Project Scope

The seminar concerns **Explainable Reinforcement Learning for Algorithmic Trading Decisions in Financial Markets**. â€œTrading decisionâ€ means an agentâ€™s Buy/Sell/Hold, Long/Short, entry/exit, position-sizing, order-execution or market-making action. A genuine RL study must make its agent, environment, state, action, reward, policy/Q-function and interaction/training process identifiable.

The core excludes portfolio management, portfolio construction, allocation, rebalancing and wealth allocation when the primary output is a vector of asset weights. It also excludes forecasting-only models: a CNN/LSTM/attention price prediction becomes relevant only as an input to a verified RL trading agent, not as RL evidence itself. Pure XAI in finance and general XRL remain valuable methodological background, not direct evidence for trading XRL.

## 2. High-Level Literature Map

| Role in report | Evidence set | Purpose |
|---|---|---|
| Direct trading XRL | SHAP Stock Trading; DQN Interpretability for ETF Trading; Crypto DRL-XAI; Bridging the Gap | Empirical cases where explanation is attached to an actual trading agent |
| DRL trading without strong explanation | Deep Direct RL; Ensemble Stock Trading; Node2Vec-RL; FinRL | Establishes that RL trading is broader/more mature than XRL trading |
| Risk, reward and evaluation | DeepScalper; PRUDEX-Compass; FinRL/FinRL-Meta | Costs, drawdown, reward design, reproducibility and evaluation cautions |
| XRL method background | CAPS; reward decomposition; temporal decomposition; trajectories; causal and contrastive XRL; policy summaries | Vocabulary and methods missing from direct trading studies |
| Surveys/reviews | RL in Financial Markets; Recent Advances in RL in Finance; Critical DRL Trading Survey; XRL systematic reviews | Motivation, coverage, terminology and source discovery |
| Boundary/exclude | AlphaStock and portfolio papers; forecasting-only and unclear reports | Defines scope without diluting it |

## 3. Direct Core Findings

The verified direct set contains four studies, with different explanation targets:

| Paper | Agent and decision | Explanation method | Precise target | Strength / caution |
|---|---|---|---|---|
| SHAP Stock Trading | DQN; Buy/Sell | SHAP | Input/time-window contributions to selected action Q-value | Direct local XRL; provenance missing |
| ETF DQN Interpretability | DQN; Buy/Hold/Sell | Dashboard, Q-value plots, heatmaps, synthetic states | State-to-action mapping, all action Q-values, training evolution | Strong action/Q-value locus; simple two-feature setting |
| Crypto DRL-XAI | DQN/A2C/PPO/DDPG; fractional trade/position | Saliency and Integrated Gradients | Input feature sensitivity of agent output | Richer features; thesis rather than peer review |
| Bridging the Gap | DDQN; Buy/Hold/Sell | SHAP logs | Feature contributions to action-specific Q-value | Risk-aware design; venue/reproducibility need verification |

The detailed cards are in [07_core_paper_cards.md](07_core_paper_cards.md). A fifth item, AlphaStock, is academically strong but is not direct core here because its portfolio generator outputs asset proportions. The narrative article â€œExplainable Reinforcement Learning for Trading Decisionsâ€ is background only because it does not establish a tested agent of its own.

## 4. Background Papers Summary

- **Deep Direct Reinforcement Learning for Financial Signal Representation and Trading (2016):** Real recurrent direct-RL trading; no XAI. Use to show that trading RL predates direct XRL and to introduce representation-learning agents.
- **Deep Reinforcement Learning for Automated Stock Trading: An Ensemble Strategy (2020):** PPO/A2C/DDPG trading baselines; no explanation. Use for standard DRL actor-critic and ensemble context.
- **Enhancing Risk-Adjusted Returns in Stock Trading: A Node2Vec-RL Approach (2024):** Trading RL with graph representation and risk-adjusted objective; no XAI. Use for risk/representation design rather than XRL claims.
- **DeepScalper (2022):** Risk-aware intraday futures RL with a branching dueling-Q design. Use to discuss reward, cost and fleeting-opportunity constraints; it exposes the gap between risk-aware control and risk-aware explanation.
- **FinRL (2021) and FinRL-Meta/dynamic environments (2024):** Platforms/environments, not direct XRL contributions. Use for MDP implementation, reproducibility and realistic frictions.
- **PRUDEX-Compass (2023):** Evaluation framework for financial RL. â€œExplainabilityâ€ is an evaluation dimension rather than a trade explanation method; use for quality criteria.
- **General XRL papers:** Use CAPS/policy summaries for policy-level explanation; reward decomposition for explaining reward components; temporal decomposition and trajectories for long-horizon consequences; causal/contrastive work for why/why-not and counterfactual concepts. None proves those methods in trading.

## 5. Survey and Review Sources

Trading/finance reviews should support the motivation, MDP setup, costs, non-stationarity, market making/execution context and search for newer sources. XRL surveys should support distinctions such as intrinsic versus post-hoc, local versus global, and explanation targets. Do not use either genre as empirical proof that a specific XRL method works in trading. The most useful local survey strands are: *Reinforcement Learning in Financial Markets* (financial realism), *Recent Advances in Reinforcement Learning in Finance* (execution and market-making coverage), *Deep Reinforcement Learning for Tradingâ€"A Critical Survey* (evaluation cautions), and the systematic/comparative XRL reviews (taxonomy and gaps).

## 6. Explanation Locus Analysis

The codes below are provisional analytic codes, not a final taxonomy.

| Paper | XAI/XRL method | What exactly is explained | Locus in RL | Local/global | Post-hoc/intrinsic | Evidence | Confidence |
|---|---|---|---|---|---|---|---|
| SHAP Stock Trading | SHAP | Historical features/days contributing to selected Buy/Sell Q-value | Input, temporal pattern, action Q-value | Local | Post-hoc | SHAP waterfall description | High |
| ETF DQN Interpretability | Q-value/action dashboard, heatmaps | Action choice/Q-values over observed and synthetic price-volume states; learning across episodes | State, action, Q-value, policy, trajectory | Both | Post-hoc | Methods and results sections | High |
| Crypto DRL-XAI | Saliency, Integrated Gradients | Input feature sensitivity of DRL decision/output | Input, temporal pattern | Mainly local | Post-hoc | Thesis methodology/results | High |
| Bridging the Gap | SHAP | Feature contributions to action-specific Q-value/trade | Input, action, Q-value, risk objective | Local plus aggregate | Post-hoc | Explicit per-trade SHAP logging | Medium |
| AlphaStock | Attention/sensitivity | Relative importance of history/cross-asset inputs for allocation strategy | Input/state/temporal pattern | Aggregate and local views | Intrinsic-like attention | KDD paper; action is allocation | High, out of scope |

Feature/state-level attribution is better represented than direct explanation of policy, reward, risk trade-offs or long-horizon trajectories. The ETF paper is the clearest local example of action/Q-value and behavioural explanation. None of the direct trading studies supplies a validated causal counterfactual explanation. Risk-aware rewards appear more often than explanations of why an agent accepted a particular risk.

## 7. Trading versus Portfolio Boundary

| Paper family | Is portfolio? | Why not direct core | Brief mention? | Decision |
|---|---:|---|---:|---|
| AlphaStock | Yes | Primary output is long/short asset proportions from a portfolio generator | Yes | Boundary example only |
| XPM / Explainable DRL Portfolio / Post-hoc portfolio policy / Portfolio construction XRL | Yes | Allocation or rebalancing weights are the action | Yes | One short boundary paragraph |
| MetaTrader / AlphaPortfolio / crypto Q-learning portfolio | Yes | Optimisation/selection of portfolio weights | Limited | Exclude from main narrative |
| Bridging the Gap | No, despite equal-weight evaluation | Agent output is individual Buy/Hold/Sell; weights aggregate evaluation | Yes | Conditional core/near-core |

## 8. Quality and Reliability Notes

The ETF paper and AlphaStock have identifiable published venues; the crypto study is a university thesis; SHAP Stock Trading lacks bibliographic metadata in its local copy; Bridging the Gap lacks verified venue metadata; and the Batbaatar paper is a conceptual/narrative article without its own empirical system. Claims for direct papers should be limited to what their supplied PDFs show. In particular, report explanation methods as *attributions or visualisations*, not causal justifications, unless a study explicitly tests causality/counterfactual fidelity. Require transaction costs, split protocol, walk-forward testing, robustness and human/trader validation before claiming practical deployability.

## 9. Coverage Map for Report Chapters

| Possible chapter/section | Supporting papers | Evidence strength | Note |
|---|---|---|---|
| Motivation and transparency | Direct XRL cases; XRL/finance surveys | Medium | Do not imply regulation is satisfied by attribution alone |
| Trading MDP and DRL | FinRL, Deep Direct RL, Ensemble, ETF DQN | Strong | State/action/reward must be concrete |
| XAI/XRL concepts | XRL surveys; SHAP/IG/attention background | Strong | Distinguish explanation target from method |
| XRL in stock trading | SHAP Stock, ETF DQN, Bridging | Medium | Bridging needs venue/reproducibility check |
| XRL in crypto trading | Crypto thesis | Medium | Single thesis; avoid generalisation |
| Visual/dashboard XRL | ETF DQN | Medium | One direct study in this set |
| Risk-aware trading and reward | DeepScalper, PRUDEX, Bridging | Medium | Risk-aware reward is not risk explanation |
| Execution/market making | Finance surveys | Weak locally | Present as a gap, not an established XRL subfield |
| Portfolio boundary | AlphaStock and portfolio papers | Strong | Keep concise |

## 10. Gaps and Research Position

The local corpus supports a cautious position: DRL trading methods and risk-aware reward designs are comparatively mature, while directly explained trading decisions are few and heterogeneous. Most explanations are post-hoc feature attributions; policy-level, reward-level and causal/counterfactual explanations are sparse or transferred from non-financial XRL research. Explanation quality is rarely evaluated for fidelity, stability, usefulness to traders, or effect on risk decisions. Studies largely use backtests; evidence for live deployment, execution quality, market impact and human validation is weak.

Promising future directions are: (1) action- and policy-level explanations that connect a trade to expected risk/return consequences; (2) causal/why-not explanations under market non-stationarity; (3) stability and fidelity tests for SHAP/gradient attributions; (4) explanation-aware evaluation alongside walk-forward, costs, slippage and market impact; (5) trader-facing dashboards and human studies; and (6) direct XRL for order execution and market making.

## 11. Inputs for Final Table of Contents

Do **not** treat this as a final TOC. The evidence supports a narrative moving from trading MDP and DRL, to XAI/XRL foundations, to four direct empirical cases, then to risk/evaluation limits and research gaps. A provisional structure is: (i) problem and scope; (ii) algorithmic trading MDP and XRL concepts; (iii) comparative review of stock, ETF and crypto direct cases, including the explanation-locus table; (iv) risk, evaluation, boundary and gaps. A short portfolio boundary is warranted, but portfolio management should not become a chapter. Execution/market making deserves a future-work subsection unless new direct XRL evidence is added.

