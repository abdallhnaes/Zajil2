# زاجل - نسخة نفس تصميم PWA تمامًا

هذه النسخة تستخدم نفس ملفات التصميم التي أرسلتها داخل:
`app/src/main/assets/zajel_bus_app/index.html`

## ماذا تغير؟
- اسم التطبيق: زاجل
- الأيقونة: حرف N
- الواجهة: نفس تصميم تطبيق فواتير باص الزاجل PWA تمامًا
- التطبيق يعمل داخل Android WebView محليًا بدون استضافة
- البيانات تبقى محفوظة داخل الجهاز باستخدام localStorage
- ملف GitHub Actions موجود وجاهز لاستخراج APK

## طريقة استخراج APK
1. فك الضغط.
2. ارفع محتويات المجلد إلى GitHub.
3. ادخل إلى Actions.
4. شغّل Build Zajel APK.
5. نزّل Artifact باسم Zajel-Exact-Design-APK.
6. داخله ستجد Zajel.apk.

## مكان تعديل التصميم
إذا أردت تعديل الشكل لاحقًا:
`app/src/main/assets/zajel_bus_app/index.html`
