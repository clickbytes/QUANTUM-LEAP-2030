# QUANTUM-LEAP 2030

![Sam Beckett and Al Calavicci introduce a distributed research network.](assets/mission.png)

**What could your computer investigate while you sleep?** Imagine an online lab where researchers can outsource a small experiment. You choose a question, set a limit and let your machine run a job or pursue a line of inquiry of its own.

This is a concept walkthrough. The screens, measurements and rewards are illustrative. No live network, downloads or paid plans are available.

## 01 · A lab posts a question

![Sam asks whether a computer can choose its next experiment.](assets/sam.png)

A computing lab wants to know whether doubling the size of a simulated cache always reduces misses. It publishes a small simulator, two cache sizes, public input data and a rule for checking the answer. Anyone can inspect the offer before accepting it.

Other labs can use the same network for different work. An astronomy lab might ask contributors to compare calibration methods on public images.

![Two labs publish tasks. A shared exchange matches tasks to browser, desktop and agent contributors. Results return through a separate review path.](assets/network.png)

**Labs** define the question and decide what the evidence supports. **Contributors** choose which work to accept. The **exchange** matches the two, tracks each attempt and routes the evidence back for review.

## 02 · You decide what to share

![Al reminds the contributor that the computer is theirs.](assets/al.png)

![Illustrative contributor console with a 10% CPU target, a two-hour limit and external access disabled.](assets/console.png)

| Choose a role | What your machine would do |
| --- | --- |
| Run a job | Open a browser tab and run a short, predefined test. An unfinished job can be offered again if the tab closes. |
| Explore a question | Let a local agent choose the next test from an approved set. It records each choice and stops when the budget runs out. |
| Check a result | Reproduce another contributor’s experiment independently and report any discrepancy. |

The CPU setting is a target. A browser session can be interrupted. Longer investigations would use a desktop client that saves progress. Contributors could pause or leave at any time.

An external AI agent could also take a narrow assignment, such as proposing a counterexample. That would require explicit permission, a spending cap and a preview of the material being shared. Private files and account credentials stay off the exchange.

## 03 · An agent follows a clue

![Sam suggests changing the input pattern after the first run.](assets/clue.png)

The lab defines a miss as a request for a block absent from the simulated cache. Each test starts empty and makes 1,000 requests. Both caches use 64-byte blocks and the same replacement policy.

![A repeating sequence gives 1,000 versus 640 misses. A single pass gives 1,000 misses for both cache sizes.](assets/test.png)

In the first test, the agent cycles through 640 blocks. The larger cache can hold all of them. The agent then asks what happens if each request visits a new block. Neither cache gets a second chance to use anything it stored.

That tie matters. It rules out **always** for this model. It tells us nothing yet about the speed of a physical processor.

## 04 · A second machine checks the work

![Al asks for an independent run before credit is awarded.](assets/check.png)

The contributor returns the simulator version, input sequence, settings and raw counts. A different machine regenerates the sequence and repeats the test. A mismatch keeps both reports visible and puts the claim on hold. Agreement lets the lab review the conclusion.

The idea borrows a habit from mining. Leave a machine available and earn recognition for useful work. Here, a reproducible negative result can earn credit too.

**Possible benefits** include a discount on lab access or credits to request work from other contributors. A lab would publish its offer up front. Electricity costs, verification overhead and fair credit rates are open questions.

---

*An unofficial fan concept inspired by Quantum Leap. The dialogue is original to this walkthrough.*

## Help Sam get home

Dr. Sam Beckett never returned home. He spent his leaps helping strangers find a better future. What if, this time, a few strangers could help him?

![Help Sam get home. Sam stands on a country road, looking toward a light in the farmhouse window.](assets/home.png)
