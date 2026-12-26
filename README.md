# LAB 33 — مختبر هندسة الزلازل والهندسة الزلزالية
# LAB 33 — Earthquake & Seismic Engineering Lab

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

🔗 المعاينة Live preview: https://murtaza-omr.github.io/lab-earthquake-seismic/
📦 المستودع Repository: https://github.com/Murtaza-omr/lab-earthquake-seismic
🧪 المنصة الموحدة Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
🏠 منصة المطور مرتضى Mortada Platform: https://murtaza-omr.github.io/

## العربية
مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي) بحسابات حقيقية ولوحة تحكم حية من 14 مؤشراً ومساعد صابونة AI:
1. **الحركة الأرضية**: عيّنة اصطناعية موسومة بوضوح (ضوضاء بيضاء ببذرة حتمية عبر مرشّحي Kanai–Tajimi وClough–Penzien وغلاف Jennings مبسّط، تُقيَّس إلى PGA مستهدف — ليست تسجيل زلزال حقيقي) أو CSV صارم `time,accel` (10–20000 صف، زمن متزايد تماماً، بلا اقتباس/أعمدة زائدة/NaN) فيزول وسم العيّنة، مع زر مسح. سرعة/إزاحة بتكامل شبه منحرف وتصحيح خط أساس موسوم (متوسط + تمرير عالٍ 0.05Hz + اتجاه خطي)، وPGA/PGV/PGD وشدة أرياس وCAV وD5–95 وتردد مهيمن DFT حتى Nyquist.
2. **استجابة SDOF**: تكامل Newmark بمتوسط التسارع (β=1/4, γ=1/2) على الحركة الحالية — إزاحة/سرعة قصوى، تسارع مطلق، قص قاعدة `V=k·umax`.
3. **طيف الاستجابة**: مسح لوغاريتمي 0.02–5s وحساب Sd/Sv/Sa الزائفة الحقيقية من الحركة عند تخميد مختار، فترة الذروة، مقارنة بطيف تصميم مبسّط موسوم تعليمياً (شكل ASCE-like — ليس كوداً)، وقص قاعدة `V=Sa·m` لفترة المبنى.
4. **المطيلية والهيستيريسيس**: نموذج ثنائي الخطية مبسّط موسوم (تصلّب حركي، α) بـNewmark+نيوتن — μ=umax/uy، طاقة هيستيريسيس من الحلقة الفعلية المحسوبة، R–μ–T تقريب Newmark–Hall موسوم.
5. **عزل القاعدة والتخميد الإضافي**: Sa/Sd من طيف الحركة الفعلي عند فترتين (لا نسب جاهزة)، خفض Sa المحسوب، إزاحة عازل مطلوبة.
6. **فحص تمييع مبسّط موسوم (Seed–Idriss)**: `CSR=0.65(amax/g)(σv/σ′v)rd` بـrd تقريبي موسوم (z≤23m)، `CRR` من (N1)60cs بصيغة Youd وآخرين (2001)، MSF، و`FS=CRR·MSF/CSR` — فحص أولي تعليمي فقط.

تصدير CSV/JSON موسوم بالنماذج ومنظّف من حقن الصيغ، رسم canvas لكل قسم، سجل أحداث، أنيميشن بطل متحرك فوراً على الهاتف، صابونة AI بإجابات محلية من البيانات الحية وأسئلة عامة عبر خادم صابونة (بلا حقل مفتاح API). النماذج المبسطة موسومة وحدودها موثقة داخل الصفحة وفي `docs/MODEL_LIMITS.md`.

⚠️ **تنبيه تعليمي**: هذا المختبر للتعليم فقط — ليس تصميماً إنشائياً ولا تقييم سلامة مبانٍ ولا مطابقة كود ولا دراسة موقع.

### طريقة الاستخدام
1. افتح رابط المعاينة.
2. غيّر أي مدخل في الأقسام الستة — تتحدث النتائج ولوحة التحكم والرسوم فوراً؛ المدخل الخاطئ يمسح النتائج القديمة ويعرض رسالة.
3. في القسم الأول ولّد عيّنة اصطناعية موسومة أو الصق/استورد CSV حركة `time,accel` (اختر الوحدة m/s² أو g) فتتغذى كل الأقسام منها؛ زر المسح يرجع للعيّنة.
4. صدّر JSON/CSV من اللوحة، واسأل صابونة AI (الكرة الحمراء) عن أي قسم أو عن أرقامك الحالية.
5. بدّل اللغة من الأعلى (العربية / English).

### قيم مرجعية للتحقق (الافتراضيات، عيّنة اصطناعية موسومة بذرة 33)
PGA ≈ 0.350g، PGV ≈ 0.329 m/s، PGD ≈ 9.5 cm، Ia ≈ 2.63 m/s، CAV ≈ 12.22 m/s، D5–95 ≈ 11.1 s، تردد مهيمن ≈ 2.15 Hz؛ SDOF عند T=0.8s: |u|max ≈ 52.5 mm وV ≈ 1618 kN؛ ذروة Sa ≈ 1.45g عند T≈0.47s وSa(0.8s)≈0.330g؛ μ≈3.44 وEh≈80.8 kJ وFy≈771 kN؛ عزل: خفض Sa≈77.6% وإزاحة عازل≈114.7 mm؛ تمييع: CSR≈0.286 وCRR≈0.131 وFS≈0.46.

## English
A bilingual (Arabic RTL / English) interactive university lab with real calculations, a live 14-indicator dashboard and Sabouna AI assistant:
1. **Ground motion**: a clearly labelled synthetic sample (seeded white noise through Kanai–Tajimi and Clough–Penzien filters with a simplified Jennings envelope, scaled to a target PGA — not a real earthquake record) or strict `time,accel` CSV (10–20000 rows, strictly increasing time, no quotes/extra columns/NaN) which removes the sample label, with a clear button. Trapezoidal velocity/displacement with labelled baseline correction (mean + 0.05Hz high-pass + linear detrend), PGA/PGV/PGD, Arias intensity, CAV, D5–95 and DFT dominant frequency up to Nyquist.
2. **SDOF response**: Newmark average-acceleration integration (β=1/4, γ=1/2) on the current motion — peak displacement/velocity, absolute acceleration, base shear `V=k·umax`.
3. **Response spectrum**: logarithmic 0.02–5s sweep computing true Sd/Sv/pseudo-Sa from the motion at chosen damping, peak period, comparison with a labelled simplified educational design spectrum (ASCE-like shape — not a code), and base shear `V=Sa·m` at the building period.
4. **Ductility & hysteresis**: labelled simplified bilinear model (kinematic hardening, α) by Newmark+Newton — μ=umax/uy, hysteretic energy from the actual computed loop, labelled Newmark–Hall R–μ–T approximation.
5. **Base isolation & supplemental damping**: Sa/Sd from the actual motion spectrum at two periods (no canned ratios), computed Sa reduction, required isolator displacement.
6. **Labelled simplified liquefaction screening (Seed–Idriss)**: `CSR=0.65(amax/g)(σv/σ′v)rd` with labelled approximate rd (z≤23m), `CRR` from (N1)60cs by Youd et al. (2001), MSF, and `FS=CRR·MSF/CSR` — educational preliminary screening only.

Model-labelled CSV/JSON export sanitised against formula injection, a canvas chart per section, event log, hero animation that moves immediately on phones, and Sabouna AI with local live-data answers plus general questions via the Sabouna server (no API-key field). Simplified models are labelled with documented limits in the page and `docs/MODEL_LIMITS.md`.

⚠️ **Educational warning**: this lab is for learning only — not structural design, building safety assessment, code compliance or a site study.

### How to use
1. Open the live preview link.
2. Change any input in the six sections — results, dashboard and charts update instantly; invalid input clears stale results and shows a message.
3. In section 1 generate a labelled synthetic sample or paste/import motion CSV `time,accel` (choose unit m/s² or g) and every section feeds from it; the clear button returns to the sample.
4. Export JSON/CSV from the dashboard, and ask Sabouna AI (the red ball) about any section or your current numbers.
5. Switch language at the top (العربية / English).

### Reference check values (defaults, labelled synthetic sample seed 33)
PGA ≈ 0.350g, PGV ≈ 0.329 m/s, PGD ≈ 9.5 cm, Ia ≈ 2.63 m/s, CAV ≈ 12.22 m/s, D5–95 ≈ 11.1 s, dominant frequency ≈ 2.15 Hz; SDOF at T=0.8s: |u|max ≈ 52.5 mm, V ≈ 1618 kN; peak Sa ≈ 1.45g at T≈0.47s, Sa(0.8s)≈0.330g; μ≈3.44, Eh≈80.8 kJ, Fy≈771 kN; isolation: Sa reduction ≈77.6%, isolator displacement ≈114.7 mm; liquefaction: CSR≈0.286, CRR≈0.131, FS≈0.46.

## Contact / للتواصل
Instagram: https://instagram.com/hd34 (@hd34) · Phone / WhatsApp: [+17633422732](tel:+17633422732) | [+447576061496](tel:+447576061496)

Developer Mortada / المطور مرتضى — MIT License (see `LICENSE`).
