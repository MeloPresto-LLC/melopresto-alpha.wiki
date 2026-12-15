# The MeloPresto Staff

One-line scope: the chromatic staff with solfa labels and scale dots.

The **MeloPresto Staff** has a different combination of features than any previously-proposed musical staff.
* Its vertical axis uses a uniform scale of cents.
* Its current scale is shows via a stack of scale dots corresponding to the notes of the current diatonic scale.
* Its scale dots are labeled with Moveable Do's tonic solfa syllables, so that any given music is notated the same in every octave and key.
* Its scale dots indicate, through their vertical position, their current relative interval-widths within the octave at the current tuning. Therefore, at 7-edo the diatonic scale's scale-dots are equally spaced within the octave, whereas in 5-edo, Do & Ti and Mi & Fa each share the same vertical location. (Something that no Apprentice is likely to see until the very end of their Apprenticeship.)
* The tonic of the current scale is shown by a diamond-shaped tonic indicator around the tonic note's scale dot.
* The key and octave are shown by a tonic-pitch indicator next to the tonic note, showing TiMS' pitch-name for the tonic pitch.
* Its Crescent Clef is identical in every octave, key, tuning, and range of the syntonic temperament, clipped to show only the range of the notes displayed within it (with no ledger lines above or below a staff).
* Its note-heads are the same shape as TiMS note-heads for the White Notes, but differently-shaped for non-White Notes: a vertex-up triangle for sharp notes, an edge-up triangle for flat notes, a vertex-up square for double-sharp notes, and an edge-up square for double-flat notes. (Observe that the number of vertices, minus 2, equals the number of sharps or flats.)
* Its horizontal lines indicate the ratios of Just Intonation, with a different color-and-dot pattern for each p-limit:
* 2-limit (the solid red line at the tips of the Crescent Clef);
* 3-limit (the dashed violet lines); and
* 5-limit (the dotted green lines); with
* 7-limit and 11-limit Blue Ratio lines added only when the tuning is in the range of their respective use.

![A MeloPresto Staff with each coloured just-intonation line labelled with its frequency ratio](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/staff-ji-ratio-lines.svg)

*Figure 1 (above): The MeloPresto Staff’s ratio-lines, each labelled with the just-intonation ratio it represents.*

Likewise:
* Mode changes with a constant Reference Pitch move the tonic indicator (and the pitch indicator, to show the pitch associated with that tonic).
* "Key changes" that change only the Reference Pitch (not the tonic) change only the pitch-name shown in the tonic's pitch indicator.
* Changing both the key and mode changes both.
* Scale changes are shown by changing the stack of scale dots; MeloPresto™ Score can display the Parallel Minor scale dots. MeloPresto's design supports a Do-based minor; version 1 implements only La-based minor.
* The current tuning is indicated by the "M5=XXX¢" tuning indicator above the staff. Apprentices will only see this as "M5=700¢", meaning 12-edo, until near the end of the "what you'll learn as Journeymen" lessons.
* MeloPresto's chord names are optionally shown above the staff.

Otherwise, the MeloPresto staff uses all of the same features of TiMS — whole notes, half notes, quarter notes, time signatures, dynamics, articulations, etc.

The end result is that MeloPresto notates "which buttons to push, when" to sound each note on a MeloPresto Compatible button-field, but also notates the _music theory_ behind each note. Music notated in MeloPresto embodies a theoretical analysis of that music.

![Narrow Crescent Clef, solfa labels with octave subscripts, scale dots, the tonic indicator and shape-coded noteheads](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/narrow-clef-staff-callouts-clear-tonic.png)

*Figure 2 (above): Read the staff from left to right: tonic solfa labels name the rows; the Narrow Crescent Clef points its two horns at Do; scale dots mark collection members; the diamond outline marks the tonic; shapes distinguish the noteheads. The chord symbols appear above the staff.*

Source: https://melopresto.com/nomenclature/

Checked against: the published Nomenclature page, 9 Dec 2026

See also: [[Crescent-Clef]], [[Tonic-indicator]], [[White-Notes]], [[Solfa-names]]
