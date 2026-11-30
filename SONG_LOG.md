# Picasso EDF — Song Log

Measured properties of finished songs, compared against the HSMS rules.
Measurements come from analyzing the final MP3 with audio software. They are
estimates: speed and key are reliable; chords and melody notes are approximate.

Last updated: November 30, 2026

---

## Summary

| Song | Length | Speed (BPM) | Key | Bars (approx.) | Loudness (LUFS) | Highest peak (dB) |
|---|---|---|---|---|---|---|
| Regresa Otra Vez (Reggaeton SAX) | 2:30 | 95 | G minor | 59 | −8.1 | **+0.7 (over limit)** |
| E Cry Sax | 2:16 | 74 (or 147 counted double) | E♭ minor / B♭ minor (unsure) | 41 | −11.4 | −0.2 |
| AFM Mambo | 2:51 | 130 (or 65 counted half) | C minor, resting on G (Spanish sound) | 92 | −10.7 | **+0.1 (over limit)** |
| Su Sangre | 3:23 | 89 | A minor | 75 | −12.9 | −0.2 |
| Master Descent | 3:34 | 68 or 136 (unsure) | G minor | 60 (at 68) | −11.9 | −0.9 |
| Pa' Lo Vacío (Mambo) | 3:47 | 130 (or 65 counted half) | G minor, with a strong C (unsure) | 123 | −8.2 | **+0.6 (over limit)** |
| Renacer | 3:20 | 94 or 75 (unsure — drums very soft) | B♭ minor (may end on B♭ major) | 78 (at 94) | −14.0 | −3.3 |
| No Vivo Yo (Salsa) | 3:57 | 187 (or 94 counted half) | D minor, brighter toward C later | 185 (at 187) | −11.2 | **0.0 (at the limit)** |

## Against the HSMS v4 rules

Compared against "HSMS v4 — Master Copy" (rulings RUL-001 to RUL-043).
HSMS v4 has no fixed 92 BPM or 40-bar rule: speed comes from the genre
profile chosen at Gate 2c, and length must be under 3:30 (RUL-017).

Loudness targets by genre: reggaeton −8, mambo / salsa −11, melodic / worship −14.
"?" means the song's genre is not known from the file, so the target is unknown.

| Song | Under 3:30 | Key on the 9 locked keys | Loudness vs. genre target | Peak at or under −1 dB |
|---|---|---|---|---|
| Regresa Otra Vez | ✅ 2:30 | ⚠️ G minor — not on the list | ✅ −8.1 (reggaeton −8) | ❌ +0.7 |
| E Cry Sax | ✅ 2:16 | ⚠️ E♭/B♭ minor — not on the list | ? | ⚠️ −0.2 |
| AFM Mambo | ✅ 2:51 | ✅ C minor | ✅ −10.7 (mambo −11) | ❌ +0.1 |
| Su Sangre | ✅ 3:23 | ✅ A minor | ? | ⚠️ −0.2 |
| Master Descent | ❌ 3:34 | ⚠️ G minor — not on the list | ? | ✅ −0.9 |
| Pa' Lo Vacío | ❌ 3:47 | ⚠️ G minor — not on the list (unsure) | ❌ −8.2 (mambo −11, about 3 dB too loud) | ❌ +0.6 |
| Renacer | ✅ 3:20 | ⚠️ B♭ minor — not on the list | ✅ −14.0 (melodic −14) | ✅ −3.3 |
| No Vivo Yo | ❌ 3:57 | ✅ D minor | ✅ −11.2 (salsa −11) | ❌ 0.0 |

Speed: every song fits a genre profile. Regresa Otra Vez (95) and Renacer (94, if
that reading is right) sit in the 90–98 danger zone, so the competing genre must
be named in EXCLUDE.

**Notes:**
- A key that is not on the locked list may be a choice Juan made for that song,
  or Suno may have drifted from the key in the style box. Check each song's
  Gate 2c file to see which.
- 3 songs are over the 3:30 cap: Master Descent (+4 s), Pa' Lo Vacío (+17 s),
  No Vivo Yo (+27 s).
- 4 songs peak at or over 0 dB. Lowering the final limiter about 1.5 dB fixes it.
- Earlier versions of this log compared against an outdated May 2026 PDF
  (fixed 92 BPM, 40 bars, 2:30–3:00). Those rules are no longer in force.

---

## Regresa Otra Vez — Reggaeton SAX

- **Length:** 2:29.6 **Speed:** 95 BPM **Key:** G minor
- **Scale used by the melody:** G A B♭ C D E♭ F (most-used note: D)
- **Melody range:** low D to high D (2 octaves)
- **Bass notes:** G 38%, E♭ 24%, C 14%
- **Main chords:** Gm → Cm → Cm → Gm loop, with E♭ color
- **Sound balance:** 79% bass and deep bass — very heavy, dark mix
- **Loudness:** −8.1 LUFS (very loud), range 4.1, peak +0.7 dB
- **Map:**
  - 0:00–0:09 soft intro, almost no drums
  - 0:09–0:22 build-up, drums enter
  - 0:22–1:20 full sections
  - 1:20–1:40 breakdown (drums drop out), melody climbs to high D
  - 1:40–2:18 loudest section
  - 2:18–2:30 fade-out

## E Cry Sax

- **Length:** 2:15.5 **Speed:** about 74 BPM, slow (feels like 147 if counted double)
- **Key:** E♭ minor / B♭ minor family — sad sound (medium-low certainty)
- **Scale used by the melody:** B♭ C D♭ E♭ F G♭ A♭ (most-used note: F)
- **Melody range:** low E♭ to high F
- **Bass notes:** E♭ 23%, F 20%, B♭ 17%
- **Main chords:** E♭m, B♭m, D♭, A♭, F
- **Sound balance:** 79% bass and deep bass
- **Loudness:** −11.4 LUFS, range 5.0, peak −0.2 dB
- **Map:**
  - 0:00–0:15 very soft, no drums
  - 0:15–0:30 build, drums enter around 0:30
  - 0:30–1:55 steady climb, getting louder the whole way
  - 1:55–2:05 loudest point
  - 2:05–2:16 drops down and ends
- **Note:** high sax register — HSMS v4 (RUL-038) uses this song as the model for where sax cries should sit.

## AFM Mambo

- **Length:** 2:50.8 **Speed:** about 130 BPM, fast (feels like 65 counted half)
- **Key:** C minor, with the music resting on G. The melody leans on G and A♭,
  which gives a Spanish / flamenco sound.
- **Scale used by the melody:** G A♭ B♭ C D E♭ F (most-used note: G)
- **Melody range:** low E♭ to high B♭
- **Bass notes:** G 24%, C 19%, B♭ 16%
- **Main chords:** Cm → Fm → B♭ → G loop; from about 2:00 it stays on G
- **Sound balance:** much brighter than the others — only 15% deep bass,
  34% middle (where horns, piano and voice sit)
- **Loudness:** −10.7 LUFS, range 1.9 (almost no quiet parts), peak +0.1 dB
- **Map:**
  - Drums from the start, steady groove the whole song
  - Gets slowly more intense; strongest drums 2:00–2:45
  - 2:45–2:51 quick ending

## Su Sangre

- **Length:** 3:23.2 **Speed:** about 89 BPM **Key:** A minor (high certainty)
- **Scale used by the melody:** A B C D E F G, plus G♯ (from the E major chord)
- **Melody range:** low D to F (narrow — about 1½ octaves)
- **Bass notes:** A 25%, E 22%, D 12%
- **Main chords:** Am, C, E, Dm. Includes the pattern Dm → G → C → F → Dm → E,
  a classic "falling" progression that leads strongly back home to Am.
- **Sound balance:** 80% bass and deep bass
- **Loudness:** −12.9 LUFS (the quietest), range 6.0, peak −0.2 dB
- **Map:**
  - 0:00–0:30 soft build-up
  - Several drops: around 1:40, 2:30 and 2:50
  - Loudest moments: about 1:25, 2:15 and 2:40
  - 3:15–3:23 fade-out

## Master Descent

- **Length:** 3:33.6 **Speed:** 68 or 136 BPM (unsure; drums are soft)
- **Key:** G minor. Moves toward C around 2:00–2:30, then returns to G minor.
- **Scale used by the melody:** G A B♭ C D E♭ F (most-used note: D)
- **Melody range:** low D to high F
- **Bass notes:** G 32%, E♭ 27%, F 26%
- **Main chords:** Gm, Cm, E♭, F, Dm
- **Sound balance:** 68% bass and deep bass, 24% middle
- **Loudness:** −11.9 LUFS, range 9.1 (the most loud/quiet contrast), peak −0.9 dB
- **Map:**
  - 0:00–0:55 long soft intro, drums very quiet
  - 0:55–2:05 main sections
  - 2:10 big breakdown, drums almost gone
  - 2:20–2:45 loudest section
  - 2:50–3:34 long quiet ending, drums fade away — the "descent"

## Pa' Lo Vacío — Mambo

- **Length:** 3:46.8 **Speed:** about 130 BPM, fast (feels like 65 counted half)
- **Key:** G minor (medium certainty). C is very strong: it is the most-used
  melody note and the most-used bass note, and the music often moves to C major.
- **Scale used by the melody:** G A B♭ C D E♭ F (most-used note: C)
- **Melody range:** low D to F (narrow)
- **Bass notes:** C 28%, G 24%, B♭ 13%
- **Main chords:** Gm, C, Cm — the Gm ↔ C / Cm movement runs the whole song
- **Sound balance:** 64% bass and deep bass, 31% middle — brighter than the
  reggaeton songs, like AFM Mambo
- **Loudness:** −8.2 LUFS (very loud for a mambo), range 3.5, peak +0.6 dB
- **Map:**
  - 0:00–0:15 soft intro, drums quiet
  - 0:15 full band enters
  - Short drum drops around 0:40, 1:20 and 2:30–2:50
  - 3:00–3:45 loudest part
  - Ends at 3:47

## Renacer

- **Length:** 3:20.0 **Speed:** about 94 BPM, possibly 75 (unsure — the drums
  are very soft the whole song)
- **Key:** B♭ minor. It opens on B♭ minor and the chords swing B♭m ↔ F the
  whole song. It appears to end on a bright B♭ major chord, a "rebirth" ending
  (low certainty — the ending is quiet). An earlier version of this log said the
  home note was F; the bar-by-bar check showed B♭ minor fits better.
- **Scale used by the melody:** F G♭ A♭ B♭ C D♭ E♭, plus A (most-used note: F)
- **Melody range:** low E♭ to G♭ (narrow)
- **Bass notes:** F 37%, B♭ 22%, C 14%
- **Main chords:** B♭m ↔ F, back and forth, one chord per bar. Short changes:
  E♭m (0:03, 1:40), G♭ (1:17), A♭ (2:03), C (2:28–2:36)
- **Signature figures:** B♭ → D♭ → C (heard at 0:10 and 0:15); G♭ → F, a
  half-step "cry" (0:59, 2:08, 2:39, 2:44)
- **Biggest melody moment:** 2:00–2:10, F → E♭ → D♭ → C → B♭ → C → E♭ → F → G♭ → F
- **Sound balance:** very different from the others — only 7% deep bass and
  54% middle. Voice and instruments in front, not the beat.
- **Loudness:** −14.0 LUFS (exactly the melodic / worship target), range 4.8,
  peak −3.3 dB (plenty of headroom)
- **Map:**
  - Soft and steady the whole song, drums faint throughout
  - Grows slowly from start to finish — loudest in the last 40 seconds,
    which fits the name ("rebirth")

## No Vivo Yo — Salsa

- **Length:** 3:57.2 **Speed:** about 187 BPM, salsa speed (94 counted half)
- **Key:** D minor (high certainty for the first minute). From about 1:30 the
  music leans brighter, toward C major, and ends on a Gm ↔ C movement.
- **Scale used by the melody:** D E F G A B♭ C (most-used notes: F, D, E)
- **Melody range:** low D to high C
- **Bass notes:** spread out — G 20%, D 19%, C 18%, A 15%. Salsa bass moves a lot.
- **Main chords:** Dm, C, Gm, F
- **Sound balance:** 67% bass and deep bass, 28% middle
- **Loudness:** −11.2 LUFS (on the salsa target), range 3.8, peak 0.0 dB
- **Map:**
  - 0:00–0:45 softer opening
  - 0:45 full band
  - Small dip around 2:30
  - 2:50–2:55 strongest drums
  - Last minute is the loudest
  - Ends at 3:57
