# MeloPresto Synth and MeloSinger

One-line scope: MeloPresto's two built-in synthesizers, and what each loads.

**MeloPresto Synth** is MeloPresto's own synthesizer; **MeloSinger** is a MeloPresto plug-in for singing-voice sounds specifically. MeloPresto's Research Program names the first directly:

> "MeloPresto Synth is MeloPresto's own synthesizer."

That is quoted exactly from *MeloPresto™ Research Program*. The Alpha's own README names both "MeloSinger and MeloPresto Synth for Mac." The README lists local Apple-silicon test builds of both as Virtual Studio Technology 3 (VST3, a standard plug-in format for audio software) plug-ins that passed the VST3 format validator, with no signed distribution installer or publicly downloadable package yet verified. For the exact source revision, file hashes and known limitations of whatever build is current, see the project's GitHub Releases page and docs/INSTALL.md. Both synthesizers can be driven by the same tuning-invariant fingering a jammist already uses (see Tuning-invariance), and MeloPresto Synth is the synthesizer whose partials Dynamic Tonality, where enabled, keeps aligned with the active tuning; see What-is-Dynamic-Tonality. A `.melosound` file (see Melopreset-files) stores the partial data either synthesizer loads. Presets that derive from the presets of the 2032 synthesizer are credited to Andrew Milne and Anthony Prechtl, and are used under CC BY 4.0 with their permission.

Source: https://github.com/MeloPresto-LLC/melopresto-alpha ; https://melopresto.com/papers/melopresto-research-program/#the-melopresto-setting

Checked against: the MeloPresto-LLC/melopresto-alpha repository, README.md and docs/BUILD.md, 9 Dec 2026; e62f5adc74ca9d2e5acfd8dc6da68d35d6c17dc92a7502135b3fe6107ec6dfd0, 9 Dec 2026

See also: [[MeloPresto-Jammer]], [[Melopreset-files]], [[What-is-Dynamic-Tonality]], [[Tuning-invariance]]
