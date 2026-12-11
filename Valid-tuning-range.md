# Valid Tuning Range

One-line scope: the range of a temperament's tuning slider.

A **valid tuning range (VTR)** is the range of generator settings over which a temperament keeps a specified set of intervals in the same order of size, with ties allowed only at the range's endpoints. MeloPresto Theory explains why a VTR needs a stated set of intervals to be meaningful, not just a temperament on its own:

> "With harmonic timbres, consonance with just ratios and interval ordering are separate requirements. Dynamic Tonality can instead align a modal synthesizer's partial frequencies with the same tempered mapping as its notes."

That is quoted exactly from *MeloPresto Theory* §3.4. MeloPresto's syntonic temperament carries its full comma sequence (81/80, 126/125, 385/384; see The-syntonic-temperament) through the 11-limit (the largest prime factor among the ratios it maps), while its implemented generator control spans roughly 686¢ to 720¢ at a 1200¢ period — reaching 7-edo and 5-edo at its two ends. A wider or narrower set of ordering requirements than the comma sequence alone can narrow a particular range further; the comma sequence by itself does not fix one single range. This is also why MeloPresto distinguishes a temperament's comma sequence, which is constant for that temperament, from its VTR, which depends on which intervals' ordering a particular use case needs to preserve.

![Syntonic tuning continuum showing equal divisions and fifth widths](https://www.melopresto.com/papers/theory/figures/syntonic-tuning-continuum-edo.svg)

*Figure 1 (above): The syntonic tuning continuum. The markers show where highlighted equal divisions fall along the range.*

Source: https://melopresto.com/papers/theory/#34-the-complete-syntonic-mapping-and-valid-tuning-ranges ; https://melopresto.com/nomenclature/

Checked against: 65c7710b1b6099e00de51692d12145dafc03b59c4f55fa55577b49803dafc338, 9 Dec 2026; the published Nomenclature page, 9 Dec 2026

See also: [[The-syntonic-temperament]], [[Tuning-invariance]], [[Partials-and-timbre]], [[What-is-Dynamic-Tonality]]
