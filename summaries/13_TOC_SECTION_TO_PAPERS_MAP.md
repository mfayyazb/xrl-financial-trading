# ToC Section-to-Papers Evidence Map

**Status:** PARTIAL. This is a map for designing the Table of Contents, not the final Table of Contents. Direct-core evidence is strongest for stock/ETF/crypto trading decisions and weakest for direct explainable execution/market making.

| Proposed ToC section | Purpose | Core papers | Background papers | Extract from the papers | Evidence strength | Warning |
|---|---|---|---|---|---|---|
| 1. Introduction and importance | Motivate explainable trade decisions. | SHAP Stock; ETF DQN; Crypto; conditional Bridging. | Finance and XRL surveys. | Concrete examples of opaque action/value decisions; high-level motivation. | Medium | Do not promise regulation, safety, or profitability. |
| 1. Scope and boundary | Define trading versus portfolio/forecasting. | - | AlphaStock, XPM, portfolio papers; unclear forecasting PDF. | Primary output/action rule. | Strong | Keep short. |
| 2. Trading as an MDP | Define agent, environment, state, action, reward, Q/policy, interactions. | ETF DQN, SHAP Stock, Bridging, Crypto. | FinRL, FinRL-Meta, Deep Direct RL, Ensemble. | Exact formulation components and financial frictions. | Strong | Simplified experiments do not define all markets. |
| 2. DRL algorithms in trading | Position DQN and actor-critic methods. | ETF/SHAP/Bridging; Crypto. | Ensemble, FinRL, Deep Direct RL. | DQN/DDQN, A2C/PPO/DDPG and training differences. | Strong | Avoid cross-paper performance rankings. |
| 2. XAI/XRL concepts | Explain targets/loci and local/global, post-hoc/intrinsic distinctions. | Four working-core papers. | XRL surveys; CAPS; reward/temporal/causal/contrastive policy work. | Definitions and comparative vocabulary. | Strong | General-XRL methods are not trading proof. |
| 3. Direct XRL in stock trading | Review direct stock decisions and local attribution. | SHAP Stock; conditional Bridging. | - | State/action/reward, SHAP target, evidence and limitations. | Medium | Verify both manuscripts' citation/provenance. |
| 3. Direct XRL in ETF trading | Review visual action/Q-value interpretation. | ETF DQN. | - | Dashboard, heatmaps, Q-values, synthetic states. | Strong | One ETF/two-feature setting. |
| 3. Direct XRL in crypto trading | Review gradient attribution across DRL methods. | Crypto DRL-XAI. | - | Algorithms, on-chain features, saliency/IG, metrics. | Medium | Thesis; no causal claim. |
| 3. Explanation-locus comparison | Compare what each direct study actually explains. | All four. | XRL method papers. | Feature/state/action/Q/policy/reward/risk/trajectory loci. | Medium-Strong | Feature attribution dominates. |
| 3. DRL-only and risk background | Show mature control context and reward/risk design. | Bridging as bridge only. | Deep Direct, Ensemble, FinRL, Node2Vec, DeepScalper, PRUDEX. | Algorithm, reward/friction, and evaluation context. | Strong | Risk control is not risk explanation. |
| 3/4. Execution and market making | Identify a locally uncovered trading task. | - | Finance/RL surveys. | Task definitions and absence of direct XRL cases. | Weak locally | State explicitly as a local-corpus gap. |
| 4. Quality, gaps and future work | Synthesis and research position. | All four. | PRUDEX, surveys, XRL methods. | Fidelity/stability/human validation, causality, deployment realism. | Strong | Label synthesis as analytical inference. |
