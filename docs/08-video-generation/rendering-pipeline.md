# Background composition and rendering

1. Freeze a manifest of source, scene, image, audio and subtitle revisions. Check rights, approvals, dimensions, time base, storage and budget before enqueueing.
2. A worker leases the job and resolves private assets. Convert absolute cue and scene boundaries to frame indices at the agreed frame rate. Round absolute times consistently to avoid accumulating per-scene error.
3. Use fixed Remotion templates for layout, animation and transitions. Apply reduced-motion settings where selected. Keep the narration track continuous through visual cuts.
4. Stage frames or scene segments. Use FFmpeg for the agreed encoding and stream assembly. Inspect duration, audio presence, caption inclusion and representative decoded frames before publication.
5. Recheck job revision and source eligibility, publish once and expose preview, download and history. Remove scratch files after durable completion or controlled failure.

After interruption, reuse a completed segment only if every input revision matches. Otherwise regenerate from the earliest changed dependency. An encoding success alone cannot establish that the content is correct.
