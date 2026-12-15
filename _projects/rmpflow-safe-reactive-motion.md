---
layout: project
title: Proximity-Based Reactive Avoidance
description: Bendable capacitive proximity sensing and ToF fusion connected to
  RMPflow control, validated on a UR10 in static, dynamic, and pick-and-place
  experiments.
date: 2026-01-30
order: 1
kicker: Core research · Sensing to control
categories:
  - Robotics
  - HRI
  - Sensor
  - ROS2
  - RMPflow
featured: true
featured_image: /assets/images/projects/proximity-validation/sensor-mounted.webp
contribution_summary: Sensor design, embedded processing, distance fusion,
  self-detection compensation, and RMPflow integration.
contributions:
  - Bendable sensor redesign and fabrication for mounting on robot links
  - Capacitive–ToF distance estimation and learning-based self-detection
    compensation
  - RMPflow integration and real-robot reactive avoidance experiments
validation_summary: UR10 validation under static obstacles, human approach, and
  pick-and-place task conditions.
gallery:
  - file: /assets/images/projects/proximity-validation/sensor-mounted.webp
    description: Bendable proximity sensor installation on the UR10. The sensor
      modules follow the curved link surfaces.
    width: 1600
    height: 665
  - file: /assets/images/projects/proximity-validation/static-process.webp
    description: "Static obstacle avoidance: the robot changes its trajectory and
      returns toward the goal."
    width: 1600
    height: 993
  - file: /assets/images/projects/proximity-validation/dynamic-process.webp
    description: Dynamic obstacle avoidance under human approach.
    width: 1600
    height: 702
  - file: /assets/images/projects/proximity-validation/pick-and-place.webp
    description: "Pick-and-place sequence: proximity-triggered avoidance during
      transfer while continuing the manipulation task."
    width: 1600
    height: 602
  - file: /assets/images/projects/proximity-validation/pnp-trajectory.webp
    description: "Pick-and-place end-effector trajectories. Blue: without obstacle.
      Red: with obstacle. Axes are in meters."
    width: 1600
    height: 1209
  - file: /assets/images/projects/proximity-validation/pnp-sensor-distance.webp
    description: Sensor distance responses during the pick-and-place experiment.
    width: 1600
    height: 751
  - file: /assets/images/projects/rmpflow-hri/RMP-FLOW-CONTROL.png
    description: Control framework connecting proximity sensor measurements to
      reactive robot motion.
    width: 1939
    height: 850
video: /assets/videos/rmpflow-hri/demo.mp4
---

## Research objective

Enable a manipulator to detect a nearby person or obstacle **before contact**, change its motion, and continue toward its task goal. This work connects **bendable capacitive proximity sensors and ToF-based distance fusion** to an RMPflow reactive controller.

The system combines mechanical sensor design, embedded acquisition, distance estimation, self-detection compensation, and real-robot control. Its development and experimental validation are documented in my 2026 master's thesis, *Safe Reactive Control for Human-Robot Interaction Using Bendable Capacitive Proximity Sensor*.

## Sensor design: from planar to separated electrodes

The initial planar–planar structure suffered from inter-electrode interference and output imbalance when bent. A planar–loop revision reduced overlap, but sensing performance still limited robot integration. The separated-type design physically separates two C-type electrodes while retaining a kerf-pattern structure for flat and curved mounting.

| Final sensor specification | Value |
|---|---|
| Proximity sensing range | 0–250 mm |
| Sampling rate | 100 Hz |
| Input voltage | 5–24 V |
| Interface | CAN |

These are the separated-type specifications reported in the thesis. Earlier prototypes and seminar evaluations used different geometries and sensing ranges; their measurements are not treated as specifications of the final sensor.

## Distance estimation and sensor fusion

Capacitive output is nonlinear with distance. ToF supplies a reference for adaptive calibration and a complementary distance estimate. The processing pipeline converts capacitance into distance, estimates uncertainty, and fuses the two sensing modalities.

Offline model comparison reported double-exponential fitting RMSEs of **9.10 mm for C1** and **10.23 mm for C2**. These values describe the model-comparison experiment, rather than the complete closed-loop sensing system.

The subsequent fusion evaluation reports:

| Evaluation range | C1 fused accuracy | C2 fused accuracy |
|---|---|---|
| 20–260 mm, full evaluation range | 94.53% | 93.77% |
| 20–60 mm, near range | 79.23% | 68.55% |

Accuracy follows the thesis's relative-distance-error evaluation against a linear-stage reference. Near-range errors remain a limitation; the full-range averages should not be interpreted as uniform accuracy at every distance. The 20–260 mm evaluation interval is distinct from the sensor's stated 0–250 mm specification.

## Self-detection compensation

Robot motion changes the electric field around the sensor. Adjacent sensors and the robot's own structure can therefore produce readings unrelated to an external obstacle.

A learning-based model uses robot joint-state information to predict this self-detection component. Compensation is applied before the resulting distance information is used for reactive control.

## RMPflow integration

The compensated proximity distance drives obstacle-avoidance policies. RMPflow combines these with target-reaching and motion-limiting policies to produce joint-space acceleration commands.

**Signal path:** capacitive + ToF sensing → embedded acquisition → distance estimation and fusion → self-detection compensation → RMPflow → robot motion.

The proximity-based controller provides continuous motion adjustment as the obstacle approaches, instead of using the sensor only as a stop condition.

<h2 id="experimental-validation">Experimental validation</h2>

### 1. Static obstacle avoidance

The UR10 deviated from its unobstructed reference trajectory to avoid a nearby static obstacle, then converged toward the target. The thesis presents both the three-dimensional trajectory and the corresponding sensor responses.

### 2. Dynamic avoidance under human approach

When a person approached the robot, direction-dependent sensor responses triggered a reactive deviation. The robot then continued toward its target despite the changing approach timing and direction.

### 3. Avoidance during pick-and-place

During the transfer stage of a grasp-and-place task, human approach triggered an avoidance motion. The robot adjusted its path and continued to the place position, demonstrating **task continuity during reactive avoidance** in the reported experiment.

These experiments demonstrate the implemented behaviors under the tested conditions. They do not establish a success rate across unreported repeated trials.

## Research scope and next steps

The completed work covers static, dynamic, and pick-and-place avoidance on the UR10. Further work includes broader surface coverage, multi-channel expansion, and long-term evaluation across more objects and operating conditions.

For the mobile robot's threshold-based emergency-stop application, see [Proximity-Based Emergency Stop]({{ '/projects/safe-e-stop-hri/' | relative_url }}).

## Selected references

- S.-J. Han, *Safe Reactive Control for Human-Robot Interaction Using Bendable Capacitive Proximity Sensor*, master's thesis, Sungkyunkwan University, 2026. Sensor specifications: Table 2.4; model comparison: Table 2.2; fusion evaluation: Table 2.3; robot validation: Chapter 3.
- Cheng, C.-A., et al., “RMPflow: A Computational Graph for Automatic Motion Policy Generation,” WAFR, 2019.
