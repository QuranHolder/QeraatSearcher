# Permanent Instructions for AI Agents (تعليمات دائمة للمساعدين الآليين)

> **CRITICAL ARCHITECTURAL CONSTRAINTS - DO NOT BREAK**
> أي تعديل في تطبيق «باحث القراءات» (`qeraat-native`) يجب أن يلتزم بدقة بالقواعد والتعليمات المعمارية التالية:

---

## 1. حظر استخدام أيقونة أو رمز البريق واللمعان نهائياً (Strict Prohibition of Sparkle Icons & Symbols)

> **قاعدة حتمية دائمة - STRICTLY PROHIBIT SPARKLE ICONS AND SYMBOLS EVERYWHERE**
> يُمنع منعاً باتاً استخدام أيقونة البريق (Sparkle / Lucide `Sparkles` / أيقونات النجوم السحرية) أو الرموز التعبيرية للبريق واللمعان والذكاء الاصطناعي (`✨`) في أي مكان في التطبيق (الواجهات، القوائم، الأزرار، البطاقات، شاشات الميزات الجديدة `WhatsNewModal`، قواميس اللغات `ar.json` / `en.json`، شاشات الإحصائيات، وسجلات التغيير Changelogs).
> يجب استبدالها دائماً بأيقونات موضوعية معبرة تناسب الطابع القرآني والإسلامي الرصين (مثل `BookOpen`, `Award`, `Info`, `Lightbulb`, `GitCompare`) أو إزالتها تماماً دون بديل.

---

## 2. رسائل الالتزام باللغة العربية (Commit Messages in Arabic)

> **قاعدة دائمة - ALWAYS WRITE COMMIT MESSAGES IN ARABIC**
> يجب كتابة كافة رسائل الالتزام (Git commit messages) باللغة العربية حصراً وبشكل واضح وموجز ودقيق يعبر عن التغييرات المنجزة (مثال: `تحسين(الواجهة): استبدال أيقونات البريق بأيقونات معبرة وضبط تعليمات الوكلاء`).

---

## 3. محرك قواعد البيانات دون إنترنت (Offline-First SQLite Engine & In-Memory Indexes)

- يعتمد التطبيق كلياً على العمل دون اتصال بالإنترنت عبر مكتبة `sql.js` (WebAssembly) وقاعدتي البيانات `qeraat_data_v1.db` و `qeraat_more_v1.db`.
- يجب الحفاظ دائماً على الفهارس البرمجية داخل الذاكرة (In-Memory Indexes) المنشأة في `src/lib/sqljs-db.ts` لضمان استجابة الاستعلامات في أجزاء من الثانية.
- يجب التحقق الصارم من أسماء أعمدة القراء والرواة (`includeQarees`) عبر التعبير النمطي المعتمد `^(Q([1-9]|10)|R([1-9]|10)_[12])$` لمنع أخطاء SQL Injection أو أخطاء الأعمدة غير الموجودة.
- في تحديثات قواعد البيانات الهوائية (OTA Updates)، يجب الحفاظ على ختم الإصدار في IndexedDB وعدم كسر مسارات التخزين المؤقت.

---

## 4. التعريب ومزامنة القواميس (Localization Parity: ar.json & en.json)

- عند إضافة أو تعديل أي مفتاح في قاموس الواجهة، يجب تحديث كلا الملفين بالتزامن وبنفس البنية:
  - `src/dictionaries/ar.json`
  - `src/dictionaries/en.json`
- يجب دعم اتجاه العرض ديناميكياً (`dir={isRtl ? 'rtl' : 'ltr'}`) واحترام خطوط وعلامات التشكيل القرآنية.

---

## 5. حظر إضافة أذونات حساسة للمتجر (No Store-Restricted Native Permissions)

- يُمنع إضافة أي أذونات غير ضرورية في `AndroidManifest.xml` أو `Info.plist` تسبب قيوداً أو استمارات إفصاح في Google Play أو Apple App Store.

---

## 6. تزامن أرقام الإصدارات عبر المنصات الأربع (Version Synchronization)

عند إصدار نسخة جديدة، يجب تحديث أرقام الإصدارات بشكل متطابق في الملفات الأربعة التالية:
1. `package.json` (Web / Root)
2. `electron/package.json` (Electron Desktop)
3. `android/app/build.gradle` (`versionCode` + `versionName`)
4. `ios/App/App.xcodeproj/project.pbxproj` (`MARKETING_VERSION` + `CURRENT_PROJECT_VERSION`)
