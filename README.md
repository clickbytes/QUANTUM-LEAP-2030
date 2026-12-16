# QUANTUM-LEAP 2030

> **QUANTUM-LEAP 2030 is a highly speculative concept.** Similar projects already exist, including [BOINC](https://boinc.berkeley.edu/) and [Science United](https://scienceunited.org/).
>
> The idea is simple. What if we already have much of what we need to solve some of our hardest problems? The knowledge, time and computing power are spread across millions of people. **By pooling what each of us can offer, we could bring more solutions within reach.**

![Sam Beckett and Al Calavicci introduce a shared research network.](assets/mission.png)

**A small lab has 10,000 stars to check before morning. Its computers can handle 6,000. Could yours help with the rest?**

QUANTUM-LEAP imagines a network of independent labs and people who share computing power, research ideas and expertise. A lab can ask for help today and lend its spare machines tomorrow. You could contribute from a browser tab, dedicate a machine, or propose a better way to solve a problem.

*This is a fictional walkthrough of a proposed system, not a live service. No software runs from this page. The measurements, timings, deadlines and research credits are illustrative; no real discovery or financial return is claimed.*

## 1. The lab asks for help

![Sam wonders whether a planet is hiding in the data.](assets/sam.png)

Sky Survey Lab is looking for planets. Its researchers want to check whether any stars dim at regular intervals. They divide the work into **100 small jobs**, called batches. Each one contains brightness measurements for 100 stars.

The lab keeps 60 batches on its own computers and offers the remaining 40 to the network. It has a budget of **50 research credits** and offers **one credit per verified batch**, with a maximum payout of 40 credits for this order.

![Sky Survey Lab runs 60 batches locally. The exchange routes 28 to a partner lab and 12 to your browser. Results return to Sky Survey Lab.](assets/network.png)

The **exchange** is a shared job board that matches requests with people and labs that have opted in. Every lab keeps control of its own machines, projects and rules. A lab can work offline and connect only when it wants to share or request work. Only the data and instructions approved for a particular job leave the lab.

A request tells participants what will be computed, what data and resources are needed, how results will be checked and what the reward is. Labs could also publish clearly labelled volunteer jobs with no reward.

## 2. You open a tab and choose a mission

![Four research missions covering planets, asteroids, mathematics and particle physics.](assets/missions.png)

| Choose a mission | Your computer would… |
| --- | --- |
| **Another Earth** | Search brightness measurements for repeating dips that might indicate a planet passing in front of a star. |
| **Sky Watch** | Compare sky images and flag moving dots that might be asteroids. |
| **The Unsolved** | Test the Collatz conjecture on a specified finite range of positive integers and record the results. |
| **Inside Matter** | Simulate particle collisions under a specified model and count patterns predicted by that model. |

None of these tasks alone confirms an astronomical discovery, proves the Collatz conjecture or establishes a physical theory. They produce evidence that researchers can review.

You can split your research time between missions, or choose only one. For this session, you choose **Another Earth**. Before you press **Start contributing**, you see who requested the work, what it uses and what the lab offers in return.

## 3. Your computer checks the stars while you work

![Al suggests checking stars in the next tab while you finish your report.](assets/al.png)

You’re writing a report. You give the research tab a **10% CPU target**, allow **512 MB of RAM** for its working data and keep the **GPU off**. You can turn the pace down, pause for a video call or stop altogether.

![The Another Earth tab shows Sky Survey Lab, batch AE-042, 78 of 100 stars checked, one signal flagged and estimated resource use.](assets/console.png)

**What happens in the tab?** It requests one batch, runs an approved check and sends back the measurements with the batch ID, data version and method version. Once the lab acknowledges receipt, the tab can request another batch. If you close it halfway through, an unfinished job can be reassigned without paying twice for the same accepted work.

<details>
<summary>Can I contribute only when my computer is idle, or dedicate a whole machine?</summary>

Yes, both would be options in the proposed desktop app. You could run a background service on a schedule, pause when you return or devote a machine to longer jobs. A status icon would show the current mission and let you stop it.

You could enable GPU acceleration for compatible jobs and set separate budgets for video memory, storage and data transfers. Heavy workloads can slow other apps, produce heat and increase energy use. Use would always be opt-in, visible and interruptible.

Browser settings are approximate. A tab cannot guarantee a fixed share of your whole computer or enforce a system-wide RAM limit, and a browser can [suspend or discard a background tab](https://developer.chrome.com/docs/web-platform/page-lifecycle-api). The 10% and 512 MB in this walkthrough are targets for the proposed worker, not guaranteed operating-system limits.

</details>

## 4. One star catches your attention

In batch **AE-042**, star 78 gets a little dimmer on days 2, 5 and 8. The dips are three days apart.

![Simulated brightness drops from about 100% to 99% three times in ten days.](assets/test.png)

![Sam wonders what will happen on day eleven.](assets/clue.png)

Your tab flags the pattern. A second computer at Sky Survey Lab repeats the calculation. The lab can then look for more observations, including day 11. Eclipsing stars, noise or a faulty measurement could also explain the dips.

![Al explains why two computers agreeing on the numbers does not confirm a planet.](assets/check.png)

There is an important distinction: **verifying a computation is not the same as validating a scientific conclusion.** Repeating the same calculation can catch some errors, but it may also repeat a shared flaw. Depending on the task, researchers may need independent methods, control data, new observations or expert review.

A signal worth investigating is still a useful result, even if it later turns out not to be a planet.

## 5. You and the lab see the same results

**Your view.** In this fictional one-hour session, your computer returned 12 batches covering 1,200 stars. Ten passed verification. Two are still being checked. You earned 10 credits, even though only one star stood out and no planet has been confirmed.

![Contributor report with ten verified batches, two pending and one signal awaiting review.](assets/report.png)

**The lab’s view.** A partner lab returned the other 28 batches. All 28 passed. Sky Survey Lab has now paid 38 credits and is holding two for your pending results. The remaining 10 credits were never committed.

![Lab budget of 50 credits. 38 paid, 2 reserved and 10 available. The lab can spend at most 40 on this order.](assets/budget.png)

If a check fails, the lab reviews the evidence before settling the disputed batch. A retry uses the same reservation; each accepted batch is paid once. A batch that finds nothing still earns its credit when verified.

<details>
<summary>Where do credits come from?</summary>

Research credits are proposed accounting units for exchanging services, not a cryptocurrency or a promise of money. In this example the lab already has a balance of 50 credits, perhaps earned by completing earlier work or allocated through a research programme.

Before publishing a paid job, the exchange would reserve its maximum payout. Verified work transfers the reserved credits to contributors; unused reservations return to the requester. Verification overhead, disputes and any bonus rewards would require separately disclosed resources or budgets.

The rules for issuing initial credits, funding research and preventing abuse would need to be designed and tested. There is no live credit system, market price, guaranteed income or cash redemption.

</details>

## 6. Tomorrow, the roles can switch

Suppose you have a question of your own. You could start a small lab, connect your machines and spend the 10 credits you earned on up to 10 outside checks at the same example rate. Sky Survey Lab could volunteer its computers this time. Other jobs might have different rewards or resource requirements.

**Can you ask for more than a calculation?** You could ask an AI agent to test whether the three-day pattern survives two different ways of handling noisy data. Give it two runs or ten minutes, whichever comes first. The agent proposes or chooses the next permitted test and returns its evidence. You approve the data, permitted tools and spending limit before any work goes to an outside agent.

A small lab could also request help from a human researcher. Perhaps there is a better way to select the stars that deserve more expensive analysis.

## 7. What if we mined knowledge instead?

<table>
  <tr>
    <td align="center" width="90"><img src="assets/al-badge.svg" alt="Al Calavicci" width="72"></td>
    <td><strong>AL</strong><p>Sam, in 2026, people use computers to mine virtual money, like Bitcoin.</p></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="assets/sam-badge.svg" alt="Dr. Sam Beckett" width="72"></td>
    <td><em>Sam looks confused.</em><p><strong>SAM</strong></p><p>What's Bitcoin?</p></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="assets/al-badge.svg" alt="Al Calavicci" width="72"></td>
    <td><strong>AL</strong><p>Never mind, Sam. It's a long story. The point is, millions of computers are out there, doing calculations day and night.</p></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="assets/sam-badge.svg" alt="Dr. Sam Beckett" width="72"></td>
    <td><strong>SAM</strong><p>Couldn't they use some of that computing power to solve scientific problems?</p></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="assets/al-badge.svg" alt="Al Calavicci" width="72"></td>
    <td><strong>AL</strong><p>That's exactly what I'm getting at! Instead of mining virtual money, they could mine knowledge.</p></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="assets/sam-badge.svg" alt="Dr. Sam Beckett" width="72"></td>
    <td><strong>SAM</strong><p>And what if somebody doesn't have a powerful computer, but has a really good idea?</p></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="assets/al-badge.svg" alt="Al Calavicci" width="72"></td>
    <td><strong>AL</strong><p>Well, if that idea points a thousand computers in the right direction, it might be worth more than all those computers put together.</p></td>
  </tr>
  <tr>
    <td align="center" width="90"><img src="assets/sam-badge.svg" alt="Dr. Sam Beckett" width="72"></td>
    <td><strong>SAM</strong><p>Now that's a future I'd like to see, Al.</p></td>
  </tr>
</table>

### Research Mining

What if the network rewarded not only computing power, but also the people who make that power more useful?

| Your contribution | What could earn a reward |
| --- | --- |
| **Compute** | Completing and returning a verified research job. |
| **Guide** | Proposing a testable direction that demonstrably improves a research process or its scientific value. |
| **Discover** | Providing new, useful evidence that passes the agreed review criteria. |
| **Verify** | Independently reproducing, challenging or disproving a claim. |

You would not need to own the fastest computer. You might be the person who finds the right question, catches a broken assumption or suggests a more efficient experiment.

Imagine Sky Survey Lab publishes a separate challenge: find a faster way to identify promising signals without losing detection accuracy. You propose screening the light curves with a cheaper method before the expensive analysis.

The lab records the proposal, compares it with its existing method on an agreed validation dataset, accounts for the cost of the new screening step and checks whether the improvement is reproducible. If it achieves the agreed target, you could qualify for a bonus that exceeds the reward for completing an ordinary batch.

That reward would come from a **separately funded research bounty**, not from newly created virtual money. An idea on its own does not guarantee a payment. A useful negative result, a reproducible failure or an independently validated correction could be equally valuable.

<details>
<summary>How would research contributions be evaluated and rewarded fairly?</summary>

- A research challenge defines its budget, eligible contributions, comparison baseline, success criteria and review process before work begins.
- Research proposals are recorded with their author(s), timestamps, relevant prior work, test plan and supporting evidence. Credit for an idea is not a claim of exclusive ownership over a scientific fact.
- Rewards distinguish verified execution from independently demonstrated scientific or methodological value. No reward should depend on producing a positive result, confirming a preferred theory or submitting a large volume of untested ideas.
- Independent reviewers check novelty where relevant, compare methods under agreed conditions and examine reproducibility, uncertainty, costs and possible adverse trade-offs. Results and attribution are subject to correction and appeal.
- Shared discoveries can divide a predeclared reward among contributors according to a transparent attribution policy. Duplicate claims cannot multiply the same bounty.
- Higher-value contributions could earn more credits. A separate sponsor-funded monetary bounty could be explored later, only with real funding and a defined payout process. Neither money nor credit rewards are guaranteed.

</details>

**You don't have to be the person who discovers the answer. You might be the person who points everyone towards the right question.**

## 8. Could we actually build it?

<details>
<summary>What would be needed for a first prototype?</summary>

1. A small job exchange with independent lab and contributor accounts, job manifests and explicit resource and reward limits.
2. A browser worker running only approved, versioned calculations on synthetic or public research datasets; no arbitrary remote commands or hidden background execution.
3. Reproducible result records with data and method versions, independent validation, failure handling and scientific-review status separate from execution status.
4. A test ledger that reserves, transfers and releases example credits, prevents duplicate payment and records decisions.
5. A small research-challenge pilot with auditable proposals, independently verified outcomes, bounded rewards and recognition for useful negative results.
6. Only after these mechanisms work: investigate a native desktop worker, compatible GPU workloads, bounded human or AI research requests and real sponsor-funded bounties.

The prototype should measure accepted work per unit of time and energy, the accuracy of results against reference data, verification overhead, resource-limit behaviour and the rate of incorrect or duplicate submissions. A useful research direction should be compared with a predefined baseline.

The network would need explicit consent, vetted workloads, isolation, provenance, data permissions, privacy protections, anti-abuse controls and a way to revoke jobs. An external worker should receive no more data or privileges than its approved job requires. Sensitive datasets and untrusted executable submissions are outside the first prototype.

This repository currently contains a concept walkthrough and visual mockups, not an implemented exchange, running research worker, credit ledger or verified reward mechanism.

</details>

---

*An unofficial fan concept inspired by Quantum Leap. The mission, research scenarios and new Sam and Al dialogue in this walkthrough are fictional; the project is not affiliated with the television series.*

## One last request from Al

![Al asks for help finding his best friend.](assets/final.png)

Dr. Sam Beckett never returned home.

He spent his leaps helping people he had never met. What if, this time, a few strangers could help him?

## Help Sam get home

![Sam looks down a country road toward the lights of his family home.](assets/home.png)
