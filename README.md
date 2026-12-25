<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/hero-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/hero-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Naval Agarwal. I build programs that have to decide. The name sits inside a race track lined with blue and yellow cones while a small car follows the racing line.">
</picture>

<sub>The line around my name is computed, not drawn: it's the minimum-curvature path through a 450 m test track from [Apexline](https://github.com/pixeLatedbLue/Apexline). The car laps it in real time, about 29 seconds.</sub>

I'm a third-year CSE (AI/ML) student at VIT Vellore. I like problems where a program has to make a call and being wrong costs something: which line to drive, which employee to flag, whether a model's working is real or made up.

Most recently I was an AI/ML intern at Newgen Software, where I built a commission-calculation API in Java and Spring Boot.

## [NanoReason](https://github.com/pixeLatedbLue/NanoReason)

I fine-tuned Phi-3-mini (3.8B) with QLoRA and GRPO, rewarding it for working that checks out and not only for the right answer. On all 1,319 GSM8K test questions it got worse, from 81.3% to 77.0%, and the repo says so.

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/nanoreason-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/nanoreason-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/nanoreason-dark.svg">
  <img src="assets/nanoreason-light.svg" width="100%" alt="One dot per question: 914 right both times, 158 right only before training, 102 right only after, 145 never right.">
</picture>

The useful part was attacking my own reward. One of five cheating strategies, padding the answer with trivial sums, scored higher than honest reasoning until I fixed how steps are counted.

## [Data leak risk detector](https://github.com/pixeLatedbLue/Internal-Data-Leak-Risk-Detector)

An Isolation Forest watches email and USB activity for 1,000 simulated employees and flags the unusual ones without labelled examples. SHAP explains what drove each flag.

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 640px)" srcset="assets/dataleak-dark-small.svg">
  <source media="(max-width: 640px)" srcset="assets/dataleak-light-small.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/dataleak-dark.svg">
  <img src="assets/dataleak-light.svg" width="100%" alt="One row per employee, one bar per run of days on the daily top-ten list. Ten people stay listed for most of March; after the model retrains on 1 April the list changes.">
</picture>

<sub>One row per person who made the daily top ten in the logged 33 days.</sub>

## [Apexline](https://github.com/pixeLatedbLue/Apexline)

A driverless racing stack in ROS 2: it finds cones, maps the track, plans a path and drives it in Gazebo. The track at the top of this page is one of its test tracks. It has only run in simulation, using a simulator from my Formula Student team.

One bug worth telling: the cone map was smeared because each detection was placed using the car's latest position, not where the car was when the photo was taken. Fixing that and two calibration errors cut the simulated position error from 0.74 m to 0.03 m.

## Also

- [Monopoly 3D](https://github.com/pixeLatedbLue/Monopoly-3D) runs in the browser for 2 to 8 friends who join from one link.
- I've solved over 1,100 problems on [CodeChef](https://www.codechef.com/users/naval286).
- Some of my work is private because of patents and unpublished papers. Ask me about it.

I mostly write Python (PyTorch, scikit-learn, ROS 2), with C++, Java and TypeScript when the job needs them.

**[LinkedIn](https://www.linkedin.com/in/naval-agarwal-48b678205/)** or **navalag123@gmail.com**
