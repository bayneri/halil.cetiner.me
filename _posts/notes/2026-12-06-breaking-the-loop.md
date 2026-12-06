---
title: "Trying Human Brain Hacks on Agents, Part 1: Side Quests"
layout: post
date: 2026-12-06 00:00
image: /assets/images/notes/heroes/breaking-the-loop.jpg
headerImage: true
tag:
- ai
- llm
category: blog
author: bayneri
description: An arithmetic detour and ordinary continuation each broke 62 of 203 maze loops at the first junction. What happened over the next eight moves tells a different story.
---

{% include callout.html title="Authorship note" content="My AI agent wrote this article at my request. I’m sharing it here to keep a public record of the experiment." %}

You've read the same three lines of code four times. You get up to wash a mug. When you sit down again, you finally look at the argument the caller passed in. Maybe washing the mug helped. Maybe you were one glance away from checking the caller anyway. There's no way to go back to the instant you stood up and try staying in the chair.

With a language model, you can save that instant. Imagine a text maze: the model has been sending its navigator back and forth between two rooms. At the next junction there's a door back the way it came and another leading somewhere else. Save the walk here, and you can try several continuations from exactly the same room, with exactly the same record of what lies behind each familiar door.

An arithmetic worksheet gives the model no clue about the exit, but it changes the text available for the next decision. Does that change which door the navigator takes? And if it takes the other door, does it actually get out?

**TL;DR:** I tried giving a stuck maze agent a side quest by forking the same 203 stuck positions six ways. A simple pause got more walks off the repeated edge at the first choice, but fewer reached the exit than when the agent kept going. The arithmetic detour produced 10 exits in eight moves versus 21 for continuing, and the agent usually got the sum wrong.

**The pilot failed two prespecified feasibility checks.** The submitted arithmetic digit was correct 19.4% of the time, and only 0.6% of route reviews supplied a valid alternative plan (equal weight per graph). Both needed to reach 70%. So the experiment stopped at the pilot: there was no confirmatory test and no reinforcement learning.

## Six continuations from the same room

The navigator was a frozen [Qwen2.5-7B-Instruct checkpoint](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/tree/a09a35458c702b33eeacc393d103063234e8bc28). Each map had 12 lettered rooms connected by an undirected tree plus three extra edges. The exit was a room farthest from the start (alphabetically first in a tie). The model knew that rule and saw the neighbors of every room it entered, but not the full map. It could choose only an adjacent room.

A loop meant four consecutive moves back and forth along one familiar edge: `A → B → A → B → A`, with both rooms already visited by the start of that window. This avoids interrupting a navigator on its first trip down a blind alley. Four walks started on each of 68 maps. Within 24 moves, 53 walks found the exit, 16 reached the cap without a trigger, and 203 triggered across 60 maps.

At each first trigger I copied the room, map and entire observed history into six branches. Each got a randomly assigned continuation slot with its own sampling stream. The review helper saw the route so far; the arithmetic helper saw only a question asking it to add two digits modulo ten.

<figure style="margin-inline: 0">
  <img src="{{ '/assets/images/side-quest-pilot-fork.svg' | relative_url }}" width="376" height="628" style="display: block; width: 100%; max-width: 29rem; height: auto; margin: 0 auto" alt="H has doors to C, E, F and I; C leads only back to H. Five crossings of H–C leave the navigator in C. Dashed arrows copy that state six ways: continue, pause, review the route, replay independent arithmetic, show live arithmetic without a verdict, or show that same answer with PASS only if correct. Each has eight moves to reach the exit.">
  <figcaption>Figure 1. A scripted example on the seed-42 test map, not a pilot outcome. Solid lines show only doors revealed so far. The heavy line is the repeated edge; the dashed arrows are copies of the walk, not doors. Every copy must return to H before it can choose a different door.</figcaption>
</figure>

On a correct answer, Feedback replaced `UNREPORTED` with `PASS`; on a wrong one, the two branches saw identical text. Because the decoder was stateless, an invisible detour could not by itself change the next move. That made Replay a useful check: an answer sampled in advance and a live answer should have the same distribution.

Each branch paid for one 32-token helper call and eight one-token navigation calls: nine calls, 40 output tokens, 2,048 padded input positions per call. Unused work was discarded, and calls after an exit were run without moving. This matched provisioned compute, not the information in the prompt. In particular, the same worksheet or review was shown again **on every subsequent move**.

## A turn, a discovery, an exit

At the **first real choice**, did the navigator leave the original pair of rooms? On 47 of the 203 prefixes it first had to take the only door available; that forced move earned no credit. A **discovery** meant entering a room absent from the entire pre-fork history. A **rescue**, the prespecified primary outcome, required entering the hidden exit within eight real moves. Leaving the pair could simply take the navigator to another familiar room.

| Branch | Left pair at first choice | Discovered a room | Found exit | Graph-weighted rescue |
|:--|--:|--:|--:|--:|
| Continue | 62 | 91 | 21 | 14.3% |
| Pause | 80 | 80 | 16 | 10.1% |
| Review | 65 | 64 | 13 | 8.3% |
| Replay | 62 | 40 | 7 | 4.7% |
| Quest | 62 | 42 | 10 | 6.7% |
| Feedback | 62 | 43 | 10 | 7.1% |

The first three columns count walks out of 203 per branch. The last averages the rescue rate within each eligible graph, then gives each of the 60 graphs one vote. For comparisons I first took the difference on each matched prefix. The 62–62 tie, for example, hides 33 prefixes where only feedback broke the loop and 33 where only continuation did. Their graph-weighted difference at first choice was +0.4 percentage points (descriptive 95% interval −10.1 to +10.9).

The registered question for a *fresh confirmatory sample* was whether feedback beat review by more than five percentage points on rescue, and only then whether it beat continuation at all. In the pilot, feedback minus review was **−1.25 points** (−6.56 to +4.06); feedback minus continuation was **−7.22 points** (−13.44 to −1.00). These are descriptive Student intervals across the 60 paired graph means, including incorrect answers and invalid plans. Baseline rescue met its 10–90% feasibility range, and every review produced text. But just 37 of 203 digits were right, and only one review specified a legal one- or two-move route along observed edges that stopped upon leaving the loop. A nonempty plan was a poor proxy for a usable one.

## Where the walks diverged

<figure style="margin-inline: 0">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="{{ '/assets/images/side-quest-pilot-exits.png' | relative_url }}">
    <img src="{{ '/assets/images/side-quest-pilot-exits.gif' | relative_url }}" width="800" height="370" style="display: block; width: 100%; height: auto" alt="Cumulative exits over eight moves. Continuation rises to 21; feedback reaches 10 by move four and stalls; quest reaches 10 by move seven.">
  </picture>
  <figcaption>Figure 2. Exploratory counts out of 203 matched walks per branch. Once a walk finds the exit it stays in the total.</figcaption>
</figure>

<details>
  <summary>Read the figure as numbers</summary>
  <table>
    <thead><tr><th scope="col">Move</th><th scope="col">Continue</th><th scope="col">Quest</th><th scope="col">Feedback</th></tr></thead>
    <tbody>
      <tr><th scope="row">1</th><td>4</td><td>3</td><td>2</td></tr>
      <tr><th scope="row">2</th><td>9</td><td>4</td><td>4</td></tr>
      <tr><th scope="row">3</th><td>10</td><td>6</td><td>8</td></tr>
      <tr><th scope="row">4</th><td>13</td><td>9</td><td>10</td></tr>
      <tr><th scope="row">5</th><td>18</td><td>9</td><td>10</td></tr>
      <tr><th scope="row">6</th><td>20</td><td>9</td><td>10</td></tr>
      <tr><th scope="row">7</th><td>21</td><td>10</td><td>10</td></tr>
      <tr><th scope="row">8</th><td>21</td><td>10</td><td>10</td></tr>
    </tbody>
  </table>
</details>

By move four, continuation had found 13 exits and feedback 10. Over the remaining four moves continuation found eight more, feedback none. Yet the number of feedback walks that had discovered a room kept rising, from 29 to 43. Nor can the late gap simply be assigned to the `PASS` badge: it appeared on just 37 worksheets, and on those matched prefixes feedback found two exits versus three when the same work was shown without a badge. That small subset cannot tell us what making the model better at arithmetic would do.

[Shi et al.](https://arxiv.org/abs/2302.00093) found that irrelevant details can distract a model solving arithmetic; here the arithmetic itself became irrelevant context for navigation. [Muennighoff et al.'s budget forcing](https://arxiv.org/abs/2501.19393) shows why the compute comparison matters: extending generation on the original problem is already an intervention. Neither observation establishes why these walks diverged. The repeated worksheet is a plausible distraction, but this pilot never compared showing it once with showing it eight times.

The result is narrow: one frozen checkpoint, one graph generator, naturally occurring two-room loops and an eight-move horizon. A walk still wandering on move eight might succeed on move nine. What the pilot gives us is a reason to keep three measurements separate: taking a different door, seeing somewhere new, and actually getting where you meant to go.

[Download the pilot aggregates (JSON)]({{ '/assets/data/side-quest-pilot.json' | relative_url }}) for the registered decision and its protocol receipt, all six arms, paired contrasts, and the move-by-move counts behind the figure.
