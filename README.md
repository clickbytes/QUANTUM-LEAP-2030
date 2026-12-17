# QUANTUM-LEAP 2030

> **QUANTUM-LEAP 2030 is a highly speculative concept.** Related initiatives already exist, including [BOINC](https://boinc.berkeley.edu/) and [Science United](https://scienceunited.org/).
>
> What if much of the knowledge, time and computing power needed to address humanity's hardest problems was already within reach, but scattered across millions of people? **Instead of centralising science, what if we connected independent researchers and helped each other finish what we started?**

![Sam Beckett and Al Calavicci introduce a shared research network.](assets/mission.png)

QUANTUM-LEAP imagines an open research network where anyone could follow scientific projects, contribute spare computing power, propose research directions, or establish an independent lab. You could work alone, collaborate with others, and ask for help with the parts of your research you cannot complete by yourself.

*This is a fictional illustrated walkthrough and a proposed system, not a live service. No software runs from this README. All research results, timings, budgets and rewards shown here are examples. No discovery, income or financial return is claimed.*

## ACT I — What if we worked together?

### 1. A small lab has 10,000 stars to check before morning

![Sam wonders whether a planet is hiding in the data.](assets/sam.png)

Sky Survey Lab is looking for planets. Its researchers divide the brightness measurements of 10,000 stars into 100 batches, each covering 100 stars. Their machines can handle 60 batches before morning. They offer 40 to the exchange, at one research credit per verified batch. Their spending limit is 50 credits; the maximum payout for this order is 40.

![Sky Survey Lab runs 60 batches locally. The exchange routes 28 to a partner lab and 12 to your browser. Results return to Sky Survey Lab.](assets/network.png)

**Could your computer help with the rest?**

The exchange is a shared job board that matches approved research requests with people and labs that have opted in. Every lab retains its own projects, machines and rules. Only the data and instructions approved for a particular request leave the lab.

### 2. Choose something that matters to you

![Four example research missions covering planets, asteroids, mathematics and particle physics.](assets/missions.png)

Different research missions could unlock different opportunities. Some involve accessible computational tasks; others require specialist expertise, new observations or laboratory facilities.

| Example mission | What you could investigate | What progress could enable |
| --- | --- | --- |
| **Another Earth** | Repeating dips in stellar brightness | Better candidates for follow-up and understanding planetary systems |
| **Sky Watch** | Moving objects and orbital uncertainty | Improved planetary-defence observations and risk assessment |
| **The Unsolved** | Bounded mathematical tests, counterexamples and proofs | New mathematical methods and tools |
| **Inside Matter** | Predictions of specified physical models | Better constraints on theories and new questions |
| **Energy & Materials** | Comparison of material properties and storage models | Safer, more effective and accessible energy technologies |
| **Lifeline** | Public, approved health-research datasets and diagnostic evaluation | Better evidence for future medical research |
| **Blue Horizon** | Water, environmental and climate-model scenarios | Better understanding of risks and adaptation options |

These are proposed mission areas, not active research programmes. A flagged signal is not a confirmed discovery, a finite Collatz test is not a proof, and a simulation does not establish a physical theory. Health or other sensitive research would need appropriate specialist, ethical and safety oversight; it is outside the first worker pilot.

A mission could include opportunities to contribute, prerequisites, open questions, expected resources, how results will be evaluated, and what other research it might help. You can follow a mission without contributing, donate resources voluntarily, or accept a clearly defined paid-in-credits request.

### 3. Your computer checks the stars while you work

![Al suggests checking stars in the next tab while you finish your report.](assets/al.png)

You are writing a report. You open Another Earth, set a **10% CPU target**, allow **512 MB of working data**, and keep the **GPU off**. You can pause, stop or adjust the pace at any time.

![The Another Earth tab shows Sky Survey Lab, batch AE-042, 78 of 100 stars checked, one signal flagged and estimated resource use.](assets/console.png)

The proposed worker requests an approved batch, executes the versioned check and returns results with the job, data and method identifiers. An unfinished batch may be reassigned without paying twice for the same accepted work.

Star 78 in batch AE-042 gets a little dimmer on days 2, 5 and 8.

![Simulated brightness drops from about 100% to 99% three times in ten days.](assets/test.png)

![Sam wonders what will happen on day eleven.](assets/clue.png)

A second computer repeats the calculation. The researchers can check other explanations, such as noise, measurement faults or eclipsing stars, and look for additional observations.

![Al explains why two computers agreeing on the numbers does not confirm a planet.](assets/check.png)

**Verifying a computation is not the same as validating a scientific conclusion.** Independent methods, control data, new observations and expert review may be needed. Correct results that find nothing still count.

In this fictional one-hour session, your computer returned 12 batches covering 1,200 stars. Ten are verified, two remain pending, and you earned 10 credits. No planet has been confirmed.

![Contributor report with ten verified batches, two pending and one signal awaiting review.](assets/report.png)

The partner lab completed the other 28 batches. Sky Survey Lab has paid 38 credits, reserved two for pending checks and has ten uncommitted credits left.

![Lab budget of 50 credits. 38 paid, 2 reserved and 10 available. The lab can spend at most 40 on this order.](assets/budget.png)

<details>
<summary>Can I contribute through a browser or dedicate an entire machine?</summary>

Both are proposed options. The browser worker would use approved calculations and user-controlled resource targets. A future native background worker could run during idle time, on a schedule or on dedicated machines, with compatible CPU/GPU workloads. It would always be opt-in, visible and interruptible. Resource use, heat, electricity and network transfers matter.

Browser settings are approximate: a tab cannot guarantee a fixed share of the entire computer or a system-wide RAM limit, and a browser can [suspend or discard a background tab](https://developer.chrome.com/docs/web-platform/page-lifecycle-api). The illustrated resource settings and performance are not measurements or guarantees.

</details>

## ACT II — Everyone can have a lab

### 4. Start your own lab

You do not need to be a university or large institution to create a research workspace. You might be a student, an independent researcher, a small team or someone with a question that has never been answered.

[PULSE — Research Studio](https://github.com/clickbytes/PULSE) is an independently developed concept for a local-first, extensible research IDE.

![PULSE user-provided concept mockup: a research workspace showing projects, a claim linked to supporting and challenging evidence, and a research timeline. Synthetic example, not a running production service.](assets/pulse-research-studio.webp)

*PULSE concept screenshot: synthetic SEED research data; not a screenshot of an implemented QUANTUM-LEAP integration.*

Create a lab for yourself or invite other people. Add existing projects or start with an empty research question. Record hypotheses, claims, experiments, data, findings, revisions and decisions. Trace a claim back to the evidence that supports or challenges it.

Extensions could add domain-specific visualisations, simulations, dataset viewers, mathematical tools, AI-agent adapters, compute workers and exchange integrations. PULSE's research debugger is the central workspace; code editing and terminals support research rather than replace scientific reasoning.

A lab can remain **private and offline**, invite named collaborators, or choose exactly which research fragments to publish. Public participation should never require surrendering the rest of the lab.

### 5. Follow the science

You discover a public research mission that interests you. Instead of repeatedly checking whether anything has changed, you subscribe.

You might follow an entire project, a particular research track, a question, a claim, a class of observations or a topic such as battery materials. You can receive a new finding, challenge, revision or opportunity to contribute.

![A scoped research exchange: private and public workspaces can publish selected research fragments, follow permitted events and request specific work without exposing their full lab.](assets/research-network.svg)

The proposed public directory would provide discoverability and access-controlled event feeds. In PULSE, [LINKZ](https://github.com/clickbytes/LINKZ) could match permitted findings to relevant research questions, explain the connection and propose follow-up checks. You decide whether to investigate, reject or adopt a result. A correction or withdrawal should flag affected references for reassessment rather than erase history.

A subscription grants notifications about permitted information, not access to a private lab or permission to automatically change its conclusions.

### 6. Ask for help with more than a calculation

Some projects need computing power. Others need a new perspective, a reproducible check or expertise that the lab does not have.

| Request | Example |
| --- | --- |
| **Compute** | Run these approved calculations. |
| **Verify** | Independently reproduce a reported result. |
| **Review** | Examine the model, assumptions or methodology. |
| **Question** | Help answer an unresolved scientific question. |
| **Claim** | Test a precise, evidence-linked claim. |
| **Direction** | Propose the next informative investigation. |
| **Research track** | Investigate an alternative hypothesis or a bounded branch. |
| **Collaboration** | Join a longer research effort with agreed responsibilities. |

A **Research Work Package** defines the exact scope of the request, permitted context, frozen data and method versions, required deliverables, verification criteria, time or resource limits, attribution and any reserved reward. It can be offered to people, participating labs or approved AI agents.

For instance, you might ask an outside researcher to investigate whether the three-day pattern survives two different ways of handling noisy data, rather than asking them to access your entire project.

A research track is not necessarily a Git branch. It is an alternative path through the research questions, claims and experiments. The lab can review and merge the new evidence, investigate it independently, or decide not to adopt it.

## ACT III — Mine knowledge

### 7. What if we mined knowledge instead?

![Illustrated conversation: Al on the left tells Sam about Bitcoin; their discussion turns to using computing power and good ideas to mine knowledge.](assets/research-mining-chat.svg)

<details>
<summary>Read the dialogue</summary>

**Al:** Sam, in 2026, people use computers to mine virtual money, like Bitcoin.

*Sam looks confused.*

**Sam:** What's Bitcoin?

**Al:** Never mind, Sam. It's a long story. The point is, millions of computers are out there, doing calculations day and night.

**Sam:** Couldn't they use some of that computing power to solve scientific problems?

**Al:** That's exactly what I'm getting at! Instead of mining virtual money, they could mine knowledge.

**Sam:** And what if somebody doesn't have a powerful computer, but has a really good idea?

**Al:** Well, if that idea points a thousand computers in the right direction, it might be worth more than all those computers put together.

**Sam:** Now that's a future I'd like to see, Al.

</details>

### Research Mining

| Contribution | What could earn a reward |
| --- | --- |
| **Compute** | Completing a verified research job. |
| **Guide** | Providing a testable direction that demonstrably improves a research process or its scientific value. |
| **Discover** | Providing new, useful evidence that passes agreed review criteria. |
| **Verify** | Independently reproducing, challenging or disproving a claim. |

You would not need to own the fastest computer. You might be the person who finds the right question, catches a broken assumption or suggests a more efficient experiment.

### 8. Sometimes we need a direction, not another computer

A researcher may have spent months investigating a question without knowing which direction to pursue next. More compute is not always the answer.

**Research Compass** is a proposed workflow for sharing a bounded research context and inviting alternative directions.

You could publish the relevant prior work, testable hypotheses, claims with supporting and challenging evidence, experiments already attempted, negative results, unresolved questions and available resources. Other researchers could propose a missing variable, alternative explanation, new experiment, cheaper check or reason to stop.

![Research Compass: a blocked question can branch into multiple competing test plans, which are compared and independently assessed before a research decision.](assets/research-compass.svg)

A proposed direction must be testable; its evidence and assumptions must be explicit. The lab reviews it, agrees on a comparison and authorises only the work it chooses. After a controlled test, the lab can continue, change direction, conclude, or return an inconclusive result.

Sky Survey Lab might publish a separate challenge: can someone identify promising signals faster without losing detection accuracy? You propose a cheaper screening method before expensive analysis. The lab compares the methods on agreed validation data, counts total cost and checks reproducibility. If the agreed target is met, you could qualify for a separately budgeted research bonus.

Neither an untested idea nor agreement with the lab's preferred hypothesis guarantees a reward. A rigorous negative result or a well-founded decision to abandon an unproductive path may be equally valuable.

### 9. What could your research unlock?

A small result may help many other projects: a validated data-processing method could improve several surveys, a more reliable measurement could refine multiple models, or a counterexample could prevent costly follow-up on an invalid assumption.

This is **Research Leverage**: the potential for a result to open, improve, redirect or close other investigations. These relationships should be expressed as hypotheses or scoped, evidence-linked dependencies, not promises of future discoveries.

Different missions have different difficulty, potential impact, costs, risks, urgency, feasibility and verification needs. A finite computation and an open foundational question are not comparable simply because one is more difficult.

Rather than a global leaderboard declaring which science is worth more, we propose a **multidimensional research profile**. It describes the specific work package or direction, the people assessing it, supporting reasons, uncertainty, and what further research might be unlocked. Participants and labs choose according to their own priorities; funders define reward criteria before work starts.

The illustrative difficulty levels run from D1 (run an existing bounded check) to D5 (an open research question). Difficulty is not value, and no global numerical score determines scientific truth or payouts.

### 10. Finish what you started

**The purpose of research credits is to help people finish the research they have already devoted themselves to.**

A researcher or an independent lab may have invested months or years in a promising project, only to run out of time, expertise or computing capacity before reaching a conclusion. By contributing to other research, they could earn credits and use them to request the remaining calculations, independent checks or specialist assistance their own project needs.

Remember your ten verified star-survey batches? Tomorrow you could use the ten credits earned to request up to ten outside checks at the same example rate. Sky Survey Lab could volunteer its computers this time.

Research credits are proposed accounting units for exchanging services, not cryptocurrency, cash or guaranteed income. A paid job reserves its maximum payout; accepted work is paid once, unused reservations are released, and research bounties have separately funded budgets. Volunteer opportunities, sponsor allocations or community research grants could help newcomers who have no credits. Reward and verification policies need to be tested before deployment.

The goal is not to accumulate credits for their own sake. Completion means reaching a defensible conclusion, including a negative result or a justified decision to stop. The network cannot guarantee that a problem is solvable or that resources will be available.

**You don't have to be the person who discovers the answer. You might be the person who points everyone towards the right question.**

## ACT IV — Make it possible

### 11. Independent projects, shared opportunity

| Project | Proposed responsibility |
| --- | --- |
| **QUANTUM-LEAP** | Public research discovery, optional collaboration, scoped work exchange, verification settlement and credit accounting. |
| **[PULSE](https://github.com/clickbytes/PULSE)** | An independently developed extensible research IDE: local laboratories, evidence graphs, data, research decisions, agents and execution requests. |
| **[LINKZ](https://github.com/clickbytes/LINKZ)** | Independently developed knowledge-exchange research: typed, evidence-linked subscriptions, cross-project proposals and reviewed changes; planned as a capability within PULSE. |
| **[LAMB](https://github.com/clickbytes/LAMB)** | Independently researched language and typed operations; a possible future, optional tool for specifying and executing research workflows. |

No lab should have to install every project or use a particular language to participate. PULSE could operate offline without QUANTUM-LEAP. The network could be accessible through a web client or documented interfaces without PULSE. LAMB and LINKZ remain separately developed and must not become mandatory prerequisites for a first worker.

For PULSE, the desktop workspace on Windows and Linux remains the first target. A future web/PWA client could support public research browsing, lightweight interactions and approved work; Android could offer subscriptions, reviews, notifications and remote lab supervision. Dedicated workers could run separately on opted-in machines. A full mobile research IDE, unattended browser execution and deployment on every platform are not promised.

### 12. Could we actually build it?

1. Begin with a local synthetic research workflow and a small public mission catalogue; preserve the distinction between computation and scientific assessment.
2. Build a minimal job exchange and approved browser worker for bounded tasks on public or synthetic data, with explicit opt-in and resource targets.
3. Add a test credit ledger, reservation and verification rules, provenance, dispute handling and duplicate-payment protection.
4. Pilot scoped public subscriptions, researcher work packages and independently evaluated Research Compass proposals.
5. Explore optional PULSE exchange adapters, LINKZ event matching, native workers, web/mobile access and applicable LAMB experiments only after the underlying contracts and safety checks work.

The first prototype would measure accepted work per time and energy, accuracy compared with reference data, verification overhead, reproducibility, user control and the cost of obtaining a useful research direction. Arbitrary remote commands, sensitive data and high-risk workloads are outside the first pilot.

**Project status:** this repository contains a concept walkthrough, visual mockups and a proposed architecture, not an implemented public research network, live credit economy, working PULSE integration or verified scientific result.

For the detailed proposed interfaces, contribution lifecycle, profiles, consent, knowledge governance and MVP acceptance criteria, read [Research Network — design and boundaries](docs/RESEARCH_NETWORK.md).

---

*An unofficial fan concept inspired by Quantum Leap. The mission, research scenarios and new Sam and Al dialogue in this walkthrough are fictional; the project is not affiliated with the television series.*

## One last request from Al

![Al asks for help finding his best friend.](assets/final.png)

Dr. Sam Beckett never returned home.

He spent his leaps helping people he had never met. What if, this time, a few strangers could help him?

## Help Sam get home

![Sam looks down a country road toward the lights of his family home.](assets/home.png)
