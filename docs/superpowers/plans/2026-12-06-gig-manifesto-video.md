# G.I.G Manifesto Short: Production Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to carry out this plan task by task. Steps use checkbox (`- [ ]`) syntax for tracking. This is a video edit in Cardboard, not code: each "test" is a check with `print_timeline`, `verify_timeline`, `look`, `grab_frame` or `measure_loudness`, and the user approves at the review steps.

**Goal:** A ~45-second 9:16 manifesto ad for G.I.G that ends on "Comment or DM FAMILY," with the user as an AI-clone host.

**Architecture:** The user generates clone clips in Cardboard's web or Mac app. Everything else (project, uploads, music, timeline, cut-outs, grade, type, captions, sound design, export) happens in this chat with Cardboard's editing tools.

**Tech stack:** Cardboard MCP tools (create_project, upload_media, transcribe_media, search_music, music_fit_check, matte_media, apply_timeline, verify_timeline, look, measure_loudness, show_preview, export_video). Cardboard's `docs` topics: `cardboard` (read first), `color-grading`, `synced-captions`, `motion-graphics`.

**Spec:** `docs/superpowers/specs/2026-12-06-gig-manifesto-video-design.md`

## Global Constraints

- Format 9:16, target 45s, hard range 30–60s.
- English voice-over; Luganda hook at 0–3s with English subtitle; Luganda wording comes only from the user or Patrick.
- Black and white until the turn (~21s); full colour from the drop on. No single kept colour.
- Words behind subject: **SHAME** (before the turn), **CHOSEN** (after).
- End card: G.I.G logo + "Comment or DM FAMILY" + "AI-generated host" label, all visible at the same time.
- No invented testimony; global cities spoken as "one day," never as already-existing community.
- Music cleared for commercial ad use.

## Review Focus

1. **Cut-outs on braids and afro hair:** `matte_media` edges fringe or chew hair. Expect clean edges at 100% in `grab_frame`; otherwise use a looser composite or shots from behind.
2. **Clone lip-sync or stiffness:** a visibly off mouth in the 0–3s hook kills retention. Expect the hook shot to be ≤3s and cut away on any visible drift.
3. **Text over the garment print or faces:** a SHAME/CHOSEN word or caption covering "GOD IS GREAT" or eyes. Expect the print and faces unobstructed in every `look` frame.
4. **Colour turning early or late:** colour must snap back on the drop frame, not drift in. Expect frame ±1 of the drop to be B&W vs colour.
5. **Loudness on phones:** VO buried under music, or the mix clipping. Expect about −14 LUFS integrated and VO intelligible over the drop.

---

### Task 1: Lock script and hook (user)

- [ ] Step 1: User confirms the spec's §5 English lines, or sends edits.
- [ ] Step 2: User + Patrick send the Luganda hook text and its exact English subtitle.
- [ ] Step 3: Check: read the full VO aloud at a natural pace and time it; it must be ≤40s, leaving ≥5s for the end card. Trim lines if it's over.
- [ ] Step 4: Update the spec's §5 with the final lines; commit.

### Task 2: Clone clips (user, in Cardboard's web or Mac app)

**Produces:** 4 vertical clips named `clone_hook`, `clone_shame`, `clone_satan`, `clone_close`.

- [ ] Step 1: User generates each line as a separate clip, 9:16, shoulders-up, plain or forest-like background, neutral wardrobe (ideally a G.I.G piece).
- [ ] Step 2: Check (user): each clip says exactly its line; the mouth matches the words.

### Task 3: Project and media in

**Consumes:** Task 2 clips, the 14 photos, G.I.G logo file.
**Produces:** a 9:16 project with all media listed.

- [ ] Step 1: `create_project` (9:16, name "GIG Manifesto 01").
- [ ] Step 2: `upload_media` picker; user uploads 4 clone clips + 14 photos + logo.
- [ ] Step 3: Check: `list_media` shows 19 items; `probe_media` on each clip gives its length and resolution.
- [ ] Step 4: `transcribe_media` on each clone clip. Check: the transcript matches the Task 1 lines (Luganda may transcribe badly, so the user confirms that one by ear).

### Task 4: Music

**Produces:** one approved track with a mapped drop time.

- [ ] Step 1: `search_music` for an emotional build-and-drop, gospel or afro feel, ~45–60s.
- [ ] Step 2: `music_fit_check` / `save_music_map` on the top 2–3; note each track's drop time.
- [ ] Step 3: Check: one drop lands within 19–23s once the start is trimmed; the licence allows commercial ad use (`music_facts`).
- [ ] Step 4: User picks the track.

### Task 5: Rough cut

**Consumes:** Tasks 3–4. **Produces:** a timeline following spec §5's beats, with the B&W→colour switch.

- [ ] Step 1: Read `docs` topics `cardboard` and `color-grading`; `print_timeline`.
- [ ] Step 2: `apply_timeline`: clone clips and photos placed per §5; cuts on the music beats; B&W grade on everything before the drop frame; colour from the drop frame on.
- [ ] Step 3: Check: `verify_timeline` passes; `look` frames at 2s, 10s, 20s, the drop frame, 35s and 44s. B&W before, colour after, no black gaps, total 30–60s.

### Task 6: Cut-out effects and words behind

**Produces:** clone pop-ins (1 → 3 → 7 → group shot), SHAME and CHOSEN behind the subject.

- [ ] Step 1: `matte_media` on the shots chosen for cut-outs and on the clone clips used behind the words.
- [ ] Step 2: `apply_timeline`: SHAME layered behind the subject at 3–8s; CHOSEN behind the subject after the drop; white cut-out copies pop in on the beats at 21–30s.
- [ ] Step 3: Check (Review Focus 1 and 3): `grab_frame` at width 640 on each cut-out frame. Edges are clean on hair, and the word sits behind the person, never over the face or the print.

### Task 7: Type, captions, sound and end card

- [ ] Step 1: Read `docs` topic `synced-captions`; add word captions from the transcripts. ANOINTED / LOVED / CHOSEN are punched in on three beats in serif.
- [ ] Step 2: Sound design: heartbeat (3–8s), whooshes on the photo cuts, silence plus a riser at 18–21s, impacts on the three words, music tail. Use `search_sfx`.
- [ ] Step 3: End card: logo, "Comment or DM FAMILY," and the "AI-generated host" label, held ≥3s.
- [ ] Step 4: Check (Review Focus 4 and 5): `look` at drop −1 and +1 frames; `measure_loudness` near −14 LUFS integrated with no clipping; VO audible over the drop.

### Task 8: Review and export

- [ ] Step 1: `show_preview`; user watches it on their phone.
- [ ] Step 2: Apply the user's notes (repeat the Task 5–7 checks for whatever changes).
- [ ] Step 3: `export_video` 9:16; the user downloads it.
- [ ] Step 4: User records the baseline once posted: views, DMs saying "FAMILY," orders from DMs at 24h, 72h and 7 days. That's the portfolio evidence (spec §2).
