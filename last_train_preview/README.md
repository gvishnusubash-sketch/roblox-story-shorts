# LAST TRAIN WITH CROWN — preview renderer

This folder contains an isolated 8-second, 9:16 Three.js visual blockout for Ren's phone-call opening.

The current scene is deliberately a neutral character-and-camera blockout. It does not invent the final location, exact dialogue, voice performance, props, or character design. Replace the temporary model and staging after the approved scene reference and exact narration are supplied.

## Render

The GitHub Actions workflow `.github/workflows/last-train-preview.yml` renders this folder with HyperFrames and FFmpeg, then uploads an MP4 and contact sheet as an Actions artifact.

The workflow is isolated from the older short generator.
