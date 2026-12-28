# Robotic laundry simulation · System architecture

[Textile mechanics](02-physics.md) · [Robot interaction](03-robotics.md) · [Experiments and roadmap](04-validation.md)

**Engineering proposal for dry towels, T-shirts and mixed loads.** The first investment should be an instrumented pinch-and-lift experiment and a replay harness for comparing existing simulators. Defer a custom engine until the team can identify a physical failure that changes the robot's choice of action.

Consider two grasps on the same towel. A pinch at the center catches a shallow fold that pulls out under acceleration. A pinch near the hem holds but drags a second towel along. Both could look convincing in a depth image. A simulator that pins the nearest vertex will predict retention for both and can teach a controller to repeat either mistake. The critical output is the probability of moving **exactly one item through the entire intended motion**, together with evidence that the robot can detect failure.

## Decisions the simulator must support

| Robot decision | Physical detail that could reverse it | Evidence to retain |
|---|---|---|
| Where to close the jaws | Hem thickness, local slack, pad friction, underlying layers | Contact patches and captured items at closure and lift |
| How quickly to lift | Load transfer from table, internal slip, peeling | Force history, first slip, time clear of table |
| Whether to separate or spread | Sleeve threading, friction between garments | Suspended item count, contact history, relative motion |
| How far to tension | Knit nonlinearity, seam reinforcement, orientation | Landmark separation versus reaction force |
| When to release a fling | Drag, inertial lag, pad release delay | Release pose, flight time, landing footprint |
| Whether to accept a fold | Hidden sleeve, layer order, stack compression | Landmark pairs, local thickness and stability after release |

This connects solver fidelity to engineering decisions. A difference in wrinkle phase can be harmless in a spreading task and decisive when a jaw needs to capture that wrinkle. Evaluate fidelity separately for each action.

## Closed-loop architecture

```mermaid
flowchart TD
  A[Measured fabric and pattern] --> P[Coupled textile and robot step]
  R[Robot and tooling geometry] --> P
  P --> S[Time-stamped state]
  S --> O[Sensor sampling]
  O --> E[Estimate visible and hidden state]
  E --> C[Choose and execute action]
  C --> P
  S --> G[Ground truth and diagnostics]
  G --> V[Compare outcomes]
  H[Physical trials] --> V
  V --> A
```

Run the inner physics loop independently of control and camera frequencies. An action specifies a time history of target poses, velocities and jaw commands. Interpolate targets at accepted physics substeps. Capture observations at the scheduled exposure time, then make them available after sensor and transport latency. If the solver retries a substep, roll back actuator state and pending events too. Otherwise the jaws may close twice during one nominal command.

### Three sources of evidence

1. **Physical trials** establish repeatability, failure frequencies and practical tolerances. Record failed attempts with the same care as successes.
2. **Reference simulation** resolves frictional contact, geometry and force transfer at the highest affordable fidelity. Use it to investigate ambiguous cases, generate labels and compare numerical approximations. It can share systematic errors with a faster model.
3. **Batched simulation** explores many candidate actions and initial states. Add a separate backend only if profiling shows that one engine cannot meet both accuracy and throughput needs. Start with resolution and tolerance changes inside one engine.

Keep garment definitions, robot commands, observations and scoring common across backends. Backend-specific compliance, iteration counts and barrier parameters belong in solver configuration. Sharing a scalar called “stiffness” across different discretizations does not establish equivalent behavior.

## Build textiles from the material outward

A surface mesh is the useful middle ground. Fiber and yarn models resolve mechanisms such as loop rearrangement and snagging at the scale of a thread. Their cost becomes prohibitive for a mixed pile. A solid mesh through a thin shirt requires many degrees of freedom just to resolve its thickness. A triangular shell carries material coordinates and directional mechanics while a separate contact law handles compression. Revisit this approximation if the tool penetrates the weave or hooks individual loops.

### Towels

Start with measured relaxed width, length and total mass. Mark the two ground-weave directions, border bands, hem widths, doubled corners and any hanging loop. Assign separate zones for pile, woven bands and reinforced edges. The terry loops contribute effective surface friction, compressibility and bending resistance. Measure them together at the scale of the gripper pad.

A common modeling error is to assign the measured total mass uniformly and then add a second mass for each hem. Instead allocate the measured border mass first and distribute the remainder over the interior. Check the integrated mass and center of mass against the physical towel. Compare a center pinch and a corner pinch before treating the borders as interchangeable.

### T-shirts

Start from paired front and back patterns, sleeves and collar band. Label the knit course and wale directions separately on each piece. Sample seam curves by corresponding pattern locations, allowing unequal rest lengths where a band is sewn under tension. Preserve any designed ease. Joining unmatched boundaries by nearest point in the assembled pose can twist a sleeve or remove slack.

1. Triangulate each flat panel in physical units and preserve the two-dimensional rest coordinates.
2. Place panels around a temporary form with clearance for contact. Orient normals consistently and verify seam pair direction.
3. Bring corresponding boundaries together gradually. Use shared vertices for conforming permanent joints or explicit seam constraints for nonmatching discretizations.
4. Assign hem and seam reinforcement. Avoid counting the same doubled material in both a geometric fold and an effective thickness adjustment.
5. Remove the form and settle under gravity. Inspect strain hot spots, trapped intersections and unintended openings before saving the asset.

A plain short-sleeved pullover should have separate neck, waist and two cuff openings after assembly. Check the physical boundary loops after accounting for seam identifications. Test passing a probe through a sleeve, lifting the front without the back, and reversing a sleeve. Those tests expose errors a flat silhouette misses.

### Resolution is a test parameter

| Asset | Exploratory fast mesh, vertices | Exploratory reference mesh, vertices |
|---|---:|---:|
| Hand towel | 500–1,500 | 5,000–15,000 |
| Bath towel | 1,000–3,000 | 10,000–30,000 |
| T-shirt | 2,000–5,000 | 15,000–50,000 |
| Mixed pile, total | 10,000–30,000 | 50,000–200,000+ |

These ranges are starting hypotheses. A mesh that captures global drape may give one triangle the entire jaw load. Refine the candidate contact region, repeat the same closure at several offsets relative to the triangles, and compare pull-out force and layer count. Rotate the triangulation while holding fabric axes fixed to identify artificial directional stiffness. Repeat with smaller time steps so temporal and spatial errors are distinguishable.

Prefer fixed meshes initially. Adaptive remeshing must transfer velocity, strain history, seam membership, contact state and persistent landmarks without creating impulse or penetration. For offline resolution changes, map through panel coordinates and barycentric weights. Recheck mass, momentum, openings and contact feasibility before resuming.

## State, interfaces and replay

Separate immutable assets from time-varying state. Store lengths in meters, mass in kilograms, time in seconds and angles in radians. Identify coordinate frames and document the sign of every reported wrench.

| Record | Minimum contents |
|---|---|
| Textile asset | Pattern revision, panel UVs in meters, oriented faces, material axes, rest matrices, seam pairs, zones, landmark coordinates |
| Material | Areal density, measured curves and units, bending, dissipation, compression, friction pair IDs, calibration revision |
| Dynamic textile | Positions, velocities, history variables, local compression, strain, garment and panel correspondence |
| Robot | Joint and actuator state, jaw geometry, pad parameters, commanded motion and actual pose |
| Contact | Primitive IDs, barycentric coordinates, separation, normal, normal and tangential impulse, stick/slip state |
| Episode | Scene revision, sampled properties, random generator state, solver build, time policy, commands and observation timing |

Name landmarks in material space. A sleeve tip should survive mesh changes even when its original vertex disappears. For tactile and evaluation data, retain enough primitive information to map a contact back to a garment region.

The following is an interface sketch. It describes the intended separation between sensor data, commands and privileged inspection.

```python
scene = Simulator(backend="reference", units="SI")
scene.load_robot(robot_asset, pad_material=pad_id)
scene.add_surface(table_asset)
scene.add_textile(pattern=shirt, material=jersey)
scene.reset(snapshot=pile_state, seed=trial_seed)
origin = scene.snapshot()

for action in candidates:
    scene.restore(origin)
    scene.schedule(action)
    while scene.time < action.end_time:
        scene.advance_to_next_control_tick()
        controller.update(scene.observe_available())
        evaluator.record(scene.time, scene.inspect_truth())
    evaluator.score_after_settling(scene)
```

A snapshot must include friction history, actuator integrators, delays, sensor queues and random state. Restoring positions alone can turn a sticking grasp into a sliding one. For a replay test, branch twice with identical commands and compare contact events and outcomes. Record numerical tolerances for parallel reductions that prevent bitwise replay.

## Implementation boundaries

| Module | Owns |
|---|---|
| assets and calibration | Pattern generation, measurement curves, unit conversion and provenance |
| physics | Shell energies, seams, contact, compression, drag and diagnostics |
| backends | Solver-specific meshes, integration, collision structures and device memory |
| robotics | Articulation, jaw control, trajectory interpolation and reaction exchange |
| sensors | Rasterization, noise, sampling and delivery |
| environments and planning | Reset distributions, primitives, belief updates and recovery |
| benchmarks | Replay, scoring, convergence studies and hardware comparisons |

Use Python for experiments and orchestration, with C++/CUDA or Warp for measured bottlenecks. Reuse an articulated robot engine. Keep ROS 2 at the hardware boundary so headless training can run independently. A lightweight viewer can show contact normals, relative slip, strain, panel identity and failed solver steps. Those views are more useful during calibration than lighting or fiber texture.

**First deliverable.** Replay a measured towel pinch, lift and release from a saved initial state. Produce synchronized force, jaw opening, cloth motion and outcome traces. Run the same experiment at a hem and over a second towel. Use the [validation protocol](04-validation.md) to decide what deserves more engineering.
