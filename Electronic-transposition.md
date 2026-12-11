# Electronic Transposition

One-line scope: playing a passage in any key without changing fingering.

**Electronic transposition** is a jammer's ability to change which pitch each note-button sounds, instantly, without moving any button; see Fingering-invariance for what this makes possible. MeloPresto's paper on coherence names the specific coherence this feature gives:

> "MeloPresto's use of tonic solfa — across keys — enables the use of electronic transposition, so that the button-field, the tonnetz, and the Staff are all key-independent. That is, MeloPresto is coherent across keys."

That is quoted exactly from *What Makes a Music System Coherent?*. Electronic transposition works because tonic solfa already uses movable Do (see Solfa-names): the syllables Do, Re, Mi, Fa, So, La, Ti name scale degrees, not fixed pitches, so changing key only changes which absolute pitch each syllable currently sounds. A jammer's electronic transposition carries out that pitch reassignment on demand, moving the Reference Pitch (the pitch the lattice origin, Re₀, sounds). As a result, the entire MeloPresto Music System is key-independent, maintaining the same staff notation, tonnetz analysis, chord-names, and button-field fingering across all octaves, keys, and tunings of the syntonic temperament.

![The same four button positions in So7, with Re₀ sounding C4 on the left and F4 on the right](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/same-shape-two-reference-pitches.svg)

*The So7 fingering stays in the same place when the Reference Pitch changes. The pitch names beneath each field show what sounds.*

Source: https://melopresto.com/papers/coherence/#transposition

Checked against: 4ebfba9ef2cb08fa2a6cf23376c47bc4b6af29f6e5a55b202a1e780f0ff9dbeb, 9 Dec 2026

See also: [[Fingering-invariance]], [[Solfa-names]], [[The-button-field]], [[What-is-MeloPresto]]
