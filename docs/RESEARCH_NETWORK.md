# Research Network — design and boundaries

**Status:** proposed design, 2026-12-17. This document elaborates the public [QUANTUM-LEAP walkthrough](../README.md); it is not an implemented protocol, a deployment commitment, a funding offer or a scientific result. PULSE, LINKZ and LAMB are independently maintained projects with their own milestones.

## 1. Why the network exists

The network helps people continue and finish research by exchanging bounded computational, analytical and intellectual contributions. A participant may work alone or collaborate, learn from public research and request help with a bottleneck. A lab is a research workspace, not a credential, institutional endorsement or claim of scientific authority.

The system should make it easier to reach a defensible conclusion, including an independently supported negative result or justified stopping decision. It does not imply that all research can or should continue, that findings have equal value, or that a reward can be guaranteed. A model or human suggestion can be useful without being true until tested.

### Roles and participation

| Role | Permitted contribution |
| --- | --- |
| Reader / follower | Browse public missions, questions and published evidence; subscribe to permitted updates. |
| Volunteer | Contribute approved compute, data analysis or other work without requiring rewards. |
| Independent researcher | Create a lab; publish selected context; propose directions, findings or questions. |
| Collaborating lab | Share a limited workspace or work package, request help, and assess results under its own governance. |
| Worker / executor | Execute an authorised task under a versioned method, resource budget and runtime policy. |
| Reviewer | Independently assess evidence, method, reproducibility or attribution; disclose conflicts. |
| Sponsor / funder | Allocate a disclosed, bounded credit or research-bounty budget with review criteria. |

These are roles, not different classes of scientific truth. A person or group can hold several. Network membership does not imply permission to access private data, peer review accreditation or an institutional affiliation.

## 2. Boundaries between independent products

| Owner | Owns | Does not own |
| --- | --- | --- |
| QUANTUM-LEAP | Public directory, scoped discovery and event interface, work requests/settlement, request visibility, optional credits and verification receipts. | Private research notebooks, all lab data, definitive assessments of scientific claims, or proprietary language execution. |
| [PULSE](https://github.com/clickbytes/PULSE) | Local-first research workspace, project/claim revisions, evidence graph, agent/compute requests, review decisions, plugin host. | A mandatory cloud, universal reward system, or unreviewed changes to researchers' conclusions. |
| [LINKZ](https://github.com/clickbytes/LINKZ) | Scoped typed knowledge-exchange concepts, matching proposals, provenance, retraction and reviewed propagation, planned as a capability in PULSE. | The network's credit ledger, scientific authority, or automatic acceptance of a public claim. |
| [LAMB](https://github.com/clickbytes/LAMB) | Independent research into typed language/operation representation; possible optional analysis or execution adapter. | A mandatory runtime or assertion of performance superiority. |

The evidence system of record remains with the owning lab. A public exchange can expose only the permitted metadata, immutable publication or work-package snapshot. External clients need not use PULSE. Private/offline PULSE is a valid standalone product. LINKZ's current synthetic demonstrator and LAMB's language hypotheses are not pre-existing live integrations. Cross-project contracts must be reviewed by those projects before being adopted.

## 3. Lab, project and research records

A lab selects a private/offline, invited-collaborator or public-publication policy. Projects may impose narrower permissions. "Public lab" means chosen publications are public, not that every file, prompt or credential becomes visible.

Proposed interoperable entities (not a prescribed database schema):

| Entity | Minimum useful context |
| --- | --- |
| Lab / Project | Stable identifiers, ownership, participants, policy, scope, permitted contact/request methods. |
| Mission / Research Track | Goal, field, question, scope, known constraints, parent/alternative tracks, expected close conditions. |
| Question | What is unknown, why it matters, what evidence could answer it. |
| Hypothesis / Claim Revision | Exact testable statement, scope, assumptions, author, criterion, prior revisions, supporting and challenging evidence. |
| Experiment / Run | Declared protocol and version, inputs, code and environment, measurements, attempt identity, limitations. |
| Finding / Assessment | Observation and uncertainty, method, evidence roots, independent review, disposition and reason. |
| Artifact / Publication | Version, digest, provenance, permission/licence, citations, disclosed content, availability. |
| Work Package | Scope, frozen input versions, budget, deliverable, evaluation protocol, authorisation and attribution rules. |
| Subscription / Event | Exact selector, access scope, permitted fields, version, delivery identity and action choices. |
| Reward Reservation / Receipt | Payer, package, cap, status, accepted contribution, reviewer decision, transfer idempotency key. |

An observation is not the same as a claim about it. Claims, revisions and assessments must be separately recorded; corrections and withdrawals keep historical context. Preserve common evidence roots so shared datasets or repeated code are not mistaken for independent replications. A subscriber's local assessment is separate from the source lab's assessment.

The proposed dependency graph relates research tracks, claims, experiments and evidence through typed edges (tests, supports, challenges, depends-on, potentially-enables, supersedes). Edges include author, evidence, uncertainty, source revision and review state. An impact relationship is a forecast or hypothesis until supported; it is not proof that another investigation will succeed.

## 4. Public directory and subscriptions

A mission page should explain its scientific objective in plain language, why it is interesting, the problem it could help address, what progress could open, current status, actual work available, prerequisites, evidence requirements, resource cost, and risks or limitations. Curated examples in the walkthrough are placeholders, not actual open calls for studies.

Public research may be discoverable without installing an IDE; read-only browsability does not confer write authority. Public directory search and filtering should support topics, work type, availability, prerequisites, difficulty, and independently reviewed impact attributes. No universal research leaderboard.

A participant could subscribe to a lab's permitted public feed, a project, track, question, claim revision, topic, or notification type (new finding, challenge, revision, withdrawal, work offer). Preserve source identity and version. Deliver only permitted event metadata; recheck access when opening the source. No automatic import of all files or agent transcripts.

A PULSE LINKZ adapter could consume selected public events and make local, evidence-linked matching proposals. The user sees the source, exact revision, why a match was suggested, limitations and the chosen action: dismiss, defer, request verification, or assess for local adoption. Do not silently propagate truth. A source correction or withdrawal produces a review flag, not deletion or an unapproved local rewrite. Support disabling subscriptions, limiting event rates, avoiding duplicate and cyclic forwarding, and explicitly marking unavailable or stale sources.

## 5. Research Work Package

A bounded research request can target a computation, review, question, exact claim, verification, methodology, research direction, alternative track, or longer collaboration milestone. A track may be a branch in the evidence/hypothesis graph irrespective of the Git layout.

Required package elements:

- Identity and authorisation: lab, project, stable package ID, owner, creation time, permissions, permitted executors, chosen collaboration mode.
- Context snapshot: research objective, exact claim/question/track revisions, necessary prior work and evidence links, data and method versions/digests, dependencies, exclusions and assumptions. Distinguish shared/public data from specifically granted access.
- Work definition: output format, bounded method/tool choices or delegated decisions, resource and time ceilings, safety constraints, permitted side effects.
- Validation: preregistered success/failure/inconclusive criteria, comparator and data, verification method, reviewer roles, uncertainty and known limitations.
- Settlement: volunteer or paid request; payout cap and separate review cost if applicable; attribution, intellectual-property and licence conditions, dispute/cancellation and correction rules.

Lifecycle: draft → authorised/published → accepted/leased → running → submitted → independently reviewed → accepted, rejected, inconclusive, or disputed. Paused, revoked, cancelled, failed and stale states remain distinct. Validate access and scope on execution; reconcile retries through stable request/attempt identity. Review the submitted evidence and proposed changes before adopting them into the owner lab. A worker cannot publish on behalf of the lab without delegated authority.

A request for a branch should define an achievable milestone and output, not "solve this entire scientific field." If contributors choose to fork public material independently, they retain the license constraints and attribution; they may propose changes without assuming a right to merge.

## 6. Research Compass: selecting the next informative step

This is a research-direction workflow, not an algorithm for determining truth. It is most useful when a lab has context and competing views but lacks a clear next test.

1. Publish a scoped research context: objective, documented prior art and reading limits, established evidence, explicitly labelled hypotheses/claims/counterclaims, known gaps, completed experiments, failed routes, uncertainties, and resources/constraints.
2. Invite competing proposals from people or approved agents. Each specifies a mechanism or explanation, rationale, testable consequence, what could falsify it, comparison baseline, expected cost, what it may resolve and alternative interpretations.
3. Review eligibility, novelty where relevant, conflicts, ethical/safety constraints and feasibility. Accept ideas for investigation, not as conclusions.
4. Choose a bounded discriminating test; preserve the protocol, inputs, thresholds and budgets before execution. Prefer cheap informative checks before expensive experiments if appropriate; do not ignore exploratory research simply because it has no immediate application.
5. Collect and independently assess evidence, including negative/inconclusive results, reproducibility, uncertainty, trade-offs and omitted costs.
6. Make a reviewed decision: continue (including narrowing), redirect, stop, or record the result as inconclusive. Link the decision to evidence and record any justified correction. A new direction becomes another work package or an independent investigation.

### Illustrative direction challenge

A star-survey lab spends an example 100 compute-hours on expensive candidate checks. A contributor proposes a screening method. A fair pilot counts screening, follow-up, and verification cost, compares detection sensitivity and false-positive performance on held-out validation data, and checks reproducibility. If total cost falls to 50 hours without violating the preregistered accuracy criteria, the measured improvement for that benchmark is 50 hours. These figures are fictional, and do not imply that savings generalise to other data. A separately reserved direction bounty could reward the demonstrated improvement, including the contribution of independent reviewers.

## 7. Research profiles, difficulty and potential leverage

**Do not compute a universal score that ranks the worth of scientific fields or sets payouts.**

A profile concerns a particular work package or proposed direction, not the worth of a person or discipline. Dimensions are separately assessed with reasons, date/version, assessor, evidence, range/uncertainty, disagreements and unknown fields. Users choose filters and compare similar evidence; profiles do not establish truth or determine resource allocation alone.

| Dimension | Example evidence |
| --- | --- |
| Difficulty / prerequisites | Skills, tool requirements, problem openness, method/verification demands and need for specialist facilities. |
| Resource cost | Estimated CPU/GPU-hours, memory, storage, energy, data/access, person-hours and lab/validation expense. |
| Feasibility | Availability of data, compute, staff, methods, controls and permissions, with uncertainty. |
| Potential impact | Specific beneficiaries or downstream decisions and explicit assumptions; short- versus long-term. |
| Research leverage | Named dependent questions/projects that could be opened, improved, redirected or closed, with supporting dependency evidence. |
| Urgency / timing | Demonstrated deadline, relevance of observations, time-sensitive needs; not popularity. |
| Evidence gap | Existing work, meaningful uncertainty and what evidence is missing. |
| Verifiability | Proposed falsification/validation method, comparator, independence, limitations and review feasibility. |
| Risk / ethics | Safety, privacy, licensing, downstream misuse and appropriate oversight. |

Illustrative difficulty bands: D1 ready-to-run bounded calculation; D2 reproduce/analyse data with an established method; D3 design/validate a method; D4 complex research requiring specialised investigation; D5 open question lacking a demonstrated solution path. A single mission may contain all five; unknown difficulty is valid. Record workload and human/domain expertise separately. Difficulty is not value, and easy corrections can have large leverage.

Budgets and choices are local: a lab or sponsor may publish explicit criteria and compare eligible proposals within its challenge, including disagreements and uncertainty. Avoid centralising research priorities or rewarding popularity, volume, claims of novelty without evidence, or a particular scientific outcome. Use negative results, foundational curiosity, and longer-horizon research as legitimate contributions.

### Research track: QUANTUM, the way home

The walkthrough's personal mission asks whether any physics could bring Sam home. It is a fictional motive over real questions: models of closed timelike curves, limits on signalling with entanglement, and spacetime solutions with their requirements. No time-travel method is claimed or expected. Each direction needs a stated failure condition, and a documented closed route is a valid result. It follows the same work-package, review and attribution rules as any other track.

### Robotics

A proposed mission on how robots see, touch and move with less power. Its first question: **can one sensor deliver colour and depth in full sunlight?**

This is not a new idea. Ouster announced [REV8, a lidar with native colour](https://ouster.com/insights/blog/introducing-rev8-os-family), in May 2026 ([TechCrunch](https://techcrunch.com/2026/05/04/ousters-new-color-lidar-is-coming-to-replace-cameras/) reports SPAD detectors for both), and research has shown [a megapixel SPAD sensor giving colour and depth](https://pmc.ncbi.nlm.nih.gov/articles/PMC12608571/). The open work proposed here is independent evaluation: simulate photon counts under sunlight within eye-safe laser power, compare against a calibrated camera plus lidar pair, and state thresholds before running. A negative answer is a valid result. No simulation or data for this mission exists in the repository yet.

## 8. Credits and reward integrity

Credits are proposed service-accounting units for research continuity; no tradable token, monetary valuation, mining emission, cash redemption or guaranteed income. A voluntary mission can be free. Disclosed allocations, sponsor grants or prior contributions could supply initial balances; issuance and governance must be designed separately.

Before publishing a paid package, reserve the agreed maximum payout against a funded balance. Settle accepted work once against the reservation. Release unused amounts; record disputes, retries, corrections and cancellations. A standalone example of a star-survey ledger: available 10, reserved 2, paid 38, starting budget 50; maximum order payout 40. Payments for review, rework or direction/discovery bonuses need separate disclosed reservations and do not silently consume the same budget.

The walkthrough names four contribution types: Compute (approved calculations), Verify (replication, review, counterevidence), Direction (a useful methodology or next test) and Data (a documented sample). Pay only under a predeclared rule and confirmed budget; do not automatically pay based on the profile score or on confirming a favored claim. Separate credit recognition from authorship and academic merit. Attribution must allow multiple contributors and preserve prior work. Independent review, conflict disclosure, anti-duplicate checks, appeal and correction help limit gaming, collusion and irrelevant submissions.

A pilot should compare acceptance rates, false acceptances, review cost and net benefit; reward design may fail and should be revised on evidence. Cash bounties, if ever considered, require separately funded programmes and appropriate operational and jurisdictional review; they are neither necessary nor currently offered.

## 9. Client surfaces, plugins and safety boundaries

First delivery remains intentionally small. PULSE's local core should work without internet, exchange membership, LAMB or an external model account. Desktop clients on Windows/Linux own local research authoring and inspection. An optional headless worker may run approved tasks on dedicated machines. A future browser/PWA client may browse the public directory, review requests and run only compatible bounded tasks; remote access to a lab needs explicit authentication and scope. Android/mobile is a candidate for following updates, decisions, supervising permitted remote work and lightweight interaction, not guaranteed long-running computation or parity with native desktop.

Extensions add capability (viewer, simulation adapter, analysis tool, agent, worker, approved exchange adapter). Skills supply versioned instructions and expected outputs with explicit permissions. Use a shared command/model interface to prevent platform-specific authority differences. Start with trusted built-in extensions; evaluate isolation, versioning, grants and removal before executing third-party extensions or enabling public marketplaces.

Network defaults: no unexpected resource consumption; owner consent and stop/pause; minimal scoped disclosures; no arbitrary remote commands; no executable code from discovered content; versioned, vetted workloads; identity, authentication, rate limiting, integrity and revocation; no secret or entire-lab export. Sensitive personal/health data, dual-use/high-risk activities and untrusted executable submissions are outside the first prototype. Specialist and ethical review are required before expanding to fields with additional safety, privacy or legal obligations. Scientific conclusions cannot be certified by the exchange itself.

## 10. Progressive implementation and acceptance gates

| Phase | Deliverable | Acceptance gate |
| --- | --- | --- |
| A | Synthetic local research graph, directory cards and work-package fixtures | User can follow exact claim revisions, evidence, authorisation and a justified research decision. |
| B | Bounded public/synthetic compute exchange and browser worker | Explicit opt-in; targets and stop work; accepted work matches reference outputs; reassignments and retries do not duplicate results. |
| C | Test credit ledger and independent verification | No overspend/double settlement; pending state visible; review overhead and failure/dispute costs measured. |
| D | Public subscriptions and collaboration packages | No cross-boundary leak, unapproved writes or duplicate events; correction/withdrawal reaches permitted subscribers. |
| E | Research Compass and direction-bounty pilot | Alternative directions compared with predefined baselines; negative outcomes recognised; independent reviewer can reproduce and challenge assessments. |
| F | Optional cross-project adapters and broader clients | Standalone PULSE works without network; approved exchange/LINKZ/LAMB capabilities are separately validated; mobile/headless use respects same permissions and settlement rules. |

For a pilot, measure useful accepted work per time/energy, correctness, scientific-review limits, verification and transaction costs, time to reach a defensible decision, false matches, duplicate/incorrect submissions, context retention, user control, and evidence of avoided wasted work. Compare against a simple baseline. Do not claim that a network, rank, agent or language improves science without independently evaluated evidence.

No sibling repository is changed by this proposal. Its owners and agents should review any future interoperability contracts against their native design documents before implementation.
