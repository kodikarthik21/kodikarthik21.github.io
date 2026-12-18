---
layout: project
title: Agentic Learning from Failure for Robust Humanoid VLA Policies
date_range: Sep 2026 – Dec 2026
description: One failed attempt, an AI agent's successful reference and an RL teacher turn a humanoid VLA that fails a pickup into one that succeeds, with no new teleoperated demos.
img: assets/img/irl_cover.jpg
importance: 1
methods: ["Reinforcement learning (hierarchical PPO teacher)", "Imitation learning (GR00T fine-tuning)", "Curriculum learning (reverse reference-state initialization)", "Agentic reference generation (GPT Astra)"]
tools: ["PyTorch", "MuJoCo", "RoboCasa", "GR00T N1.7", "SONIC whole-body controller", "Unitree G1"]
category: recent
related_publications: false
context: "Intro to Robot Learning (16-831), Fall 2026, Carnegie Mellon University"
team:
  - name: Karthik Srinivasan
  - name: Narayanan Palghat Parameswaran
  - name: Kushal Agarwal
  - name: Shreenabh Agrawal
  - name: Jaskaran Walia
advisor_label: Instructor
advisors:
  - name: Prof. Guanya Shi
    url: https://www.gshi.me/
    role: Robotics Institute, CMU
---

**Stack:** Python, PyTorch, MuJoCo (RoboCasa), Unitree G1 with Dex3 hands, GR00T N1.7 (VLA), SONIC whole-body controller, GPT Astra

---

## Overview

Improving a humanoid VLA on a task it fails usually means collecting new teleoperated demonstrations. We asked whether simulation can supply that experience instead, starting from a single failed attempt.

The task: a Unitree G1 must lift a statue and hold it near a target within 10 seconds. Pretrained GR00T N1.7 fails every attempt. Our loop turns that failure into a working policy: **0% → 83% success**.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/irl_pipeline.jpg" title="Overall pipeline" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">The loop: an AI agent writes one successful reference, an RL teacher learns it and practises it under variations, and its successful rollouts fine-tune GR00T.</div>

---

## How It Works

### 1. One successful reference from an agent
Given the failed rollout and access to the whole-body controller, GPT Astra writes motion code, runs it in simulation and revises it until the humanoid lifts the statue. We keep the robot and object states along that trajectory.

<div class="row mt-2">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/irl_agent_reference.jpg" title="Agent-made reference" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">The agent's successful reference pickup.</div>

### 2. Hierarchical RL teacher
A PPO policy commands the frozen SONIC whole-body controller through its 64-D motion latent, plus an open/close command per hand. Commanding SONIC worked where direct joint control never learned.

<div class="row mt-2">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/irl_hierarchical_controller.jpg" title="Hierarchical controller" class="img-fluid rounded z-depth-1" %}
    </div>
</div>

### 3. Two-stage training with a reverse curriculum
Stage 1 tracks the agent's reference with dense rewards. Episodes start late in the reference (reverse reference-state initialization), so the teacher practises finishing the lift first, and the start moves earlier as success improves. Stage 2 drops the reference and makes the teacher robust: the statue's start position grows from 3 to 10 cm away, and its mass varies.

<div class="row mt-2">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/irl_backward_curriculum.jpg" title="Reverse curriculum" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Reverse curriculum: start late in the reference, move earlier as the teacher succeeds.</div>

### 4. Fine-tune the VLA
The teacher's 1,398 successful rollouts fine-tune GR00T N1.7 by imitation learning (flow matching), with its vision-language backbone frozen.

---

## Results

<div class="video-container">
  <video src="{{ '/assets/video/irl_original_scene.mp4' | relative_url }}" controls muted playsinline preload="metadata" style="width:100%;display:block;"></video>
</div>
<div class="caption">Original scene: pretrained GR00T vs RL teacher vs fine-tuned GR00T.</div>

Success rate of pretrained vs fine-tuned GR00T. In the displaced tests, the statue's initial position is moved by 2, 5 or 8 cm from where it was in the original scene, in a random direction.

| Statue's initial position | Pretrained GR00T | Fine-tuned GR00T |
|---|---|---|
| Original position | 0/5 | 5/5 |
| Moved 2 cm (random direction) | 0/4 | 4/4 |
| Moved 5 cm (random direction) | 0/4 | 3/4 |
| Moved 8 cm (random direction) | 0/4 | 2/4 |

<div class="video-container">
  <video src="{{ '/assets/video/irl_5cm_forward.mp4' | relative_url }}" controls muted playsinline preload="metadata" style="width:100%;display:block;"></video>
</div>
<div class="caption">Statue moved 5 cm forward: pretrained vs fine-tuned GR00T.</div>

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/irl_original_success.png" title="Original placement" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/irl_displacement_success.png" title="Displaced placements" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Success at the original placement (left) and at displaced placements (right).</div>

---

## Key Insight

**Learn the end first.** A humanoid that rarely secures a grasp never practises the lift. Starting episodes late in the reference fixed that: 73.2% teacher success against 0.2% for a contact-first curriculum. One agent-made reference was enough to repair a skill the VLA had never done.
