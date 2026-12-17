---
title: "ODE-3D: A Dataset for Multimodal Attention-Based Object Detection in Human–Machine Interaction"
description: |
  ODE-3D is a reference dataset for three-dimensional target object determination in direct human-robot interaction. Recorded with a TIAGo humanoid robot and three external RGB-D cameras, it comprises 1,015,529 annotated images in which participants refer to objects distributed across a room — including objects outside the robot camera's field of view — with the three-dimensional coordinates of every object and camera. On this basis, a BLSTM late-fusion model combines gaze direction, head pose and pointing gesture and reaches a mean angular deviation of 6.08° from the robot's own viewpoint, 8.07° across all cameras, and 4.96° in the best-case configuration.
background: /assets/theme/images/ode_3d.jpg
image: /assets/theme/images/ode_3d.jpg
author: "Christian Becker, Magnus Jung, Thorsten Hempel, Ayoub Al-Hamadi"
categories: [Publication, Journal Paper, Dataset, Human-Robot Interaction, Multimodal Fusion]
doi: "10.1038/s41598-026-84225-4"
journal: "**Scientific Reports 2026** [[paper]](https://doi.org/10.1038/s41598-026-84225-4)"
tags: [Scientific Reports 2026, Journal, Dataset, Gaze Estimation, Head Pose, Pointing Gestures]
---

## ODE-3D: A Dataset for Multimodal Attention-Based Object Detection in Human–Machine Interaction

When a person wants a machine to act on an object, they rarely spell out coordinates. They look at it, turn towards it, and point. For a robot to participate in that exchange it must read these non-verbal cues and translate them into a direction in space — and crucially, that direction frequently leads *out of the picture*. In a shared workspace the referenced object sits behind the robot, to its side, or beyond the edge of its camera frame far more often than neatly in the centre of view. This is precisely where the established body of work on gaze targets stops. Datasets such as GazeFollow annotate gaze targets only inside the image; VideoAttentionTarget marks out-of-frame targets with a binary flag and no location at all. Datasets recorded in human-robot interaction are similarly constrained: the Vernissage corpus annotates visual focus of attention only as categorical labels and contains no pointing gestures, and the dataset of Hanifi et al. requires the attended object to be visible in the robot's own camera image. In-vehicle recordings that do combine gaze, head pose and pointing with three-dimensional targets are tied to fixed cameras inside a car and have not been released publicly. No existing dataset combines a direct interaction with a robot, all three modalities, and three-dimensional coordinates of objects distributed through a room.

ODE-3D — the Object Detection Environment 3D dataset — was built to close that gap. The recordings took place in a user study with 17 participants over four days, with the **TIAGo humanoid robot** from PAL Robotics acting both as the interaction partner and as the primary recording source via its integrated RGB-D camera. Three additional external RGB-D cameras were distributed around the room to capture the same interaction from observer perspectives. The protocol is deliberately asymmetric in what it prescribes: in every trial the robot verbally asks where a specific object is located and the participant shows it to the robot by pointing, so a pointing gesture is part of the task — but participants received **no instruction** regarding their gaze behaviour, head orientation, the coordination between cues, or the duration of the gesture. Gaze and head movements therefore emerge from the natural course of the interaction rather than being staged, including the characteristic wandering of the gaze while a participant searches for the requested object and the glances back at the robot as interaction partner.

The released dataset contains **1,015,529 images** from 16 subjects — one of the original 17 recordings was discarded because of damaged files — captured from six dynamic and three static perspectives. Nineteen target objects are tested, 15 of them at static positions and four distributed dynamically, each annotated with its three-dimensional coordinates and recorded at two different distances to widen the variation. Alongside the object and camera coordinates, the dataset ships estimated annotations of skeleton points, gaze directions and head poses produced with **MMPose**, **L2CS-Net** and **6DRepNet**. Because of GDPR requirements the dataset is released in graded scopes according to each participant's consent, with some parts restricted to secure third countries and some available only within the research group.

<img src="/enabling/assets/theme/images/ode_3d.jpg" width="90%">

<small>Overview of the ODE-3D dataset and its application: (a) the TIAGo humanoid robot used for data collection, (b) the experimental setup used for data acquisition, and (c) a live demonstration of multimodal fusion for attention-based target object determination. Figure 1 from Becker et al., *Scientific Reports* 16, 43056 (2026), reproduced under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).</small>

The model built on this dataset deliberately avoids learning end-to-end from pixels. Instead it adopts a **late fusion** strategy: the per-modality estimators each produce a direction vector, and only these compact intermediate representations are fused. This cuts the dimensionality of the learning problem sharply and makes the fusion stage less directly exposed to appearance factors such as clothing, background texture and illumination — at the price of inheriting whatever errors the upstream estimators make. Among the evaluated architectures, a **bidirectional long short-term memory network** achieved the lowest mean angular deviation, ahead of a CNN at 8.47° and an MLP at 8.93°. A Transformer variant performed considerably worse, a result the authors attribute to its 275k parameters against the BLSTM's 61k combined with the limited number of independent training subjects. Sequence length matters for a recurrent model, and four lengths were compared: each sample is centred on the frame in which the participant performs the pointing gesture, with the remaining frames drawn symmetrically around it, and **21 frames** proved optimal. That window is wide enough that a transient estimation failure in one modality does not dominate the prediction.

Evaluated with leave-one-subject-out validation, the fusion model reaches a mean angular deviation of **8.07°** on the data of all cameras, **6.08°** when the TIAGo camera is considered in isolation, and **4.96°** in a best-case configuration restricted to nearby objects with the dynamically placed ones excluded. The viewpoint comparison carries an interpretation beyond feature quality: participants direct their cues at the robot as the intended addressee, so the robot's camera observes the interaction from the *communicative* viewpoint while the external cameras see it from observer perspectives. Models trained on one group of viewpoints transfer only partially to the other, and training on all viewpoints jointly (8.07°) beats training on either group alone when predictions are needed across all of them. Object configuration shows a comparable effect: removing the dynamically placed objects improves accuracy from 8.07° to 6.77°, indicating they are genuinely harder to reference precisely, while the apparent advantage of small objects (6.24°) did not reach significance on this data.

The modality ablation is the most instructive result. Taken in isolation, the **pointing gesture dominates** at 8.05°, with head pose at 22.56° and gaze direction at 25.66° — far too coarse to localize an object on their own. The obvious conclusion would be to drop them, and the obvious conclusion is wrong. Adding head pose to the gesture brings the error down to 6.51° and adding gaze brings it to 6.82°, while head pose and gaze without the gesture manage only 17.47°. Fusing all three yields the best result of **6.08°**, a statistically significant improvement over the gaze-and-gesture pair (two-sided paired t-test). The weak modalities act as corroboration rather than as localizers, and the qualitative examples show the mechanism directly: where an implausible gaze estimate conflicts with a consistent head pose and pointing direction, the predicted vector follows the two agreeing cues instead of being dragged off by the outlier.

These angular figures should be read against the intended use. Pointing and gaze are coarse communicative acts, not measuring instruments, and the predicted direction is meant to **narrow the search space** rather than to single out an object. For a mean deviation α, the lateral spread at distance d is approximately d·tan α: at 6.08° that is roughly 16 cm at 1.5 m and 32 cm at 3 m, and at 8.07° roughly 21 cm and 43 cm. Objects closer together than that cannot be separated by direction alone, and the required separation grows linearly with distance — so a downstream step such as visual scene understanding or a clarifying question from the robot remains necessary. A proof-of-concept real-time implementation on a RealSense D415 (the TIAGo was unavailable at the time) sustains roughly 100 ms end-to-end latency, i.e. 10 predictions per second against a 30 Hz camera, with around 6° deviation in exploratory tests — enough to indicate technical feasibility, though it was not deployed on the robot and no user study was conducted.

## Key Contributions

- **Three-dimensional targets beyond the field of view**: ODE-3D is, to the authors' knowledge, the first dataset combining a direct human-robot interaction with room-scale three-dimensional coordinates of the referenced objects, including objects the robot cannot see — the case existing gaze-target datasets either ignore or reduce to a binary flag
- **Over one million annotated images**: 1,015,529 images from 16 subjects across six dynamic and three static perspectives, with 19 objects at two distances, annotated with object and camera coordinates plus estimated skeleton points, gaze directions and head poses
- **Uninstructed non-verbal behaviour**: pointing is part of the task, but gaze and head movement were never prescribed, so the recordings contain the natural temporal dynamics of referencing — searching glances, returns to the robot, and genuinely conflicting cues
- **Vector-level late fusion with a BLSTM**: fusing compact per-modality direction vectors over a 21-frame window rather than learning from raw images keeps the model at 61k parameters and reaches 6.08° from the robot viewpoint and 4.96° in the best case
- **Complementarity of weak modalities quantified**: head pose (22.56°) and gaze (25.66°) are poor localizers alone yet significantly improve the pointing gesture when fused with it, and the model follows the consistent cues when one modality fails
- **Real-time proof of concept**: ~100 ms latency at ~6° deviation on commodity RGB-D hardware, establishing feasibility for integration into interactive robotic systems

## Scope and Limitations

The authors are explicit that the controlled recording setup — predefined object positions, calibrated cameras, a structured indoor room — was the precondition for annotating every three-dimensional coordinate, and that it bounds how the results generalize. ODE-3D is not an in-the-wild dataset: illumination changes, clutter, occlusions by bystanders and unconstrained robot and user positions are represented only to a limited extent. The participant pool of 16 right-handed, predominantly male adults aged 20–34 does not cover children, older adults or left-handed users, whose pointing and gaze behaviour may differ. Because every trial includes a pointing gesture, the single- and two-modality results omit modalities only at the model *input* and do not describe how people behave when they refer to an object without pointing at all. Conflicting cues occur in the data but are neither systematically balanced nor annotated as such, and dense candidate-object configurations were not evaluated.

## Fulltext Access
[https://doi.org/10.1038/s41598-026-84225-4](https://doi.org/10.1038/s41598-026-84225-4)

Published open access in *Scientific Reports* 16, 43056 (2026) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Citation (BibTeX)

```bibtex
@article{becker2026ode3d,
  title={ODE-3D: a dataset for multimodal attention-based object detection in human--machine interaction},
  author={Becker, Christian and Jung, Magnus and Hempel, Thorsten and Al-Hamadi, Ayoub},
  journal={Scientific Reports},
  volume={16},
  number={1},
  pages={43056},
  year={2026},
  publisher={Nature Publishing Group},
  doi={10.1038/s41598-026-84225-4}
}
```
