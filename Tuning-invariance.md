# Tuning Invariance

On the MeloPresto button-field, a given interval — such as the ascending M3 — has the same shape across all octaves, keys, and tunings of the syntonic temperament. The *cents-width* of the M3 will change as the jammist changes the jammer's tuning along the syntonic temperament's valid tuning range, but the ascending M3's interval-defining vector (-2, 4) — from its starting note-button to its ending note-button — never changes.

Just Intonation is a rank-♾️ (infinite-dimension) tuning system. The piano has a rank-1 (linear) keyboard; MeloPresto's jammer has a rank-2 (planar) button-field. Each is a lower-rank (lower-dimension) "shadow" of the infinite-dimension Just Intonation tuning. Just as the 2D Mercator map keeps some of the 3D globe's relationships constant while distorting others, a "temperament" is a mapping of high-dimension JI to a lower-dimension geometry. Any temperament intentionally distorts some intervals to make others sound better.

A **temperament** is defined by its period, generator (together, "generators") and comma sequence. A comma is defined by a ratio. The commas in the temperament's comma sequence are identified with unison, thereby defining (a) which lattice vectors represent some intervals, and (b) which of a timbre's partials are mapped to which intervals (in Dynamic Tonality). A **tuning** is one specific setting of that temperament's generator (for MeloPresto's syntonic temperament, a tuning is defined by the width in cents of its major fifth, M5). 

> "Tuning invariance: any given sequence or combination of intervals has the same shape in every octave, key, and tuning of a given temperament."

MeloPresto Version 1 supports one temperament, the **syntonic temperament**. Its generators are its period P8 and its generator M5; its comma sequence is 81/80 (syntonic comma), 126/125 (starling comma), and 385/384 (keenanisma). Within that one temperament, its generator — the width of the M5 — can be set anywhere across its valid tuning range, including settings called N-edo (N-edo: a tuning that divides the octave into N equal steps). Some notable syntonic n-edo tunings include 12-edo (an ordinary piano's tuning), 19-edo, quarter-comma meantone, Pythagorean, 7-edo, 5-edo, and others.

The diatonic scale's stack of intervals remains the same from one end of the syntonic temperament's tuning continuum to the other: from Do: M2, M2, m2, M2, M2, M2, m2. The fingering-pattern stays the same, too. The **width** of these intervals changes as the tuning changes; at one end of the tuning continuum, the m2 shrinks to zero, giving 5-edo; at the other end, the m2 widens to equal the M2, giving 7-edo. Tuning invariance holds only inside a given temperament; switching from the syntonic temperament to a different one, planned for a later MeloPresto version, breaks it. Tuning invariance is the structural fact that Dynamic Tonality (an optional feature enabled by MeloPresto) builds on: only when the fingering of each interval stays constant as the tuning changes, can the performer play a smooth polyphonic tuning bend, thereby enabling tuning modulations, tuning progressions, and other novel tonal effects.

Watch: [Dynamic tuning and timbre](https://melopresto.com/animatics/player/index.html?animation=5)

Source: https://melopresto.com/nomenclature/#the-three-invariances-and-what-dynamic-tonality-adds ; https://melopresto.com/nomenclature/#6-the-syntonic-temperament

See also: [[Interval-shape-invariance]], [[Fingering-invariance]], [[What-is-Dynamic-Tonality]], [[Dynamic-Tonality-is-optional]]
