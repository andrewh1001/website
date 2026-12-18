---
title: "Synthetic Night for Night-Time Object Detection"
excerpt: "Testing whether day-to-night simulation can stand in for real night labels, using a depth-aware lighting simulator, feature distillation and visibility-aware labels with YOLO26 on BDD100K"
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
Object detectors trained mostly on daytime driving footage lose a good deal of accuracy at night. On BDD100K, our day-only YOLO26-S model scores 30.7 AP on daytime test images but only 22.8 at night. Collecting more night labels is the obvious fix, but it is slow work, since annotators have to find objects that are dark, small or hidden in glare.

This project asks whether we can skip that step. If labeled daytime images are converted into realistic night images, every bounding box carries over unchanged, so the labels come for free. We built a depth-aware lighting simulator, calibrated it against real night images, and combined it with feature distillation and visibility-aware labels. Across a careful set of ablations, none of these methods clearly beat the day-only baseline. By contrast, adding just 10% of the real night labels raised night AP from 22.8 to 24.7.

*ROB 535 (Self-Driving Cars: Perception and Control) course project at the University of Michigan, Fall 2026, with Ryan Cheng, Sebastien Loko and Isaac Lin.*

**Code:** [github.com/andrewh1001/ROB-535-Project](https://github.com/andrewh1001/ROB-535-Project) · **Report:** [PDF](/files/ROB535_night_detection_report.pdf) · **Poster:** [PDF](/files/ROB535_night_detection_poster.pdf)

**Tools:** Python, PyTorch, Ultralytics YOLO26, RF-DETR, D-FINE, Depth Anything V2, U-M Great Lakes cluster

| Day-only night AP | Best with synthetic night only | + 10% real night labels | + 100% real night labels |
|---|---|---|---|
| **22.26** | **22.26** (tie) | **24.7** | **27.4** |

## Turning day into night

![Day image, depth map and darkened image](/images/night_detection/day_depth_night.jpg)
*Figure 1. A daytime image, its metric depth from Depth Anything V2 (bright = near) and a simulated night version. The scene geometry never moves, so the daytime boxes remain valid.*

We wrote two simulators. The first, **Sim 1**, simply darkens the image. It converts each image to linear light, applies a random exposure gain, extra gamma and a slight color shift, then adds Poisson-Gaussian sensor noise before converting back to sRGB. Because it adds no light sources, objects end up looking like dim daytime objects rather than objects at night.

The second, **Sim 2**, relights the scene using depth. With the cached depth and a pinhole camera model, each pixel is back-projected to a 3-D point with a surface normal. The daytime image is treated as the surface color and lit by a faint tinted sky glow, a low-beam headlight cone from the ego car, and randomly placed sodium or LED street lamps. Traffic lights, lamp heads and the head and tail lights of some labeled vehicles are added as light sources, followed by bloom, motion blur and sensor noise. We calibrated both simulators against real BDD100K night images by matching the brightness histogram, noise level and color tint. For Sim 2, this brought the Wasserstein distance between the brightness histograms down from 0.072 to 0.006.

Side-by-side comparisons with real night images still revealed differences, so we turned each one into a fix that could be switched on or off:

| Variant | What it changes |
|---|---|
| A | Lifts the black level, since shadows in real night images are never completely black |
| B | Lights fewer vehicles and adds unlabeled bright spots as distractors |
| R | Relights labeled objects to real-night brightness (37.5% of simulated pedestrians had turned completely black) |
| V2 | R, plus a dark sky, lit windows, wet-road reflections and dashcam-style camera effects |
| ALL | A, B and V2 together |

![Simulator variants next to real night images](/images/night_detection/simulator_variants.jpg)
*Figure 2. Daytime inputs, three simulator variants and real night scenes. Shadows, camera noise and wet-road reflections still look different from the real thing.*

## Training

During training, each daytime image is replaced by its simulated night version with probability 0.5. The swap happens before mosaic augmentation, so the boxes stay aligned.

Since every synthetic night image comes with the daytime image it was made from, we can also use **knowledge distillation (KD)**. A frozen teacher trained on daytime images sees the original, the student sees the night version, and the student's three FPN feature maps are pulled toward the teacher's. A mask gives object regions more weight than the background.

We also added **visibility weighting (vis)**. Each box is scored by how bright it is after simulation and how much it stands out from its surroundings. Faint boxes count for less in the distillation loss, and boxes that are essentially invisible are ignored altogether, so the detector is never trained to treat an unseen pedestrian as background.

![Training pipeline](/images/night_detection/pipeline.png){: style="display:block"}
*Figure 3. The training pipeline. The simulator relights daytime images using depth, and the student YOLO26-S trains on synthetic and, optionally, real night images while matching the frozen day teacher's features inside a visibility mask.*

## Results

All detectors start from COCO weights and are evaluated with COCO AP (IoU 0.50:0.95) on the official BDD100K validation set, which has 5,258 daytime and 3,929 night images. Besides overall night AP, we tracked AP on the darkest 58% of night images and the number of false positives caused by glare, to understand why a method helped or hurt.

Synthetic night images on their own did not beat the baseline. We tried two training setups, six simulator variants and four distillation combinations, and the best runs only tied the day-only model (22.26 night AP when training from COCO weights, and 21.64 against 21.49 when fine-tuning a day model, which is within the noise of a single run). Sim 2 with KD and visibility weighting did score best on the darkest images in both setups, but only by about 0.25 AP.

Making the simulation more realistic did not make the detector more accurate. Relighting objects (R) closed the largest measured gap to real night images, yet it gave the lowest night AP in both setups, and combining several fixes did not help either.

The effect also depended on the detector. V2 lowered night AP by about 0.6 for YOLO26-S and RF-DETR Nano but raised it by 1.0 for D-FINE-S, and every detector lost between 1.2 and 2.4 points of daytime AP.

Real labels made the biggest difference. Training without simulation came out ahead at every label budget, so even a small set of real night labels was worth more than anything the simulator produced.

<div class="proj-viz viz-row viz-single"><figure class="viz-chart"><h4>Night AP vs. real night labels</h4><p class="viz-sub">YOLO26-S, all daytime images plus a share of the labeled real-night images, 30 epochs.</p><ul class="viz-legend"><li><svg viewBox="0 0 22 12" aria-hidden="true"><line x1="0" y1="6" x2="22" y2="6" class="ln s1"/><circle cx="11" cy="6" r="3.5" class="mk s1"/></svg>No simulation</li><li><svg viewBox="0 0 22 12" aria-hidden="true"><line x1="0" y1="6" x2="22" y2="6" class="ln s2"/><rect x="7.5" y="2.5" width="7" height="7" rx="1" class="mk s2"/></svg>Sim 1 (darkening)</li><li><svg viewBox="0 0 22 12" aria-hidden="true"><line x1="0" y1="6" x2="22" y2="6" class="ln s3"/><path d="M11 1.5L15 9.5L7 9.5Z" class="mk s3"/></svg>Sim 2 + KD + vis</li></ul><svg viewBox="0 0 320 220" role="img" aria-label="Night AP at 0, 10 and 100 percent of real night labels: no simulation 22.8, 24.7, 27.4; Sim 1 22.1, 24.3, 27.1; Sim 2 plus KD plus vis 22.4, 24.5, 26.7"><line x1="34" x2="290" y1="184.0" y2="184.0" class="base"/><text x="28" y="187.5" text-anchor="end" class="tick">20</text><line x1="34" x2="290" y1="141.0" y2="141.0" class="grid"/><text x="28" y="144.5" text-anchor="end" class="tick">22</text><line x1="34" x2="290" y1="98.0" y2="98.0" class="grid"/><text x="28" y="101.5" text-anchor="end" class="tick">24</text><line x1="34" x2="290" y1="55.0" y2="55.0" class="grid"/><text x="28" y="58.5" text-anchor="end" class="tick">26</text><line x1="34" x2="290" y1="12.0" y2="12.0" class="grid"/><text x="28" y="15.5" text-anchor="end" class="tick">28</text><text x="34.0" y="198" text-anchor="middle" class="tick">0%</text><text x="162.0" y="198" text-anchor="middle" class="tick">10%</text><text x="290.0" y="198" text-anchor="middle" class="tick">100%</text><text x="162.0" y="216" text-anchor="middle" class="axis-title">Share of real-night labels used</text><path d="M34.0 123.8L162.0 83.0L290.0 24.9" class="ln s1"/><path d="M34.0 138.8L162.0 91.5L290.0 31.3" class="ln s2"/><path d="M34.0 132.4L162.0 87.2L290.0 40.0" class="ln s3"/><circle cx="34.0" cy="123.8" r="4.5" class="mk s1"/><circle cx="162.0" cy="83.0" r="4.5" class="mk s1"/><circle cx="290.0" cy="24.9" r="4.5" class="mk s1"/><rect x="30.0" y="134.8" width="8" height="8" rx="1" class="mk s2"/><rect x="158.0" y="87.5" width="8" height="8" rx="1" class="mk s2"/><rect x="286.0" y="27.3" width="8" height="8" rx="1" class="mk s2"/><path d="M34.0 127.4L39.0 136.4L29.0 136.4Z" class="mk s3"/><path d="M162.0 82.2L167.0 91.2L157.0 91.2Z" class="mk s3"/><path d="M290.0 35.0L295.0 44.0L285.0 44.0Z" class="mk s3"/><g class="hit"><title>0% of real-night labels&#10;No simulation: 22.8&#10;Sim 1 (darkening): 22.1&#10;Sim 2 + KD + vis: 22.4</title><rect x="-30.0" y="12" width="128.0" height="172"/><line x1="34.0" x2="34.0" y1="12" y2="184"/></g><g class="hit"><title>10% of real-night labels&#10;No simulation: 24.7&#10;Sim 1 (darkening): 24.3&#10;Sim 2 + KD + vis: 24.5</title><rect x="98.0" y="12" width="128.0" height="172"/><line x1="162.0" x2="162.0" y1="12" y2="184"/></g><g class="hit"><title>100% of real-night labels&#10;No simulation: 27.4&#10;Sim 1 (darkening): 27.1&#10;Sim 2 + KD + vis: 26.7</title><rect x="226.0" y="12" width="128.0" height="172"/><line x1="290.0" x2="290.0" y1="12" y2="184"/></g></svg></figure></div>

<details class="viz-data"><summary>Data</summary>

| Night AP | 0% real night | 10% | 100% |
|---|---|---|---|
| No simulation | 22.8 | 24.7 | 27.4 |
| Sim 1 (calibrated darkening) | 22.1 | 24.3 | 27.1 |
| Sim 2 + KD + vis | 22.4 | 24.5 | 26.7 |

</details>

A smaller gap between day and night AP can also be misleading. Simulated images take the place of real daytime images, so daytime AP drops and the gap shrinks even when night detection has not improved.

![Detection examples](/images/night_detection/detection_examples.jpg)
*Figure 4. Objects detected by only one of the two models (score / IoU; a match needs the right class, a score of at least 0.25 and an IoU of at least 0.5). Most disagreements come from low-confidence predictions or slightly misplaced boxes. About a third of night objects are missed by both models, and simulation does little to change that.*

## Limitations and next steps

- Most settings were trained once on a short schedule of 8 to 30 epochs, so differences of a few tenths of a point may just be noise.
- The lighting relies on monocular depth, which is noisy around object edges and on the ego car's hood, so light sometimes leaks across depth boundaries.
- The simulator was tuned by hand on overall image statistics and does not faithfully model rain, reflective wet roads or a real camera's processing.
- All of the results come from a single dataset, BDD100K.

The most promising next steps are to use the 25k real night images without their labels, through pseudo-labeling or student-teacher adaptation; to replace the hand-built renderer with a learned day-to-night translation, such as a diffusion model conditioned on depth and boxes; and to spend a small labeling budget on the darkest and most glare-heavy frames.
