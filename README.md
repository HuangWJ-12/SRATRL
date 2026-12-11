# Safety-Regulated Transfer Reinforcement Learning with Adaptive Teacher Guidance

## Overview

This repository provides the implementation of **Safety-Regulated Adaptive Transfer Reinforcement Learning (SRATRL)** for autonomous highway lane-changing decision-making.

SRATRL is a teacher–student reinforcement learning framework designed to improve policy learning efficiency and mitigate exploration risks during target-domain adaptation. The framework leverages a pretrained source-domain teacher policy and adaptively regulates teacher guidance at the action, value, and sample levels.

## Key Features

- **Safety-Triggered Closed-Loop Intervention (CI):** Adaptively regulates teacher intervention to mitigate high-cost exploration and progressively restore student autonomy.

- **Safety-Adaptive Teacher-Guided Reward Shaping (RS):** Incorporates teacher guidance into value learning, with the guidance strength dynamically regulated by the safety-related Lagrange multiplier.

- **Teacher–Student Policy-Compatibility Weighting (CW):** Adjusts the contribution of teacher-intervened samples according to action-level policy compatibility.

- **Dual-Source Replay Learning:** Jointly utilizes teacher-intervened and student-generated experiences for policy optimization.
