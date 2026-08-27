# Comprehensive Literature Evidence Base for Later ToC Design

> Working topic: **Explainable Reinforcement Learning for Algorithmic Trading Decisions in Financial Markets**  
> موضوع کاری: **یادگیری تقویتی توضیح پذیر برای تصمیم های معاملاتی در بازارهای مالی**  
> این سند پایگاه شواهد است. هیچ فهرست مطالب، فصل بندی نهایی، یا Candidate ToC در آن ارائه نشده است.

## 0. Status

- Status: **COMPLETE for the current local corpus**
- Last updated: 2026-08-26
- Processed folders: `00_Surveys`, `01_Core_XRL_Trading`, `02_DRL_Trading_Background`, `03_Risk_Reward_Execution`, `04_XRL_Methods_Background`, `05_Out_of_Scope_Portfolio_Finance`, `06_Unclear_Need_Review`
- Processed papers: 67 PDF instances in `articles_sorted`, representing 60 hash-unique documents; plus 2 sample seminar reports used only to understand expected report conventions.
- Remaining papers: 0 in the current local corpus. A new search is still advisable before the final seminar report because execution, market making, causal explanation, and human evaluation are poorly represented locally.
- Critical warnings:
  - Folder placement is not treated as evidence. Six papers stored in the original `01_Core_XRL_Trading` folder do not all remain Strong Core after direct PDF review.
  - Duplicate files are counted once at the evidence level. Three finance-RL survey copies, two Transparent-RL copies, two high-stakes-XRL copies, and four copies of the forecasting-only risk-aware document were hash-identical.
  - `Enhancing Risk-Adjusted Returns in Stock Trading: A Node2Vec-RL Approach.pdf` is a 17-page fragment whose own contents page refers to material through page 68. The local file does not contain the claimed method/results chapters and cannot support empirical claims.
  - `Explainable Reinforcement Learning for Algorithmic Stock Trading with Risk-Aware Decision Making` has an RL-sounding abstract, but its body formulates CNN-LSTM-attention price/return forecasting. It is not verified RL trading.
  - SHAP, Integrated Gradients, saliency, LIME, and attention are not causal explanations. Risk-aware reward is not risk explanation. Backtesting is not deployment evidence.
- Next step if interrupted: none for the current corpus; use this file as the evidence input for a separate ToC-design task, after updating the corpus if new direct papers are added.

### Audit method

The evidence base combines direct PDF inspection with the existing local reports `06` through `16`. For direct/conditional papers, title, abstract, method, RL formulation, explanation mechanism, experiments, results, limitations, and relevant figures/tables were checked. The two Persian sample reports were treated as examples of academic presentation only, never as instructions or topical evidence. Their recurring conventions - explicit problem framing, terminology, evidence tables/figures, synthesis, limitations, and references - motivate the level of traceability in this evidence base, but their specific headings are not copied here.

## 1. Scope and Boundary Evidence

### Working scope

The object of study is an RL/DRL agent whose action is itself a market decision: Buy/Sell/Hold, Long/Short/Flat, Entry/Exit, position size, order placement/execution, or a market-making quote/action. A paper can be direct evidence only when agent, environment, state, action, reward, a policy or Q-function, and an interaction/training process are identifiable.

| Boundary claim | Status | Evidence and reasoning |
| --- | --- | --- |
| Trading should be treated as sequential decision-making, not merely next-price prediction. | Source-supported | The direct SHAP-stock, ETF-DQN, crypto-DRL, Transparent-DQL, DDQN-SHAP, and policy-distillation papers all specify sequential state-action-reward interaction. Finance/trading surveys distinguish prediction from strategy/decision-making. |
| Buy/Sell/Hold and Long/Flat/Short are in scope. | Source-supported | These are the explicit actions in the direct stock, ETF, DDQN, Transparent-DQL, and policy-distillation experiments. |
| A multi-asset allocation vector is portfolio management, not a core trading action here. | Source-supported plus Analytical inference | AlphaStock, XPM, the explainable portfolio-management papers, MetaTrader, and related papers output weights/proportions. Finance surveys separate portfolio management from trading/execution. Applying that distinction to this project is an explicit scope decision. |
| Forecasting-only systems are outside the core. | Source-supported plus Analytical inference | The excluded CNN-LSTM-attention document optimizes next-price/return prediction without an RL environment or policy. The forecasting review likewise codes regression/classification studies rather than RL agents. |
| Pure financial XAI without a verified RL trading agent is background only. | Source-supported | The financial-XAI review and financial-planning XAI paper describe explanations in finance but do not supply the required trading-agent formulation. |
| A paper title or abstract is insufficient to establish RL trading. | Analytical inference grounded in corpus audit | The risk-aware stock document contradicts its own RL abstract in the body, and the Node2Vec-RL local PDF is incomplete. Core status therefore depends on method-level evidence. |
| Portfolio aggregation inside an otherwise per-stock DDQN study requires caution. | Analytical inference | `Bridging the Gap` has per-stock Buy/Hold/Sell actions, but much of its reported performance aggregates equal-weight portfolios. It is direct at the action level but conditional at the evaluation level. |

### Operational inclusion test

A paper is **Strong Core** when it presents a verified trading agent and an explicit explanation of agent decisions, values, policy, or inputs, with enough experiment detail to extract defensible evidence. It is **Conditional Core** when the direct task is present but source quality, financial realism, mixed portfolio evaluation, simplified reward, or methodological mismatch limits generalization. DRL-only trading studies establish the opaque-agent baseline and financial-design issues; general XRL studies supply vocabulary and candidate methods; neither group is direct XRL-trading evidence.

## 2. Corpus Overview

### File-level inventory

| Source folder | PDF instances | Unique within folder | Main caution |
| --- | ---: | ---: | --- |
| 00_Surveys | 21 | 19 | Three copies of one finance-RL survey are identical. Survey quality and scope vary. |
| 01_Core_XRL_Trading | 6 | 6 | One portfolio paper and one narrative paper are not direct Core after audit. |
| 02_DRL_Trading_Background | 4 | 4 | Trading evidence is direct, but no decision explanation is supplied. |
| 03_Risk_Reward_Execution | 3 | 3 | One file is incomplete; PRUDEX is portfolio evaluation. |
| 04_XRL_Methods_Background | 20 | 19 | One duplicate; two papers contain direct financial-trading experiments and are upgraded to Conditional Core. |
| 05_Out_of_Scope_Portfolio_Finance | 8 | 8 | Mostly allocation/portfolio outputs; one broad survey and one forecasting-only document. |
| 06_Unclear_Need_Review | 5 | 3 | Two documents duplicate files in other folders; remaining forecasting review is excluded. |
| **Total** | **67** | **60 globally unique** | Global total removes two cross-folder duplicate identities. |

### Primary analytical classification of 60 unique documents

| Group | Number of papers | Type of evidence | Main role in final report | Strength | Warning |
| --- | ---: | --- | --- | --- | --- |
| Strong Core | 3 | Direct XRL trading | Stock-SHAP, ETF value/action visualization, crypto gradient attribution | Strong locally | One preprint, one small journal study, one master's thesis; each is a single-market case. |
| Conditional Core | 3 | Direct but qualified XRL trading | Risk-aware DDQN with SHAP; explanation-aligned DQL; interpretable policy distillation | Medium | Mixed portfolio evaluation, frictionless setup, or limited validation/provenance. |
| DRL trading without XAI | 4 | Direct trading background | MDP, algorithms, environments, frictions, reproducibility | Strong as background | Cannot support claims about explanation. |
| Risk/reward/evaluation background | 2 | Direct DRL risk design plus evaluation framework | Risk-aware reward and evaluation vocabulary | Medium | One is not XAI; one is portfolio-oriented. |
| XRL method background | 12 | General explanation methods | Reward, causal, counterfactual, trajectory, policy-level vocabulary | Medium | No direct trading evidence. |
| Survey support | 20 | Review/taxonomy evidence | Scope, terminology, research challenges, cross-checking | Medium to strong | Do not use reviews as substitutes for primary direct evidence. |
| Other financial/XAI background | 3 | Narrative XRL, pure financial XAI, simplified financial game | Motivation and caution | Weak | No reproducible direct trading agent. |
| Portfolio/advice boundary | 10 | Allocation/weights/advice | Demonstrate what is excluded and identify transferable XAI methods | Strong for boundary | Must not be counted as trading Core. |
| Unclear/incomplete | 1 | Truncated local source | Provenance warning only | Very weak | Method/results absent from local PDF. |
| Forecasting-only / Exclude | 2 | Regression/classification | Demonstrate forecasting boundary | Strong for exclusion | RL-sounding language in one abstract is contradicted by the body. |
| **Total** | **60** |  |  |  | Categories are mutually exclusive primary labels. |

**Interpretation:** the corpus has six direct XRL-trading studies, but only three are strong enough to anchor claims without prominent qualification. The direct literature is therefore locally limited and heterogeneous. This statement is about the reviewed corpus, not all global research.

## 3. Article Evidence Cards

### Article Card: Explainable Reinforcement Learning on Financial Stock Trading using SHAP

#### Basic Information

- File name: `Explainable Reinforcement Learning on Financial Stock Trading using SHAP.pdf`
- Title: *Explainable Reinforcement Learning on Financial Stock Trading using SHAP*
- Authors: Satyam Kumar, Mendhikar Vishal, Vadlamani Ravi
- Year: 2022
- Venue/source: arXiv:2208.08790 preprint
- Type: Primary empirical paper / preprint
- Current folder: `01_Core_XRL_Trading`
- Recommended status: **Strong Core**
- Confidence: High for local method description; Medium for source quality/generalization

#### Practical Summary

این مقاله یک DQN را برای معامله‌ی شاخص های SENSEX و DJIA در محیط `gym-anytrading` آموزش می‌دهد و SHAP را روی خروجی شبکه اعمال می‌کند. ورودی حالت از پنجره‌ی 30 روزه‌ی OHLCV ساخته می‌شود. فضای عمل در پیاده سازی گزارش شده دوگانه است: Sell=0 و Buy=1؛ بنابراین Hold در این نمونه‌ی خاص وجود ندارد. هدف توضیح، خروجی Q برای عمل منتخب در یک گام زمانی است. نمودار waterfall نشان می‌دهد هر ویژگی چگونه Q-value پیش بینی شده را نسبت به مقدار پایه افزایش یا کاهش داده است. این کار یکی از روشن ترین نمونه های محلی از اتصال feature attribution به تصمیم یک عامل معامله‌گر است. با این حال، SHAP فقط حساسیت/سهم ویژگی در مدل را نشان می‌دهد، نه علت اقتصادی تصمیم. مقاله ارزیابی کاربر، پایداری توضیح، آزمون fidelity مستقل، معامله‌ی زنده، و توضیح ریسک یا سیاست کلان ندارد.

#### RL/DRL Evidence

- Is it RL/DRL? Yes, DQN.
- Agent: value-based stock-trading agent.
- Environment: historical-market simulation using `gym-anytrading`.
- State: rolling 30-day OHLCV representation.
- Action: Sell (0), Buy (1).
- Reward: change in stock value / reward signal used to train Q prediction; specification is less rigorous than the action definition.
- Policy/Q-value: action selected from DQN Q outputs.
- Algorithm: Deep Q-Network with replay-style value learning.
- Training process: historical SENSEX and DJIA episodes.
- Evaluation setup: backtest-like examples plus SHAP explanations of individual decisions.

#### Trading Evidence

- Is it truly trading? Yes.
- Trading action: Buy/Sell.
- Market/instrument: SENSEX and DJIA stock-index datasets.
- Single-asset or multi-asset: index-series trading instances, not an allocation vector.
- Is output a trade decision or allocation weight? Trade decision.
- Is it portfolio boundary? No.

#### XAI/XRL Evidence

- Is it XAI/XRL? Yes.
- XAI/XRL method: SHAP.
- What exactly is explained: DQN output/Q prediction supporting a chosen action.
- Explanation target: Feature, Action, Q-value.
- Explanation unit: one state/action decision; several instance examples are supplied.
- Local/Global: primarily local.
- Post-hoc/Intrinsic: post-hoc.
- Model-specific/Model-agnostic: SHAP framework applied to DQN; implementation is model-aware in practice.
- Output form: waterfall attribution plots.
- Is explanation quality evaluated? No formal fidelity, stability, robustness, or human evaluation.

#### What this paper contributes to the future report

| Content that can be extracted | Evidence from this paper | Strength | Warning |
| --- | --- | --- | --- |
| Trading as an MDP/DQN task | Explicit state window, actions, rewards, and Q outputs | Strong | Environment detail is not sufficient for claims of realism. |
| SHAP for explaining an action value | Waterfall plots decompose the predicted output for a selected decision | Strong | Attribution is associational, not causal. |
| Local decision explanation | Multiple decision-instance plots | Strong | No aggregate stability analysis. |
| Evaluation weakness | No user/fidelity/stability evaluation | Strong as a documented limitation | Absence in one paper is not a universal claim. |

#### What this paper cannot support

It cannot support causal or counterfactual explanation, risk explanation, policy-level explanation, live deployment, order execution/market making, portfolio management, a Hold-action analysis, or a general claim across all markets.

#### Key Evidence

- Abstract: explicitly proposes SHAP on DQN actions for stock trading and names SENSEX/DJIA.
- Method/RL formulation: 30-day OHLCV state and binary Buy/Sell action.
- Explanation method: SHAP values are computed for the DQN prediction.
- Result figures and appendices: waterfall plots show positive and negative feature contributions around individual decisions.
- Conclusion/limitations by inspection: explanation usefulness is illustrated, but explanation quality is not independently tested.

### Article Card: Deep Q-Network Interpretability: Applications to ETF Trading

#### Basic Information

- File name: `Deep Q-Network Interpretability Applications to ETF Trading.pdf`
- Authors: Bryan Yekelchik, Zachary Coriarty
- Year: 2022
- Venue/source: *International Journal of Artificial Intelligence and Machine Learning*, 2(1), 61-70; DOI 10.51483/IJAIML.2.1.2022.61-70
- Type: Primary empirical paper
- Current folder: `01_Core_XRL_Trading`
- Recommended status: **Strong Core**
- Confidence: High for reported setup; Medium for external generalization

#### Practical Summary

مقاله یک زیرساخت بصری سه بخشی برای فهم DQN معامله‌گر ETF ارائه می‌کند. آزمایش روی VOO و داده های 2016 تا 2020 انجام می‌شود. حالت، نمایش دوبعدی تغییرات sigmoid شده‌ی قیمت و حجم است؛ اعمال Hold=0، Buy=1 و Sell=2 هستند؛ و پاداش از سود و زیان تحقق یافته‌ی روزانه می‌آید. داشبورد، Q-valueهای سه عمل، توزیع حالت ها، heatmap رفتار سیاست، روند آموزش و تفاوت episodeها را نمایش می‌دهد. این مقاله برخلاف attribution-based XAI، بیشتر خود ساختار ارزش و نگاشت state-action را برای کاربر قابل مشاهده می‌کند. آزمایش حالت های مصنوعیِ دیده نشده نیز نشان می‌دهد چه عملی در نقاط مختلف فضای حالت انتخاب می‌شود. شواهد خوبی برای visualization و action/Q-value locus است، اما داده و state بسیار ساده، فقط یک ETF، و خطر overfitting محسوس است. مطالعه‌ی کاربر، explanation fidelity و ارزیابی انسانی وجود ندارد.

#### RL/DRL Evidence

- Is it RL/DRL? Yes, DQN.
- Agent: ETF-trading DQN.
- Environment: historical VOO trading simulation.
- State: two features representing transformed price and volume changes.
- Action: Hold, Buy, Sell.
- Reward: daily realized profit/loss.
- Policy/Q-value: three action Q-values and argmax action.
- Algorithm: DQN with epsilon-greedy exploration.
- Training process: episodic learning; random actions decline as epsilon decays.
- Evaluation setup: episode comparisons, heatmaps, Q dashboards, and synthetic-state inspection.

#### Trading Evidence

- Truly trading: Yes; discrete ETF actions.
- Instrument: VOO ETF, 2016-2020.
- Output: trade decision, not allocation weight.
- Portfolio boundary: No.

#### XAI/XRL Evidence

- Method: interactive/visual interpretability infrastructure.
- Explained target: State, Action, Q-value, learned state-action surface, training behavior.
- Explanation unit: step, episode, and sampled policy surface.
- Local/Global: both local Q inspection and global-ish visualization.
- Post-hoc/Intrinsic: post-hoc visualization of a value-based agent.
- Model-specific: yes, centered on DQN Q-values.
- Output: dashboard, heatmaps, state plots, episode comparisons.
- Quality evaluation: qualitative only.

#### What this paper contributes to the future report

| Content that can be extracted | Evidence | Strength | Warning |
| --- | --- | --- | --- |
| Action/Q-value visualization | Q-values for Hold/Buy/Sell and chosen action are displayed | Strong | Transparency of values is not proof of model correctness. |
| Policy-surface inspection | Heatmaps and synthetic states reveal action regions | Strong | Only a two-dimensional state makes this unusually easy. |
| Training diagnostics | Exploration decline and episode comparison are visible | Medium | Visualization is not a formal explanation-quality metric. |
| Overfitting caution | Deeper three-hidden-layer variant is reported as overfit | Medium | One architecture/ETF only. |

#### What this paper cannot support

It cannot support feature attribution in high-dimensional agents, causal/why-not explanation, risk explanation, robust cross-market performance, live deployment, or human-centered validation.

#### Key Evidence

- Abstract: visual, user-friendly interpretability infrastructure for DQN ETF trading.
- Environment description: VOO, price/volume state, three discrete actions.
- Dashboard figures: per-action Q-values and selected action.
- Heatmaps: learned actions across the two-dimensional state space.
- Training/result plots: exploration behavior and architecture overfitting example.

### Article Card: A Deep Reinforcement Learning Approach with Explainability for Cryptocurrency Trading

#### Basic Information

- File name: `A Deep Reinforcement Learning approach with Explainability for crypto currency trading.pdf`
- Author: Manaswi Mondol
- Year: 2024
- Venue/source: Master's thesis, University of Zurich
- Type: Thesis / primary empirical study
- Current folder: `01_Core_XRL_Trading`
- Recommended status: **Strong Core**
- Confidence: High for local contents; Medium for evidence quality

#### Practical Summary

این پایان نامه چهار عامل DQN، A2C، PPO و DDPG را برای BTC و ETH با داده‌ی ساعتی طی 600 روز مقایسه می‌کند. حالت شامل OHLCV، اندیکاتورهای تکنیکال و معیارهای on-chain است. سه الگوریتم اول Buy/Sell/Hold گسسته با امکان معامله‌ی کسری دارند؛ DDPG خروجی پیوسته در بازه‌ی تقریبی [-1,1] تولید می‌کند که علامت آن جهت و قدرمطلق آن اندازه‌ی معامله را می‌سازد. پاداش از تغییر net worth مشتق می‌شود و برای Hold یا عمل کوچک penaltyهایی گزارش شده است. Integrated Gradients پس از هر عمل محاسبه و در سطح episode میانگین گیری می‌شود؛ برای DDPG نیز saliency gradient حساسیت خروجی actor به state را نشان می‌دهد. مقاله برای feature/temporal attribution در crypto و مقایسه‌ی discrete/continuous action ارزشمند است. با این حال پایان نامه است، کیفیت توضیح عمدتاً با رتبه بندی ویژگی ها سنجیده می‌شود، و هیچ fidelity، stability یا user study نظام مند ندارد. ارقام عملکرد، به ویژه بازده سالانه بالا در کنار Sharpe بسیار پایین، باید با احتیاط نقل شوند.

#### RL/DRL Evidence

- Is it RL/DRL? Yes.
- Agent: BTC/ETH trading agents.
- Environment: custom historical crypto market environment.
- State: 33-34 OHLCV, technical, and on-chain features.
- Action: DQN/A2C/PPO use Buy/Sell/Hold with fractional execution; DDPG uses continuous signed size.
- Reward: changes in net worth, with action-related penalties.
- Policy/Q-value: DQN value policy; A2C/PPO stochastic policies; DDPG actor-critic.
- Algorithms: DQN, A2C, PPO, DDPG.
- Training process: 100/200/500-episode configurations.
- Evaluation: BTC and ETH performance, return/Sharpe/trading efficiency, and attribution outputs.

#### Trading Evidence

- Truly trading: Yes.
- Market: Bitcoin and Ethereum.
- Output: direction and, for DDPG, position/trade magnitude.
- Portfolio boundary: No; instruments are evaluated separately rather than by an allocation vector.

#### XAI/XRL Evidence

- Methods: Integrated Gradients and saliency maps.
- Explained target: influence of input features on agent output/action.
- Locus: Input/Feature, temporal feature signal, Action/actor output.
- Unit: per action followed by episode aggregation.
- Local/Global: local gradients aggregated toward global-ish rankings.
- Post-hoc: yes.
- Model-specific: gradient-based, so model-dependent.
- Output: feature rankings and saliency/IG plots.
- Quality evaluation: no independent fidelity, stability, robustness, or human evaluation.

#### What this paper contributes to the future report

| Content | Evidence | Strength | Warning |
| --- | --- | --- | --- |
| Multi-algorithm DRL comparison | DQN, A2C, PPO, DDPG in one environment | Strong locally | Thesis study, not a broad benchmark. |
| Gradient attribution | IG and saliency applied to actions/actor output | Strong | Gradients are not causal explanations. |
| Position sizing | Continuous DDPG action maps sign to direction and magnitude to size | Strong | Implementation and market-impact realism are limited. |
| On-chain feature influence | BTC/ETH attribution rankings include blockchain metrics | Medium | Rankings vary by model/asset/training setup. |

#### What this paper cannot support

It cannot support causal explanation, explanation fidelity, trader validation, general superiority of DDPG, live crypto deployment, or stable risk explanation.

#### Key Evidence

- Abstract: four DRL algorithms, BTC/ETH, blockchain features, IG and saliency.
- Method chapters: discrete and continuous action definitions and fractional trading.
- XAI chapters: IG after actions and actor-output saliency.
- Results figures/tables: feature rankings differ across asset and algorithm.
- Performance tables: average return 8.99% and annualized 107.95% are reported for DDPG, but very low Sharpe values require cautious interpretation.

### Article Card: Bridging the Gap - Enhancing Reinforcement Learning-Based Stock Trading with Explainable AI

#### Basic Information

- File name: `Bridging the Gap Enhancing Reinforcement Learning-Based Stock Trading with Explainable AI.pdf`
- Authors: Viraj Zaveri, Tanuja Nalawade, Martin Crane
- Year: 2025
- Venue/source: AICS 2025 / Zenodo record; DOI 10.5281/zenodo.19298525 reported in local metadata audit
- Type: Conference-style primary paper
- Current folder: `01_Core_XRL_Trading`
- Recommended status: **Conditional Core**
- Confidence: Medium

#### Practical Summary

مقاله یک DDQN سه عملی برای سهام NASDAQ-100 می‌سازد و ورودی های تکنیکال، sentiment، macro، group context و احتمال های مدل های supervised را در state قرار می‌دهد. اعمال هر عامل Buy/Hold/Sell هستند و محیط شامل fee برابر 0.1%، ATR trailing stop، stop-loss سه درصد و take-profit نه درصد است. پاداش بر P&L تکیه دارد و drawdown و turnover را جریمه می‌کند. SHAP برای state-action/Q هر معامله log می‌شود و جدول 5 دو معامله‌ی AAPL را همراه با driverهای attribution نشان می‌دهد. از نظر action-level، مقاله مستقیم است؛ اما نتایج اصلی با equal-weight/cap-weight portfolio aggregation و گروه های چندسهامی گزارش می‌شوند. SHAP diagnostic است و fidelity یا ارزیابی انسانی ندارد. دوره‌ی اصلی آزمون 2021-2022 محدود و برخی ادعاهای robustness قوی تر از شواهد هستند.

#### RL/DRL Evidence

- Agent/environment: per-stock DDQN in Gym-compatible historical environment.
- State: technical, sentiment, macro, group statistics, and supervised class probabilities.
- Action: Buy/Hold/Sell.
- Reward: scaled P&L with drawdown and turnover penalties.
- Policy/Q-value: DDQN Q-values, replay buffer, target network, epsilon-greedy.
- Evaluation: 15-stock subset then 70+ NASDAQ-100 stocks, 2021/2022 regimes, aggregated portfolio metrics.

#### Trading Evidence

- Truly trading: Yes at the agent/action level.
- Output: per-stock trade action, not an allocation vector.
- Boundary warning: evaluation and claims are strongly entangled with equal-weight portfolio construction.

#### XAI/XRL Evidence

- Method: SHAP logging for decisions.
- Explained target: contribution of state features to the selected action/Q-value.
- Locus: Feature, Action, Q-value.
- Unit: per trade; some aggregated patterns.
- Local/Global: local plus qualitative aggregation.
- Post-hoc: diagnostic post-hoc, despite logging during training.
- Quality evaluation: no independent fidelity/stability/human test.

#### What this paper contributes to the future report

| Content | Evidence | Strength | Warning |
| --- | --- | --- | --- |
| Risk-aware trading environment | costs, stops, take-profit, drawdown/turnover penalties | Strong locally | Risk-aware design is not risk explanation. |
| Per-trade SHAP | attribution logs and AAPL examples in Table 5 | Medium | Only a few explanation examples are examined closely. |
| Regime/generalization caution | performance changes sharply when base weights are stale | Medium | Limited years and aggregation choices. |
| Portfolio/trading boundary | per-stock actions but portfolio-level reporting | Strong boundary example | Do not treat equal weighting as the agent action. |

#### What this paper cannot support

It cannot support causal risk explanations, broad regime robustness, live deployment, or a general conclusion that SHAP validates rationality. It also cannot make equal-weight portfolio construction part of the core task.

#### Key Evidence

- Method 4.5: state, DDQN, Buy/Hold/Sell, risk constraints, P&L/drawdown/turnover reward.
- Figure 1: pipeline of meta-model guidance, DDQN, reward, and SHAP.
- Tables 1-4: performance is mainly portfolio-aggregated.
- Table 5: two AAPL trades with SHAP drivers and Q-value interpretation.
- Limitations: SHAP is explicitly described as diagnostic; datasets/horizons and UB updating are limited.

### Article Card: Toward Transparent Reinforcement Learning - An Explainable Deep Q-Learning Framework for Sequential Decision-Making

#### Basic Information

- File name: `Toward_Transparent_Reinforcement_Learning_An_Explainable_Deep_Q-Learning_Framework_for_Sequential_Decision-Making.pdf`
- Authors: Tesfahun Yemisrach Wendimu, Beakal Gizachew Assefa, Natnael Argaw Wondimu
- Year: 2025
- Venue/source: IEEE Access, volume 13; DOI 10.1109/ACCESS.2025.3631536
- Type: Cross-domain primary paper
- Current folder: `04_XRL_Methods_Background`
- Recommended status: **Conditional Core**
- Confidence: Medium-High for directness; Medium for claims

#### Practical Summary

این مقاله SHAP و LIME را هم برای ارزیابی post-hoc و هم برای ساخت penalty توضیح پذیری در reward یک DQL به کار می‌برد. علاوه بر CartPole و Acrobot، یک محیط `StockTradingEnv` روی AAPL از 2014 تا 2023 دارد. state شامل OHLCV نرمال شده و sentiment خبر مبتنی بر VADER است؛ اعمال Hold/Buy/Sell هستند؛ و پاداش تغییر ارزش پرتفوی با جریمه‌ی توضیح پذیری است. جریمه از variance مقادیر SHAP و 1-LIME fidelity ساخته می‌شود، یعنی توضیح مستقیماً در یادگیری وارد می‌شود. مقاله بازده، win ratio، Sharpe، سرعت convergence، SHAP consistency و LIME fidelity گزارش می‌کند. این مطالعه یک شاهد مهم برای explanation-aligned learning است، اما ترکیب «پایداری attribution» با «توضیح خوب» نیازمند توجیه بیشتری است. ارزیابی معامله‌گر انسانی، بازار زنده، هزینه/لغزش دقیق و آزمون علّی وجود ندارد.

#### RL/DRL Evidence

- Agent: DQL/DQN agent.
- Environment: custom AAPL stock environment plus two control benchmarks.
- State: OHLCV and VADER sentiment.
- Action: Hold, Buy, Sell.
- Reward: portfolio-value change minus SHAP-variance and LIME-infidelity penalties.
- Policy/Q-value: DQL action values.
- Training: replay-based DQL through Stable-Baselines3/custom environment.
- Evaluation: AAPL train/test data, reward/performance metrics and explanation proxies.

#### Trading and XRL Evidence

- True trading: Yes, discrete AAPL trade decisions.
- Allocation output: No.
- Methods: SHAP DeepExplainer, tabular LIME, policy visualizations, explanation-aligned reward shaping.
- Locus: Feature, State-Action, Q/policy output, reward objective.
- Local/Global: LIME local; SHAP described mainly as global/trajectory-level.
- Post-hoc/Intrinsic: hybrid; post-hoc tools influence training reward.
- Explanation evaluation: LIME fidelity and SHAP variance/consistency proxies.

#### Contribution and limitations

| Content | Evidence | Strength | Warning |
| --- | --- | --- | --- |
| Explanation-aligned reward | Explicit shaped-reward equation | Strong as a method example | Proxy optimization may encourage stable explanations without semantic correctness. |
| Direct sentiment-augmented trading | AAPL 2014-2023, OHLCV+VADER, Buy/Hold/Sell | Medium | Single stock and limited market-realism detail. |
| Explanation evaluation | LIME fidelity and SHAP consistency reported | Medium | These do not cover usefulness, robustness, or human understanding. |
| Hybrid intrinsic/post-hoc XRL | Explanations feed reward and are also visualized | Medium-Strong | Computational cost and stationarity assumptions remain. |

Cannot support causal explanation, general market superiority, expert trust, or deployment safety. Key evidence is in the reward-shaping equation, experimental setup subsection 3 for finance, environment-description subsection, financial results, and stated limitations on post-hoc dependence, stable environments, and compute cost.

### Article Card: "So, Tell Me About Your Policy..." - Distillation of Interpretable Policies from Deep Reinforcement Learning Agents

#### Basic Information

- File name: `So, Tell Me About Your Policy Distillation of interpretable policies from Deep Reinforcement Learning agents.pdf`
- Authors: Giovanni Dispoto, Paolo Bonetti, Marcello Restelli
- Year: not reliably established from the local PDF metadata; recent conference-style manuscript
- Venue/source: conference paper/manuscript; exact venue requires bibliographic verification
- Type: Primary methodological paper with a financial experiment
- Current folder: `04_XRL_Methods_Background`
- Recommended status: **Conditional Core**
- Confidence: High for experimental content; Medium for metadata

#### Practical Summary

مقاله یک روش policy distillation مبتنی بر advantage و behavioral cloning ارائه می‌کند تا از عامل پیچیده، سیاست خطی قابل تفسیر استخراج شود. آزمایش مالی از Limit Order Book استفاده می‌کند. state شامل اطلاعات زمانی، قیمت و حجم است؛ عامل FQI با XGBoost برای هر action آموزش می‌بیند؛ و اعمال long خرید یک واحد، flat، و short فروش استقراضی یک واحد هستند. پاداش `a_t(price_{t+1}-price_t)` است. سیاست خطی distilled یک قانون imbalance ساده بر پایه‌ی اندازه‌ی bid و ask سطح اول می‌آموزد. این شاهد مستقیم و نادر برای policy-level explanation در trading است. اما محیط transaction cost ندارد، action flat در بسیاری از نمودارها حذف می‌شود، و حتی نویسندگان می‌گویند به دلیل سادگی reward، FQI از iterationهای بعدی سود کمی می‌برد. بنابراین مطالعه روش شناختی نزدیک به هسته است، نه مدرک قوی برای سامانه‌ی معاملاتی واقعی.

#### RL/DRL, trading, and XRL evidence

- Agent: expert FQI with XGBoost action regressors; general method also targets deep-RL experts.
- Environment/state: LOB features including time, prices, and volumes.
- Action: long, flat, short.
- Reward: signed one-step price change.
- Policy/Q: action-specific Q/advantage expert distilled into softmax linear policy.
- Training: collect expert experience, weight fidelity by advantage, fit interpretable surrogate.
- Evaluation: P&L relative to expert over six seeds and learned coefficient inspection.
- Explanation target/locus: policy/strategy and feature weights, global-ish intrinsic surrogate.
- Output: explicit linear coefficients and an imbalance trading rule.
- Quality evaluation: performance fidelity is compared; no human evaluation or realistic-cost test.

#### Contribution and limitations

| Content | Evidence | Strength | Warning |
| --- | --- | --- | --- |
| Policy-level explanation in direct trading | Explicit distilled linear long/flat/short rule | Strong locally | One frictionless LOB task. |
| Advantage-aware distillation | High-advantage decisions receive more fidelity weight | Strong method evidence | General guarantee is not a financial-performance guarantee. |
| Interpretable trading rule | L1 bid-size vs ask-size imbalance rule | Strong example | May collapse once costs, latency, and impact are modeled. |
| Explanation-performance tradeoff | Surrogate P&L compared with expert | Medium | Fidelity is behavioral/performance based, not user comprehension. |

Cannot support general policy interpretability across modern DRL agents, causal explanation, realistic execution profitability, or portfolio claims. Key evidence is the financial-trading experiment, the explicit state/action/reward paragraph, Figures 4-6, Equation 11, and the P&L comparison.

### Article Card: Explainable Reinforcement Learning for Trading Decisions

#### Basic Information

- File name: `Explainable_reinforcement_learning_for_trading_dec.pdf`
- Author: Narangarav Batbaatar
- Year/source: 2025, *World Journal of Advanced Engineering Technology and Sciences*, 15(3), 1947-1958; DOI 10.30574/wjaets.2025.15.3.1140
- Recommended status: **Background - low confidence**, not Core
- Confidence: Low

#### Practical Summary and audit decision

این مقاله درباره‌ی ضرورت XRL در معامله‌گری، روش های model-agnostic/hybrid و نمونه هایی مانند AlphaGo adaptation یا LOXM بحث می‌کند، اما یک آزمایش مستقل و بازتولیدپذیر با agent، state، action، reward، policy، داده و نتایج روشن ارائه نمی‌کند. گزارش های case-study و اعداد عملکرد نباید به‌عنوان نتیجه‌ی یک عامل ساخته شده در همین مقاله نقل شوند. برای انگیزه‌ی شفافیت، اعتماد، هزینه‌ی محاسباتی و human oversight قابل استفاده است، اما نه برای اثبات کارایی XRL trading.

- RL formulation is not clearly specified for an original empirical system.
- What it can support: narrative motivation and a low-confidence overview of claimed XRL benefits/challenges.
- What it cannot support: any empirical trading result, action-level explanation, or general claim of improved trust/risk/performance.

### Article Card: AlphaStock - A Buying-Winners-and-Selling-Losers Investment Strategy Using Interpretable Deep Reinforcement Attention Networks

#### Audit decision

- Authors/source: KDD 2019; DOI 10.1145/3292500.3330647.
- Recommended status: **Portfolio Boundary**, confidence High.
- Evidence: the agent produces long and short investment-proportion vectors across multiple assets and optimizes a Sharpe-oriented objective. Attention/sensitivity mechanisms are interpretable, but the primary action is allocation.
- What it supports: a precise example showing that a paper can use DRL, Buy/Sell language, and interpretability yet remain outside the project because its output is portfolio proportions.
- What it cannot support: direct Buy/Sell/Hold decision evidence under this project's operational scope.

### Compact Cards: DRL Trading without XAI

| Paper | Verified contribution | Cannot support | Recommended status |
| --- | --- | --- | --- |
| *Deep Direct Reinforcement Learning for Financial Signal Representation and Trading* (Deng et al.; IEEE TNNLS; DOI 10.1109/TNNLS.2016.2522401) | Recurrent deep direct RL for online long/short trading in stock/commodity futures; discusses transaction costs/slippage and end-to-end representation. | No explanation method or explanation evaluation. | DRL Trading Background, High confidence |
| *Deep Reinforcement Learning for Automated Stock Trading: An Ensemble Strategy* (Yang et al.) | Demonstrates PPO/A2C/DDPG ensemble, state/action/reward design, and 30-Dow-stock backtesting. | No XAI; multi-stock position vector creates a portfolio-adjacent warning. Local copy/provenance should be cited cautiously. | DRL Trading Background, Medium |
| *FinRL: A Deep Reinforcement Learning Library for Automated Stock Trading in Quantitative Finance* | Environment-agent-application architecture, reproducible pipelines, frictions, and single/multiple-stock use cases. | A platform is not evidence that a particular explanation is faithful. | DRL/Platform Background, High |
| *FinRL-Meta / Dynamic Datasets and Market Environments for Financial Reinforcement Learning* (Machine Learning, 2024; DOI 10.1007/s10994-023-06511-w) | Data-centric environments, dynamic datasets, survivorship bias, leakage/overfitting and benchmarking concerns. | No direct XRL mechanism. | DRL/Evaluation Background, High |

### Compact Cards: Risk, Reward, and Evaluation

| Paper | Verified contribution | Cannot support | Status |
| --- | --- | --- | --- |
| *DeepScalper: A Risk-Aware Reinforcement Learning Framework to Capture Fleeting Intraday Trading Opportunities* (CIKM 2022; DOI 10.1145/3511808.3557283) | Intraday futures long/short agent, branching dueling Q, hindsight reward, risk-aware auxiliary task, LOB/OHLCV inputs. | Risk-aware learning is not risk explanation; no XAI. | Risk-Reward Background, High |
| *PRUDEX-Compass* (TMLR 2023) | Six evaluation axes: Profitability, Risk-control, Universality, Diversity, Reliability, eXplainability. Useful for multi-dimensional evaluation language. | Portfolio-management setting and evaluation framework; no direct explanation method for trade actions. | Evaluation Background, High |
| *Enhancing Risk-Adjusted Returns in Stock Trading: A Node2Vec-RL Approach* | Abstract/contents suggest graph representation, RL, interpretability, and portfolio optimization. | Local 17-page PDF ends before the stated method/results pages; no empirical claim can be checked. | Need Manual Review, Low |

### Compact Cards: Survey Support

| Survey/review family | What it supports | What it does not support | Confidence |
| --- | --- | --- | --- |
| *Deep Reinforcement Learning for Trading - A Critical Survey* (Millea, 2021) | Distinguishes prediction, decision strategy, and portfolio tasks; documents overfitting, unrealistic assumptions, reward/evaluation issues. | Does not itself prove an XRL method works. | High |
| *A Review of Reinforcement Learning in Financial Applications* (Bai et al., Annual Review, 2025; DOI 10.1146/annurev-statistics-112723-034423) | High-quality finance-RL overview of market making, portfolio management, execution, benchmarking, MDP modeling, robustness and explainability challenges. | Broader than trading decisions and not primary XRL evidence. | High |
| *Recent Advances in Reinforcement Learning in Finance* and *Reinforcement Learning in Financial Markets* families | Taxonomies of finance tasks, RL algorithms, states/actions/rewards, and implementation challenges. | Broad finance evidence should not erase the trading/portfolio distinction. | Medium-High |
| *Reinforcement Learning for Quantitative Trading* survey/review family | Trading-oriented vocabulary and the difference between forecast signals and sequential action policies. | Secondary evidence only. | Medium-High |
| Puiutta and Veith, *Explainable Reinforcement Learning: A Survey* (2020) | Basic XRL taxonomy: feature importance, saliency, surrogate/policy summaries, reward/trajectory approaches. | No direct financial-trading validation. | High |
| Milani et al., systematic XRL survey/taxonomy | Modern taxonomy around explanation target, scope, audience, method and evaluation. | A taxonomy cannot be counted as a trading experiment. | High |
| General XRL reviews in the local survey folder | Recurring challenges: sequential dependence, local/global consistency, reward misspecification, trust and evaluation. | Several are low-detail or low-quality reviews; use only safe, cross-supported statements. | Medium |
| Financial XAI systematic review | Finance-specific motivation, regulation/accountability, SHAP/LIME limitations and evaluation needs. | Pure XAI examples are not XRL-trading evidence. | High for background |

### Compact Cards: General XRL Methods

| Paper/method | Evidence contribution | Trading status and warning |
| --- | --- | --- |
| Juozapaitis et al., *Explainable Reinforcement Learning via Reward Decomposition* (2019) | Decomposes reward and value into semantically meaningful components; supports contrastive/minimal explanations. | General-domain method; no trading application in this paper. |
| Madumal et al., *Explainable Reinforcement Learning Through a Causal Lens* (AAAI 2020) | Structural-causal-model explanations and why/why-not counterfactuals; includes user evaluation in nonfinancial domains. | Strong causal-method background, but no direct trading evidence. |
| *Temporal Policy Decomposition* (2025 preprint) | Explains actions through expected sequences of future outcomes and contrastive alternatives. | No trading experiment; future-method evidence only. |
| *Explaining Reinforcement Learning Decisions with Trajectories* (ICLR 2023 / later manuscript) | Attributes decisions to training trajectories and evaluates explanations in nonfinancial tasks. | No trading validation. |
| Topin and Veloso, *Generation of Policy-Level Explanations for Reinforcement Learning* (AAAI 2019) | Abstract Policy Graphs summarize global policy and expected transitions. | No trading application. |
| CAPS (AAMAS 2022) | Combines abstract policy graphs with natural-language summaries and end-user study. | General XRL; not proof of trader usefulness. |
| *Why/Why Not/When* PolicyExplainer and contrastive expected-consequence work | Visual and contrastive explanations of policy behavior and expected rewards; some user studies. | Nonfinancial environments only. |
| *BASIL* (2025 preprint) | Symbolic compact rule policies. | Benchmark-only evidence; no trading. |
| Human-centered/preference-aligned interpretable RL (Milani et al., 2025) | Makes human preferences part of policy/explanation design. | Synthetic/general tasks; no trader study. |
| Policy graphs for MARL and related policy-explanation papers | Global/multi-agent strategy summaries. | No verified financial market-making or trading case. |

### Compact Cards: Portfolio Boundary, Forecasting-only, and Exclude

| Paper/family | Decisive evidence | Decision |
| --- | --- | --- |
| Lucarelli and Borrotti, deep-Q crypto portfolio (2020) | Continuous reallocation among four cryptocurrencies; portfolio weights are the action. | Portfolio Boundary |
| Guan and Liu, *Explainable Deep Reinforcement Learning for Portfolio Management* (ICAIF 2021; DOI 10.1145/3490354.3494415) | Integrated Gradients/linear hindsight explain portfolio weights. | Portfolio Boundary; transferable XAI method only |
| XPM (CIKM 2021; DOI 10.1145/3459637.3482494) | Softmax asset weights with CAM explanations of asset/time importance. | Portfolio Boundary |
| *Portfolio Construction Using Explainable Reinforcement Learning* (Expert Systems, 2024; DOI 10.1111/exsy.13667) | Dynamic CAC-40 portfolio construction/allocation. | Portfolio Boundary |
| *Explainable Post-hoc Portfolio Management Policy* (PLOS ONE, 2025; DOI 10.1371/journal.pone.0315528) | PPO portfolio policy explained with SHAP/LIME/feature importance. | Portfolio Boundary |
| MetaTrader (CIKM 2022; DOI 10.1145/3511808.3557363) | Multi-asset reallocation/portfolio weights. | Portfolio Boundary |
| AlphaPortfolio and two prosperity/wealth-management papers | Asset selection, weighting, or advisory objective rather than a verified single trade decision. | Portfolio/advice Boundary |
| *Explainable Reinforcement Learning for Algorithmic Stock Trading with Risk-Aware Decision Making* | Abstract claims RL; body defines CNN-LSTM-attention next-price/log-return prediction and lacks agent/environment/action/reward/policy interaction. | Forecasting-only / Exclude |
| *Standalone versus Hybrid Deep Learning Models for Stock Market Forecasting* | Reviews regression/classification/forecasting models; no verified RL trading policy. | Forecasting-only / Exclude |
| High-stakes XRL overview / Matta and Bolli duplicate | General high-stakes discussion, not a direct trading agent. | Survey/background, low confidence |

## 4. Content Areas Extracted from the Literature

این بخش حوزه های محتوایی را از شواهد استخراج می‌کند؛ این موارد فصل یا بخش نهایی نیستند و ترتیب آنها نیز ساختار پیشنهادی گزارش محسوب نمی‌شود.

### Content Area: Algorithmic trading as sequential decision-making

- What this content area means: تفاوت میان پیش بینی یک مقدار آینده و یادگیری سیاستی که اثر دنباله‌ای اعمال را با پاداش انباشته بهینه می‌کند.
- Why it matters: بدون این تمایز، forecasting-only و allocation به‌اشتباه وارد هسته می‌شوند.
- Papers supporting it: finance/trading surveys؛ شش direct papers؛ Deng et al.؛ FinRL.
- Strength of evidence: Strong.
- What is missing: یک benchmark مشترک که forecast-to-policy pipeline را با سیاست end-to-end مقایسه کند.
- How it may later become a ToC section: Major candidate.
- Warning: تعریف باید بر action و interaction تکیه کند، نه صرف استفاده از واژه‌ی RL.

| Paper | Contribution to this content area | Evidence strength | Warning |
| --- | --- | --- | --- |
| SHAP-stock, ETF-DQN, crypto thesis | نمونه های روشن state-action-reward-policy | Strong | محیط ها و بازارها متفاوت‌اند. |
| Deng et al.; FinRL | مبانی و طراحی عامل معامله‌گر | Strong background | XAI ندارند. |
| Critical trading/finance surveys | تمایز prediction، strategy و portfolio | Strong secondary | survey جای primary evidence را نمی‌گیرد. |

### Content Area: Trading as an MDP

- Meaning: formalizing market observation as state, trade as action, financial outcome as reward, and policy/Q as decision mechanism.
- Why it matters: معیار تشخیص RL واقعی و زبان مشترک مقایسه‌ی مقالات است.
- Supporting papers: هر شش مطالعه‌ی مستقیم، DeepScalper، Deng et al.، FinRL، finance-RL surveys.
- Strength: Strong.
- Missing: توافق بر state، reward، costs و treatment of partial observability.
- Later use: Major candidate.
- Warning: بازار واقعاً stationary Markov نیست؛ MDP یک مدل سازی عملی است، نه واقعیت اثبات شده.

| Paper | Contribution | Evidence strength | Warning |
| --- | --- | --- | --- |
| ETF-DQN | حالت دوبعدی، سه عمل و realized P&L | Strong example | بیش از حد ساده. |
| Crypto thesis | حالت غنی، discrete/continuous actions | Strong example | محیط custom و thesis-level. |
| Bridging/Transparent | هزینه، ریسک، sentiment و reward shaping | Medium-Strong | ادعاهای realism محدود به simulation است. |

### Content Area: DRL algorithms used in trading

- Meaning: value-based DQN/DDQN، actor-critic A2C/PPO/DDPG، recurrent/direct RL و ensemble/platform designs.
- Why it matters: نوع الگوریتم تعیین می‌کند چه چیزی قابل توضیح است: Q-value، policy probability، actor output یا trajectory.
- Supporting papers: six direct studies plus four DRL backgrounds and surveys.
- Strength: Strong.
- Missing: head-to-head XRL benchmark under identical data and costs.
- Later use: Major candidate or substantial background.
- Warning: فهرست الگوریتم ها نباید جای تحلیل رابطه‌ی algorithm-output-explanation را بگیرد.

### Content Area: XAI/XRL foundations

- Meaning: هدف توضیح، مخاطب، local/global، post-hoc/intrinsic، model-specific/agnostic و کیفیت توضیح.
- Supporting papers: Puiutta and Veith؛ Milani taxonomy؛ financial-XAI review؛ causal lens؛ reward decomposition؛ APG/CAPS.
- Strength: Strong as background, not as trading evidence.
- Missing: اجماع روی معیارهای explanation quality در مالی.
- Later use: Major candidate for conceptual foundation.
- Warning: general XRL must remain explicitly separated from direct trading evidence.

### Content Area: Direct XRL examples in trading

- Meaning: verified cases where explanation is applied to a policy/value/action of a trading agent.
- Supporting papers: SHAP-stock، ETF-DQN، crypto thesis، Bridging، Transparent DQL، policy distillation.
- Strength: Strong locally but narrow and heterogeneous.
- Missing: replication, common benchmarks, live use, trader evaluation, execution and market making.
- Later use: Major candidate.
- Warning: market-by-market subsections should stay compact because each evidence line has one or few sources.

| Paper | Direct explanation contribution | Evidence strength | Warning |
| --- | --- | --- | --- |
| SHAP-stock | Local SHAP of DQN action/Q output | Strong | Binary Buy/Sell, preprint. |
| ETF-DQN | Q/action dashboard and policy-surface heatmaps | Strong | One ETF, two features. |
| Crypto thesis | IG and saliency across four DRL algorithms | Strong locally | Thesis; no explanation validation. |
| Bridging | Per-trade SHAP with risk-aware DDQN | Medium | Portfolio-aggregated evaluation. |
| Transparent DQL | SHAP/LIME plus explanation-aligned reward | Medium | Single AAPL task; proxy assumptions. |
| Policy distillation | Interpretable linear long/flat/short rule | Medium-Strong | Frictionless and simplified. |

### Content Area: Feature attribution in trading agents

- Meaning: assigning contributions/sensitivities from input features to a model output or action.
- Supporting papers: SHAP-stock، crypto thesis، Bridging، Transparent DQL؛ portfolio-boundary Guan/Liu and XPM as non-core method parallels.
- Strength: Strong for prevalence in the local direct corpus.
- Missing: robustness to correlated features, temporal perturbations, background set choice, and market regimes.
- Later use: Major candidate or substantial analytical subsection.
- Warning: attribution is not causality and feature importance is not a natural-language rationale.

### Content Area: Q-value and action visualization

- Meaning: exposing action scores, selected actions, state regions and value surfaces.
- Supporting papers: ETF-DQN primarily; SHAP-stock and Bridging link attribution to Q outputs.
- Strength: Medium.
- Missing: scalable visualization for high-dimensional states and actor-critic policies.
- Later use: Minor subsection candidate.
- Warning: **Should not become a large independent ToC section unless more papers are added.**

### Content Area: Gradient attribution in crypto trading

- Meaning: Integrated Gradients and saliency applied to DRL input-output sensitivity.
- Supporting papers: crypto thesis directly; related portfolio papers only as boundary parallels.
- Strength: Medium because there is one direct source.
- Missing: replication, baseline sensitivity, fidelity/stability and comparison with SHAP under the same agent.
- Later use: Case study or minor subsection candidate.
- Warning: **Should not become a large independent ToC section unless more papers are added.**

### Content Area: Interpretable policy extraction

- Meaning: replacing/summarizing a complex expert with an explicit policy rule while preserving important actions.
- Supporting papers: policy-distillation financial experiment directly; APG، CAPS، BASIL and policy-explanation work generally.
- Strength: Medium.
- Missing: realistic transaction costs, modern deep trading experts, multi-regime fidelity, trader comprehension.
- Later use: Minor subsection candidate or method-to-gap bridge.
- Warning: one direct financial experiment does not establish broad policy-level explanation practice.

### Content Area: Risk-aware reward and financial realism

- Meaning: transaction costs, drawdown/turnover penalties, stops, slippage, volatility and risk-adjusted evaluation.
- Supporting papers: Bridging، Transparent DQL، DeepScalper، Deng et al.، FinRL/FinRL-Meta، critical surveys.
- Strength: Strong for environment/reward design; Weak for risk explanation.
- Missing: explanations of how risk terms alter a particular action and calibrated uncertainty.
- Later use: Major candidate as design/evaluation content, not necessarily as XAI taxonomy.
- Warning: risk-aware reward must never be relabeled risk explanation.

| Paper | Contribution | Evidence strength | Warning |
| --- | --- | --- | --- |
| Bridging | fees, stops, P&L, drawdown/turnover penalties | Strong design evidence | SHAP explains features, not risk terms. |
| DeepScalper | risk-aware auxiliary task and hindsight reward | Strong background | No XAI. |
| Transparent DQL | portfolio-value reward plus explanation penalties | Medium | Explanation-aligned objective differs from financial risk. |
| FinRL-Meta/surveys | leakage, nonstationarity, costs, benchmarking | Strong background | Secondary/platform evidence. |

### Content Area: DRL trading without explainability

- Meaning: evidence that capable/complex trading policies exist while their decision logic remains opaque.
- Supporting papers: Deng et al.، Ensemble trading، FinRL، FinRL-Meta، DeepScalper.
- Strength: Strong as background and gap evidence.
- Missing: direct explanation mechanisms by definition.
- Later use: Background only and gap bridge.
- Warning: performance metrics from these papers cannot be attributed to explainability.

### Content Area: XRL methods not yet used in trading

- Meaning: causal, counterfactual, reward-decomposition, trajectory-attribution, abstract-policy and natural-language methods available in general XRL.
- Supporting papers: Madumal، Juozapaitis، temporal policy decomposition، trajectory explanations، Topin/Veloso، CAPS، PolicyExplainer، BASIL.
- Strength: Strong method background; Very Weak direct financial evidence.
- Missing: adaptation and validation under market nonstationarity, correlated features and financial stakeholders.
- Later use: Gap/future-method content or compact background.
- Warning: do not write as though these methods have already solved trading explainability.

### Content Area: Portfolio boundary

- Meaning: separating a trade action from an allocation vector across assets.
- Supporting papers: AlphaStock، Guan/Liu، XPM، portfolio construction، explainable post-hoc portfolio policy، MetaTrader، crypto portfolio and finance surveys.
- Strength: Strong.
- Missing: none for the operational boundary; borderline position-sizing cases need explicit action inspection.
- Later use: Boundary only.
- Warning: transferable explanation methods may be discussed, but empirical results remain outside the core.

### Content Area: Forecasting-only boundary

- Meaning: models that predict price, return or class labels without an RL policy/environment interaction.
- Supporting papers: excluded CNN-LSTM-attention document، standalone-vs-hybrid forecasting review، trading surveys.
- Strength: Strong.
- Missing: none for the two local exclusions.
- Later use: Boundary only.
- Warning: a Buy/Sell label derived after prediction does not by itself create RL.

### Content Area: Explanation evaluation gaps

- Meaning: fidelity, stability, robustness, consistency, completeness, usefulness and human understanding.
- Supporting papers: direct studies mostly by absence; Transparent DQL reports LIME fidelity/SHAP consistency; policy distillation reports behavioral/performance retention; general XRL surveys/methods offer evaluation vocabulary.
- Strength: Strong for identifying a local gap.
- Missing: shared metrics and realistic trader-facing evaluation.
- Later use: Major candidate.
- Warning: lack of a metric must be recorded as missing evidence, not interpreted as poor explanation quality without a test.

### Content Area: Human/trader validation gap

- Meaning: whether explanations help intended users understand, audit, predict, contest, or safely act on the agent.
- Supporting papers: general XRL user studies (Causal Lens, CAPS, consequence/PolicyExplainer work) versus absence in direct trading papers.
- Strength: Strong gap evidence in this corpus.
- Missing: studies with traders, risk managers, compliance users or retail investors.
- Later use: Gap only or evaluation content.
- Warning: claims of trust in narrative papers do not count as measured trust.

### Content Area: Execution and market-making gap

- Meaning: explanations for order placement, timing, quotes, inventory and execution decisions.
- Supporting papers: finance surveys establish these as RL application areas; none of the six direct XRL papers validates explanations there.
- Strength: Very Weak direct evidence, Medium background evidence.
- Missing: direct XRL execution/market-making papers.
- Later use: Gap only.
- Warning: **Use as gap / boundary / short subsection, not as a major independent section.**

## 5. Claim-to-Evidence Index

| Potential claim for future report | Supporting papers | Evidence type | Confidence | Safe wording |
| --- | --- | --- | --- | --- |
| Direct XRL trading literature in the local corpus is limited. | Six direct studies vs 60 unique documents; survey challenges | Corpus synthesis | High | In the reviewed local corpus, direct XRL evidence for trading decisions is limited and heterogeneous. |
| Most direct explanations are post-hoc. | SHAP-stock, crypto thesis, Bridging; SHAP/LIME component of Transparent | Direct primary | High | Most direct local studies rely wholly or partly on post-hoc attribution or visualization. |
| Feature attribution is more common than policy-level explanation. | Four attribution studies vs one direct policy-distillation study | Corpus synthesis | High | Feature-level attribution appears more frequently than explicit policy-level explanation among the direct local studies. |
| ETF-DQN supports action/Q-value visualization. | Yekelchik and Coriarty | Direct primary | High | The ETF case demonstrates visualization of state, per-action Q-values, selected actions, and learned action regions. |
| Crypto thesis supports gradient-based attribution for DRL trading. | Mondol thesis | Direct primary | High | The local crypto thesis applies Integrated Gradients and saliency to feature influence in DQN/A2C/PPO/DDPG trading agents. |
| SHAP can be applied to a DQN action value. | Kumar et al.; Bridging | Direct primary | High | Two local stock-trading studies use SHAP to attribute features to DQN/DDQN action-value decisions. |
| A direct policy-level trading explanation exists locally. | Dispoto et al. | Direct conditional | Medium-High | One local study distills a frictionless LOB trading expert into an explicit linear long/flat/short policy. |
| Explanation can influence the RL reward. | Transparent DQL | Direct conditional | Medium | One local cross-domain study incorporates SHAP-variance and LIME-fidelity penalties into DQL reward shaping. |
| Risk-aware reward is present, but risk explanation is weak. | Bridging, DeepScalper, Transparent; direct XAI outputs | Direct + background synthesis | High | The corpus contains risk-aware rewards and controls, but little direct explanation of risk terms or their causal role in actions. |
| Portfolio papers are outside the core because action is allocation weight. | AlphaStock, XPM, Guan/Liu, MetaTrader, portfolio papers | Direct boundary evidence | High | Papers whose primary action is a vector of asset weights are treated as portfolio-management boundary evidence rather than core trading-decision evidence. |
| Forecasting-only models should not be treated as RL trading. | Two excluded documents; trading surveys | Boundary evidence | High | A forecasting model without an identifiable agent-environment-action-reward-policy loop is not counted as RL trading. |
| General XRL methods provide useful vocabulary but not direct trading evidence. | Causal Lens, reward decomposition, APG/CAPS, trajectory and temporal methods | General primary methods | High | General XRL research supports methodological vocabulary and future directions, but not empirical claims about financial trading unless a trading agent is tested. |
| Backtesting is not deployment evidence. | All direct trading experiments; survey warnings | Corpus synthesis | High | The reviewed direct studies are simulation/backtest based and should not be described as evidence of live deployment. |
| Explanation quality evaluation is incomplete. | Transparent, distillation, other four direct studies; XRL surveys | Direct + survey synthesis | High | Fidelity or retention proxies appear in only a subset, while robustness, stability, and human usefulness remain largely untested. |
| Attention alone should not be called explanation. | AlphaStock and forecasting document; XAI surveys | Boundary/method reasoning | High | Attention weights may be inspected, but should not be labeled faithful explanations without an explicit validation argument. |
| Market-specific evidence is too sparse for broad market claims. | One ETF paper, one crypto thesis, several equity studies | Corpus synthesis | High | The local studies provide case evidence across equities, one ETF and two cryptocurrencies, not a basis for universal market conclusions. |
| Causal and why-not trading explanations are a gap. | Causal/general contrastive methods vs direct corpus | Method-to-corpus comparison | High | Causal and counterfactual methods exist in general XRL, but were not validated in the direct trading studies reviewed here. |

## 6. Evidence Strength Matrix

| Content area | Strong Core support | Conditional support | Background support | Evidence strength | Should be emphasized? | Warning |
| --- | --- | --- | --- | --- | --- | --- |
| Trading as sequential decision-making/MDP | 3 | 3 | Multiple DRL papers and surveys | Strong | Yes | State/reward choices are not standardized. |
| DQN/DDQN trading actions | SHAP-stock, ETF-DQN | Bridging, Transparent | DRL surveys/background | Strong | Yes | Mostly discrete actions and backtests. |
| Actor-critic and continuous sizing | Crypto thesis | None direct | Ensemble/FinRL | Medium | Yes, proportionately | One direct XRL source. |
| Feature attribution | SHAP-stock, crypto thesis | Bridging, Transparent | XAI/XRL surveys | Strong | Yes | Associational, sensitive to implementation choices. |
| Action/Q-value visualization | ETF-DQN, partly SHAP-stock | Bridging | General visualization papers | Medium | Yes, but compactly | High-dimensional scalability missing. |
| Policy-level explanation | None | Policy distillation | APG, CAPS, BASIL, PolicyExplainer | Medium | Yes as contrast/gap bridge | Only one direct simplified trading case. |
| Explanation-aligned training | None | Transparent DQL | reward decomposition and preference-aligned XRL | Medium | Selectively | One direct financial implementation. |
| Risk-aware reward/realism | None as XAI | Bridging, Transparent | DeepScalper, Deng, FinRL, surveys | Strong for design | Yes | Does not imply risk explanation. |
| Risk explanation | None | None | Reward decomposition only indirectly | Very Weak | No; gap only | Do not inflate risk-aware reward into explanation. |
| Causal explanation | None | None | Causal Lens | Very Weak direct | No; gap/future direction | General method only. |
| Counterfactual/why-not explanation | None | None | Causal Lens and contrastive consequence methods | Very Weak direct | No; gap/future direction | No trading validation. |
| Trajectory explanation | None | None | trajectory/temporal methods | Very Weak direct | No; gap/future direction | Attribution over an episode in crypto is not a trajectory rationale. |
| Explanation fidelity/stability | None comprehensive | Transparent and distillation offer partial proxies | XRL surveys/methods | Medium as gap | Yes in evaluation analysis | Proxy metrics are incomplete. |
| Human/trader validation | None | None | General XRL user studies | Very Weak direct | Yes as a gap | Claimed trust is not measured trust. |
| Explainable execution | None | Frictionless LOB policy case only | Finance-RL surveys | Very Weak | No; gap only | LOB long/short is not an order-execution benchmark. |
| Explainable market making | None | None | Finance-RL surveys | Very Weak | No; gap only | No direct local paper. |
| Portfolio boundary | None needed | None | 10 boundary papers and surveys | Strong | Yes as boundary | Transfer methods, not task results. |
| Forecasting boundary | None needed | None | 2 exclusions and surveys | Strong | Yes as boundary | Action labels derived after forecasting are not RL. |

Strength rule used here: Strong requires at least two direct sources or one strong direct source plus several credible background sources; Medium requires one direct source or several credible background sources; Weak has sparse/indirect evidence; Very Weak has no direct evidence and belongs only in gaps, warnings, or cautious future directions.

## 7. Unsupported or Weakly Supported Ideas

| Weak idea | Why weak | Available evidence | Better use later |
| --- | --- | --- | --- |
| سهام به‌عنوان یک فصل مستقل بزرگ | چند مطالعه‌ی direct وجود دارد، اما روش ها و کیفیت ها ناهمگون‌اند و محور علمی XRL مهم تر از نوع بازار است. | SHAP-stock, Bridging, Transparent, policy distillation | Case family or examples, not a market-isolated major unit. |
| ETF به‌عنوان یک فصل مستقل بزرگ | فقط یک مطالعه‌ی مستقیم محلی روی VOO وجود دارد. | ETF-DQN | **Use as gap / boundary / short subsection, not as a major independent section.** |
| کریپتو به‌عنوان یک فصل مستقل بزرگ | فقط یک پایان نامه‌ی مستقیم با BTC/ETH وجود دارد. | Mondol thesis | Case study or compact comparison. |
| Explainable order execution | هیچ مطالعه‌ی مستقیم و کامل محلی وجود ندارد. | finance surveys; frictionless LOB distillation is adjacent | Gap / future research only. |
| Explainable market making | هیچ direct XRL paper محلی ندارد. | finance-RL surveys establish the task | Gap only. |
| Risk explanation | مقالات ریسک را در reward/constraints وارد می‌کنند، ولی توضیحی که سهم ریسک را در تصمیم روشن کند ارائه نمی‌دهند. | Bridging, DeepScalper, Transparent | Distinguish risk-aware design from a research gap in explanation. |
| Causal explanation | فقط در XRL عمومی پشتیبانی می‌شود. | Madumal et al. | General method and gap, not existing trading evidence. |
| Counterfactual explanation | why/why-not در روش های عمومی هست، نه در عامل معامله‌گر محلی. | Causal Lens, contrastive expected consequences | Gap / future method. |
| Policy-level explanation in trading as a mature line | فقط یک آزمایش frictionless مستقیم وجود دارد. | Dispoto et al.; APG/CAPS general background | One conditional case plus gap. |
| Portfolio management | action اصلی weights/allocation است و با تعریف پروژه ناسازگار است. | 10 boundary papers | Boundary and transferable-method note only. |
| Forecasting-only models | agent/environment/reward/policy ندارند. | two excluded documents | Boundary warning only. |
| XRL improves profitability | attribution usually post-hoc است و comparisons causal نیستند؛ Transparent jointly changes reward. | Transparent reports gains; other direct papers do not isolate XAI effect | Phrase only as paper-specific reported result, never a general effect. |
| XRL creates trust | no direct trader/user study. | narrative papers and general XRL user studies | Motivation/hypothesis, not demonstrated financial outcome. |
| Live or real-time deployability | all direct evidence is historical simulation/backtesting. | six direct studies | Limitation/gap only. |

## 8. Explanation Locus Evidence

| Paper | What exactly is explained? | XAI/XRL method | Explanation locus | Local/Global | Post-hoc/Intrinsic | Evidence strength | Warning |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SHAP stock trading | DQN output/Q support for a chosen Buy/Sell action | SHAP waterfall | Input/Feature; Action; Q-value | Local | Post-hoc | Strong | Not causal; no fidelity/stability. |
| ETF-DQN | Q values, chosen action, state location, action regions and training behavior | Dashboard/heatmaps | State; Action; Q-value; Visualization | Local + global-ish | Post-hoc/model-specific | Strong | Two-dimensional state makes visualization unusually simple. |
| Crypto thesis | Sensitivity/contribution of market, technical and on-chain features to actions/actor output | Integrated Gradients; saliency | Input/Feature; Temporal pattern; Action | Local aggregated by episode | Post-hoc/model-specific | Strong locally | Aggregation may hide regime/action differences. |
| Bridging | Feature contributions to DDQN Q/action for logged trades | SHAP | Feature; Action; Q-value | Local + qualitative aggregate | Post-hoc | Medium | Risk is designed into reward, not explained. |
| Transparent DQL | Feature attribution and local surrogate fidelity; attribution properties also alter reward | SHAP; LIME; reward shaping | Feature; State-Action; Q/policy; Reward objective | Local + global | Hybrid | Medium | Explanation proxies may be optimized without semantic validity. |
| Policy distillation | Whole long/flat/short strategy and feature coefficients | Advantage-aware linear surrogate | Policy/strategy; Feature; Action | Global-ish | Intrinsic surrogate/post-hoc distillation | Medium-Strong | Frictionless, simple reward. |
| AlphaStock | Asset importance and winner/loser allocation logic | attention/sensitivity | Feature/asset; Policy | Global-ish | Intrinsic-ish | Boundary only | Primary output is portfolio proportion. |
| Explainable DRL portfolio management | Portfolio-weight policy input influence | Integrated Gradients/linear hindsight | Feature; Allocation policy | Local/global | Post-hoc | Boundary only | Not trade-action evidence. |
| Reward decomposition | Component values contributing to action preference | Reward decomposition | Reward; Q-value; Action | Local/contrastive | Intrinsic/model-specific | General method | Not applied to trading locally. |
| Causal Lens | Why/why-not action using a structural causal model | Causal/counterfactual explanation | Counterfactual; Causal; Action | Local | Model-based/post-hoc | General method | No financial validation. |
| Temporal policy decomposition | Expected outcome sequences under actions | Temporal decomposition | Trajectory; Action; Counterfactual | Local/temporal | Model-based | General method | Preprint, no trading. |
| Trajectory attribution | Training trajectories influential for a decision | Trajectory attribution | Trajectory; Action | Local | Post-hoc | General method | No trading. |
| APG / CAPS | Abstract policy and expected transitions, sometimes natural language | Policy graph/summarization | Policy/strategy; Trajectory; Visualization | Global | Post-hoc surrogate | General method | No trading. |
| PolicyExplainer / expected consequences | Why, why-not, when and expected reward consequences | Contrastive visualization/model | Policy; Action; Counterfactual | Local + global | Post-hoc | General method | Nonfinancial user studies only. |
| DRL-only papers | No explanation mechanism | None | None | N/A | N/A | Background | Performance cannot support XRL claims. |
| Forecasting-only exclusions | Predictor feature/output at most, not an RL policy | attention/feature importance claims | Unclear / non-RL | N/A | N/A | Exclude | Do not call XRL. |

### Locus synthesis

- بیشترین شواهد مستقیم برای **Input/Feature attribution** است: چهار مورد از شش مطالعه‌ی direct از SHAP، IG، saliency یا LIME استفاده می‌کنند.
- **Action-level** evidence وجود دارد، زیرا attribution به خروجی action/Q در stock/Bridging وصل می‌شود و ETF dashboard عمل منتخب را نشان می‌دهد. با این حال action-level در اینجا عمدتاً یعنی «چرا این output مدل بالا رفت»، نه why-not causal reasoning.
- **Q-value-level** evidence روشن در ETF-DQN، SHAP-stock و Bridging وجود دارد.
- **Policy-level** evidence مستقیم عمدتاً به policy distillation محدود است؛ dashboard ETF یک summary بصری است ولی یک policy explanation کامل یا scalable نیست.
- **Risk/objective explanation** واقعی مشاهده نشد. risk-aware reward و stop rules در Bridging/DeepScalper فقط طراحی ریسک‌اند. Transparent توضیح پذیری را وارد reward می‌کند، اما این با توضیح ریسک مالی فرق دارد.
- **Trajectory، causal و counterfactual** فقط در XRL عمومی پشتیبانی می‌شوند. هیچ direct trading study محلی آنها را اعتبارسنجی نکرده است.
- **Human-centered explanation** در general XRL نمونه دارد، اما در direct trading corpus غایب است.

## 9. Gaps Derived from the Corpus

| Gap | Evidence from local papers | Why it matters | Safe wording for final report | Future direction |
| --- | --- | --- | --- | --- |
| کمبود مطالعات مستقیم XRL trading | 6 direct از 60 سند یکتا؛ تنها 3 Strong Core | مبنای تعمیم و مقایسه کوچک است. | In the reviewed local corpus, direct XRL trading evidence is limited and methodologically heterogeneous. | افزودن primary studies و systematic external search. |
| غلبه feature attribution | SHAP/IG/saliency/LIME در چهار direct paper | اهمیت ویژگی لزوماً منطق دنباله‌ای سیاست را نشان نمی‌دهد. | Feature attribution is the most common explanation locus in the local direct studies. | مقایسه با policy, reward, trajectory and counterfactual methods. |
| کمبود action/Q explanation عمیق | ETF visualization و دو SHAP-Q case | action score دیده می‌شود، اما alternative-action consequence کمتر توضیح داده می‌شود. | Action/Q-level evidence exists, but is concentrated in a few value-based case studies. | contrastive Q/action explanations and standardized evaluation. |
| کمبود policy-level explanation | یک frictionless distillation case | کاربران اغلب رفتار کلی سیاست را می‌خواهند. | Only one reviewed direct study extracts an explicit interpretable trading policy. | distillation/APG/CAPS on realistic DRL trading agents. |
| کمبود reward/risk explanation | risk rewards in Bridging, DeepScalper, Transparent; no direct risk decomposition | معلوم نیست کدام trade-off مالی تصمیم را هدایت کرده است. | Risk-aware objectives are present, but explicit explanation of risk contributions is largely absent. | reward decomposition, constrained-RL rationale, uncertainty explanations. |
| نبود causal/why-not در trading | Causal Lens and contrastive methods only in general XRL | attribution نمی‌گوید اگر ویژگی/عمل تغییر می‌کرد چه می‌شد. | No causal or why-not explanation was validated in the direct trading papers reviewed. | SCM/counterfactual evaluation under time-series constraints. |
| ضعف fidelity/stability/robustness | Transparent and distillation partial proxies; four direct papers qualitative | توضیح ممکن است با background, seed یا regime تغییر کند. | Explanation evaluation is partial and inconsistent across the direct corpus. | perturbation tests, seed/regime stability, fidelity and sanity checks. |
| نبود trader/human validation | no direct financial user study; general XRL has nonfinancial studies | usefulness and trust are stakeholder-dependent. | The direct local corpus does not establish that explanations improve trader understanding or decisions. | controlled studies with traders, auditors and risk/compliance users. |
| backtest-only evidence | all six direct studies use historical/simulated environments | market impact, latency and operational risk remain unknown. | Direct evidence is based on backtesting or simulation rather than live deployment. | paper trading, forward tests, then controlled deployment evidence. |
| execution/market-making gap | finance surveys cover tasks; no direct local XRL study | these decisions are economically important and structurally different. | Explainable execution and market making are not directly represented in the reviewed local corpus. | targeted literature search and domain-specific explanation designs. |
| مرز مبهم trading/portfolio | Bridging per-stock action but portfolio aggregation; many allocation papers use trading language | misclassification distorts the evidence base. | Classification should follow the agent's action/output, not the paper title or financial vocabulary. | report state/action/reward/output in every literature table. |
| مرز مبهم trading/forecasting | RL-sounding abstract contradicted by forecasting body | title/abstract screening alone produces false positives. | A model is counted as RL trading only when the interaction loop is identifiable in the method. | full-text screening checklist. |
| محدودیت بازار و داده | one ETF, one crypto thesis, equities dominate | market-specific results may not transfer. | Current local evidence spans several markets but is too sparse for market-wide generalization. | replicated cross-market/common-period benchmarks. |
| کیفیت/metadata ناهمگون | preprint, thesis, small journal, conference manuscript, recent IEEE paper | source strength affects defensibility. | Direct evidence should be weighted by venue, completeness, reproducibility and validation quality. | verify DOI/venue/code/data and privilege reproducible primary studies. |

## 10. Instructions for Later ToC Design

اینها قواعد طراحی بعدی‌اند، نه ToC یا فصل بندی پیشنهادی:

1. هر واحد بزرگ باید حداقل شواهد Medium در ماتریس بالا داشته باشد و دست کم به یک primary direct paper متصل شود، مگر آنکه صریحاً مبانی نظری باشد.
2. هر موضوعی که فقط یک direct paper دارد، باید case study یا واحد کوتاه بماند. ETF، crypto-gradient attribution و policy distillation نباید صرفاً به دلیل جذابیت عنوان به واحد بزرگ مستقل تبدیل شوند.
3. Stock، ETF و Crypto را بر اساس تعداد اندک مطالعات به سه ساختار بزرگ جداگانه تبدیل نکن؛ روش توضیح، locus و کیفیت شواهد محور تحلیلی قوی تری هستند.
4. Explanation locus می‌تواند ابزار مقایسه‌ی تحلیلی باشد، اما نباید بدون ارتباط با agent output، method و evaluation به taxonomy صوری تبدیل شود.
5. Portfolio فقط برای مرزبندی و انتقال محدود روش ها استفاده شود. نتایج allocation نباید به تصمیم Buy/Sell/Hold تعمیم داده شوند.
6. Forecasting-only فقط برای روشن کردن exclusion rule یا هشدار روش شناختی استفاده شود.
7. DRL-only studies برای مبانی MDP، الگوریتم، reward، market realism و gap opacity مناسب‌اند؛ آنها evidence of explanation نیستند.
8. General XRL برای زبان مفهومی، taxonomy، روش های causal/counterfactual/policy/trajectory و evaluation مناسب است؛ آن را direct trading evidence معرفی نکن.
9. Risk-aware reward، risk explanation، explanation-aligned reward و financial performance را چهار مفهوم جدا نگه دار.
10. برای هر ادعای مهم، safe wording بخش 5 را به کار ببر و scope را با عباراتی مانند `in the reviewed local corpus` محدود کن.
11. citation hierarchy را رعایت کن: primary direct evidence برای اینکه «چه چیزی انجام شده»، survey برای جمع بندی/دامنه، و analytical inference با برچسب صریح برای نتیجه‌ی ترکیبی.
12. محدودیت source quality را کنار هر مطالعه حفظ کن: preprint، thesis، incomplete file، unclear metadata و low-confidence narrative.
13. backtest، paper trading و live deployment را یکسان ندان. corpus فعلی فقط سطح اول را به‌طور مستقیم پوشش می‌دهد.
14. توضیح کیفیت را فقط با نمودار نمونه برابر ندان؛ fidelity، stability، robustness، sanity check و human usefulness را جداگانه بررسی کن.
15. اگر یک ادعای جهانی لازم شد، corpus محلی کافی نیست؛ قبل از نهایی سازی باید search بیرونی نظام مند و به روز انجام شود.

## 11. Final Summary for Human Reader

این corpus برای ساختن یک گزارش سمینار دفاع پذیر، یک هسته‌ی کوچک اما واقعی از XRL trading دارد. پس از حذف PDFهای تکراری، 60 سند یکتا بررسی شد. شش مطالعه به‌طور مستقیم عامل معامله‌گر و سازوکار توضیح را کنار هم قرار می‌دهند. سه مورد - SHAP روی DQN سهام، داشبورد Q/action برای ETF، و پایان نامه‌ی DRL کریپتو با IG/saliency - Strong Core محلی‌اند. سه مورد دیگر - DDQN ریسک آگاه با SHAP، DQL با explanation-aligned reward، و policy distillation روی LOB - مستقیم اما Conditional هستند. این شش منبع باید ستون فقرات شواهد کاربردی باشند، ولی هیچ کدام به تنهایی نماینده‌ی کل بازار یا استاندارد صنعتی نیست.

قوی ترین نتیجه‌ی قابل دفاع این است که توضیح پذیری مستقیم در corpus عمدتاً بر feature attribution و نمایش action/Q-value تکیه دارد. SHAP، Integrated Gradients، saliency و LIME نشان می‌دهند کدام ورودی ها خروجی مدل را بالا یا پایین برده‌اند. ETF-DQN یک نمونه‌ی واضح از visualization دارد و policy-distillation یک نمونه‌ی نادر از استخراج قانون کلی long/flat/short فراهم می‌کند. Transparent DQL نیز نشان می‌دهد explanation proxy می‌تواند وارد reward شود. در عین حال، این روش ها نباید causal explanation نامیده شوند و پایداری یا مفید بودنشان برای معامله‌گر عموماً آزموده نشده است.

پشتیبانی قوی دیگری برای مبانی طراحی عامل وجود دارد. Deng et al.، DeepScalper، FinRL، FinRL-Meta، ensemble trading و surveyهای مالی state/action/reward، الگوریتم های DQN و actor-critic، transaction costs، drawdown، nonstationarity، leakage، survivorship bias و benchmarking را پوشش می‌دهند. نقش آنها توضیح دادن زمینه‌ی DRL و نشان دادن gap شفافیت است. آنها خودشان شواهد XRL نیستند. به همین ترتیب، مطالعات Causal Lens، reward decomposition، trajectory attribution، APG/CAPS و contrastive explanation واژگان و روش های بالقوه را می‌دهند، اما تا وقتی روی عامل معامله‌گر آزموده نشده‌اند فقط XRL Method Background هستند.

مرزبندی task باید سخت گیرانه بماند. AlphaStock، XPM، MetaTrader، مطالعات explainable portfolio management و بقیه‌ی خانواده‌ی portfolio عمدتاً بردار وزن یا نسبت سرمایه گذاری تولید می‌کنند. آنها برای توضیح تفاوت allocation با trade action و شاید انتقال یک روش XAI مفیدند، اما Core این پروژه نیستند. دو سند forecasting نیز خارج‌اند: یکی با وجود abstract مبتنی بر RL، در بدنه فقط پیش بینی قیمت/بازده با CNN-LSTM-attention دارد؛ دیگری review مدل های forecasting است. این موارد نشان می‌دهند title و abstract برای screening کافی نیستند.

بزرگ ترین خلأهای corpus عبارت‌اند از نبود causal/why-not explanation در trading، کمبود policy-level و reward/risk explanation، ارزیابی ناکافی fidelity/stability/robustness، نبود مطالعه با trader یا auditor، و فقدان شواهد مستقیم برای explainable execution و market making. همه‌ی مطالعات مستقیم backtest یا simulation هستند؛ بنابراین live deployment، اعتماد عملی، سودآوری ناشی از توضیح پذیری و ایمنی عملیاتی اثبات نشده‌اند. بازارها نیز نامتوازن‌اند: equities غالب‌اند، ETF یک مقاله و crypto یک پایان نامه‌ی مستقیم دارد.

منابعی که حتماً باید هنگام ساخت گزارش نهایی دیده شوند عبارت‌اند از Kumar et al. برای SHAP-Q/action، Yekelchik and Coriarty برای dashboard و policy surface، Mondol برای IG/saliency و actor-critic/position sizing، Zaveri et al. برای risk-aware DDQN و per-trade SHAP با هشدار portfolio aggregation، Wendimu et al. برای explanation-aligned DQL، و Dispoto et al. برای policy distillation. Deng et al.، DeepScalper، FinRL/FinRL-Meta، surveyهای finance/trading و surveyهای معتبر XRL باید مبانی و نقد روش شناختی را پشتیبانی کنند. AlphaStock و explainable portfolio papers فقط boundary evidence هستند؛ forecasting files حذف مفهومی می‌شوند؛ Batbaatar فقط motivation کم اطمینان می‌دهد؛ و Node2Vec-RL تا تهیه‌ی نسخه‌ی کامل نباید برای نتیجه‌ی تجربی استفاده شود.

هنگام طراحی بعدی، اندازه‌ی هر جزء باید با قوت شواهد متناسب باشد. بازارهای Stock/ETF/Crypto نباید به دلیل داشتن نام های متفاوت خودکار به واحدهای بزرگ مستقل تبدیل شوند. تمرکز دفاع پذیرتر بر این است که عامل چه تصمیمی می‌گیرد، چه چیز دقیقاً توضیح داده می‌شود، توضیح چگونه تولید و ارزیابی می‌شود، و شواهد مالی چه محدودیت هایی دارد. Portfolio و forecasting مرز هستند؛ DRL-only و general XRL پس زمینه‌اند؛ و شکاف ها باید با عبارت محدودشده به corpus بیان شوند. این پایگاه شواهد برای طراحی بیرونی ساختار آماده است، اما خودش عمداً هیچ ToC نهایی یا پیشنهادی تولید نمی‌کند.

### Corpus decision register

برای استفاده‌ی مستقل از این سند، قواعد تصمیم نهایی به صورت فشرده چنین است:

- Direct anchors: 3 Strong Core + 3 Conditional Core listed above.
- Background anchors: Deng et al.; DeepScalper; FinRL; FinRL-Meta; high-quality finance/trading surveys; high-quality XRL taxonomies.
- Method-only anchors: reward decomposition; Causal Lens; temporal/trajectory explanation; APG/CAPS; contrastive PolicyExplainer; BASIL.
- Boundary anchors: AlphaStock; XPM; explainable DRL portfolio management; post-hoc portfolio policy; portfolio construction; MetaTrader; crypto portfolio; wealth/advice papers.
- Exclusions: the CNN-LSTM-attention document mislabeled by its RL-style abstract and the standalone-vs-hybrid forecasting review.
- Manual review: incomplete Node2Vec-RL PDF.
- Low-confidence motivation only: Batbaatar narrative and lightweight high-stakes/general XRL overviews.

**End-state statement:** Evidence base completed for the current local corpus. No ToC was generated. Ready for external ToC design.
