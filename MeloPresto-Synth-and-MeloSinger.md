# MeloPresto Synth and MeloSinger

One-line scope: MeloPresto's two built-in synthesizers, and what each loads.

**MeloSinger** sings tonic solfa within the range of the human voice. VST3, CLAP, and AAP.

**MeloPresto Synth** is an implementation of Milne & Prechtl's ["2032"](https://www.dynamictonality.com/2032.htm) Dynamic Tonality synthesizer.

See the project's GitHub Releases page and docs/INSTALL.md. Both synthesizers can be driven by the same tuning-invariant fingering a jammist already uses (see Tuning-invariance), and MeloPresto Synth is the synthesizer whose partials Dynamic Tonality, where enabled, keeps aligned with the active tuning; see What-is-Dynamic-Tonality. A `.melosound` file (see Melopreset-files) stores the partial data either synthesizer loads. Presets that derive from the presets of the 2032 synthesizer are credited to Andrew Milne and Anthony Prechtl, and are used under CC BY 4.0 with their permission.

Source: https://github.com/MeloPresto-LLC/melopresto-alpha

Checked against: the MeloPresto-LLC/melopresto-alpha repository, README.md and docs/BUILD.md, 9 Dec 2026

See also: [[MeloPresto-Jammer]], [[Melopreset-files]], [[What-is-Dynamic-Tonality]], [[Tuning-invariance]]
