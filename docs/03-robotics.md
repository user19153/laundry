# Robot interaction, observations and learning

## Grippers
Physical jaw geometry, actuator stiffness, force limits, closing speed, pad compliance and friction must determine acquisition and retention. Model misses, insufficient capture, multiple layers/items, peeling, slip, snagging and release. Expose jaw opening, contact patch, reaction wrench, captured garment IDs and relative slip velocity. Begin with effective compliant pads rather than volumetric pad FEM.

Ideal symmetric pinch capacity is 2 μ N, with N the normal force per jaw. Compare to gravity and inertial loading; this ignores torque, peeling and internal layer slip.

For high-level training, optionally constrain a finite captured patch with bounded attachment forces and calibrated failure probability. Do not use abstract attachment to evaluate acquisition.

Reuse articulated rigid-body dynamics for joint limits, kinematics, actuators and control. Prescribed arm trajectories may suffice for stiff arms, but preserve jaw force limits. Use partitioned two-way coupling for tensioning and snagging; monolithic coupling only if necessary.

## Observations
Lightweight rasterization provides depth, segmentation, normals, point clouds and correspondence. Add realistic missing pixels, occlusion, noise, latency and calibration errors. Simulate jaw encoders, motor effort, force-torque and tactile measurements. Hidden geometry and garment IDs are privileged training labels, not deployable observations.

## Initial conditions
Generate valid piles by physical dropping, tumbling, settling and randomized manipulation. Include crumpled, folded, twisted, inside-out, overlapping and entangled states. Save reusable states with garment identity and validate strain and contacts.

## Planning
Laundry is partially observable. Use hierarchical primitives: pick/lift, tension/inspect, fling/spread, drag/align, fold, stack/release and recovery. Estimate state, select primitive, optimize parameters, execute collision-aware trajectory, verify outcome and repeat.

Train action-outcome predictors for grasp success, single-item acquisition, slip, coverage, alignment and cycle time. Use imitation learning, selective RL and short-horizon planning rather than starting with raw joint-command end-to-end RL. Learned dynamics surrogates are optional; validate contact-critical predictions before relying on them.
