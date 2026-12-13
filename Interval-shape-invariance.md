# Interval-Shape Invariance

One-line scope: why each interval has one shape wherever it starts on the button-field.

An **interval** in MeloPresto is, technically, a **vector** between two positions on the button-lattice. For example, the vector from Re₀ to Re₁ — one ascending octave — is (1, 0). Each such vector has a name in tonal music:
* (1, 0) is the ascending perfect octave (P8);
* (-1, 0) is the descending perfect octave (-P8);
* (0, 1) is the ascending major fifth (M5); and
* (0, -1) is the descending major fifth (-M5). Likewise,
* (-2, 4) is the ascending major third (M3), while
* (2, −4) is the descending major third (-M3).

In 12-edo, many interval-pairs are enharmonic, meaning that they are equally-wide in cents (¢) when P8=1200 and M5=700:
* A3 (−6, +11) & m4 (+1, −1) are both 500¢ wide, and 
* M4 (−3, +6) & m5 (+4, −6) are both 600¢ wide.

In MeloPresto, every musical interval is uniquely defined by its vector, and given a tonal note-name, whether it is enharmonic or not in this tuning or that tuning.

An apprentice learns interval names, **not interval vectors** _per se_. However, the apprentice is shown and rapidly learns the invariant shape of each diatonic (and later chromatic) interval on the MeloPresto button-field.

> **Interval-shape invariance:** Each unique interval has a unique shape between note-controlling buttons, independent of its starting note, within and across every octave, key, and tuning of the syntonic temperament — and therefore so does every unique sequence and combination of such intervals.

Watch: [One interval, one shape](https://melopresto.com/animatics/player/index.html?animation=2)

![Three intervals keep their button-field directions from two starting notes; A3 and m4 travel in different directions despite both spanning 500 cents in 12-edo](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/interval-shape-invariance.svg?v=20261213)

*Figure 1 (above): At the top, the arrows repeat from two different notes. At the bottom, the augmented third (A3) and minor fourth (m4) have different shapes even though both span 500 cents in 12-edo.*

Source: MeloPresto's canonical definition of interval-shape invariance, 9 Dec 2026. 
Related: https://melopresto.com/nomenclature/#the-three-invariances-and-what-dynamic-tonality-adds

Checked against: the published Nomenclature page, 9 Dec 2026

See also: [[Fingering-invariance]], [[Tuning-invariance]], [[The-lattice]], [[The-button-field]]
