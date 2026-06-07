# Triad Master (TriadsMetronome)

A single-file, zero-dependency web app for practicing **diatonic triads and 7th chords** on guitar. It generates chords from a chosen key + scale, shows them on fretboard diagrams with smooth voice-leading between shapes, and plays them through the Web Audio API.

Open `index.html` in any browser — there is no build step.

## Modes

- **Study** — generates a current/next chord pair. The current chord is drawn solid, with a dashed *ghost* overlay of the next chord on the same neck, plus a second neck showing the next chord alone. Hit **Play Audio** to hear both.
- **Flow** — a metronome-driven practice loop. Set BPM, bars-per-chord, and a count-in; on each chord-change downbeat it chains to a new chord (the previous "next" becomes the new "current"), plays it, and reveals the upcoming chord on the last beat so you can read ahead.

## Controls

- **Key** — 12 keys, spelled correctly (e.g. Gb major shows `Gb`, not `F#`).
- **Scale** — Major, Natural / Harmonic / Melodic Minor, and the modes (Dorian, Phrygian, Lydian, Mixolydian, Locrian).
- **Chords** — Triads, or 7th chords (rendered as Root–3rd–7th shell voicings on three strings).
- **Strings** — string sets 1-2-3, 2-3-4, or 3-4-5 (standard tuning).
- **Labels** — show interval roles (R / 3 / 5 / 7), note names, or nothing on each dot.
- **Practice** — random diatonic, or guided cadences (ii–V–I, I–IV–V–I, I–vi–IV–V).

## How it works

- **Theory engine** derives every chord from interval patterns, so scales/modes and 7ths are configuration, not special cases. Chord quality (maj / min / dim / aug / maj7 / 7 / m7 / m7b5 / dim7 …) is inferred from the interval set, names use correct one-letter-per-degree enharmonic spelling, and Roman numerals reflect function.
- **Voicing search** tries every tone-to-string assignment across octaves, keeps playable shapes (≤ 4-fret span), and scores each by movement from the previous shape plus a mid-neck anchor. The inversion label is read from the actual lowest-sounding pitch.
- **Audio** uses triangle oscillators with a soft attack envelope (no clicks), a light downward strum, and level normalization so denser chords aren't louder.

## Keyboard

- **Space** — start/stop Flow (or generate in Study)
- **Enter** — generate a new pair (Study)
- **P** — play audio (Study)

Settings persist in `localStorage` and are encoded in the URL, so you can bookmark or share an exact drill (key, scale, string set, etc.).
