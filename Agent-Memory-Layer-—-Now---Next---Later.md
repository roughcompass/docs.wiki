# Agent Memory Layer — Now / Next / Later
 
**Status:** Draft v0.1
**Companion to:** [10-Sprint Program](10-sprint-program.md)
 
Horizons are defined by what becomes true, not by dates. Sprint mappings are indicative.
 
---
 
## The three horizons
 
| | **NOW** | **NEXT** | **LATER** |
|---|---|---|---|
| **In one line** | Memory answers questions engineers ask | Memory answers questions agents ask, and does work | Memory is how the organisation knows things |
| **Who it serves** | Engineers, directly | Agents, and through them engineers | The wider bank |
| **Indicative** | Sprints 1–5 (~10 weeks) | Sprints 6–10 (~10 weeks) | Beyond the 100 days |
| **The bet being tested** | Is enough knowledge derivable from code to be worth the machinery? | Does agent-reachable memory actually reduce human intervention? | Does this become infrastructure, or stay a tool? |
| **Fails if** | Derivability is low and ownership data is unusable | Curation cost exceeds hours returned | Nobody owns it once the program ends |
 
---
 
## NOW — derived, reachable, trusted
 
**What becomes true:** an engineer can ask a question about any onboarded service and get a fast, cited, policy-filtered answer derived from code — and can see exactly where it came from.
 
### Knowledge acquisition
- Derivation from code, CI, infrastructure-as-code, CODEOWNERS, build manifests, architecture decision records
- SCA and vendor advisory feeds mirrored, never copied — they stay authoritative at source
- **Nothing from prose.** No wiki, no tickets, no chat
### Persistence and trust
- Postgres with pgvector, object store, no second datastore
- Fact memory bitemporal from day one; connection memory as an edge table
- Trust levels **Verified** and **Owned** only
### Retrieval and delivery
- **CLI first** — serves engineers now, becomes the agent path later without MCP
- Slack/Teams bot as the zero-install wrapper
- Multi-signal retrieval, access-control filter applied before ranking, eight-item cap, attribution on every item
- **p95 under 2 seconds.** If it is not faster than opening Slack, the product and the instrument fail together
### Learning
- **Deliberately none.** The only loop is gap clustering: the system reports what it failed to know, ranked by blocked time
### Governance
- Common envelope on every record — scope, provenance, classification, trust, confidence, version
- Decision trace reconstructable by a compliance reviewer with no engineering help
- Append-only audit log; retrieval-time access control
- A written compliance position on the sampled-audit posture
### Applied
- Onboarding to unfamiliar repositories
- Ownership, dependency, and "how does this work" questions
### Measurement
- Tier 2 census live across the **entire** organisation, including teams that will not onboard for months
- Stepped-wedge crossover order randomised and pre-registered before any data is seen
- Headline: knowledge-gap rate, rework ratio
### Explicit non-goals
Prose ingestion · agent integration · any learning loop · procedure memory · canon at scale · a graph database
 
### Gate to NEXT
Derivability proven · compliance position in writing · surface beating the "faster than Slack" bar with real weekly usage · self-service onboarding running with zero core-team hours
 
---
 
## NEXT — owned, learning, acting
 
**What becomes true:** agents call memory as a tool. Knowledge that code cannot express is authored and attested by named owners. Memory stops answering questions and starts doing work — triaging vulnerabilities and executing patch playbooks.
 
### Knowledge acquisition
- **Canon** authored across the 400, driven by ranked gap clusters rather than guesswork — including remediation definitions, SLA bands, and exception paths
- Prose corroboration from Confluence and tickets, but only to back or contradict Verified facts. Never served alone
- Event memory mined from outcomes: merged PRs joined to the gaps that preceded them, patch results, what broke and what fixed it
### Persistence and trust
- **Corroborated** tier live with 5% sampled audit
- Versioned artifact store for procedures — git-shaped, because procedures are code-shaped
- Strict draft-versus-published separation for canon, so an in-progress edit can never reach a consumer
### Retrieval and delivery
- **Agent-callable** — via MCP if available, as a shell tool if not. This is where the autonomy story starts
- Editor extension, if the feasibility check allowed it
- Ranking learned from telemetry: what was returned, opened, copied, followed by a resolving commit
### Learning
- Telemetry feeding ranking
- **Cluster decay tracking** — did the canon entry actually reduce its gap cluster? If not, the wrong thing was written, or written where retrieval cannot find it
- Procedure mining with held-out replay; promotion on a delta against the incumbent and the lower bound of the confidence interval
### Governance
- Quarterly attestation cycle; entries unattested for two quarters demoted automatically
- Exception and risk-acceptance paths wired to canon
- Proven deletion, tested live
### Applied
- **Fleet-scale vulnerability impact analysis** — affected repos, transitive paths, owners, blast radius, prior-attempt history
- **Patch procedure memory** and one real remediation campaign, measured to deployed-and-verified
- Stretch: one narrow change class from advisory to deployed under a single fleet-wide approval
### Measurement
- Full stepped-wedge analysis with confidence intervals
- Dual MTTR — to merge, and to deployed-and-verified
- Net engineering hours returned, tracked from the sprint curation load begins
- Quarterly sampled touchpoint study
### Explicit non-goals
Unattended deployment · the 8,000-engineer audience · automated promotion without a human for anything high-risk
 
### Gate to LATER
A campaign completed with measurably fewer interventions and zero attributable incidents · net hours returned clearly positive · an owned, staffed operating model that survives without re-funding
 
---
 
## LATER — infrastructure
 
**What becomes true:** memory is a dependency other teams build on rather than a tool they visit. This horizon is deliberately less specified — most of it should be decided with evidence that does not exist yet.
 
### Candidate directions, in rough priority order
 
**Deepen autonomy before widening audience.** The constraints deferred the agent story by a full horizon. Extending intent-to-deployed autonomy across more change classes is worth more than adding readers.
 
**Agent-boundary measurement.** Turns-to-PR, stall taxonomy, autonomous completion rate, per-task randomisation. All of it becomes available the moment gateway or client access exists — and the schema is already built to accept it.
 
**Richer applied outcomes.** Incident and change context · architecture drift detection · fleet migration beyond patches · change-risk prediction.
 
**Wider audience.** The 8,000 application engineers. Requires multi-tenant hardening, a published-snapshot read path, consumer rate limiting, and a curation model that does not bottleneck on 400 people. **Do not start this until curation is demonstrably self-sustaining.**
 
**Automated promotion.** Removing the human gate for low-risk knowledge classes, once the attestation record justifies it.
 
**Preference memory** beyond a stub, and cross-organisation canon federation.
 
### External unlocks — not build tasks
 
These gate LATER and are decided outside the team:
 
| Unlock | Gates |
|---|---|
| Model gateway access | Agent-boundary measurement, per-task randomisation |
| MCP adoption or client distribution rights | Deeper agent integration, session attribution |
| Compliance appetite for reduced gates | Automated promotion |
| Whether the 8,000 are ever in scope | The entire audience-expansion branch |
 
Track these as dependencies with named owners. None of them will resolve because the engineering team wants them to.
 
---
 
## What would change the roadmap
 
| Signal | Implication |
|---|---|
| Derivability under 25% | Code is not a sufficient source. Canon must carry far more, which changes team shape and the whole NOW horizon |
| `merge → deployed` dominates the remediation clock | Deployment throughput is the constraint. Remediation MTTR will not move; keep the intervention case, drop the MTTR promise |
| Confidently-wrong rate above 8% | Freeze diffusion entirely. Precision before reach — trust lost here does not come back |
| Gap clusters not decaying after curation | The loop is not closing. Diagnose retrieval before authoring more content |
| Net hours returned negative at the end of NEXT | Derive more, curate less. Do not scale a curation model that costs more than it returns |
| Revert or change-failure rate rising with adoption | Speed is being borrowed against quality. Halt and diagnose before continuing |
 
---
 
## The one-sentence version
 
**NOW** makes knowledge derivable and reachable by people; **NEXT** makes it owned, learning, and reachable by agents doing real work; **LATER** decides whether it becomes infrastructure — and that decision should be made with evidence rather than ambition.
 
