# Flagship educational video workflow

ResearchMate would produce an explanatory lesson from a research topic or PDF. Existing videos are outside the input contract. For a topic, present a source shortlist and confirm permitted evidence before drafting. For a paper, retain page references throughout. Pause when the evidence is inadequate.

## Proposed controls
Choose a supported language, target duration, presentation style and narration voice, pace and pronunciation guidance. Validate the combination against the selected services before reserving usage. Offer alternatives explicitly if a control is unavailable. Extended multilingual support stays outside the initial scope.

| Step | Activity | Responsible component | Checkpoint |
| --- | --- | --- | --- |
| 1 | Topic or PDF input | Application | Validate one input and save settings |
| 2 | Research content understanding | AI processor | Resolve eligible topic material or extract PDF evidence |
| 3 | Concept extraction | AI processor and reader | Confirm definitions, prerequisites and boundaries |
| 4 | Script generation | Text model adapter | Draft narration with evidence and review flags |
| 5 | Storyboard creation | Planner | Order learning objectives and visual beats |
| 6 | Scene planning | Timeline planner | Assign durations, transitions and asset requirements |
| 7 | Visual and diagram generation | Visual adapter or diagram builder | Inspect illustrations, labels and rights |
| 8 | AI voice narration | Speech adapter | Create measured audio clips |
| 9 | Subtitle generation | Caption processor | Align and review spoken text |
| 10 | Animation and transitions | Composition layer | Schedule layers and captions on the scene timeline |
| 11 | Background video rendering | Queue and isolated worker | Compose frames, encode streams and inspect result |
| 12 | Preview | Authorized player | Review fidelity, pacing, captions and accessibility |
| 13 | Download | Application backend | Recheck ownership and serve the approved revision |
| 14 | Video history | Workspace | Retain settings, stage, failures and available output links |

A text model can propose a script or scene description. Rendering is a separate media production task. See [Figure 13](../14-diagrams/13-video-pipeline.md) and the [job lifecycle](../04-architecture/background-job-architecture.md).
