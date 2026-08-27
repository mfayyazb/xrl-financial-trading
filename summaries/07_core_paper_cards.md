# Core Paper Cards

**Status: PARTIAL.** Four direct trading-XRL papers were verified from their supplied PDFs. Bibliographic metadata and venue quality for the two recent papers marked below should be manually confirmed before final citation.

## Core-set rule

A paper is included here only when the supplied text identifies an RL/DRL agent, market environment, state, action, reward or Q/policy objective, an interaction/training process, and an explanation applied to that agent's trading behaviour. The action must be a trading decision, not merely a portfolio-weight allocation.

## 1. Explainable Reinforcement Learning on Financial Stock Trading using SHAP

- **Year / source:** Not identifiable from the supplied PDF; treat as an unverified preprint until DOI or publisher metadata is found.
- **Why core:** A DQN agent makes a Buy or Sell decision for stock trading and SHAP is applied to the selected action's predicted Q-value/expected reward.
- **Financial domain / decision:** SENSEX and DJIA stocks; discrete Buy/Sell, with no explicit Hold action.
- **RL evidence:** DQN, 30-day OHLCV state window, two action outputs, Q-learning training; reward is expected trading return/profit.
- **State / action / reward:** 30-day OHLCV history; Buy or Sell; expected action return represented through the action Q-value.
- **XAI/XRL method:** SHAP waterfall plots; post-hoc and model-agnostic.
- **What exactly is explained:** For one chosen Buy or Sell action at one time step, the contribution of individual historical OHLCV inputs/days to the predicted Q-value (described in the paper as expected action reward). It does **not** explain the full policy, a causal market mechanism, or long-horizon return attribution.
- **Explanation locus / unit:** Input-feature and temporal-pattern locus; local decision instance.
- **Local/global; intrinsic/post-hoc; specific/agnostic:** Local; post-hoc; model-agnostic.
- **Output:** Per-instance SHAP waterfall attribution.
- **Data / metrics / result:** SENSEX and DJIA; interpretation consistency is emphasised more than a full financial benchmarking suite. The paper demonstrates which history elements push a selected action's value upward or downward.
- **Main contribution:** A direct, compact example of local post-hoc explanation of a DQN trading decision.
- **Limitations / reliability:** No explicit Hold, transaction costs, slippage, risk control, walk-forward protocol, or policy-level explanation were established in the supplied version. Publication provenance is missing.
- **How to use:** Main example for *local feature/temporal attribution of a value-based trading decision*; do not overclaim economic causality or trading superiority.
- **Suggested section:** Chapter 3, XRL in stock trading; Chapter 3 comparative explanation-locus table.

## 2. Deep Q-Network Interpretability: Applications to ETF Trading (Yekelchik and Coriarty, 2022)

- **Year / source:** 2022, *International Journal of Artificial Intelligence and Machine Learning*, 2(1), 61-70; DOI: 10.51483/IJAIML.2.1.2022.61-70.
- **Why core:** It trains a DQN trading agent and proposes a dedicated visual interpretability infrastructure for the agent's actions, Q-values and training behaviour.
- **Financial domain / decision:** Vanguard S&P 500 ETF (VOO), 2016-2020; daily Buy/Hold/Sell.
- **RL evidence:** A Deep Q-Network is trained in a market environment to maximise daily realised P&L; epsilon-greedy exploration, episodic training and out-of-sample testing are explicit.
- **State / action / reward:** State is a two-dimensional vector based on sigmoid-transformed one-day changes in ETF price and volume; actions are Hold=0, Buy=1, Sell=2; reward is daily realised P&L.
- **XAI/XRL method:** A modular visual dashboard: Q-values over time, state-value/action plots, state-action heatmaps, episode-to-episode transition tables, state-delta graphs, and synthetic-state test heatmaps.
- **What exactly is explained:** The mapping from observed or synthetically enumerated price-volume states to the agent's preferred Buy/Hold/Sell action; relative Q-values of all actions; and how this mapping and exploration behaviour change across training episodes. This is a behavioural/policy-surface explanation rather than feature attribution to the internal DNN.
- **Explanation locus / unit:** State, action, Q-value, policy behaviour, and training trajectory; local-to-aggregate visual units.
- **Local/global; intrinsic/post-hoc; specific/agnostic:** Mainly post-hoc, DQN-model-specific visual analytics; both instance/episode-level and aggregate views.
- **Output:** Interactive/dashboard-style plots and heatmaps; counterfactual-like synthetic-state actions answer a limited â€œwhat would the agent do if this state occurred?â€ question.
- **Metrics / result:** Demonstrates reducing epsilon-greedy actions over training and diagnoses that three hidden layers overfit in the toy case; the contribution is interpretability infrastructure, not a claim of investment outperformance.
- **Main contribution:** The strongest direct evidence in the local set for Q-value/action/policy-surface explanation in trading.
- **Limitations / reliability:** Only a two-feature state and one ETF, short/simple experimental setting, limited financial realism and no SHAP/LIME-level feature decomposition. Venue quality should be assessed independently before relying on it as a flagship empirical result.
- **How to use:** Anchor for a subsection on visual/dashboard-based RL interpretability, action/Q-value explanation, and synthetic-state visualisation.
- **Suggested section:** Chapter 3, Visual explanation of DQN trading agents; Chapter 4 gap: evaluation with real traders.

## 3. A Deep Reinforcement Learning Approach with Explainability for Cryptocurrency Trading (Mondol, 2024)

- **Year / source:** 2024 Master's thesis, University of Zurich.
- **Why core:** Implements and compares four DRL trading agents for BTC/ETH, then applies Integrated Gradients and saliency maps to the models' decisions.
- **Financial domain / decision:** BTC and ETH trading with fractional trading/position control.
- **RL evidence:** DQN, A2C, PPO and DDPG are implemented in a trading environment; the agents interact with price data and trading constraints to optimise return-related reward.
- **State / action / reward:** OHLCV, technical indicators and blockchain/on-chain metrics; fractional trading action/position control; trading profit/return reward. The exact reward formula should be quoted from the thesis methodology if used in final writing.
- **XAI/XRL method:** Integrated Gradients and saliency maps; gradient-based post-hoc explanation.
- **What exactly is explained:** Sensitivity/attribution of the agent output or selected trade to its input variables, including OHLCV, technical, and on-chain features. It shows which inputs influence the network decision; it does not establish a causal explanation, decompose long-horizon reward, or explain the global policy.
- **Explanation locus / unit:** Input-feature locus, with a temporal input component; largely local decision instances.
- **Local/global; intrinsic/post-hoc; specific/agnostic:** Primarily local; post-hoc; model-specific gradient methods.
- **Output:** Saliency/Integrated-Gradients feature-importance visualisations.
- **Data / metrics / result:** BTC and ETH; average return, annual return, cumulative return and Sharpe ratio. The thesis reports DDPG as best-performing and reports improvement when blockchain metrics are added.
- **Main contribution:** Demonstrates XRL-style feature attribution across multiple DRL algorithms in a volatile crypto setting and broadens the input set beyond technical prices.
- **Limitations / reliability:** A master's thesis, not a peer-reviewed article; results are sensitive to data split, transaction-cost assumptions and crypto regime. Attribution is not a causal or human-validated justification.
- **How to use:** Core crypto case; comparison point for SHAP versus gradient attribution and for the role of on-chain features.
- **Suggested section:** Chapter 3, XRL in cryptocurrency trading; Chapter 2, post-hoc XRL methods.

## 4. Bridging the Gap: Enhancing Reinforcement Learning-Based Stock Trading with Explainable AI (Zaveri, Nalawade and Crane)

- **Year / source:** Not stated in the supplied PDF; publication venue and final bibliographic record require manual verification.
- **Why core:** The text specifies a Gym-compatible Double DQN environment that chooses daily Buy/Hold/Sell actions, risk-aware reward logic, and per-decision SHAP logging for the RL policy/value function.
- **Financial domain / decision:** NASDAQ-100 stocks, 2018-2022; daily individual-asset Buy/Hold/Sell decisions. Equal-weight portfolio aggregation is an evaluation design, not the action output.
- **RL evidence:** DDQN with replay buffer, target network and decaying epsilon-greedy exploration; state, environment, discrete actions, rewards and train/test splits are explicitly described.
- **State / action / reward:** Technical indicators, sentiment/macro signals, sector statistics, relative-strength features, and LSTM/XGBoost advisor probabilities; Buy/Hold/Sell; realised P&L scaled with drawdown and turnover penalties, plus transaction fee, ATR trailing stop, 3% stop-loss and 9% take-profit.
- **XAI/XRL method:** SHAP, logged for every action; attributions are described for both the supervised meta-model and the RL policy/value function.
- **What exactly is explained:** Feature contributions to the action-specific Q-value, hence to the selected Buy/Hold/Sell decision. The paper gives example trades and states which technical, sentiment, macro and meta-probability features pushed the selected action value. It does not prove SHAP is used during optimisation; the text calls it diagnostic/logged during training.
- **Explanation locus / unit:** Input feature and action-Q-value locus; local per-trade explanations, with aggregate comparisons of attribution patterns.
- **Local/global; intrinsic/post-hoc; specific/agnostic:** Local dominant; post-hoc; SHAP is presented as model-agnostic, though the exact explainer configuration is not fully specified.
- **Output:** SHAP logs/tables and feature-driver comparisons for individual trades.
- **Data / metrics / result:** NASDAQ-100, train 2018-2020/2021 and test 2021/2022; Sharpe, Sortino, maximum drawdown, return-to-drawdown and volatility. The reported results favour a sector-initialised, equal-weight evaluation in risk-adjusted terms, but a stale initialisation loses in 2022.
- **Main contribution:** An unusually explicit combination of decision-level SHAP, individual trade actions, cost/risk constraints and regime-aware evaluation.
- **Limitations / reliability:** No venue/date metadata in supplied version; references and claims require source checking. Portfolio-level aggregation is substantial, so report it as a *near-boundary, individual-decision trading study*, not evidence for portfolio management. Explanation-fidelity, stability and trader validation are not evaluated.
- **How to use:** Conditional core/near-core example for risk-aware per-trade SHAP logging. Cite cautiously until venue and reproducibility are confirmed.
- **Suggested section:** Chapter 3, risk-aware XRL stock trading; Chapter 4, explanation evaluation gap.

## Reclassified candidates from the supplied core folder

- **AlphaStock (KDD 2019): Exclude from direct core.** It is high-quality and RL-based, and it makes long/short investment choices; however, its stated output is a portfolio generator producing investment proportions for assets. Under this projectâ€™s explicit output-based rule, it belongs in the brief trading-versus-portfolio boundary section.
- **Explainable Reinforcement Learning for Trading Decisions (Batbaatar, 2025): Background only / low-confidence.** It is a narrative overview with claimed case studies, but the supplied text does not specify or evaluate a concrete agent/environment/state/action/reward implementation of its own. Do not cite it as direct empirical XRL evidence.

