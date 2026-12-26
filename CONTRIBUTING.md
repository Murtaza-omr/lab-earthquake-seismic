# Contributing — LAB 33 Earthquake & Seismic Engineering Lab

Developer: MURTAZA — المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Keep every simplified model and approximation explicitly labelled with documented limits, in both Arabic and English (synthetic Kanai–Tajimi/Clough–Penzien sample, baseline correction, simplified educational design spectrum, bilinear hysteresis, Newmark–Hall R–μ–T, equivalent-linear isolation, rd/CRR screening).
- No fake data presented as real; the synthetic sample must stay labelled and its label must disappear only for user-imported CSV; defaults are educational examples, not a real record or site.
- Educational only: never present results as structural design, building safety assessment, code compliance or a site study.
- Test numeric changes against known values (defaults, seed 33: PGA≈0.350g, PGV≈0.329 m/s, Ia≈2.63 m/s, D5–95≈11.1 s; SDOF T=0.8s |u|max≈52.5 mm, V≈1618 kN; peak Sa≈1.45g at T≈0.47s; μ≈3.44, Eh≈80.8 kJ; isolation Sa reduction≈77.6%; liquefaction CSR≈0.286, CRR≈0.131, FS≈0.46) before submitting.
- Sabouna AI local answers must keep whole-word/phrase routing: general questions must reach the general Sabouna endpoint, never be hijacked locally. No API-key field ever.
