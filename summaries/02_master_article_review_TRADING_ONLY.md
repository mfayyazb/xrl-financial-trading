# Master Article Review - Trading Only

## نتیجهٔ قطعی دامنه

موضوع هسته‌ای فقط **Explainable Reinforcement Learning for Trading Tasks in Financial Markets** است. معیار Core، action معاملاتی (Buy/Sell/Hold، Long/Short، position sizing یا execution) است؛ allocation/rebalancing و portfolio weight صریحاً خارج‌اند.

## ماتریس جامع

جدول تک‌تک محتوای یکتا، سال، روش، XAI، اولویت، پوشه و دلیل در [01_triage_all_remaining_articles.md](01_triage_all_remaining_articles.md) قرار دارد. این فایل نتیجهٔ تحلیلی آن جدول را با ستون‌های عملیاتی موردنیاز گزارش تثبیت می‌کند.

| Paper | Task | Trading / Portfolio | RL/DRL | XAI/XRL و target | Score | Use | Core? | Confidence |
|---|---|---|---|---|---:|---|---|---|
| SHAP Stock Trading | Stock Buy/Sell | Yes / No | DQN | SHAP؛ reward/Q موردانتظار اقدام و روزهای گذشته | 5 | Main Core: XRL Trading | Yes | High |
| Crypto DRL-XAI | BTC/ETH trading | Yes / No | DQN,A2C,PPO,DDPG | Saliency/IG؛ featureهای تصمیم | 5 | Main Core: XRL Trading | Yes | High |
| AlphaStock | long/short stock strategy | Yes / No | DR attention RL | attention؛ state/time relevance برای strategy | 5 | Main Core: XRL Trading | Yes | Medium |
| Deep Direct RL | stock/commodity trading | Yes / No | recurrent direct RL | No explanation | 4 | Core: DRL Trading | Yes, under broader title | High |
| Ensemble Stock Trading | automated stock trading | Yes / No | PPO,A2C,DDPG | No explanation | 4 | Core: DRL Trading | Yes, under broader title | High |
| DeepScalper | intraday futures | Yes / No | branching dueling Q | No explanation; risk-aware reward | 4 | Risk/Reward Trading Background | Yes, under risk scope | High |
| Node2Vec-RL | stock trading | Yes / No | RL+graph representation | No explanation | 4 | Core: DRL Trading | Yes, under broader title | Medium |
| FinRL / FinRL-Meta | trading environments | Yes / No | multi-algorithm DRL | No explanation | 3 | Trading Background | No | High |
| PRUDEX-Compass | FinRL evaluation | Yes / No | AlphaMix+/benchmarks | explainability as metric, not explanation | 3 | Risk/Reward Background | No | High |
| XRL surveys/methods | general XRL | No / No | varies | feature/MDP/policy explanation | 2 | XRL Methods Background | No | High |
| Finance/trading surveys | trading finance | Yes / No | review | No runtime explanation | 2 | Survey Support | No | High |
| Portfolio papers | allocation/weights | No / Yes | varies | weights/features explained | 1 | Related Work Contrast | No | High |
| R papers | unclear/forecasting | No / ambiguous | unclear | unclear | 0 | Need Manual Review | No | High |

## Core summaries

### Explainable RL on Financial Stock Trading using SHAP

- مسئله: توضیح چرایی Buy یا Sell عامل DQN در بازار سهام.
- state پنجرهٔ لغزان 30روزهٔ OHLCV؛ action دوگانهٔ Buy/Sell؛ reward مقدار سود/Q موردانتظار اقدام است.
- DQN با SHAP post-hoc و model-agnostic توضیح داده می‌شود. خروجی waterfall محلی، contribution روزها/ویژگی‌های گذشته به rewardِ اقدام را نشان می‌دهد.
- داده SENSEX و DJIA است؛ ارزیابی بر سازگاری توضیح‌های تصمیم متمرکز است.
- محدودیت: Hold، هزینه، اسلیپیج و توضیح global policy ندارد.
- جایگاه: فصل سوم، XRL in Stock Trading؛ بهترین نمونهٔ local explanation.

### A DRL Approach with Explainability for Cryptocurrency Trading

- مسئله: ساخت عامل قابل‌توضیح برای BTC/ETH در بازار پرنوسان.
- state شامل OHLCV، indicators فنی و معیارهای blockchain است؛ action معاملهٔ کسری/کنترل موقعیت؛ reward بازده معاملاتی است.
- DQN، A2C، PPO و DDPG مقایسه شده‌اند؛ DDPG بهترین عملکرد گزارش شده است.
- Saliency و Integrated Gradients به‌صورت post-hoc، model-specific، عمدتاً محلی، featureهای اثرگذار بر تصمیم را نشان می‌دهند.
- معیارها profit، Sharpe، efficiency و return هستند؛ افزودن on-chain metrics مفید گزارش شده است.
- محدودیت: حساسیت به split/cost و نبود تفسیر علّی attribution.
- جایگاه: فصل سوم، XRL in Cryptocurrency Trading.

### AlphaStock

- مسئله: خرید سهام برنده و فروش/short سهام بازنده با شبکهٔ attention تفسیرپذیر.
- task صریحاً trading strategy است، نه portfolio allocation؛ actionها جهت‌های معاملاتی مبتنی بر رتبه/سیگنال سهام هستند.
- explainability از attention درون معماری می‌آید؛ target، relevance ورودی/بعد زمانی برای تصمیم strategy است و خروجی attention weight/visualization است.
- توضیح intrinsic و model-specific است؛ در ادبیات، attention باید «نشانهٔ اهمیت» تلقی شود، نه دلیل علّی قطعی.
- جایگاه: فصل سوم، XRL in Stock Trading؛ مکمل intrinsic برای SHAPِ پسینی.

## Portfolio Management Papers Excluded from My Core

| Paper | Why It Is Portfolio | Why It Is Not My Core | Can Be Used as Contrast? | Final Decision |
|---|---|---|---|---|
| Explainable DRL for Portfolio Management | خروجی weight | allocation، نه Buy/Sell/Hold | Yes | Mention briefly in related work |
| Post-hoc Portfolio Policy | policy سرمایه‌گذاری/weight | action معاملاتی منفرد ندارد | Yes | Mention briefly in related work |
| Portfolio Construction using XRL | construction/rebalancing | موضوع دوست شما | Yes | Use only to explain boundary with friend’s topic |
| XPM | softmax portfolio weights | XRL روی allocation | Yes | Mention briefly in related work |
| AlphaPortfolio / MetaTrader / Crypto Q-portfolio | optimization/selection weights | portfolio objective | Limited | Exclude from main body |
| Prosperity Management papers | wealth/advice | نه execution و نه trade | No | Ignore |

## فایل ناسازگار

**Explainable RL for Algorithmic Stock Trading with Risk-Aware Decision Making:** Abstract claims XRL/RL trading; body mainly describes forecasting with CNN-LSTM-Attention; no clear RL agent/MDP/action/reward implementation found. Should not be treated as Core; needs manual review.
