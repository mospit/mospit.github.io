---
layout: post
title: "Milestone 2: a playable sandbox and telemetry I can trust"
author: Marcus Clark
date: 2026-12-19
tags: [DynaMind, Unity, telemetry, testing]
read_time: 6 min read
summary: >-
  A short introduction, then the feature I built this month: DynaMind's
  playable combat sandbox. The harder half was making its telemetry honest. A
  validator and two rounds of independent review caught fourteen real defects
  before any of that data reaches the AI in Milestone 3.
---

## Who I am

I'm Marcus Clark, a Computer Science M.S. student at Full Sail University. My capstone is DynaMind: an on-device opponent intelligence engine for Unity games. It is designed so that enemy NPCs classify how each player fights, choose counter-tactics, and steer difficulty in real time, with no cloud services.

The idea comes from years of playing action games where enemies fall for the same exploit every single time. They react to inputs. They never learn about the player. My goal is to package a research-grade adaptive opponent so that any Unity developer can drop it into a game.

This is my first project that goes all the way from design to development to evaluation at this scale. My coursework covered the machine learning fundamentals. What I have never attempted before is doing it online, per session, inside a game loop. That gap is the reason I picked the project.

This journal follows it month by month. Each entry takes one feature or one problem and explains how I approached it, what broke, and what I would do differently.

## The feature: a playable sandbox

DynaMind's AI needs a stage before there is anything to adapt. Milestone 2, due December 18, was that stage:

- **Weapons.** A hitscan rifle and a projectile cannon, each with a reload cycle, plus a placeholder blade. All of them resolve through one shared damage model, where damage drains the shield before it touches health.
- **Enemy agents.** NavMeshAgent locomotion, health, a stagger reaction when hit, and cleanup on death, with a cap of eight enemies alive at once for the frame budget.
- **Waves and game states.** Escalating waves of 4, 6, 8 enemies, a recovery window between waves, and a loop from menu to play to results.
- **Instrumentation.** An accuracy event for every shot, swing, projectile impact, and expiry, a damage event for every hit, and tactical tags such as camped, took cover and flanked.

Everything in the scene is procedural. An editor script builds the arena, bakes the NavMesh and wires the player rig, so a fresh clone reproduces the build without prefab files. The same steps run in batch mode: regenerate the scene, run the tests, build the Windows player. The tools were Unity 6 LTS with the Universal Render Pipeline, C#, the Unity Test Framework, Python, Git with LFS and GitHub Actions. I leaned on Unity's documentation for NavMeshAgent, CharacterController, and coroutine-based PlayMode tests.

<figure>
  <img src="/assets/img/arena-wave1.png" alt="The combat sandbox in engine during wave 1: four red enemy capsules approaching across a grey arena with cover blocks">
  <figcaption>The sandbox in engine during wave 1 of a seeded run. Enemies are capsules for now; the AI comes before the art.</figcaption>
</figure>

## Problem 1: the same seed has to mean the same fight

The evaluation plan compares the adaptive AI against a scripted baseline in seeded sessions. That only means something if a seed reproduces the same session twice. So the wave spawner draws every spawn position from a single seeded random stream, and every session writes its seed to the log.

My first test for this was weak. It created two random number generators with the same seed and checked that they produced the same numbers. It passed, and it proved nothing about the game. The test now starts a run with seed 4242, plays it for three seconds, returns to the menu, starts the same seed again, and compares the spawn positions recorded in the log, in order. The same four positions came out identical in four separate test runs.

<figure>
  <img src="/assets/img/seed-replay.png" alt="Top-down map of the 40-meter arena with its cover blocks. Four spawn points marked with concentric rings, one ring per test run, overlapping exactly">
  <figcaption>Seed 4242, wave 1, four separate test runs. Each ring is one run. They overlap exactly, so the spawn sequence is reproducible.</figcaption>
</figure>

## Problem 2: telemetry that lies quietly

The logs are not a side product. From Milestone 3 they are the input to the opponent model and the evidence behind every claim the project makes. So the real question this month was not whether the game writes a log file. It was whether every line in it is true.

<figure>
  <img src="/assets/img/telemetry-pipeline.png" alt="Diagram: gameplay events and tactical tags flow through CombatEventSource and the telemetry writer into a JSONL session file, which the validator script checks">
  <figcaption>How gameplay becomes a validated log. The validator is a gate: a session passes at 100% or the script exits non-zero.</figcaption>
</figure>

The validator checks three things. Every line carries the schema's fields and a known event type. Every timestamp is in seconds since the session started. Timestamps never run backwards. Four real lines from a session look like this, with timestamps rounded:

```json
{"ts":0.39,"type":"tag","px":0.0,"py":0.0,"pz":0.0,"yaw":0.0,"speed":0.0,"a":0.0,"b":0.0,"tag":"wave_start:1:size:4"}
{"ts":1.5,"type":"damage","px":0.0,"py":0.0,"pz":0.0,"yaw":0.0,"speed":0.0,"a":10.0,"b":0.0,"tag":"hitscan->e1"}
{"ts":1.5,"type":"accuracy","px":0.0,"py":0.0,"pz":0.0,"yaw":0.0,"speed":0.0,"a":1.0,"b":0.0,"tag":""}
{"ts":2.2,"type":"tag","px":0.0,"py":0.0,"pz":0.0,"yaw":0.0,"speed":0.0,"a":0.0,"b":0.0,"tag":"enemy_death:e1"}
```

On its first real use, the validator found two bugs left over from Milestone 1. The session file was created lazily, so a test that read it immediately was racing the writer. And events used two different clocks: movement, accuracy and damage events were stamped with raw engine time while tag events used session time.

An independent review of the first finished build found seven more defects, most of them here:

- Hitscan hits logged no accuracy event, and a projectile that expired in mid-air logged no miss.
- Melee logged its damage twice.
- A killing blow logged the enemy's maximum health instead of the damage the hit actually dealt.
- Ammunition, weapon selection and accuracy counters carried over from one run into the next.
- The writer flushed to disk under an unsynchronized flag, so the main thread and the background writer could collide.
- Cover detection could treat the player's own collider as cover.
- The HUD was searching for the weapon system on the wrong object, so it never showed the weapon or the ammo.

A second review found five smaller ones, mostly about projectiles. One could hit the player who fired it. A rifle shot could be absorbed by the player's own projectile in flight. The twelve review findings are all fixed, each with a regression test wherever the test suites can reach it.

The lesson I want to keep is this. My own tests were green the entire time the data was wrong, because no existing test fired a weapon at the time. When a number decides what the AI does next, it needs a test that fails when the number is wrong.

## Retrospective

### What went right

- The Milestone 1 foundation did its job. A clean scaffold, a telemetry writer and batch-mode scripts made the sandbox quick to assemble.
- Every change went down the same path: tests, build, validate the log, package.
- I asked for independent review, twice, and acted on it before any of the data could reach Milestone 3.

### What went wrong

- I left the implementation far too late. The first three weeks of the month went into the proposal, the business model canvas, the SWOT analysis, and the IRB documents. When Milestone 2 week arrived, no Milestone 2 code existed until the afternoon it was due.
- I treated a green test suite as a finished feature. The suite could not see the defects because nothing in it exercised real combat.
- An unattended build froze for two hours before I noticed, because nothing was watching it.

### How I will improve

- Start each milestone's code in its first week, and run the documents and the build as two parallel tracks instead of one after the other.
- Write the validator or acceptance test for a feature before calling that feature done.
- Get an independent review of every milestone before submitting, not after.
- Put a watchdog on unattended builds so a stalled process gets killed in minutes.

### Time, earlier courses, and my advisor

My use of time this month was uneven. I front-loaded documents and back-loaded code. Finishing the milestone in a single long session felt productive, but it is exactly the situation in which defects hide, and most of the fourteen defects above came from it.

Earlier coursework in machine learning and computer vision shows up here in one specific way. It taught me to think about features before models. The telemetry schema is the feature-engineering layer for everything the opponent model will learn, which is why it deserved this much scrutiny.

This month I did not receive feedback from my advisor, Dr. Gary. I followed the Milestone 2 scope already set out in my high-level design document and went ahead without it, because waiting would have cost me the milestone. That was the right call for the deadline, and it is also a risk: the independent reviews I asked for on the code are not the same as an advisor's check on direction. Getting that feedback before Milestone 3 is my first priority for next month.

Am I ready for the next phase? The foundation is. Milestone 3 is the scripted baseline AI and the first version of the evaluation harness, and it depends on trustworthy logs, which now exist. The part I am less ready for is the reinforcement-learning core in Milestones 4 and 5. I have no production experience there, and that is where the schedule risk in my plan sits.

## A note on AI assistance

The code for this milestone was written in an AI-assisted session, following my high-level design and its task list. That use is disclosed in the project's `AI_DISCLOSURE.md`, as my program requires. This post was drafted with the same tool.
