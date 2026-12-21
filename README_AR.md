# SmartAgent — مشروع أندرويد (Kotlin + Jetpack Compose)

تطبيق مساعد ذكي تنفيذي (AI Agent) للأندرويد يدعم **Multi-Model Routing** (Gemini + Claude + OpenAI) وتنفيذ مهام حقيقية على الهاتف عبر **Function Calling** و**Android Intents** و**Accessibility Service**.

## المميزات المدمجة
- **موزع ذكي (Auto Router):** يختار الموديل الأنسب تلقائياً (مثلاً Claude للكتابة والكود، Gemini للسرعة والتنفيذ).
- **أدوات تنفيذ فعلية (`AndroidToolExecutor`):**
  - `open_app`: فتح أي تطبيق مثبت على الجهاز بالاسم.
  - `set_alarm`: ضبط منبه.
  - `create_calendar_event`: إضافة موعد للتقويم.
  - `draft_email` و `draft_sms`: تجهيز مسودات بريد ورسائل نصية.
  - `open_url`: فتح روابط ويب.
  - `save_memory` و `get_memories`: ذاكرة محلية دائمة لتفضيلاتك.
  - `read_screen_text` و `click_screen_text`: قراءة محتوى الشاشة والضغط على الأزرار (بعد تفعيل Accessibility Service).
- **أوامر صوتية:** زر مايكروفون مدمج باللهجة المصرية (`ar-EG`).

## خطوات استخراج ملف الـ APK
1. فك ضغط الملف `SmartAgentAndroid.zip`.
2. افتح المجلد داخل **Android Studio**.
3. انتظر حتى ينتهي **Gradle Sync**.
4. من القائمة العلوية اختر:
   **Build → Build Bundle(s) / APK(s) → Build APK(s)**
5. ثبّت الـ APK على هاتفك، افتح **الإعدادات** داخل التطبيق، وأضف مفتاح API واحد على الأقل (Gemini أو Claude أو OpenAI).
6. اختياري: فعّل **SmartAgent** من إعدادات إمكانية الوصول (Accessibility) في الهاتف لتفعيل ميزة قراءة الشاشة والتحكم فيها.

> **ملاحظة أمنية:** مفاتيح الـ API تُحفظ محلياً في جهازك فقط في هذه النسخة. لو ناوي تنشر التطبيق للناس، حطّ سيرفر وسيط (Backend) يحفظ المفاتيح بدل تخزينها داخل التطبيق.
