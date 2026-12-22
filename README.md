# Deutsch mit Abanoub — Version 5.1 / Stage 3

تطوير تراكمي مبني على مشروع Stage 3 الأصلي، مع الحفاظ على واجهته وخصائصه الأساسية.

## ما تم تطويره في هذه المرحلة
- **German Academy:** إضافة 3 دروس جديدة إلى بداية مسار Goethe A1: `Sich kennenlernen` (البيانات الشخصية والتهجئة)، `Am Arbeitsplatz` (التعارف في العمل)، و`Hallo, wie geht's?` (السؤال عن الحال). الدروس تحتوي شرحًا عربيًا وأمثلة مترجمة واختبارات قصيرة.
- **Goethe Academy:** إضافة تدريب تفاعلي أصلي لمهارات Hören وLesen وSchreiben وSprechen، مع تصحيح وتفسير ونتيجة. التدريبات من إعداد التطبيق وليست مواد رسمية من Goethe.
- **Berufswelt:** إضافة سيناريوهات تفاعلية للمستشفى والمختبر ومقابلة التدريب المهني ومواقف Ausbildung، مع ترجمة عربية.
- **قاموس A1:** إضافة 112 معنى عربيًا مُراجعًا إلى الكلمات التي كانت بلا ترجمة. التغطية الآن 373 من 681؛ لا ندّعي اكتمال ترجمة القائمة. أمثلة القاموس الألمانية ما زالت تحتاج ترجمة عربية منهجية.
- إصلاح البحث عندما تكون خانة المعنى العربي فارغة، وتحديث رقم الإصدار وذاكرة التخزين المؤقت.
- الحفاظ على German World المطوّر في المرحلة السابقة.

## ما لم يكتمل بعد
- ترجمة بقية 308 مداخل في قائمة A1 ومراجعة الجمع وأدوات التعريف لكل مدخل.
- ترجمة أمثلة القاموس الـ681.
- بناء محتوى A2 وB1 وB2 الفعلي؛ بطاقات المستويات لا تعني أن تلك المستويات مكتملة.
- اختبار شامل على أجهزة Android وiOS ومتصفحات فعلية.

## التشغيل
شغّل المشروع عبر HTTPS أو localhost (مثل `python3 -m http.server`) حتى يعمل Service Worker. يحتاج النطق إلى دعم SpeechSynthesis وصوت ألماني متاح على الجهاز.

## Version 5.2 – Deutschland entdecken

Added a complete interactive city-discovery area (`discover.js`) with 24 German cities. It includes:
- Search by city, Arabic name, state, or city theme.
- Filters for modern cities, culture/history, waterfront cities, nature, favorites, and explored cities.
- Individual city pages with Arabic introductions, notable places, practical notes, German vocabulary, and a travel phrase.
- Browser German text-to-speech for vocabulary and travel phrases (availability depends on the device/browser voice package).
- A local favorites list and a virtual travel passport with explored-city stamps, stored in browser localStorage.
- Responsive layouts for desktop and mobile, including a mobile navigation shortcut.

### City photography and attribution
City photographs are served from Wikimedia Commons using each file's Special:FilePath endpoint. The city detail page displays the photographer/creator and the stated license, and links to the original Commons file page. The city image inventory and attribution details were sourced from the city-photography index at https://vergabezone.de/bilder/en/ (section “Germany in pictures”), which lists the Commons source files, creators, and licenses. Images require an internet connection; the app shell and learning code remain available through the existing service-worker cache. Please retain the per-city attribution shown in the app when redistributing or modifying this build, and check each original file page for any additional license conditions.

### Notes
- The city guide currently contains 24 cities as an initial curated collection, not a complete directory of all German cities or all 16 federal states.
- Explored cities and favorites are stored locally in the browser on the current device; they are not synced between devices.
- City photographs are external resources and are not bundled into the ZIP, keeping the PWA package small.
