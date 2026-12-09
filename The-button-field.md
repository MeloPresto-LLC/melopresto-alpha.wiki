# The Button-Field

One-line scope: what a button-field is, and the Wicki-Hayden layout MeloPresto uses.

A **button-field** is an arrangement of note-buttons, each of which controls the sounding of a single note. MeloPresto's button-field uses the **Wicki-Hayden** layout (named for its independent inventors, Kaspar Wicki and Brian Hayden): a major second (M2) runs along each row, a major fifth (M5, MeloPresto's name for what TiMS calls a perfect fifth) runs up and to the right, a minor fourth (m4, TiMS's perfect fourth) runs up and to the left, and a perfect octave (P8) sits two rows straight up. MeloPresto chooses Wicki-Hayden over other isomorphic note-layouts for many reasons: its is well-balanced between melody and harmony; it places the essential intervals of tonal harmonic within the span of a single hand; it is tiny enough for a hand-help instrument; and it nests each well-formed scale inside the others.

A **jammer** is an instrument built around at least one button-field. It is the generic word for any device, physical or on-screen, used this way. A **jammist** is a jammer-player, as a guitarist is a guitar-player.

A MeloPresto Compatible jammer's note-buttons are labelled with the tonic solfa note that they control. Electronic transposition is used to set the initial key and any modulations (but not tonicizations). The natural notes of the diatonic scale  — Do, Re, Mi, Fa, So, La, Ti — are light-colored (the White Notes); the flats, sharps, double flats, double sharps, etc are dark-colored.

Because the button-field's note-layout is isomorphic with the underlying syntonic temperament, every given interval of that temperament (e.g., m2, A2, m3, etc.) has a unique "shape", defined by a vector from one note-button-center to another. Unique intervals that happen to be enharmonic in 12-edo, such as the A2 and m3, have unique shapes.

Specifically, MeloPresto's note-lattice (the "note-layout" described in vector terms) is defined by the syntonic temperament's period (P8) and generator (M5), with the lattice origin at (0, 0), which is canonically Re0. Re1 sounds the note an octave higher than Re0, at (1, 0); Re-1 is ("sounds the note") an octave lower at (-1, 0). The note an M5 higher than Re0 is La0 at (0, 1); So-1 is a M5 lower than Re0 at (0, -1). Fi0, an M3 higher than Re0, is at (-2, 4); Te-1, an M3 lower than Re0, is at (2, -4). The shape of the rising M5 is thus the button-to-button vector (0, 1) from any starting note-button, and the shape of the falling M5 is thus the button-to-button vector (0, -1) from any starting note-button. Likewise, the shape of the rising M3 is the vector (-2, 4) from any starting note, and the shape of the falling M3 is the vector (2, -4) from any starting note. Likewise for each tonal interval, whether diatonic, chromatic, or beyond.

Each unique interval has a unique shape, between note-controlling buttons, independent of its starting note, within and across every octave, key, and tuning of the syntonic temperament — and therefore so does every unique sequence and combination of such intervals.

MeloPresto's tonnetz and staff are aligned with this button-field, and hence with the underlying geometry of tonal music, making its deep structure tangible to the learner's fingers and eyes in addition to ears.

Electronic transposition is used to set the pitch of the Reference Pitch, Re0. The pitches of all other notes are calculated from this pitch. Changing the pitch associated with Re0 transposes ("modulates") the button-field's key accordingly. Thus the MeloPresto button-field implements Moveable Do, with the White Notes representing the current diatonic scale in every key.

Watch: [Syntonic note-space](https://melopresto.com/animatics/player/index.html?animation=1)

Source: https://melopresto.com/papers/melopresto-research-program/#the-melopresto-setting ; https://melopresto.com/nomenclature/#7-the-button-field

Checked against: e62f5adc74ca9d2e5acfd8dc6da68d35d6c17dc92a7502135b3fe6107ec6dfd0, 9 Dec 2026; the published Nomenclature page, 9 Dec 2026

See also: [[Interval-shape-invariance]], [[Fingering-invariance]], [[Tuning-invariance]], [[The-lattice]]
