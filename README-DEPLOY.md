# مكنة — نسخة static جاهزة للنشر على GitHub Pages

الفولدر ده فيه الموقع كامل كملفات ثابتة. مفيش build، مفيش functions، مفيش redirects، مفيش أي اعتماد على Netlify.

## 1) الملفات (10 ملفات، كلها في الجذر)

| الملف | إيه هو |
|---|---|
| `index.html` | الصفحة الرئيسية (بتتفتح تلقائيًا على `/`) |
| `senior.html` | خدمة كبار السن |
| `order.html` | صفحة الطلب / المحاكاة |
| `courier.html` | صفحة الانضمام كمندوب |
| `heliopolis.html` | صفحة منطقة مصر الجديدة |
| `mohandessin.html` | صفحة منطقة المهندسين |
| `sheikh-zayed.html` | صفحة منطقة الشيخ زايد |
| `sitemap.xml` | خريطة الموقع (للأرشفة) |
| `robots.txt` | قواعد الزحف |
| `.nojekyll` | ملف فاضي بيمنع GitHub من تشغيل Jekyll على الملفات (أمان زيادة) |

كل الـ CSS والـ SVG جوه الملفات نفسها، مفيش أي صور أو خطوط أو سكربتات خارجية، فمفيش أي مسار ممكن يتكسر.

## 2) التعديل الوحيد المطلوب قبل النشر

الملفات فيها مكان محجوز اسمه `__SITE_URL__` (في `sitemap.xml` و`robots.txt` ووسوم `canonical` و`og:url` في صفحات المناطق). لازم يتبدل بالرابط النهائي بعد ما نعرف اسم المستخدم على GitHub:

```bash
# مثال لو المستخدم mohammedgalal500500 واسم الريبو mkena
cd mkena-static
sed -i 's|__SITE_URL__|https://mohammedgalal500500.github.io/mkena|g' *.html sitemap.xml robots.txt
```

- الروابط الداخلية كلها نسبية (`index.html`, `senior.html`, `order.html?step=2` …) فمش محتاجة أي تعديل.
- `index.html` في الجذر بيتقدم تلقائيًا على `https://<user>.github.io/mkena/` — مش محتاج تحويل من `/`.
- مش محتاجين روابط من غير `.html`؛ كل اللينكات في الموقع بتشاور على `.html` صريح.
- على الخطة المجانية، GitHub Pages بيطلب إن الريبو **public**. لو مش عايز الكود ظاهر، لازم خطة مدفوعة أو استضافة تانية.

## 3) رأيي الفني: GitHub Pages ولا Cloudflare Pages؟

**GitHub Pages هو الاختيار الصح دلوقتي**، لسبب واحد قاطع: محمد جرّب `jquery.github.io` من موبايله على شبكته وفتح. يعني النطاق `github.io` نفسه مش محجوب عنده. أي حل تاني هيبقى تجربة جديدة مش مضمونة.

الأدلة اللي جمعتها:

- **Netlify محجوب فعلاً في مصر**، مش مشكلة عندنا: تقارير متكررة على منتدى Netlify من يونيو 2026 (‏`*.netlify.app` كله واقف على TE Data وVodafone وOrange وWE، وبيشتغل بـ VPN): https://answers.netlify.com/t/164189 و https://answers.netlify.com/t/164225 و https://answers.netlify.com/t/169734
- **الحجب مش على Netlify بس، هو على النطاقات الفرعية عمومًا** — نقاش r/Egypt_Developers في أغسطس 2026: «Egypt has blocked subdomains… any netlify deployed site doesn't work»، وواحد تاني بيقول Cloudflare Pages شغال عنده: https://www.reddit.com/r/Egypt_Developers/comments/1vgb40k/
- **Cloudflare Pages اتأثر برضه في مصر** في 8 أغسطس 2026 (انقطاع استمر ~3 ساعات واتحل): https://www.cloudflarestatus.com/incidents/ydgyl9v3g02s — يعني `pages.dev` مش مضمون 100% زي أي نطاق فرعي.
- **GitHub Pages**: محمد نفسه أكد إن `jquery.github.io` فتح عنده. مفيش تقارير حجب لـ `github.io` في مصر لقيتها.

الخلاصة العملية: ننشر على GitHub Pages دلوقتي، ونحتفظ بـ Cloudflare Pages كخطة بديلة لو حصل حجب لـ `github.io` بعدين. ولما محمد يشتري دومين خاص (زي `mkena.com`)، الحجب ده كله بيختفي لأن الحجب على النطاقات الفرعية المجانية مش على الدومينات الخاصة — ووقتها ينفع أي استضافة.

## 4) خطوات النشر على GitHub Pages

### أ) من واجهة الموقع (أسهل وأسرع، من غير أي أوامر)

1. حساب على github.com بالإيميل `mohammedgalal500500@gmail.com`.
2. **New repository** → الاسم `mkena` → **Public** → من غير README ولا .gitignore → **Create repository**.
3. في صفحة الريبو: **uploading an existing file** → اسحب الـ 10 ملفات (كلها، بما فيها `.nojekyll`) → **Commit changes**.
4. **Settings** → **Pages** → تحت *Build and deployment*: Source = **Deploy from a branch**، Branch = **main**، Folder = **/ (root)** → **Save**.
5. استنى دقيقة–دقيقتين، والصفحة نفسها هتعرض الرابط: `https://<username>.github.io/mkena/`.
6. شغّل أمر `sed` اللي فوق على نسخة الملفات قبل الرفع لو عايز الـ canonical صح من أول مرة (أو ارفع وبعدين عدّل الملفات من واجهة GitHub).

### ب) من الطرفية (لو حبينا نرفع بسرعة لما الباسورد يبقى جاهز)

```bash
cd /downloads/mkena-static
sed -i 's|__SITE_URL__|https://<USERNAME>.github.io/mkena|g' *.html sitemap.xml robots.txt
git init -b main
git config user.name "Mohammed Galal"
git config user.email "mohammedgalal500500@gmail.com"
git add -A && git commit -m "mkena static site"
git remote add origin https://github.com/<USERNAME>/mkena.git
git push -u origin main
# بعد أول push: Settings → Pages → Deploy from a branch → main → / (root) → Save
```

لو الريبو اتعمل من الواجهة وفاضي، نفس الأوامر تنفع مع `git push -u origin main --force`.

### ج) التحقق بعد النشر

- افتح `https://<username>.github.io/mkena/` من موبايل مصري (شبكة محمد) — لازم يفتح في أقل من 3 ثواني.
- اتأكد إن الصفحات دي بتفتح: `/senior.html`، `/order.html`، `/courier.html`، `/heliopolis.html`، `/mohandessin.html`، `/sheikh-zayed.html`.
- اتأكد إن `/sitemap.xml` و`/robots.txt` بيرجعوا 200.
- جرّب زرار «رجوع» واللينكات بين المناطق — كلها نسبية ومفروض تشتغل زي ما هي.

## 5) ملاحظات

- الموقع لسه «نسخة تجريبية» ببيانات وهمية، والتنبيهات والوسوم دي مقصودة.
- مفيش أي إعلان أو تحليلات أو تتبع في الملفات، فمفيش حاجة محتاجة موافقة إضافية.
- الملف `README-DEPLOY.md` ده مش جزء من الموقع؛ مش لازم يترفع، ومش بيأثر لو اترفع.
