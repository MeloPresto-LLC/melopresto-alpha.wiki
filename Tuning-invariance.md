# Tuning Invariance

One-line scope: why a passage keeps the same shape and fingering in every tuning of a temperament.

A **temperament** is a mapping that identifies certain small frequency-ratio differences (commas) with a unison, fixing which lattice vectors represent which intervals; a **tuning** is one specific setting of that temperament's generator (for MeloPresto's syntonic temperament, the width in cents of its major fifth, M5). MeloPresto's third invariance:

> "Tuning invariance: any given sequence or combination of intervals has the same shape and fingering in every tuning of a given temperament."

That is MeloPresto™ Research Program's wording, quoted exactly. MeloPresto Version 1 supports one temperament, the **syntonic temperament** (the rank-2 — two independent generating intervals — temperament defined by the comma sequence 81/80, 126/125 and 385/384). Within that one temperament, its generator can be set anywhere across its valid tuning range, including settings called N-edo (N-edo: a tuning that divides the octave into N equal steps) — 12-edo (an ordinary piano's tuning), 19-edo, quarter-comma meantone, Pythagorean, and others. A passage's button-field shape and a jammist's fingering do not change across any of these settings: only the sounding pitches do. Tuning invariance holds only inside one temperament; switching from the syntonic temperament to a different one, planned for a later MeloPresto version, breaks it. Tuning invariance is the structural fact that Dynamic Tonality (an optional capability, not required by MeloPresto) builds on: a synthesizer can change tuning while notes are sounding because the fingering and shapes underneath stay the same.

Watch: [Dynamic tuning and timbre](https://melopresto.com/animatics/player/index.html?animation=5)

Source: https://melopresto.com/papers/melopresto-research-program/#the-melopresto-setting ; https://melopresto.com/nomenclature/#6-the-syntonic-temperament

Checked against: e62f5adc74ca9d2e5acfd8dc6da68d35d6c17dc92a7502135b3fe6107ec6dfd0, 9 Dec 2026; the published Nomenclature page, 9 Dec 2026

See also: [[Interval-shape-invariance]], [[Fingering-invariance]], [[What-is-Dynamic-Tonality]], [[Dynamic-Tonality-is-optional]]
