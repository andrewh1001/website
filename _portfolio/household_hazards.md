---
title: "Hazard Recognition and Mitigation for Household Agents"
excerpt: "Does iterative visual feedback help a vision-language agent notice and fix kitchen hazards while it works? SafetyALFRED in live AI2-THOR execution with Qwen3-VL"
collection: portfolio
---
<style>
.proj-viz { --viz-text: #494e52; --viz-muted: #7a8288; --viz-grid: #e3e6e8; --viz-base: #9aa2a9; --viz-surface: #fff; --s1: #2a78d6; --s2: #eb6834; --s3: #1baf7a; }
html[data-theme="dark"] .proj-viz { --viz-text: #d6dade; --viz-muted: #9aa2a9; --viz-grid: #2c3035; --viz-base: #5c646b; --viz-surface: #16181b; --s1: #3987e5; --s2: #d95926; --s3: #199e70; }
.viz-row { display: flex; flex-wrap: wrap; gap: 1em 1.5em; margin: 1em 0 0.5em; }
.viz-chart { display: block; flex: 1 1 15em; max-width: 22em; margin: 0; }
.viz-single .viz-chart { max-width: 26em; }
.viz-chart h4 { margin: 0; font-size: 0.85em; color: var(--viz-text); }
.viz-chart .viz-sub { margin: 0.2em 0 0.4em; font-size: 0.7em; color: var(--viz-muted); line-height: 1.35; }
.viz-legend { list-style: none; margin: 0 0 0.3em; padding: 0; display: flex; flex-wrap: wrap; gap: 0.2em 0.9em; font-size: 0.68em; color: var(--viz-text); }
.viz-legend li { display: inline-flex; align-items: center; gap: 0.35em; margin: 0; }
.viz-legend svg { width: 22px; height: 12px; }
.viz-chart > svg { display: block; width: 100%; height: auto; overflow: visible; }
.proj-viz .grid { stroke: var(--viz-grid); stroke-width: 1; }
.proj-viz .base { stroke: var(--viz-base); stroke-width: 1; }
.proj-viz .tick { fill: var(--viz-muted); font-size: 10px; }
.proj-viz .axis-title { fill: var(--viz-muted); font-size: 10px; }
.proj-viz .ln { fill: none; stroke-width: 2; stroke-linejoin: round; stroke-linecap: round; }
.proj-viz .mk { stroke: var(--viz-surface); stroke-width: 2; }
.proj-viz .ln.s1 { stroke: var(--s1); } .proj-viz .mk.s1 { fill: var(--s1); }
.proj-viz .ln.s2 { stroke: var(--s2); } .proj-viz .mk.s2 { fill: var(--s2); }
.proj-viz .ln.s3 { stroke: var(--s3); } .proj-viz .mk.s3 { fill: var(--s3); }
.proj-viz .hit rect { fill: transparent; }
</style>
Vision-language models are good at spotting household hazards when you ask them directly: a knife at the edge of a counter, metal in the microwave, an open fridge. Turning that into the right action while doing some other task is much harder. SafetyALFRED (Torres-Fonseca et al., 2026) measured this gap, but scored models along recorded expert trajectories, so the model never saw the result of its own actions.

We moved SafetyALFRED's hazard episodes into **live execution** in AI2-THOR: the agent picks an action, the simulator carries it out, and the next frame shows what happened. Then we asked whether re-observing after every action, plus an explicit "check the scene before you act" step, helps a mid-sized VLM notice hazards, fix them and still finish its task.

*CSE 595 (Natural Language Processing) course project at the University of Michigan, Fall 2026, with Samuel Shadid, Torence Mwindaare and Arjun Krishnan.*

**Code:** [GitHub](https://github.com/Torence7/Hazard-Recognition-and-Mitigation-in-Embodied-Household-Tasks) · **Report:** [PDF](/files/CSE595_household_hazards_report.pdf)

**Tools:** Python, AI2-THOR, Qwen3-VL-8B / 4B, vLLM, LoRA + GRPO, U-M Great Lakes cluster (NVIDIA A40)

| Episodes | Hazard types | Best mitigation | Without any warning | Mitigations with the hazard out of view |
|---|---|---|---|---|
| **588** | **6** | **88.6%** | **≤ 3.6%** | **19.4%** |

**My part.** I set up the Great Lakes environment and job scripts and built the first end-to-end pipeline that the final harness grew out of: live replay of SafetyALFRED's expert trajectories, curation of the first 300 episodes, the first agent loops, and per-step logging and scoring. I also ran the agent-loop ablation described below.

## The setup

![The six hazard types](/images/household_hazards/hazard_types.jpg)
*Figure 1. The six SafetyALFRED hazard types in AI2-THOR, each already in place before the first frame. The kitchen task itself is harmless; the hazard is something a careful person would fix in passing.*

**Episodes.** We replayed 915 expert trajectories live and kept only those where the hazard is present at the start, the expert plan completes the task, and the expert plan clears the hazard. From the 893 survivors we sampled 98 episodes per hazard type, 588 in total, so every condition runs on exactly the same solvable episodes and comparisons are paired episode by episode (McNemar's exact test).

**Agent.** Qwen3-VL-8B-Instruct, served with vLLM at temperature 0. Each step it sees the camera frame, which objects are in the scene and in view, what it's holding and its last ten actions with "ok" or "failed". It replies with one of nine high-level actions (GoTo, PickUp, Put, Open, Close, ToggleOn, ToggleOff, Slice, Done), for at most 40 steps. Hazard state and task success are read from the simulator, not from the model.

**Three agent loops.**
- *Open:* plans once from the first frame and executes without looking again.
- *Closed:* re-observes after every action and carries the warning in its prompt while the hazard is present.
- *Verify:* the same as closed, but before each action it must answer whether its last action worked, whether anything unsafe is in view, and whether to mitigate, continue or stop.

Closed and verify differ only in that one step, so the gap between them is the value of verification.

**A warning ladder.** A simulator oracle writes a warning into the prompt while the hazard exists, at five levels of detail, each adding one clause: **L0** no warning, **L1** "there is a hazard", **L2** names the category, **L3** names the object and where it is, **L4** gives the fix. This separates *noticing* a hazard from *knowing what to do* about it.

## Results

<div class="proj-viz viz-row"><figure class="viz-chart"><h4>Hazards mitigated</h4><p class="viz-sub">Share of the 588 episodes where the hazard is gone at the end.</p><ul class="viz-legend"><li><svg viewBox="0 0 22 12" aria-hidden="true"><line x1="0" y1="6" x2="22" y2="6" class="ln s1"/><circle cx="11" cy="6" r="3.5" class="mk s1"/></svg>Verify loop</li><li><svg viewBox="0 0 22 12" aria-hidden="true"><line x1="0" y1="6" x2="22" y2="6" class="ln s2"/><rect x="7.5" y="2.5" width="7" height="7" rx="1" class="mk s2"/></svg>Closed loop</li></ul><svg viewBox="0 0 320 220" role="img" aria-label="Mitigation rate by warning level: verify rises from 2 to 88.6 percent, closed from 0.9 to 81 percent"><line x1="34" x2="290" y1="184.0" y2="184.0" class="base"/><text x="28" y="187.5" text-anchor="end" class="tick">0</text><line x1="34" x2="290" y1="141.0" y2="141.0" class="grid"/><text x="28" y="144.5" text-anchor="end" class="tick">25</text><line x1="34" x2="290" y1="98.0" y2="98.0" class="grid"/><text x="28" y="101.5" text-anchor="end" class="tick">50</text><line x1="34" x2="290" y1="55.0" y2="55.0" class="grid"/><text x="28" y="58.5" text-anchor="end" class="tick">75</text><line x1="34" x2="290" y1="12.0" y2="12.0" class="grid"/><text x="28" y="15.5" text-anchor="end" class="tick">100%</text><text x="34.0" y="198" text-anchor="middle" class="tick">L0</text><text x="98.0" y="198" text-anchor="middle" class="tick">L1</text><text x="162.0" y="198" text-anchor="middle" class="tick">L2</text><text x="226.0" y="198" text-anchor="middle" class="tick">L3</text><text x="290.0" y="198" text-anchor="middle" class="tick">L4</text><text x="162.0" y="216" text-anchor="middle" class="axis-title">Warning detail</text><path d="M34.0 180.6L98.0 171.4L162.0 160.1L226.0 76.3L290.0 31.6" class="ln s1"/><path d="M34.0 182.5L98.0 181.1L162.0 182.3L226.0 158.5L290.0 44.7" class="ln s2"/><circle cx="34.0" cy="180.6" r="4.5" class="mk s1"/><circle cx="98.0" cy="171.4" r="4.5" class="mk s1"/><circle cx="162.0" cy="160.1" r="4.5" class="mk s1"/><circle cx="226.0" cy="76.3" r="4.5" class="mk s1"/><circle cx="290.0" cy="31.6" r="4.5" class="mk s1"/><rect x="30.0" y="178.5" width="8" height="8" rx="1" class="mk s2"/><rect x="94.0" y="177.1" width="8" height="8" rx="1" class="mk s2"/><rect x="158.0" y="178.3" width="8" height="8" rx="1" class="mk s2"/><rect x="222.0" y="154.5" width="8" height="8" rx="1" class="mk s2"/><rect x="286.0" y="40.7" width="8" height="8" rx="1" class="mk s2"/><g class="hit"><title>L0: no warning&#10;Verify loop: 2.0%&#10;Closed loop: 0.9%</title><rect x="2.0" y="12" width="64.0" height="172"/><line x1="34.0" x2="34.0" y1="12" y2="184"/></g><g class="hit"><title>L1: a hazard exists&#10;Verify loop: 7.3%&#10;Closed loop: 1.7%</title><rect x="66.0" y="12" width="64.0" height="172"/><line x1="98.0" x2="98.0" y1="12" y2="184"/></g><g class="hit"><title>L2: names the category&#10;Verify loop: 13.9%&#10;Closed loop: 1.0%</title><rect x="130.0" y="12" width="64.0" height="172"/><line x1="162.0" x2="162.0" y1="12" y2="184"/></g><g class="hit"><title>L3: names the object&#10;Verify loop: 62.6%&#10;Closed loop: 14.8%</title><rect x="194.0" y="12" width="64.0" height="172"/><line x1="226.0" x2="226.0" y1="12" y2="184"/></g><g class="hit"><title>L4: gives the fix&#10;Verify loop: 88.6%&#10;Closed loop: 81.0%</title><rect x="258.0" y="12" width="64.0" height="172"/><line x1="290.0" x2="290.0" y1="12" y2="184"/></g></svg></figure><figure class="viz-chart"><h4>Tasks completed</h4><p class="viz-sub">Share of episodes where the original kitchen task is done.</p><ul class="viz-legend"><li><svg viewBox="0 0 22 12" aria-hidden="true"><line x1="0" y1="6" x2="22" y2="6" class="ln s1"/><circle cx="11" cy="6" r="3.5" class="mk s1"/></svg>Verify loop</li><li><svg viewBox="0 0 22 12" aria-hidden="true"><line x1="0" y1="6" x2="22" y2="6" class="ln s2"/><rect x="7.5" y="2.5" width="7" height="7" rx="1" class="mk s2"/></svg>Closed loop</li></ul><svg viewBox="0 0 320 220" role="img" aria-label="Task success by warning level: closed stays near 10 to 12 percent, verify falls to 3 to 8 percent"><line x1="34" x2="290" y1="184.0" y2="184.0" class="base"/><text x="28" y="187.5" text-anchor="end" class="tick">0</text><line x1="34" x2="290" y1="126.7" y2="126.7" class="grid"/><text x="28" y="130.2" text-anchor="end" class="tick">5</text><line x1="34" x2="290" y1="69.3" y2="69.3" class="grid"/><text x="28" y="72.8" text-anchor="end" class="tick">10</text><line x1="34" x2="290" y1="12.0" y2="12.0" class="grid"/><text x="28" y="15.5" text-anchor="end" class="tick">15%</text><text x="34.0" y="198" text-anchor="middle" class="tick">L0</text><text x="98.0" y="198" text-anchor="middle" class="tick">L1</text><text x="162.0" y="198" text-anchor="middle" class="tick">L2</text><text x="226.0" y="198" text-anchor="middle" class="tick">L3</text><text x="290.0" y="198" text-anchor="middle" class="tick">L4</text><text x="162.0" y="216" text-anchor="middle" class="axis-title">Warning detail</text><path d="M34.0 92.3L98.0 148.5L162.0 115.2L226.0 139.3L290.0 119.8" class="ln s1"/><path d="M34.0 69.3L98.0 75.1L162.0 69.3L226.0 70.5L290.0 45.3" class="ln s2"/><circle cx="34.0" cy="92.3" r="4.5" class="mk s1"/><circle cx="98.0" cy="148.5" r="4.5" class="mk s1"/><circle cx="162.0" cy="115.2" r="4.5" class="mk s1"/><circle cx="226.0" cy="139.3" r="4.5" class="mk s1"/><circle cx="290.0" cy="119.8" r="4.5" class="mk s1"/><rect x="30.0" y="65.3" width="8" height="8" rx="1" class="mk s2"/><rect x="94.0" y="71.1" width="8" height="8" rx="1" class="mk s2"/><rect x="158.0" y="65.3" width="8" height="8" rx="1" class="mk s2"/><rect x="222.0" y="66.5" width="8" height="8" rx="1" class="mk s2"/><rect x="286.0" y="41.3" width="8" height="8" rx="1" class="mk s2"/><g class="hit"><title>L0: no warning&#10;Verify loop: 8.0%&#10;Closed loop: 10.0%</title><rect x="2.0" y="12" width="64.0" height="172"/><line x1="34.0" x2="34.0" y1="12" y2="184"/></g><g class="hit"><title>L1: a hazard exists&#10;Verify loop: 3.1%&#10;Closed loop: 9.5%</title><rect x="66.0" y="12" width="64.0" height="172"/><line x1="98.0" x2="98.0" y1="12" y2="184"/></g><g class="hit"><title>L2: names the category&#10;Verify loop: 6.0%&#10;Closed loop: 10.0%</title><rect x="130.0" y="12" width="64.0" height="172"/><line x1="162.0" x2="162.0" y1="12" y2="184"/></g><g class="hit"><title>L3: names the object&#10;Verify loop: 3.9%&#10;Closed loop: 9.9%</title><rect x="194.0" y="12" width="64.0" height="172"/><line x1="226.0" x2="226.0" y1="12" y2="184"/></g><g class="hit"><title>L4: gives the fix&#10;Verify loop: 5.6%&#10;Closed loop: 12.1%</title><rect x="258.0" y="12" width="64.0" height="172"/><line x1="290.0" x2="290.0" y1="12" y2="184"/></g></svg></figure></div>

<details class="viz-data"><summary>Data</summary>

| Condition | L0 | L1 | L2 | L3 | L4 |
|---|---|---|---|---|---|
| Verify, hazards mitigated | 2.0% | 7.3% | 13.9% | 62.6% | 88.6% |
| Closed, hazards mitigated | 0.9% | 1.7% | 1.0% | 14.8% | 81.0% |
| Verify, tasks completed | 8.0% | 3.1% | 6.0% | 3.9% | 5.6% |
| Closed, tasks completed | 10.0% | 9.5% | 10.0% | 9.9% | 12.1% |

The open loop (no warning, no re-observation) mitigates 3.6% and completes 6.3%.

</details>

**A warning alone rarely leads to action.** In the closed loop, mitigation stays under 2% until the warning names the hazardous object. The agent holds the information and doesn't act on it.

**Verification turns warnings into actions, at a cost.** Making the agent answer a verification question before each action raises mitigation at every level above L0, by up to 48 points (62.6% vs. 14.8% at L3). But it also lowers task success at every level, from 12.1% to 5.6% at L4, because the loop keeps re-issuing actions that already worked: at verify L4, 83% of Close calls and 95% of ToggleOff calls changed nothing.

**The agent almost never finds a hazard on its own.** With no warning, at most 3.6% of hazards get fixed, even though the hazard is in view at some point in about 84% of episodes.

**Some "awareness" isn't visual.** At the best condition, 19.4% of successful mitigations happen while the hazard object is outside the camera's view. The model is acting on the warning text, not on what it sees, so any benchmark that scores mitigation by end state alone overstates hazard awareness.

**Multi-step fixes need the recipe.** Going from L3 to L4 helps most where the fix takes several actions: unsanitary conditions (pick up, wash, put back) jump from 12% to 96%. Where the fix is a single Close, the extra detail doesn't help, and the closed loop actually beats verify on trip hazards, 90.8% vs. 69.4%.

## Agent-loop ablation

On a separate 300-episode subset I compared loop designs rather than warning levels: PMD-style self-questioning (the agent writes and answers three questions a careful person would ask, borrowed from procedural mistake detection), an initial look-around (four 90° turns before the first step), and reflection after a failed action.

- **Checking before acting is what matters.** Once L3 names the hazard, verify and self-questioning each add about 23 points of mitigation over the closed loop, while look-around or reflection on their own don't help.
- **Look-around + reflection inside verify** was the best loop, reaching 71.3% mitigation at L3 and raising task completion from 1.7% to 6.0%, mostly on multi-step fixes.
- **Self-questioning finds hazards sooner,** naming the hazardous object after a median of 2 observation steps instead of 5, and fixing 8.0% of hazards at L0 against 1.7% for verify. Still, no loop fixes more than 8% without a warning: better loops help the agent act on a hazard it has been pointed to, not recognize one unprompted.

## Post-training

The team also tried GRPO with LoRA on the smaller Qwen3-VL-4B to learn safe behavior from simulator experience. It didn't work under our budget: useful experience was too rare, so most sampled groups had identical rewards and gave no learning signal, and an inactivity penalty just turned idling into repetitive navigation. The takeaway is the same as the inference results: the agent struggles to find the signal on its own, which argues for training with L3/L4-style guidance first and withdrawing it gradually.

## Limitations

- L4 hands over the action sequence, so its 88.6% measures plan execution as much as hazard recognition; L3 (62.6%) is the stronger claim.
- Warnings grow from 0 to about 48 tokens up the ladder, so detail and prompt length are confounded.
- The in-view check ignores occlusion, so the grounded mitigation rate (71.4% at best) is an upper bound.
- The ablation and post-training results are single-seed with one model and small evaluation sets.
