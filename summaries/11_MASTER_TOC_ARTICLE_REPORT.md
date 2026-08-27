# Master Literature Report for Table of Contents Design

## Status and Scope

- **Status:** PARTIAL - the local corpus has been classified and the six papers placed in the Core folder have been checked directly; bibliographic and reproducibility checks remain for two direct-XRL manuscripts.
- **Last updated:** 2026-08-26
- **Project title:** *Explainable Reinforcement Learning for Algorithmic Trading Decisions in Financial Markets*
- **Trading definition:** an RL agent's Buy/Sell/Hold, Long/Short, entry/exit, position-sizing, order-execution, or market-making decision.
- **Hard exclusions:** portfolio construction, allocation, rebalancing, and wealth allocation when the primary output is an asset-weight vector; forecasting-only systems; pure XAI with no verified RL trading agent.
- **Current processing stage:** Core evidence is fully extracted; the remaining corpus is classified from the earlier local triage and is mapped to report sections.
- **Processed papers:** 63 local PDF files, representing 54 unique items (9 duplicate copies in 5 groups). Six Core-folder PDFs have direct evidence cards.
- **Remaining papers:** manual publisher/DOI/year and reproducibility verification for *Explainable Reinforcement Learning on Financial Stock Trading using SHAP* and *Bridging the Gap*; manual review of the unclear/low-quality items before any citation.
- **Working core:** four direct or near-direct XRL trading studies: SHAP Stock Trading, ETF DQN Interpretability, Crypto DRL-XAI, and conditional-core *Bridging the Gap*.
- **Strict direct core:** three high-confidence direct empirical cases (SHAP Stock, ETF DQN, Crypto DRL-XAI). The difference is deliberate: the working core retains the useful risk-aware DDQN case while flagging its unverified provenance.

### Important warnings

1. Do not call SHAP, Integrated Gradients, saliency, or attention a causal explanation unless the cited paper tests causality/counterfactuals.
2. A risk-aware reward is not a risk explanation.
3. Backtest performance is not deployment evidence; costs, slippage, split protocol, walk-forward testing, market impact, and robustness must be checked.
4. AlphaStock is a high-quality RL paper but belongs to the **portfolio boundary** here because its primary output is investment proportions, not an individual trade action.
5. A title containing “explainable RL trading” is insufficient evidence: the risk-aware stock-trading PDF in the unclear folder does not clearly specify an RL agent/MDP/action/reward system in its body.

## Executive Summary

The usable local evidence supports a focused report, not a broad claim that XRL is already mature for all financial trading tasks. The corpus contains four working-core direct/near-direct examples. They cover stock Buy/Sell decisions explained with SHAP, an ETF DQN whose state-action/Q-value behaviour is visualised, cryptocurrency DRL decisions attributed with saliency and Integrated Gradients, and a conditional stock DDQN case using per-trade SHAP with risk-aware reward logic. The first three provide the strongest direct empirical basis; the fourth is retained cautiously pending metadata and reproducibility checks.

The report can be well supported in four areas: (1) trading as a sequential MDP and standard DRL agents; (2) the distinction between local/global and post-hoc/intrinsic XRL; (3) a comparison of what direct studies actually explain; and (4) risk, evaluation, and the portfolio boundary. DRL-only studies and finance surveys provide solid background for MDP formulation, financial frictions, algorithms, and evaluation. General XRL papers provide vocabulary and method alternatives - policy summaries, reward decomposition, temporal, contrastive, and causal explanations - but they do **not** demonstrate those methods in trading.

The evidence is weak for direct explainable order execution and market making, validated causal/counterfactual explanations, policy- or reward-level explanations in financial trading, and the human usefulness, fidelity, or stability of explanations. These are defensible gaps in the **local corpus**, rather than universal claims about all literature. The best narrative is therefore: DRL agents can make trading decisions, but direct XRL evidence is small and heterogeneous, dominated by post-hoc input attribution; the report compares explanation loci and identifies what is still needed for trustworthy trading use.

## Article Processing Order

| Order | Paper/family | Folder | Status | Recommended category | Confidence |
|---:|---|---|---|---|---|
| 1 | SHAP Stock Trading | 01_Core_XRL_Trading | Directly checked | Strong Core | High for content; low for provenance |
| 2 | ETF DQN Interpretability | 01_Core_XRL_Trading | Directly checked | Strong Core | High |
| 3 | Crypto DRL-XAI | 01_Core_XRL_Trading | Directly checked | Strong Core | High for content; thesis quality |
| 4 | Bridging the Gap | 01_Core_XRL_Trading | Directly checked | Conditional Core | Medium |
| 5 | AlphaStock | 01_Core_XRL_Trading | Directly checked | Portfolio Boundary | High |
| 6 | Batbaatar trading decisions | 01_Core_XRL_Trading | Directly checked | Background only | High |
| 7 | Finance and trading surveys | 00_Surveys | Triaged | Survey Support | Medium-High |
| 8 | DRL trading/platform papers | 02_DRL_Trading_Background | Triaged | Background | High |
| 9 | Risk/reward/evaluation papers | 03_Risk_Reward_Execution | Triaged | Risk-Reward Background | High |
| 10 | General XRL methods | 04_XRL_Methods_Background | Triaged | XRL Method Background | High |
| 11 | Portfolio and prosperity papers | 05_Out_of_Scope_Portfolio_Finance | Triaged | Portfolio Boundary / Exclude | High |
| 12 | Unclear and forecasting PDFs | 06_Unclear_Need_Review | Triaged | Need Manual Review / Exclude | High |

## Core Papers

### Article Card: Explainable Reinforcement Learning on Financial Stock Trading using SHAP

#### 1. Basic information

- **File name:** `Explainable Reinforcement Learning on Financial Stock Trading using SHAP.pdf`
- **Authors / year / venue:** not identifiable from the supplied local PDF. Treat as an unverified preprint until a DOI/publisher record is confirmed.
- **Type:** Unclear / likely manuscript
- **Current folder:** `01_Core_XRL_Trading`
- **Recommended category:** Strong Core
- **Confidence:** High for the described method; low for publication provenance.

#### 2. Practical summary

The paper trains a DQN for stock Buy/Sell decisions using 30-day OHLCV histories from SENSEX and DJIA stocks. It applies SHAP to the selected action's predicted Q-value (described as expected action reward) and presents local waterfall-style attributions. The practical contribution is a compact example of tracing which input variables and historical days pushed a particular Buy or Sell decision value upward or downward. It is direct XRL for a trade decision, but it is a narrow two-action example rather than evidence of a complete, deployable trading system.

#### 3. Relevance to this topic

- **Trading decision?** Yes: discrete Buy/Sell.
- **RL/DRL?** Yes: DQN/Q-learning with an identifiable state, actions, and Q-value objective.
- **XAI/XRL?** Yes: SHAP applied after training.
- **Portfolio?** No.
- **Forecasting-only?** No.
- **Final use decision:** include as the principal local-attribution stock case, while stating that its publication metadata is unverified.

#### 4. RL / DRL formulation

- **Agent / environment:** DQN trading agent interacting with historical stock-market data.
- **State/input:** rolling 30-day OHLCV window.
- **Action:** Buy or Sell; no explicit Hold is established.
- **Reward:** expected trading return/profit represented through the action Q-value.
- **Policy/Q-function:** DQN action-value function.
- **Algorithm:** DQN.
- **Training / evaluation:** Q-learning over SENSEX and DJIA data; the supplied version emphasises explanation consistency more than a full financial benchmarking protocol.

#### 5. XAI / XRL details

- **Method:** SHAP.
- **Explained object:** contribution of historical OHLCV inputs/days to the selected Buy/Sell action Q-value.
- **Target:** feature, state/time window, and action Q-value.
- **Local/global:** local decision instances.
- **Intrinsic/post-hoc:** post-hoc.
- **Specific/agnostic:** presented as model-agnostic.
- **Output:** SHAP waterfall plots.
- **Explanation-quality evaluation:** no fidelity, stability, or human/trader validation established.

#### 6. Main contribution

- Connects a concrete DQN Buy/Sell decision to local input and temporal attributions.
- Makes the explanation target explicit enough to distinguish action-value attribution from full-policy explanation.

#### 7. Limitations and warnings

- No explicit Hold action, transaction costs, slippage, risk controls, walk-forward protocol, or policy-level explanation were verified.
- SHAP attribution is not a causal market explanation.
- Venue/year/authors are not recoverable from the local PDF.

#### 8. How this paper should be used in the report

| Possible ToC section | Use this paper for what content? | Strength of support | Warning |
|---|---|---|---|
| Ch. 1 - motivation | Why a value-based Buy/Sell model needs an explanation layer | Medium | Do not claim practical trustworthiness |
| Ch. 2 - post-hoc XRL | Concrete SHAP/action-Q-value example | Strong | Explain attribution, not causality |
| Ch. 3 - stock XRL | Direct empirical stock case | Strong | Verify citation metadata |
| Ch. 3 - explanation locus | Local feature/time contribution to a Q-value | Strong | Not a global policy explanation |
| Ch. 4 - limitations | Missing realism and explanation evaluation | Strong | Corpus-specific critique |

#### 9. Key evidence

- **Methodology:** DQN is described with a 30-day OHLCV state and Buy/Sell action outputs.
- **XAI section / figures:** SHAP waterfall output attributes historical inputs to a chosen action's predicted value.
- **Results/conclusion:** the emphasis is interpretability consistency, not a comprehensive trading-performance claim.

### Article Card: Deep Q-Network Interpretability: Applications to ETF Trading

#### 1. Basic information

- **File name:** `Deep Q-Network Interpretability Applications to ETF Trading.pdf`
- **Title / authors:** *Deep Q-Network Interpretability: Applications to ETF Trading*, Yekelchik and Coriarty.
- **Year / source:** 2022, *International Journal of Artificial Intelligence and Machine Learning*, 2(1), 61-70; DOI: 10.51483/IJAIML.2.1.2022.61-70.
- **Type:** Article.
- **Current folder:** `01_Core_XRL_Trading`.
- **Recommended category:** Strong Core.
- **Confidence:** High.

#### 2. Practical summary

This study trains a DQN to trade the Vanguard S&P 500 ETF (VOO) using daily price and volume changes, then builds a visual interpretability infrastructure around the learned agent. It shows all action Q-values, state-action heatmaps, episode transitions, state deltas, and responses to synthetic states. Unlike feature-attribution studies, the dashboard explains what the agent would choose across a small state space and how its Buy/Hold/Sell behaviour evolves during training. Its main value is action/Q-value and policy-surface visibility, although the financial task is intentionally simple.

#### 3. Relevance to this topic

- **Trading decision?** Yes: daily Buy/Hold/Sell on an ETF.
- **RL/DRL?** Yes: DQN with epsilon-greedy training and out-of-sample testing.
- **XAI/XRL?** Yes: model-specific visual behavioural analysis.
- **Portfolio / forecasting-only?** No / no.
- **Final use decision:** include as the strongest local case for action/Q-value and visual policy explanation.

#### 4. RL / DRL formulation

- **Agent / environment:** DQN interacting with an ETF market environment.
- **State/input:** two-dimensional sigmoid-transformed one-day price and volume changes.
- **Action:** Hold=0, Buy=1, Sell=2.
- **Reward:** daily realised P&L.
- **Policy/Q-function:** DQN action Q-values.
- **Algorithm:** DQN, epsilon-greedy exploration, episodic training.
- **Evaluation:** VOO 2016-2020, including out-of-sample testing and training-behaviour inspection.

#### 5. XAI / XRL details

- **Method:** dashboard/Q-value plots, state-action and synthetic-state heatmaps, transition and state-delta plots.
- **Explained object:** preferred action, relative Q-values of all actions, state-to-action mapping, and learning/exploration over episodes.
- **Target:** state, action, Q-value, policy behaviour, training trajectory.
- **Local/global:** both instance/episode-level and aggregate state-space views.
- **Intrinsic/post-hoc:** mainly post-hoc visual analytics.
- **Specific/agnostic:** DQN-model-specific.
- **Output:** plots, heatmaps, tables, and synthetic-state tests.
- **Explanation-quality evaluation:** behavioural diagnostics are shown; no validated fidelity/stability/human study is established.

#### 6. Main contribution

- Supplies a direct visual infrastructure for inspecting a DQN's trading actions and Q-values.
- Shows a limited counterfactual-like question: what action would the agent choose for a synthetic price-volume state?
- Detects training behaviour such as declining exploration and possible overfitting from a deeper network.

#### 7. Limitations and warnings

- Single ETF, two features, and a simplified market setup limit generalisation.
- It does not decompose neural features as SHAP/LIME would.
- Synthetic-state inspection is not a validated causal counterfactual explanation.

#### 8. How this paper should be used in the report

| Possible ToC section | Use this paper for what content? | Strength of support | Warning |
|---|---|---|---|
| Ch. 2 - trading MDP | Clear example of state/actions/reward/Q-values | Strong | Toy-like state |
| Ch. 2 - XRL concepts | Behavioural vs feature-attribution explanation | Strong | Not a generic taxonomy source |
| Ch. 3 - ETF XRL | Direct case study | Strong | One ETF only |
| Ch. 3 - explanation locus | Action/Q-value/policy-surface locus | Strong | No causal claim |
| Ch. 4 - evaluation | Need for human/trader validation | Medium | Inference from missing tests |

#### 9. Key evidence

- **Methods:** defines state as price/volume change, three actions, daily P&L reward, DQN, and epsilon-greedy episodes.
- **Visualisation/results:** Q-value plots and state-action heatmaps expose the learned action map and synthetic-state responses.
- **Results:** training plots show decreasing exploratory actions and diagnose overfitting in the deeper configuration.

### Article Card: A Deep Reinforcement Learning Approach with Explainability for Cryptocurrency Trading

#### 1. Basic information

- **File name:** `A Deep Reinforcement Learning approach with Explainability for crypto currency trading.pdf`
- **Title / author:** *A Deep Reinforcement Learning Approach with Explainability for Cryptocurrency Trading*, Mondol.
- **Year / source:** 2024, Master's thesis, University of Zurich.
- **Type:** Thesis.
- **Current folder:** `01_Core_XRL_Trading`.
- **Recommended category:** Strong Core.
- **Confidence:** High for the reported implementation; moderate for external generalisation because it is a thesis.

#### 2. Practical summary

The thesis implements DQN, A2C, PPO, and DDPG trading agents for BTC and ETH and enriches their inputs with OHLCV, technical indicators, and blockchain/on-chain metrics. It then uses Integrated Gradients and saliency maps to show which inputs influence an agent output or selected trade. The work is valuable because it applies more than one DRL algorithm and a richer financial feature set than the ETF study. It remains an attribution study: it does not demonstrate causal drivers, global policy explanations, or trader-validated usefulness.

#### 3. Relevance to this topic

- **Trading decision?** Yes: fractional trading/position control in BTC/ETH.
- **RL/DRL?** Yes: DQN, A2C, PPO, and DDPG in a trading environment.
- **XAI/XRL?** Yes: gradient-based saliency and Integrated Gradients.
- **Portfolio / forecasting-only?** No / no.
- **Final use decision:** include as the primary crypto XRL case and as a comparison with SHAP.

#### 4. RL / DRL formulation

- **Agent/environment:** four DRL agents in a cryptocurrency trading environment.
- **State/input:** OHLCV, technical indicators, and blockchain/on-chain metrics.
- **Action:** fractional trade/position-control action.
- **Reward:** trading profit/return; quote the exact formula from the thesis methodology if it is used in final prose.
- **Policy/Q-function:** value-based and actor-critic policies depending on algorithm.
- **Algorithms:** DQN, A2C, PPO, DDPG.
- **Evaluation:** BTC/ETH; return and risk-adjusted metrics including cumulative/annual return and Sharpe ratio.

#### 5. XAI / XRL details

- **Method:** Integrated Gradients and saliency maps.
- **Explained object:** sensitivity/attribution of the agent output or selected trade to price, technical, and on-chain inputs.
- **Target:** feature and temporal input.
- **Local/global:** primarily local.
- **Intrinsic/post-hoc:** post-hoc.
- **Specific/agnostic:** model-specific gradient methods.
- **Output:** feature-importance visualisations.
- **Explanation-quality evaluation:** no causal, fidelity, stability, or trader study established.

#### 6. Main contribution

- Compares four DRL algorithms in a volatile crypto setting.
- Connects gradient attributions to a broader set of input variables, including blockchain metrics.
- Reports DDPG as the best-performing implementation and improvement from on-chain information, subject to the thesis's experimental assumptions.

#### 7. Limitations and warnings

- Master's thesis, not peer-reviewed article.
- Results depend on data split, costs, regime, and action/reward implementation.
- Gradient attribution is sensitivity evidence, not a causal or global-policy explanation.

#### 8. How this paper should be used in the report

| Possible ToC section | Use this paper for what content? | Strength of support | Warning |
|---|---|---|---|
| Ch. 2 - post-hoc methods | Integrated Gradients and saliency in a sequential agent | Strong | Method-specific attribution |
| Ch. 3 - crypto XRL | Direct BTC/ETH evidence | Strong | Thesis quality |
| Ch. 3 - comparison | Multi-algorithm/multi-feature contrast with SHAP and ETF dashboard | Strong | Do not compare performance across studies |
| Ch. 4 - limitations | Regime, cost, and explanation-evaluation gaps | Strong | Not evidence of universal failure |

#### 9. Key evidence

- **Methodology:** specifies DQN/A2C/PPO/DDPG trading agents and OHLCV, technical, and blockchain inputs.
- **Explainability results:** saliency and IG visualisations identify influential input variables.
- **Evaluation/results:** BTC/ETH return and Sharpe metrics; DDPG and blockchain-feature improvement are reported by the thesis.

### Article Card: Bridging the Gap: Enhancing Reinforcement Learning-Based Stock Trading with Explainable AI

#### 1. Basic information

- **File name:** `Bridging the Gap Enhancing Reinforcement Learning-Based Stock Trading with Explainable AI.pdf`
- **Authors:** Zaveri, Nalawade, and Crane.
- **Year / venue:** not stated in the supplied local PDF; verify before formal citation.
- **Type:** Unclear / manuscript.
- **Current folder:** `01_Core_XRL_Trading`.
- **Recommended category:** Conditional Core.
- **Confidence:** Medium.

#### 2. Practical summary

This paper describes a Gym-compatible Double DQN that makes individual daily Buy/Hold/Sell decisions for NASDAQ-100 assets. Its state combines technical, sentiment, macro, sector, relative-strength, and advisor-probability features; its reward includes realised P&L plus drawdown, turnover, transaction-fee, stop-loss, take-profit, and ATR trailing-stop logic. SHAP is logged per action to attribute feature contributions to an action-specific Q-value. It is unusually useful for linking explanation with risk-aware control, but the explanation remains diagnostic attribution and the supplied version has unverified provenance.

#### 3. Relevance to this topic

- **Trading decision?** Yes: individual-asset Buy/Hold/Sell.
- **RL/DRL?** Yes: DDQN, replay buffer, target network, epsilon-greedy exploration.
- **XAI/XRL?** Yes: per-decision SHAP logging.
- **Portfolio?** Not primarily: equal-weight aggregation is an evaluation choice, although it is a substantial boundary caution.
- **Forecasting-only?** No.
- **Final use decision:** conditional core / near-boundary risk-aware trading case; cite only after metadata check.

#### 4. RL / DRL formulation

- **Agent/environment:** DDQN in a Gym-compatible daily stock environment.
- **State/input:** technical, sentiment, macro, sector, relative-strength, and LSTM/XGBoost advisor-probability features.
- **Action:** Buy/Hold/Sell.
- **Reward:** realised P&L with drawdown/turnover penalties, transaction fee, ATR trailing stop, 3% stop-loss, and 9% take-profit.
- **Policy/Q-function:** DDQN action values.
- **Algorithm:** Double DQN with replay/target network and decaying epsilon-greedy exploration.
- **Evaluation:** NASDAQ-100, train 2018-2020/2021 and test 2021/2022; Sharpe, Sortino, maximum drawdown, return-to-drawdown, and volatility.

#### 5. XAI / XRL details

- **Method:** SHAP, logged for every action.
- **Explained object:** feature contributions to the selected action-specific Q-value/trade decision.
- **Target:** feature, action, Q-value, with risk objective as context.
- **Local/global:** local per-trade dominant; aggregate attribution comparisons are also described.
- **Intrinsic/post-hoc:** post-hoc.
- **Specific/agnostic:** SHAP is presented as model-agnostic, but exact explainer configuration is incomplete.
- **Output:** SHAP logs/tables and trade-driver comparisons.
- **Explanation-quality evaluation:** no fidelity, stability, or trader validation is established.

#### 6. Main contribution

- Combines individual trade actions, realistic friction/risk controls, and per-trade SHAP diagnostics.
- Makes explanation target more concrete than an abstract “interpretable trading” claim.

#### 7. Limitations and warnings

- Unverified venue/year and reproducibility.
- Portfolio-level aggregation must not be confused with portfolio management as the primary task.
- SHAP is not established as part of optimisation or as causal/risk explanation.
- Strong performance claims need source and protocol verification.

#### 8. How this paper should be used in the report

| Possible ToC section | Use this paper for what content? | Strength of support | Warning |
|---|---|---|---|
| Ch. 2 - reward/frictions | Example of transaction, drawdown, turnover, and stop logic | Medium | Verify formula before quotation |
| Ch. 3 - stock XRL | Conditional direct risk-aware DDQN case | Medium | Verify provenance |
| Ch. 3 - explanation locus | Per-action SHAP/Q-value attribution | Medium | Not risk explanation |
| Ch. 4 - evaluation gap | Missing fidelity/stability/trader validation | Strong | Inference from omitted tests |

#### 9. Key evidence

- **Methodology:** specifies Gym/DDQN, discrete daily actions, risk-aware reward ingredients, replay and target network.
- **XAI description:** says SHAP is logged for every action and presents drivers for individual trades.
- **Evaluation/results:** reports NASDAQ-100 splits and risk-adjusted measures, with 2022 sensitivity to initialisation.

### Core-folder candidates not retained as direct core

| Paper | Decision | Reason | Usable report role |
|---|---|---|---|
| *AlphaStock* (KDD 2019) | Portfolio Boundary | Its portfolio generator produces asset investment proportions, even though it includes long/short trading language and interpretable attention. | A short output-based scope contrast; attention is importance indication, not causal explanation. |
| *Explainable Reinforcement Learning for Trading Decisions* (Batbaatar, 2025) | Background only | Narrative/conceptual discussion; supplied text does not establish a tested agent/environment/state/action/reward implementation of its own. | Optional motivation only after source-quality verification. |

## Survey and Review Papers

The following short cards record their report role, not empirical endorsement of a particular trading-XRL method.

| Paper/family | Practical contribution | Recommended ToC use | Warning |
|---|---|---|---|
| *Reinforcement Learning in Financial Markets* (2019) | Financial RL survey: market realism, spread/cost and trading settings. | Ch. 1-2 motivation and financial frictions. | Use primary studies for specific empirical claims. |
| *Recent Advances in Reinforcement Learning in Finance* (2023) | Maps finance RL tasks including execution and market making. | Ch. 2 task landscape; Ch. 4 execution/market-making evidence gap. | Local corpus has no direct XRL execution case. |
| *Deep Reinforcement Learning for Trading - A Critical Survey* | Critiques evaluation and deployment practice. | Ch. 1/2/4 evaluation cautions. | Local text extraction needs manual citation verification. |
| *Reinforcement Learning for Quantitative Trading* | Direct trading survey. | Ch. 1-2 trading background. | Local extraction is incomplete; verify details before citation. |
| *Reinforcement Learning in Financial Decision Making* (systematic review, 2025) | Performance, challenges, implementation, and financial-operation coverage. | Ch. 1, Ch. 2, Ch. 4. | Survey, not direct XRL evidence. |
| *A Review of Reinforcement Learning in Financial Applications* (2025) and quantitative-finance overview (2023) | MDP, robustness and finance overview. | Ch. 1-2 background. | Keep claims within their documented review scope. |
| Financial XAI review | SHAP and general financial explainability context. | Ch. 1-2 XAI-in-finance background. | No verified RL agent; never classify as core. |
| XRL surveys: Puiutta & Veith (2020), systematic taxonomy (2024), comparative survey (2024), Explainable Deep RL (2022), XAI+RL reviews | Taxonomies of explanation targets, local/global, intrinsic/post-hoc, and challenges. | Ch. 2 XRL concepts; Ch. 4 gaps. | They do not prove a method works in trading. |
| *Explainability in Reinforcement Learning: Perspective and Position* (2020) and RL-based explainability inquiry | Conceptual terminology and research framing. | Ch. 2 taxonomy. | Position/review source, not an experiment. |
| Broad economics/decision-support surveys | General context only. | Optional Ch. 1 context. | One financial-operations report is low quality/unclear; do not use as key evidence. |

## DRL Trading Background Papers

| Paper | RL / task evidence | Practical summary | Report use | Warning |
|---|---|---|---|---|
| *Deep Direct Reinforcement Learning for Financial Signal Representation and Trading* (2016) | Recurrent direct RL; stock/commodity trading. | Early genuine RL trading system with learned signal representation, but no XAI. | Ch. 2 DRL foundations; Ch. 3 contrast between DRL and XRL. | Not explanation evidence. |
| *Deep Reinforcement Learning for Automated Stock Trading: An Ensemble Strategy* (2020) | PPO, A2C, DDPG stock agents. | Establishes common actor-critic/value-based trading baselines and ensemble comparison. | Ch. 2 algorithms; Ch. 3 DRL-only background. | No XAI. |
| FinRL (2021) | DQN, DDPG, PPO, SAC, A2C, TD3 library/environment. | Provides MDP implementation, costs, liquidity and reproducibility infrastructure. | Ch. 2 trading MDP and realistic evaluation. | Platform, not direct XRL contribution. |
| FinRL-Meta / dynamic datasets and environments (2024) | Dynamic financial RL environments. | Highlights environment/data construction and benchmark concerns. | Ch. 2 environment; Ch. 4 reproducibility. | Infrastructure, not empirical explanation. |

## Risk / Reward / Execution Papers

| Paper | Practical contribution | ToC use | Warning |
|---|---|---|---|
| *DeepScalper* (2022) | Branching dueling-Q risk-aware RL for fleeting intraday futures opportunities. | Ch. 3 risk-aware trading and reward design; Ch. 4 financial realism. | Risk-aware control, **not** risk explanation. |
| *Enhancing Risk-Adjusted Returns in Stock Trading: A Node2Vec-RL Approach* (2024) | Graph representation plus RL with risk-adjusted objective. | Ch. 3 DRL/risk representation background. | No XAI; reported quality is medium. |
| PRUDEX-Compass (2023) | Systematic RL-finance evaluation across profit/risk/reliability/explainability dimensions. | Ch. 2 evaluation criteria; Ch. 4 quality checklist. | “Explainability” is an evaluation dimension, not a trade-explanation method. |
| Finance surveys | Execution and market-making task coverage. | Ch. 2 task landscape; Ch. 4 gap. | Do not present as direct XRL execution evidence. |

## XRL Methodological Background

| Method paper | Explanation locus / method | How to use it | Boundary |
|---|---|---|---|
| CAPS | Abstract policy summaries / state abstraction. | Policy-level explanation vocabulary and future direction. | General XRL; not trading validation. |
| Reward Decomposition | Decomposed action values by reward component. | Explain why risk-aware reward differs from an explanation of risk; future method. | No direct local trading application. |
| Temporal Policy Decomposition | Fixed-horizon temporal consequences. | Long-horizon action-consequence discussion. | General XRL. |
| Explaining RL Decisions with Trajectories | Trajectory attribution/sensitivity. | Ch. 2 trajectory concept; Ch. 4 missing trading evidence. | General/offline RL. |
| Contrastive Explanations for RL | Why/why-not in expected consequences. | Define contrastive and counterfactual-like questions. | Not causal proof by itself. |
| XRL through a Causal Lens | Structural/causal framing. | Explain the stricter causal threshold and future direction. | No direct corpus evidence in trading. |
| Policy-Level Explanations, policy distillation, policy graphs, MARL policy explanations | Surrogate/abstract policy representations. | Define policy-level alternatives to input attribution. | General/MARL, not direct trading. |
| Why/Why Not/When visual explanations | Visual and query-oriented agent-behaviour explanations. | Ch. 2 taxonomy; inspire future trader-facing dashboards. | General XRL. |
| BASIL / transparent-DQL manuscript | Intrinsic symbolic policies / proposed SHAP-LIME DQL transparency. | Mention as intrinsic/symbolic or low-confidence background. | Verify publication/claims; no direct financial evidence. |
| XAI planning in financial markets | SHAP-like XAI for crash prediction/planning. | Limited financial XAI contrast. | Not RL trading; do not call core. |
| XRL in finance/betting and prosperity papers | Adjacent financial decision settings. | Usually omit; at most boundary/method context. | Not actual trading task. |

## Portfolio / Out-of-Scope Papers

| Paper/family | Why outside the core | Brief boundary use? |
|---|---|---|
| XPM; Explainable DRL for Portfolio Management | The action is a portfolio weight/allocation. | Yes - one sentence about output-based boundary. |
| Portfolio construction using XRL; post-hoc portfolio policy | Construction/rebalancing or portfolio policy is the research target. | Yes - short related-work contrast. |
| MetaTrader; AlphaPortfolio; crypto Q-learning portfolio | Optimisation/selection of allocation weights across assets. | Normally no; optionally list in boundary table. |
| AlphaStock | Portfolio generator produces investment proportions. | Yes - particularly useful high-quality boundary example. |
| Intrinsic affinity / prosperity management | Advice/wealth management rather than a transaction decision. | No - exclude from main narrative. |
| Stock/portfolio/crypto trading survey | Mixed-scope review. | Use only its direct trading survey portions; do not let its portfolio coverage broaden the scope. |

## Unclear / Low-Confidence Papers

| Paper | Problem | Decision |
|---|---|---|
| *Explainable RL for Algorithmic Stock Trading with Risk-Aware Decision Making* (three local copies) | Abstract/title suggest XRL trading, but the body is mainly CNN-LSTM-attention forecasting and does not clearly give an RL agent, MDP, action, reward, and interaction process. | Do not cite as core; manual review required. |
| *Standalone versus Hybrid Deep Learning Stock Forecasting* (2026) | Forecasting review, not RL trading/XRL. | Exclude. |
| *Explainable RL for High-Stakes Decision Systems* | Claims/source details cannot be sufficiently verified in local triage. | Need manual review; not main evidence. |
| Financial-operations decision-support report | Short/unclear scope and weak evidence. | Do not use as key support. |

## ToC Section Evidence Map

| Proposed ToC section | Purpose of section | Core papers used | Background papers used | What to extract | Evidence strength | Warnings |
|---|---|---|---|---|---|---|
| Ch. 1: problem, importance, and scope | Define explainable **trading decisions** and exclusions. | SHAP Stock, ETF DQN, Crypto, Bridging. | Finance/RL and XRL surveys. | Direct examples of opaque decisions; definition of scope. | Medium | Do not claim regulation/deployability is solved. |
| Ch. 1: portfolio boundary | Keep allocation research outside the core. | None. | AlphaStock, XPM, portfolio papers. | Primary action/output distinction. | Strong | One concise subsection, not a chapter. |
| Ch. 2: algorithmic trading as MDP | Define environment, state, action, reward, policy/Q-function and financial frictions. | ETF DQN, SHAP Stock, Bridging. | FinRL, FinRL-Meta, Deep Direct RL, Ensemble, surveys. | Concrete MDP components and costs. | Strong | Do not treat a simplified state as market realism. |
| Ch. 2: DRL algorithms in trading | Provide DQN and actor-critic context. | ETF/SHAP/Bridging, Crypto. | Ensemble, FinRL, Deep Direct RL. | Algorithm family and training interaction. | Strong | No performance league table across incompatible studies. |
| Ch. 2: XAI/XRL concepts | Define target, locus, local/global and post-hoc/intrinsic. | Four working-core cases. | XRL surveys, CAPS, reward/temporal/causal work. | Comparative vocabulary. | Strong | Method taxonomy is not empirical trading evidence. |
| Ch. 3: direct XRL stock/ETF/crypto studies | Compare actual direct cases by market/task. | All four. | AlphaStock only as boundary. | State/action/reward, explanation target, results, limits. | Medium | Core is small; Bridging conditional. |
| Ch. 3: explanation-locus analysis | Show what each study explains. | All four. | XRL methodology papers. | Feature/state/action/Q/policy/reward/risk/trajectory distinction. | Medium-Strong | Feature attribution dominates. |
| Ch. 3: DRL-only and risk/reward background | Contrast mature control literature with XRL. | Bridging as bridge only. | Deep Direct, Ensemble, FinRL, Node2Vec, DeepScalper, PRUDEX. | Algorithms, reward, costs, evaluation. | Strong | Risk reward is not risk explanation. |
| Ch. 3/4: execution and market making | Locate a task gap. | None in local direct core. | Recent finance/RL surveys. | Task definitions and absence in local direct set. | Weak locally | State this as corpus gap. |
| Ch. 4: evidence quality, gaps, future work | Critically synthesise limitations and research direction. | All four. | PRUDEX, surveys, method papers. | Fidelity/stability/human validation, realism, causality. | Strong | Clearly label analytical inferences. |

## Paper-to-Section Usage Matrix

| Paper/family | Category | Use in Ch. 1 | Use in Ch. 2 | Use in Ch. 3 | Use in Ch. 4 | Must cite? | Notes |
|---|---|---|---|---|---|---|---|
| SHAP Stock Trading | Strong Core | motivation | SHAP/action-value example | stock case; locus table | evidence limits | Yes, after metadata check | Local attribution only |
| ETF DQN Interpretability | Strong Core | motivation | MDP/Q-value visualisation | ETF case; locus table | human-validation gap | Yes | Strongest action/Q explanation |
| Crypto DRL-XAI | Strong Core | motivation | IG/saliency example | crypto case; locus table | thesis/attribution caveats | Yes | Thesis |
| Bridging the Gap | Conditional Core | risk-aware motivation | reward/frictions | stock/risk XRL case | provenance/fidelity gap | Only after verification | Conditional |
| Deep Direct RL | Background | - | DRL history/MDP | DRL-only contrast | - | Yes | No XAI |
| Ensemble stock trading | Background | - | algorithms | DRL-only contrast | - | Yes | No XAI |
| FinRL / FinRL-Meta | Background | - | environments/frictions | background | reproducibility | Yes | Infrastructure |
| DeepScalper / Node2Vec | Risk background | - | reward/risk | risk-aware context | realism gap | Yes | No explanation method |
| PRUDEX-Compass | Evaluation background | - | evaluation axes | risk/evaluation section | quality checklist | Yes | Explainability metric only |
| Finance/trading surveys | Survey support | importance/scope | task/MDP landscape | execution context | broad gaps | Yes | Cite primary papers for results |
| XRL surveys/methods | Method background | - | taxonomy/methods | locus comparison | policy/causal future work | Yes | Non-trading support |
| Portfolio papers / AlphaStock | Boundary | scope exclusion | - | short contrast | boundary rationale | Optional | Do not use as core |
| Unclear/forecasting PDFs | Exclude | - | - | - | quality-control note only | No | Manual review first |

## Explanation Locus Notes

| Paper | What exactly is explained? | Explanation locus | Method | Local/global | Post-hoc/intrinsic | Can support a ToC subsection? |
|---|---|---|---|---|---|---|
| SHAP Stock Trading | Historical features/days contributing to selected Buy/Sell Q-value. | Input, temporal pattern, action Q-value. | SHAP. | Local. | Post-hoc. | Yes - local action-value attribution. |
| ETF DQN Interpretability | State-to-action mapping, all action Q-values, training behaviour, synthetic-state response. | State, action, Q-value, policy surface, trajectory. | Dashboard/heatmaps/Q-value plots. | Both. | Mainly post-hoc. | Yes - behavioural explanation. |
| Crypto DRL-XAI | Input-feature sensitivity of DRL output/trade. | Input, temporal pattern. | Saliency, Integrated Gradients. | Mainly local. | Post-hoc. | Yes - gradient attribution. |
| Bridging the Gap | Feature contribution to action-specific Q-value/trade under risk-aware reward. | Input, action, Q-value; risk objective context. | SHAP. | Local plus aggregate summaries. | Post-hoc. | Yes - conditional risk-aware case. |
| AlphaStock | Importance of history/cross-asset inputs for an allocation strategy. | Input/state/temporal pattern. | Attention. | Both. | Intrinsic-like. | Boundary only. |

**Analytical inference from the table:** Direct financial cases are predominantly feature/state-level, post-hoc explanations. The ETF study is the clearest local case of action/Q-value and aggregate behavioural explanation. The corpus does not supply a validated causal/counterfactual trading explanation, a direct explanation of why a risk was accepted, or substantial policy-/trajectory-level evidence in trading. General XRL work supplies these concepts but cannot be presented as their financial validation.

## Gap and Coverage Analysis

| Gap | Supporting evidence from articles | Why it matters | Where to discuss | Future direction |
|---|---|---|---|---|
| Few direct XRL trading studies | Four working-core cases, versus many DRL-only/background studies. | Limits breadth and generalisability. | Ch. 3-4 | Shared direct-XRL benchmarks across markets/tasks. |
| Feature attribution dominates | SHAP Stock, Crypto IG/saliency, Bridging SHAP. | A feature ranking does not fully explain a sequential policy. | Ch. 3-4 | Action-consequence and policy summaries. |
| Action/Q/policy explanation is scarce | ETF dashboard is the clearest case. | Traders need behaviour and trade-off visibility. | Ch. 3-4 | Policy-surface and trajectory dashboards. |
| Risk-aware control without risk explanation | DeepScalper and Bridging encode risk penalties; no reward/risk explanation evaluation. | Risk is central to trust in trading agents. | Ch. 3-4 | Reward decomposition and counterfactual risk analysis. |
| No causal/why-not evidence in direct cases | Direct set uses SHAP/IG/saliency/dashboard; causal and contrastive methods are general-XRL background. | Attribution can be unstable or misleading. | Ch. 2, Ch. 4 | Causal/why-not tests under regime shifts. |
| Weak explanation evaluation | No direct core paper establishes fidelity, stability, or trader validation. | Attractive plots are not necessarily useful explanations. | Ch. 4 | Perturbation/fidelity/stability tests and trader studies. |
| Limited financial realism | Mostly backtests; costs and splits vary. | Backtest success may not survive deployment. | Ch. 2, Ch. 4 | Walk-forward, slippage, market impact, execution simulations. |
| Direct XRL execution/market making absent locally | Only surveys cover the tasks. | Important trading decisions remain uncovered. | Ch. 4 | Direct order-book/execution XRL research. |

## Draft Inputs for Final ToC

This section is a design input, not the final Table of Contents.

- **Chapter 1 - Problem and scope:** algorithmic trading decisions; why opaque DRL decisions matter; exact trading definition; forecasting and portfolio exclusions. Support: direct cases plus finance/XRL surveys; AlphaStock/portfolio papers only for the boundary.
- **Chapter 2 - Foundations:** trading as MDP; DRL algorithm families and financial frictions; XAI/XRL concepts; explanation target/locus, local/global, intrinsic/post-hoc; evaluation criteria. Support: FinRL, Deep Direct RL, Ensemble, direct cases, surveys, and general XRL method papers.
- **Chapter 3 - Literature review and comparative analysis:** direct XRL stock cases (SHAP Stock and conditional Bridging), ETF DQN visual interpretability, crypto IG/saliency; comparative explanation-locus table; DRL-only and risk/reward background; a concise portfolio boundary. Support: working core plus DeepScalper, Node2Vec, PRUDEX, and related background.
- **Chapter 4 - Critical synthesis:** evidence quality, limitations, gaps, and future work, including execution/market-making absence, explanation evaluation, risk explanation, causal/counterfactual methods, and financial realism. Support: all working core and quality/evaluation papers.

### Provisional raw outline

1. Introduction: motivation, problem statement, scope and exclusions.
2. Foundations: trading MDP, DRL, financial realism, XAI/XRL taxonomy and evaluation.
3. Direct XRL evidence in stock, ETF and cryptocurrency trading; explanation-locus comparison; DRL/risk background; portfolio boundary.
4. Critical synthesis: evidence quality, gaps and future directions.

**This is only a TOC design input, not the final TOC.**

## Emergency Checkpoint

- **Last processed paper:** all six Core-folder PDFs; the rest of the corpus is classified from prior local triage.
- **Current folder:** `summaries`.
- **Next paper/action:** verify publisher/DOI/year and reproducibility of SHAP Stock Trading and *Bridging the Gap*; manually inspect unclear PDFs before citation.
- **Completed sections:** core cards, corpus family mapping, ToC evidence map, paper-to-section matrix, explanation locus, gaps, and draft inputs.
- **Incomplete sections:** full independent re-reading of every non-core PDF and final bibliographic verification.
- **Important warning:** retain `PARTIAL` until these checks are complete.
