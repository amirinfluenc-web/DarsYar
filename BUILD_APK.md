# ساخت APK با GitHub Actions

این پروژه از مسیر GitHub Actions خروجی APK تولید می‌کند؛ در این محیط SDK اندروید نصب نیست و APK مستقیماً ساخته نشده.

1. ZIP را استخراج کنید و محتویات را در یک repository جدید GitHub آپلود کنید.
2. نام repository را `DarsYar` بگذارید یا هر نامی که خواستید.
3. در GitHub به Actions بروید و workflow «Build DarsYar APK» را اجرا کنید (یا push روی main انجام دهید).
4. پس از اتمام، در صفحه run بخش Artifacts فایل `DarsYar-debug-apk` را دانلود کنید.
5. APK را روی Android نصب کنید؛ ممکن است لازم باشد اجازه نصب از منبع مورد نظر را فعال کنید.

توجه: اعلان‌های زمان‌بندی‌شده native در مرحله بعد باید با plugin schedule و تست روی دستگاه تنظیم شوند؛ این scaffold به تنهایی تضمین اعلان ۳/۶ ساعت در پس‌زمینه نمی‌دهد.
