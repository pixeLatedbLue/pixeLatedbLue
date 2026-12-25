<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/scanner-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/scanner-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/scanner-dark.svg">
  <img src="assets/scanner-light.svg" width="100%" alt="Naval Agarwal, goods to declare. Animation: eight bags ride a belt through an airport X-ray. Inside: another scanner, a heap of crashed robots, a hidden cheat sheet, needles in a haystack, a race car with no driver, dice, and a locked box that says nice try.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/form-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/form-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/form-dark.svg">
  <img src="assets/form-light.svg" width="100%" alt="Customs declaration, filled in by hand. Name: Naval Agarwal. Arriving from: VIT Vellore, third year, CSE (AI/ML). Last stop: Newgen Software, AI/ML intern, built their commission API. Occupation: I build programs that say no. Languages spoken: Python. C++, Java and TypeScript under questioning. Purpose of visit: showing off. Length of stay: until you star something. To declare: 1 patent application, filed. 1 paper, accepted, heading into a Springer book. 220 robot crashes, see paper. 1 language model, 81.3% before me, 77.0% after. 1,100+ CodeChef problems, solved, not smuggled. Stamped: let him in.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/bag-prism-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/bag-prism-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/bag-prism-dark.svg">
  <img src="assets/bag-prism-light.svg" width="100%" alt="PRISM. Patent application filed, no. 202641153012. A bouncer for chatbots. It reads the room and stops a bad conversation before the model ever hears it. Animated X-ray of the bag: a smaller scanner that lets some chat messages through to a chip and drops a bad one in the bin.">
</picture>

<details>
<summary><picture><source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/zip-dark-small.svg"><source media="(max-width: 640px)" srcset="assets/zip-light-small.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zip-dark.svg"><img src="assets/zip-light.svg" width="92%" align="middle" alt="Open the bag"></picture></summary>

### PRISM

A safety gateway for chat assistants. It decides whether a conversation may reach the language model before the model is ever called.

**Patent application filed, No. 202641153012.** That's also why the code is private.

</details>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/bag-robots-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/bag-robots-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/bag-robots-dark.svg">
  <img src="assets/bag-robots-light.svg" width="100%" alt="The robot paper. Accepted at icaa 2027, to appear in springer lncs 17427. Everyone demos the run that worked. I ran mine 690 times and wrote a paper about the room where it dies every single time. Animated X-ray of the bag: a small robot drives across a cluttered room, hits a pillar and the crate jumps, next to a heap of wrecked robots.">
</picture>

<details>
<summary><picture><source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/zip-dark-small.svg"><source media="(max-width: 640px)" srcset="assets/zip-light-small.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zip-dark.svg"><img src="assets/zip-light.svg" width="92%" align="middle" alt="Open the bag"></picture></summary>

### The robot paper

*A Model-Based Development Framework for Scenario-Driven Validation of Autonomous Mobile Robots*

**Accepted at ICAA 2027, to appear in Springer LNCS volume 17427.**

690 simulated runs, three rooms:

| Room | Runs passed |
|---|---|
| Empty room | 230 of 230 |
| Narrow corridor | 210 of 230 |
| Cluttered lab | 0 of 230 |

In the cluttered lab it crashed 220 times and ran out of time in the other 10. No setting I tried fixed that. The robot in the X-ray is driving a real path from the paper's model, and that's the pillar it really hits.

</details>

<a href="https://github.com/pixeLatedbLue/NanoReason">
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/bag-nano-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/bag-nano-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/bag-nano-dark.svg">
  <img src="assets/bag-nano-light.svg" width="100%" alt="NanoReason. Phi-3-mini, qlora + grpo. A small model that gets paid for showing its working. I attacked my own pay rule, and padding with 1+1=2 earned more than honest maths. Fixed now. Animated X-ray of the bag: a notebook of honest sums and a hidden cheat sheet reading 1+1=2, 2+2=4, 3+3=6.">
</picture>
</a>

<details>
<summary><picture><source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/zip-dark-small.svg"><source media="(max-width: 640px)" srcset="assets/zip-light-small.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zip-dark.svg"><img src="assets/zip-light.svg" width="92%" align="middle" alt="Open the bag"></picture></summary>

### [NanoReason](https://github.com/pixeLatedbLue/NanoReason)

Phi-3-mini (3.8B), fine-tuned with QLoRA and GRPO. The reward re-computes every sum the model writes down, so invented working costs it points.

Then I tried to cheat it, five different ways. An honest two-step answer earned 3.167. Padding with `1+1=2`, `2+2=4`, `3+3=6` earned 3.500. The rule I'd added to stop cheating was the new way to cheat. Fixed now.

It also got worse at maths: 81.3% before training, 77.0% after, on all 1,319 GSM8K test questions. The repo says so.

</details>

<a href="https://github.com/pixeLatedbLue/Internal-Data-Leak-Risk-Detector">
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/bag-leak-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/bag-leak-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/bag-leak-dark.svg">
  <img src="assets/bag-leak-light.svg" width="100%" alt="Data leak detector. 1,000 employees, all simulated. Watches a thousand people&#x27;s email and USB habits, pulls out the ten acting strange, and shows its reasons. Animated X-ray of the bag: a haystack with ten needles being found one by one.">
</picture>
</a>

<details>
<summary><picture><source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/zip-dark-small.svg"><source media="(max-width: 640px)" srcset="assets/zip-light-small.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zip-dark.svg"><img src="assets/zip-light.svg" width="92%" align="middle" alt="Open the bag"></picture></summary>

### [Data leak risk detector](https://github.com/pixeLatedbLue/Internal-Data-Leak-Risk-Detector)

An Isolation Forest watches email and USB activity for 1,000 simulated employees and flags the unusual ones without labelled examples. SHAP explains what drove each flag.

Over 33 logged days, nearly the same ten people topped the list all March. Then the model retrained and picked out different ones.

</details>

<a href="https://github.com/pixeLatedbLue/Apexline">
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/bag-apex-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/bag-apex-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/bag-apex-dark.svg">
  <img src="assets/bag-apex-light.svg" width="100%" alt="Apexline. Driverless racing stack, ros 2. Finds the cones, draws the map, picks the line, drives itself. Simulation only, so the walls have forgiven it. Animated X-ray of the bag: a race car with spinning wheels and an empty seat.">
</picture>
</a>

<details>
<summary><picture><source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/zip-dark-small.svg"><source media="(max-width: 640px)" srcset="assets/zip-light-small.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zip-dark.svg"><img src="assets/zip-light.svg" width="92%" align="middle" alt="Open the bag"></picture></summary>

### [Apexline](https://github.com/pixeLatedbLue/Apexline)

A driverless racing stack in ROS 2: it finds cones, maps the track, plans a path and drives it in Gazebo. It has only run in simulation, using a simulator from my Formula Student team.

Best bug: the cone map came out smeared, because the car placed every cone using where it was *now*, not where it was when it took the photo. It forgot it was moving. Fixing that and two calibration errors cut the simulated position error from 0.74 m to 0.03 m.

</details>

<a href="https://github.com/pixeLatedbLue/Monopoly-3D">
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/bag-mono-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/bag-mono-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/bag-mono-dark.svg">
  <img src="assets/bag-mono-light.svg" width="100%" alt="Monopoly 3D. 2 to 8 players, one link. Ends friendships from any browser. The server checks every move, so you can&#x27;t even blame cheating. Animated X-ray of the bag: two tumbling dice, cash and toy houses.">
</picture>
</a>

<details>
<summary><picture><source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/zip-dark-small.svg"><source media="(max-width: 640px)" srcset="assets/zip-light-small.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zip-dark.svg"><img src="assets/zip-light.svg" width="92%" align="middle" alt="Open the bag"></picture></summary>

### [Monopoly 3D](https://github.com/pixeLatedbLue/Monopoly-3D)

Runs in the browser for 2 to 8 friends who join from one link. The rules live on the server and every screen shows the same dice, so arguments are over before they start.

</details>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/bag-lock-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/bag-lock-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/bag-lock-dark.svg">
  <img src="assets/bag-lock-light.svg" width="100%" alt="Nothing to declare. Private work. Patents and unpublished papers. It stays locked. Ask nicely and I might tell you. Animated X-ray of the bag: solid metal that spells NICE TRY.">
</picture>

<details>
<summary><picture><source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/zip-lock-dark-small.svg"><source media="(max-width: 640px)" srcset="assets/zip-lock-light-small.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zip-lock-dark.svg"><img src="assets/zip-lock-light.svg" width="92%" align="middle" alt="Open the bag"></picture></summary>

### Private work

Some of my work is private because of patents and unpublished papers. Ask me about it: navalag123@gmail.com

</details>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/exit-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/exit-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/exit-dark.svg">
  <img src="assets/exit-light.svg" width="100%" alt="Exit sign: You may go. He&#x27;d rather you didn&#x27;t.">
</picture>

<p align="center">
<a href="https://www.linkedin.com/in/naval-agarwal-48b678205/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/go-linkedin-dark.svg"><img src="assets/go-linkedin-light.svg" width="32%" alt="LinkedIn"></picture></a> <a href="mailto:navalag123@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/go-email-dark.svg"><img src="assets/go-email-light.svg" width="32%" alt="Email"></picture></a> <a href="https://www.codechef.com/users/naval286"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/go-codechef-dark.svg"><img src="assets/go-codechef-light.svg" width="32%" alt="CodeChef"></picture></a>
</p>

<sub>The barcodes are real, scan one. The X-ray has two modes: switch GitHub between dark and light and look again.</sub>
