# خطة SEO لهُدنة — 90 يومًا

تاريخ البداية: 31 أكتوبر 2026. هذه وثيقة تنفيذ ومراجعة، وليست توقعًا بترتيب محدد.

## خط الأساس والتحقق

- الموقع المنشور: 18 رابطًا في `sitemap.xml`؛ جميعها أعادت HTTP 200 في فحص 31 أكتوبر، مع `lang` مناسب وcanonical ذاتي.
- `robots.txt` متاح ويشير إلى خريطة الموقع. `/admin/` يحمل `noindex`.
- خلل مؤكد قبل الدفعة الأولى: `/blog/` يطلب `/blog/posts.json` بينما ملف JSON مستبعد من النشر ويرجع 404؛ البحث والتصنيف لا يعملان.
- Search Console للخاصية `sc-domain:hudnaapp.com`: تقرير Performance يعرض 0 نقرة، 0 ظهور، CTR ‏0% ومتوسط موضع 0 في البيانات المتاحة من 25 إلى 28 أكتوبر 2026 (اختيار 3 أشهر، لكن الخاصية حديثة). هذه نقطة البداية المبلغ عنها، وليست دليلًا على عدم وجود بحث مستقبلًا.
- تقرير فهرسة الصفحات ما زال يعرض «Processing data»؛ عدد الصفحات المفهرسة غير معلوم، ولا نخلط عدد روابط الخريطة مع عدد الصفحات المفهرسة.
- أُرسلت `https://hudnaapp.com/sitemap.xml` إلى Search Console في 31 أكتوبر؛ ظهرت الحالة `Success` و`18` صفحة مكتشفة. الصفحات المكتشفة ليست بالضرورة مفهرسة.
- إعدادات GTM وGA4 وMeta وTikTok في `tracking-config.json` فارغة؛ جلسات الزيارات العضوية والنقرات إلى Google Play غير مقاسة بالموقع حاليًا. لا يُفعّل التتبع إلا بموافقة الزائر المطلوبة.

## الأولويات

| الأولوية | النوع | الدليل | الأثر المفترض | العمل | الجهد |
|---|---|---|---|---|---|
| P0 | خطأ مؤكد | طلب 404 من مدونة عربية منشورة | تحسين استخدام البحث والتصنيف وتقليل طلب فاشل | تصفية بطاقات HTML المنشورة مباشرة | صغير |
| P1 | نقص قياس مؤكد | GSC يعرض 0 ظهور/نقر حتى 28 أكتوبر والفهرسة قيد المعالجة؛ معرّفات التتبع فارغة | إنشاء خط أساس ومتابعة ظهور البيانات | متابعة Performance وPages أسبوعيًا؛ تدقيق GA4/GTM إن وُجد | متوسط |
| P1 | فرصة | مقالان فقط بكل لغة | تغطية أسئلة الجمهور بصورة أعمق | تحسين المقالين أولًا، ثم بحث استعلامات وإنشاء صفحات مفيدة ببطء | كبير |
| P1 | فرصة | صفحات الصحة والسلوك تحتاج ثقة عالية | مساعدة القارئ وتقليل احتمالات التباس الادعاءات | مراجعة المصادر والادعاءات والتواريخ والمراجعة التحريرية | متوسط |
| P2 | فرصة | لا توجد قياسات أداء ميدانية في هذا التدقيق | تحديد اختناقات الهاتف الفعلية | PageSpeed Insights وCore Web Vitals ثم إصلاح المثبت بالأرقام | متوسط |

## تعريف القياس

- أسبوع الصفر: سُجلت أرقام Performance المتاحة ونجاح sitemap. عند ظهور بيانات جديدة، صدّر آخر 28 يومًا مقسمة حسب الصفحة والاستعلام والبلد والجهاز، وقائمة Pages / indexing. سجّل تاريخ التصدير وفترة البيانات.
- النقرات والظهور وCTR ومتوسط الموضع: من GSC Web Search، مع مقارنة 28 يومًا بآخر 28 يومًا؛ افصل العربية عن الإنجليزية والاسم التجاري عن غير التجاري. CTR = النقرات ÷ الظهور.
- الصفحات المفهرسة: من تقرير Pages وURL Inspection للروابط المهمة، لا من عدد روابط الخريطة.
- الزيارات العضوية المؤهلة: جلسات Organic Search التي وصلت إلى صفحات المعلومات أو Google Play CTA في GA4 بعد تفعيل قياس يحترم الموافقة؛ إن لم يوجد GA4 تسجّل «غير متاح».
- تحويل Google Play: نقرات CTA مقسومة على جلسات Organic Search الموافقة على القياس؛ لا تفسّر النقرات كتثبيت للتطبيق.
- ترتيب الاستعلامات المهمة: متوسط الموضع في GSC للموضوعات المختارة، مع الظهور والنقرات، وتجنب الحكم على الاستعلامات ذات الظهور القليل.
- هدف تشغيلي قابل للتحقق: 0 أخطاء 404 داخلية، 0 روابط hreflang غير متبادلة، 100% من الصفحات المقصودة في الخريطة بحالة 200 وcanonical ذاتي. أهداف النمو الرقمية تُحدد بعد خط الأساس.

## خريطة الموضوعات الأولية

خطة التنفيذ التفصيلية لنوفمبر وأرقام Keyword Planner موثقة في `docs/seo-content-plan-2026-11.md`؛ تُستخدم بدل فرضيات الموضوعات أدناه عند ترتيب تحرير هذا الشهر.

هذه فرضيات نية بحث، وليست أحجام بحث مؤكدة. تُراجع مع استعلامات GSC قبل الإنتاج.

| الموضوع / السؤال | النية | الصفحة الحالية أو المقترحة |
|---|---|---|
| الفرق بين الجوع الجسدي والجوع العاطفي / physical vs emotional hunger | تعلّم | تحسين المقال الحالي بلغتيه |
| الأكل وقت التوتر / stress eating | تعلّم وخطوات عملية | تحسين المقال الحالي بلغتيه |
| ماذا أفعل عندما أريد الأكل بسبب الملل؟ / eating when bored | تعلّم | مقال جديد بعد مراجعة المصادر |
| هل الأكل العاطفي طبيعي؟ / is emotional eating normal | طمأنة وفهم | قسم أسئلة في مقال قائم قبل صفحة مستقلة |
| تطبيق يساعد على ملاحظة الجوع والمشاعر / emotional eating app | بحث عن منتج | الصفحة الرئيسية وصفحة «عن هُدنة»؛ وضوح أن التطبيق بالعربية فقط |

## جدول 13 أسبوعًا

| الأسبوع | العمل والنتيجة المطلوبة |
|---|---|
| 1 | إصلاح 404 بالمدونة، بناء وفحص ونشر؛ جمع خط أساس GSC والقياس إن توفر. |
| 2 | تدقيق فهرسة وسجل sitemap وURL Inspection للأولوية؛ تصحيح أي أخطاء مثبتة. |
| 3 | تدقيق أداء الهاتف وCWV على الرئيسية والمدونة والمقالين؛ ترتيب الإصلاحات حسب LCP/INP/CLS. |
| 4 | مراجعة المقالين العربيين بمصادر صحية موثوقة وصياغة غير تشخيصية؛ تحديث تاريخ التعديل عند تغيير جوهري. |
| 5 | مراجعة النسختين الإنجليزيتين يدويًا، تطابق المعنى والروابط المتبادلة، ووضوح لغة التطبيق. |
| 6 | بحث استعلامات GSC والأسئلة الفعلية، تحديد فجوات النية وخريطة الروابط الداخلية. |
| 7 | تحسين عناوين وأوصاف الصفحات ذات الظهور وCTR الأضعف، استنادًا إلى GSC، مع تسجيل قبل/بعد. |
| 8 | إنشاء مقال واحد عالي الفائدة عن سؤال مثبت، مراجعة المصادر والتحرير قبل النشر. |
| 9 | تحسين مسار المقال → فهم المنتج → Google Play؛ تفعيل قياس النقر بعد الموافقة فقط إذا توافرت أداة مناسبة. |
| 10 | إعادة فحص الصفحات المفهرسة، canonical وhreflang وروابط المقالات الجديدة. |
| 11 | تحسين مقال قديم أو نشر مقال ثانٍ عند وجود فجوة مثبتة؛ لا إنتاج كمي. |
| 12 | مقارنة الأداء مع خط الأساس على مستوى الصفحة والاستعلام واللغة والجهاز؛ تحليل التحسن أو التراجع. |
| 13 | تقرير 90 يومًا، قرارات الاستمرار والتعديل، وخطة الربع التالي مبنية على البيانات. |

## مصادر القرار

- [Google: الصفحات متعددة اللغات](https://developers.google.com/search/docs/specialty/international/localized-versions)
- [Google: المحتوى المفيد والموثوق](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google: إنشاء خريطة الموقع](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)
- [Google: بيانات المقال المنظمة](https://developers.google.com/search/docs/appearance/structured-data/article)

## سجل التنفيذ

- 31 أكتوبر 2026: فحص HTTP وcanonical وlang لروابط الخريطة الـ18؛ إصلاح طلب JSON غير المنشور في المدونة العربية؛ اجتاز البناء وفحص SEO لـ18 صفحة واختبارات موافقة التتبع (2/2). أُرسلت الخريطة إلى GSC: Success، 18 صفحة مكتشفة. فهرسة الصفحات ما زالت قيد المعالجة.
- 31 أكتوبر 2026، الدفعة الثانية: إصلاح قائمة الهاتف في الصفحات العربية، إضافة مسار من المقال إلى Google Play مع توضيح لغة التطبيق في الإنجليزية، تعريب روابط التذييل، وإضافة تاريخ التعديل للمقالات الإنجليزية في sitemap. أُعد حدث نقر للمتجر لا يعمل دون موافقة Analytics ومعرّف GA4. لم يظهر Web stream في GA4، وفحص PageSpeed لم يعطِ نتيجة بسبب 429. تفاصيل الأدلة في `docs/seo-audit-2026-10-31.md`.
- 31 أكتوبر 2026، بداية خطة محتوى نوفمبر: تحديث مقال الجوع العاطفي بلغتيه مع الحفاظ على الروابط الحالية وإظهار تاريخ التعديل الحقيقي؛ متابعة بياناته في 7 نوفمبر قبل الحكم على الأثر.


### 12 December 2026 — existing-content improvements

- Expanded the Arabic guilt-after-eating, emotional-hunger-or-physical-hunger and stress-eating-gentle-pause articles with practical examples, clearer answers and relevant internal links. Updated the two existing English translations. Titles, URLs and original publication dates remain unchanged. Content stays editable through blog/posts.json in the admin panel.
- Preserved the existing English privacy disclosure in the generator: rebuilding previously removed the already-published Meta/TikTok campaign-measurement section. No new policy claims or tracking were introduced.
- Validation: build and SEO checks (29 indexable pages); generated internal links and publication package checked before publishing.
- Measurement hypothesis: clearer answers and internal links may increase relevant non-brand impressions, clicks and onward reading for these three pages. Assess page/query results after deployment; no ranking guarantee.
- Review: 2 January 2027 for an early check; 9 January for a 28-day post-change comparison against the preceding 28 days. Separate branded queries, language and device; avoid conclusions from tiny samples.

### 19 December 2026 — discovery and measured baseline

- Confirmed two articles already published on 13 and 16 December; deferred additional articles to avoid duplicate weekly output without query evidence. Added contextual incoming links from two relevant older articles, preserving admin editing and existing titles/dates.
- Search Console: 7 clicks / 292 impressions / 2.4% CTR / position 9.3 for chart dates 25 October–17 December, Web (text). This is not a matched-period growth comparison. Eating-from-boredom is now confirmed indexed; no repeat request needed.
- Build, SEO checks (31 pages), package and live pre-deployment HTTP/canonical/language/hreflang checks passed. Full evidence, page baseline, limitations and deployment record: [19 December review](seo-review-2026-12-19.md).
- Next: 26 December mobile and Google Play path; 2 January equal-period 28-day performance review; 9 January full post-change review of the 12 December edits. No new tracking enabled.
