# What is Dynamic Tonality?

One-line scope: a definition of Dynamic Tonality in MeloPresto's own words, with a link to further reading.

**Dynamic Tonality** is coordinated, real-time changes to tuning and timbre, with invariant fingering, first presented by [Grok: cite The X System paper, or the Computer Music Journal article if it is dated first], building on tools from [Grok: Cite Sethares' first publication of tuning & timbre, which preceded his book on that topic] that move a timbre's partials as tuning changes.

For Dynamic Tonality's wider history and its relationship to microtonality generally, see Wikipedia's [Dynamic tonality](https://en.wikipedia.org/wiki/Dynamic_tonality) article.

MeloPresto's design enables Dynamic Tonality but does not require it.

MIDI 1.0's "MIDI Polyphonic Expression" (MPE) standard enables any MPE-compliant synthesizer to adjust the fundamental frequency of each note played on a jammer to account for Dynamic Tonality's real-time tuning changes. However, MPE-compliance by itself does not adjust the pattern of partials to align with that tuning's notes, which is an important, consonance-enhancing feature of Dynamic Tonality. To support such partial-to-note alignment, a MeloPresto Compatible jammer sends extra information — the lattice position of each sounded note — and system messages regarding the Reference Pitch, tuning value, and Tone Diamond setting. The MeloPresto Jammer app sends this info via MeloPresto-specific extensions to the MIDI 2, VST3, and CLAP APIs.

Watch: [Dynamic tuning and timbre](https://melopresto.com/animatics/player/index.html?animation=5)

Source: https://melopresto.com/papers/theory/#30-dynamic-tonality-a-new-paradigm

Checked against: 65c7710b1b6099e00de51692d12145dafc03b59c4f55fa55577b49803dafc338, 9 Dec 2026

See also: [[Dynamic-Tonality-is-optional]], [[Tuning-invariance]], [[The-lattice]], [[What-is-MeloPresto]]
