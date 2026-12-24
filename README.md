# Eleza: Beyond the Right Answer

**ConstructEd 2026 prototype** by Amaya Tamaro

**Live demo:** https://ygz-amaya.github.io/eleza-constructed-2026/

*Eleza* is Swahili for "explain". Eleza is a short reasoning check that asks learners not only *what* the answer is, but *why* they chose it and how confident they are. It sorts each response into one of four states:

| | Sound reasoning | Shaky reasoning or misconception |
| --- | --- | --- |
| **Right answer** | **Understood** | **Fragile**: right answer, shaky reason |
| **Wrong answer** | **Close**: slip or misread, concept is there | **Gap**: a named misconception |

When reasoning is not sound, Eleza gives a rethink prompt aimed at the idea, then lets the learner choose again. At the end it produces a reasoning report: the traditional score next to "right and well reasoned", the four-state matrix, a confidence calibration note, a question-by-question table, and a concept map with "rebuild this idea" explanations.

## Try it

- Open the [live demo](https://ygz-amaya.github.io/eleza-constructed-2026/), or download `index.html` and open it in any browser. It is a single file that runs fully offline.
- Five KCSE-style questions across Physics, Chemistry, Mathematics, Biology and Computer Studies.
- A clearly labelled **sample report** with made-up responses lets you see the output without completing the check. No real learner data has been collected.

## Repository layout

| Path | Description |
| --- | --- |
| `index.html` | The working prototype (HTML, CSS and JavaScript, no server, no dependencies) |
| `diagram/eleza-design.svg`, `diagram/eleza-design.png` | Design diagram of the reasoning-check flow |

![Eleza design diagram](diagram/eleza-design.svg)

## Hackathon

Built for [ConstructEd 2026](https://constructed-2026.devpost.com/). AI assistance was used to help write the prototype code and draft the submission write-up.
