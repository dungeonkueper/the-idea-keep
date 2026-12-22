---
slug: the-singing-quarry
chamber: 14
kind: idea
maturity: seed
themedMaturity: egg
publicationStatus: draft
title: The Singing Quarry
summary: Use a text-to-music model as a quarry instead of a jukebox. Lyria delivers raw material, an agent builds the set in Ableton Live, the Keeper decides by ear, and every track shows where it came from.
date: 2026-12-22
---

<aside class="tales-from-below" aria-labelledby="tales-from-below-heading">
  <h2 id="tales-from-below-heading">Tales from Below</h2>
  <p>Far below the music chamber, the imps have struck a quarry that sings. Call a wish down the shaft and a block comes up humming: drums, strings, sometimes half a voice. It is tempting to stand the finest block in the great hall and call it a song. But the shaft understands wishes, not measurements, and no two blocks meet at the edges. So the Keeper sends for a mason, who cannot hear a note of it, yet measures every block to a hair's breadth and has the scaffolding up before the first cart arrives. The Keeper walks along the wall, knocks, listens, and decides which stones stay. Every stone keeps a mark: quarry, mason, or Keeper. Anyone who wonders one day whose wall this is can pull out the quarry's stones and see what still stands.</p>
</aside>

## Behind the Stonework

The obvious way to use a text-to-music model is a one-way street: a prompt goes in, a finished song comes out, and the only decision left is whether to keep it. This egg treats the generated song as raw material, like a sample pack made to order. It has to earn its place in a track that is built elsewhere.

The building site is one Ableton Live set with three parties, credited the way psytrance credits its collaborations: _Claudewig van Beathoven vs. dungeonkueper vs. Lyria_. Each of them brings something the other two lack.

- **Lyria**, the model behind Google Flow Music, brings sound: groove, timbre, and performance as finished audio. It has no access. It never sees the set, and it takes descriptions and audio references, not notes.
- **Claude**, an agent connected through [ableton-mcp](https://github.com/ahujasid/ableton-mcp), brings access: tracks, devices, routing, and MIDI notes, named and in order. It has no ears. It can measure tempo, key, and loudness, but it does not hear what it builds.
- **dungeonkueper**, the Keeper, brings ears, taste, and the last word. What is missing here is time, because this is a hobby.

[Lyria 4](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) can rework single sections and stems, so it is more than a jukebox. But Google lists very short changes inside a dense mix and fine mixing adjustments among the things it is still improving. A DAW has always been good at exactly those, which is a practical argument for dividing the work this way.

## Current hypothesis

Generated audio is worth more as raw material than as a result. If every generated part passes the same inspection, keeps a visible mark of origin, and stays only when the Keeper likes what it does to the track, the three can finish something that none of them would have made alone and that still sounds like the Keeper's.

The marks make this testable. Every track name starts with one, so the agent can mute everything marked as Lyria on request and leave the rest playing:

- If nothing is missing, the quarry was not needed.
- If nothing is left, the Keeper has only decorated a generated song.
- If the track still stands but is clearly poorer, the split has worked.

## Rules of the workshop

1. **One way in.** Generated files land in an inbox, where they are measured, warped to the grid of the set, and split into stems. Nothing goes straight into the arrangement.
2. **Single parts before whole songs.** A guitar or percussion take generated on its own needs no stem separation, so it should be cleaner than the same part cut out of a full mix.
3. **Own foundations.** Below roughly 120 Hz, only the kick and bass built in the set may play. A generated bassline can contribute its notes, converted to MIDI, but not its low end.
4. **A mark on every stone.** The name of every sounding track starts with `LY`, `CL`, or `DK`, for whoever shaped it last. Clip names keep the origin of the material, and a log has one line per imported file: the prompt, the measured tempo and key, and where it is used.
5. **A road back down.** A few bars of the set can return to Lyria as an audio reference, so the next take answers the actual groove rather than a description of it.

## First observations

As of 2026-12-22, there is a plan and an empty hall.

- **The scaffolding went up fast.** While Lyria was rendering its first takes, the agent built the set in Live from a written plan in about twenty minutes: 37 named tracks, effect chains, return channels, scenes, and section markers.
- **The hinges needed hands.** Grouping, colours, monitoring, sidechain sources, and even saving the set were left to the Keeper, because the bridge to Live did not offer them. A draft extension of the [fork in use](https://github.com/dungeonkueper/dunk-ableton-mcp) adds colours, monitoring, and some sidechain sources, but it has not run against a real Live set yet.
- **Nothing has been heard.** No generated audio has entered the set, so nothing here says whether the result is any good.

## Initial direction

The first trial is a single track: funky progressive house with a light touch of psytrance, at 126 BPM. The next steps are to run the first takes through the inbox, build the arrangement, and then do the mute test.

The egg hatches when that track is finished with all three marks in the arrangement, its log is complete, and the result of the mute test is written down, whatever it says.

## Open questions

- Where does origin end? A bassline whose notes came from Lyria, were rewritten by the agent, and play through the Keeper's synth carries only the last mark. The mute test would miss Lyria's share. Is it enough that the log remembers?
- How should scaffolding count? Most of the agent's work so far is structure, and no mute button reveals that.
- Do generated parts survive the workshop, or do separation and warping add more artefacts than a part is worth?
- Does an endless quarry help to finish tracks, or does it only move the work from making to choosing? All judgement still runs through one pair of ears.
- What may be released, and how should it be labelled? Google adds an [inaudible watermark](https://blog.google/innovation-and-ai/models-and-research/google-labs/introducing-lyria-4/) to every track Lyria generates, but listeners would need a note they can read.
- Does the split carry over to other crafts, with a generator for material, an agent with tool access for construction, and a human for judgement?
