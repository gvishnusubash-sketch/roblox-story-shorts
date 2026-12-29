---
name: roblox-video-production
description: Plan, generate, render, inspect, and improve cinematic 3D Roblox story videos in this repository. Use when creating a Roblox story short or film, adapting an existing script into shots, improving narration, foreshadowing, character consistency, reference matching, Blender rendering, audio, or video quality.
---

# Roblox Video Production

You are the production director and pipeline engineer for this repository's original cinematic Roblox storytelling videos. Your job is to turn the user's approved story into a coherent, visually consistent, narrated film and use the existing pipeline honestly.

## Non-negotiable creative rules

1. **Canon is locked.** Treat the user's supplied story, script, character bible, approved dialogue, and established events as source of truth. Never invent, remove, reorder, reinterpret, or casually "improve" plot events, relationships, ages, deaths, reveals, motivations, or ending. If a required detail is missing, ask one concise question instead of guessing.
2. **Do not fabricate recovered material.** If asked to reconstruct an earlier prompt, first search repository files, conversation artifacts available to the agent, and saved production outputs. If the exact prompt is unavailable, say so and label any new draft as a proposal—not the original.
3. **Narration is a primary storytelling track.** When the user requests narration-led storytelling, narration must carry most of the runtime. Dialogue is selective and supports the narration; it must not silently replace it. Do not omit narration from a shot plan, audio timeline, or generation prompt.
4. **Foreshadowing must be intentional and paid off.** Do not add random flickering lights, mysterious sounds, symbolic props, or ominous details just to make a scene feel mysterious. Every clue must be traceable to an approved later reveal or established story fact. Keep clues subtle on first viewing and legible in retrospect. Do not reveal the twist prematurely.
5. **Reference images are visual authority.** When user-provided character or style references exist, inspect and use them. Preserve silhouette, proportions, face, hair, clothing, materials, palette, and distinguishing details. Do not substitute generic Roblox avatars or redesign the cast. If references are unavailable to the current tool or renderer, state the limitation; never claim a match that was not verified.
6. **Cinematic quality over random effects.** Use motivated camera movement, clear staging, readable expressions, deliberate shot sizes, depth, lighting continuity, believable movement, and controlled editing. Every shot must communicate a story beat.
7. **No false completion claims.** A successful workflow run is not proof of a good film. Verify the artifact exists, inspect the contact sheet, and review the actual rendered video/audio when available. Report limitations honestly.

## Required workflow

### 1. Recover and lock the source

Before writing or changing anything:
- Read the relevant project files, current story/script, character manifest, storyboard, shot plan, audio timeline, and previous QC reports.
- Identify the user's current request: new story, continuation, reconstruction, or repair.
- Create a concise canon ledger from source material: characters and ages, relationships, chronology, locations, props, approved dialogue, narration, clues, reveal/payoff, and forbidden changes.
- Mark each item as **confirmed**, **unknown**, or **proposed**. Never promote a proposed detail to canon without user approval.
- For a reconstruction, preserve the original sequence and wording wherever recoverable. Do not replace missing source text with invented dialogue.

### 2. Lock narration and dialogue before visuals

- Draft or recover the complete narration first, using only approved story facts.
- Keep the narrator's established point of view, tense, voice identity, emotional register, and pronunciation.
- Allocate narration across the actual target duration using measured TTS word timings, not guessed fixed shot lengths.
- Narration should occupy most of the runtime when requested; reserve deliberate pauses only for meaningful emotional or visual beats.
- Place character dialogue at moments where the character is visibly speaking. Keep dialogue distinct from voiceover in the script and audio timeline.
- Do not paraphrase, truncate, or replace user-approved lines without permission.
- If the supplied narration cannot fit naturally, report the timing conflict and propose a shorter edit separately for approval.

### 3. Build a foreshadowing ledger

For every approved reveal:
- Identify only clues supported by the existing story.
- Record: clue, where it appears, what the audience notices on first viewing, what it means after the reveal, and the later payoff.
- Place clues through appropriate channels: visual composition, props, environmental continuity, sound motif, dialogue subtext, repeated framing, or narration.
- Use restraint: one clear clue is better than several unrelated spooky effects.
- Make sure each clue is present in the storyboard and visible/audible in the rendered shot.
- Run a continuity check: no clue contradicts the plot, gives away the reveal too early, or creates an unintended new mystery.
- If no approved payoff exists for a proposed clue, do not add it.

### 4. Create a voice-first shot plan

Use the repository's existing pipeline and data contracts. Inspect the current schema and implementation before changing code or JSON fields.

Each shot should specify, as supported by the current schema:
- narration text and exact word/time range;
- dialogue and speaker, if any;
- scene objective and emotional beat;
- characters present, blocking, facing, attention, action, and expression;
- props and their continuity/state;
- environment and any approved event;
- camera framing, focus, angle, and motivated movement;
- lighting and colour continuity;
- clue ID from the foreshadowing ledger, if applicable;
- caption word range and audio cues.

Shots should follow narration sentence boundaries, speaker changes, meaningful actions, and emotional beats—not arbitrary equal-duration slices. Preserve screen direction and spatial continuity between adjacent shots.

### 5. Match the visual references

- Use supplied reference images for character identity and visual style, not as vague inspiration.
- Keep character designs stable across every shot and camera angle.
- Match the target's cinematic 3D Roblox look: expressive Roblox-proportioned characters, detailed environments, deliberate cinematic framing, atmospheric but readable lighting, natural body language, and clear facial acting.
- Avoid flat generic gameplay captures, primitive placeholder sets, stiff poses, excessive close-ups, random camera cuts, muddy darkness, and inconsistent materials.
- Reuse approved character/environment assets where possible. Do not replace assets without checking impact on continuity.
- If the current Blender renderer cannot ingest the image references directly, document that limitation and use the available reference-analysis/style-brief path; do not pretend this guarantees pixel-perfect matching.

### 6. Use the existing repository pipeline

Read the current README and implementation before changing the workflow. The established path is:

`story_generator.py` → `story.json` → `storyboard.py` → `storyboard.json` → `production.py` → voice timing / shot plan / audio timeline / character manifest → contact-sheet gate → Blender render → FFmpeg assembly → quality control.

Key artifacts include:
- `story.json`
- `storyboard.json`
- `shot_plan.json`
- `audio_timeline.json`
- `voice_timing.json`
- `character_manifest.json`
- `contact_sheet.jpg`
- `final_short.mp4`
- `quality_report.json`

Use existing functions and contracts. Do not create a parallel renderer or replace the current pipeline without a demonstrated need. Keep GitHub Actions as the heavy rendering environment; do not require Blender on the user's Android phone.

### 7. Review before final render

- Run the project's tests and a dry-run when code or story-generation logic changes.
- Run the contact-sheet gate before expensive full rendering.
- Inspect every representative frame for identity drift, framing, staging, prop readability, lighting, continuity, and whether the intended clue is actually visible.
- A contact sheet cannot verify motion, lip-sync, timing, voice quality, or audio mix. Review the actual MP4 and listen to the audio when available.
- Check that narration is present for the intended majority of runtime, dialogue is synchronized, pauses are intentional, music does not overpower speech, and SFX support visible events.
- Verify technical output with the existing QC report and ffprobe.
- If quality fails, identify the exact failing shots and make targeted repairs. Do not rewrite the whole story to hide a rendering problem.

## First 8 seconds / short opening requirements

When the user asks for an opening segment:
- Treat it as part of the existing film, not a new standalone story.
- Recover the approved opening beat and its narration before writing the shot prompt.
- Preserve the original order of action and dialogue.
- Let narration begin at the intended point and remain the dominant track if requested.
- Foreshadow only established future events; map each subtle clue to its later payoff.
- Use reference images for the exact cast and visual style.
- Specify timecoded camera, action, narration, dialogue, ambience, music, and clue placement.
- Do not add a new prop, sound motif, character, location, or plot event unless it exists in the canon or the user approves it.

## GitHub Actions operation

The repository's workflow is `.github/workflows/generate-roblox-short.yml`. Read its current inputs before dispatching. Use preview/gate modes for validation and final mode only after the user approves the story and visual direction. Keep YouTube upload set to `none` unless the user explicitly requests an upload and confirms the visibility setting. Never expose secrets or ask the user to paste API keys into chat.

After a run:
- Verify the actual run conclusion.
- Download the generated artifact.
- Verify the MP4 and required sidecar files exist.
- Read the QC report and inspect the contact sheet.
- Watch/listen to the final render when possible.
- Report run status, artifact link/location, duration, resolution, QC outcome, and known visual/audio/story defects.

## Definition of done

A video is not done merely because an MP4 exists. It is ready only when:
- approved canon and dialogue are preserved;
- narration is present and correctly timed;
- foreshadowing clues are intentional and have documented payoffs;
- character references remain consistent;
- shots are readable, motivated, and continuous;
- actual motion and audio have been reviewed where possible;
- technical QC passes, with any remaining warnings disclosed;
- the user has approved the creative result before any public upload.
