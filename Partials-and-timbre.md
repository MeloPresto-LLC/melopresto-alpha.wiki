# Partials and Timbre

One-line scope: how a temperament maps harmonic-series partials to lattice positions.

A **partial** is one frequency component of a note's sound; together with the other partials, their amplitudes, and how both change over time, partials make up a note's **timbre**. A **temperament** (MeloPresto's syntonic temperament among them; see The-syntonic-temperament) is, structurally, a mapping from the harmonic series' partials to positions on MeloPresto's lattice. MeloPresto Theory states this directly:

> "A temperament is therefore not a tuning. It is characterised by its mapping, so any one temperament admits a range of tunings — which is what makes a tuning slider possible at all."

That is quoted exactly from *MeloPresto Theory* §3.1. The syntonic temperament maps the harmonic series' 2nd partial to the octave (P8) and its 3rd partial to the major fifth (M5); further partials map to further lattice positions, which is what lets MeloPresto state ordinary just-intonation ratios, such as 5/4 or 7/4, as specific points on the same (P8, M5) lattice every other interval already lives on. A synthesizer that keeps a timbre's own partials aligned with whichever tuning is currently active, rather than fixed to one tuning's harmonic series, is what gives Dynamic Tonality its sound; see What-is-Dynamic-Tonality. For the idea's place within a broader literature on tuning-dependent timbre, see Wikipedia's [Dynamic tonality](https://en.wikipedia.org/wiki/Dynamic_tonality#The_dynamic_tonality_paradigm) article, written independently of this wiki.

![Syntonic temperament maps partials 2, 3 and 5 to the octave, fifth and major third](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/syntonic-partial-mapping.svg)

*Figure 1 (above): The third and fifth partials are reduced to within one octave before their ratios are shown. See [MeloPresto Theory §3.1](https://www.melopresto.com/papers/theory/#31-a-temperament-is-a-mapping-from-the-harmonic-series-to-the-lattice).*

Source: https://melopresto.com/papers/theory/#31-a-temperament-is-a-mapping-from-the-harmonic-series-to-the-lattice

Checked against: 65c7710b1b6099e00de51692d12145dafc03b59c4f55fa55577b49803dafc338, 9 Dec 2026

See also: [[The-syntonic-temperament]], [[What-is-Dynamic-Tonality]], [[The-lattice]], [[Valid-tuning-range]]
