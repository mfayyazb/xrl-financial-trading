# Gap and Coverage Map

**Status: PARTIAL.** Gaps reflect the supplied corpus; they are not claims about the entire global literature.

| Gap | Evidence from papers | Why it matters | Future direction | Chapter |
|---|---|---|---|---|
| Few direct XRL trading studies | Four verified direct cases; many DRL-only studies | Limits generalisable claims | Curated benchmark of direct XRL trading agents | 4 |
| Feature attribution dominates | SHAP Stock, Crypto IG/saliency, Bridging SHAP | Does not fully explain sequential policy | Policy summaries and action-consequence explanations | 3, 4 |
| Policy/Q explanation is scarce | ETF dashboard is the clearest direct example | Traders need behavioural rather than only feature views | Policy-surface and trajectory dashboards | 3, 4 |
| Risk-aware control without risk explanation | DeepScalper/Bridging use risk penalties; no decomposition of why risk was taken | Risk is central to financial trust | Reward/risk decomposition, counterfactual risk analysis | 4 |
| No causal/why-not evidence | General XRL has causal/contrastive methods; direct set does not validate them | Attribution is not causality | Counterfactual and causal XRL under regime shifts | 4 |
| Weak explanation evaluation | Fidelity, stability and human utility rarely tested | Attractive visuals can mislead | Perturbation, stability, expert/trader studies | 4 |
| Limited financial realism/deployment | Mostly backtests; costs/splits vary | Performance may not survive live conditions | Walk-forward, slippage/impact, execution and live simulation | 4 |
| Execution and market-making XRL absent locally | Covered primarily by surveys | Important trading decisions are uncovered | Direct studies on order-book and execution explanations | 4 |

