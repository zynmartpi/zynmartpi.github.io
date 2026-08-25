<div align="center">

# ZYNMART Updates

![ZynMart](img/1.png)

### سوق مبني للمجتمع على شبكة Pi Network

<br>

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Pi Network](https://img.shields.io/badge/Pi_Network-F5C518?style=for-the-badge&logo=pinetwork&logoColor=black)

<br>

[![GitHub stars](https://img.shields.io/github/stars/zynmartpi/updatezyn?style=for-the-badge&logo=github)](https://github.com/zynmartpi/updatezyn)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](#الرخصة)

<br>

[التحديثات](#-التحديثات) • [لماذا ZYNMART؟](#-لماذا-zynmart) • [كيف تشغل الموقع](#-كيف-تشغل-الموقع) • [الرخصة](#-الرخصة)

</div>

---

## النظرة العامة

موقع ZynMart Updates هو واجهة عربية لعرض آخر التحديثات والتطورات على منصة ZynMart — سوق إلكتروني مبني للمجتمع على شبكة Pi Network.

<br>

## الميزات

| الميزة | الوصف |
|--------|-------|
| 🎨 تصميم عربي RTL | واجهة عربية كاملة من اليمين لليسار |
| 📱 متجاوب | يعمل على جميع الأجهزة — موبايل، تابلت، كمبيوتر |
| 🌙 Mulish Font | خط جميل وواضح |
| 📄 3 صفحات | الرئيسية، تفاصيل التحديث، الرؤية |
| 🚀 خفيف | بدون أي مكتبات خارجية — HTML + CSS فقط |
| 🔍 SEO جاهز | meta tags + sitemap + robots.txt |
| 💰 AdSense جاهز | placeholders جاهزة للتعبئة |
| 🌐 GitHub Pages | جاهز للنشر المباشر |

<br>

## لماذا ZYNMART

<div dir="rtl">

لماذا يختار المستخدم ZYNMART بدل أي سوق إلكتروني آخر؟

</div>

- 🛒 **سوق إلكتروني** — عرض وبيع المنتجات بسهولة
- 💰 **دفع بالـ Pi** — استخدام عملة Pi Network للشراء والبيع
- 📦 **نظام طلبات** — تتبع الطلبات من الشراء إلى الاستلام
- 🏪 **بوتيكات** — متاجر شخصية لكل بائع
- 🎬 **خلاصة (Feed)** — محتوى اجتماعي + منتجات
- 🗺️ **خريطة** — عرض المنتجات على الخريطة
- ⭐ **اشتراكات** — ميزات إضافية للمشتركين
- 👤 **ملف شخصي** — تعديل الملف الشخصي والصورة

<br>

## كيف تشغل الموقع

### المتطلبات

- متصفح حديث

### التشغيل المحلي

```bash
# 1. استنساخ المستودع
git clone https://github.com/zynmartpi/updatezyn.git

# 2. الدخول للمجلد
cd updatezyn

# 3. فتح المتصفح
# افتح index.html مباشرة في المتصفح
```

أو استخدم خادم محلي:

```bash
# باستخدام Python
python -m http.server 8000

# باستخدام Node.js
npx serve .
```

ثم افتح `http://localhost:8000`

<br>

## هيكل المشروع

```
updatezyn/
├── index.html          # الصفحة الرئيسية — آخر التحديثات
├── update.html         # صفحة تفاصيل التحديث
├── vision.html         # لماذا ZYNMART مختلف
├── style.css           # الأنماط — تصميم عربي RTL
├── CHANGELOG.md        # سجل التحديثات
├── sitemap.xml         # خريطة الموقع لمحركات البحث
├── robots.txt          # إعدادات الم crawler
├── .nojekyll           # تعطيل Jekyll في GitHub Pages
├── .gitignore
└── img/
    └── 1.png           # صورة الترويسة
```

<br>

## التحديثات

| التاريخ | الإصدار | الوصف |
|---------|---------|-------|
| 25 أغسطس 2026 | 1.1.0 | Database Audit + Testing + AdSense + SEO |
| 25 أغسطس 2026 | 1.0.5 | التحديث الشامل — استقرار + أمان + أداء |
| 25 أغسطس 2026 | 1.0.1 | الرؤية — ما الذي يجعل ZYNMART مختلفًا |

<br>

## النشر على GitHub Pages

```bash
# 1. أنشئ مستودع جديد على GitHub
# 2. ادفع الملفات
git remote add origin https://github.com/zynmartpi/updatezyn.git
git push -u origin master

# 3. روح الإعدادات → Pages → فعّل من master
# 4. الموقع يولي متاح على:
#    https://zynmartpi.github.io/updatezyn/
```

<br>

## إضافة Google AdSense

1. سجّل في [Google AdSense](https://www.google.com/adsense/)
2. احصل على `pub-XXXXXXXXXXXXXXXX`
3. افتح كل ملف HTML وبدّل التعليق:

```html
<!-- قبل -->
<!-- <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script> -->

<!-- بعد -->
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
```

4. نفس الشي لـ ad slots في الصفحة.

<br>

## التقنيات

<div align="center">

| التقنية | الاستخدام |
|---------|-----------|
| HTML5 | البنية الأساسية |
| CSS3 | التصميم والأنماط |
| Google Fonts | خط Mulish |
| SVG | الأيقونات |
| Open Graph | مشاركة التواصل الاجتماعي |

</div>

<br>

## المساهمة

<div dir="rtl">

المساهمة مفتوحة للجميع. إذا وجدت خطأ أو عندك اقتراح:

</div>

1. Fork المستودع
2. أنشئ فرع جديد (`git checkout -b feature/اسم-الميزة`)
3. احفظ التغييرات (`git commit -m 'أضف ميزة جديدة'`)
4. ادفع (`git push origin feature/اسم-الميزة`)
5. افتح Pull Request

<br>

## الرخصة

<div dir="rtl">

هذا المشروع مرخص بموجب [MIT License](LICENSE).

</div>

```
MIT License

Copyright (c) 2026 ZynMart Team

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
```

<br>

<div align="center">

** مبني بـ ❤️ للمجتمع Pi Network **

[zynmart.pages.dev](https://zynmart.pages.dev) • [ZYNMART Updates](https://zynmartpi.github.io/updatezyn)

</div>
