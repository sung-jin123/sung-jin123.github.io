---
layout: project
title: Proximity-Based Emergency Stop
description: Bendable capacitive proximity sensing with ToF fusion for
  pre-contact emergency stopping, extended from the conference framework to
  mobile-robot validation.
date: 2026-02-01
order: 2
kicker: Robot safety · Mobile platform
categories:
  - Robotics
  - HRI
  - Sensor
  - ROS2
featured: true
published: true
featured_image: /assets/images/projects/proximity-validation/mobile-static.webp
contribution_summary: Bendable sensor fabrication, embedded acquisition,
  distance estimation, and proximity-triggered stop logic.
contributions:
  - Bendable capacitive sensor design and fabrication
  - Capacitive–ToF fusion and MCU firmware with I2C / CAN communication
  - Proximity-triggered stop logic and robot application validation
validation_summary: Mobile robot emergency stopping with a static obstacle and
  sudden human approach; sensor-distance traces document threshold activation.
gallery:
  - file: /assets/images/projects/proximity-validation/mobile-robot.webp
    description: Bendable proximity sensor configuration on the mobile robot.
    width: 1600
    height: 1054
  - file: /assets/images/projects/proximity-validation/mobile-static.webp
    description: "Static obstacle scenario: the mobile robot approaches a box along
      a straight path."
    width: 1600
    height: 1031
  - file: /assets/images/projects/proximity-validation/mobile-human.webp
    description: "Sudden human-approach scenario: a person enters the frontal
      sensing region from a corner."
    width: 1600
    height: 1257
  - file: /assets/images/projects/proximity-validation/mobile-results.webp
    description: Fused-distance traces for the two mobile-robot scenarios and the
      emergency-stop threshold.
    width: 930
    height: 1285
  - file: /assets/images/projects/safe-e-stop-hri/sensor_structure.png
    description: Bendable sensor structure used in the earlier conference-stage framework.
---

## Objective and development

Use robot-mounted proximity sensing to detect an approaching object before physical contact and trigger a stop. The research began with a bendable capacitive sensor and a real-time control framework presented at the **2026 Korea Robotics Society Annual Conference**.

The 2026 master's thesis extends the robot application with **mobile-robot emergency-stop experiments**. This page distinguishes that validation from the earlier manipulator trajectory-stop framework.

## Sensing and embedded processing

A kerf-patterned electrode structure supports attachment to planar and curved surfaces. Capacitive sensing is combined with ToF distance information to compensate for nonlinear output and obtain a fused distance estimate.

I2C connects the sensing hardware to the microcontroller; CAN transfers processed sensor information to the robot system. The final separated-type sensor reports a **100 Hz sampling rate** and a **0–250 mm sensing range**. Earlier conference-stage prototypes reported approximately 200 mm under their test conditions.

Detailed sensor design, model comparison, and fusion results are described in [Proximity-Based Reactive Avoidance]({{ '/projects/rmpflow-safe-reactive-motion/' | relative_url }}).

<h2 id="mobile-robot-validation">Mobile robot validation</h2>

### Stop decision

The mobile platform uses fused distances from two sensing channels. A stop is triggered when **either channel falls below a 200 mm safety-distance threshold**. This threshold is a controller setting, distinct from the sensor's maximum sensing range.

### Static obstacle

The robot moved forward at low speed toward a stationary box. Both fused-distance channels decreased as the obstacle approached. The stop condition activated below the threshold, and the robot stopped before contact. The reported distance traces settled at approximately **130–150 mm** after stopping.

### Sudden human approach

A person entered the frontal sensing region from a corner while the robot moved forward. The measured distance dropped rapidly, triggering the stop condition. When the person left the sensing region, the recorded distance returned to the background state.

| Scenario | Observed behavior |
|---|---|
| Stationary box | Pre-contact stop during forward approach |
| Sudden human approach | Threshold-triggered stop following rapid distance reduction |

The accompanying plots document sensor-distance changes and threshold activation. A numerical end-to-end stopping latency is not claimed because these results do not provide a measured latency distribution.

## Earlier conference framework

The conference-stage manipulator framework connected sensing to ROS-based trajectory execution. It used proximity information to cancel active trajectory goals when the stop condition was met.

The later UR10 work extends the use of the sensor from stopping to **continuous reactive avoidance**, including a pick-and-place task. See the [reactive avoidance experiments]({{ '/projects/rmpflow-safe-reactive-motion/#experimental-validation' | relative_url }}).

## Publication and source

**한성진**, 강현창, 성혁제, 송영빈, 최혁렬, “벤더블 정전용량 기반 근접센서 로봇의 실시간 적응형 반응 제어 프레임워크,” 한국로봇종합학술대회, Pyeongchang, Korea, February 2026 — Poster.

Mobile-robot validation: S.-J. Han, *Safe Reactive Control for Human-Robot Interaction Using Bendable Capacitive Proximity Sensor*, master's thesis, Sungkyunkwan University, 2026, Section 3.2.
