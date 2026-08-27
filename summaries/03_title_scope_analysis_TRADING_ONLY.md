# تحلیل دامنه و عنوان - Trading Only

| Candidate Title | Scope | Trading Papers Included | Background Papers Included | Portfolio Papers Excluded | Advantages | Problems | Too Narrow? | Too Broad? | Recommendation |
|---|---|---|---|---|---|---|---|---|---|
| A. Explainable Reinforcement Learning for Trading Tasks in Financial Markets | هر نوع trading/execution با XRL | هر 3 Core A | همه B/Cهای Trading/XRL | بله | دقیق، انعطاف‌پذیر، بدون Portfolio | باید مرز forecasting را صریح کند | خیر | اندکی | **بهترین انتخاب** |
| B. Explainable Reinforcement Learning for Algorithmic Trading in Financial Markets | algorithmic trading | 3 A | DRL/Risk Bها | بله | اجرایی و متمرکز | market making/execution را ممکن است محدود کند | خیر | خیر | انتخاب دوم |
| C. Explainable and Risk-Aware RL for Financial Trading | XRL + risk | SHAP/Crypto، نه کامل AlphaStock | DeepScalper/PRUDEX | بله | شکاف پژوهشی روشن | بیش‌ازحد risk محور | بله | خیر | فقط اگر فصل ریسک محور باشد |
| D. Explainability in DRL for Stock and Cryptocurrency Trading | Stock/Crypto فقط | 3 A | Node2Vec، FinRL | بله | نمونه‌های موجود را دقیق می‌پوشاند | Forex/execution/market making را حذف می‌کند | بله | خیر | عنوان عملیِ بسیار خوب |
| E. Explainable RL for Trading and Execution in Financial Markets | trading + execution | 3 A | DeepScalper، surveys execution | بله | order execution را باز می‌گذارد | دادهٔ execution مستقیم در مجموعه کم است | خیر | خیر | مناسب با احتیاط |
| F. Explainable RL for Trading-Related Financial Decision Tasks | تصمیم‌های مالی مرتبط با trading | 3 A | تمام B/C | بله | انعطاف زیاد | ممکن است portfolio را دوباره مبهم کند | خیر | بله | توصیه نمی‌شود |
| G. Explainable AI and DRL for Algorithmic Trading | XAI و DRL | 3 A | XAI مالی/DRL B | بله | ادبیات B بیشتری می‌پذیرد | XAI بدون RL را بیش‌ازحد می‌گستراند | خیر | اندکی | جایگزین قابل قبول |

**توصیه نهایی:** عنوان A حفظ شود و در مقدمه «Trading Tasks» با Buy/Sell/Hold، Long/Short، position sizing، execution و market making تعریف شود. Portfolio allocation صریحاً خارج از دامنه است.
