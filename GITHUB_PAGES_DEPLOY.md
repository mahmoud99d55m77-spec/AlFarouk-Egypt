# دليل النشر على GitHub Pages — منصة الفاروق المصرية

> [!NOTE]
> هذا المشروع مستقل بالكامل عن منصة ليان ولا يستخدم Netlify نهائياً.
> جميع الملفات الجاهزة للنشر موجودة داخل مجلد `docs/` بمسارات نسبية (`./`) وملف `.nojekyll` مهيّأ لـ **GitHub Pages**.

## خطوات النشر (بعد مراجعتك وموافقتك)

1. أنشئ مستودعاً جديداً على GitHub باسم مثلاً `alfarouk-egypt-platform`.
2. من داخل مجلد المشروع `C:\Users\mahmoud\.gemini\antigravity\scratch\alfarouk-platform` نفّذ:
   ```powershell
   git init
   git add docs/ BOOKS_AUDIT_REPORT.md CLOUD_DB_PLAN.md GITHUB_PAGES_DEPLOY.md
   git commit -m "Initial release: Al-Farouk Egyptian Educational Platform"
   git branch -M main
   git remote add origin https://github.com/<USERNAME>/alfarouk-egypt-platform.git
   git push -u origin main
   ```
3. من إعدادات المستودع على GitHub:
   - **Settings** ← **Pages**
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` — والمجلد: `/docs` ← **Save**
4. خلال دقيقتين ستعمل المنصة على الرابط:
   `https://<USERNAME>.github.io/alfarouk-egypt-platform/`

## بيانات الدخول الافتراضية الجاهزة للتجربة
- **الإدارة (التحكم الكامل والإعدادات):** `AlFaroukAdmin2026`
- **حساب المعلم 1 (يرى طلابه فقط بدون إعدادات):** `Teacher2026` *(أ. محمود الفاروق)*
- **حساب المعلم 2 (يرى طلابه فقط بدون إعدادات):** `Teacher2` *(أ. سارة أحمد)*
- **أمثلة أكواد الطلاب الجاهزة لكل المراحل والشُعب:**
  - التأسيس: `F1-01`
  - الابتدائي عربي: `P1-01` إلى `P6-01`
  - الابتدائي لغات: `PL1-01` إلى `PL6-01`
  - الإعدادي: `M1-01` إلى `M3-01`
  - أولى ثانوي: `H1-01`
  - تانية ثانوي علمي / أدبي: `H2SCI-01` / `H2LIT-01`
  - تالتة ثانوي (عام كامل): `H3SCI-01` (علمي علوم) • `H3MATH-01` (علمي رياضة) • `H3LIT-01` (أدبي)
