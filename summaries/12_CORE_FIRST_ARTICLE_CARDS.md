# Core-First Article Cards

**Status:** PARTIAL. Four working-core papers are documented. The strict direct core contains the first three; *Bridging the Gap* is retained as conditional core pending bibliographic and reproducibility checks. The source cards are also embedded in `11_MASTER_TOC_ARTICLE_REPORT.md`.

## Core-set rule

A core paper must evidence (1) an RL/DRL agent and training interaction, (2) a trading action rather than an allocation-weight output, and (3) an explanation attached to the agent's decision, value, policy, or reward. Portfolio and forecasting-only papers are excluded.

## 1. Explainable Reinforcement Learning on Financial Stock Trading using SHAP

| Field | Evidence-led card |
|---|---|
| File / type | `Explainable Reinforcement Learning on Financial Stock Trading using SHAP.pdf`; venue/year/authors not recoverable from supplied copy, so treat as unverified manuscript. |
| Classification | **Strong Core**, confidence high for content but low for provenance. |
| Task | SENSEX/DJIA stock Buy/Sell decisions; not portfolio, not forecasting-only. |
| RL formulation | DQN; 30-day OHLCV state; Buy/Sell action; action Q-value/expected trading-return objective; Q-learning interaction. |
| XRL method and target | Post-hoc, model-agnostic SHAP waterfall plot for historical feature/day contributions to selected Buy/Sell Q-value. Local feature/time and action-value attribution. |
| Practical contribution | Directly turns a DQN action value into an inspectable local explanation. |
| Key evidence | Methodology identifies DQN, 30-day state and two actions; XAI output is a SHAP waterfall for a chosen action. |
| Main limits | No explicit Hold, costs, slippage, walk-forward test, policy explanation, fidelity/stability or trader validation. SHAP is not causal evidence. |
| Report use | Ch. 2 SHAP example; Ch. 3 stock-XRL case and explanation-locus table; Ch. 4 evidence-quality critique. Verify citation metadata first. |

## 2. Deep Q-Network Interpretability: Applications to ETF Trading

| Field | Evidence-led card |
|---|---|
| File / source | `Deep Q-Network Interpretability Applications to ETF Trading.pdf`; Yekelchik and Coriarty (2022), *International Journal of Artificial Intelligence and Machine Learning*, 2(1), 61-70; DOI: 10.51483/IJAIML.2.1.2022.61-70. |
| Classification | **Strong Core**, high confidence. |
| Task | VOO daily Buy/Hold/Sell trading, 2016-2020; not portfolio, not forecasting-only. |
| RL formulation | DQN with epsilon-greedy episodic learning; two-dimensional sigmoid-transformed one-day price/volume-change state; Hold/Buy/Sell actions; daily realised P&L reward; out-of-sample test. |
| XRL method and target | Dashboard/Q-value plots, state-action heatmaps, transitions, state deltas, and synthetic-state tests. Explains state-to-action map, all action Q-values, learning/exploration and limited policy surface. Mainly post-hoc and DQN-specific; local plus aggregate. |
| Practical contribution | Strongest local example of visual action/Q-value and behavioural explanation, rather than only feature attribution. |
| Key evidence | Methods specify state/actions/reward/DQN; results visualise Q-values and heatmaps and report reduced exploration/possible deep-model overfitting. |
| Main limits | One ETF, two features and simplified realism; no feature decomposition; synthetic states are not validated causal counterfactuals; no human-usefulness study. |
| Report use | Ch. 2 trading-MDP and behavioural-XRL example; Ch. 3 ETF case and locus comparison; Ch. 4 explanation-evaluation gap. |

## 3. A Deep Reinforcement Learning Approach with Explainability for Cryptocurrency Trading

| Field | Evidence-led card |
|---|---|
| File / source | `A Deep Reinforcement Learning approach with Explainability for crypto currency trading.pdf`; Mondol (2024), Master's thesis, University of Zurich. |
| Classification | **Strong Core**, high content confidence; thesis-quality caveat. |
| Task | BTC/ETH fractional trading/position control; not portfolio, not forecasting-only. |
| RL formulation | DQN, A2C, PPO and DDPG trading agents; OHLCV, technical and blockchain/on-chain inputs; return/profit-oriented reward; use the thesis's exact formula only after checking methodology. |
| XRL method and target | Saliency and Integrated Gradients applied post-hoc to agent output/trade. Explains input-feature and temporal sensitivity, mainly locally; model-specific gradient attribution. |
| Practical contribution | Multi-algorithm crypto case showing how on-chain and market features influence a DRL decision. |
| Key evidence | Methodology identifies four DRL algorithms and input families; results contain IG/saliency visualisations and BTC/ETH return/Sharpe measures; thesis reports DDPG best and benefit from blockchain metrics. |
| Main limits | Thesis; data split, costs and crypto regime sensitivity; attribution is not causal/global policy/risk explanation; no fidelity/stability/trader validation. |
| Report use | Ch. 2 IG/saliency example; Ch. 3 crypto-XRL case; Ch. 4 reproducibility/attribution caveats. |

## 4. Bridging the Gap: Enhancing Reinforcement Learning-Based Stock Trading with Explainable AI

| Field | Evidence-led card |
|---|---|
| File / type | `Bridging the Gap Enhancing Reinforcement Learning-Based Stock Trading with Explainable AI.pdf`; Zaveri, Nalawade and Crane; supplied copy lacks confirmed venue/year. |
| Classification | **Conditional Core**, medium confidence. |
| Task | Individual daily NASDAQ-100 Buy/Hold/Sell decisions. Equal-weight aggregation is evaluation, not the primary output; therefore near the portfolio boundary. |
| RL formulation | Gym-compatible DDQN, replay buffer/target network/epsilon-greedy training; technical, sentiment, macro, sector, relative-strength and advisor-probability state; P&L with drawdown, turnover, fee, ATR, stop-loss and take-profit logic. |
| XRL method and target | Per-action SHAP logs for feature contributions to action-specific Q-value/trade. Local dominant, post-hoc; aggregate comparisons also described. |
| Practical contribution | Connects per-trade explanation to unusually explicit risk/friction-aware control. |
| Key evidence | Method specifies NASDAQ-100 splits, DDQN, risk-aware reward ingredients, and SHAP per action; reports risk-adjusted metrics. |
| Main limits | Venue/date/reproducibility unverified; portfolio aggregation caution; SHAP configuration incomplete; no fidelity, stability or trader validation; risk-aware reward is not risk explanation. |
| Report use | Conditional Ch. 3 risk-aware stock-XRL case; Ch. 2 reward/frictions illustration; Ch. 4 evidence-quality gap. Cite only after verification. |

## Reclassified Core-folder papers

| Paper | Decision | Reason |
|---|---|---|
| *AlphaStock* (KDD 2019) | Portfolio Boundary | Primary output is investment proportions from a portfolio generator; attention should not be called a causal explanation. |
| *Explainable Reinforcement Learning for Trading Decisions* (Batbaatar, 2025) | Background only | Narrative article; local copy does not establish/evaluate its own concrete RL trading system. |
