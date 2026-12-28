# Textile physics and numerical solvers

## Constitutive mechanics
Use nonlinear orthotropic shell mechanics. For each triangle compute deformation gradient F = Ds Dm⁻¹ from deformed and rest edges. Derive directional stretches and shear angle; fit membrane energy to directional tensile, shear and transverse coupling measurements. Knit and woven textiles have different nonlinear responses. Integrate areal density over rest triangles for mass.

Use geometry-weighted discrete shell bending with independently measured directional rigidity; homogeneous plate thickness laws are unreliable for textiles. Model seam stiffness and residual curvature. Start with strain-rate damping; introduce hysteresis only if experiments justify it.

## Contact
Support cloth self-contact, inter-garment contact, jaws, tables, bins, conveyors and robot links. Use dynamic BVHs, swept bounds, vertex–triangle and edge–edge tests, continuous collision detection (CCD) and feasible line searches. Evaluate codimensional incremental potential contact (C-IPC) for reference mechanics. Valid initialization and solver convergence are essential.

Maintain pairwise static/kinetic friction for jersey, terry, silicone pads and work surfaces. Extend Coulomb friction to directional or pressure-dependent behavior only when measured. Do not confuse damping with friction.

Distinguish rest thickness, pressure-dependent effective thickness, minimum thickness and numerical contact activation distance. Candidate compression law: p = Kc[(h0/h)^n − 1]. Fit pressure-thickness measurements; combine compliant compression with minimum-separation barriers. This is a proposed extension, not an existing IPC setting. Ensure contact forces are area-weighted and mesh-convergent.

## Dynamics
Use per-triangle normal drag proportional to air density, area and signed squared relative normal velocity. Add tangential drag, permeability and overlapping-layer shielding. Calibrate with high-speed drops and flings; defer full fluid–structure interaction.

## Reference solver
Implicit variational integration minimizes inertia plus membrane, bending, seam, compression and contact energies. Friction and dissipation require incremental or lagged formulations rather than ordinary elastic potentials. Use sparse nonlinear optimization, Hessian regularization, CCD-limited line search, adaptive time steps and convergence monitoring. Reject invalid states rather than silently accepting penetration.

## Fast solver
Evaluate GPU XPBD or variational dynamics with anisotropic strain, bending, finite-thickness contact, friction and batched environments. Preserve task outcomes rather than exact wrinkle trajectories. Keep state on GPU and benchmark densely folded piles, not only hanging cloth. Transfer states across resolutions with material correspondence and contact feasibility checks.

## Wet laundry
Out of initial scope. Moisture changes mass, stiffness, friction and adhesion; drainage and redistribution may matter. Increasing mass alone is insufficient.
