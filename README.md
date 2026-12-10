# SnapScan — Multi-Document Scanner

**SnapScan** is a lightweight, browser-based document scanner. Capture pages with your device camera or upload existing images, organize pages into documents, apply basic image adjustments, and export your scans as PDF files.

**SnapScan** هو ماسح مستندات بسيط يعمل من خلال المتصفح. التقط الصفحات باستخدام كاميرا جهازك أو حمّل الصور، ونظّم الصفحات ضمن مستندات، وطبّق تعديلات أساسية على الصور، ثم صدّر عمليات المسح إلى ملفات PDF.

## Features | المميزات

- **Camera scanning:** Capture document pages using the device camera.  
  **المسح بالكاميرا:** التقاط صفحات المستندات باستخدام كاميرا الجهاز.
- **Image upload:** Upload multiple images from a phone or computer.  
  **تحميل الصور:** تحميل عدة صور من الهاتف أو الكمبيوتر.
- **Document organization:** Create, select, rename, and delete documents.  
  **تنظيم المستندات:** إنشاء المستندات وتحديدها وإعادة تسميتها وحذفها.
- **Page management:** Rotate, move, delete, and preview individual pages.  
  **إدارة الصفحات:** تدوير الصفحات ونقلها وحذفها ومعاينتها.
- **Image adjustments:** Apply grayscale or enhanced contrast to a page.  
  **تحسين الصور:** تطبيق التدرج الرمادي أو تحسين التباين على الصفحة.
- **PDF export:** Export all documents into one PDF or export only the current document. Choose side-by-side or top-and-bottom page layouts.  
  **تصدير PDF:** تصدير جميع المستندات في ملف PDF واحد أو تصدير المستند الحالي فقط، مع اختيار ترتيب الصفحات جنباً إلى جنب أو أعلى وأسفل.
- **PDF preview:** Preview the combined PDF in the browser before downloading.  
  **معاينة PDF:** معاينة ملف PDF الموحّد في المتصفح قبل تنزيله.
- **English and Arabic interface:** Switch languages using the language button in the header. The selection is saved in the browser.  
  **واجهة باللغتين العربية والإنجليزية:** التبديل بين اللغتين باستخدام الزر الموجود في أعلى الصفحة، مع حفظ الاختيار في المتصفح.

## Getting Started | البدء

1. Open [SnapScan](https://ghadaalani06-cmd.github.io/scan/) in a modern browser, or serve `index.html` locally.
2. Choose **Start Camera** and allow camera access, or choose **Upload Images**.
3. Create or select a document, then add pages.
4. Use the page controls to rotate, enhance, move, or remove pages.
5. Choose a PDF layout and export the current document or all documents.

١. افتح [SnapScan](https://ghadaalani06-cmd.github.io/scan/) في متصفح حديث، أو شغّل ملف `index.html` محلياً.
٢. اختر **تشغيل الكاميرا** واسمح بالوصول إلى الكاميرا، أو اختر **تحميل الصور**.
٣. أنشئ مستنداً أو حدّد مستنداً موجوداً، ثم أضف الصفحات.
٤. استخدم أدوات الصفحة لتدويرها أو تحسينها أو نقلها أو حذفها.
٥. اختر تخطيط PDF ثم صدّر المستند الحالي أو جميع المستندات.

## Run Locally | التشغيل محلياً

No build step or package installation is required. The app is a single HTML file.

لا يحتاج التطبيق إلى عملية بناء أو تثبيت حزم. يتكوّن التطبيق من ملف HTML واحد.

For camera access, use **HTTPS** or **localhost**. Browsers generally block camera access on ordinary, insecure HTTP pages.

للوصول إلى الكاميرا، استخدم اتصال **HTTPS** أو **localhost**. تمنع المتصفحات عادةً الوصول إلى الكاميرا عبر صفحات HTTP غير الآمنة.

## Technologies | التقنيات

- HTML5
- CSS3
- Vanilla JavaScript
- [jsPDF 2.5.1](https://github.com/parallax/jsPDF) via CDN

## Notes | ملاحظات

- PDF generation requires an internet connection to load the jsPDF library from its CDN.
- Scanned pages are kept in the current browser session; this version does not provide permanent cloud storage or account-based syncing.
- Camera permissions depend on the browser and device.

- يتطلب إنشاء ملفات PDF اتصالاً بالإنترنت لتحميل مكتبة jsPDF من شبكة CDN.
- تُحفظ الصفحات الممسوحة ضمن جلسة المتصفح الحالية؛ ولا يوفّر هذا الإصدار تخزيناً دائماً على السحابة أو مزامنة مرتبطة بحساب.
- يعتمد السماح باستخدام الكاميرا على المتصفح والجهاز.

## License | الترخيص

No license file is currently included in this repository. Add a license before redistributing the project under specific terms.

لا يتضمن هذا المستودع حالياً ملف ترخيص. أضف ترخيصاً قبل إعادة توزيع المشروع وفق شروط محددة.
