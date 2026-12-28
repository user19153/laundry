# Robot interaction, sensing and manipulation policy

[Architecture](01-architecture.md) · [Textile physics](02-physics.md) · [Validation](04-validation.md)

The robot has to answer three different questions after closing its jaws. Did it capture material? Does that material belong to one item? Will the grasp survive the next motion? Jaw separation can provide evidence for the first question. It rarely resolves the other two on its own.

The working example below uses two arms with parallel jaws and an overhead depth camera. The robot, pad construction and available sensing remain open decisions. A single arm can use the same acquisition and verification experiments. A suction or needle tool would require its own acquisition model.

## 1. Physical acquisition

A simulated grasp begins before the jaws touch fabric. During approach a fingertip can push a wrinkle flat, catch a seam or trap the fabric against the work surface. If the simulator chooses the nearest visible vertex at the instant of closure, it skips precisely the behavior needed to compare grasp poses.

### Geometry and actuator model

Represent finger pads, fingertip radii, jaw clearance, hard stops and the backs of the fingers. Model the table and the portion of the palm or wrist that can collide with a hanging garment. Measure the actual gap as a function of encoder position with and without load. Report whether a force setting means force per jaw or the combined reading from the actuator.

For a first actuator approximation, close toward a target gap at a bounded speed. Convert the gap error and relative speed into a compliant drive force, clip to the measured force limit and let contact determine the achieved gap. Apply the corresponding reaction to the jaw dynamics. A position-servo target alone can squeeze a towel through an impossible gap. A force cap applied only to the reported sensor value leaves this problem intact.

Start with an effective compliant pad surface. Identify its compression separately against a rigid fixture. An assembled jaw test with a towel includes both pad and fabric deformation. Fitting both from that one test makes the split ambiguous. Consider volumetric pad elements if corner loading or pad wrap changes retention in ways the effective surface cannot reproduce.

### What to record through the cycle

| Phase | Physical event | Trace or label |
|---|---|---|
| Approach | Tip contacts table or shifts fabric | First contact time, pose and surface motion |
| Close | Fabric enters or escapes the gap | Actual jaw gap, force ramp, patch locations |
| Preload | Pad and textile compress | Load relaxation, pressure distribution, layer count |
| Lift | Table ceases to support part of the load | Reaction wrench and unsupported mass over time |
| Accelerate | Material sticks, peels or slides | First slip time, slip distance and lost layers |
| Hold | Static friction or slow creep dominates | Drift at fixed load and gap |
| Release | One side may hang on a pad | Last contact time and landing state |

Track contact in material coordinates. A pad can touch a succession of vertices during a slip while a world-space pressure patch appears stationary. Measure the motion of fabric relative to the moving pad, subtracting pad translation and rotation. Also track movement between layers. A change of closest triangle alone does not establish slip.

### A numerical check on retention

For a vertical symmetric pinch, normal load per jaw $N$ and static friction coefficient $\mu$, an idealized ceiling on lifting force is

$$
F_{max}=2\mu N,\qquad F_{required}=m(g+a).
$$

Take an illustrative 0.50 kg towel, 10 N per jaw and $\mu=0.45$. The nominal capacity is 9 N. Gravity alone demands about 4.91 N. At 8 m/s² upward acceleration the demand is 8.91 N, leaving less than 0.1 N in this calculation. If the quoted 10 N were the sum across both jaws, the capacity would instead be 4.5 N, below even the static demand.

This calculation assumes a fully suspended mass, a vertical load through the contact, equal forces, no peeling and a single load path. During pickup the table may still carry most of the towel. During a fling a traveling tension wave can change the peak load. A thick hem can generate torque, and an inner ply may slide against another ply while both pads stick. Use the calculation to catch units and force conventions. Determine retention experimentally.

## 2. What counts as a successful pick?

Keep three labels separate in the evaluator.

- **Captured plies** count distinct local sheets in the gap. Count surface crossings through representative pad rays and group by continuous material patch. Adjacent triangles on one panel are one ply. Flag edge and grazing cases as uncertain.
- **Directly grasped items** are the distinct garment identities participating in load-bearing jaw contact. Two faces of a T-shirt can contribute two plies and one identity.
- **Transported items** are the garments moved through the designated lift or transfer region. A second shirt can travel while hanging from the first shirt's sleeve without ever touching a pad.

A multiple-ply grasp can be acceptable for transport and wrong for opening a shirt. Define success for each primitive. For singulation, verify one item reaches the destination and no other item crosses the extraction boundary. Record secondary disturbances separately. An empty grasp that merely shifts the pile should remain a failure even if it improves visible coverage.

For reference labels, combine contact histories, known instance IDs and trajectories through a defined region. In physical trials, use independent video review or item tracking. Keep these labels out of the deployed controller. Record ambiguous cases rather than forcing them into a success category.

### Two modes with different valid uses

| Mode | How it works | Appropriate question |
|---|---|---|
| Physical jaws | Closure and friction determine the captured region and subsequent slip | Can the robot acquire and retain this fold? |
| Abstract captured patch | A finite material patch follows the tool subject to bounded force, torque and calibrated release conditions | Given a known acquisition, which spreading path works best? |

To train the abstract mode, sample patch geometry and failure behavior from physical closures under similar conditions. Bound the total wrench of the patch. Giving every vertex an independent fixed force limit makes a finer mesh hold more weight. Recheck trajectories near predicted slip or snag boundaries with the physical model. Report acquisition-conditioned performance separately from full-cycle yield.

## 3. Coupling to the arm

Reuse an articulated dynamics engine for joint limits, kinematics, inertia, drive response and trajectory tracking. Choose a coupling method by asking whether the cloth load can materially change the tool motion.

| Method | Information exchanged | Suitable case | Failure to check |
|---|---|---|---|
| Prescribed arm | Interpolated link poses and velocities | Replay of a measured stiff-arm trajectory | Impossible trajectory maintained through a snag |
| Partitioned two-way solve | Tool motion to cloth, reaction impulses back to rigid bodies | Tensioning, compliant jaws, force control | Delayed reaction creates oscillation or excess work |
| Joint nonlinear solve | Shared rigid and deformable unknowns | Tight contacts that fail the partitioned test | Cost, conditioning and convergence |

For partitioned coupling, sum contact impulses at actual application points. About wrist origin $o$, angular impulse is $\sum_i (r_i-o)\times J_i$. Transform force and moment into the sensor frame, account for the moment arm and divide accumulated impulses by the sampling interval. Compare against a tared physical measurement that treats tool weight and acceleration consistently.

Give one solver ownership of each contact pair. Duplicate robot-engine and cloth-engine responses to the same table collision can double the reaction. Inspect equal and opposite impulses and actuator work. Repeat tensioning with a smaller coupling interval. If the oscillation changes dramatically, examine coupling delay before changing textile damping.

## 4. Sensor contract and hidden geometry

Keep an explicit distinction between what the simulator knows and what a robot could measure. A camera sees the nearest surface along each ray. Two visually identical patches can be the top of one folded towel or two independent towels. A complete geometric reconstruction from one view is often underdetermined.

| Channel | Simulate | Use only for labels unless independently sensed |
|---|---|---|
| Depth camera | Intrinsics, viewpoint, occlusion, quantization, holes, exposure and delay | Hidden surfaces, exact instance boundaries |
| RGB | Simple shading and texture if needed by perception | Panel coordinates, exact seam class |
| Jaw encoder | Measured nonlinear gap mapping, backlash, noise | True ply count |
| Motor effort | Controller response, transmission loss, filtering | Per-contact normal force |
| Wrist wrench | Gravity, inertial effects, bias, bandwidth and timing | Exact source item for each force |
| Tactile array | Integrate pressure and shear over sensing cells | Exact material point and stick/slip state |

Depth, normals, segmentation and correspondence can be produced with a simple rasterizer. Use the simulated depth stream to build point clouds through the same camera model as the hardware. Include the robot itself as an occluder. Exact segmentation is useful for supervision. Supply it to a deployed policy only through a perception pipeline available on the real machine.

Maintain separate capture and delivery timestamps. A delayed camera frame can show fabric still on the table while the wrist already measures a suspended load. Replay this asynchrony. Never match commands to a future observation just because it is the closest recorded frame.

## 5. Physically valid initial states

Create a library of states by dropping garments, rotating them during release, settling them in bins and applying randomized feasible manipulations. Save the generation sequence alongside each state. Include isolated flat and crumpled towels, half-folded items, sleeves reversed into the body, nested shirts and mixed piles with partially suspended items.

Validate each state for intersections, implausible strain, missing seams and residual motion. A settled state should have low sustained motion and stable support contacts. Save moving states separately for recovery training. Uniform random vertex offsets can create intersections that predetermine the outcome before the robot acts.

Stratify difficult cases by what the robot can see. Include pairs with similar top views and different hidden states. Partition training and test data by garment identity and parent pile so near-identical branches of one snapshot do not appear in both.

## 6. Plan around uncertainty

Use a partially observable controller that can gather evidence. Maintain competing hypotheses about garment count, orientation, hidden openings and contact state. Update their plausibility after each observation. A small test lift can distinguish a secure grip from a sliding one before committing to a full fling.

```mermaid
flowchart TD
  A[Observe pile] --> B[Select grasp and close]
  B --> C[Short lift and inspect]
  C --> D{Evidence}
  D -->|Miss or slip| E[Set down and regrasp]
  D -->|Multiple or uncertain| F[Separate or inspect again]
  D -->|One retained| G[Spread and orient]
  E --> A
  F --> A
  G --> H[Fold and release]
  H --> I[Verify fold and stack]
```

Bound retries and log the reason for escalation. Repeating the same action on an unchanged state can consume more cycle time than the successful fold itself.

### Primitive definitions

| Primitive | Parameters to search | Verification and recovery |
|---|---|---|
| Pick and lift | Surface point, jaw axis, approach, force profile, lift acceleration | Check gap, effort and relative motion. Change approach after a miss. |
| Tension and inspect | Second grasp, separation, force target, dwell | Compare force with landmark motion. Release tension on suspected snag. |
| Fling and spread | Initial span, trajectory, speed, deceleration, release time | Inspect coverage and orientation after settling. Regrasp an exposed edge. |
| Drag and align | Contact point, table load, pull direction and distance | Check for local stretch without global motion. Reposition the contact. |
| Fold | Material targets, fold axis, lift arc, release order | Confirm correspondence and hidden sleeve position where observable. Reopen if uncertain. |
| Stack | Approach height, support pose, release sequence, withdrawal | Inspect footprint, height and displacement of earlier items. |

### Two example sequences

**Bath towel.** Lift a corner and inspect the lowest visible edge. Take a second grasp on an adjacent corner, gradually separate and compare observed span with load. A diagonal grasp can achieve a large span while leaving two opposite corners hanging. Use boundary shape and the expected towel dimensions to distinguish the hypotheses. Spread, wait for settling, then fold using paired material targets. Verify stack drift after both jaws withdraw.

**T-shirt.** A high central grasp may lift both panels. Use a short inspection motion to reveal the collar and sleeves. Regrasp near identified shoulders, tension gently and inspect whether either sleeve is inverted. Lay the body flat before folding sleeves inward. Check hem-to-shoulder alignment and local thickness. A correct outer rectangle can hide a bunched sleeve that destabilizes the stack.

## 7. Learning and action selection

Begin with a predictor of outcomes conditioned on observation history and primitive parameters. Estimate the joint probability of acquiring exactly one garment and retaining it through the intended motion. Independently multiplying marginal probabilities of acquisition, singulation and retention ignores their dependence. A deeper pinch can reduce slip and increase multi-item capture at the same time.

Score candidate actions using expected task completion, cycle time, recovery cost and uncertainty. Fit costs to operating priorities. Include an inspection or set-down action when uncertainty is high. For example, a trajectory with a shorter nominal duration may have a worse expected cycle time if its failures require manual untangling.

Use supervised learning for landmarks and grasp outcomes, demonstrations for initial primitive choices, and short-horizon simulation to refine trajectory parameters. Apply reinforcement learning selectively to decisions with delayed consequences. Compare against a simple geometric controller under the same initial-state distribution. This isolates whether the learned policy adds value.

A learned dynamics model can screen many candidates cheaply. Check top candidates in the physical solver, especially near contact transitions or unfamiliar textiles. Track disagreement between predictions and outcomes. A model producing smooth plausible geometry while missing a sleeve snag is unsuitable for that decision.

## 8. Minimum episode record

Save the initial snapshot and specimen revision, all commanded and achieved poses, jaw targets and measured gap, actuator effort, synchronized observations, contact and slip events, per-phase item counts, release time, landing and post-settle measurements. Include aborted trials and recovery attempts. The [validation chapter](04-validation.md) defines how to compare those records against hardware.
