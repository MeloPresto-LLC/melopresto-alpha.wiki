# Electronic Transposition

One-line scope: playing a passage in any key without changing fingering.

**Electronic transposition** is the means by which a jammist changes MeloPresto's Reference Pitch (associated with Re₀), from which the pitch of every other note-button is calculated. The Reference Pitch is like the pitch played for a choir by the choir-master before a song, to establish the key in which the choir is to sing. MeloPresto's paper on coherence names the specific coherence this feature gives:

![Three identical Crescent Clef excerpts at Reference Pitches D4, E4 and G4, with the changing tonic pitch circled in red](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/reference-pitch-clefs.svg)

*Figure 1 (above): The Crescent Clef under three electronic transpositions. Only the tonic pitch indicator, circled in red, changes.*

> "MeloPresto's use of tonic solfa — across keys — enables the use of electronic transposition, so that the button-field, the tonnetz, and the Staff are all key-independent. That is, MeloPresto is coherent across keys."

That is quoted exactly from *What Makes a Music System Coherent?*. Electronic transposition works because tonic solfa already uses movable Do (see Solfa-names): the syllables Do, Re, Mi, Fa, So, La, Ti name scale degrees, not fixed pitches, so changing key only changes which absolute pitch each syllable currently sounds. A jammist uses electronic transposition to make that pitch reassignment on demand, by changing the Reference Pitch (the pitch the lattice origin, Re₀, sounds). As a result, the entire MeloPresto Music System is key-independent, maintaining the same staff notation, tonnetz analysis, chord-names, and button-field fingering across all octaves, keys, and tunings of the syntonic temperament.

![The same four button positions in So7, with Re₀ sounding C4 on the left and F4 on the right](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/same-shape-two-reference-pitches.svg?v=20261213)

*Figure 2 (above): The So7 fingering stays in the same place when the Reference Pitch changes. The pitch names beneath each field show what sounds.*

Source: https://melopresto.com/papers/coherence/#transposition

Checked against: 4ebfba9ef2cb08fa2a6cf23376c47bc4b6af29f6e5a55b202a1e780f0ff9dbeb, 9 Dec 2026

See also: [[Fingering-invariance]], [[Solfa-names]], [[The-button-field]], [[What-is-MeloPresto]]
