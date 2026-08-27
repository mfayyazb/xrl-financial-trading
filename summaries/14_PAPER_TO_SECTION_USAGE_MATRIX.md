# Paper-to-Section Usage Matrix

**Status:** PARTIAL. “Must cite” means needed if the named section is retained; it does not override the metadata warnings in the Notes column.

| Paper/family | Category | Chapter 1 | Chapter 2 | Chapter 3 | Chapter 4 | Must cite? | Notes |
|---|---|---|---|---|---|---|---|
| SHAP Stock Trading | Strong Core | Direct motivation example | SHAP/action-value attribution | Stock case; locus table | Evidence limits | Yes after metadata verification | Local attribution, not causal. |
| ETF DQN Interpretability | Strong Core | Motivation | MDP and behavioural-XRL example | ETF case; action/Q-value locus | Human-usefulness gap | Yes | Strongest action/Q-value evidence locally. |
| Crypto DRL-XAI | Strong Core | Motivation | IG/saliency and DRL algorithms | Crypto case | Thesis/attribution caveats | Yes | Do not compare performance to other papers. |
| Bridging the Gap | Conditional Core | Risk-aware motivation | Reward/frictions | Conditional stock case | Provenance/fidelity gap | Only after verification | Near-boundary, individual-action study. |
| Deep Direct RL | DRL background | - | Historical DRL/MDP | DRL-only contrast | - | Yes | No XAI. |
| Ensemble Stock Trading | DRL background | - | Actor-critic algorithms | DRL-only contrast | - | Yes | No XAI. |
| FinRL / FinRL-Meta | Platform background | - | Environments, costs, reproducibility | Supporting background | Reproducibility | Yes | Infrastructure, not XRL. |
| DeepScalper | Risk/reward background | - | Reward/risk constraints | Risk-aware trading | Financial-realism gap | Yes | No explanation method. |
| Node2Vec-RL | Risk/reward background | - | Representation/risk objective | DRL/risk background | - | Yes if used | No XAI. |
| PRUDEX-Compass | Evaluation background | - | Evaluation dimensions | Quality context | Evaluation checklist | Yes | Explainability is a metric, not explanation. |
| Finance/trading surveys | Survey support | Importance/scope | Task/MDP/frictions | Execution context | Broad gaps | Yes | Use primary papers for empirical claims. |
| XRL surveys/methods | Method background | - | Taxonomy and methods | Locus comparison | Policy/causal future methods | Yes | Non-trading support. |
| AlphaStock / portfolio papers | Portfolio boundary | Scope exclusion | - | Concise contrast | Boundary rationale | Optional | Never direct-core evidence. |
| Forecasting/unclear PDFs | Exclude | - | - | - | Quality-control note only | No | Manual review before any use. |
