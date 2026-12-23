# Proposed video production service

A production job binds a source snapshot, approved script, storyboard revision and settings. The AI layer proposes content. A visual adapter or diagram builder creates approved assets. A speech adapter produces audio. A timing step derives captions. Remotion is proposed for frame composition and FFmpeg for encoding and media inspection.

## Isolation and capacity
Run composition and encoding on a queue separate from document analysis. Lease work only when a slot and scratch-space allowance are available. Use an isolated working directory per attempt, fixed composition templates and a restricted asset list. Model output may select supported scene elements but must never supply executable rendering instructions.

## Publication
Inspect streams, duration, caption timing and scene coverage, then submit the manifest for a final source and ownership check. A private artifact reference becomes visible only after a successful state transition. An interrupted worker can reuse approved inputs if their revisions match. See the [production stages](../08-video-generation/video-generation-overview.md).
