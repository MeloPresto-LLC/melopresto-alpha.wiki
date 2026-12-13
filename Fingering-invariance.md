# Fingering Invariance

One-line scope: why the same note-buttons are pressed to play a passage in every key.

The jammist (jammer-player) uses **electronic transposition** to change the Reference Pitch associated with Re₀, thereby transposing/modulating the jammer's White Notes to a new key (that is, to the same scale, but centered on a different pitch). Therefore, no matter what key one is in, the current diatonic scale of that key is always on the White Notes.

Fingering invariance follows directly:

> "Fingering invariance: when using electronic transposition, to play a given sequence or combination of intervals in any key, one presses precisely the same note-buttons, not just the same _pattern_ of note-buttons."

A **key**, in MeloPresto, names four things together: a scale, a mode (the tonic of the scale), a Reference Pitch (the pitch the lattice origin, Re₀, currently sounds), and a tuning (the current width of the M5). Changing the key, in MeloPresto, usually means changing only the Reference Pitch. The pitch of every other note (x, y) in MeloPresto is calculated from the Reference Pitch, so changing the Reference Note's pitch changes all other notes' pitches. On a jammer, the same melody in a different key is the same button-presses, because what changed is which pitch Re₀ sounds, not which buttons the melody's shape visits. This is why MeloPresto calls the property fingering invariance: what stays invariant is the jammist's fingering, and electronic transposition is exactly what makes that fingering invariant. Fingering invariance depends on interval-shape invariance (the shape of each interval in the passage must already be the same everywhere, within an octave and within a key) but adds the further fact that a whole passage's fingering carries over unchanged.

One could do the same on the piano, by teaching only in C, notating only in C, by using electronic transposition to apply the fingerings and notation of C to any other key, and by somehow making electronic transposition fast & easy when a modulation was needed. However, the piano's keyboard is linear (1D; rank-1), whereas the MeloPresto button-field is 2D (rank-2), so that MeloPresto's button-field has the same fingering in every tuning of a 2D/rank-2 temperament, such as the syntonic temperament, which the piano keyboard can never be. This enables MeloPresto to support the novel musical effects of Dynamic Tonality, which the piano keyboard cannot.

The advantages of fingering invariance are not subtle. It enables the notes of MeloPresto's button-field, staff, and tonnetz to be named using "Moveable Do" tonic solfa, so that each name indicates a unique position within the diatonic scale's intra-octave cycle of intervals, and are the same in every key. This allows the modes of the diatonic scale to be the same in every key, too: Do-mode, Re-mode, Mi-mode, etc. This, in turn, allows chords to be named after each diatonic mode's stack of thirds: XxN, where Xx is the solfa syllable and N is the highest tertian degree of the chord. Likewise, the buttons sounded to play the So7 chord — the diatonic scale's only natural dominant seventh chord — in its natural position are always the same: So-Ti-Re-Fa. Students will come to learn that shape quickly, because electronic transposition causes them to play it very often. They'll learn it so well, that it will be easy for them to apply that same So7 chord shape to Re in the chord Re:So7 — the V7 of V, the dominant of the dominant in Do-mode. All of these benefits flow directly from MeloPresto's Fingering Invariance.

![The same four button positions in So7, with Re₀ sounding C4 on the left and F4 on the right](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/same-shape-two-reference-pitches.svg?v=20261213)

*Figure 1 (above): The So7 fingering stays in the same place when the Reference Pitch changes. The pitch names beneath each field show what sounds.*

Source: https://melopresto.com/nomenclature/#the-three-invariances-and-what-dynamic-tonality-adds ; https://melopresto.com/nomenclature/#2-solfa-movable-do

Checked against: the published Nomenclature page, 9 Dec 2026

See also: [[Interval-shape-invariance]], [[Tuning-invariance]], [[Solfa-names]], [[The-button-field]]
