**Status:** Draft v0.1 — for review
**Scope:** Platform organisation (400 engineers, 200 repositories)
**Cadence:** Ten sprints of ten business days — 100 working days, roughly 20 calendar weeks
 
---
 
## Operating constraints
 
Two constraints shape this plan:
 
1. **No access to the model gateway / proxy.** Transcript-level telemetry is unavailable, so stall detection and turn counting cannot be captured centrally.
2. **No MCP at the start.** Agent-side integration is deferred to Sprint 8.
Together these remove session-level measurement and first-horizon agent autonomy. The plan is built around what remains fully controlled: the delivery surface, and everything already in git, CI, and the SCA tooling.
 
---
 
# 1 · Program frame
 
## Objective
 
Reduce the human intervention required to complete engineering work in the 400-person platform organisation, by making the organisation's unstructured and ownerless knowledge derivable, attested, auditable, and reachable — first by engineers, then by their agents.
 
## Required outcomes
 
1. **Security vulnerability and patch remediation** — faster resolution of vendor dependency findings and required service patches, with fewer human interventions per remediated repository.
2. **PR speed** — measurably faster flow on the segments memory can plausibly affect.
3. **Process efficacy** — a causally defensible measurement framework built entirely from data already controlled.
## What the constraints cost, stated plainly
 
Without MCP, memory reaches the **engineer**, not the **agent**. The engineer asks, reads, and acts. That is genuinely valuable — it is the onboarding and golden-path wedge — but it is not "the agent already knows," and the autonomy story is deferred rather than delivered.
 
**Mitigation:** build the delivery surface as a **CLI first**. A CLI serves engineers immediately, and any agent with shell access can call it as a tool. It is the single artifact that serves humans now and becomes the agent integration path later, without waiting for MCP. Everything else — editor extension, chat bot — is a wrapper over the same service.
 
Agent integration is therefore a named milestone in Sprint 8, not an aspiration.
 
## In scope
 
The 400-engineer platform organisation and its 200 repositories. Fact, connection, canon, event, and procedure memory. Governance sufficient for a regulated environment.
 
## Explicitly out of scope
 
- Rollout to the 8,000 application engineers, and therefore multi-tenant hardening and consumer read-path scaling
- Bulk ingestion of the wiki
- Any write path from outside the platform organisation
- Preference memory beyond a stub
- Unattended production deployment
- Model gateway instrumentation
---
 
# 2 · Definitions
 
## The six kinds of memory
 
| Name | Holds | Example |
|---|---|---|
| **Fact memory** | What is true now, with a validity window | "payments-api runs Spring Boot 3.2, owned by the Settlements squad" |
| **Connection memory** | Ownership, dependency, deployment relationships | "orders-api pulls log4j transitively via commons-audit; owner Dana" |
| **Canon** | Agreed definitions and standards, human-owned | "Critical severity means remediated within 15 calendar days" |
| **Event memory** | What happened, with outcomes | "The Jackson 2.17 bump broke serialisation in three services; fixed by pinning databind" |
| **Procedure memory** | Repeatable playbooks | "To remediate a transitive Maven dependency: bump the BOM, run contract tests, check the shaded jar" |
| **Preference memory** | How an individual works | Stub only in this program |
 
## The four trust levels
 
The substitute for systems of record, which do not exist for most of this knowledge.
 
| Level | Meaning | Human gate | Served in answers |
|---|---|---|---|
| **Verified** | Derived from code, CI, infrastructure-as-code, or an authoritative external feed. Re-checkable on every merge. | None | Yes |
| **Owned** | A named person attests, and re-attests quarterly | Yes, at authoring | Yes |
| **Corroborated** | Extracted from prose, backed by Verified or Owned knowledge | 5% sampled audit | Yes, marked |
| **Candidate** | Extracted or observed, backed by nothing yet | — | **No** — curators only |
 
## Measurement definitions
 
- **Knowledge gap** — a memory query returning nothing, or nothing the requester used. Measured on the owned surface.
- **Scope-blocked result** — memory held an answer but policy prevented this requester from seeing it. Counted separately from a gap; a different problem with a different fix.
- **Rework** — human-authored line changes in a branch after the initial substantive commit, and after each review round.
- **Crossover** — the sprint in which a team gains access to memory under the stepped-wedge design.
- **Remediation clock** — advisory publication in the SCA tool to deployed-and-verified. Not ticket creation, which is gameable.
- **Net engineering hours returned** — hours saved, minus hours spent deriving, curating, authoring canon, and attesting.
---
 
# 3 · The measurement model
 
## Principle: make the instrument the product
 
Stalls cannot be observed passively without the gateway. So make **declaring** a knowledge gap the fastest route to resolving it. If asking memory beats asking a colleague on speed, every gap routes voluntarily through an owned surface, and logging becomes a byproduct of a service rather than a tax on the user.
 
This makes the delivery surface's latency and ergonomics a measurement decision, not just a product one. **If it is not faster than opening Slack, both the product and the instrument fail together.** That is the acceptance bar for Sprint 3.
 
## Three tiers of data
 
### Tier 1 — the memory surface (fully owned, fully instrumented)
 
```
query_text, query_embedding
candidates_returned, top_score
scope_filtered_out           # had it; requester couldn't see it
result_opened / copied / dismissed
follow_up_query within 2 min # soft failure: results returned, none useful
repo / team / requester_team
latency_ms
```
 
Two fields carry most of the value:
 
- **`scope_filtered_out`** separates "we don't know" from "we know but you can't see it" — completely different work items. Conflating them sends curation effort at things already known.
- **`follow_up_query`** catches soft failures that a zero-result count misses entirely. Soft failures will outnumber hard misses.
### Tier 2 — git, PR, CI, deploy, SCA (census, zero instrumentation, available today)
 
- Rework via commit authorship and diff churn
- Review rounds and comment volume
- PR cycle time decomposed: open→first-review, first-review→approval, approval→merge
- Branch-creation to first commit
- Cross-repo contribution rate
- Remediation clock segments joined to the SCA feed
- Revert rate, change failure rate, incident linkage
This is the source for PR speed and remediation outcomes. Objective, complete, and requiring nobody's cooperation.
 
### Tier 3 — investigate, do not assume
 
Copilot Business/Enterprise publishes org-level metrics — active users, suggestion acceptance rate, chat interaction counts — aggregated by team, which is the granularity the stepped-wedge design needs. Note the privacy floor: team-level data is suppressed below a minimum team size, so the smallest teams may return nothing. **Confirm what the licence exposes in Sprint 1 rather than writing it off.** Same for whether an internal CLI or editor extension can be shipped to the 400.
 
### Explicitly not used
 
Commit-activity gaps, branch dwell time, and "long pause then a commit" as stall proxies. A gap is lunch, a meeting, a context switch, or a stall, and they are indistinguishable. Track as exploratory colour if desired; keep off the scorecard and out of the business case.
 
## Headline metrics
 
| Metric | Source | Definition |
|---|---|---|
| **Knowledge-gap rate** | Tier 1 | Memory queries returning nothing useful, per active engineer-week |
| **Rework ratio** | Tier 2 | Human-authored churn as a share of total, crossed-over vs not-yet-crossed-over teams |
 
**Human touchpoints** move to a **quarterly sampled structured study** — 10–15 engineers, 30 minutes each. Sampled qualitative work done well beats continuous self-report done badly, and it is the correct instrument for something that cannot be observed.
 
## Supporting metrics
 
**Memory health.** Correctness on sealed questions · **confidently-wrong rate, target under 3%** · citation coverage at 100% · staleness rate · contradiction rate · correction rate declining on stable content · scope-blocked rate.
 
**Remediation.** MTTR by severity, to merge and to deployed-and-verified · percent within SLA · analyst hours per advisory triaged · impact-analysis precision and **recall** against the SCA tool, recall weighted far more heavily because a miss is a control failure · patch rework rate · backlog burn-down · recurrence rate.
 
**Delivery flow.** All Tier 2 measures, reported as between-arm differences under the stepped wedge.
 
**Adoption.** Weekly active engineers on the memory surface · queries per active engineer · result-open rate · teams crossed over · canon attestation compliance.
 
**Guardrails — must not degrade.** Revert rate, change failure rate, incident linkage · design-review frequency, so collaboration is not quietly hollowed out · security findings introduced per PR · **net engineering hours returned**.
 
## Attribution boundary: merge for credit, production for truth
 
Attribute at merge — everything past it is dominated by release windows, change advisory cadence, and mandated approvals that memory cannot touch. But follow every change through to deployed-and-verified and carry the guardrails, because a fast PR that is subtly wrong dumps its cost in test environments and incidents, both downstream of a merge boundary.
 
**Vulnerability remediation is the exception.** A CVE is remediated when the fixed artifact is running, not when the PR merges. That is the regulatory definition and what audit tracks. Report **MTTR to merge** (the influenced segment) and **MTTR to deployed-and-verified** (the outcome that counts).
 
## Experimental design: stepped-wedge cluster randomisation
 
Per-task randomisation needs client instrumentation that is unavailable. But the diffusion plan is already a staggered rollout, so make it a real experiment.
 
**Every team eventually receives memory. The order of crossover is randomised and pre-registered. Sprints are the wedge steps.**
 
Why it fits these constraints:
 
- Randomisation unit is the team, the finest granularity Tier 2 supports
- Every team is its own control before crossover, so between-team differences cancel
- Calendar effects — freeze periods, reorgs, quarter-end — are controlled because crossovers are staggered rather than simultaneous
- Nobody is denied the capability, removing the fairness objection that kills holdback designs
- **No new instrumentation required.** Outcomes come from existing git and PR data
Analysis: mixed model, team as random effect, sprint as fixed effect. **Pre-register the crossover order and the analysis plan in Sprint 1, before any data is seen.**
 
The cost, and it is real: a stepped wedge needs pre-crossover baseline data from teams that will not onboard for months. Tier 2 collection must be switched on across the **entire platform organisation in Sprint 1**, not just the pilot team.
 
## Limits of inference — stated now, not discovered later
 
- **Effect sizes without mechanisms.** The stepped wedge says reliably *whether* rework, review rounds, and cycle time moved. Without session data it says only weakly *why*. The Sprint 10 report states this rather than back-filling a causal story that was never measured.
- **The substitution hypothesis.** Closing a knowledge gap can relocate human intervention downstream instead of removing it: an agent that proceeds confidently produces more output, and more output needs more review. Rework ratio and review rounds on crossed-over teams are the explicit test of this, not a generic guardrail.
- **Call-rate before ranking.** From the first day of agent integration (Sprint 8), instrument tool-call issuance. A memory the agent never queries produces the same outcome data as a memory that failed — and the fixes are completely different.
## Forward compatibility
 
When MCP or a client ships, richer signals return — turns-to-PR, stall taxonomy, autonomous completion, per-task randomisation. Build for that now:
 
- Keep a `stall_event` schema with `trigger` accepting `recall_miss` today and `no_tool_call` later
- Keep `agent_session_id` nullable in every table
- Version the stall taxonomy from day one
A few nullable columns now beats a migration and a broken time series at the moment the program is being judged.
 
---
 
# 4 · Scope alignment
 
## Vulnerability and patch remediation
 
The SCA tooling and vendor advisory feeds are a **genuine system of record** — structured, API-accessible, authoritative. The only one available. So memory never holds vulnerability data; it mirrors the feed and holds the connective tissue: which repos pull the component transitively, who owns each, what is deployed where, what broke last time, and the playbook for this language and framework.
 
Delivered in Sprints 2, 8, and 9.
 
## PR speed
 
Memory plausibly moves time-to-first-commit on unfamiliar code, review rounds, and cross-repo contribution rate. It does **not** move reviewer availability, approval waits, or release windows — those are not claimed. Measured as a between-arm difference under the stepped wedge, never as before-and-after.
 
## Process efficacy
 
Tier 1 from Sprint 3, Tier 2 from Sprint 1, published every sprint, unedited.
 
---
 
# 5 · Tracks
 
| Track | Owns |
|---|---|
| **Capability** | Derivation, storage, retrieval, the delivery surface, procedures |
| **Diffusion** | Spreading the practice of derived, owned, attested knowledge across the 400. Change work as much as engineering; dominant from Sprint 5 |
| **Evidence** | Tier 2 collection, the stepped-wedge design and analysis, Tier 1 telemetry, the evaluation harness, compliance engagement, the published scorecard |
 
The Evidence track is owned separately and reports independently of the build leads, because measurement done by the builders is measurement nobody believes.
 
---
 
# 6 · Rituals and diffusion
 
## Every sprint
 
- **Scorecard published unedited** to all 400, including failures and confidently-wrong examples
- **One user feedback session**; notes public
- **One risk and compliance touchpoint** — continuous engagement, not a Sprint 10 surprise
- **Sprint demo to team champions**, not to leadership
- **Hard rule:** any regression in the confidently-wrong rate halts feature work until resolved
## Weekly
 
- **Champion office hours**, one hour, open
- **Team readiness scorecards** — coverage, ownership accuracy, freshness, knowledge-gap rate. Visible to the team; cross-team comparison opt-in, because in a bank a public leaderboard reads as a compliance instrument and kills goodwill
## Quarterly, from Sprint 6
 
- **Canon attestation cycle.** Owners re-attest or the entry is demoted
## Crossover schedule (randomised, pre-registered in Sprint 1)
 
| Sprint | Teams crossed over | Cumulative |
|---|---|---|
| 3 | 1 (pilot, chosen deliberately) | 1 |
| 4 | 9 | 10 |
| 5 | 8 | 18 |
| 6 | 10 | 28 |
| 7 | 12 | 40 |
| 8 | remainder | ~48 |
 
Only the pilot is chosen deliberately. **Every subsequent crossover order is randomised**, which is what makes the analysis valid.
 
## Mechanics
 
- **A named champion per team**, trained, ~2 hours weekly, with time agreed with their line manager so it is real work rather than volunteering
- **Self-service onboarding kit** — guide, readiness checklist, plain statement of what a team gets back
- **Gap-driven diagnostics** — each team sees its own ranked knowledge gaps. The system tells them what it failed to know about their services, making it a coach rather than a scold
- **Content authorship is distributed.** The core team owns machinery, schema, and gate. Never content
---
 
# 7 · Sprint by sprint
 
## Sprint 1 · Ground truth, baselines, and experimental design
 
**Why now.** Three unknowns get sized here — whether ownership data is trustworthy enough to attest against (the only true stop condition), what share of real questions derived knowledge covers in this estate (a fork that sets the canon-versus-derivation mix), and whether the remediation bottleneck is knowledge or deployment throughput (which decides what the program can honestly promise). Each answer changes the plan; none of them can be assumed.
 
**Team selection.** 8–15 repos, engaged lead, real onboarding pain, services others depend on. Deliberately not the best-documented team.
 
### Capability
 
- **1.1** Repository inventory for the pilot team
- **1.2** Manual derivation pass — answer real questions from code, CODEOWNERS, manifests, IaC, CI config, and decision records only
### Diffusion
 
- **1.3** Working agreement with the pilot squad: what they give, what they get, for how long
### Evidence — the bulk of this sprint
 
- **1.4 Tier 2 collection live across the entire platform organisation.** All 200 repos, all ~48 teams. Rework, review rounds, cycle-time segments, cross-repo contribution, remediation segments. This is the stepped wedge's pre-crossover baseline and must start now for teams that will not onboard until Sprint 8
- **1.5 Stepped-wedge design pre-registered** — randomised crossover order, analysis plan, primary and secondary endpoints, written before any data is seen and lodged somewhere it cannot be quietly revised
- **1.6 The answer key.** 40 real questions with hand-verified answers and sources, from support-channel history, the onboarding buddy, and a session with the lead
- **1.7 Knowledge-overlap measurement.** Each of the 40 classified: answerable from code alone / code plus a named human / only from someone's head. **A sizing exercise, not a go/no-go** — deriving a catalog from code is commodity; the open question is what share of real questions it covers in this estate. The result sets the canon-versus-derivation mix, the curation budget, and the team shape
- **1.8 Ownership accuracy check** — CODEOWNERS versus reality, with commit-history fallback measured too
- **1.9 Remediation clock decomposition.** Split current MTTR into advisory→triage, triage→PR, PR→merge, merge→deployed. **If merge→deployed is 70–80% of the clock, deployment throughput is the constraint and this program will not move MTTR.** Two days against existing ticket and pipeline data
- **1.10 Tier 3 feasibility.** What the Copilot licence actually exposes, and whether an internal CLI and editor extension can be shipped to the 400. Two days. Both answers change what is possible from Sprint 8 onward
- **1.11 The three rules published:** never reported per individual, explicitly not a performance measure, guardrails reported with equal prominence
- **1.12 Existing-tooling audit.** What code-intelligence and catalog tooling already runs in the estate — service catalog, Backstage, Sourcegraph, internal code search — what it covers, and what its data quality looks like. Anything usable is read as a Verified source. Catalog construction is commodity and is not rebuilt here
### Exit criteria
 
Tier 2 flowing org-wide · crossover order randomised and pre-registered · knowledge-overlap share documented and the canon-versus-derivation mix proposed · ownership accuracy for both methods · remediation clock decomposed · Tier 3 feasibility answered · existing-tooling audit complete
 
### Stop condition
 
Ownership accuracy under 60% on both methods, and not repairable within the horizon → stop. Nothing can be attested against bad ownership data — derivation and canon both depend on it. Ownership remediation becomes the project; memory follows it.
 
Low knowledge-overlap is **not** a stop — it is a fork. At roughly 30% or under, canon becomes the product and curation the main cost centre: re-weight the plan, reshape the team, and reset sponsor expectations before Sprint 2.
 
---
 
## Sprint 2 · Repeatable derivation and the dependency spine
 
### Capability
 
- **2.1** Ingestion pipeline automating Sprint 1's manual pass. Merge-triggered plus a full re-derivation job
- **2.2** The record envelope in Postgres — scope tuple, provenance chain, classification, trust level, confidence, version, validity window, plus nullable `agent_session_id` — with a constraint test proving an insert lacking scope or provenance is rejected, not defaulted
- **2.3** Fact memory, bitemporal from day one
- **2.4** Connection memory as a Postgres edge table. No graph database at this scale
- **2.5 SCA and vendor advisory feed integration.** Same data shape as the dependency graph; build them together
### Diffusion
 
- **2.6** Derivation extended to three more teams' repos — ingestion only, no access yet, since their crossover is randomised and later
### Evidence
 
- **2.7** Abbreviated answer keys (20 questions) for the three additional teams
- **2.8** First Tier 2 baseline report published org-wide
### Exit criteria
 
~50 repos ingested · full re-derivation under 15 minutes · incremental under 60 seconds per merge · knowledge-overlap on new teams within 15 points of Sprint 1 (if not, the method is team-specific and needs rework before scaling) · **for any published advisory, every affected repo listed with owner, reconciling with the SCA tool within 5%**
 
---
 
## Sprint 3 · The delivery surface
 
**Why now.** This is where Tier 1 telemetry begins, and where the "faster than Slack" bar must be met or the whole instrument fails.
 
### Capability
 
- **3.1 CLI as the primary surface** — `mem ask`, `mem who-owns`, `mem why`. Chosen because platform engineers live in terminals, it is the cheapest to build, and **any agent with shell access can call it later without MCP**
- **3.2 Teams/Slack bot** as the zero-install path, wrapping the same service
- **3.3** Retrieval path — vector, keyword, entity match; access-control filter applied **before** ranking; eight-item cap; source and trust level on every item
- **3.4 Full Tier 1 instrumentation** — every field in Section 3, including `scope_filtered_out` and `follow_up_query`
### Diffusion
 
- **3.5** Pilot team crosses over (~20 engineers)
### Evidence
 
- **3.6** Evaluation harness in CI, scoring correctness, citation coverage, confidently-wrong rate. No retrieval change ships without a run
### Exit criteria
 
**p95 under 2 seconds from keystroke to answer on the CLI** — the "faster than Slack" bar, non-negotiable · zero unattributed items · negative access-control test passes · 50+ queries per week from the pilot team · Tier 1 telemetry flowing
 
---
 
## Sprint 4 · Auditable trust and the gap backlog
 
### Capability
 
- **4.1** Decision trace viewer — for any query identifier: what was retrieved, from where, at what trust level and confidence, and which policy filters ran
- **4.2** Staleness detection — facts whose source changed flagged within one build cycle
- **4.3** Correction surface — flag a wrong answer; corrections route to the owner or open a defect against the derivation for Verified facts
- **4.4** Append-only audit log, separately retained
- **4.5 Knowledge-gap clustering.** Normalise and embed queries that returned nothing useful; cluster; **rank by cumulative blocked time and team spread, not raw count.** This is the curation queue
### Diffusion
 
- **4.6** Nine teams cross over per the randomised schedule (10 cumulative)
### Evidence
 
- **4.7** Compliance evidence package: governance model, real trace reconstructions, audit samples
- **4.8** Remediation reasoning covered by the trace — "why is this repo affected" reconstructs in one click
### Exit criteria
 
A compliance reviewer, given only a query identifier and no engineering help, reconstructs the complete answer basis · **a written position from risk and compliance on the sampled-audit posture** · correction median turnaround under 3 business days · gap clusters ranked and feeding curation
 
### Gate
 
No written compliance position by sprint end → replan Sprints 5–10 around pre-approval gates and reset sponsor expectations immediately.
 
---
 
## Sprint 5 · Self-service onboarding
 
**Why now.** The hinge. Before it, each crossover costs core-team hours. After it, the wedge schedule runs itself.
 
### Capability
 
- **5.1** Team join flow — a team registers its repos and derivation runs without core-team involvement
- **5.2** Per-team readiness scorecard: coverage, ownership accuracy, freshness, knowledge-gap rate
- **5.3** Derivation diagnostics with a specific remediation list per repo
- **5.4 Team-facing gap report** — "here is what memory failed to know about your services last sprint, ranked"
### Diffusion
 
- **5.5** Onboarding kit and champion model, with manager-agreed time
- **5.6** Eight teams cross over (18 cumulative)
### Evidence
 
- **5.7** First stepped-wedge interim analysis on knowledge-gap rate and rework ratio
### Exit criteria
 
Three teams cross over with **zero core-team engineering hours** · median registration-to-useful-answers under 2 business days · every crossed-over team sees its scorecard and gap report
 
---
 
## Sprint 6 · Canon and the owner network
 
### Capability
 
- **6.1** Canon authoring and publishing with strict draft-versus-published separation, so an in-progress edit can never reach a consumer
- **6.2** Attestation workflow — quarterly cycle, reminders, automatic demotion after two unattested quarters
- **6.3** Tie-break behaviour: when facts conflict on a definition, canon resolves it and the trace records that it did
### Diffusion
 
- **6.4** 60–80 canon entries authored **across the 400**, driven by the ranked gap clusters rather than by guesswork
- **6.5 Remediation canon** — severity definitions, SLA bands, what "remediated" means, exception and risk-acceptance paths
- **6.6** Ten teams cross over (28 cumulative)
### Evidence
 
- **6.7** Net engineering hours returned begins tracking — curation load starts here
- **6.8** First quarterly sampled touchpoint study (10–15 structured interviews)
### Exit criteria
 
Top-20 recurring platform questions answerable from canon · 100% of entries have a named owner who has attested in writing · canon is the answer surface — measured as a drop in corresponding wiki page traffic where analytics exist, and via the quarterly interview study's "where did you look first" question where they do not. Otherwise a system has been added rather than consolidated
 
---
 
## Sprint 7 · The learning loop
 
### Capability
 
- **7.1 Event memory from outcomes, not transcripts.** Without gateway access, mine what is visible: merged PRs joined to the gap queries that preceded them, patch outcomes, what broke and what fixed it
- **7.2** Salience scoring at write time as a transparent weighted feature model, not an opaque rating
- **7.3** Tier 1 telemetry feeding ranking — what was returned, opened, copied, followed by a resolving commit
- **7.4 Cluster decay tracking.** Did the canon entry written in Sprint 6 actually reduce its gap cluster? If not, the wrong thing was written, or written where retrieval cannot find it
### Diffusion
 
- **7.5** Twelve teams cross over (40 cumulative)
### Evidence
 
- **7.6** Measurable ranking improvement attributable to telemetry
### Exit criteria
 
Ranking improvement demonstrated · **median gap cluster shows measurable decay within two sprints of its curation item shipping** — this is the proof the loop closes
 
---
 
## Sprint 8 · Remediation capability and agent integration
 
### Capability
 
- **8.1 Fleet-scale impact analysis.** Given an advisory: affected-repo set, direct and transitive paths, owners, deployment blast radius from connection memory, prior-attempt history from event memory
- **8.2** Remediation work queue with per-repo context assembled automatically
- **8.3** Exception and risk-acceptance path wired to canon definitions
- **8.4 Agent integration milestone.** The CLI is exposed as a callable tool for agent workflows — via MCP if now available, or as a shell tool if not. **This is where the autonomy story starts**, and it is a named deliverable rather than a hope. Tool-call issuance is instrumented from day one, so "the agent never asked" is distinguishable from "it asked and memory missed" — the fixes are completely different
- **8.5** If Tier 3 feasibility allowed it: editor extension ships, with `agent_session_id` populated for the first time
### Diffusion
 
- **8.6** Remaining teams cross over (~48 cumulative). Wedge complete
- **8.7** Security and vulnerability-management team brought in as first-class users
### Evidence
 
- **8.8** Impact-analysis precision and recall against the SCA tool as ground truth
- **8.9** Dual MTTR reporting established
### Exit criteria
 
**A real advisory triaged end to end, recall verified at 100% against the SCA tool**, with a documented reduction in analyst hours against the Sprint 1 baseline · agent-callable memory demonstrated in at least one real workflow · agent tool-call-rate telemetry flowing
 
---
 
## Sprint 9 · Patch procedure memory and a real campaign
 
### Capability
 
- **9.1** Pattern mining over successful remediation PRs into per-language, per-framework playbooks
- **9.2** Skill lifecycle — candidate, active, quarantined, retired — with only active procedures retrievable
- **9.3** Held-out replay validation against repos withheld from mining. Promotion gates on a **delta against the incumbent** and the **lower bound of the confidence interval**, never a point estimate
- **9.4** Automatic quarantine when a referenced tool or schema version changes
### Diffusion
 
- **9.5 One real remediation campaign across 20+ repos**, measured to deployed-and-verified
### Evidence
 
- **9.6** Full stepped-wedge analysis across knowledge-gap rate, rework ratio, review rounds, cycle-time segments, and remediation
### Stretch — explicitly a stretch
 
- **9.7** One narrow change class — dependency patches with no API surface change, contract tests passing — taken from advisory to deployed under **a single human approval covering the fleet** rather than per repo. A policy gate with evidence pre-assembled, not an unattended push
### Exit criteria
 
Campaign completed within SLA · zero attributable incidents · **human interventions per remediated repo down measurably against Sprint 1** · patch rework rate within guardrail
 
---
 
## Sprint 10 · Evidence and operating model
 
### Capability
 
- **10.1** Performance and cost work against real platform-org volume, with a per-query cost model
- **10.2** Disaster recovery, runbooks, on-call. This is now a production dependency
- **10.3** Retention and deletion proven end to end, including a live subject-access and erasure test
### Diffusion
 
- **10.4** The operating model: who owns machinery, who owns content, how a team joins, how canon is governed, the standing rhythm
- **10.5** Handover of champion network and attestation cycle to a permanent owner
### Evidence
 
- **10.6** Full-program report: stepped-wedge results with confidence intervals, all metric categories, net engineering hours returned, and the failures. **State plainly which segment moved and which did not** — if the constraint turned out to be deployment throughput, that finding is worth more than a flattering number. State the inference limit too: the wedge gives trustworthy effect sizes and only weak mechanism identification — do not back-fill a causal story that was never measured
- **10.7** Written compliance position for steady-state operation
- **10.8** Next-horizon decision pack. Given the constraints, the two most likely correct recommendations are **deepen agent integration** (the autonomy story this horizon deferred) and **deepen remediation coverage** — not expand the audience
### Exit criteria
 
An owned, staffed operating model that does not need re-funding to survive · honest numbers · a decision
 
---
 
# 8 · Gates and stop conditions
 
| Point | Condition | Action |
|---|---|---|
| End S1 | Ownership accuracy <60% both methods, not repairable | Stop. Nothing can be attested — ownership remediation becomes the project |
| End S1 | Knowledge-overlap share ~30% or under | A fork, not a stop. Canon becomes the product; re-weight plan, team, and sponsor expectations |
| End S1 | merge→deployed is 70%+ of remediation clock | Deployment throughput is the constraint. Reset the MTTR promise now; keep the knowledge case |
| End S2 | New-team knowledge-overlap >15 points below Sprint 1 | Rework the method before scaling |
| End S3 | CLI p95 above 2 seconds, or fewer than 50 queries/week from the pilot | The surface is not beating Slack. Fix before crossing over anyone else — every later crossover inherits the problem and pollutes the wedge |
| End S4 | No written compliance position | Replan S5–S10 around pre-approval gates; reset sponsor expectations |
| Continuous | Confidently-wrong rate >8% | Freeze crossovers. Fix precision before adding sources |
| Continuous | Revert or change-failure rate rising in crossed-over teams | Speed is being borrowed against quality. Halt and diagnose |
| End S7 | Gap clusters not decaying after curation | The loop is not closing. Diagnose retrieval before authoring more canon |
| End S10 | Net engineering hours returned not clearly positive | Derive more, curate less. Do not scale the curation model |
 
---
 
# 9 · Team
 
Seven people, deliberately not more. This fails from unowned sprawl far more often than from under-resourcing.
 
| Count | Role | Owns |
|---|---|---|
| 2 | **Derivation** | Repository parsing, fact and connection extraction, SCA and advisory integration |
| 2 | **Serving** | CLI and bot surfaces, retrieval, ranking, access control |
| 1 | **Evidence** | Tier 1 and Tier 2 pipelines, stepped-wedge design and analysis, the harness, the scorecard. Reports independently of the build leads |
| 1 | **Governance** | Trust model, compliance relationship, attestation cycle |
| 1 | **Product** | Answer keys, champion network, crossover logistics, decision packs |
 
Canon authoring is not a role. It is distributed across the 400, driven by the ranked gap clusters, with the core team owning only the machinery.
 
---
 
# 10 · Why this design is robust to the constraints
 
1. **The CLI serves engineers now and becomes the agent path later**, without waiting for MCP or gateway access.
2. **The stepped wedge turns the rollout already planned into a valid experiment**, using only git data that requires no new instrumentation and no permissions to negotiate.
3. **The gap cluster log is simultaneously the metric and the curation backlog**, so the system reports what it does not know rather than requiring anyone to guess.
---
 
# Appendix · Open decisions
 
Carried from the memory-type specification. None are settled; all are proposals pending sign-off.
 
| ID | Decision | Proposed default |
|---|---|---|
| D1 | Event memory decay half-life and hot retention | 14-day half-life · 90 days hot · 1 year cold |
| D2 | Org-scope fact promotion bar | 2 independent corroborations **or** 1 named human confirmation |
| D3 | Procedure promotion bar | ≥3 successes · ≥2 distinct contexts · held-out replay with no regression |
| D4 | Procedure auto-demote threshold | 2 consecutive failed executions → back to candidate |
| D5 | Graph store or edge table | Edge table on existing Postgres until ~1M edges |
| D6 | Connection traversal depth cap | Depth 2 |
| D7 | Inferred-preference decay | 60-day half-life unless reconfirmed *(deferred — preference memory is a stub in this program)* |
| D8 | Retrieval cap per query | 8 items, hard cap, unfilled slots left empty |
| D9 | Canon human gate | Mandatory, with a named owner per entry |
| D10 | Invalidated-fact audit retention | 2 years, then tombstone |
| D11 | Salience feature set and initial weights | Transparent weighted linear model; weights learned from retrieval utility |
| D12 | Source-reliability priors and per-predicate volatility | Per-source-class priors, noisy-OR combination, deduped by source lineage |
| D13 | Procedure promotion statistic | Lower bound of the confidence interval, not the point estimate |
| D14 | Where the common envelope lives | Shared envelope table keyed by `memory_id`, joined per store |
 
