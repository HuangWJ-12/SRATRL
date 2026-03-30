# Teacher-Guided Safe Transfer Reinforcement Learning for Autonomous Decision-Making

## Overview

Autonomous highway lane changing is a challenging decision-making task due to complex traffic interactions, dynamic environments, and strict safety requirements. Training reinforcement learning agents from scratch often suffers from low sample efficiency, high exploration risk, and poor cross-scenario adaptability.

This project proposes a **Teacher-Guided Safe Transfer Reinforcement Learning (TGSTRL)** framework for autonomous highway decision-making. The framework improves the safety, efficiency, and stability of policy transfer by combining teacher intervention, safe policy learning, and dual-source data training.

## Key Features

### 1. Adaptive Teacher Intervention Mechanism
A teacher policy is introduced to intervene in unsafe or high-risk states during the early training stage.  
An **instantaneous safety cost** is used to determine whether intervention is needed, which helps:

- reduce unsafe exploration in the initial phase,
- guide the student policy toward safer behaviors,
- gradually decrease intervention intensity as learning progresses.

In addition, the return bounds under the mixed-behavior policy are theoretically analyzed to support the rationality of the intervention mechanism.

### 2. Teacher-Guided Safe Transfer Learning
To improve the utilization of transferred knowledge, the evaluation information of the teacher policy is incorporated into the student's policy learning process. This enables the student to benefit not only from teacher actions, but also from the teacher’s safety-oriented assessment of the decision process.

This design enhances:

- safe exploration,
- transfer stability,
- learning effectiveness in safety-critical scenarios.

### 3. Intervention-Driven Dual-Source Data Learning
The framework jointly exploits two types of training data:

- **student-generated samples**, collected during autonomous interaction,
- **teacher-intervened samples**, generated when the teacher takes over in risky states.

By leveraging both sources in a coordinated way, the proposed method improves:

- sample efficiency,
- training stability,
- knowledge transfer performance.

## Method Framework

The proposed framework consists of three tightly coupled components:

1. **Adaptive teacher intervention**
   - monitors instantaneous safety cost,
   - determines intervention timing,
   - reduces early-stage risk.

2. **Teacher-guided policy learning**
   - injects teacher evaluation signals into student optimization,
   - promotes safe and transferable policy improvement.

3. **Dual-source data training**
   - combines teacher and student experience,
   - improves robustness and efficiency of policy updates.

Together, these modules form a safe transfer learning framework for autonomous highway lane-change decision-making.

## Contributions

The main contributions of this work are summarized as follows:

- We propose an **adaptive teacher intervention mechanism** based on instantaneous safety cost to reduce unsafe exploration and enable intervention decay during training.
- We develop a **teacher-guided safe transfer learning mechanism** that incorporates teacher evaluation information into the student policy learning process.
- We design an **intervention-driven dual-source data learning strategy** to jointly utilize teacher-intervened and student-generated samples.
- We validate the proposed framework in autonomous highway lane-change scenarios and demonstrate its effectiveness in balancing safety and efficiency.

## Experimental Results

Experimental results show that the proposed method achieves a favorable trade-off between safety and efficiency in highway lane-change tasks.

Compared with baseline methods, the proposed framework improves:

- **Safety** by more than **52.2%**
- **Efficiency** by more than **5.0%**

These results verify the effectiveness of the proposed teacher-guided safe transfer reinforcement learning framework.

## Application Scenario

This project focuses on **autonomous highway lane changing**, where an agent must make safe and efficient decisions under dynamic traffic conditions. The proposed method is particularly suitable for:

- safety-critical reinforcement learning,
- transfer learning across driving scenarios,
- autonomous decision-making under risk constraints.


├── results/                 # Experimental logs and saved models
├── README.md
└── requirements.txt
