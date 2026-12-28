# Physical calibration, solver comparison and deployment decisions

[Architecture](01-architecture.md) · [Mechanics](02-physics.md) · [Robot interaction](03-robotics.md)

**First decision.** Can a candidate simulator predict which of two grasp strategies will acquire and retain exactly one dry textile on the intended hardware? Start with a towel, the actual pad material and a representative work surface. Compare predicted and measured failure boundaries before scaling to policy training. A visually accurate drop test cannot answer this question.

This is an experimental plan. The examples below illustrate calculations and trial designs. No hardware performance, simulator ranking or production tolerance has been measured here.

## 1. Establish a physical baseline

Give every specimen, pad pair and work surface a stable ID. Record construction, dimensions, mass, wash history, conditioning, visible wear, material axes and seam locations. Log environmental conditions where they affect repeatability. Photograph the relaxed garment against a scale. Document which measurements require a cut specimen and reserve intact garments for independent tests.

Synchronize cameras, robot commands, encoders and force measurements. Verify synchronization with an event visible in multiple channels, such as pad contact with an instrumented fixture. Measure offsets and drift. Record the actual achieved motion. Commanded motion alone cannot distinguish a controller delay from a textile lag.

Repeat nominally identical physical trials before fitting parameters. Separate repeatability of the fixture from variation between specimens. If physical landings scatter over several centimeters, fitting one trajectory to millimeter precision is a poor objective. Compare distributions and assess whether the spread changes the action the robot should take.

### Instrumentation

| Equipment | What to measure | Error to control |
|---|---|---|
| Scale, ruler and calibrated overhead view | Total mass, relaxed dimensions, hem widths | Tension from flattening the specimen |
| Known-area platen, load cell and displacement gauge | Pressure versus thickness and rebound | Fixture deflection, trapped folds, preload |
| Motorized stage, clamps and load cell | Directional tension, shear and cyclic losses | Grip slip and machine compliance |
| Edge fixture and side camera | Cantilever curvature under gravity | Initial curl and unsupported length |
| Inclined plane and horizontal pull fixture | Breakaway and steady sliding | Pull angle, contact load and surface history |
| Instrumented production jaws | Gap, normal load, retention and slip | Per-jaw versus combined readings |
| Overhead depth and high-speed side view | Landmark motion, airborne shape and settling | Occlusion, time alignment and lens distortion |

Use a common trial manifest containing specimen and hardware revisions, initial pose, protocol version, units, sensor calibration, command file and data locations. Preserve raw recordings. Derived labels should be reproducible when the slip detector or landmark tracker changes.

## 2. Identify properties in stages

### Mass, thickness and compression

Weigh the intact garment and representative material samples. Estimate interior areal density from relaxed area and reconcile border mass with the total. Weigh removable fixtures separately. For a flat stack in a compression fixture, divide normal force by loaded area and corrected platen gap by ply count. Record the low reference pressure used to define thickness.

Measure loading, dwell and unloading at multiple pressures. Repeat with different numbers of flat plies. If inferred per-ply thickness changes systematically, investigate trapped air, boundary layers, pad compliance and surface interlocking. Reserve a naturally folded stack for validation because folds introduce curvature and voids absent in the platen test.

### Extension and transverse coupling

Test strips along both principal directions. Mark a gauge section inside the clamps. Compute stretch from marker distance and tension from force divided by initial width. Record lateral contraction at the same time. Cycle through the working range and repeat at several rates. Save the first loading curve separately if preconditioning changes subsequent behavior.

Fit the low-load region and the transition to high stiffness. A fit dominated by the largest forces can reproduce maximum extension while missing the slack-removal behavior that controls a robot's second grasp. Replay the specimen and clamps in the simulator. Check both load and transverse shape.

### Shear and bending

In a bias-extension test, track local yarn angles in the central region. Different regions can deform differently, so total crosshead displacement is an incomplete shear measurement. A picture-frame fixture provides a complementary controlled angular deformation. Account for fixture resistance and initial slack.

For cantilever bending, vary unsupported length and compare complete side profiles, first along each material axis and then near a seam. Reversing the face can expose initial curl. Fit directional bending with areal mass fixed. Reserve a circular drape or hanging two-corner test for the combined effects of bending, shear and gravity.

### Friction and jaw compliance

For a rigid sled carrying a flat swatch under ideal conditions, the onset angle gives the estimate $\mu_s\approx\tan\theta$. A loose towel may buckle or peel before global sliding, invalidating that estimate. Confirm with a controlled horizontal pull. Calculate steady kinetic friction from tangential force divided by measured normal force while sliding at constant speed.

Repeat with fabric against the table, each jaw material, itself and other fabrics. Vary pressure, orientation and speed over the intended operating range. Record breakaway peaks separately from steady sliding. Test pads against a rigid gauge before estimating fabric compression inside the jaws. Repeat with worn pads if the intended machine sees long service intervals.

### Dissipation and airflow

Record free oscillation of a suspended strip, then a full towel. Track peak amplitude and period. Repeat simulations at smaller time steps before changing damping. Numerical dissipation can otherwise become embedded in the fitted material.

Compare a flat drop, a folded drop and a moving-arm fling. Vary release speed and measure the actual last contact with the pad. A late physical release can look like an aerodynamic error when simulation starts flight at the command timestamp. Fit effective drag and shielding on selected trials and validate on held-out speeds and orientations.

## 3. First integrated experiment · pinch, lift and release

The minimum useful benchmark includes misses and failures near the transition between slip and retention. A test collection containing only easy successes gives little information about the model.

| Factor | Suggested contrasts | Failure mechanism exposed |
|---|---|---|
| Capture site | Interior wrinkle, hem, doubled corner | Local stiffness and available material |
| Underlying material | Bare table, same towel folded over, second towel | Layer identity and inter-ply slip |
| Approach | Aligned and offset relative to wrinkle | Pushing material away |
| Closing effort | Several measured force settings | Compression, pad compliance, partial capture |
| Lift profile | Slow lift, acceleration sweep, sustained hold | Static retention, inertial slip and creep |
| Tool condition | Different pad specimens or wear states | Transfer beyond one calibration fixture |

Begin with a small crossed set of site, layer arrangement and force. Then concentrate additional trials near uncertain outcomes. Keep an independently sampled evaluation set so oversampling failures does not distort production yield estimates. Randomize trial order within practical blocks and record resets.

1. Register the table, jaws and garment landmarks in a common frame. Tare the force sensor and confirm unloaded jaw motion.
2. Save the visible initial state and independent labels for hidden layers. Record uncertainty in the physical arrangement.
3. Execute the approach, closure, preload dwell, lift, hold, acceleration and release. Record contact onset, jaw gap and force continuously.
4. Label whether material entered the gap, how many plies were captured, which items bore jaw load and which crossed the transport boundary. Record first slip, full loss and release separately.
5. Replay measured arm motion with the physical jaw model to isolate textile and contact errors. In another pass replay commanded motion through the robot controller to measure end-to-end error.
6. Compare force and slip traces, transported item counts and settled landing. Repeat failed simulations with finer meshes and steps before assigning the discrepancy to material properties.

### Diagnose the first disagreement

| Observation | Examine first |
|---|---|
| Wrong first contact time | Frames, fingertip geometry, clock offset, starting wrinkle |
| Correct contact but wrong gap under load | Pad travel, compression data and machine compliance |
| Correct gap but exaggerated holding force | Normal load convention, duplicate contacts, friction and barrier load |
| Outer layers stick while inner layer escapes | Fabric pair friction and represented layer order |
| Lift agrees until acceleration | Achieved motion, mass, load transfer and solver time resolution |
| Release agrees but flight diverges | Air exposure, drag, initial velocity and shielding |
| Single towel agrees but pile fails | Initial hidden state, secondary transport and dense contact convergence |

## 4. Fit, hold out and quantify uncertainty

A candidate fitting objective uses normalized residuals grouped by measurement family. For family $j$, use a scale $s_j$ reflecting measurement uncertainty or task tolerance and a weight $w_j$ reflecting decision importance.

$$
L(\theta)=\sum_j\frac{w_j}{n_j}\sum_{i=1}^{n_j}
\rho\left(\frac{y_{ij}^{sim}(\theta)-y_{ij}^{obs}}{s_j}\right).
$$

A robust loss can limit the influence of a mistracked marker. Keep separate diagnostics for each family so an excellent surface fit cannot hide systematic slip errors. Categorical outcomes need a suitable probability score. A large number of video frames from one event does not provide the same independent evidence as many separate picks.

Start with bounded, derivative-free methods such as CMA-ES or Bayesian optimization for small uncertain parameter groups. Use direct curve fitting where measurements permit. Consider differentiable simulation for smooth subproblems after checking gradients against finite differences. Contact-set changes can make local gradients unreliable.

Vary fitted parameters individually and in pairs. If changing bending and mass together leaves drape almost unchanged, fix mass from the scale. If many parameter sets explain calibration data, propagate the plausible set through the next candidate action. Choose a physical experiment that separates competing predictions. Avoid reporting one optimum to unjustified precision.

Split data by specimen, parent pile and motion family before tuning. Hold back complete garments and trajectories. Sample correlated parameter distributions within textile classes for training. Preserve physically meaningful relationships among mass, thickness, bending and compression. Keep uncertainty in sensors and robot tracking distinct from uncertainty in cloth mechanics.

A proposed material record can carry measurement provenance without inventing missing numbers.

```yaml
material_id: jersey_example
construction: single_jersey
axes: [course, wale]
areal_density_kg_m2: null
membrane:
  tension_N_per_m: [course.csv, wale.csv]
  transverse_response: contraction.csv
  shear: bias_extension.csv
bending_N_m: [null, null]
compression_Pa_vs_m: platen.csv
friction_pairs: [pad.csv, table.csv, self.csv, terry.csv]
calibration_revision: null
```

The filenames illustrate a schema. Treat missing calibration as explicit uncertainty or reject the run for validation. A silent default can turn an unmeasured specimen into an apparently calibrated one.

## 5. Compare existing software before building a solver

These are candidates and questions for evaluation. A library furnishing a contact term or GPU language requires a different integration estimate from a complete environment.

| Candidate | Intended role | Decisive test |
|---|---|---|
| [IPC Toolkit](https://github.com/ipc-sim/ipc-toolkit) and [IPC project](https://ipc-sim.github.io/) | Reference contact building blocks | Can an assembled shell solver maintain feasible multilayer grasps at acceptable cost? |
| GarmentDynamics / RGBench | Garment assets and task benchmark | Verify availability, licensing, real openings and physical grasp semantics |
| [MuJoCo](https://mujoco.org/) | Articulated robot and deformable baseline | Compare measured pull-out and directional extension |
| [SOFA](https://www.sofa-framework.org/) | Configurable deformable mechanics | Assess robust contact, integration effort and repeated resets |
| [SoftGym](https://github.com/Xingyu-Lin/softgym) | Established manipulation baseline | Identify idealized grasp assumptions and dependency constraints |
| [Isaac Sim](https://developer.nvidia.com/isaac/sim) | Robot, sensors and training environment | Separate cloth accuracy from rendering and robot functionality |
| [PositionBasedDynamics](https://github.com/InteractiveComputerGraphics/PositionBasedDynamics) | Constraint formulations | Measure iteration and resolution dependence |
| [Warp](https://github.com/NVIDIA/warp) | Custom accelerated kernels | Estimate missing solver work and profile critical operations |

Run a shared ladder of tests. First check rigid-motion invariance, strip response, contact on a plane and mesh convergence. Then compare drape, sliding, pull-out and folded compression. Finally run a shirt opening test, mixed-item extraction and a dynamic spread. Record unsupported features explicitly. An ideal attachment receives no acquisition score.

Allow each engine a documented calibration budget using the same training trials. Use common physical units, scene geometry, achieved trajectories and test splits. Record solver settings, hardware, package versions, memory, implementation effort and license constraints. Compare production-relevant configurations as well as best attainable accuracy. A candidate that only works after discarding hard resets should carry the resulting failure rate.

### Throughput accounting

For $E$ episodes of simulated duration $T$, $B$ concurrent environments and sustained speed $r$ per environment relative to real time at that concurrency, the approximate elapsed time is $ET/(Br)$. At 100,000 episodes of 20 seconds, 16 environments and twice real time each, the ideal result is 62,500 seconds, about 17.4 hours. This is arithmetic, not a hardware estimate. When throughput is measured as an aggregate, do not multiply by concurrency again.

Measure the full cycle including reset, collision structure updates, sensing, policy inference, recording and failed retries. Report useful completed episodes per hour, peak device memory and median and tail latency. Profile loose garments, compressed stacks and entangled piles separately. Batch similar scene sizes, keep state on the device and render only at sensor times. A single difficult pile can stall a synchronized batch.

## 6. Evaluate decisions and transfer

| Level | Report |
|---|---|
| Numerical | Invalid states, minimum gap, maximum strain, solver retries, residuals, mesh and time convergence |
| Physical | Landmark and surface errors, force bias, slip onset, hold drift, settling time and height under load |
| Manipulation | Misses, exactly-one-item transfer, multi-item pickup, retention, correct spread and fold, successful recovery |
| Operations | Accepted garments per elapsed hour, intervention frequency, damage, retries, recovery time and compute cost |

Pair visible surface distance with labeled landmarks and layer relationships. A sleeve underneath the torso can disappear from a depth comparison. For spreading, normalize visible projected area against a relaxed reference and track excessive stretch. For folding, score paired material landmarks, intended layer ordering, outline, thickness and post-release stability. Record both the privileged simulator score and the observable score that the physical system can compute.

For probabilistic predictions, group trials by predicted success and compare with observed frequency. Report a Brier score, the mean squared difference between probability and binary outcome. Include counts and uncertainty by textile class and failure type. Resample at specimen or pile level where attempts share a starting condition. Report failed resets and ambiguous labels separately.

Compare action rankings against a simple geometric baseline. If the simulator predicts an aggressive fling is better but physical trials consistently favor slower spreading, examine release timing and recovery cost before expanding the training set. Measure accepted items over total elapsed operating time, including retries. Conditional success after a perfect grasp is useful for diagnosing folds but overstates end-to-end performance.

## 7. Development sequence and exit evidence

| Stage | Evidence for proceeding |
|---|---|
| Physical baseline | Repeatable fixture, synchronized traces and reserved test specimens |
| Engine comparison | Documented capabilities, measured errors, maintenance cost and throughput |
| Single towel | Correct failure trends across force, capture site and lift profile |
| Two-arm dynamics | Held-out tension and fling trajectories transfer to hardware |
| Sewn shirt | Preserved openings, front/back separation, sleeve inversion and multilayer grasp tests |
| Mixed pile | Correctly distinguish direct capture, indirect transport and single-item extraction |
| Acceleration | Speed improvement with acceptable held-out action rankings and failure rates |
| Planning and learning | Improved real outcomes over a geometric baseline with the same observations |
| Integrated process | Meets agreed throughput, intervention, damage and recovery limits |

Set quantitative tolerances before selecting a winner. Required inputs include gripper geometry and usable force, available sensors, garment mix, expected cycle time, costs of multi-item pickup and intervention, and compute budget. Establish separate criteria for rejecting a solver on physical grounds and for choosing among feasible candidates on cost.

Defer photorealism, yarn detail, full fluid simulation, adaptive remeshing and learned physics until a measured error warrants them. Revisit wet laundry separately. A dry trial set cannot validate adhesion or moisture transport.

## Reading guide

- **Integration and materials.** Baraff and Witkin, *Large Steps in Cloth Simulation*, for stiff membrane dynamics. Grinspun et al., *Discrete Shells*, for bending discretization. Compare the assumptions with the measured textile curves.
- **Contact.** Bridson et al., *Robust Treatment of Collisions, Contact and Friction for Cloth Animation*, and Li et al., *Incremental Potential Contact* and *Codimensional Incremental Potential Contact*. Examine initial feasibility, finite offsets and the distinction between collision avoidance and measured compression.
- **Acceleration.** *Projective Dynamics*, *XPBD* and *Small Steps in Physics Simulation*. Compare convergence at equal compute cost and test whether changes in iteration count alter retention.
- **Robotic transfer.** *Effective Cloth Folding Trajectories in Simulation with Only Two Parameters* and *Benchmarking the Sim-to-Real Gap in Cloth Manipulation*. Compare initial geometry, grasp assumptions and calibration protocols with the intended machine.
- **Manipulation strategies.** *SpeedFolding*, *Cloth Funnels* and RGBench. Inspect which steps assume an isolated garment, successful acquisition or access to privileged state before adopting an evaluation metric.
