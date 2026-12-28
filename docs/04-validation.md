# Calibration, evaluation and development roadmap

## Physical test station
Use precision scale, controlled-pressure thickness gauge, motorized linear stage/load cell, bending fixture, friction fixture, instrumented gripper, overhead RGB-D and high-speed camera.

| Experiment | Identifies |
|---|---|
| Mass and dimensions | Areal density and geometry |
| Directional tension and transverse contraction | Membrane response and coupling |
| Bias extension or picture frame | Shear |
| Cantilever and drape | Bending |
| Pressure-thickness curve | Compression |
| Incline and sliding | Static/kinetic friction |
| Pull-out and acceleration | Grasp retention |
| Drops, oscillations and flings | Damping and aerodynamics |
| Complete manipulation | Independent validation |

Fit parameters in stages against shape, force, slip, compression and dynamic errors. One drape test cannot identify all parameters. Start with derivative-free optimization where contact is nonsmooth. Reserve independent garments and trajectories for validation. Randomize correlated measured parameter distributions conditional on fabric class, not arbitrary independent ranges.

## Metrics
Numerical: residuals, penetration, strain, mesh/time-step convergence and runtime. Physical: surface/landmark error, force traces, slip onset, settling time and stack height. Task: acquisition, exactly-one-item singulation, retention, coverage, alignment, fold correctness and recovery. Operational: garments/hour, intervention rate, damage, recovery time and compute cost. Folding metrics must include layer ordering and material-space alignment, not merely footprint. Set acceptance thresholds from hardware and operational requirements.

## Solver bake-off
Evaluate [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit), [Warp](https://github.com/NVIDIA/warp), [MuJoCo](https://mujoco.org/), [SOFA](https://www.sofa-framework.org/), [SoftGym](https://github.com/Xingyu-Lin/softgym), [Isaac Sim](https://developer.nvidia.com/isaac/sim), [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics), and GarmentDynamics/RGBench. Check licensing, availability, extensibility, accuracy and throughput; none is a verified selection.

Reading list: Large Steps in Cloth Simulation; Robust Treatment of Collisions, Contact and Friction for Cloth Animation; Discrete Shells; XPBD; Incremental Potential Contact; Codimensional Incremental Potential Contact; Effective Cloth Folding Trajectories in Simulation with Only Two Parameters; Benchmarking the Sim-to-Real Gap in Cloth Manipulation; SpeedFolding; Cloth Funnels; RGBench. Not a systematic literature review.

## Roadmap
1. Physical ground truth: repeatable material/gripper tests.
2. Solver bake-off: measured accuracy and throughput.
3. Single towel: predict acquisition, retention, sliding and landing.
4. Bimanual dynamics: transfer tensioning and spreading to hardware.
5. True shirt topology: openings, seams, inversion and multilayer grasp.
6. Mixed piles: extraction, entanglement and singulation.
7. Acceleration: meet rollout throughput without unacceptable fidelity loss.
8. Learning/planning: held-out sim-to-real policy performance.
9. Integration: operational throughput and intervention targets.

Defer photorealism, yarn-scale simulation, full CFD, adaptive remeshing and neural physics. Hardware geometry, gripper type, force limits, sensors, compute, cycle time and acceptance tolerances remain unspecified. Dense contact, parameter identifiability, hidden geometry and dual-backend maintenance are major risks.

The first investment should be physical measurement and an existing-solver bake-off, followed by a single-towel physical-grasp demonstrator. Success is improved real robot decisions and calibrated task-outcome distributions, not exact future wrinkles.
