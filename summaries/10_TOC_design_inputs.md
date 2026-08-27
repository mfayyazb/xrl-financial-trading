# Inputs for Final Table of Contents

**Status: PARTIAL.** This is design material, not the final Table of Contents.

## Possible report narrative

Algorithmic trading is a sequential decision problem; DRL provides agents but obscures why they trade. XRL is therefore reviewed as an explanation layer around genuine trading decisions, not around forecasting or portfolio allocation. The direct evidence is narrow and mainly feature-level, so the report should compare what each explanation actually targets before drawing gaps about risk, policy and evaluation.

## Recommended topic order

1. Scope, trading decisions, and exclusions.
2. Trading MDP: environment, state, action, reward, Q/policy and financial frictions.
3. XAI/XRL foundations: local/global, intrinsic/post-hoc, explanation target and evaluation.
4. Direct XRL trading evidence: stock SHAP, ETF DQN dashboard, crypto gradient attribution, and conditional risk-aware DDQN+SHAP.
5. Comparative explanation-locus analysis.
6. DRL-only, risk/reward and evaluation background.
7. Brief portfolio boundary.
8. Gaps, limitations and future directions.

## Candidate chapter structure

- **Chapter 1 â€" Problem and scope:** Why explain trade decisions; scope boundary; no portfolio or forecasting-only core.
- **Chapter 2 â€" Foundations:** Algorithmic trading MDP, DRL, financial realism, XAI/XRL concepts and methods.
- **Chapter 3 â€" Literature review of XRL trading:** Direct studies by market/task; comparative table; explanation-locus subsection; DRL/risk background and concise portfolio boundary.
- **Chapter 4 â€" Critical synthesis:** Evidence quality, gaps, future research and research position.

## Supporting papers and warnings

Use the four direct papers for Chapter 3; FinRL, Deep Direct RL, Ensemble, DeepScalper and PRUDEX for Chapters 2-3; XRL surveys/method papers for Chapter 2 and the comparative vocabulary; finance/trading surveys for Chapters 1, 2 and 4. Do not overclaim that attention or SHAP is a causal rationale, that risk-aware reward equals risk explanation, or that backtest performance demonstrates deployability. Mark the unverified-provenance SHAP Stock and Bridging papers as requiring bibliographic/manual verification.

