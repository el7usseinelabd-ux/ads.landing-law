# صفحات هبوط مكتب المحامي عبدالعزيز عبدالله العديني للمحاماة والاستشارات القانونية

موقع صفحات HTML ثابتة بالعربية، بتصميم موحّد ومحتوى خاص بكل خدمة.

## مصدر المحتوى والبناء
- `tools/services.json`: نصوص الصفحات والكلمات المفتاحية والعناوين والأوصاف لكل خدمة.
- `tools/landing_template.html`: قالب التصميم المتجاوب.
- `tools/build_landing_pages.py`: مولّد الصفحات وملف توجيه Vercel ولوحة أصول الإعلانات.
- `google-ads-assets.html`: روابط Final URL وكلمات مفتاحية وعناوين وأوصاف مقترحة لكل مجموعة.

## التصميم والمراجعة
- تصميم موحّد جديد يعتمد على واجهة متجاوبة وبطاقات خدمات برسائل واتساب مخصصة.
- لا تظهر نافذة التواصل تلقائيًا؛ يمكن معاينتها يدويًا بإضافة `?popup=1` للرابط.
- أحداث التفاعل: `click_call` و`click_whatsapp` وتتضمن `service` و`position`.
- رابط الخريطة المعتمد في الإعدادات: https://share.google/wMPubnTMSV2CPrDpF
- التذييل يتضمن سياسة الخصوصية وشروط الاستخدام والتنبيه القانوني التعريفي.

## صفحات السياسات
- [سياسة الخصوصية](https://adslanding-law.vercel.app/privacy.html)
- [شروط الاستخدام](https://adslanding-law.vercel.app/terms.html)

## روابط صفحات الهبوط
| الخدمة | Final URL |
|---|---|
| عامة | https://adslanding-law.vercel.app/ |
| تجارية | https://adslanding-law.vercel.app/documentation.html?intent=commercial |
| الشركات والحوكمة | https://adslanding-law.vercel.app/companies.html |
| منازعات الشركاء | https://adslanding-law.vercel.app/partnership.html |
| القضايا العمالية | https://adslanding-law.vercel.app/labor.html |
| القضايا العقارية | https://adslanding-law.vercel.app/realestate.html |
| الأحوال الشخصية والميراث | https://adslanding-law.vercel.app/family.html |
| صياغة ومراجعة العقود | https://adslanding-law.vercel.app/contracts.html |
| القضايا الجنائية | https://adslanding-law.vercel.app/criminal.html |
| التنفيذ وتحصيل الحقوق | https://adslanding-law.vercel.app/execution.html |
| الاستشارات القانونية | https://adslanding-law.vercel.app/consultation.html |
| القضايا التجارية والتوثيق — الصفحة المشتركة | https://adslanding-law.vercel.app/documentation.html?intent=documentation |

تبقى روابط الاستعلام القديمة مثل `/?service=criminal` و`/?service=family` مدعومة عبر `vercel.json`. يُحوّل `/commercial.html` إلى الصفحة المشتركة، مع وسم نية الحملة في `intent`. الرابط العام `/` لم يتغير.

## البناء محليًا
يتطلب Python 3:
```bash
python3 tools/build_landing_pages.py
```
يفحص المولّد حد 30 حرفًا للعناوين و90 حرفًا للأوصاف، ثم ينشئ الصفحات الثابتة و`vercel.json` و`google-ads-assets.html`. ملفات HTML جاهزة للنشر على Vercel دون خطوة بناء في الاستضافة.

## القياس
تستخدم الصفحات حاوية GTM الحالية `GTM-KKHH6SBP`، وتسجل `click_call` و`click_whatsapp` مع الخدمة وطريقة التواصل ومكان الزر ومعلمات UTM وgclid، كما تسجل `campaign_intent` لتمييز مجموعتي القضايا التجارية والتوثيق على الصفحة المشتركة. النقر لا يثبت إجراء مكالمة أو إرسال رسالة. يجب اختبار الوسوم والتحويلات عبر GTM/Tag Assistant قبل الاعتماد على بيانات الأداء.

## أمور تتطلب تأكيدًا قبل إطلاق الحملات
- القضايا العمالية كانت موثقة كخدمة متوقفة؛ الصفحة جاهزة تقنيًا لكنها موسومة بانتظار التأكيد ولا تُفعّل حملتها قبل تأكيد توفر الخدمة.
- أكد المكتب أنه موثق معتمد من وزارة العدل، وتم تحديث صفحة التوثيق ومجموعة الإعلان بالمسمى المهني المعتمد. تبقى الخدمات الإضافية خاضعة للتأكد من نطاقها الفعلي.
- الكلمات والعناوين والأوصاف اقتراحات أولية، وتحتاج مراجعة مع تقرير مصطلحات البحث والكلمات السلبية والميزانية والاستهداف الجغرافي.
- تأكد من رقم الهاتف والعنوان والمسمى المهني، وراجع سياسة الخصوصية والموافقة على القياس في GTM.
- صفحات الحملات تستخدم `noindex, nofollow` عن قصد؛ لا يوجد sitemap في هذه النسخة.

## نطاق التغيير
لم تُنشأ أو تُعدّل حملات Google Ads أو إعدادات GTM أو إعدادات Vercel. التغييرات على الملفات المحلية فقط؛ سيجري النشر تلقائيًا عند دفعها إلى فرع `main` إذا كان Vercel مرتبطًا به.
