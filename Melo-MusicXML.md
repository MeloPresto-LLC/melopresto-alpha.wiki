# Melo-MusicXML

One-line scope: MeloPresto's extension to the MusicXML score-interchange format.

MusicXML is an open, XML-based (Extensible Markup Language, a tagged text format) interchange format that lets notation software exchange a score's pitches, rhythms, and layout with other programs. **Melo-MusicXML** is MeloPresto's own extension to MusicXML: it adds MeloPresto-specific identity, such as a note's lattice coordinates and note-class name (see The-lattice and Solfa-names), to a standard MusicXML file, so a score keeps its MeloPresto nomenclature when it passes through other MusicXML-reading software. The current contract uses the namespace `urn:melopresto:musicxml:5` and the element prefix `melo:`. A plain MusicXML reader that does not understand the `melo:` elements can still read the rest of the file as ordinary MusicXML; only MeloPresto-aware software needs the extension. This lets a GitHub coder move a MeloPresto score into any MusicXML-capable tool for tasks MeloPresto Score does not yet cover, and move it back without losing MeloPresto's own note identities. See Melo-MEI for MeloPresto's equivalent extension to the MEI interchange format, and Melo-SmuFL for the glyph data MeloPresto Score uses to draw the staff these files describe.

Source: https://github.com/MeloPresto-LLC/melopresto-alpha (repository root; `notation/musicxml/`)

Checked against: the MeloPresto-LLC/melopresto-alpha repository, notation/musicxml/, 9 Dec 2026

See also: [[Melo-MEI]], [[Melo-SmuFL]], [[TiMS-to-MeloPresto-toolchain]], [[What-is-MeloPresto]]
