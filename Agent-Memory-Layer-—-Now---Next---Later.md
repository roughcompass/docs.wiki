**Status:** Draft v0.2
**Companion to:** [10-Sprint Program](10-sprint-program.md)
 
This roadmap is organized by what becomes true at the end of each phase, not by dates. The sprint numbers are indicative. Terms of art are defined in the companion document's key-terms table; the short version: an **agent** is an AI assistant that can take actions, not just answer questions, and the **memory system** is a shared, governed store of organizational knowledge that both people and agents can query.
 
---
 
## The three horizons
 
| | **NOW** | **NEXT** | **LATER** |
|---|---|---|---|
| **In one line** | Memory answers questions engineers ask | Memory answers questions agents ask, and does work | Memory is how the organization knows and learns things |
| **Who it serves** | Engineers, directly | Agents, and through them engineers | The wider bank |
| **Indicative timing** | Sprints 1–5 (~10 weeks) | Sprints 6–10 (~10 weeks) | Beyond the 100 days |
| **The open question** | Is our ownership data trustworthy enough to build on — and what share of real questions can knowledge derived from code actually cover? | What share of the moments where agents need a human are knowledge problems, and does fixing them save more than the upkeep costs? | Does this become infrastructure, or stay a tool? |
| **Fails if** | Ownership data cannot be trusted or repaired | Upkeep costs more than the hours it saves | Nobody owns it once the program ends |
 
---
 
## NOW — derived, reachable, trusted
 
**What becomes true:** an engineer can ask a question about any onboarded service and get a fast, cited answer derived from code, filtered by access policy, with a clear trail back to where it came from.
 
**Build on what exists.** Generating a service catalog from code is well-established industry practice — tools like Backstage and Sourcegraph settled that years ago. Sprint 1 audits what already runs in our estate and plugs it in as a trusted source rather than rebuilding it. The work that is genuinely new here: a trust model for knowledge that has no official system of record, access control applied at the moment of retrieval that holds up in a regulated environment, audit-grade traceability from security advisory to fleet state, and delivery in a form agents will later be able to use.
 
### Where knowledge comes from
- Derived automatically from code, CI configuration, infrastructure-as-code, CODEOWNERS files, build manifests, and architecture decision records
- Security advisory feeds are mirrored, never copied — they remain the authority
- **Nothing from documents.** No wiki, no tickets, no chat. Not yet
### Where it lives, and why it can be trusted
- One standard database (Postgres) with a search extension, plus file storage. No specialized second database
- Every fact carries two dates: when it was true, and when we learned it — so "what did we believe in March" is answerable
- Only two trust levels exist yet: **Verified** (machine-checkable from code) and **Owned** (a named person vouches for it)
### How it reaches people
- **A command-line tool first.** It serves engineers today, and any agent that can run shell commands can call it later
- A Slack/Teams bot as the zero-install option
- At most eight results per question, every one naming its source; access control applied before ranking, not after
- **95% of queries answered in under 2 seconds.** If the tool is not faster than opening Slack, the product and the measurement fail together
### Learning
- **Deliberately none in this phase.** The only feedback loop is gap tracking: the system reports what it failed to know, ranked by how much time the gaps cost
### Governance
- Every record carries the same envelope: whose it is, where it came from, how sensitive it is, its trust level, confidence, and version
- Any answer can be reconstructed by a compliance reviewer without help from engineering
- An append-only audit log; access checked at the moment of retrieval
- A written position from risk and compliance on the spot-check oversight model
### Applied to
- Onboarding to unfamiliar repositories
- Ownership, dependency, and "how does this work" questions
### Measurement
- Delivery and code-review data collected for the **entire** organization from day one, including teams that will not onboard for months
- The rollout order is randomized and registered in writing before any results exist, turning the rollout itself into a controlled experiment
- **The knowledge-overlap measurement is a sizing exercise, not a pass-fail test:** what fraction of real questions can derived knowledge answer here? The result sets the split between automated derivation and human-written content, and the team shape for NEXT
- Headline numbers: the knowledge-gap rate, and rework on code changes
### Not in this phase
Importing documents · agent integration · any learning loop · playbooks · the shared glossary at scale · a specialized graph database
 
### The gate to NEXT
Ownership data proven trustworthy · the knowledge-overlap share measured and the derivation-versus-canon mix decided · the compliance position in writing · the tool beating the "faster than Slack" bar with real weekly usage · teams able to onboard themselves with zero core-team hours
 
---
 
## NEXT — owned, learning, acting
 
**What becomes true:** agents call memory as a tool. Knowledge that code cannot express is written and maintained by named owners. Memory stops just answering questions and starts doing work — triaging security advisories and running patch playbooks.
 
### Where knowledge comes from
- **Canon** — the company glossary of agreed definitions and standards — written across the whole organization, with topics chosen from the ranked gap list rather than by guesswork. This includes the remediation definitions: severity levels, deadlines, what "fixed" means, and the exception process
- Documents (the wiki, tickets) are now read — but only to confirm or contradict facts already known from code. Nothing from a document is ever served on its own
- Event memory is mined from outcomes: merged changes joined to the knowledge gaps that preceded them, patch results, what broke, and what fixed it
### Where it lives, and why it can be trusted
- The third trust level, **Corroborated**, goes live with 5% spot-check auditing
- Playbooks are stored like code: versioned, diffed, owned, and reversible
- A strict wall between draft and published glossary entries, so a half-finished edit can never reach a reader
### How it reaches agents
- **The tool becomes agent-callable** — through MCP if it is available by then, as a shell command if not. This is where the autonomy story starts
- An editor extension, if the feasibility check allowed it
- Ranking now learns from usage: results that get opened, copied, and followed by a resolving change rise; ignored results fall
### Learning
- Usage data feeds ranking
- **Gap-cluster decay is tracked:** did the glossary entry written last sprint actually shrink the gap it targeted? If not, the wrong thing was written, or it was written where search cannot find it
- Playbooks are mined from successful patches and validated on repositories that were held out of the mining. Promotion requires beating the current version, judged conservatively
### Governance
- Quarterly re-confirmation by every glossary owner; entries unconfirmed for two quarters are automatically demoted
- The exception and risk-acceptance paths are wired to the glossary definitions
- Deletion proven end to end, tested live
### Applied to
- **Fleet-wide vulnerability impact analysis:** given an advisory, every affected repository, its owner, the blast radius, and the history of previous attempts
- **Patch playbooks**, and one real remediation campaign measured all the way to deployed-and-verified
- Stretch goal: one narrow class of change taken from advisory to deployed under a single fleet-wide human approval, instead of one approval per repository
### Measurement
- The full experiment analysis, with confidence ranges
- Remediation time reported two ways: to code-merge (the part knowledge can influence) and to deployed-and-verified (the part that counts for regulators)
- Net engineering hours returned — hours saved minus hours spent on upkeep — tracked from the sprint where content-writing begins
- A quarterly interview study for what telemetry cannot see
### Known limitations, stated up front
- **The experiment yields effect sizes, not explanations.** Without session data, it says reliably whether rework and cycle time moved, and only weakly why. Report it that way rather than inventing a causal story that was never measured
- **Substitution is a named risk, not a footnote.** Closing a knowledge gap can move human effort downstream — more confident output, more review — rather than remove it. Rework and review rounds on onboarded teams are the explicit test
- **A perfect memory an agent never queries returns nothing.** Every agent call is logged from the first day of integration, so "the agent never asked" is distinguishable from "it asked and we missed" — the fixes are completely different
### Not in this phase
Unattended deployment · the 8,000-engineer audience · automated promotion of anything high-risk without a human
 
### The gate to LATER
A remediation campaign completed with measurably fewer human handoffs and zero attributable incidents · net hours returned clearly positive · an owned, staffed operating model that survives without being re-funded
 
---
 
## LATER — infrastructure
 
**What becomes true:** memory is a dependency other teams build on rather than a tool they visit — and it becomes the loop through which the organization learns, not just the system. In NEXT, the system improves: ranking gets better, gaps shrink, playbooks accumulate. In LATER, the organization improves through it: a lesson from one team's failure becomes a fleet-wide playbook, a correction retires a wrong belief permanently instead of being re-answered every month, and accumulated judgment is inherited by new joiners rather than re-derived from scratch. This horizon is deliberately less specified — most of it should be decided with evidence that does not exist yet.
 
### Candidate directions, in rough priority order
 
**Deepen autonomy before widening the audience.** The constraints pushed the agent story back a full horizon, so the unfinished work is depth, not reach. Extending intent-to-deployed autonomy across more classes of change is worth more than adding readers.
 
**Agent-boundary measurement.** How many human turns each agent task takes, why agents stall, and true per-task experiments — all of it becomes available the moment gateway or client access exists, and the database schemas are already built to accept it.
 
**Richer applied outcomes.** Incident and change context · detecting architectural drift · fleet migrations beyond patches · predicting the risk of a change before it ships.
 
**The wider audience.** The 8,000 application engineers. This requires multi-tenant hardening, a read path built for that scale, and a content model that does not bottleneck on 400 people. **Do not start this until content upkeep is demonstrably self-sustaining.**
 
**Automated promotion.** Removing the human approval step for low-risk knowledge classes, once the track record justifies it.
 
**Preference memory** beyond a placeholder, and sharing glossaries across organizations.
 
### What success looks like — the migration learning curve
 
Fleet migration is LATER's anchor success criterion, because it is the one outcome that exercises every kind of memory at once: connection memory for blast radius and sequencing, fact memory for current versions, playbooks for the code changes, event memory for what broke in earlier waves, and the glossary for the definition of done and the exception path. Any weak layer gets exposed. The Sprint 9 patch campaign is the simplest case — no breaking changes; a real migration is the general one.
 
**The criterion is a slope, not an event.** Completing one migration proves capability — banks do that every year through sheer effort. Organizational learning is proven by migrations getting cheaper:
 
- **Within a campaign:** engineer hours and human handoffs per repository, first wave versus final wave. Playbooks mined from the early waves must measurably cut the cost of the later ones
- **Across campaigns:** the next migration of the same kind costs less per repository than the last one, because the knowledge survived and was reused rather than rebuilt
- **Calendar time** compressed against the last comparable migration done without memory
- **Approvals** at the fleet level per wave, not one per repository
- **The guardrails hold:** incident and rollback rates no worse than business-as-usual change
**One dependency:** the across-campaign comparison needs the cost of the last comparable migration as a baseline, and that has to be captured before LATER begins — while the data and the people who ran it are still available. It lands in the Sprint 10 decision pack, not in LATER itself.
 
### External unlocks — dependencies, not build tasks
 
These gate LATER, and none of them are decided by the engineering team:
 
| Unlock | What it gates |
|---|---|
| Model gateway access | Agent-boundary measurement, per-task experiments |
| MCP adoption, or the right to ship an internal client | Deeper agent integration, session-level attribution |
| Compliance appetite for fewer approval gates | Automated promotion |
| Whether the 8,000 are ever in scope | The entire audience-expansion branch |
 
Track these as dependencies with named owners chasing them from NOW. None of them will resolve just because the engineering team wants them to.
 
---
 
## What would change this roadmap
 
| Signal | What it means |
|---|---|
| Ownership accuracy under 60% and not repairable | **Stop.** Nothing can be vouched for against bad ownership data — both derived facts and the glossary depend on it. Fixing ownership becomes the project |
| Knowledge-overlap share comes in low (roughly 30% or under) | **A fork, not a stop.** Hand-written content becomes the product and upkeep the main cost — reshape the team and timeline before NEXT |
| Deployment dominates the remediation clock | The bottleneck is release capacity, not knowledge. Remediation time will not move; keep the fewer-handoffs case, drop the time promise |
| Confidently-wrong rate above 8% | Freeze the rollout entirely. Accuracy before reach — trust lost here does not come back |
| Gap clusters not shrinking after content is written | The learning loop is not closing. Diagnose search before writing more content |
| Agents integrate but rarely call the tool | An integration and prompting problem, not a search problem. Fix the call sites before touching ranking |
| Rework or review rounds rise as gaps close | Substitution: the human effort moved downstream instead of going away. Re-examine what memory is teaching agents to attempt |
| Net hours returned negative at the end of NEXT | Derive more, hand-write less. Do not scale an upkeep model that costs more than it saves |
| Reverts or failed changes rise with adoption | Speed is being borrowed against quality. Stop and diagnose before continuing |
 
---
 
## The one-sentence version
 
**NOW** makes knowledge derivable from code and reachable by people. **NEXT** makes it owned, learning, and reachable by agents doing real work. **LATER** decides whether it becomes the infrastructure through which the organization itself learns — and that decision should be made with evidence, not ambition.
 
