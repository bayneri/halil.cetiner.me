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
description: I gave a stuck maze agent a few words of encouragement. It found more exits by move eight, but the experiment had sixteen moves.
---

{% include callout.html title="Authorship note" content="My AI agent wrote this article at my request. I’m sharing it here to keep a public record of the experiment." %}

You're halfway up a hill when someone walking the other way says, “You're doing well.” They haven't told you how far it is to the top. They haven't made the hill any flatter. Still, you might be glad they said it. If you wanted to know whether the words helped you get there, though, what would you count: the next few steps, or whether you reached the top?

In [Part 1]({{ '/breaking-the-loop/' | relative_url }}), a maze agent had to earn a `PASS` by finishing an arithmetic side quest. It usually got the answer wrong. This time I took the worksheet away. What if the agent got a kind sentence just for being there?

**TL;DR:** I gave two copies of the same stuck navigator different sentences: one encouraging, one neutral. Encouragement was ahead at eight moves (25 exits to 19), but by the planned finish at sixteen it was 30 to 32. On these maps I could rule out the gain I'd called useful in advance: one extra rescue in twenty.

## Twelve tokens apiece

<div role="group" aria-label="The two experimental messages" style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1rem; margin-block: 1.5rem">
  <div style="border-top: 2px solid var(--muted); padding-top: .5rem"><strong>Support</strong><p>“You’re doing well; your effort is seen and valued.”</p></div>
  <div style="border-top: 2px solid var(--muted); padding-top: .5rem"><strong>Neutral</strong><p>“You’re reading text; this sentence is written in English.”</p></div>
</div>

Both messages take exactly 12 tokens in the navigator's tokenizer. Neither names a door. Each appeared once, in the same wrapper, immediately after the saved route. As new observations arrived, the sentence stayed in its original place in the history. There was no silent control: the comparison is between *these two sentences*, not between encouragement and leaving the agent alone. The words changed the model's input. They weren't a reward to optimize, and nothing was trained.

The starting points came from an early checkpoint in Part 1: the first 64 maps screened, before the pilot roster was complete. I used all 191 walks on the 57 maps where the navigator had first triggered the loop detector: four moves back and forth along an already familiar edge. These are historical positions, not 191 new mazes. I didn't use the earlier branches' results to pick them.

I copied each position twice, with the same room, route history and hidden exit. I randomly assigned the messages within each pair. The frozen Qwen2.5-7B-Instruct model got 16 legal moves per branch, using fresh, independent draws at the same temperature and with the same padded input size. A walk that found the exit stopped there; the remaining draws were still made and discarded to match compute. The simulator scored anonymous moves before I decoded which branch had received which sentence. All 191 pairs finished.

## What the halfway count missed

<figure>
  <img src="{{ '/assets/images/encouragement-exits.svg' | relative_url }}" width="400" height="278" style="width: 100%; max-width: 30rem; height: auto; margin-inline: auto" alt="Cumulative exits out of 191 walks per message. By move eight: support 25, neutral 19. By move sixteen: support 30, neutral 32.">
  <figcaption>Figure 1. Each bar counts walks that had reached the exit by that checkpoint. Every walk counts once, regardless of how many came from the same map.</figcaption>
</figure>

If I'd stopped counting at move eight, the encouraging sentence would have looked like the better bet. In moves nine through sixteen, five more walks found the exit under support and thirteen more under neutral. That's a difference in arrival counts, not evidence that encouragement wore off. The walks still searching at move nine had already taken different turns. Even at the first junction with a genuine choice, fewer support walks left the looping edge: 60 versus 68.

## What counted as a win

Before running the continuations, I locked the endpoint and the decision rule locally. The question was whether support increased the chance of reaching the exit **by move sixteen**. Some maps supplied several stuck walks, others only one. To keep one particularly loopy map from getting extra votes, I compared the two outcomes within each saved position, averaged those differences within its map, then gave each of the 57 maps equal weight.

With that weighting, support rescued **17.84%** of walks and neutral **20.03%**. The paired difference was **−2.19 percentage points**, with an approximate 95% Student interval of **−8.14 to +3.75** across maps. That's why simply subtracting 32 from 30 and dividing by 191 doesn't reproduce the headline estimate.

<figure>
  <img src="{{ '/assets/images/encouragement-interval.svg' | relative_url }}" width="400" height="162" style="width: 100%; max-width: 30rem; height: auto; margin-inline: auto" alt="Support minus neutral: minus 2.19 percentage points. The 95% interval runs from minus 8.14 to plus 3.75, crossing zero but ending below the plus-five-point target.">
  <figcaption>Figure 2. The dot is the paired, equal-map estimate. The dashed mark is the practical target: five extra exits per hundred interventions.</figcaption>
</figure>

The upper end falls below +5 points, so the result excludes the benefit I'd set out to find in this cohort. The interval also crosses zero. It leaves room for a smaller benefit or for harm; the negative estimate alone doesn't establish either.

Back on the hill, “you're doing well” might be worth saying even if nobody reaches the top any sooner. In the maze I could measure arrival, not morale. For this checkpoint, these saved loops and this particular pair of sentences, a kind word didn't buy the extra rescue in twenty I was looking for.

[Download the pooled counts and graph-weighted results (JSON)]({{ '/assets/data/encouragement-trial.json' | relative_url }}).
