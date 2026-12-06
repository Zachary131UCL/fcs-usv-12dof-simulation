# FCS–USV 12DOF Simulation

Public, browser-based review of the coupled floating charging station (FCS) and unmanned surface vessel (USV) hydrodynamic model.

## Open the site

**Public site:** <https://zachary131ucl.github.io/fcs-usv-12dof-simulation/>

For a local preview, open `index.html` in a modern browser.

## Contents

- Interactive 3D regular-wave replay
- Coupled 12DOF response amplitude operators
- Docking-interface relative motion
- Added-mass and radiation-damping matrices
- Explanation of the modeling workflow
- [Robotic-arm workflow stage reports](reports/index.html), including the
  original-engineering audit and radiation-memory acceptance checks
- [Independent Remora workflow](remora/index.html): source/current-engineering
  audit, reference configuration, adhesion evidence, conditional single-pair
  circuit checks and synthetic battery conservation checks

The simulation page is self-contained: styles, scripts, meshes, and the selected simulation data are embedded in `index.html`. Stage reports in `reports/` link to their own figure exports and numerical evidence.

## Updating the public site

1. Regenerate `../02_Dynamics_6DOF/REVIEW.html`.
2. Copy it over `index.html` in this directory.
3. Regenerate the stage reports and their navigation using the research
   project's `00_Workflow/build_reports.py`.
4. Commit and push the change to the `main` branch.
5. GitHub Pages will deploy the new version automatically.

## Stage evidence

Stage 0 reproduces the historical 17-frequency, 12-heading RAOs and three
same-frequency regular-wave integrations. A separate fresh BEM discrepancy and
provisional mass properties remain explicit.

Stage 1 contains an independently verified full-matrix direct-convolution
reference and radiation-spectrum diagnostics. Its physical spectrum is not
accepted for the mechanical closed loop. Numerical verification does not imply
experimental validation.

## Model scope

The Remora branch has its own evidence levels. Its initial P0-P4 reports do
not establish physical attachment, battery charging performance or a complete
coupled framework. P6 total resistance, P7 altered ship response and P8 net
benefit remain required. Data and figures are linked from each compact report.

This is a model-scale linear potential-flow simulation. It does not include experimentally calibrated viscous damping, mooring, propulsion control, arm loads, capture contact, or an operational safety envelope.
