---
slug: the-dances-of-other-halls
chamber: 13
kind: idea
maturity: seed
themedMaturity: egg
publicationStatus: draft
title: The Dances of Other Halls
summary: Learn the conventions of other electronic music genres by building one minimal, annotated example of each in a single editable Ableton Live set, instead of watching another tutorial.
date: 2026-12-14
---

<aside class="tales-from-below" aria-labelledby="tales-from-below-heading">
  <h2 id="tales-from-below-heading">Tales from Below</h2>
  <p>The imps of the lower tunnels dance one dance only: a fast, spiralling stomp that the Keeper knows by heart and could lead blindfolded. Every so often the Keeper tries to lead a different one, and halfway through the floor goes quiet. The other halls have dances of their own, and each hall keeps rules that nobody writes down: how fast the feet move, where the stamp falls, how long before the turn. Peddlers come to the gate every week with a new trick and a charm for sale. None of them mentions the rules.</p>
  <p>So the Keeper clears a rehearsal room and builds one alcove for each hall. In every alcove stands only the skeleton of its dance, a few bones and nothing more, with a line of chalk beside each bone saying why it is there. Learning a dance now means taking bones apart, not buying another charm.</p>
</aside>

## Behind the Stonework

The Keeper produces electronic music as a hobby, in Ableton Live. Looking back, almost every track that turned out reasonably well is psytrance. Attempts at other genres kept stalling, and the likely reason is not missing tools but missing conventions: the rules of psytrance are internalised, the rules of other genres are not.

Electronic dance genres are, to a large extent, bundles of conventions: a tempo range, a characteristic groove, phrase lengths that DJs can mix, and a handful of signature sounds. Most tutorials teach a different slice: one technique or one plugin, detached from the genre that gives it a purpose.

## Current hypothesis

One minimal, annotated example per genre teaches its conventions faster than another tutorial does. _Minimal_ means only the three or four elements that make the genre recognisable. _Annotated_ means one line per element explaining why it is built that way. Because the example is an editable Live set rather than a video, the rules become material that can be changed, and breaking one becomes a deliberate choice instead of an accident.

## Format

- **One Live set, one scene per genre.** Live switches tempo when a launched scene's name contains one, such as `DnB 174 BPM`, so all genres can sit side by side in one set.
- **The same lanes in every scene:** kick, drums, bass, harmony or lead, and FX with sends. Comparing one lane across scenes shows the difference between genres directly.
- **Notes in two places:** a few words in clip names, the full explanation in a companion document.
- **A co-producer without ears.** An AI agent builds the skeleton through [ableton-mcp](https://github.com/ahujasid/ableton-mcp). The Keeper listens, compares against reference tracks, and decides what stays. Sessions run on a copy of the set.
- **The home hall as reference.** A psytrance scene stays in the set as the baseline every other genre is compared with.

## First halls to visit

Tempo ranges are rough orientation, not definitions.

| Genre                | Approx. tempo | What it teaches beyond psytrance                                     |
| -------------------- | ------------- | -------------------------------------------------------------------- |
| Psytrance (baseline) | 140–148 BPM   | Nothing new: rolling 16th-note bass, changes every 8 or 16 bars      |
| House                | 120–128 BPM   | Swing, chords, and leaving space instead of filling every 16th       |
| UK garage / 2-step   | 130–135 BPM   | Shuffle, a kick that skips beats, chopped vocals                     |
| Drum & bass          | 170–175 BPM   | Cutting up and re-sequencing breakbeats, layering sub and reese bass |
| Dub techno           | 118–125 BPM   | Delay and reverb sends as the main instrument                        |
| Dubstep / half-time  | 140 BPM       | Impact from silence and sound design rather than from density        |

A hardcore track already in progress elsewhere could count as the first visit.

## Preliminary plan

1. **Prepare the room.** A template set with the fixed lanes and naming convention, and a companion-document template with the same headings for every genre: tempo, groove, structure, signature sounds, mixing notes, and one rule to break.
2. **One genre per session.** Roughly one music evening each. The agent lays down 16 to 32 bars of skeleton; the Keeper listens against two or three reference tracks, corrects what sounds wrong, and writes the why-lines.
3. **Break one rule on purpose.** Each session ends with a variation that violates one convention, and a note on what it did to the track.
4. **Review after the first round.** After four or five genres, compare the lanes across scenes and note what has carried over into the Keeper's own tracks.

The egg hatches when the set holds at least four annotated genres and one idea outside psytrance has grown past the loop stage.

## Open questions

- Can an agent without ears choose genre-typical sounds, or will it only get tempo, grid, and structure right?
- Does a fixed lane layout fit every genre, or does a breakbeat-driven genre need a different one?
- Where do explanations work best while producing: clip names, Live's info text, or a separate document?
- Could the set be shared, and what would that require: stock devices only, no third-party samples?
- Does knowing the rules make the Keeper's own tracks better, or only more generic?
