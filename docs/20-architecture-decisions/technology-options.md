# Technology decision workbook

All entries are proposed. Benefits and trade-offs are design hypotheses for ResearchMate. Alternatives are evaluation candidates. No current pricing, platform entitlement, compatibility, licence clearance, quota or version has been verified. Before adoption, inspect primary documentation, prototype a representative task and record the outcome in an [architecture decision](../templates/architecture-decision-template.md).

| Candidate | Purpose and integration responsibility | Potential advantage | Trade-off or uncertainty | Alternative |
| --- | --- | --- | --- | --- |
| React.js | Compose workspace, reader and editors | Reusable views | State coordination across tabs | Vue |
| TypeScript | Type client and server contracts | Shared field definitions | Runtime validation still required | JavaScript with runtime schemas |
| Vite | Build the proposed client | Small project configuration surface | Build and runtime differences need checks | Webpack |
| Tailwind CSS | Apply common spacing and responsive rules | Consistent design tokens | Dense markup | CSS Modules |
| shadcn/ui | Adapt component patterns for forms and dialogs | Local control of interaction styling | Accessibility and updates need ownership | Custom accessible primitives |
| React Router | Bind project and reader routes | Restorable navigation | Stale resource links | Framework routing |
| TanStack Query | Manage request state and invalidation | Centralized refresh policies | Private cache separation requires care | Explicit fetch state |
| Axios | Wrap browser HTTP calls | One place for request policies | Additional dependency and interceptor complexity | Fetch API |
| Node.js | Run API and dispatch adapters | Shared language with client | Heavy workloads need worker isolation | Python application server |
| Express.js | Compose REST routes and middleware | Explicit request pipeline | Validation conventions need definition | Fastify |
| REST APIs | Connect client and services | Inspectable resource contracts | Polling can increase traffic | RPC or event streams |
| MongoDB | Persist project and workflow metadata | Flexible evolving records | Relationships require careful checks | PostgreSQL |
| Mongoose | Define proposed validation and repository boundaries | Consistent model vocabulary | Mapping and migration overhead | Native database driver |
| Python | Coordinate extraction, retrieval and analysis | One processing environment | Additional runtime lifecycle | Separate managed processing |
| FastAPI | Expose private AI operations | Typed request boundaries | Service overhead and timeouts | In-process workers |
| Gemini API | Candidate for scoped drafting | Potential reuse across text tasks | External data and usage terms unresolved | Approved alternative model or manual drafting |
| LangChain | Coordinate optional retrieval steps | Potential reuse of adapters | Can obscure intermediate evidence | Explicit pipeline |
| Sentence Transformers | Encode passages and queries | Control over model selection | Memory, licensing and calibration work | Approved embedding endpoint |
| FAISS | Search versioned vector partitions | Local control of rebuilds | Access filtering and durability need design | Pinecone candidate or exact search |
| PyMuPDF | Extract page blocks and coordinates | Potential for precise page mapping | Layout and licensing review | pdfplumber |
| Pydantic | Check AI service payload structure | Consistent validation rules | No semantic support guarantee | JSON Schema validation |
| OpenAlex | Candidate topic search adapter | Potential broad discovery input | Coverage and permissions unknown | Semantic Scholar |
| Semantic Scholar | Candidate seed-paper adapter | Potential related candidates | Ordering may need explanation | Topic overlap |
| Crossref | Candidate identifier reconciliation | Potential metadata confirmation | Record conflicts require review | Publisher metadata |
| arXiv | Candidate preprint search | Potential version context | Edition duplication risk | Other approved repositories |
| Remotion | Compose approved scenes | Reusable layout components | Rendering environment overhead | Frame templates with FFmpeg |
| FFmpeg | Encode and inspect audio and video | Explicit media pipeline | Codec choice and deployment complexity | Managed encoder |
| Text-to-Speech service | Synthesize approved narration | Repeatable scene regeneration | Voice rights and timing uncertainty | Authorized recorded narration |
| AI visual generation service | Produce illustrative assets | Potential for scene-specific imagery | Fidelity and provenance risks | Reviewed original diagrams |
| Redis | Support pending job delivery | Separate broker workload | Additional persistence and operations | Database-backed queue |
| BullMQ | Coordinate worker leases and retries | Shared task conventions | Duplicate effects require controls | Explicit durable dispatcher |
| PptxGenJS | Create editable presentations | Programmatic slide layout | Needs cross-reader checking | python-pptx |
| Citation.js | Format reviewed citation records | Separate metadata from style | Style fixtures still needed | CSL processor |
| python-docx | Produce editable review documents | Supports a document-oriented export path | Layout differences between readers | ODT generation |
| ReportLab | Lay out comparison reports | Explicit page control | Wide tables need pagination | HTML print layout |
| Vitest | Exercise TypeScript units and views | Shared frontend tooling | Requires realistic browser checks separately | Jest |
| Supertest | Exercise API routes and sessions | Request-level fixtures | Limited browser coverage | HTTP contract client |
| Pytest | Test extraction and retrieval | Reusable corpus fixtures | Model variability needs controls | unittest |
| Playwright | Test browser workflows | Cross-screen user journeys | Browser setup and timing cost | Manual browser scripts |
| Postman | Review proposed REST exchanges | Readable manual examples | Collections may drift or leak secrets | Redacted HTTP request files |
| Git | Version local work | Auditable changes | Accidental staging of private data | Other approved version control |
| GitHub | Proposed remote review | Shared change history | Repository visibility and permissions | Institutional remote |
| Docker | Package isolated services | Reproducible runtime boundaries | Resource and image maintenance | Managed environments |
| GitHub Actions | Run proposed automated checks | Review-time evidence | Runner permissions and cost | Local checks or institutional CI |

## Selection order

First settle ownership, supported runtime and Windows constraints. Then evaluate a cleared PDF, one verifiable answer and a short narrated scene. Prefer an explicit adapter when a framework obscures which text crossed a trust boundary. Keep alternatives open until the evidence is recorded in the [decision log](../../DECISIONS.md).
