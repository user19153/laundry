# Textile mechanics, frictional contact and numerical integration

[Architecture](01-architecture.md) · [Robot interaction](03-robotics.md) · [Validation](04-validation.md)

A towel must resist stretch along its yarns, buckle readily under compression, slide across a table, and compress between jaws. A knitted shirt must also tolerate large, direction-dependent extension and recover after release. Each behavior has a separate measurement. Fitting all of them with one spring constant makes a visually plausible drape a poor predictor of manipulation forces.

## 1. From material coordinates to force

For a rest triangle with two-dimensional coordinates $X_i$ in meters and current positions $x_i$ in three dimensions, form the edge matrices

$$
D_m=[X_1-X_0\quad X_2-X_0],\qquad
D_s=[x_1-x_0\quad x_2-x_0],\qquad
F=D_sD_m^{-1}.
$$

Precompute the rest inverse and area $A_0=|\det D_m|/2$. Reject degenerate rest triangles. Raw texture UVs may have arbitrary scale and distortion, so use physical pattern coordinates. The $3\times2$ matrix $F$ maps a material direction into its current spatial vector. Rigidly rotating the whole garment leaves $F^TF$ unchanged.

For orthonormal fabric axes $a,b$ in pattern space, define

$$
u=Fa,\quad v=Fb,\quad s_a=\|u\|,\quad s_b=\|v\|,\quad
\gamma=\operatorname{atan2}(\|u\times v\|,u\cdot v)-\pi/2.
$$

Both stretches equal one and the angular shear is zero in the relaxed configuration. A diagonal pull can change the angle substantially while hardly stretching either yarn family. This is why adding stiff diagonal springs to an otherwise plausible grid can spoil bias extension. In jersey, assign course and wale axes from the pattern. They need not coincide with the mesh edges.

One candidate membrane energy is

$$
E_m=\sum_t A_{0,t}
[\Psi_a(s_a)+\Psi_b(s_b)+\Psi_s(\gamma)+\Psi_c(s_a,s_b)].
$$

The densities have units J/m², equivalent to N/m. A strip test measures force. Divide by initial specimen width for a nominal membrane tension, then integrate tension against stretch to obtain a one-dimensional energy density along that loading path. For example, a 4 N force on a 0.1 m strip corresponds to 40 N/m. The same 4 N on a wider strip implies a different material response.

Fit the coupled model by replaying the test boundary conditions. A strip with free lateral contraction measures a different loading path from a specimen held at fixed width. Simply adding a coupling term after fitting two independent curves can count the same response twice. Use transverse measurements to constrain the coupling. Check stress at rest, continuity of derivatives at curve knots and behavior beyond the measured range. Flag out-of-range trials.

Knitted loops can rearrange before becoming taut. Tabulated nonlinear curves or smooth fitted functions can represent this transition. Let compressive loading produce geometric buckling through the competition between membrane and bending energies. Removing every compressive penalty can allow triangles to collapse. Monitor current area and the smallest singular value of $F$ throughout closure.

For a differentiable density, $P=\partial\Psi/\partial F$ and $H=A_0 P D_m^{-T}$. The forces on vertices 1 and 2 are the negatives of the columns of $H$. Vertex 0 receives their opposite sum. Check gradients by finite differences on a single triangle, then test zero net force and torque under rigid motion.

For areal density $\rho_A$, lump mass according to

$$
m_i=\sum_{t\ni i}\rho_{A,t} A_{0,t}/3.
$$

Use rest area so pulling a shirt does not increase its mass. Verify total mass after adding seams and changing resolution.

## 2. Bending, seams and energy loss

Adjacent triangles can rotate around their common edge without changing either triangle's in-plane metric. A membrane alone offers no resistance. Use a signed hinge angle $\theta$ with consistent face orientation and a preferred rest angle $\theta_0$.

$$
E_b=\frac12\sum_e B_e w_e(\theta_e-\theta_{0,e})^2.
$$

Here $B_e$ is bending rigidity in N·m and $w_e$ accounts for edge length and the width of the associated strip. Choose weights from a consistent discrete shell formulation. A constant per-edge penalty can change the effective rigidity when triangles change shape. Handle angle wrapping continuously through deep folds. Check a flat strip, a precurved hem and a folded strip with reversed mesh diagonals.

For a homogeneous plate, bending scales with thickness cubed and membrane stiffness approximately linearly. Applying that plate relationship to a fluffy towel would tie its large apparent thickness to a potentially unrealistic bending stiffness. Measure bending in both fabric directions. Calibrate twisting or seam reinforcement if a bias or hem test exposes a remaining discrepancy.

Start with dissipation tied to strain and curvature rates. Global velocity decay also slows rigid translation and can mask aerodynamic errors. Compare hanging oscillations with translation and free-fall tests. A persistent difference between slow loading and unloading indicates history dependence that simple rate damping may miss. The area within a force–extension cycle is work dissipated. Add internal variables for relaxation or changing rest curvature only when repeated measurements justify them. Include their state in checkpoints.

## 3. Contact geometry and compression

A triangle can be crossed by an edge even when all vertex pairs remain far apart. A convincing single-layer drop therefore says little about a tightly folded pile.

1. Build or refit a bounding volume hierarchy (BVH) from swept primitive bounds expanded for contact distance. Include moving jaws and robot links.
2. Generate vertex–triangle and edge–edge candidates. Exclude topologically incident pairs where appropriate. Keep nearby nonincident folds eligible, including the two sides of a sleeve.
3. Compute closest points, interpolation weights, separation and normal. Handle edge endpoints, near-parallel edges, degeneracy and changing closest features.
4. Check the swept trajectory for contact. Discrete endpoint tests can miss a jaw that passes entirely through the sheet in one step.
5. During nonlinear solves, refresh candidates for proposed motion. A contact absent from the inertial prediction can be created by a bending or grasp correction.

An analytic plane or signed distance field is convenient for a table or rigid tool. Check field resolution at jaw tips and narrow gaps. Where the field rounds away tool features, use explicit geometry. A rigid collider field does not solve moving cloth self-contact.

### Four distances with different jobs

| Quantity | Meaning |
|---|---|
| Relaxed thickness $h_0$ | Thickness at a specified low reference pressure |
| Effective thickness $h$ | Thickness compatible with current compression |
| Minimum thickness $h_{min}$ | Lower bound of the chosen physical model |
| Activation gap $\hat d$ | Numerical range of the contact barrier |

For parallel layers with mid-surface spacing $s$, a minimum gap variable is $d=s-(h_{min,1}+h_{min,2})/2$. A rigid jaw contributes its actual surface location. Use a single consistent convention for offsets. Thickening both the jaw geometry and its contact offset by the same pad thickness silently reduces available clearance.

A candidate compressive law for $h_{min}<h\le h_0$ is

$$
p(h)=K_c[(h_0/h)^n-1].
$$

Set the compressive contribution to zero above relaxed thickness. Fit $K_c$ in pascals and dimensionless $n$ from platen measurements. For two different textiles, solve for equal interface pressure and compatible spacing. For a uniform compressed patch of area $A$, force is approximately $pA$. Integrate pressure over compression for the corresponding work per area. Allocate area consistently across contacts so refining the mesh does not multiply the total force.

For example, an eight-layer stack of 4 mm relaxed material would nominally occupy 32 mm. At a pressure where each layer measures 2.5 mm, the material contribution is 20 mm. Actual folds introduce voids and curved edges. Validate the flat platen case first, then measure the residual in a folded stack. These example numbers illustrate arithmetic only.

### Reference barrier and its limits

A representative gap barrier is

$$
b(d)=
\begin{cases}
-(d-\hat d)^2\log(d/\hat d), &0<d<\hat d,\\
0,&d\ge\hat d.
\end{cases}
$$

Scale the barrier consistently with the energy and discretization. It diverges at zero clearance. Feasible line searches with continuous collision detection (CCD) keep accepted paths inside the valid region, subject to the collision model and numerical accuracy. An intersecting initial pile must be repaired or regenerated. A prescribed jaw gap below the minimum thickness of trapped layers may make the step infeasible. Let the physical actuator stall or deflect where appropriate.

Codimensional incremental potential contact (C-IPC) is the reference approach to evaluate. Combining a pressure-dependent compression layer with a minimum-gap barrier is a proposed extension. Test whether the barrier contributes significant load in the measured compression range. Double-counting normal resistance also inflates friction and produces false grasp successes.

## 4. Friction and moving contacts

For normal load $N$, sticking requires $\|f_t\|\le\mu_s N$. During sliding, a simple kinetic law is

$$
f_t=-\mu_k N\frac{v_t}{\|v_t\|}.
$$

Compute tangential relative velocity at the actual contact points. Include angular motion of a jaw, table or conveyor. In the sticking regime solve for the force needed to prevent relative motion up to the static limit. Near zero speed use a documented regularization or a stick/slip solver. Measure creep under a sustained hanging load. Excessive smoothing can make an otherwise stable grasp slide slowly.

Maintain separate records for jersey–jersey, terry–terry, mixed textiles, each fabric against each pad, and each fabric against table and conveyor surfaces. Measure direction and pressure dependence before increasing model complexity. Internal layer slip can occur while the outermost fabric sticks to both pads.

If a solver reports impulses, sum them over the sensor interval and divide by elapsed time for a mean force. Do not sum forces across substeps as though they were simultaneous. For lagged normal forces in a friction solve, test sensitivity to update frequency during rapid jaw closure.

## 5. Inertia, gravity and air

For relative flow $u=v_{air}-v_{cloth}$, a two-sided normal drag approximation on a triangle with current area $A$ is

$$
f_d=\tfrac12\rho_{air} C_d A(u\cdot n)|u\cdot n|n.
$$

It gives the same force after reversing the normal. Distribute a constant pressure load equally among the vertices. Add tangential drag, effective permeability and an exposure factor for overlapping panels if needed. Applying full independent drag to eight stacked layers can exaggerate the load. Compare open and folded drops and flings at several speeds. Air forces vary with relative flow while internal damping acts on deformation. Fit them with experiments that distinguish the two.

## 6. Integration and solver choices

A spring connecting two particles stores $k(l-l_0)^2/2$. It is a useful diagnostic oscillator. For a fixed support and mass $m$, symplectic Euler requires $\Delta t\sqrt{k/m}<2$ for bounded undamped oscillation away from the boundary. The highest coupled frequency controls a mesh. Increasing stiffness or decreasing particle mass can invalidate a stable step. Verlet has a stability limit too. Explicit Euler adds energy to the undamped oscillator. Use these as small tests before debugging an entire pile.

### Implicit reference step

For a step of duration $\Delta t$ and external loads frozen over the prediction, let

$$
y=x_n+\Delta t\,v_n+\Delta t^2M^{-1}f_{ext}.
$$

On free degrees of freedom solve an incremental problem of the form

$$
\min_x \frac{\|x-y\|_M^2}{2\Delta t^2}
+ E_m+E_b+E_{seam}+E_{compression}+E_{barrier}+D_{step}.
$$

Here $D_{step}$ represents appropriate incremental or lagged dissipative terms. Velocity-dependent friction and drag require an explicit discretization choice. Including gravity in both the prediction and a separate potential doubles the load.

```python
checkpoint = save_coupled_state()
for dt in proposed_step_and_smaller_retries():
    restore(checkpoint)
    predict_robot_and_external_loads(dt)
    x = last_feasible_configuration()
    for iteration in nonlinear_budget:
        refresh_contacts_and_friction(x)
        gradient, tangent = assemble_incremental_system(x, dt)
        if converged(gradient, x):
            break
        direction = solve_regularized_system(tangent, -gradient)
        bound = swept_feasible_step(x, direction)
        x = line_search(x, direction, bound)
    if residuals_ok(x) and path_and_contacts_valid(x):
        commit_positions_velocities_and_reactions(x, dt)
        return accepted(dt)
restore(checkpoint)
return failed_step_with_diagnostics()
```

This is pseudocode. Moving prescribed boundaries also need feasible trajectories. Test the full coupled residual after friction updates. Track accepted step sizes, iterations, smallest gap and work done by actuators. Implicit Euler can suppress oscillation even at converged solves. Repeat at half the step before fitting extra damping.

### Accelerated constraints

Ordinary position-based dynamics (PBD) projects predicted positions onto constraints. Its apparent stiffness can change with iteration count. Extended PBD (XPBD) uses compliance $\alpha$ and an accumulated multiplier $\lambda$. For a scalar constraint $C$ and inverse masses $w_i$,

$$
\tilde\alpha=\alpha/\Delta t^2,\qquad
\Delta\lambda=\frac{-C-\tilde\alpha\lambda}
{\sum_i w_i\|\nabla_i C\|^2+\tilde\alpha},
\qquad
\Delta x_i=w_i\nabla_i C\,\Delta\lambda.
$$

Accumulate the increment within the substep. Reset at the next substep unless a validated warm start accounts for time scaling and contact identity. Use zero inverse mass for prescribed particles. For unilateral contact, project the accumulated normal multiplier onto its admissible range so separated cloth does not attract the jaw.

For a distance spring with $C=l-l_0$, compliance is $1/k$. For a dimensionless strain constraint with energy $A_0 K C^2/2$, it is $1/(A_0K)$. Copying the same edge compliance onto every triangle changes the material. Nonlinear coupled curves need an appropriate energy or local tangent treatment. XPBD still has finite convergence error.

Compare one step with 16 sweeps, four substeps with four sweeps each, and 16 substeps with one sweep each. Measure slip and peak strain alongside wall time. Equal sweep counts do not equalize collision detection costs. Graph-color independent static constraints for parallel Gauss–Seidel. Jacobi accumulates simultaneous corrections and may require more iterations. Dynamic contacts change the conflict graph.

Projective Dynamics alternates local element projections and a global sparse solve. A fixed system can reuse a factorization. Changing contact sets, nonlinear materials and variable steps erode that advantage. Benchmark against XPBD and the reference before deciding.

## 7. Diagnose before tuning

| Symptom | Discriminating test |
|---|---|
| Cloth grows under sustained tension | Vary iterations at fixed step, then step at fixed convergence |
| Fold direction follows triangles | Rotate mesh independently of material coordinates |
| Stack gets stiffer with resolution | Audit contact area weights and duplicated offsets |
| Fabric tunnels during release | Inspect swept tool motion and contact refresh after projections |
| Grasp never slips | Check accidental attachments, normal force and friction history |
| Shirt falls too slowly | Compare rigid translation, open drop and shielded folded drop |
| Solver stalls at closure | Compare commanded gap with trapped minimum thickness and pad travel |

Wet laundry adds spatially varying moisture, adhesion, mass transport and changes in stiffness and friction. Treat it as a separate model and measurement program. The dry calibration cannot support those predictions.
