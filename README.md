# sutoor-books

نصوص الكتب لتطبيق **سطور**، بصيغة JSON مقسمة جمل.
الصيغة موثقة في مستودع التطبيق: `docs/book-format.md`.

## الاستخدام
```
https://cdn.jsdelivr.net/gh/stonxmg-lang/sutoor-books@<tag>/catalog.json
https://cdn.jsdelivr.net/gh/stonxmg-lang/sutoor-books@<tag>/books/<id>/book.json
https://cdn.jsdelivr.net/gh/stonxmg-lang/sutoor-books@<tag>/books/<id>/chapters/01.json
```
استخدم tag ثابت (مثلًا `v1`) مش `main`.

## الرخص
- **الأغلفة** (`cover.jpg`): مصدر ورخصة كل غلاف في `cover` جوه `book.json`. غلاف طوق الحمامة من مخطوطة ليدن Or. 927 (مكتبة جامعة ليدن) تحت [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)، والباقي ملكية عامة.
- كل النصوص هنا **ملكية عامة** (مؤلفوها ماتوا من أكتر من 70 سنة) أو برخصة تسمح بالنشر، والتفاصيل في `license` جوه كل `book.json`.
- النسخ المأخوذة من [ويكي مصدر](https://ar.wikisource.org) منشورة تحت [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)، ومصدر كل كتاب في `source.url`. والمستودع ده بنفس الرخصة.

| الكتاب | الكاتب | المصدر |
|---|---|---|
| الأجنحة المتكسرة | جبران خليل جبران (ت 1931) | ويكي مصدر |
| كليلة ودمنة | ابن المقفع (ت 759) | ويكي مصدر |
| طوق الحمامة | ابن حزم الأندلسي (ت 1064) | ويكي مصدر |
