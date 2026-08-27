# تبدیل Background به بدنهٔ Trading-only

| Paper | Current Category | Why Background? | Can Become Core Under Trading-only Scope? | If Yes, Under Which Title? | Reason | Final Decision |
|---|---|---|---|---|---|---|
| Deep Direct RL for Financial Signal Representation and Trading | B | DRL trading بدون XAI | بله | A/B/D/G | agent و reward واقعی دارد | Promote to Core |
| DRL Automated Stock Trading: Ensemble | B | XAI ندارد | بله | A/B/D/G | baseline actor-critic trading | Promote to Core |
| DeepScalper | B | XRL ندارد | بله | C/E | intraday action، reward و risk design | Use in Risk/Reward Section |
| FinRL | B | toolkit است | بله | A/B/D/G | MDP، cost و reproducibility | Keep as Background |
| Dynamic Datasets / FinRL-Meta | B | infrastructure است | خیر | — | environment/data، نه contribution XRL | Keep as Background |
| PRUDEX-Compass | B | evaluation benchmark است | بله | C/E | reliability/risk/explainability axes | Use in Risk/Reward Section |
| Node2Vec-RL Stock Trading | B | XAI ندارد | بله | C/D | risk-adjusted stock trading | Promote to Core |
| Trading/finance surveys | B | survey هستند | خیر | — | مبانی و gapها | Keep as Background |
| General XRL methods (CAPS, causal, reward/temporal decomposition) | C | trading domain ندارند | خیر | A/E | روش‌شناسی توضیح | Use in XRL Methods Section |
| Portfolio XRL papers | D | action=portfolio weight | خیر | — | خارج از مسئلهٔ Trading | Keep as Portfolio Contrast Only |
