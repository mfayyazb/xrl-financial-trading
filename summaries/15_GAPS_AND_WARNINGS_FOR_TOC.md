# Gaps and Warnings for ToC Design

**Status:** PARTIAL. All gaps below are supported by the local corpus and should be written as corpus-level findings unless broader systematic searching is later performed.

| Gap / warning | Evidence | Why it matters for the ToC | Recommended placement |
|---|---|---|---|
| Direct XRL trading evidence is small | Three strong direct cases plus one conditional case. | Keep the direct-evidence chapter comparative and modest, not encyclopedic. | Ch. 3-4 |
| Feature attribution dominates | SHAP Stock, Crypto saliency/IG, Bridging SHAP. | Add an “explanation locus” subsection rather than treating all XAI methods as equivalent. | Ch. 2-3 |
| Policy/action-Q explanation is scarce | ETF dashboard is the clearest local instance. | Preserve ETF as a distinct case; distinguish behavioural visualisation from feature ranking. | Ch. 3 |
| Risk-aware reward is not risk explanation | DeepScalper/Bridging have risk controls but no validated trade-level risk rationale. | Do not create a “risk explanation” subsection as though evidence exists; frame it as a gap. | Ch. 3-4 |
| No validated causal/counterfactual trading explanation | Direct cases use SHAP, IG, saliency, and visualisation; causal/contrastive papers are general XRL. | Include causal/counterfactual XRL only as methodological background/future work. | Ch. 2, 4 |
| Explanation quality is rarely evaluated | No core card documents fidelity, stability, or trader validation. | Allocate explicit space for explanation evaluation criteria. | Ch. 2, 4 |
| Financial realism is limited | Local evidence is mostly backtests with heterogeneous costs/splits. | Introduce costs, slippage, walk-forward, market impact, and regime shifts in foundations/critique. | Ch. 2, 4 |
| Direct explainable execution/market making is absent locally | Finance surveys cover tasks but no direct local XRL study does. | Mention as a future direction, not an established empirical subsection. | Ch. 4 |
| Portfolio leakage risk | AlphaStock and several XRL papers output weights/allocations. | Put an explicit output-based boundary near the start; keep portfolio discussion concise. | Ch. 1, short Ch. 3 note |
| Forecasting leakage risk | Risk-aware stock-trading unclear PDF is mainly CNN-LSTM-attention forecasting. | Require verified MDP/action/reward before counting any item as trading RL. | Ch. 1 methods note / appendix |
| Paper-quality risk | SHAP Stock and Bridging lack verified metadata; Crypto is a thesis. | Use cautious claims and verify citations before final submission. | Ch. 3-4 |
| Attention overclaim risk | AlphaStock’s attention is an importance signal. | Never present attention as a complete/causal explanation without supporting evaluation. | Ch. 2 or boundary note |

## Non-negotiable writing rules

- Call SHAP, saliency, and Integrated Gradients **attribution/sensitivity**, unless a paper demonstrates causality.
- Do not describe reward penalties or risk-adjusted metrics as an explanation of why a decision took risk.
- Separate empirical trading evidence from surveys, platforms, taxonomies, and general XRL methods.
- Mark analytical interpretations as “Analytical inference”.
- Preserve the strict trading-versus-portfolio boundary throughout the final report.
