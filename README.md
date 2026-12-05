# PIGate: Physics-Informed Data Association for Multi-Drone Tracking

This repository accompanies the paper *PIGate: Physics-Informed Data Association for Reliable Multi-Drone
Detection and Tracking in Cyber-Physical Systems*, by Kirollos Saleh Farah and Mohamed Maher Ata
(Zewail City of Science and Technology). The paper is under review.

## Video

**[PIGate_UAVSwarm_test.mp4](https://github.com/kirolos100/PIGate/releases/download/video-v1/PIGate_UAVSwarm_test.mp4)**
(67 MB) shows the complete pipeline on all 36 sequences of the UAVSwarm official test split:
5,754 frames at 30 frames per second.

- Thin green outlines are the fused detections.
- The labelled boxes are the tracker's output, one colour per identity.
- The tracker is reset between sequences.

The video is drawn from the run reported in the paper: MOTA 86.10, IDF1 90.66 and 42 identity
switches.

## Overview

![PIGate architecture](figures/architecture.png)

PIGate tracks swarms of small, visually identical drones from an airborne camera, where
appearance cannot tell the targets apart. It has three parts:

- **Flight envelope.** The flight dynamics of the targets are measured from training annotations.
- **Detection.** An ensemble of detectors is combined by weighted box fusion.
- **Physics-informed association.** The association gate is derived from the measured dynamics,
  so a drone keeps its identity through fast manoeuvres.

The method and its evaluation are described in the paper. The source code will be released in this
repository after publication.

## Citation

The citation will be added when the paper is published.
