---
layout: page
title: DynaMind
subtitle: An on-device adaptive opponent intelligence engine for Unity games
permalink: /projects/dynamind/
facts:
  - label: Role
    value: Solo developer, from design through delivery
  - label: Program
    value: Computer Science M.S. capstone, Full Sail University
  - label: Stack
    value: Unity 6 LTS, C#, ML-Agents, PyTorch, ONNX, Unity Sentis, Python
  - label: Timeline
    value: December 2026 to April 2027
---

<figure>
  <img src="/assets/img/arena-wave1.png" alt="The DynaMind combat sandbox in engine: four red enemy capsules closing in across a grey arena with cover blocks">
  <figcaption>The combat sandbox in engine during wave 1. Enemies are capsules for now; the AI comes before the art.</figcaption>
</figure>

## The problem

Scripted enemy AI is predictable. Players decode a scripted opponent within hours and then exploit it forever, because it reacts to inputs without learning anything about the player. Researchers have built adaptive opponents, but the techniques are rarely something a small team can drop into a game.

## The approach

DynaMind is a Unity package plus a playable combat sandbox, built around three cooperating modules. Each is designed to run entirely on the player's own hardware:

- **A tactical policy.** A reinforcement-learning policy, trained with Unity ML-Agents, exported to ONNX and run in engine through Unity Sentis. It re-decides every 0.3 seconds inside a 5 ms budget.
- **An opponent model.** A rolling 60-second window of telemetry classifies the player as a rusher, camper, flanker, or mixed, and a habit matrix selects counter-tactics. Campers get flanked and rushers get ambushed.
- **A difficulty controller.** A closed-loop controller estimates challenge from the session and steers it into a target band, with hysteresis so it does not oscillate.

The evaluation plan is fixed up front: seeded A/B sessions compare the adaptive system against a scripted baseline, and a moderated playtest measures how players experience it.

## Where it stands

| Milestone | Scope | Status |
|---|---|---|
| 1. Project foundation | Repository and CI, arena blockout with a baked NavMesh, third-person controller, telemetry schema and writer | Complete, December 2026 |
| 2. Playable sandbox | Weapons, enemy agents, seeded waves, game states, combat instrumentation and a log validator | Complete, December 2026 |
| 3. Baseline AI and evaluation harness | SQLite session store, behavior tree, utility-based tactic selection, metrics and a dashboard | Next, January 2027 |
| 4. Learned policy in engine | ML-Agents training, ONNX export, Sentis inference, the decision-tick loop | Planned |
| 5. Adaptation loop closed | Opponent model, counter-tactics and the difficulty controller. The minimum viable product | Planned |
| 6. MVP evidence and playtest preparation | A/B evidence and readiness for the moderated player study | Planned |
| 7. Coordination and the player study | Squad coordination; running the study | Planned |
| 8. Depth and packaging | Polish, package quality, presentation preparation | Planned |

## How it is built

- **Procedural scene.** An editor script generates the arena, bakes the NavMesh and wires the player rig, so a fresh clone reproduces the build without prefab files.
- **One path for every change.** Batch-mode scripts regenerate the scene, run the tests and build the Windows player. Milestones are tagged and released.
- **Tests as a gate.** The suite is 11 EditMode tests and 9 PlayMode tests. Combat tests fire the real weapons and read the real log.
- **Telemetry as a contract.** A Python validator checks every session against the schema, one time base and monotonic timestamps, and exits non-zero on any bad line.
- **CI.** GitHub Actions runs repository checks on every push.

The journal entry [Milestone 2: a playable sandbox and telemetry I can trust](/journal/2026/12/19/playable-sandbox-and-trustworthy-telemetry/) goes into detail on the sandbox and on what it took to make the logs trustworthy.

## Code availability

The repository is private while the course runs, with access granted to my advisor and committee. If you would like to see the code, [email me](mailto:mjclark2@student.fullsail.edu) and I will be glad to arrange access.
