# TB - Voice Lines (Voice, Face and Voice Packs)

## Overview

This brief covers how a character speaks a line in game: what starts the voice and the face, how a
line finds its recording, and how recordings stay out of the base game. It answers two items in
[M3 - Nessa Moves and Speaks](../milestones/M3-nessa-moves-and-speaks.md): "Nessa speaks one line in
game" and "Line-to-animation pairing decided".

> Status 2026-12-21: **Built, and passed in packaged build 0.1.0-cxm3.131** (P4 CL 359). The behaviour was
> approved by Peter on 2026-12-18, with one
> requirement added: **every voice, English included, ships in its own downloadable pack.** The base
> game contains no voice files.

## Decisions

1. **A line is a `UDialogueWave` in the base game.** It holds the text, the speaker and the acting
   direction. Its `SoundWave` slot stays empty, because a filled slot would pull the recording into
   the base game.
2. **The recording and its face animation live together in a voice pack**, the existing
   `LocVoice_<Tier>_<Lang>` plugins. English is `LocVoice_Base_EN`.
3. **The path is the pairing.** A pack mirrors the line's folder and name.
   Each line is named by a permanent random ID (Peter, 2026-12-18).
4. **The voice file points to its own face animation**, so the two load together and can't be mixed
   between languages.

| Asset | Path | Ships in |
|---|---|---|
| Line | `/Game/MGA/Dialogue/Nessa/DW_Nessa_7K3F9Q2AXB4MD` | Base game |
| Voice | `/LocVoice_Base_EN/Dialogue/Nessa/DW_Nessa_7K3F9Q2AXB4MD` | English voice pack |
| Face | `/LocVoice_Base_EN/Dialogue/Nessa/DW_Nessa_7K3F9Q2AXB4MD_Face` | English voice pack |

A Spicy line lives under `/Spicy/Dialogue/...`, so it looks in `LocVoice_Spicy_<Lang>`. SuperSpicy
works the same way.

**This replaces part of the 2026-12-14 decision** that put voice and face in `/Game/L10N/<culture>/`.
Unreal's localized-asset lookup only searches inside the line's own content root, so it can't find
files in a separate plugin. The rest of that decision stands: voice and face ship together, and fans
bake their own faces.

### Line IDs

A line is named `DW_<Character>_<ID>`. The ID is 64 random bits written as 13 characters (Crockford
base32: digits and capital letters, without I, L, O and U).

- **Assigned once, never changed.** Editing the text, emotion or scene leaves the ID alone, so the
  voice, the face and every fan-made pack still match.
- **Not a hash of the content.** A hash of the text gives the same name to two characters, or two
  emotions, with the same words. Adding those to the hash means a typo fix renames every file.
- **Collisions:** about 3 in a trillion across 10,000 lines. The tool that creates a line checks for
  one anyway.
- **The character stays in the name and the folder**, so files can be browsed. Chapter, scene and
  emotion stay out, because they change.

**Emotions and takes.** A different emotion that the game can choose is its own line, with its own ID
and acting direction. Several takes of one line share its ID and stay in the work folder as `_T1`,
`_T2` and so on. Only the chosen take goes into the pack, without the suffix.

**The line table is generated, never edited by hand.** A script reads the line assets and writes a CSV:
ID, character, text, acting direction, and whether each pack has a voice and a face. It is how you
find a line by its words, and it doubles as the recording list and the missing-files report.

### Why not the other options

| Option | Problem |
|---|---|
| Fill in the line's `SoundWave` slot | The base game would reference, and so contain, the recording |
| Unreal's `L10N` folders | Can't reach into a separate pack, and follow one global language instead of a voice choice per module |
| A table the game reads to match lines to recordings | Hundreds of rows to keep in step, and another file for fan translators to fill in |

## Parts

| Part | Job |
|---|---|
| `UAridGSpeechComponent` (C++, OGMMGA module) | On the character. `Speak(Line)`, `StopSpeaking()`, `IsSpeaking()`, and an `OnSpeechFinished` event that gives the reason |
| `UAridGVoiceFaceData` (C++, asset user data) | Sits on the voice file and points to its face animation |
| Voice pack lookup (C++, beside `UAridGLocPackLibrary`) | Turns a line into a path in the player's chosen pack |
| Generic lip movement loop | One short looping face animation in the base game, with no voice attached |
| `Face` slot in `ABP_FemaleBase` | Adds the face curves after motion matching. The body pose is untouched |
| `new_voice_line.py` (editor script) | Creates a line asset with a new ID, its text, speaker and acting direction |
| `export_voice_lines.py` (editor script) | Writes the line table |
| `solve_voice_line.py`, `bake_face_remap.py` | Write voice and face into the pack, link them, and make the face animation additive |

## What happens when she speaks

1. `Speak` works out the line's tier from its content root.
2. It reads the player's voice choice for that tier (`[Settings.Language] <Tier>.Voice`, which
   Settings > Language already saves).
   - Never chosen: English, if that pack is installed.
   - Set to None: no voice, only the generic lip movement.
3. It checks that the pack's content is really installed, with the existing
   `AridG::PluginContent` test. A pack's descriptor ships in the base game, so it proves nothing.
4. It loads the voice in the background. The face loads with it, so the game doesn't stall.
5. Voice and face start on the same frame. The voice plays from her head, through
   `Submix_Dialog_Character` (the solve script sets that on each voice file).
6. When the voice ends or is stopped, the face eases to neutral over 0.2 seconds, which closes her
   mouth.

### When there is no recording: generic lip movement

A character who is talking always looks like they are talking (Peter, 2026-12-18). With no recording or
no face animation, the mouth plays a **generic lip movement loop**, silently if there is no voice.

- **The loop** is a short face animation in the base game: small, uneven mouth movements with no
  expression. It uses the same Face slot as real lines, so it works on any character with the ARKit
  shapes. Each line starts it at a random point, so lines don't all look alike.
- **How long it runs:** the length of the recording if there is one. Otherwise it is estimated from the
  **number of syllables** (Peter, 2026-12-18): about 4 per second, plus a short pause for each comma
  and a longer one between sentences, with a minimum of 0.7 seconds. All four numbers are settings.
- **Where syllables are counted:** in the game, when the line starts, from the text the player is
  reading (`GetLocalizedSpokenText`). A count stored on the line would be the English one, and would go
  stale when the text is edited. The line table shows the source text's count for reference.
- **How they are counted:** each group of vowels in a word is one syllable, with a rule for the silent
  English "e". In Japanese, Chinese and Korean, each character counts as one. This is an estimate, and
  it only has to look believable.
- **Checked on eight short English lines** (Hannah Weeks pack): 4.1 syllables per second, off by 0.26 s
  on average. Counting characters was off by 0.32 s. The pauses are not tested yet.
- **Ending:** the mouth eases shut as usual. If the player moves on early, `StopSpeaking` ends it.

| Case | Voice | Face | `OnSpeechFinished` reason |
|---|---|---|---|
| Recording and face found | Plays | Real face animation | `Completed`, when the voice ends |
| No pack installed, or voice set to None. This is a normal setup, so no warning | Silent | Generic loop | `NoVoice`, when the estimated time is up |
| Pack installed, but this recording is missing. Logs a warning | Silent | Generic loop | `NoVoice`, when the estimated time is up |
| Recording found, but no face. Logs a warning | Plays | Generic loop | `Completed`, when the voice ends |
| A new line starts, or `StopSpeaking` is called | Stops | Eases shut, or moves into the new line | `Interrupted`, for the old line |

`OnSpeechFinished` fires exactly once per `Speak`, so a waiting scene can't get stuck. With no voice it
fires after the estimated time, so scenes keep their rhythm without a voice pack.

**A chosen None is saved as the word `None`.** An empty saved voice means "never chosen", because builds
before M3 wrote an empty one on every Apply. Those players get English once the pack is installed.

**Settings must not save a None the player didn't choose.** With no voice pack installed, None is the
only option on the Language screen. Saving it would keep the game silent after a pack is downloaded
later, so it is saved only when a pack is installed.

## Authoring rules

- The baked face animation has **no sound notify**. The preview sound stays on the unbaked
  animation; otherwise the line would play twice in game.
- **Only the voice and the baked face go in the pack.** A pack cook takes everything in the plugin's
  folder. The solve's working files stay in `/Game/MGA/Dialogue/_Work/`, which nothing in the game
  references, so they don't ship.
- The face animation is local-space additive against the skeleton's reference pose. The bake script
  sets this.
- The solve script takes the line's ID. It stops with an error if no line has that ID.

## Build changes

1. Enable `LocVoice_Base_EN` in `OGMMGA.uproject` (Peter's file, so his edit or explicit hand-over).
   It was turned off for M1 ([#19](https://github.com/Aridecan/mgaPub/issues/19)). The Spicy and
   SuperSpicy voice packs stay off, because they're empty.
2. Remove `LocVoice_Base_EN` from the `DLC_SKIP` default in the Jenkinsfile, so CI cooks it as its own
   archive.
3. No change to `audit.ps1`: it already fails the build if any pack content is in the base game.

**Proved 2026-12-18:** the pack cooks on its own with one voice and one face in it. The known loc pack failure
([#28](https://github.com/Aridecan/mgaPub/issues/28)) comes from a hyphen in the plugin name, so it
doesn't affect `LocVoice_Base_EN`. It would block a voice pack such as `pt-BR`.

## Testing

Test line: "I don't think that's a good idea" (Hannah Weeks voice pack, Kind), on a temporary key.

| Where | Check |
|---|---|
| Editor | Speaks while standing, walking and crouching, with no change to the body animation |
| Editor | Interrupting mid-line, and stopping mid-line, closes her mouth |
| Editor | `OnSpeechFinished` fires once in every case in the table above |
| Editor | A long and a short line with no recording: the generic loop runs for a believable time |
| Packaged, base game only | Silent, generic lip movement, no errors, and the audit finds no voice content |
| Packaged, with the voice pack | Voice and mouth in sync; Settings > Language offers English voice |
| Packaged, voice set to None | Silent with the pack installed, with generic lip movement |

**Licence (Ovani Sound terms, read 2026-12-18; Peter to confirm before a build is posted):**

- Use in a commercial game is allowed, and adult content is not banned.
- **The voice actor must be credited** for voice packs (clause 2.2), except in adult-themed productions,
  where crediting the actor is *not permitted*. MGA is a game with separate adult tiers, so it isn't
  clear which rule applies. Ask Ovani.
- Training AI on the audio is banned. Solving a face from it isn't training, and the terms don't
  mention that kind of use.
- The sounds may not be distributed "separated from Attached Media". A voice pack that is a separate
  download isn't addressed. Ask in the same message.

## Not included

- Subtitles, and how long their text stays on screen.
- Conversations: turn taking, cameras, choices.
- Blinking. See [TB - Blinking](TB-blinking.md).
- A different recording of one line per listener (`UDialogueWave` contexts). One recording per line
  for now.
- Re-syncing the mouth after a long freeze.
- A download or install screen for voice packs. For now a pack unzips over the game, like the tiers.

## Related

- The voice pipeline guide, in Perforce: `//mga/AudioArt/Voice/README.md`. How a line's voice is made, from
  designing the voice to this brief's voice pack. Versions and set-up are in `INSTALL.md` beside it
- [TB - Face Audio Solver](TB-face-audio-solver.md): how a recording becomes a face animation
- [TB - Language Settings](TB-language-settings.md): the voice choice per module, and `UDialogueWave`
- [TB - CI Cook](TB-ci-cook.md): pack cooking and the content audit
