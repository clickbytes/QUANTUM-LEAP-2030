# QUANTUM-LEAP 2030

![Sam Beckett and Al Calavicci introduce a shared research network.](assets/mission.png)

**Could your computer help find a planet while you write an email?**

Open a browser tab, pick a research mission and choose how much of your computer to share. Press **Start contributing**. Small batches of work arrive in the tab. Your computer checks the data, sends back results and asks for the next batch. You can keep using your computer the whole time.

> **Concept preview** · The missions, controls, data and rewards below are examples. This repository presents a design. It does not run jobs or connect to a live network.

## 01 · Choose a mission

![Sam wonders whether a planet is hiding in the data.](assets/sam.png)

![Four illustrated missions. Another Earth looks for transits, Sky Watch tracks moving objects, The Unsolved tests numbers and Inside Matter simulates particle collisions.](assets/missions.png)

| Mission | What arrives in one batch | What your computer sends back |
| --- | --- | --- |
| **Another Earth** | Brightness measurements from 100 stars | Stars that dim at regular intervals, with the times of each dip |
| **Sky Watch** | Four images of the same patch of sky | Positions of dots that appear to move against the background stars |
| **The Unsolved** | A range of positive integers for the Collatz conjecture | Which numbers reached 1 and which still need checking when the run stops |
| **Inside Matter** | Settings for simulated particle collisions involving quarks | Counts of the particle patterns predicted by the model |

For **The Unsolved**, halve even numbers and multiply odd numbers by three and add one. Repeat. Checking a range cannot prove the rule reaches 1 for every positive integer.

Pick one mission or divide your available research time among several. A 50/50 split gives two missions equal time within your chosen budget. Each lab would show the work, expected resource needs and any reward before you join.

## 02 · Keep using your computer

![Al says you can leave the tab open and get on with your day.](assets/al.png)

Imagine you’re writing a report. You give **Another Earth** a modest CPU target, allow 512 MB for its working data and leave the graphics card free. When a video call starts, you can turn the workload down or pause it.

![Browser session running alongside other work. Batch AE-042 is 78% complete. CPU target 10%, working data budget 512 MB, GPU off.](assets/console.png)

| When you want to contribute | How it works |
| --- | --- |
| **While I work** | Run small batches alongside everyday tasks. Adjust the pace or pause at any time. |
| **Only when idle** | Use an optional desktop client to pause research when you return. |
| **Dedicated session** | Let a capable desktop use more CPU or GPU for a set time. Heavy use can slow other apps, drain the battery and increase heat. |

**Share resources separately.** CPU controls the pace of calculations. The RAM budget guides how much data to load at once. GPU acceleration is opt-in for supported jobs and devices. A desktop client could also set budgets for video memory, disk space and network traffic.

In a browser, CPU targets and working memory budgets are estimates. The tab cannot guarantee a fixed share of the whole computer. A browser may [freeze or discard a background tab](https://developer.chrome.com/docs/web-platform/page-lifecycle-api). Closing it stops local work. The network can reassign unfinished batches. An optional desktop service could continue independently, with a visible status icon and a stop control.

## 03 · See what your tab is doing

**Another Earth · Batch AE-042 · 78 of 100 stars checked**

A planet crossing in front of a star can briefly block some of its light. Your computer looks for small dips that repeat at regular intervals. The graph below shows one simulated star in this batch.

![Three similar dips in the simulated star’s brightness on days 2, 5 and 8.](assets/test.png)

![Sam asks whether the star will dim again on day 11.](assets/clue.png)

The three dips are roughly three days apart. Your tab flags the star for review. A pair of eclipsing stars or a measurement error could produce a similar signal. Finding a pattern is only the first step.

## 04 · Follow a batch through the network

![Labs post tasks. The exchange assigns batches to browsers, desktop clients and independent reviewers. Evidence goes back to the lab.](assets/network.png)

1. **A lab posts a question.** It splits a large dataset into small packages. Each package includes a batch ID, data, an approved analysis method and version, resource needs and a description of the expected result.
2. **The exchange finds a match.** Your tab requests work for a mission you selected. It checks that the batch fits your settings before running the approved method.
3. **Your computer returns a report.** It sends the batch ID, method version and measurements, even if nothing interesting turned up. The exchange acknowledges the report before the tab requests more work.
4. **Another computer checks the result.** A repeat run can catch calculation errors. If the reports disagree, the lab investigates. Confirming a planet would still require further evidence.

![Al explains that repeating a calculation and finding a planet are different things.](assets/check.png)

## 05 · What did your computer contribute?

![Example session report. Twelve batches returned, ten verified and two pending. One signal awaits review.](assets/report.png)

The session report separates **work completed** from **discoveries confirmed**. A batch with no unusual signals still tells the lab which data has been checked.

A participating lab could offer discounts on lab access or credits to request computing time for your own project. Only verified work would earn credit, including valid negative results. The lab would publish its terms in advance. Electricity costs and the value of credits remain open questions.

## 06 · Give an agent a question of its own

A browser can follow a fixed recipe. You could also authorize an agent to choose its next test within limits you set.

For example, the lab asks whether the three-day pattern survives a change in how noisy measurements are handled. A local agent tries two approved methods, compares the results and records where they disagree. It stops after two runs or ten minutes, whichever comes first.

An external agent could review the same question with your permission. You would see exactly what data it receives and set a spending limit first. The lab reviews the evidence before adopting a conclusion.

---

*An unofficial fan concept inspired by Quantum Leap. The following mission is fictional. All dialogue was written for this walkthrough.*

## Special mission · Project Quantum Leap

![Al has one last request for the contributors.](assets/final.png)

Dr. Sam Beckett never returned home.

He spent his leaps helping people he had never met. What if, this time, a few strangers could help him?

## Help Sam get home

![Sam looks down a country road toward the lights of his family home.](assets/home.png)
