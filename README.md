# QUANTUM-LEAP 2030

> **QUANTUM-LEAP 2030 is a highly speculative concept.** Similar projects already exist, including [BOINC](https://boinc.berkeley.edu/) and [Science United](https://scienceunited.org/).
>
> The idea is simple. What if we already have much of what we need to solve some of our hardest problems? The knowledge, time and computing power are spread across millions of people. **By pooling what each of us can offer, we could bring more solutions within reach.**

![Sam Beckett and Al Calavicci introduce a shared research network.](assets/mission.png)

**A small lab has 10,000 stars to check before morning. Its computers can handle 6,000. Could yours help with the rest?**

QUANTUM-LEAP is an idea for a network of independent labs and people who share computing power. A lab can ask for help today and lend its spare machines tomorrow. You could join from a browser tab and keep using your computer.

*This walkthrough is fictional. No software runs from this page. The measurements, deadlines and credits are examples.*

## 1. The lab asks for help

![Sam wonders whether a planet is hiding in the data.](assets/sam.png)

Sky Survey Lab is looking for planets. Its researchers want to check whether any stars dim at regular intervals. They divide the work into **100 small jobs**, called batches. Each one contains brightness measurements for 100 stars.

The lab keeps 60 batches on its own computers and offers the remaining 40 to the network. It sets a spending limit of **50 credits** and offers **one credit per verified batch**.

![Sky Survey Lab runs 60 batches locally. The exchange routes 28 to a partner lab and 12 to your browser. Results return to Sky Survey Lab.](assets/network.png)

The **exchange** is a shared job board. It matches requests with people and labs that have opted in. Each lab keeps its own computers, projects and rules. A lab can work offline and connect only when it wants to share or request work. Only the data and instructions approved for a particular job leave the lab.

## 2. You open a tab and choose a mission

![Four research missions covering planets, asteroids, mathematics and particle physics.](assets/missions.png)

| Choose a mission | Your computer would… |
| --- | --- |
| **Another Earth** | Look for a star that dims each time a planet passes in front of it. |
| **Sky Watch** | Compare sky images and flag moving dots that might be asteroids. |
| **The Unsolved** | Try the Collatz number puzzle for a range of positive integers and record which ones reach 1. |
| **Inside Matter** | Simulate particle collisions and count patterns predicted by a model of how quarks behave. |

You can split your research time between missions. For this session, you choose **Another Earth**. Before you press **Start contributing**, you see who requested the work, what it uses and what the lab offers in return.

## 3. Your computer checks the stars while you work

![Al suggests checking stars in the next tab while you finish your report.](assets/al.png)

You’re writing a report. You give the research tab a **10% CPU target**, allow **512 MB of RAM** for its data and keep the **GPU off**. You can turn the pace down, pause for a video call or stop altogether.

![The Another Earth tab shows Sky Survey Lab, batch AE-042, 78 of 100 stars checked, one signal flagged and estimated resource use.](assets/console.png)

**What happens in the tab?** It requests one batch, runs an approved check and sends back the measurements with the batch ID and method version. Once the lab acknowledges receipt, the tab requests another batch. If you close it halfway through, the network can offer that unfinished job to someone else.

<details>
<summary>Can I contribute only when my computer is idle, or dedicate a whole machine?</summary>

Yes, both would be options in the proposed desktop app. You could run a background service on a schedule, pause when you return or devote a machine to longer jobs. A status icon would show the current mission and let you stop it.

You could enable GPU acceleration for compatible jobs and set separate budgets for video memory, storage and data transfers. Heavy workloads can slow other apps and increase energy use.

Browser settings are approximate. A tab cannot guarantee a fixed share of your whole computer, and a browser can [suspend or discard a background tab](https://developer.chrome.com/docs/web-platform/page-lifecycle-api).

</details>

## 4. One star catches your attention

In batch **AE-042**, star 78 gets a little dimmer on days 2, 5 and 8. The dips are three days apart.

![Simulated brightness drops from about 100% to 99% three times in ten days.](assets/test.png)

![Sam wonders what will happen on day eleven.](assets/clue.png)

Your tab flags the pattern. A second computer at Sky Survey Lab repeats the calculation. The lab can then look for more observations, including day 11. Eclipsing stars or a faulty measurement could also explain the dips.

![Al explains why two computers agreeing on the numbers does not confirm a planet.](assets/check.png)

## 5. You and the lab see the same results

**Your view.** In one hour your computer returned 12 batches covering 1,200 stars. Ten passed verification. Two are still being checked. You earned 10 credits, even though only one star stood out.

![Contributor report with ten verified batches, two pending and one signal awaiting review.](assets/report.png)

**The lab’s view.** A partner lab returned the other 28 batches. All 28 passed. Sky Survey Lab has now paid 38 credits and is holding two for your pending results. The remaining 10 credits were never committed.

![Lab budget of 50 credits. 38 paid, 2 reserved and 10 available. The lab can spend at most 40 on this order.](assets/budget.png)

If a check fails, the lab reviews both reports before settling the disputed batch. A retry uses the same reservation. A batch that finds nothing still earns credit when verified.

## 6. Tomorrow, the roles can switch

Suppose you have a question of your own. You could start a small lab, connect your machines and spend the 10 credits you earned on up to 10 outside checks at the same rate. Sky Survey Lab could volunteer its computers this time. A participating lab might also offer a discount on its services.

**Can you ask for more than a calculation?** You could ask an AI agent to test whether the three-day pattern survives two different ways of handling noisy data. Give it two runs or ten minutes, whichever comes first. The agent chooses the next test and returns its evidence. You approve the data and spending limit before any work goes to an outside agent.

---

*An unofficial fan concept inspired by Quantum Leap. The final mission is fictional. Sam and Al’s dialogue was written for this walkthrough.*

## One last request from Al

![Al asks for help finding his best friend.](assets/final.png)

Dr. Sam Beckett never returned home.

He spent his leaps helping people he had never met. What if, this time, a few strangers could help him?

## Help Sam get home

![Sam looks down a country road toward the lights of his family home.](assets/home.png)
