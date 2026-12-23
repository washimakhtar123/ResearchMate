# Proposed frontend architecture

Organize routes by sign-in, project list, project workspace, reader, comparison, review editor and media history. Route parameters identify intended resources. Server checks decide access. A shared project context would show the active source set and distinguish a saved record from a readable paper.

## Client state
React Router would manage navigation. TanStack Query would key remote data by active account, project, resource and revision. Clear private caches on sign-out and account change. Keep unsaved edits, scene selections and form errors local. Reject stale save acknowledgements and present revision conflicts explicitly.

## Interaction example
When a citation is selected, request a fresh document grant, navigate to the physical page and expose a textual section label. Preserve the question and scroll position. If access was withdrawn, remove stale excerpts and explain the broken reference. Use accessible primitives with keyboard focus recovery, announced job updates and a nonvisual alternative to every diagram.
