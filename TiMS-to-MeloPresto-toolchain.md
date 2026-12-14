# TiMS-to-MeloPresto Toolchain

One-line scope: how the Alpha converts a MusicXML score into MeloPresto's own formats.

MeloPresto's Alpha repository ships a command-line path from an ordinary MusicXML score (TiMS: MeloPresto's term for the West's conventional music system, the notation and theory most existing scores already use) into MeloPresto's own formats. The Alpha's own conversion guide describes this as converting "a score to MeloPresto": a short, Python-driven command line, backed by a Rust build of the MeloPresto Kernel, that reads one MusicXML file and writes an enriched Melo-MusicXML file (see Melo-MusicXML) alongside an analysis file recording the decisions the converter made. The guide runs this as `python -m tools.musicxml_to_melo.cli stock <file.musicxml> --output <out>.melo.musicxml --analysis <out>.analysis.json`, from a Python 3.13 virtual environment with a Rust toolchain available. The same guide documents a direct path to Melo-MEI (see Melo-MEI) and to Melo-SmuFL's glyph data (see Melo-SmuFL) for software that draws the MeloPresto Staff. A separate command, for building research corpora from many scores at once rather than converting one file you already have, exists in the same repository but is out of scope for this page. The analysis file this toolchain writes is a local working file, and the Alpha's own guide warns that it can contain names and paths from your machine — inspect it before sharing it.

![A MusicXML file enters the command-line converter; a Melo-MusicXML score and a local analysis report emerge](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/musicxml-conversion-flow-readable.svg)

*Figure 1 (above): Two files come out of the MusicXML conversion. The enriched score and the decision report have different jobs.*

Source: https://github.com/MeloPresto-LLC/melopresto-alpha (repository root; `docs/CONVERT.md`)

Checked against: the MeloPresto-LLC/melopresto-alpha repository, docs/CONVERT.md, 9 Dec 2026

See also: [[Melo-MusicXML]], [[Melo-MEI]], [[Melo-SmuFL]], [[What-is-MeloPresto]]
