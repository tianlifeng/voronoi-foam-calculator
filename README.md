# Voronoi foam thermal conductivity calculator

A dependency-free browser calculator for anisotropic closed-cell foam: published effective-medium solid/gas conduction along x plus the proposed gray Rosseland P1 radiation model. Includes interactive sliders, direct numerical entry, gas presets, R-value per inch, dual-axis parameter sweeps (conductivity on the left, R/in on the right), CSV export, and optical diagnostics.

## Run locally
Open `index.html` in any modern browser. No install or server needed.

## Publish on GitHub Pages
1. Create a public GitHub repository, e.g. `voronoi-foam-calculator`.
2. Upload `index.html` and `README.md` to the root of the `main` branch and commit.
3. In the repository go to Settings → Pages → Build and deployment. Select Deploy from a branch, `main`, `/ (root)`, then Save.
4. After GitHub completes deployment, the URL will be `https://<username>.github.io/voronoi-foam-calculator/` (replace the username and repository name).

You can also put `index.html` into a subfolder of an existing GitHub Pages site.

## Models
Conduction: Tiwari, Shrestha & Feng, *Journal of Building Engineering* 92 (2024), 109717, equations (3), (6), (7), https://doi.org/10.1016/j.jobe.2024.109717. The positive geometric root is solved by bisection: `(1+X)*(1+X/xi^1.8)^2=1/P`, equivalent to the published closed-form expression. P is a fraction internally. The input gas conductivity is the actual phase conductivity, including any gas mixture or Knudsen adjustment if applicable.

Radiation: affine-stretched isotropic wall orientation statistics, uniform wall thickness, transparent gas, incoherent Fresnel reflection and Beer–Lambert wall absorption, P1 transport closure, gray optical properties, effective refractive index approximately unity. Midpoint quadrature (1600 points) evaluates the geometric and optical integrals. This proposed radiation approximation is not experimentally validated. Input D_x is the mean gas-phase pore chord along x, with D_y = D_z = xi D_x. Wall thickness is derived as t = (1-P) D_x / (2 P F(xi)), where F = integral_0^1 sqrt(u^2+(1-u^2)/xi^2) du. This assumes all solid volume lies in uniform thin cell walls, with negligible struts. During sweeps, non-swept inputs (including D_x unless swept) remain fixed. The total is an additive approximation neglecting explicit conduction/radiation coupling and convection. Warnings flag extrapolated conduction and possible breakdown of diffusion/local equilibrium. Only radiation (not conduction or total) is reported along y,z, since the source EMA assumes equal transverse pore sizes.

Default settings: xi=3.7, foam density=2.79 lb/ft³ (44.69 kg/m³), calculated porosity=96.28%, D_x=250 µm, n=1.5, alpha=60000 m⁻¹, T=300 K, k_gas=0.011 W/(m K), k_polymer=0.235 W/(m K), sample thickness=25 mm. Gas presets are representative values in the cited article, not temperature-dependent correlations.

The gray absorption default is a literature-based solid-polymer extinction proxy, not a formulation-specific measurement of intrinsic PIR absorption.

The parameter sweep uses independent linear y-axes. The dashed green R/in curve uses the right axis and is computed from the total conductivity, including radiation only when enabled. The CSV export already contains `R_per_in`.

Sweeps use logarithmic spacing for aspect ratio, pore size and absorption coefficient; other sweep variables use linear spacing, including gas conductivity starting at zero.

Density input is in lb/ft³. The calculator uses P = 1 − (16.01846337396 × foam density)/1200, assuming solid polymer density of 1200 kg/m³ and negligible gas mass. Porosity is an output, recomputed during every density sweep. CSV exports both density units and derived porosity. This density assumption may need revision for specific formulations or heavy blowing agents.
