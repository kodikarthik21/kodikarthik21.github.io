---
layout: project
title: Gaussian Splat Completion of Occluded Objects for Grasping
date_range: Sep 2026 – Dec 2026
description: Completing partly seen objects directly in 3D Gaussian splat form, so a robot can plan grasps on the hidden side.
img: assets/img/splat_cover.jpg
importance: 1
methods: ["Shape completion (transformer encoder-decoder)", "Self-supervised pretraining (Gaussian-MAE)", "3D Gaussian splatting", "Grasp planning (GraspNet)"]
tools: ["PyTorch", "gsplat", "ShapeSplat"]
category: recent
related_publications: false
context: "Learning for 3D Vision (16-825), Fall 2026, Carnegie Mellon University"
team:
  - name: Karthik Srinivasan
  - name: Kaushik Chavali
  - name: Srishti Gupta
  - name: Shubh Jain
---

**Stack:** Python, PyTorch, gsplat, ShapeSplat dataset, GraspNet

---

## Overview

A robot reaching into clutter sees only part of its target, so a Gaussian-splat reconstruction only has the visible surface. Grasp planning and collision checks need the whole object. We complete the object directly in splat space: the observed Gaussians stay in place and the model predicts the missing ones.

---

## How It Works

### 1. Occluded training pairs
For 1,566 ShapeSplat objects, a virtual camera and an occluding box hide 5–95% of each object, giving 4,950 training pairs.

<div class="row mt-2">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/splat_data_variants.jpg" title="Occluded inputs" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Partial inputs for one mug: the input with the occluder, and the target with the missing Gaussians in red.</div>

### 2. Pretrained splat encoder
A 12-layer Gaussian-MAE encoder, pretrained on ShapeSplat, embeds every Gaussian's position, scale, rotation, opacity and color. We fine-tune it.

### 3. Query decoder
A new 4-layer decoder with 64 learned queries cross-attends to the encoder. Each query predicts a coarse center and 64 Gaussians around it: 4,096 new Gaussians fill the hidden part.

### 4. Losses
Shape (Chamfer) and attribute losses on the missing Gaussians, plus an image loss rendered with gsplat from four views, including the hidden side.

---

## Results

On 2,330 held-out test pairs, we compare the partial object the robot actually sees (no completion) with our completed object, both against the full ground-truth object.

| Metric | Partial input (no completion) | Our completion | Full object (upper bound) |
|---|---|---|---|
| Chamfer distance to the full object (×10³, lower is better) | 387.9 | **91.6** (about 4× lower) | 0 |
| Valid grasps found by GraspNet (higher is better) | 0.4% | **4.0%** (about 10× more) | 7.0% |

Completion brings the shape about 4× closer to the true object and lets GraspNet find about 10× more valid grasps, reaching 57% of what it finds on the full object.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/splat_graspnet.jpg" title="GraspNet grasps" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">GraspNet grasps on objects where the partial input gives none. Green: valid, red: invalid.</div>

---

## Key Insight

Completing in splat space keeps what the robot actually saw and only fills in what it could not, and the completed objects give far more valid grasps than the partial ones.

---

## Documents

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/splat_poster.jpg" title="Final poster" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Final poster.</div>
