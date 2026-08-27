# Explainable Reinforcement Learning for Algorithmic Stock Trading with Risk-Aware Decision Making

## شناسنامه و حکم بازبینی

- **سال ادعاشده:** 2026.
- **نوع:** گزارش/پیش‌نویس؛ اعتبار علمی نامشخص.
- **حوزه‌ی ادعاشده:** Stock Trading و Risk-aware trading.
- **واقعاً Trading است؟** چکیده بله، اما متن اصلیِ موجود از ابتدای بخش 1 به پیش‌بینی قیمت با CNN–LSTM–Attention تغییر موضوع می‌دهد.
- **XRL؟** فقط در چکیده ادعا شده؛ در متن استخراج‌شده روش RL عملیاتی یا آزمایش قابل اتکا دیده نشد.
- **دسته‌بندی:** `06_Unclear_Need_Review`.

## آنچه چکیده ادعا می‌کند

- **State:** قیمت‌های تاریخی، شاخص‌های فنی، نوسان و وضعیت پرتفوی.
- **Action:** Buy/Sell/Hold با position sizing پویا.
- **Reward:** بازده به‌علاوه‌ی جریمه/قید volatility، drawdown و VaR.
- **XAI:** attention-based attribution و feature importance برای چرایی معامله.
- **ارزیابی ادعاشده:** risk-adjusted return، drawdown و stability.

## چرا نباید به‌عنوان شاهد پژوهشی استفاده شود

پس از چکیده، فرمول‌بندی به مسئله‌ی regression برای پیش‌بینی closing price/log-return تغییر می‌کند و outline نیز CNN–LSTM–Attention را توضیح می‌دهد، نه یک محیط RL، policy، الگوریتم RL یا آزمایش معاملاتی. بنابراین جزئیات بالا **ادعای چکیده‌اند، نه نتایج تأییدشده**.

## کاربرد در سمینار

در هسته‌ی گزارش از آن استفاده نکنید و به آن استناد ندهید، مگر آن‌که نسخه‌ی کامل و منبع ناشر/DOI پیدا شود. فقط می‌تواند به‌عنوان checklist طراحی فصل سوم به کار رود: reward ریسک‌آگاه، position sizing و explanation of trade decisions.

**منبع محلی:** `seminar/articles/Feature - State/Explainable-Reinforcement-Learning-for-Algorithmic-Stock-Trading-with-Risk-Aware-Decision-Making.pdf` (نسخه‌ی تکراریِ هم‌هش نیز موجود است.)
