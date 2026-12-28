# Robotic laundry simulation — architecture

## Objective
Predict manipulation outcomes for dry towels and T-shirts: acquisition, singulation, retention, spreading, orientation, folding and stacking. Rendering is secondary; contact, friction and physical validation are primary. This is a proposed design, not a validated implementation.

## Architecture
Garment assets and material database → coupled cloth/robot physics → simulation state → sensor observations and privileged ground truth → planning, learning and control → robot commands. Physical experiments calibrate and independently validate the engine.

Use a common backend interface. Start with one existing solver; add a high-fidelity reference or GPU training backend only if measured accuracy and throughput justify maintaining two engines.

## Assets
Represent garments as heterogeneous anisotropic triangular shells with finite contact thickness. Towels have reinforced hems and effective terry-loop properties. Shirts must have sewn front/back panels, sleeves, collar and real openings; a flat T-shaped sheet cannot represent inversion or multilayer grasping.

Store material coordinates, panel and garment IDs, seam edges, rest curvature, masses, material directions and semantic landmarks. Procedurally vary sewing patterns, dimensions, shrinkage, wear and materials. Preserve correspondence across mesh resolutions.

Exploratory vertex counts (fast/reference): hand towel 500–1,500 / 5,000–15,000; bath towel 1,000–3,000 / 10,000–30,000; shirt 2,000–5,000 / 15,000–50,000; pile 10,000–30,000 / 50,000–200,000+. These are starting ranges, not requirements. Refine near jaws and seams; test mesh convergence.

## Implementation
Python orchestration and learning; C++/CUDA or Warp for mechanics; existing articulated robot engine; ROS 2 adapters for hardware, not a mandatory runtime dependency. Common API for scene creation, reset, stepping, commands, observations, ground truth, serialization, branching and batched rollouts. Version assets, parameters and solver settings; record seeds and failures.

See [physics](02-physics.md), [robotics](03-robotics.md), and [validation and roadmap](04-validation.md).
