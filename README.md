<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/hero-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/hero-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Naval Agarwal. I build programs that have to decide.">
</picture>

I'm a third-year CSE (AI/ML) student at VIT Vellore. I like problems where a program has to make a call and being wrong costs something: which conversation to stop, which line to drive, whether a model's working is real or made up.

Most recently I was an AI/ML intern at Newgen Software, where I built a commission-calculation API in Java and Spring Boot.

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/drift2-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/drift2-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/drift2-dark.svg">
  <img src="assets/drift2-light.svg" width="100%" alt="">
</picture>

## Patent and paper

### PRISM

**Patent application filed, No. 202641153012**

A safety gateway for chat assistants. It decides whether a conversation may reach the language model before the model is ever called. The code stays private because of the patent.

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/prism-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/prism-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/prism-dark.svg">
  <img src="assets/prism-light.svg" width="100%" alt="Animation: conversations fly towards a rotating prism. It lets some through to the language model and stops the others before they get there.">
</picture>

### Stress-testing mobile robots

**Paper accepted at ICAA 2027, to appear in Springer LNCS volume 17427**

*A Model-Based Development Framework for Scenario-Driven Validation of Autonomous Mobile Robots*

Robots usually get shown doing one good run in one room. I ran mine 690 times in three simulated rooms and kept score. It never got through the cluttered lab, and none of the settings I tried fixed that.

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/rooms-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/rooms-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/rooms-dark.svg">
  <img src="assets/rooms-light.svg" width="100%" alt="Animation of three simulated tests from the paper. The robot reaches its goal in the empty room and the narrow corridor and crashes in the cluttered lab. Runs passed: 230 of 230, 0 of 230 and 210 of 230.">
</picture>

<sub>The robot's paths are replayed from the paper's model at double speed. Each mark is one of the 690 runs.</sub>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/drift3-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/drift3-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/drift3-dark.svg">
  <img src="assets/drift3-light.svg" width="100%" alt="">
</picture>

## Projects

### [NanoReason](https://github.com/pixeLatedbLue/NanoReason)

I fine-tuned Phi-3-mini (3.8B) with QLoRA and GRPO, rewarding it for working that checks out and not only for the right answer. On all 1,319 GSM8K test questions it got worse, from 81.3% to 77.0%, and the repo says so.

<a href="https://github.com/pixeLatedbLue/NanoReason">
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/nanoreason-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/nanoreason-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/nanoreason-dark.svg">
  <img src="assets/nanoreason-light.svg" width="100%" alt="Animation: 1,319 stars, one per test question. Training sweeps through and 158 stars go out while 102 light up, so right answers fall from 1,072 to 1,016.">
</picture>
</a>

<sub>Each star is one test question.</sub>

The useful part was attacking my own reward. One of five cheating strategies, padding the answer with trivial sums, scored higher than honest reasoning until I fixed how steps are counted.

### [Data leak risk detector](https://github.com/pixeLatedbLue/Internal-Data-Leak-Risk-Detector)

An Isolation Forest watches email and USB activity for 1,000 simulated employees and flags the unusual ones without labelled examples. SHAP explains what drove each flag.

<a href="https://github.com/pixeLatedbLue/Internal-Data-Leak-Risk-Detector">
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/dataleak-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/dataleak-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/dataleak-dark.svg">
  <img src="assets/dataleak-light.svg" width="100%" alt="Animation: 1,000 stars, one per simulated employee, over 33 logged days. Each day the ten most unusual people light up as a constellation. It hardly changes through March, then the model retrains and different people appear in April.">
</picture>
</a>

<sub>Each star is one person. The constellation is almost the same all March, then the model retrains and picks out different people.</sub>

### [Apexline](https://github.com/pixeLatedbLue/Apexline)

A driverless racing stack in ROS 2: it finds cones, maps the track, plans a path and drives it in Gazebo. It has only run in simulation, using a simulator from my Formula Student team.

<a href="https://github.com/pixeLatedbLue/Apexline">
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/apexline-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/apexline-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/apexline-dark.svg">
  <img src="assets/apexline-light.svg" width="100%" alt="Animation: a comet laps a 450 metre race track along the computed racing line in real time, 28.9 seconds a lap. The cones brighten as it reaches them.">
</picture>
</a>

<sub>The comet follows the racing line Apexline computes for this 450 m test track, at the speeds it computes.</sub>

One bug worth telling: the cone map was smeared because each detection was placed using the car's latest position, not where the car was when the photo was taken. Fixing that and two calibration errors cut the simulated position error from 0.74 m to 0.03 m.

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/drift2-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/drift2-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/drift2-dark.svg">
  <img src="assets/drift2-light.svg" width="100%" alt="">
</picture>

## Also

<a href="https://github.com/pixeLatedbLue/Monopoly-3D">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/dice-dark.svg">
  <img src="assets/dice-light.svg" width="300" align="right" alt="Animation: two dice tumbling in space.">
</picture>
</a>

- [Monopoly 3D](https://github.com/pixeLatedbLue/Monopoly-3D) runs in the browser for 2 to 8 friends who join from one link.
- I've solved over 1,100 problems on [CodeChef](https://www.codechef.com/users/naval286).
- Some of my other work is private too. Ask me about it.

I mostly write Python (PyTorch, scikit-learn, ROS 2), with C++, Java and TypeScript when the job needs them.

**[LinkedIn](https://www.linkedin.com/in/naval-agarwal-48b678205/)** or **navalag123@gmail.com**

<br clear="all">

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/blackhole-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/blackhole-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/blackhole-dark.svg">
  <img src="assets/blackhole-light.svg" width="100%" alt="Animation: a black hole with a bright, turning disc of gas around it.">
</picture>
