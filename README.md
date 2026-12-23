# LAB 02 — GNSS Precision Research Lab | مختبر أبحاث دقة GNSS

**MURTAZA ENGINEERING & TECHNOLOGY LABS**
**المطور مرتضى / Developer Mortada**

- Preview / المعاينة: https://murtaza-omr.github.io/lab-gnss-precision/
- Repository / المستودع: https://github.com/Murtaza-omr/lab-gnss-precision
- Unified Labs Platform / المنصة الموحدة: https://murtaza-omr.github.io/murtaza-engineering-labs/
- Mortada Platform / منصة المطور مرتضى: https://murtaza-omr.github.io/

## English

An interactive university GNSS lab in a single HTML file. Every number is really
computed in the browser from your inputs; starting data is a clearly labeled
**synthetic sample** (14 satellites across GPS, GLONASS, Galileo, BeiDou), not
receiver measurements.

### Features
1. **Satellite manager** — edit/add/remove satellites (constellation, PRN, az/el,
   SNR), elevation-mask slider, per-constellation counts, strict CSV import
   (quoted fields, 500-row/2MB limits, per-row errors with total count,
   duplicate PRN rejection, `used` column honoured; import replaces the table)
   and provenance-tagged CSV/JSON export. Editing/importing switches the tags
   from "synthetic sample" to "user data"; restoring the sample switches back.
2. **Skyplot** — polar canvas (N/E/S/W, elevation rings, constellation colours,
   SNR-sized markers), click to identify a satellite.
3. **DOP & uncertainty** — real `(HᵀH)⁻¹` geometry-matrix inverse giving
   HDOP/VDOP/PDOP/TDOP/GDOP, σ = DOP×UERE (σH is DRMS-like 1σ), 95% estimates
   (1.73·σH equal-axis, 1.96·σV). UERE is read-only, fed by the error budget,
   and the displayed value is exactly the value used. With no DOP solution
   (<4 used satellites) estimated accuracy shows "— / No fix" everywhere —
   no fallback accuracy is invented, and multipath risk is N/A with 0 used.
4. **Positioning modes** — SPP / DGPS / RTK Float / RTK Fixed / PPK educational
   accuracy model (typical spec in mm + ppm of baseline, combined in quadrature
   with DOP×mode-noise and correction-age terms) plus an accuracy-vs-baseline
   chart (logarithmic vertical axis, current-baseline marker). Accuracy is a
   1σ estimate; vertical = horizontal × per-mode factor (1.6–1.8); the age
   term is capped at 1.5 m; RTK Fixed beyond ~30 km baseline or 60 s age is
   flagged unrealistic (educational).
5. **SPP least-squares solver** — seeded synthetic pseudoranges from a true
   position you set; Gauss–Newton solves (x, y, z, clock) with iterations,
   per-satellite residuals and error vs truth.
6. **NMEA 0183 parser** — GGA/GSA/GSV/RMC/VTG with real XOR checksum verification,
   1000-sentence cap, coordinate validation, untrusted-field flagging on bad
   checksums, and truncated-GSV reporting.
7. **Coordinate conversions** — WGS84 LLH ↔ ECEF (iterative inverse, polar-axis
   safe), strict DMS, ECEF→ENU, UTM (transverse-Mercator series; longitude
   normalized to [-180,180), +180° in zone 60; officially -80..84° latitude;
   Norway/Svalbard zone exceptions not applied), haversine + initial bearing.
8. **Error budget** — ionosphere from TEC with mapping function, Saastamoinen
   troposphere, elevation multipath, receiver noise, satellite clock/orbit;
   RSS residual total feeds the dashboard UERE.
9. **Multipath lab** — excess path `2h·sin(el)`, carrier cycles at real
   L1/L2/L5 frequencies, qualitative risk gauge and chart.
10. **Session/report** — real event log, full-session JSON, satellites CSV,
    summary report download/copy.
11. **Equations, references & model limits** — documented inside the lab.

Plus a live dashboard, full Arabic RTL / English LTR toggle, and the Sabouna AI
assistant (red ball, eyes follow your pointer) answering from live lab data.

### How to use
1. Open the preview link. The dashboard already shows computed DOP, accuracy and
   quality from the synthetic sample.
2. Edit the satellite table or move the elevation mask — dashboard, skyplot and
   charts update instantly.
3. Pick a positioning mode, baseline and correction age to compare accuracy.
4. Run the SPP solver (try noise σ = 0, then 1.5 m) and inspect residuals.
5. Paste NMEA sentences (or load the labeled synthetic sample) and parse.
6. Convert coordinates, tune the error budget, explore multipath, then export
   your session/report.

### Equations & limits (summary)
- `Q = (HᵀH)⁻¹`, HDOP = √(Qxx+Qyy), VDOP = √Qzz, GDOP = √tr(Q)
- WGS84: a = 6378137.0 m, f = 1/298.257223563
- Ionosphere: `I = 40.3·TEC / f²`; Saastamoinen:
  `T = 0.002277·sec(z)·[P + (1255/Tk + 0.05)·e − tan²z]`
- Multipath excess: `Δ = 2h·sin(el)`; λL1 ≈ 19.03 cm, λL2 ≈ 24.42 cm, λL5 ≈ 25.48 cm
- RTK Fixed typical spec: 8 mm + 1 ppm × baseline (horizontal)
- Limits: synthetic starting data; mode accuracy is an educational 1σ estimate,
  not a receiver measurement (vertical factor 1.6–1.8 by mode, age term capped
  at 1.5 m); the SPP solver uses a fixed ~20,200 km satellite range and ignores
  Earth rotation and real orbits (convergence is flagged; exactly 4 satellites
  means zero redundancy); multipath is a single-reflector simplification
  (h = antenna height above the reflecting plane; Δ grows with elevation while
  reflection risk falls); post-model iono/tropo residual fractions (50% / 10%)
  are educational; UTM omits Norway/Svalbard zone exceptions and is officially
  valid -80..84° latitude.

References: Kaplan & Hegarty, *Understanding GPS/GNSS*; Misra & Enge, *Global
Positioning System*; NMEA 0183; Saastamoinen (1972); WGS 84 (NGA.STND.0036);
Snyder, *Map Projections: A Working Manual*.

## العربية

مختبر جامعي تفاعلي لدقة GNSS في ملف HTML واحد. كل رقم محسوب فعلياً في المتصفح من
مدخلاتك؛ بيانات البداية **عيّنة اصطناعية** موسومة بوضوح (14 قمراً من GPS وGLONASS
وGalileo وBeiDou)، وليست قياسات مستقبِل.

### الميزات
1. **مدير الأقمار** — تعديل/إضافة/حذف (كوكبة، PRN، سمت/ارتفاع، SNR)، منزلق زاوية
   حجب، عدّادات لكل كوكبة، استيراد CSV صارم (حقول مقتبسة، حدا 500 صف و2MB،
   أخطاء لكل صف مع العدد الإجمالي، رفض PRN المكرر، احترام عمود `used`؛
   الاستيراد يستبدل الجدول) وتصدير CSV/JSON موسوم بالمصدر. التعديل/الاستيراد
   يحوّل الوسوم من «عيّنة اصطناعية» إلى «بيانات المستخدم» واستعادة العيّنة تعيدها.
2. **مخطط السماء Skyplot** — قطبي (شمال/شرق/جنوب/غرب، حلقات ارتفاع، ألوان
   كوكبات، حجم حسب SNR)، انقر قمراً لتعريفه.
3. **DOP وعدم اليقين** — معكوس مصفوفة هندسة حقيقي `(HᵀH)⁻¹` يعطي
   HDOP/VDOP/PDOP/TDOP/GDOP وσ = DOP×UERE ‏(σH شبيه بـDRMS ‏1σ) وتقديرات 95%
   ‏(1.73·σH بمحاور متساوية، 1.96·σV). UERE للقراءة فقط يُغذّى من ميزانية
   الأخطاء والقيمة المعروضة هي المستخدمة تماماً. بلا حل DOP (<4 أقمار مستخدمة)
   تظهر الدقة «— / لا حل» في كل مكان بلا دقة مخترعة، ومخاطر المسار المتعدد
   غير متاحة عند صفر أقمار مستخدمة.
4. **أوضاع التموضع** — نموذج دقة تعليمي SPP / DGPS / RTK عائم / RTK ثابت / PPK
   (مواصفة مم + ppm من خط الأساس، مركّبة تربيعياً مع DOP×ضجيج وتدهور عمر
   التصحيح) ورسم الدقة مقابل خط الأساس (محور عمودي لوغاريتمي وعلامة لخط
   الأساس الحالي). الدقة تقدير 1σ؛ العمودية = الأفقية × عامل حسب الوضع
   ‏(1.6–1.8)؛ حد العمر مقصوص عند 1.5 م؛ RTK الثابت فوق ~30 كم أو عمر فوق
   60 ثانية يُنبَّه أنه غير واقعي (تعليمي).
5. **حلّال SPP بالمربعات الصغرى** — أشباه مسافات اصطناعية ببذرة من موقع حقيقي
   تحدده؛ Gauss-Newton يحل (x,y,z,الساعة) مع التكرارات والبواقي والخطأ.
6. **محلّل NMEA 0183** — GGA/GSA/GSV/RMC/VTG مع تحقق XOR حقيقي، حد 1000 جملة،
   تحقق من الإحداثيات، وسم حقول المجموع الخاطئ بغير الموثوقة، والإبلاغ عن
   أقمار GSV المبتورة.
7. **تحويلات إحداثيات** — WGS84 LLH ↔ ECEF (عكس تكراري آمن عند القطب)، DMS
   صارم، ENU، UTM (تطبيع خط الطول إلى ‎[-180,180) و180° في المنطقة 60؛ صالح
   رسمياً بين ‎-80 و84° عرضاً؛ بلا استثناءات مناطق النرويج/سفالبارد)،
   Haversine واتجاه ابتدائي.
8. **ميزانية أخطاء** — أيونوسفير من TEC، تروبوسفير Saastamoinen، مسار متعدد،
   ضجيج مستقبِل، ساعة/مدار قمر؛ مجموع RSS يغذّي UERE.
9. **مختبر مسار متعدد** — `2h·sin(el)` ودورات طور L1/L2/L5 الحقيقية ومؤشر مخاطر.
10. **جلسة وتقارير** — سجل أحداث حقيقي، JSON كامل، CSV، تقرير ملخص.
11. **معادلات ومراجع وحدود نموذج** موثقة داخل المختبر.

إضافة إلى لوحة حية، وتبديل عربي RTL / إنجليزي LTR كامل، ومساعدة صابونة AI
(الكرة الحمراء، عيونها تتبع مؤشرك) تجيب من بيانات المختبر الحية.

### طريقة الاستخدام
1. افتح رابط المعاينة؛ اللوحة تعرض DOP والدقة والجودة محسوبة من العيّنة الاصطناعية.
2. عدّل جدول الأقمار أو حرّك زاوية الحجب — تتحدث اللوحة والمخطط والرسوم فوراً.
3. اختر وضع التموضع وخط الأساس وعمر التصحيح لمقارنة الدقة.
4. شغّل حلّال SPP (جرّب ضجيج 0 ثم 1.5 م) وافحص البواقي.
5. الصق جمل NMEA (أو حمّل العيّنة الاصطناعية الموسومة) وحلّلها.
6. حوّل الإحداثيات، اضبط ميزانية الأخطاء، استكشف المسار المتعدد، ثم صدّر جلستك.

### المعادلات والحدود (ملخص)
- `Q = (HᵀH)⁻¹`، وWGS84: a = 6378137.0 م، f = 1/298.257223563
- أيونوسفير: `I = 40.3·TEC / f²`؛ Saastamoinen:
  `T = 0.002277·sec(z)·[P + (1255/Tk + 0.05)·e − tan²z]`
- مسار متعدد: `Δ = 2h·sin(el)`؛ RTK ثابت نموذجياً 8مم + 1ppm × خط الأساس
- الحدود: بيانات بداية اصطناعية؛ دقة الأوضاع تقدير تعليمي 1σ لا قياس مستقبِل
  (عامل عمودي 1.6–1.8 حسب الوضع، حد عمر مقصوص 1.5 م)؛ حلّال SPP بمدى ثابت
  ~20,200 كم بلا دوران أرض أو مدارات حقيقية (يُعلَّم التقارب؛ 4 أقمار بالضبط
  تعني صفر فائض)؛ المسار المتعدد انعكاس واحد مبسّط (h ارتفاع الهوائي فوق سطح
  الانعكاس؛ Δ يكبر مع الارتفاع وخطر الانعكاس يقلّ)؛ بواقي الأيونو/التروبو
  ‏(50% / 10%) تعليمية؛ UTM بلا استثناءات النرويج/سفالبارد وصالح رسمياً
  بين ‎-80 و84° عرضاً.

المراجع: Kaplan & Hegarty, *Understanding GPS/GNSS*؛ Misra & Enge, *Global
Positioning System*؛ NMEA 0183؛ Saastamoinen (1972)؛ WGS 84 (NGA.STND.0036)؛
Snyder, *Map Projections: A Working Manual*.

## Contact / التواصل

- Instagram / إنستغرام: [@hd34](https://instagram.com/hd34)
- Phone / الهاتف: [+17633422732](tel:+17633422732)
- Phone / الهاتف: [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** — MURTAZA ENGINEERING & TECHNOLOGY LABS
