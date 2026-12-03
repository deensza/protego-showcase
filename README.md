# Protego

**Reinforcement Learning–Based Threat and Obstacle Avoidance for Fixed-Wing UAVs in GPS-Denied Environments**

Graduation Project · Computer Engineering, Yaşar University · Advisor: Assoc. Prof. Dr. Ömer Çetin

> 🔒 The source code is kept in a private team repository. This repository gives an overview of the project and of my part in it. Details can be shared on request.

---

## About

Protego is a reinforcement learning decision layer that lets a fixed-wing UAV avoid obstacles, approaching aircraft and air-defence zones on its own while GPS is jammed.

- The policy observes the **GPS-denied position estimate** (visual-inertial odometry + PX4 EKF2) **together with its uncertainty**, and learns to act more cautiously as position confidence drops.
- A **safety shield** keeps every command inside the aircraft's flight envelope.
- Policies are compared with classical baselines: **Artificial Potential Fields** and **Velocity Obstacles**.

## Architecture

```
 Gazebo world + threat scenarios
            │
            ▼
 PX4 SITL (fixed-wing)  ──►  VIO (OpenVINS) + EKF2  ──►  position estimate + uncertainty
            ▲                                                      │
            │                                                      ▼
  offboard control  ◄──  safety shield  ◄──  RL policy (PPO / SAC)
```

Training runs in two environments: a **fast training environment** for many episodes, and a **SITL wrapper** that flies the policy in the full PX4 + Gazebo simulation.

## My role

I am responsible for:

- **Simulation:** Gazebo worlds and the fixed-wing simulation setup
- **Threat scenarios:** obstacles, approaching aircraft and air-defence zones the policy has to avoid
- **GPS-denied state estimation:** the visual-inertial position estimate and its uncertainty under GNSS denial

## Tech stack

PX4 v1.17 SITL · ROS 2 Jazzy · Gazebo Harmonic · OpenVINS · Python · PyTorch · PPO / SAC · Docker · QGroundControl

The whole development environment runs in a single Docker image (Ubuntu 24.04), tested on Linux (amd64 and arm64) and on Windows 11 with WSL 2. Work is tracked in Jira.

## Team

- **İrem Şura Erkan** ([@IremXErkan](https://github.com/IremXErkan)): software infrastructure, offboard control, safety shield
- **Deniz Akkaya** ([@deensza](https://github.com/deensza)): simulation, threat scenarios, GPS-denied state estimation
- **Can Karaoğlan** ([@Cankaro](https://github.com/Cankaro)): fast training environment, RL training, uncertainty modelling

## Status

🚧 In active development (2026–2027 academic year).
