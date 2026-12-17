# QUANTUM-LEAP 2030

**Lend your browser to the sky. Get help finishing your own research.**

![Sam Beckett and Al Calavicci introduce a shared research network.](assets/mission.png)

| Exists today | Proposed, not built |
| --- | --- |
| This walkthrough, mockups, a [design document](docs/RESEARCH_NETWORK.md), a [browser demo on synthetic data](docs/scan.html), one [example sample](samples/AE-042-star078) | Job exchange, real sky data, accounts, research credits, lab integrations |

> Unofficial fan concept inspired by *Quantum Leap*, not affiliated with the television series. All research data, results and rewards below are invented examples. Related real projects: [BOINC](https://boinc.berkeley.edu/) and [Science United](https://scienceunited.org/).

[Scan the sky](#scan-the-sky-from-your-browser) · [How it works](#one-night-at-sky-survey-lab) · [Your project](#your-turn-the-project-you-never-finished) · [Contribute](#bring-your-own-sample-or-research) · [The way home](#research-track-quantum-the-way-home)

## Scan the sky from your browser

![Sam: Somewhere in all that starlight, a planet might be hiding. Want to help me look?](assets/sam.png)

The idea: no install. Open a tab, pick a pace, press start. Your browser receives a batch of star brightness measurements, looks for repeating dips and reports what it found. Pause or stop at any time; closing the tab ends it.

![The demo scanner after checking 100 synthetic stars, with one signal found on star 78.](assets/scan.png)

**Try it:** download this repository and open [`docs/scan.html`](docs/scan.html) in a browser. It computes on synthetic stars on your machine and sends nothing. You can also load your own CSV sample and download the result.

A tab cannot guarantee a fixed share of your computer, and a browser may [suspend a background tab](https://developer.chrome.com/docs/web-platform/page-lifecycle-api). The pace setting is a target for one thread.

## Choose something that matters to you

![Four example research missions covering planets, asteroids, mathematics and particle physics.](assets/missions.png)

The pictured missions are examples, not active programmes. Others could cover energy and materials, health, or water and climate. Sensitive research needs specialist and ethical oversight and is outside the first pilot.

## One night at Sky Survey Lab

Its mission is called Another Earth, after what it hopes to find one day. The lab has 10,000 stars to check before morning: 100 batches of 100. Its own machines manage 60. It sends 40 to the exchange and offers one research credit per verified batch, from a budget of 50.

![60 batches stay in the lab, 28 go to a partner lab and 12 to your browser.](assets/network.png)

Only the data and instructions approved for a request leave the lab. You agree to help, and your browser takes a batch.

![Al: Go ahead, finish your report. We can check a few stars in the next tab.](assets/al.png)

![Interface mockup: batch AE-042, 78 of 100 stars checked, one signal flagged.](assets/console.png)

Star 78 gets about 1% dimmer on days 2, 5 and 8.

![Simulated brightness drops three times in ten days.](assets/test.png)

![Sam wonders what will happen on day eleven.](assets/clue.png)

A 1% dip every three days would point to a large planet on a tight orbit, not an Earth twin, or to something else entirely: noise, an instrument fault, two stars eclipsing each other.

![Al explains that two computers agreeing on the numbers does not tell us what caused the dips.](assets/check.png)

**Matching numbers verify the computation, not the discovery.** A batch that finds nothing still counts.

In this example your computer returned 12 batches: 10 verified, 2 pending, 10 credits. No planet has been confirmed.

![Contributor report: ten verified batches, two pending, one signal awaiting review.](assets/report.png)

The partner lab completed the other 28. The lab has paid 38 credits, reserved 2 and has 10 left.

![Lab budget: 38 paid, 2 reserved, 10 available.](assets/budget.png)

## What if we mined knowledge instead?

![Al tells Sam about Bitcoin from his own time. Sam does not know what year he is in, and asks to hear about it when he gets home.](assets/research-mining-chat.svg)

## Your turn: the project you never finished

Say you have 300 measurements of a variable star and no time to analyse them. You just earned 10 credits. You can spend them on help.

| You give or ask for | What it means | Example |
| --- | --- | --- |
| **Compute** | Run an approved calculation | Scan 100 stars |
| **Verify** | Reproduce, review or challenge a result | Re-check star 78 with a different noise filter |
| **Direction** | Propose the next test | Compare odd and even dips to rule out two stars |
| **Data** | Add a documented sample | Your own light curve, with source and licence |

The same four words describe requests, contributions and rewards. Research credits are accounting units for exchanging help: not money, not a cryptocurrency, not guaranteed income. Their purpose is to help people **finish research they have already devoted themselves to**, including reaching a negative result or a justified decision to stop.

## When you need a direction, not another computer

**Research Compass** is a proposed way to share a bounded research context and invite competing test plans. A direction has to say how it could fail. The lab chooses what to run and keeps its own decisions.

![A blocked question branches into competing test plans that are compared before a decision.](assets/research-compass.svg)

**You do not have to be the person who discovers the answer. You might be the person who points everyone towards the right question.**

## Your lab stays yours

A lab can stay private and offline, invite collaborators, or publish only the fragments it chooses.

![Your lab shares selected context with a public exchange; other people and labs return evidence for review.](assets/research-network.svg)

[PULSE](https://github.com/clickbytes/PULSE) (research workspace), [LINKZ](https://github.com/clickbytes/LINKZ) (knowledge exchange) and [LAMB](https://github.com/clickbytes/LAMB) (language research) are separate projects. None is required to take part.

## Bring your own sample or research

You do not need the network to exist to help design it. See [CONTRIBUTING.md](CONTRIBUTING.md).

1. **Submit a sample:** add a folder under `samples/` and open a pull request.
2. **Propose a direction:** [open an issue](../../issues/new/choose) with a hypothesis, a test, what would prove it wrong and its cost.
3. **Challenge a result:** run the same sample with your own method and report the difference.

## Research track: QUANTUM, the way home

One mission is personal: **is there any physics that could bring Sam home?**

Nobody knows how to send a person through time, and this project does not claim to. What a small lab *can* do is take the question apart into pieces that can be checked, and write down which doors are closed.

| Direction | What is already known | A first task you could take |
| --- | --- | --- |
| **A. Loops in time and paradoxes** | [Deutsch (1991)](https://doi.org/10.1103/PhysRevD.44.3197) and [post-selected models](https://arxiv.org/abs/1005.2219) describe how a quantum system could behave on a closed time loop. They are models, not evidence that loops exist. | *Compute:* simulate the "grandfather paradox" circuit in both models and compare. |
| **B. Can a message go back?** | Entanglement and teleportation alone cannot send information (no-communication theorem). | *Verify:* reproduce this numerically and state which assumption a loophole would have to break. |
| **C. Does spacetime allow a route?** | Some solutions of general relativity contain time loops. [Traversable wormholes](https://doi.org/10.1103/PhysRevLett.61.1446) need exotic matter; Hawking's [chronology protection conjecture](https://doi.org/10.1103/PhysRevD.46.603) says nature prevents time machines. | *Verify:* list each proposal, what it requires, and whether that has ever been observed. |

"This route is closed, and here is why" is a result, and it counts.

> **Sam:** So can you get me home?
>
> **Al:** Not yet, pal. But now we know which questions to ask.

## One last request from Al

![Al asks for help finding his best friend.](assets/final.png)

Dr. Sam Beckett never returned home. He spent his leaps helping people he had never met. What if, this time, a few strangers could help him?

![Sam looks down a country road toward the lights of his family home.](assets/home.png)

Leave a light on: [scan one batch](#scan-the-sky-from-your-browser), or [pick a direction home](#research-track-quantum-the-way-home).
