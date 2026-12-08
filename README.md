# Voronoi foam thermal conductivity calculator

A dependency-free browser calculator for anisotropic closed-cell foam: published effective-medium solid/gas conduction along x plus the proposed gray Rosseland P1 radiation model. Includes interactive sliders, direct numerical entry, gas presets, R-value per inch, parameter sweeps, CSV export, and optical diagnostics.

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

Radiation: affine-stretched isotropic wall orientation statistics, uniform wall thickness, transparent gas, incoherent Fresnel reflection and Beer–Lambert wall absorption, P1 transport closure, gray optical properties, effective refractive index approximately unity. Midpoint quadrature (1600 points) evaluates the geometric and optical integrals. This proposed radiation approximation is not experimentally validated. Pore chords are derived from porosity and thickness, not independent inputs. The total is an additive approximation neglecting explicit conduction/radiation coupling and convection. Warnings flag extrapolated conduction and possible breakdown of diffusion/local equilibrium. Only radiation (not conduction or total) is reported along y,z, since the source EMA assumes equal transverse pore sizes.

Default settings: xi=3.2, porosity=96.5%, wall thickness=3 µm, n=1.5, alpha≈50119 m⁻¹, T=300 K, k_gas=0.011 W/(m K), k_polymer=0.235 W/(m K), sample thickness=25 mm. Gas presets are representative values in the cited article, not temperature-dependent correlations.
