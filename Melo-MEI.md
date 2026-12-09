# Melo-MEI

One-line scope: MeloPresto's extension to the MEI score-interchange format.

MEI (the Music Encoding Initiative's format) is an open, XML-based standard for encoding music notation with the detail scholarly and digital-library projects need; it is maintained by a community independent of MeloPresto. **Melo-MEI** is MeloPresto's own customization of MEI: it embeds MeloPresto's MusicXML extension (see Melo-MusicXML) directly inside an MEI document, giving a lossless path between the two formats instead of a lossy round-trip through plain MusicXML. A GitHub coder working with scholarly score archives, many of which already use MEI, can use Melo-MEI to bring a score into MeloPresto's nomenclature, or take a MeloPresto score out to MEI, without passing through a less detailed intermediate format. Melo-MEI only adds to MEI; it does not change MEI's own core elements, so an MEI reader that does not know Melo-MEI can still read the rest of the file. See Melo-MusicXML for the sibling extension to the more widely supported MusicXML format, and Melo-SmuFL for the glyph data MeloPresto Score draws with.

Source: https://github.com/MeloPresto-LLC/melopresto-alpha (repository root; `notation/mei/`)

Checked against: the MeloPresto-LLC/melopresto-alpha repository, notation/mei/, 9 Dec 2026

See also: [[Melo-MusicXML]], [[Melo-SmuFL]], [[TiMS-to-MeloPresto-toolchain]], [[What-is-MeloPresto]]
