# محیط توسعه یکپارچه اندروید و پایتون در JupyterLab

این مخزن آماده‌سازی محیطی را ارائه می‌دهد که بتوان با JupyterLab (هم با Bash، هم Python) اپلیکیشن اندروید ساخت، اجرا و حتی مدها و کدهای جدید را به‌صورت آنلاین یا آفلاین Push کرد.

## مراحل راه‌اندازی

### ۱. کلون و نصب
```bash
git clone https://github.com/miumfc-gif/Apkbuild-ubuntu.git
cd Apkbuild-ubuntu
sudo bash setup-android-dev.sh
```

### ۲. ورود به JupyterLab

- دفترچه `Android_Standalone.ipynb` مخصوص عملیات‌ اندرویدی (build/run) با کرنل bash
- دفترچه `python_and_android_example.ipynb` برای ترکیب قابلیت‌های پایتون و عملیات اندرویدی

### ۳. قدرت چت Copilot در Jupyter

- افزونه jupyterlab-lsp و افزونه‌های هوشمند نصب شده، با استفاده از docstringها و قابلیت تکمیل خودکار.
- امکان درج قطعه کد، کد‌نویسی، و کمک در ساخت و push کردن فایل یا مدها با `android_push_utils.py`

### ۴. Push کردن و اجرا

- کد نویسی مد و تغییرات خود را در نوت‌بوک انجام دهید.
- برای push کردن فایل به مخزن یا اجرا (لوکال یا آنلاین) دفترچه راهنما و توابع آماده شده را ببینید.

---

### مسیرها بعد از نصب:

- android-app/ پروژه اندرویدی شما (یا symlink)
- Android-Sdk/ مسیر ابزار اندروید
- jupyter-android/ دفترچه‌های ادغام‌شده

---

## امکانات اضافی
- ترمینال پیشرفته (با power-terminal.sh)
- انواع کرنل (Bash، Python۳، ...)
- قابلیت چت/تکمیل هوشمند copilot-like
