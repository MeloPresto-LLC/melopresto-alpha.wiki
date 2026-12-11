# Just Intonation Control States

One-line scope: eight thumb-stick control-states for just ratios.

MeloPresto's **just-intonation control-states** let a jammist move a thumb-stick to shift the tuning of the notes in a chord to specific just-intonation ratios (whole-number frequency ratios, such as 5/4 or 7/4), then release it to return to the previous tuning. MeloPresto's paper on Just Intonation describes the idea in practice:

> "Just follow the arrows in MeloPresto's chord notation (via MeloPresto Score). Just move the left-hand thumb-stick in the direction of the notated chord's arrow. MeloJISynth will smoothly shift the tuning of all affected notes to the pitches needed to play that chord in just intonation. Release the thumb-stick. It returns to the centre, and the tuning stays in effect until the next arrow."

That is quoted exactly from *Just Intonation in MeloPresto*. Because every interval keeps the same shape wherever it is played (see Interval-shape-invariance), the same thumb-stick direction works for a given chord shape anywhere on the button-field, so a jammist does not need a different gesture in a different key. MeloJISynth, the synthesizer this feature targets, uses harmonic timbres: partials that sound at whole-number multiples of the fundamental frequency, so a pure chord's partials can coincide exactly. Eight such control-states, each a specific just-intonation target, cover the chords the paper examines; see Melopreset-files for how a jammer's settings, including tuning, are saved.

![Eight thumb-stick directions for choosing a just-intonation control state](https://www.melopresto.com/papers/just-intonation-in-melopresto/figures/fig04_thumb_stick.png)

*Figure 1 (above): Thumb-stick directions correspond to the eight control states.*

Source: https://melopresto.com/papers/just-intonation-in-melopresto/#1-the-goal

Checked against: f3c37830bb85ed595a89e67785cf0bc8382ae0990b7090ccf023424fafa43363, 9 Dec 2026

See also: [[Interval-shape-invariance]], [[The-syntonic-temperament]], [[Melopreset-files]], [[What-is-Dynamic-Tonality]]
