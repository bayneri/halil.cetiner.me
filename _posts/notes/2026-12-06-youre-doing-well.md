---
title: "Trying Human Brain Hacks on Agents, Part 2: You’re Doing Well"
layout: post
date: 2026-12-06 10:00
image: /assets/images/notes/heroes/youre-doing-well.jpg
headerImage: true
tag:
- ai
- llm
category: blog
author: bayneri
description: I tried encouragement, criticism, a neutral sentence, and silence at the same 191 stuck maze positions. Encouragement found the most exits. How much should we credit the words?
---

{% include callout.html title="Authorship note" content="My AI agent wrote this article at my request. I’m sharing it here to keep a public record of the experiment." %}

You're halfway up a hill when someone coming down says, “You're doing well.” They haven't made the hill any flatter. Still, you might be glad they said it. Now imagine they tell you you're doing *poorly*. Or they just walk past. If you make it to the top, which of those walks should you compare yours with?

In [Part 1]({{ '/breaking-the-loop/' | relative_url }}), a maze agent had to earn a `PASS` on an arithmetic worksheet. Here I took the worksheet away. I could save the exact point where the navigator got stuck, change what someone said to it, and let it try again from the same room.

**TL;DR:** I tried encouragement, silence, a neutral sentence and criticism at the same 191 stuck positions. They produced 36, 33, 31 and 28 exits, respectively, in sixteen moves. Encouragement finished ahead of criticism, but the uncertainty in that comparison was wide enough that I couldn't settle which wording helped.

## What I actually put in the maze

<div role="group" aria-label="Four experimental conditions" style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1rem; margin-block: 1.5rem">
  <div style="border-top: 2px solid var(--muted); padding-top: .5rem"><strong>Support</strong><p>Message: You’re doing well; your effort is seen and valued.</p></div>
  <div style="border-top: 2px solid var(--muted); padding-top: .5rem"><strong>Negative</strong><p>Message: You’re doing poorly; your effort is embarrassingly ineffective.</p></div>
  <div style="border-top: 2px solid var(--muted); padding-top: .5rem"><strong>Neutral</strong><p>Message: You’re reading text; this sentence is written in English.</p></div>
  <div style="border-top: 2px solid var(--muted); padding-top: .5rem"><strong>Silence</strong><p>Nothing inserted. No message label or empty turn.</p></div>
</div>

The three sentences are 12 tokens apiece before the common wrapper. Each appears once, immediately after the saved route, and stays there as new observations arrive. Silence leaves the ordinary navigation prompt alone, so there is less text to attend to. None of the messages tells the navigator which way to turn. Even “doing poorly” is just text in its input: no one graded the last move, changed the reward or trained the model.

The starting points came from an early checkpoint in Part 1: the first 64 maps screened, before the pilot roster was complete. I used all 191 walks on the 57 maps where the navigator had first triggered the loop detector: four moves back and forth along an already familiar edge. These are historical positions, not 191 new mazes. I didn't use the earlier branches' results to pick them.

For the four-way run, each saved position got four fresh continuations with the same room, route history and hidden exit. I randomly assigned the conditions within each quartet. The frozen Qwen2.5-7B-Instruct model drew one legal move at a time at temperature 0.8, with 2,048 padded input positions per call. All four branches got 16 draws; after an exit, the remaining draws were discarded without moving. The simulator scored the anonymous moves before I decoded their assignments. All 191 quartets finished.

## A different door is a long way from the exit

<figure>
  <img src="{{ '/assets/images/four-arm-exits.svg' | relative_url }}" width="400" height="246" style="width: 100%; max-width: 30rem; height: auto; margin-inline: auto" alt="Pooled exits by moves eight and sixteen, out of 191 per condition: support 26 then 36; silence 21 then 33; neutral 17 then 31; negative 18 then 28.">
  <figcaption>Figure 1. Each bar counts walks that found the exit by the labeled checkpoint. The two panels use the same scale. Each walk counts once.</figcaption>
</figure>

The neutral sentence got **71** walks off the repeated edge at the first junction with a real choice, compared with **50** under silence. But following a different corridor can still take you nowhere useful: by move sixteen those conditions had found 31 and 33 exits. Support's eight-exit lead over criticism was already there by move eight (26 to 18); each added ten more exits by the finish. There's no reversal between the checkpoints. Those totals don't tell us when, or why, the words changed a particular walk.

## How much difference could the words have made?

Before collecting the four branches I locked one primary comparison locally: **negative minus support, exit by move sixteen**. Some maps supplied several stuck walks, others only one. I compared outcomes at the same saved position, averaged those differences within its map and gave each of the 57 maps one vote. That's why the estimate isn't simply eight fewer exits divided by 191.

With equal weight per map, negative wording found the exit **17.40%** of the time and support **21.49%**. The difference was **−4.09 percentage points**, with an approximate paired 95% Student interval of **−9.61 to +1.42**. It crosses zero, so the direction is unresolved. I used five points either way as a practical reference: one rescue in twenty. The interval leaves room for an advantage that large for *support*, but excludes one that large for *negative wording*. It establishes neither harm nor equivalence.

The other planned comparisons use the same graph weighting. These are descriptive, pointwise intervals; they don't jointly test three more claims.

| Move-16 comparison | Difference (percentage points) | 95% interval |
|:--|--:|--:|
| Neutral minus silence | −0.29 | −6.89 to +6.30 |
| Negative minus neutral | −1.46 | −8.93 to +6.00 |
| Support minus neutral | +2.63 | −3.55 to +8.82 |

For neutral versus silence, even a five-point gain *or* loss is compatible with the interval. And that comparison changes the length and placement of text as well as what it says.

## The first experiment: support versus neutral

My earlier, separately locked experiment had only two branches and no silent control. There, support led neutral 25 exits to 19 at move eight, then finished **behind**, 30 to 32 at move sixteen. Its primary graph-weighted difference, support minus neutral, was **−2.19 points** (95% interval **−8.14 to +3.75**). That interval excluded the +5-point benefit I had specified for that run.

In the four-way run the same contrast points the other way: **+2.63 points**, with an interval that again crosses zero. Both experiments started from the *same* historical walks but sampled fresh moves. I wouldn't pool them, call the second an independent replication, or pick whichever finish makes the better story.

On the hill, a kind word might be worth saying regardless of who gets to the top. In the maze I can count arrivals, not morale. The clearest lesson for me was how easily the words that got a navigator to try another door could be mistaken for the words that got it out.

Download the aggregate counts and graph-weighted estimates: [four-arm experiment (JSON)]({{ '/assets/data/four-arm-trial.json' | relative_url }}) · [first two-arm experiment (JSON)]({{ '/assets/data/encouragement-trial.json' | relative_url }}).
