---
layout: project
title: Mobile Manipulator for Laboratory Automation
date_range: Aug 2025 – Nov 2026
description: A mobile manipulator that takes a plain-English request and runs a full lab experiment end to end, integrated with the lab machines.
img: assets/img/apex_robot_opentrons.jpg
importance: 1
methods: ["Imitation learning (Action Chunking Transformer)", "Object detection (YOLO26, SAM3 auto-labelling)", "Motion planning (Informed RRT*)", "Visual servoing", "LLM task planning (Qwen 3.5)"]
tools: ["ROS 2", "MoveIt", "Nav2", "PyTorch", "Isaac Sim", "xArm6", "Jetson Thor"]
category: recent
related_publications: false
context: "MS in Robotic Systems Development capstone project, Carnegie Mellon University (Aug 2025 – Nov 2026)"
team:
  - name: Karthik Srinivasan
  - name: Arnav Kharbanda
  - name: Juan Muerto
  - name: Farnaz Alam Ahmed
advisor_label: Advisor
advisors:
  - name: Dr. Min Xu
    url: https://www.cmu.edu/cbd/people/xu.html
    role: Associate Professor, Computational Biology Dept., CMU
---

**APEX** (Automated Precision EXperimentation) is a mobile manipulator (UFACTORY xArm6 on a custom swerve base) that takes a plain-English experiment request and runs it end to end: it drives between lab stations, picks and places a wellplate, commands an Opentrons OT-2 liquid handler and a custom shaker, and checks the pipette tip for clogs.

**My role:** perception, planning and manipulation. I own the planning subsystem (a custom Informed RRT\* planner on a live point-cloud map that keeps the wellplate level), trained the wellplate detectors, built the visual-servoing grasp and the custom gripper, and worked on the Action Chunking Transformer (ACT) that places the wellplate.

**Stack:** Python, ROS 2, MoveIt, Nav2 (MPPI), PyTorch (YOLO26, ACT), FoundationStereo, ZED X cameras, xArm6, Jetson Thor, behavior tree, Qwen 3.5

---

## The Problem

Scientists lose an estimated 3 months per year to non-core, non-creative tasks. 70% of diagnostic mistakes occur in the pre-analytical phase, costing US labs 180,000 dollars annually. The direct lab automation market is projected to grow from 7.15B to 12.25B by 2033, with $1.6T in indirect potential in material and physical sciences.

A researcher types, for example, *"Mix 0.1 mL red with 0.05 mL clear and shake for 0.5 minutes"*, and the robot does the rest: no one carries the wellplate between instruments.

---

## Architecture

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_architecture_flow.png" title="System architecture" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">How APEX works: each subsystem, what it does, and the algorithm or model behind it.</div>

---

## Demo

<div class="video-container">
  <video src="{{ '/assets/video/apex_fvd_annotated.mp4' | relative_url }}" controls muted playsinline preload="metadata" style="width:100%;display:block;"></video>
</div>

---

## The Pipeline

One run of the final system, step by step.

### 1. Language and orchestration
Qwen 3.5 turns the plain-English request into an 11-step routine, one tool call per step. A behavior tree on a Jetson Thor runs the routine and calls one subsystem per step. A React web app shows the plan, live camera feeds and the status of every step.

<div class="row mt-2">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/capstone_UI.png" title="User interface" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Web UI during a run: step tracker, executor status, and camera feeds with live detection overlays.</div>

### 2. Navigation
Nav2 with the MPPI controller drives the swerve base between stations and docks it next to each table.

### 3. Perception
YOLO26 oriented-box detectors find the transparent wellplate and the stations: one on the overhead camera, one on the wrist camera. The training images were labelled automatically with SAM3 (about 6,000 overhead and 12,000 wrist images) across lighting and shadow conditions. FoundationStereo gives depth, filters clean the point cloud, and AprilTags calibrate the overhead camera to the arm.

<div class="row mt-2">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/perception_top_camera.png" title="Top camera detection" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/perception_gripper_camera.png" title="Gripper camera detection" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Left: overhead camera detecting the wellplate, with the point cloud used for collision-aware planning. Right: wrist camera centering on the target.</div>

### 4. Planning
I replaced MoveIt's built-in planners with my own Informed RRT\* planner so that failures could be debugged and the sampler controlled. Before every plan it rebuilds an OctoMap from the live, filtered point cloud, since the robot is at a new place. It keeps the gripper pointing down so the wellplate stays level and no liquid spills.

<div class="row mt-2">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/motion_planning.png" title="Voxelized environment in RViz" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm-4 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_voxel_scene.jpg" title="Live voxel map with the robot model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Voxelized environment in RViz for obstacle-aware planning (left), and the live voxel map built from the point cloud around the robot model (right).</div>

### 5. Grasping
Visual servoing brings the gripper over the wellplate. The force/torque sensor at the wrist detects touch, the fingertip force sensors center the plate, and a weight check confirms the grasp and triggers a retry if it failed. The gripper is our own stepper-driven lead-screw design with a cheap printed breakaway part.

<div class="row mt-2">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_flow_grasping.jpg" title="Grasping" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_gripper.png" title="Custom gripper" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Left: grasping inputs, method and output. Right: the custom gripper with fingertip force sensing.</div>

### 6. Placing with imitation learning
An Action Chunking Transformer (ACT) seats the wellplate in the tight slot at each station, from the wrist RGB-D image, the force/torque reading and the arm pose. It was trained on 100 teleoperated (SpaceMouse) demonstrations per station, one policy per station. It placed the wellplate 6/6 times at the final demo.

<div class="row mt-2">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_flow_placing.jpg" title="Placing with ACT" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Placing: the ACT policy takes the wrist camera, force/torque and arm pose, and seats the plate in the OT-2 or the shaker.</div>

### 7. Lab machines
A REST service wraps PyLabRobot to drive the OT-2 liquid handler. The shaker is our own, driven by a custom ESP32 control board.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_arm_pipette_rack.jpg" title="Arm reaching into the liquid handler" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_base_cad_vs_real.jpg" title="Mobile manipulator: build and CAD" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Left: the arm working inside the Opentrons liquid handler. Right: the mobile manipulator as built, next to its CAD model.</div>

### 8. Anomaly detection
After aspiration, a camera looks at the pipette tip and a classifier checks that liquid was drawn. An empty tip means a clog or an empty source, and the run is flagged.

---

## Results

Final demonstration (Nov 2026): every target was met or beaten.

| Task | Target | Result |
|---|---|---|
| Full run with no manual steps | 1/2 | 2/2 |
| Navigation to each station | 6/6 | 6/6 |
| Pick | 5/6 | 6/6 |
| Place (ACT) | 4/6 | 6/6 |
| Anomaly detection | 2/2 | 2/2 |
| Wellplate detection | 3/4 | 4/4 |

Over two days of testing, the robot completed **30/30 full runs**, with a median of 7:18 per run. Subsystem tests: wellplate detection **99.5% mAP@50**, planning **200/200**, grasping **15/15**, anomaly checks 92/95, language planner 73/73.

Among the top 20 teams to receive the $1,000 Gebhardt Sandbox Fund (Swartz Center for Entrepreneurship), and reached round 2 of the McGinnis Venture Competition.

---

## Engineering Lessons

Real systems fail in ways simulation never shows. A few problems we hit and how we solved them:

- **The lighting deadlock.** Dim light made wellplate detection fail; brighter light created glare that filled the point cloud with noisy voxels. No lighting setting satisfied both. The fix was on the data side: fine-tuning the detectors on 2,000+ additional images across lighting conditions.
- **The planner saw the arm as an obstacle.** The live point cloud included the robot's own links, so the planner rejected valid paths as self-collisions. Solved with a robot-aware self-filter that projects the current joint configuration into the camera frame and masks those pixels before voxelization.
- **Design the failure point.** Early gripper collisions risked propagating impulse loads into the arm. We redesigned it as a two-part gripper: a metal body and a cheap 3D-printed part that is deliberately the weakest link, so a crash breaks a $2 part instead of a $5,000 arm.
- **Constrained planning is hard.** Keeping the gripper level to avoid spills eliminates most of the configuration space, and stochastic planners time out in the narrow corridors that remain. Bounding the planning workspace and falling back to Cartesian interpolation for constrained segments restored reliability.

---

## Gallery

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_me_explaining.jpeg" title="Spring validation demo" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_svd.JPG" title="Team H" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_team.png" title="Team H" class="img-fluid rounded z-depth-1" %}
    </div>
</div>  
<div class="caption">Spring Validation Demonstration - with mentor Dr. Min Xu.</div>

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_team_with_robot.jpg" title="Fall validation demo" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_demo_audience.jpg" title="Fall validation demo" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/apex_demo_opentrons.jpg" title="Fall validation demo" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">Fall Validation Demonstration.</div>

---

## Documents

- [Final poster]({{ '/assets/img/apex_poster.jpg' | relative_url }})
