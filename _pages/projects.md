---
layout: archive
title: "Projects"
permalink: /projects/
author_profile: true
---

<style>
  .project-media {
    display: block;
    width: 100%;
    max-width: 720px;
    margin: 0 auto 1rem;
    aspect-ratio: 16 / 9;
  }
  @media (min-width: 768px) {
    .project-media { width: 74%; }
  }
  .project-tag {
    display: inline-block;
    padding: 0.15em 0.55em;
    border: 1px solid currentColor;
    border-radius: 0.4em;
    font-size: 0.55em;
    font-weight: 600;
    vertical-align: middle;
  }
</style>

## Automatic Parking Assist (APA) <span class="project-tag">Industry</span>

**My Contribution:** Developed an optimization-based parallel parking planner with adaptive boundary tuning.

**Results:** Achieved a **90%+ path-generation success rate** across **300+ real-vehicle test cases**.

{% include project-video.html name="apa-1" label="Automatic Parking Assist demo 1" %}

{% include project-video.html name="apa-2" label="Automatic Parking Assist demo 2" %}

## Driving Academy “Back to Origin” Path Planning <span class="project-tag">Industry</span>

**My Contribution:** Developed a real-time planner for collision-free returns from any feasible pose to the vehicle’s starting pose in corridors under 8.5 m wide.

**Results:** Reduced planning time by **85%** compared with Hybrid A* combined with Reeds–Shepp curves.

{% include project-video.html name="back-to-origin" label="Driving Academy Back to Origin path planning" %}

## ACC 2026 Quanser Self-Driving Car Competition <span class="project-tag">Competition</span>

*American Control Conference · New Orleans, LA · 2026*

**Team:** LSU Raising Tigers

**My Contribution:** Developed a Frenet-frame QP local planner and a DP–QP detour planner for collision avoidance.

{% assign video = '/files/ACC_2026_Highlights.mp4' | relative_url %}
<video class="project-media" controls playsinline preload="metadata" aria-label="ACC 2026 team highlights">
  <source src="{{ video }}" type="video/mp4">
  <a href="{{ video }}">Watch the highlights (6:16)</a>
</video>

Footage by Quanser · [Watch the full recording on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7465777476229697537/)

## Optimal Trajectory Planning for Autonomous Vehicles in Open Space <span class="project-tag">Research</span>

**My Contribution:** Refined corridor-based trajectory planning for tight maneuvers in constrained open spaces.

**Results:** Across **635 benchmark cases**, our AL-STC planner achieved a **92.6% success rate**, compared with **73.5%** for the best of four baseline planners.

Our team evaluated the method on a Quanser QCar in our control lab at LSU. The first plot shows the planned maneuver on the indoor course pictured below. The second shows a parking maneuver in a different room layout.

<a href="{{ '/images/qcar_indoor_test_setting.jpg' | relative_url }}">
  <img class="project-media" src="{{ '/images/qcar_indoor_test_setting.jpg' | relative_url }}" alt="Quanser QCar on the indoor test course with barriers and marked parking spaces" loading="lazy">
</a>

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 300px), 1fr)); gap: 1rem; margin-top: 1rem;">
  <div>
    <a href="{{ '/images/qcar_saved_course_replay.png' | relative_url }}">
      <img src="{{ '/images/qcar_saved_course_replay.png' | relative_url }}" alt="QCar trajectory around the bend and into the parking area on the course shown above" loading="lazy" style="width: 100%; aspect-ratio: 1.12; object-fit: contain; background: white;">
    </a>
    <small>Trajectory replay on the course shown above</small>
  </div>
  <div>
    <a href="{{ '/images/qcar_room_maneuver_combined.png' | relative_url }}">
      <img src="{{ '/images/qcar_room_maneuver_combined.png' | relative_url }}" alt="Planned QCar maneuver between obstacles in a second indoor layout" loading="lazy" style="width: 100%; aspect-ratio: 1.12; object-fit: contain; background: white;">
    </a>
    <small>Parking maneuver in a second indoor layout</small>
  </div>
</div>
