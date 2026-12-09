# Melopreset Files

One-line scope: what a `.melopreset` file stores.

A **`.melopreset`** file is a complete snapshot of a jammer's (see The-button-field) playing state, so a MeloPresto instrument can save and recall exactly how it was set up. MeloPresto's published Nomenclature page defines the file's internal shape: a JSON (JavaScript Object Notation, a plain-text data format) document that references a `.melosound` file (the instrument sound itself) together with the tuning, timbre, envelope and motion-mapping settings layered on top of it. Because a `.melopreset` references a `.melosound` rather than embedding it, one sound can be reused across many presets without copying its data into each one. The format is most visible on a touch-screen jammer, where MeloPresto Jammer's tuning control is continuous rather than a fixed set of positions, so a preset is how a jammist captures one particular point on that continuum, along with the sound and feel that go with it. See MeloPresto-Jammer for the application that reads and writes these files, and MeloPresto-Synth-and-MeloSinger for the synthesizers the sound half of a preset drives. Presets that derive from the presets of the 2032 synthesizer are credited to Andrew Milne and Anthony Prechtl, and are used under CC BY 4.0 with their permission.

Source: https://melopresto.com/nomenclature/#term-melopreset

Checked against: the published Nomenclature page, 9 Dec 2026

See also: [[MeloPresto-Jammer]], [[MeloPresto-Synth-and-MeloSinger]], [[The-button-field]], [[What-is-MeloPresto]]
