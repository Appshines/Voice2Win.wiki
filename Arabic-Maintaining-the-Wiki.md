# صيانة Wiki

Wikis على GitHub هي مستودعات Git منفصلة. يمكن لواجهة سطر الأوامر الخاصة بـ GitHub (`gh`) المصادقة على Git، وتمكين أو فتح Wiki، وتوفير سياق المستودع، لكنها لا تتضمن حاليًا أمرًا أصليًا لإنشاء أو تحرير صفحات Wiki.

## الإعداد لمرة واحدة

يجب أن توجد الصفحة الأولى قبل أن يكشف GitHub عن مستودع Wiki للاستنساخ. هذا Wiki قد تم تهيئته بالفعل، لذلك يمكن للمديرين استخدام سير العمل المحلي مباشرة.

المصادقة وتكوين معالجة بيانات اعتماد Git:

```powershell
gh auth login
gh auth setup-git
```

استنساخ مستودع Wiki:

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## التحرير والنشر

كل ملف Markdown هو صفحة واحدة. يصبح اسم الملف عنوان الصفحة؛ على سبيل المثال، يتم نشر `Getting-Started.md` كـ `Getting-Started`. يتحكم `_Sidebar.md` في شريط التنقل الجانبي.

بعد التحرير:

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

تظهر فقط التغييرات المدفوعة إلى الفرع الافتراضي لمستودع الويكي للقراء.

## أوامر GitHub CLI المفيدة

افتح الويكي:

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

تحقق من أن الميزة مفعلة:

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

فعّلها إذا لزم الأمر:

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## قواعد المحتوى

- جمّع الصفحات حسب اللغة واستخدم تسميات متسقة داخل كل لغة.
- اجعل صفحة **الرئيسية** قصيرة وأرسل المعلومات التفصيلية إلى صفحات مخصصة.
- حدّث `_Sidebar.md` كلما تمت إضافة صفحة أو حذفها أو إعادة تسميتها.
- فضّل الوصف المستقر على لقطات الشاشة الخاصة بالإصدارات أو أسماء ملفات التنزيل المحددة.
- وثق الاختلافات بين المنصات بشكل صريح.
- اشرح الاختصار في المرة الأولى التي يظهر فيها على الصفحة.
- لا تنشر أبدًا رموز الاقتران أو كلمات المرور أو سجلات خاصة أو تسجيلات شخصية.
- اختبر كل رابط داخلي بعد إعادة تسمية الصفحة.

الدليل الرسمي لـ GitHub: [إضافة أو تحرير صفحات الويكي](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).

