# MeloPresto Jammer

One-line scope: the instrument-only application.

**MeloPresto Jammer** is MeloPresto's instrument-only application: software whose entire purpose is to be a jammer (an instrument built around a button-field; see The-button-field), with no notation, lesson, or game content layered on top. MeloPresto's published Nomenclature reference defines it this way:

> "The instrument-only application. A device running the application is a jammer when used as the musical instrument."

That is quoted exactly from the published Nomenclature page. The README lists local test builds of MeloPresto Jammer for Android and iPhone: the Android build is a local debug build that passed 309 tests and played both included synthesizers in an emulator, with no physical phone install verified, and the iPhone build is a local, unsigned build, not yet an installable download for testers. For the exact source revision, supported systems, file hashes and known limitations of whatever build is current, see the project's GitHub Releases page and docs/INSTALL.md.

A person playing a jammer, including MeloPresto Jammer, is a **jammist**. See The-button-field for the Wicki-Hayden layout MeloPresto Jammer's button-field uses, and MeloPresto-Synth-and-MeloSinger for the sound it plays.

The MeloPresto Jammer app emits real-time data via MIDI 1 (12-edo only), MIDI 1 with MIDI Polyphonic Expression (MPE; enables tuning bends of the sounded notes' fundamentals while retaining their timbres' harmonic structures) and MIDI 2, VST3, and CLAP (as above, and also full note-lattice and tuning info to enable the real-time alignment of the sounding-notes' timbres' partials with those notes' re-tuned fundamentals — full Dynamic Tonality).

![MeloPresto Jammer button-field on a four-inch display](https://raw.githubusercontent.com/wiki/MeloPresto-LLC/melopresto-alpha/figures/jammer-four-inch-field.png)

*Figure 1 (above): A close view of the Jammer’s button-field from [The Blue Axis paper](https://www.melopresto.com/papers/the-blue-axis/).*

Source: https://github.com/MeloPresto-LLC/melopresto-alpha ; https://melopresto.com/nomenclature/

Checked against: the MeloPresto-LLC/melopresto-alpha repository, README.md, 9 Dec 2026; the published Nomenclature page, 9 Dec 2026

See also: [[The-button-field]], [[MeloPresto-Synth-and-MeloSinger]], [[Melopreset-files]], [[What-is-MeloPresto]]
