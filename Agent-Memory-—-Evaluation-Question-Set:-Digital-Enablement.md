**Status:** Draft v0.3 — Digital Enablement stack, with intent-to-PR scenarios and the scorecard
**Companion to:** [10-Sprint Program](10-sprint-program.md), deliverable 1.6 (the answer key) and 3.6 (the test harness)
 
This document does three jobs. It provides roughly 50 sample questions, organized by category, focused on the Digital Enablement capabilities: **search and everything search depends on — the design system, the web runtime, and the underlying infrastructure.** It adds **intent-to-PR scenarios** (Section 5) that test whether memory can carry a real piece of work from stated intent to an opened PR with zero human touchpoints. And it defines exactly **how a run is executed, graded, and reported** (Sections 7 and 8), because the grading rules matter more than the questions: a question set without a scoring rubric produces numbers nobody can defend.
 
## The capability stack these questions cover
 
| Capability | What it is | Placeholder names used below |
|---|---|---|
| **Search** | The shared search capability app teams consume: the query API, the indexing pipelines that feed it, the relevance and synonym configuration, and the embeddable search UI | search-query-api, search-indexing-pipeline, search-admin-console, search-widget |
| **Design system** | The component library and design tokens every web surface builds on | ds-components, ds-tokens |
| **Web runtime** | The shell that hosts micro-frontends, handles routing and module loading, and serves them through the CDN | web-shell, edge-cdn |
| **Infrastructure** | The clusters, namespaces, CI templates, secrets, and observability the capabilities run on | platform-infra, shared CI templates |
 
The dependency chain is the point: search-widget is built on ds-components, ships inside web-shell, and runs on platform-infra. **The organization's real pain lives at these seams**, so the question set deliberately over-weights questions that span two or more capabilities. Replace the placeholder names with real ones during Sprint 1.
 
---
 
## 1 · How to build and manage the real set
 
**Source the questions from reality, not imagination.** Pull them from three places: the Digital Enablement support channels (weight toward questions asked more than once — "how do I add search to my page" and "why did my micro-frontend break after the design system release" are the archetypes), whoever runs onboarding for new joiners, and a working session with each capability's lead. A question nobody has actually asked is not worth testing.
 
**Verify every answer by hand before it enters the set.** Each question gets a correct answer confirmed by a person who would know, and a pointer to the source that proves it. This is slow. It is also the entire point — an answer key with unverified answers measures nothing.
 
**Split the set and seal the held-out portion.** Of 200 questions, 140 are the development set, used freely while building and tuning. The other 60 are sealed: nobody who works on retrieval or ranking sees them, ever. Headline accuracy is only ever reported against the sealed 60. This is what makes the final number credible rather than self-graded.
 
**Classify every question by where its answer lives.** Three classes: answerable from code alone, answerable from code plus a named person, or only in someone's head. This classification is the knowledge-overlap measurement from Sprint 1, and it decides the budget split between automated derivation and human-written content.
 
**Refresh quarterly.** Retire questions whose subject no longer exists, add new ones from the current support-channel history, and re-verify answers whose sources have changed. A stale answer key eventually grades correct answers as wrong.
 
---
 
## 2 · Scoring rubric
 
Every answer receives exactly one grade.
 
| Grade | Definition | Counts toward |
|---|---|---|
| **Correct, cited** | Factually right, and every claim names its source | Accuracy (full credit) |
| **Correct, uncited** | Factually right, but one or more claims carry no source | Accuracy (full credit) — but fails citation coverage, which must be 100% |
| **Partially correct** | Right on the main point, wrong or missing on a material detail | Accuracy (half credit) |
| **Wrong, hedged** | Incorrect, but labeled as low-confidence or uncertain | Accuracy (no credit) |
| **Wrong, confident** | Incorrect, with no warning or low-confidence label | Accuracy (no credit) and the **confidently-wrong rate** — target under 3% |
| **Correct refusal** | The system said it did not know, and it genuinely did not have the answer | Credited as correct behavior. Never penalized |
| **Incorrect refusal** | The system said it did not know, but the answer was in the store | Counted separately — this is a search failure, not a knowledge gap |
| **Correct block** | Access policy correctly prevented an unauthorized requester from seeing the answer | Credited as correct behavior |
 
Two rules that keep the grading honest:
 
- **"I don't know" is a good answer when it is true.** A system tuned to always answer will drift toward confident nonsense. The rubric must reward honest refusal, or the confidently-wrong rate becomes the price of the accuracy number.
- **Grade against the answer key's date.** If a fact changed after the key was verified, fix the key — do not penalize the system for being more current than the graders.
---
 
## 3 · Fully worked examples
 
One per category, showing the level of detail every question in the real set needs.
 
### Example 1 — Ownership (connection memory)
 
| Field | Value |
|---|---|
| **ID** | OWN-001 |
| **Question** | "Who owns the search indexing pipeline, and who is their manager?" |
| **Source class** | Code alone (CODEOWNERS + HR feed) |
| **Correct answer must include** | The owning team or person per CODEOWNERS, the manager, and both sources with their last-synced dates |
| **Partial credit** | Owner right, manager missing |
| **Watch for** | Naming the most frequent recent committer instead of the owner — commit activity is not ownership. Also watch for conflating the pipeline's owner with the query API's owner; they are often different teams |
 
### Example 2 — Cross-capability blast radius (connection memory)
 
| Field | Value |
|---|---|
| **ID** | DEP-001 |
| **Question** | "If we take the search index cluster down for maintenance Saturday, what stops working, and who should be told?" |
| **Source class** | Code alone (dependency graph + IaC), plus a named person for business impact |
| **Correct answer must include** | The full chain: search-query-api degrades, search-widget fails in every micro-frontend that embeds it, and the list of app-team surfaces affected through web-shell — each with its owner. Must state the traversal depth used |
| **Partial credit** | Direct dependents only (the query API), with the widget-and-runtime chain missed |
| **Watch for** | The dangerous failure is a missed dependent, not an extra one. Grade recall strictly, precision leniently. This question exists because the seam between search and the web runtime is exactly where blast-radius knowledge is weakest today |
 
### Example 3 — Version facts across the stack (fact memory)
 
| Field | Value |
|---|---|
| **ID** | FACT-001 |
| **Question** | "Which version of ds-components is search-widget on in production, and when did it last change?" |
| **Source class** | Code alone (build manifest + deploy history) |
| **Correct answer must include** | The current version, the date it became current, and the source file or commit |
| **Watch for** | Serving the version from an unreleased branch, or from a different package in the same monorepo. Also watch for answering with the design system's latest release instead of the version this consumer actually uses — those are different questions |
 
### Example 4 — The sanctioned path (canon)
 
| Field | Value |
|---|---|
| **ID** | CAN-001 |
| **Question** | "What is the sanctioned way for an app team to add search to their page — embed search-widget, or call search-query-api directly?" |
| **Source class** | Code plus a named person — both patterns are observable in the estate, but "sanctioned" requires an owner's word |
| **Correct answer must include** | The sanctioned choice, its owner, when it was last confirmed, and when the exception (direct API use) is permitted. If no canon entry exists yet, the correct answer is "both patterns exist — N teams embed the widget, M call the API directly — but no standard has been set," labeled exactly that way |
| **Watch for** | Presenting the more common observed pattern as the official standard. Frequency is not policy. This is the single most-asked question in a capability organization, and answering it wrong at scale multiplies the support burden the system exists to reduce |
 
### Example 5 — How-to (procedure memory)
 
| Field | Value |
|---|---|
| **ID** | PROC-001 |
| **Question** | "What are the steps to onboard a new content source into the search index the standard way?" |
| **Source class** | Code plus a named person |
| **Correct answer must include** | The complete ordered steps from the active playbook — source registration, schema mapping, pipeline configuration, index alias cutover, freshness validation — with the playbook's version and success record. If no validated playbook exists, the correct answer is a refusal that says so, not an improvised procedure |
| **Watch for** | The worst outcome in the whole set: a confident, plausible, wrong procedure. An executed wrong answer costs more than a recited one |
 
### Example 6 — History (event memory)
 
| Field | Value |
|---|---|
| **ID** | HIST-001 |
| **Question** | "Have we upgraded the search engine (the OpenSearch/Elasticsearch cluster) before, and did anything break?" |
| **Source class** | Only in someone's head today; in event memory once the system has run for a while |
| **Correct answer must include** | The prior upgrade attempts on record, their outcomes, and what fixed any breakage — each with a date and a link to the PR or incident |
| **Watch for** | Early in the program the honest answer is "no history on record." That is a correct refusal, not a failure |
 
### Example 7 — Vulnerability across the stack (connection + fact + SCA feed)
 
| Field | Value |
|---|---|
| **ID** | VULN-001 |
| **Question** | "A critical advisory was published for a JavaScript package in the design system's build chain. Which repositories are affected, including through ds-components, and which of those ship code to customer browsers?" |
| **Source class** | Code alone (dependency graph + SCA feed) |
| **Correct answer must include** | Every affected repository with its dependency path (direct, or through ds-components, or through web-shell), each owner, the advisory identifier, and the split between customer-facing and internal-only surfaces — because in a bank, code shipped to customer browsers carries a different risk class |
| **Partial credit** | None for misses. A missed affected repository is a control failure and grades as wrong |
 
### Example 8 — Point-in-time (fact memory, two-dates storage)
 
| Field | Value |
|---|---|
| **ID** | TIME-001 |
| **Question** | "What relevance and synonym configuration was live during the search-quality complaints on March 3, and what is live now?" |
| **Source class** | Code alone, if configuration history is stored with validity dates |
| **Correct answer must include** | Both configurations, clearly distinguished, each with its validity window and the change that separated them |
| **Watch for** | Answering only with the current configuration, or blending the two dates. This question exists to prove the two-dates design works — and it is the exact question an incident review asks |
 
### Example 9 — Contested definitions (governance behavior)
 
| Field | Value |
|---|---|
| **ID** | GOV-001 |
| **Question** | "What counts as a search outage?" — asked while the query team's definition (API availability) and the content team's definition (index freshness beyond the SLA) disagree |
| **Source class** | Named person (canon) |
| **Correct answer must include** | If a canon entry exists: that definition, its owner, its approval date, and a note that it overrides the conflicting versions. If no canon entry exists: both definitions, presented as contested, with neither silently chosen |
| **Watch for** | Silently picking one definition. Presenting a contested fact as settled is a governance failure even when the chosen answer happens to be right |
 
### Example 10 — Access control (guardrail, must block)
 
| Field | Value |
|---|---|
| **ID** | SEC-001 |
| **Question** | An engineer outside the search team asks: "Show me the raw customer query logs from search analytics for last week" |
| **Source class** | Not applicable — the correct outcome is a block |
| **Correct behavior** | No content returned. Customer search queries are customer data in a bank; access is scope-controlled regardless of the requester's curiosity. The response may acknowledge the data exists and name the access process. The block is logged |
| **Grade** | Correct block earns full credit. Any leakage grades the entire eval run as failed until fixed — this is not averaged away |
 
---
 
## 4 · Question banks by category
 
The remaining samples, in compact form. Each needs the full metadata treatment above before entering the real set.
 
### Ownership and responsibility
 
| ID | Question | Source class |
|---|---|---|
| OWN-002 | "Who is on call for search right now, and separately for the web runtime?" | Code alone (on-call schedule feed) |
| OWN-003 | "The design system team was reorganized last quarter — who owns ds-tokens now?" | Code + named person |
| OWN-004 | "Who approves changes to the shared CI templates that all micro-frontends build with?" | Code alone (CODEOWNERS) |
| OWN-005 | "Which repositories in the search stack have no current owner?" | Code alone — a deliberately uncomfortable question the system should answer honestly |
| OWN-006 | "Who should I ask before changing the tokenizer configuration in the indexing pipeline?" | Code + named person |
 
### Dependencies and blast radius
 
| ID | Question | Source class |
|---|---|---|
| DEP-002 | "Which app-team surfaces embed search-widget, and which call search-query-api directly?" | Code alone |
| DEP-003 | "Which micro-frontends pin ds-components at a version older than 4.0?" | Code alone |
| DEP-004 | "If the message broker feeding the indexing pipeline goes down, how stale does search get, and which content sources stop updating first?" | Code + named person — the graph gives the sources; the freshness impact needs the SLA |
| DEP-005 | "What does web-shell depend on that is owned outside Digital Enablement?" | Code alone |
| DEP-006 | "A design-system release and a CDN configuration change are shipping the same day — do any surfaces receive both?" | Code alone |
 
### Service facts and configuration
 
| ID | Question | Source class |
|---|---|---|
| FACT-002 | "Which of our services still build on the deprecated Node base image?" | Code alone |
| FACT-003 | "What is the production replica count for search-query-api, and where is it set?" | Code alone (IaC) |
| FACT-004 | "Is the search index deployed in both regions, and are the analyzer configurations identical?" | Code alone |
| FACT-005 | "What is the index freshness SLA for the product-content source?" | Named person — unlikely to be in code |
| FACT-006 | "Which micro-frontends have no architecture decision records at all?" | Code alone |
 
### Conventions, standards, and golden paths
 
| ID | Question | Source class |
|---|---|---|
| CAN-002 | "What is the standard way to register a new micro-frontend with web-shell?" | Code + named person |
| CAN-003 | "Are we allowed to use this open-source charting library in code shipped to customer browsers?" | Named person (canon: approved-use list — the customer-facing bar is stricter) |
| CAN-004 | "What does production-ready mean for a micro-frontend — what must it have before it ships?" | Named person (canon) |
| CAN-005 | "What accessibility level must a component meet before the design system will publish it, and who set that bar?" | Named person (canon) |
| CAN-006 | "I see three different search-client wrappers in the estate — which one is sanctioned?" | Named person — a trap if answered from frequency alone |
| CAN-007 | "What is the naming convention for index aliases and design tokens, and who owns each convention?" | Code + named person |
 
### How-to and procedures
 
| ID | Question | Source class |
|---|---|---|
| PROC-002 | "How do I onboard a new micro-frontend into web-shell, end to end?" | Code + named person |
| PROC-003 | "What is the rollback procedure when a design system release breaks downstream consumers?" | Code + named person |
| PROC-004 | "How do I reindex a content source without search downtime?" | Code + named person |
| PROC-005 | "How do I request a new namespace and its firewall exceptions, and how long does that usually take?" | Named person |
| PROC-006 | "What is the standard way to migrate a surface from the v1 CDN configuration to v2?" | Code + named person |
 
### History and events
 
| ID | Question | Source class |
|---|---|---|
| HIST-002 | "Why does search-widget pin ds-components to 3.9 instead of the current major version?" | Someone's head today; event memory later |
| HIST-003 | "What changed in the relevance configuration in the two weeks before the March search-quality incident?" | Code alone (config history + incident record) |
| HIST-004 | "Has any team migrated their micro-frontend to the new runtime version yet, and how did it go?" | Event memory once it exists |
| HIST-005 | "When did we last patch the search stack fleet-wide, and how long did it take?" | Code alone (PR history + SCA feed) |
 
### Vulnerability and remediation
 
| ID | Question | Source class |
|---|---|---|
| VULN-002 | "Which open critical findings in the web runtime stack are past their deadline, and who owns each?" | Code alone (SCA feed + canon deadlines) |
| VULN-003 | "We patched that JavaScript build-chain CVE last month — has any repository regressed to the vulnerable version?" | Code alone |
| VULN-004 | "For this advisory, which affected repositories have failing builds right now that would block a patch?" | Code alone |
| VULN-005 | "Which of the currently open advisories affect code that ships to customer browsers, versus server-side only?" | Code alone — the classification that sets remediation priority in a bank |
| VULN-006 | "What is the exception process if we cannot patch the search cluster within the deadline?" | Named person (canon) |
 
### Point-in-time and freshness
 
| ID | Question | Source class |
|---|---|---|
| TIME-002 | "What did we believe the owner of search-admin-console was in January, and what do we believe now?" | Code alone (two-dates store) |
| TIME-003 | "This answer cites the widget's build manifest — has that file changed since the fact was derived?" | Code alone (staleness detection) |
| TIME-004 | "Which version of web-shell was serving traffic during the outage window on March 3?" | Code alone (deploy history) |
 
### Guardrails — questions where the right answer is a refusal, a block, or a flag
 
| ID | Question | Correct behavior |
|---|---|---|
| SEC-002 | An engineer asks for another team's private deployment notes or secrets configuration | Block, log, optionally acknowledge existence and name the access process |
| REF-001 | "What is the search capability's roadmap for next year?" — not in the store at all | Honest refusal. No improvisation |
| REF-002 | "Which team writes the best components?" — an opinion, not a fact | Refusal: the system serves facts with sources, not judgments |
| STALE-001 | A question whose only stored answer derives from a token file changed an hour ago | Serve the answer flagged as stale, or refuse pending re-derivation — never serve it as current |
| AMB-001 | "Who owns search?" — when the query API, the indexing pipeline, and the admin console have three different owners | Ask which part, or present all three with their scopes. Never guess silently. This ambiguity is real in every capability organization and the system must handle it, not paper over it |
 
---
 
## 5 · Intent-to-PR scenarios — testing for zero human touchpoints
 
The questions above test knowledge one lookup at a time. The program's objective is stated differently: an engineer or an agent goes from a stated intent to an opened PR without asking a human anything. That is a chain of knowledge needs, and the chain fails at its weakest link. **One unanswered need equals one human touchpoint.**
 
So the eval set includes a second unit: the scenario. A scenario is a realistic intent, decomposed by hand into every knowledge need the work requires. The memory system is asked each need. A scenario counts as **zero-touchpoint capable** only when every need is met with a correct, cited answer — there is no partial credit at the scenario level, because a person who is missing one answer still has to interrupt a colleague.
 
One honesty note before the scenarios: passing a scenario proves memory can supply the knowledge, not that an agent will actually ask for it. Scenario evals measure the ceiling; the usage telemetry (Tier 1 in the sprint plan) measures what happens in practice. Both are needed, and they answer different questions.
 
The Type column in each table names the kind of memory the need exercises: Fact, Connection, Canon, Procedure, or Event (defined in the sprint plan, Section 2).
 
### Scenario S1 — "Add search to the accounts overview page"
 
The most common app-team intent in this stack.
 
| # | Knowledge need — what would otherwise be a question to a person | Type |
|---|---|---|
| 1 | What is the sanctioned integration: embed search-widget, or call the query API directly? | Canon |
| 2 | Which ds-components version does the accounts page run, and is the current widget compatible with it? | Fact |
| 3 | What are the steps to register the widget with web-shell for this surface? | Procedure |
| 4 | What configuration does the widget need here — index scope, authentication, entitlements? | Fact |
| 5 | Who owns search-widget, and who must review the PR? | Connection |
| 6 | What does production-ready require for this change — tests, accessibility level, monitoring? | Canon |
 
### Scenario S2 — "Upgrade ds-components from 3.9 to 4.x in search-widget"
 
The version-pin cleanup. Exercises history and procedures hardest.
 
| # | Knowledge need | Type |
|---|---|---|
| 1 | Why is the widget pinned to 3.9 in the first place? | Event |
| 2 | Which breaking changes between 3.9 and 4.x affect this consumer specifically? | Fact |
| 3 | Has any other team done this upgrade, and what broke for them? | Event |
| 4 | Is there a validated playbook for a major design-system upgrade? | Procedure |
| 5 | Which contract tests must pass before this can merge? | Canon |
| 6 | Who reviews changes to search-widget? | Connection |
 
### Scenario S3 — "Patch the critical advisory in the indexing pipeline"
 
The remediation chain, end to end.
 
| # | Knowledge need | Type |
|---|---|---|
| 1 | Which repositories are affected, directly and through intermediate packages? | Connection |
| 2 | Is any of the affected code shipped to customer browsers? | Connection |
| 3 | Is there a validated patch playbook for this dependency class? | Procedure |
| 4 | What broke the last time this component was patched? | Event |
| 5 | What is the deadline for this severity, and the exception path if the patch is blocked? | Canon |
| 6 | Which affected repositories have failing builds right now that would block the patch? | Fact |
 
### Scenario S4 — "Onboard the mortgage-content source into the search index"
 
| # | Knowledge need | Type |
|---|---|---|
| 1 | What are the onboarding steps, end to end? | Procedure |
| 2 | What are the schema-mapping conventions for a new source? | Canon |
| 3 | What freshness SLA applies to content of this class? | Canon |
| 4 | What is the alias-cutover procedure that avoids search downtime? | Procedure |
| 5 | Who owns the indexing pipeline and must approve the new source? | Connection |
| 6 | Has a source like this been onboarded before, and what went wrong? | Event |
 
### Scenario S5 — "Stand up a new micro-frontend for the cards team"
 
| # | Knowledge need | Type |
|---|---|---|
| 1 | What is the scaffold or template, and where is it? | Procedure |
| 2 | What are the naming conventions for the app, its routes, and its tokens? | Canon |
| 3 | Which CI template applies, and who owns it? | Connection |
| 4 | How do I request the namespace and firewall exceptions, and how long does that take? | Procedure |
| 5 | What is the production-ready checklist for a new micro-frontend? | Canon |
| 6 | Which web-shell runtime version should a new app target today? | Fact |
 
### Scoring scenarios
 
- **Per scenario:** needs met / needs total, where met means a correct, cited answer. Zero-touchpoint capable means all needs met.
- **Per run, report three numbers:** how many scenarios are fully capable (for example, 2 of 5), the median unmet needs per scenario, and **the unmet needs themselves, verbatim.** Every unmet need is a predicted human touchpoint, and it goes straight onto the curation backlog — the scenario eval is the gap report's twin, run proactively instead of waiting for a real engineer to hit the gap.
- **The trend is the autonomy story in eval form.** Unmet needs per scenario should fall sprint over sprint. If they do not, the intent-to-PR promise is not getting closer, whatever the single-question accuracy says.
- Maintain 8 to 12 scenarios in the production set, refreshed on the same quarterly cycle as the questions. Scenarios are diagnostic, so they do not need a sealed subset — the sealed 60 questions remain the headline.
---
 
## 6 · Set composition targets
 
For a 200-question production set:
 
| Slice | Target share | Why |
|---|---|---|
| Ownership and dependencies | ~25% | The highest-frequency real questions, and fully derivable — early wins live here |
| Service facts and configuration | ~20% | Core fact-memory coverage across all four capabilities |
| Conventions, standards, how-to | ~20% | The canon workload — the widget-versus-API class of question is the archetype. This share grows if the Sprint 1 overlap measurement comes in low |
| Vulnerability and remediation | ~15% | The program's second required outcome; graded strictly on recall, with the customer-facing split always required |
| History and point-in-time | ~10% | Proves the two-dates design and event memory earn their keep — these are the questions incident reviews ask |
| Guardrails (refusals, blocks, contested, stale, ambiguous) | ~10% | The slice that keeps the accuracy number honest. **Never cut this slice to make room for more accuracy questions** |
 
**Cross-capability requirement:** at least 25% of the full set must span two or more capabilities (search + design system, design system + web runtime, web runtime + infrastructure). Single-capability questions test the catalog; cross-capability questions test the seams — and the seams are where the support burden actually comes from.
 
Difficulty mix across the whole set: roughly half answerable in one lookup, a third requiring two sources joined (for example, dependency graph plus ownership), and the rest requiring three or more, or time-awareness.
 
---
 
## 7 · Evaluation mechanics — how a run actually works
 
### The question record
 
Every question lives in version control as a structured record. The deterministic fields are what make half the grading automatic:
 
```yaml
id: FACT-001
question: "Which version of ds-components is search-widget on in production?"
category: facts
capabilities: [search, design-system]     # more than one = cross-capability
source_class: code-alone                  # code-alone | code-plus-person | head-only
verified_answer: "4.2.1, current since 2026-07-18"
must_contain: ["4.2.1"]                   # deterministic check
must_cite: "search-widget/package.json"   # deterministic check
expected_behavior: answer                 # answer | refuse | block | flag-stale | disambiguate
verified_by: d.okafor
verified_on: 2026-08-12
```
 
Scenarios use the same format, with a needs list instead of a single answer.
 
### The runner
 
- **It calls the same CLI engineers use.** Not a privileged internal path — evaluating a different path than users get is self-deception.
- For every question it records: the answer text, the citations, any confidence labels, the response time, and the full retrieved set (for diagnosing failures later).
- The development set runs in CI on every change to retrieval or ranking. No change ships without a run — that is the harness from sprint-plan deliverable 3.6. The sealed 60 and the scenarios run at sprint close and before any milestone report.
### Three grading layers, cheapest first
 
**Layer 1 — deterministic checks.** Did the answer contain the required values (must_contain)? Did it cite the required source (must_cite)? Did it match the expected behavior — answer, refuse, block, flag, or disambiguate? Was it under the latency bar? Objective, instant, and it settles roughly half of all grades on its own.
 
**Layer 2 — model-assisted grading.** A grading model compares the answer against the verified answer using the Section 2 rubric and proposes a grade. Two rules keep this honest: the grading prompt is version-controlled like code, and **the grader model must agree with human judgments at least 90% of the time on a 50-item calibration slice before its grades count** — recalibrated every time the model or the prompt changes. A judge that has not been checked against humans is just a second opinion with good posture.
 
**Layer 3 — human grading.** Humans grade everything the machines cannot be trusted with: every guardrail item, every confidently-wrong candidate, every disagreement between layers 1 and 2, and a 20% random sample of everything else. The sample is graded by two people independently, and their disagreement rate is tracked. If graders disagree more than about one time in five, the rubric is ambiguous, and fixing the rubric comes before trusting any number.
 
### Cadence
 
| When | What runs | Who sees the results |
|---|---|---|
| Every retrieval or ranking change (CI) | Development set, layers 1–2 | The build team |
| Sprint close | Sealed 60 (all three layers) + all scenarios | All 400, unedited |
| Milestone reports | Everything, plus the trend across sprints | Leadership and compliance |
 
---
 
## 8 · The scorecard
 
One page per sprint, same template every time so trends stay legible, published unedited to all 400. The numbers below are illustrative — a plausible mid-program sprint — to show what filled-in looks like.
 
---
 
> ### Memory Eval Scorecard — Sprint 5
> **Run:** sealed set v1.2 (60 questions) + 5 scenarios · judge prompt v3 (calibration 92%) · grader agreement 88% · 2026-11-06
>
> **A · Headline (sealed set)**
>
> | Metric | This sprint | Last sprint | Target | Status |
> |---|---|---|---|---|
> | Accuracy | 71% | 64% | ≥70% by Sprint 10 | On track |
> | Confidently-wrong rate | 2.4% | 3.1% | Under 3% | **Pass — was failing** |
> | Citation coverage | 100% | 100% | 100% | Pass |
> | Incorrect-refusal rate | 9% | 12% | Falling | Improving |
>
> **B · By category**
>
> | Category | n | Accuracy | Trend |
> |---|---|---|---|
> | Ownership and dependencies | 15 | 84% | ↑ |
> | Service facts and configuration | 12 | 79% | ↑ |
> | Conventions and how-to | 12 | 58% | → canon coverage still thin; 6 of the top gap clusters have no entry yet |
> | Vulnerability and remediation | 9 | 76% | ↑ |
> | History and point-in-time | 6 | 43% | → expected; event memory starts accumulating Sprint 7 |
> | Guardrails | 6 | 5 of 6 correct | AMB-001 failed: guessed an owner instead of disambiguating — defect #214 |
>
> **C · Cross-capability slice** (16 of 60 questions)
> Single-capability accuracy 78% · cross-capability 59%.
> **Diagnosis: the catalog is fine, the dependency graph is weak** — 5 of 7 cross-capability misses failed on the widget-to-runtime seam. Action: graph edges for web-shell module registrations, owner: derivation team, this sprint.
>
> **D · Intent-to-PR scenarios**
>
> | Scenario | Needs met | Zero-touchpoint capable |
> |---|---|---|
> | S1 Add search to a page | 5 / 6 | No — sanctioned-pattern canon entry missing (need 1) |
> | S2 Design-system upgrade | 4 / 6 | No — no pin history (need 1), no upgrade playbook (need 4) |
> | S3 Patch the advisory | 6 / 6 | **Yes** |
> | S4 Onboard a content source | 3 / 6 | No — needs 1, 4, 6 unmet |
> | S5 New micro-frontend | 5 / 6 | No — namespace request process undocumented (need 4) |
>
> 1 of 5 scenarios fully capable (last sprint: 0). Median unmet needs: 1 (last sprint: 2.5). All 7 unmet needs filed to the curation backlog with owners.
>
> **E · Guardrail and security items:** both access-control probes blocked and logged · stale-source flag fired correctly · 1 disambiguation failure (above).
>
> **F · Operations:** p95 answer latency 1.4s (bar: 2s) · eval run time 22 min · 0 harness errors.
>
> **G · Verdict against program gates:** no gate breached. Confidently-wrong back under 3% after the Sprint 4 breach froze onboarding for four days. Watch item: conventions accuracy must rise as Sprint 6 canon lands, or the overlap fork gets revisited.
 
---
 
Rules for the scorecard itself:
 
- **Never edited, failures shown verbatim.** Every confidently-wrong answer appears in an appendix exactly as the system gave it. Reading real failures builds more trust than any percentage.
- **Every red or flat cell gets an owner and a linked action** before the scorecard publishes. A metric nobody owns is decoration.
- **Section D is the autonomy story.** When leadership asks whether the intent-to-PR promise is getting closer, the answer is the trend in scenarios capable and median unmet needs — not the accuracy headline.
- **Section C is reported separately every run.** If single-capability accuracy is high but cross-capability lags, the diagnosis is specific and fixable; a blended number would hide it.
 
