# Melo-SmuFL

One-line scope: MeloPresto's glyph documentation for symbols SMuFL does not define.

SMuFL (Standard Music Font Layout) is an open specification that assigns a fixed codepoint to each standard music symbol, so any SMuFL-compliant font can be swapped under any SMuFL-aware notation renderer without re-mapping glyphs. **Melo-SmuFL** is MeloPresto's glyph documentation for the symbols SMuFL does not define: the Crescent Clef and the tonic indicator (the marker that shows a scale dot's tonic; see Crescent-Clef). It documents two such glyphs, `meloCrescentClef` and `meloTonicIndicator`, as private-use codepoints in a MeloPresto-specific font rather than codepoints assigned by SMuFL itself. Melo-SmuFL is glyph documentation — a proposal for where these symbols should sit in a font — and does not yet ship a font file implementing it. A GitHub coder building a MeloPresto-aware renderer needs Melo-SmuFL to know which private-use codepoints to reserve for the Crescent Clef and the tonic indicator; everything else a MeloPresto Staff draws uses SMuFL's own standard glyphs. See Crescent-Clef for what the clef itself looks like and means, and Melo-MusicXML and Melo-MEI for the two interchange formats a MeloPresto score can also use.

Source: https://github.com/MeloPresto-LLC/melopresto-alpha (repository root; `notation/smufl/`)

Checked against: the MeloPresto-LLC/melopresto-alpha repository, notation/smufl/README.md and notation/smufl/PROPOSED-GLYPHS.md, 9 Dec 2026

See also: [[Crescent-Clef]], [[Melo-MusicXML]], [[Melo-MEI]], [[What-is-MeloPresto]]
