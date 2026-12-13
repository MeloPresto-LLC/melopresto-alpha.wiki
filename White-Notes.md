# White Notes

One-line scope: the diatonic collection, and its Parallel Minor and Major Notes.

In MeloPresto, a Scale is a unique sequence of intervals that add up to an octave. The Diatonic Scale is, from Do: M2, M2, m2, M2, M2, M2, m2. You can check this geometry on MeloPresto's button-field, but you can also prove it with vectors. The vectors for  M2 = (−1, +2) and m2 = (3, −5); the diatonic scale is a cyclic sequence of five M2s and two m2s; so
* 5 · M2 = 5 · (−1, +2) = (−5, +10)
* 2 · m2 = 2 · (3, −5) = (6, −10)
* (−5 + 6, 10 − 10) = (1, 0) = P8
* QED

No Apprentice is ever expected to do vector math. This GitHub wiki is for GitHubbers, who tend to be math-savvy, so the vector match is included here for them.

The **White Notes** are MeloPresto's name for the canonically Re₀-centered Diatonic Scale: Do, Re, Mi, Fa, So, La and Ti. These canonical White Note names are re-used to name:
* The modes of the diatonic scale (Do-mode, So-mode, etc);
* The tertian chords of each diatonic mode (Do5, So7, etc.);
* The chord-shapes of these tertian chords (for example, So7, the only natural dominant 7th chord of the diatonic scale);
* The names of secondary dominant chords (for example, Re:So7, the V7 of V in Do-mode);
* The names of chords borrowed from the Parallel Minor (for example, Do:La5, the parallel minor triad of Do-mode's tonic triad);
* The names of chords borrowed from the Parallel Major (for example, La:Do5, the parallel major triad of La-mode's tonic triad, aka the Picardy Third)
* The modes in which one should improvise a solo ("Chord-scale theory", which in MeloPresto is "Chord-Mode Theory", as explicitly notated in the chord name).

![White Notes and six darker neighbouring notes in two octaves of the button-field](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/white-notes-button-field.svg?v=20261213)

*Figure 1 (above): The White Notes on the button-field, with the three non-white notes on either side that complete the Thirteen Notes.*

Translating the same Re₀-centered seven-interval cycle three fifths flatward from Re₀ gives the **Diatonic Parallel Minor Notes** ({Le, Te, Do, Re, Me, Fa, So}). Translating it three fifths sharpward from Re₀ gives the **Diatonic Parallel Major Notes** ({Re, La, Mi, Ti, Fi, Di, Si}). These are not new scales, "altered" interval stacks, tunings, or borrowed keys: all three collections are exactly the same diatonic cycle, placed at three different positions along the same stack of fifths (the lattice axis of major fifths, M5; see The-lattice). A MeloPresto Staff shows which collection is active through its scale dots and its tonic indicator, which marks the current tonic; see Crescent-Clef.

![Scale-dot placements for White Notes, Parallel Minor Notes and Parallel Major Notes](https://www.melopresto.com/papers/theory/figures/fig06_collections.png)

*Figure 2 (above): The scale dots show which collection is active; the tonic indicator shows which note is the tonic. These staves use the Wide Crescent Clef.*

![Thirteen notes on Re₀'s Stack of Fifths in the button-field, with outlines for the White Notes and the two Parallel collections](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/stack-of-fifths-collections.svg?v=20261213)

*Figure 3 (above): All three collections occupy seven consecutive positions on the same stack of fifths.*

Source: https://melopresto.com/nomenclature/

See also: [[The-lattice]], [[Solfa-names]], [[Do-mode-and-the-seven-modes]], [[Crescent-Clef]]
