# A Deep Reinforcement Learning Approach with Explainability for Cryptocurrency Trading

## شناسنامه و جایگاه

- **سال انتشار:** 2024.
- **نوع:** پایان‌نامه‌ی کارشناسی ارشد، University of Zurich.
- **حوزه‌ی مالی:** Crypto Trading.
- **واقعاً Trading است؟** بله؛ معامله‌ی BTC و ETH با امکان fractional trading.
- **XRL؟** بله؛ لایه‌ی پسینیِ Saliency Map و Integrated Gradients دارد.
- **دسته‌بندی:** `01_Core_XRL_Trading`.

## مسئله و فرمول‌بندی عملی

هدف، ساخت عامل‌های DRL مقاوم برای بازار پرنوسان رمزارز و سنجش ارزش افزوده‌ی معیارهای on-chain است.

- **State / ورودی:** داده‌ی OHLCV، شاخص‌های فنی، و معیارهای بلاک‌چینی برای BTC و ETH.
- **Action:** معامله‌ی کسری (fractional trading)؛ جزئیات کدگذاری دقیق اقدام باید از فصل محیط استخراج شود، اما هدف کنترل اندازه‌ی معامله/موقعیت است، نه صرفاً پیش‌بینی قیمت.
- **Reward:** سود/بازده معاملاتی؛ متن چکیده ریسک‌مدیریتی و کارایی معامله را نیز هدف می‌گیرد. فرمول دقیق reward باید از فصل روش استخراج شود.
- **الگوریتم‌ها:** DQN، A2C، PPO و DDPG.
- **داده/بازار:** BTC و ETH به همراه OHLCV، indicators و blockchain metrics.

## توضیح‌پذیری

- **روش:** Saliency Maps و Integrated Gradients، پسینی.
- **چه چیزی را توضیح می‌دهد؟** حساسیت تصمیم/خروجی عامل نسبت به ویژگی‌های ورودی؛ به‌ویژه این‌که کدام OHLCV، indicator یا معیار on-chain تصمیم معامله را هدایت کرده است.
- **ارزش برای XRL:** نشان می‌دهد توضیح‌پذیری فقط attribution قیمت نیست و می‌تواند contribution داده‌های زنجیره‌ای را در تصمیم عامل مقایسه کند.

## ارزیابی و نتیجه

سنجه‌ها شامل average profit، Sharpe ratio، trading efficiency و بازده هستند. DDPG در چکیده بهترین مدل گزارش شده است: میانگین بازده 8.99% و بازده سالانه 107.95%؛ مدل برترِ مطالعه‌های مقایسه‌شده 2.36% و 28.26% گزارش شده است. افزودن blockchain metrics به OHLCV/indicators عملکرد را بهبود داده است.

## محدودیت‌ها

- نتیجه‌ی عملکرد احتمالاً به بازه‌ی زمانی، هزینه‌ی معامله و پروتکل split حساس است؛ این‌ها باید از فصل آزمایش نقل دقیق شوند.
- attribution ویژگی، توضیح علّی یا تضمین پایداری سیاست نیست.
- تمرکز روی BTC/ETH تعمیم به آلت‌کوین‌ها و بازارهای کم‌نقدشونده را ثابت نمی‌کند.

## کاربرد در سمینار

مرجع core برای «XRL در Crypto Trading» و یک نمونه‌ی خوب برای مقایسه‌ی چهار الگوریتم DRL تحت یک لایه‌ی توضیح مشترک است. در فصل سوم، آن را کنار مقاله‌ی SHAP بگذارید تا تفاوت *SHAP برای تصمیم گسسته‌ی DQN* با *gradient attribution برای سیاست‌های DRL متعدد* روشن شود.

**منبع محلی:** `seminar/articles/Feature - State/A Deep Reinforcement Learning approach with Explainability for crypto currency trading.pdf`
