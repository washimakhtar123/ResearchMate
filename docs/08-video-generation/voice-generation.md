# Speech production and review

The speech adapter would receive only approved scene text and permitted settings. Maintain a glossary for author names, abbreviations, symbols and units. Store both the display wording and the intended pronunciation. Require an authorized voice and verify that the requested language and style are supported before dispatch.

Generate clips per scene. Record audio format, measured duration, leading silence and available timing information. Listen for omitted negatives, changed numbers, truncation and inconsistent pronunciation. A pronunciation change should require regeneration only for dependent clips, followed by fresh subtitle timing.

If a provider times out after possible acceptance, reconcile the request before spending again. If narration exceeds the target, shorten the reviewed text or agree a new duration. Avoid forcing a pace that makes technical terms unintelligible.
