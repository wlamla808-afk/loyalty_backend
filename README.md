# Loyalty Backend

خادم FastAPI وPostgreSQL لنظام ولاء. واجهة المستخدم في [loyalty_frontend](https://github.com/wlamla808-afk/loyalty_frontend).

## النشر على Railway

1. أنشئ مشروعًا فيه خدمة PostgreSQL باسم `Postgres`. أضف هذا المستودع من GitHub كخدمة باسم `Backend` على فرع `main`. يكتشف Railway ملف `Dockerfile` من جذر المستودع.
2. أضف متغيرات الخدمة التالية. استخدم اسم خدمة قاعدة البيانات الفعلي في المرجع.

| المتغير | القيمة |
| --- | --- |
| `DATABASE_URL` | `${{Postgres.DATABASE_URL}}` |
| `SECRET_KEY` | مفتاح عشوائي طويل خاص بخدمة الإنتاج |
| `SEED_ADMIN_PASSWORD` | كلمة مرور لحساب `admin` الأولي، بطول 16 حرفًا على الأقل و72 بايت بترميز UTF-8 كحد أقصى |
| `CORS_ORIGINS` | عنوان HTTPS العام للواجهة، دون مسار |
| `ENVIRONMENT` | `production` |
| `DEBUG` | `false` |

3. اضبط مسار فحص الصحة على `/health`. أنشئ نطاقًا عامًا للخادم. عند ضبط منفذ النطاق يدويًا، استخدم `8000` واضبط `PORT=8000` في الخدمة.
4. شغّل نسخة واحدة من الخدمة. يطبّق سكربت البدء ترحيلات Alembic ويهيّئ الصلاحيات قبل تشغيل الخادم. يمكنك إزالة متغير كلمة المرور بعد إنشاء الحساب، لأن إعادة التشغيل تحافظ على كلمة مرور المدير الموجود.
5. أرفق Volume عند `/app/uploads` للاحتفاظ بالشعارات المرفوعة بعد إعادة النشر.

بعد النشر، يجب أن يعيد `/health` الحالة `ok` واتصال قاعدة البيانات `up`. توثيق API في `/docs`، والمسارات تبدأ بـ `/api/v1`.

[Dockerfiles على Railway](https://docs.railway.com/builds/dockerfiles) · [إعداد PostgreSQL](https://docs.railway.com/databases/postgresql)
