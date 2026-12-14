# Synchronous Up/Down Irregular Sequence Counter (0-2-4-5-6)
# عدّاد رقمي متزامن تصاعدي/تنازلي بتسلسل مخصص (0-2-4-5-6)

A complete **Digital Logic Design** project implementing a 3-bit synchronous Up/Down counter following the custom sequence **$0 \rightarrow 2 \rightarrow 4 \rightarrow 5 \rightarrow 6$** using **JK Flip-Flops** and a custom **7-Segment Display Decoder**. All Boolean excitation and decoder equations were derived from State Diagrams and Karnaugh Maps (K-Maps) and verified via real-time simulation in **Logisim**.

مشروع **تصميم منطق رقمي** متكامل لبناء عدّاد متزامن تصاعدي وتنازلي (3-bit) يتبع التسلسل المخصص **$0 \rightarrow 2 \rightarrow 4 \rightarrow 5 \rightarrow 6$** باستخدام قلابات **JK Flip-Flops** ومفكك شاشة سباعية (**7-Segment Decoder**). تم اشتقاق جميع المعادلات المنطقية عبر مخططات الحالة وخرائط كارنوف ومحاكاة الدائرة بالكامل على برنامج **Logisim**.

---

## Logic Design Specifications | المواصفات المنطقية للتصميم

- **Counting Sequence | تسلسل العدّ ($Q_2 Q_1 Q_0$):**
  - **Up Mode ($Y = 1$):** $000 \rightarrow 010 \rightarrow 100 \rightarrow 101 \rightarrow 110 \rightarrow 000$ (`0 → 2 → 4 → 5 → 6 → 0`)
  - **Down Mode ($Y = 0$):** $110 \rightarrow 101 \rightarrow 100 \rightarrow 010 \rightarrow 000 \rightarrow 110$ (`6 → 5 → 4 → 2 → 0 → 6`)
  - **Unused States ($001, 011, 111$):** Treated as Don't-Care (`X`) conditions for optimal gate minimization.  
    **الحالات غير المستخدمة (`1, 3, 7`):** عولجت كحالات لا تهم (`Don't-Care`) لتبسيط البوابات المنطقية لأقصى درجة.

- **JK Flip-Flop Excitation Equations | معادلات تحفيز القلابات:**
  - $J_2 = Q_1 Y$, $\quad K_2 = Q_1 Y + \overline{Q_1}\,\overline{Q_0}\,\overline{Y}$
  - $J_1 = Q_2 \overline{Q_0} \overline{Y} + \overline{Q_2} Y + Q_0 Y$, $\quad K_1 = 1$
  - $J_0 = Q_2 Q_1 \overline{Y} + Q_2 \overline{Q_1} Y$, $\quad K_0 = 1$

- **7-Segment Display Decoder Equations | معادلات مفكك الشاشة السباعية ($a$–$g$):**
  - $a = \overline{Q_2} + Q_1 + Q_0$
  - $b = \overline{Q_2} + \overline{Q_1}\,\overline{Q_0}$
  - $c = Q_2 + \overline{Q_1}$
  - $d = \overline{Q_2} + Q_1 + Q_0$
  - $e = \overline{Q_2} + Q_1$
  - $f = Q_2 + \overline{Q_1}$
  - $g = Q_2 + Q_1$

---

## Repository Contents | محتويات المستودع

```text
synchronous-updown-counter-logisim/
├── updown_counter_7seg.circ        # Logisim digital circuit file | ملف محاكاة الدائرة على Logisim
├── Design_Calculations_KMaps.pdf   # State diagrams, excitation tables & K-Maps | ملف الاشتقاقات وخرائط كارنوف
├── simulation_demo.mkv             # Live simulation walkthrough video | فيديو توضيحي لتشغيل الدائرة
└── README.md                       # Bilingual documentation | ملف التوثيق باللغتين
