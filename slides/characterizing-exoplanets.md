<!-- deck
title: Chapter 2: Characterizing Worlds—Mass, Radius, Atmospheres, and Habitability
theme: neon
ratio: 16:9
author: Yu Wang
footer: Coursewerk demonstration · Not for direct teaching · CC BY-SA 4.0
-->

<!-- slide template=title v=6 -->
# Chapter 2: Characterizing Worlds
## Mass, radius, atmospheres, and habitability

**Coursewerk demonstration—not intended for direct use in real teaching**

<!-- slide 2col -->
## Learning objectives
<!-- @left -->
- {{sp[info] 2.1a–b}} Combine mass, radius, and density
- {{sp[info] 2.2a–b}} Qualify temperature and habitable zones
<!-- @right -->
- {{sp[info] 2.3a–b}} Compare atmospheric observing geometries
- {{sp[info] 2.4a–b}} Calibrate claims and population comparisons

:::success
**Goal:** Add evidence without promoting a possibility into a detection.
:::

<!-- slide template=outline v=6 -->
# What we’ll cover
- 2.1 Mass, radius, and bulk density
- 2.2 Temperature and orbital context
- 2.3 Atmospheres from changing spectra
- 2.4 An evidence ladder for habitability

<!-- slide -->
## Chapter logic
{{mermaid
flowchart LR
  A[Transit] --> C[Radius]
  B[Radial velocity] --> D[Mass]
  C --> E[Density]
  D --> E
  F[Star + orbit] --> G[Energy context]
  H[Spectra] --> I[Atmosphere models]
  E --> J[Synthesis]
  G --> J
  I --> J
}}

**Visual description:** Transit and radial velocity constrain radius and mass, which combine into density. Stellar and orbital data add an energy context, spectra test atmosphere models, and all three strands meet in a bounded synthesis.

<!-- slide template=section v=2 -->
# 2.1 Mass, radius, density
## Combine methods; retain ambiguity

<!-- slide main-side 3/2 -->
## Two methods unlock a third property
<!-- @main -->
![Mass and radius combining into mean density and broad interior clues](https://alembic.orz.how/d/doc-9ic6qdahxywj =650x)
<!-- @side -->
- transit + star → $R$
- radial velocity + orbit → $M$
- $M$ and $R$ → mean density
- density → broad, non-unique clues

<!-- slide 2col -->
## Radius uncertainty is amplified
<!-- @left -->
$$
\rho=\frac{3M}{4\pi R^3}
$$

Radius appears as $R^3$.
<!-- @right -->
- revise the star → revise planet radius
- revise radius → revise volume strongly
- propagate both mass and radius uncertainty

:::warning
Mean density is not an interior map.
:::

<!-- slide step -->
## Example — Earth-relative density
**Given:** $M=8M_\oplus$, $R=2R_\oplus$

1. $\rho/\rho_\oplus=(M/M_\oplus)/(R/R_\oplus)^3$
2. $=8/2^3=8/8=1$
3. Same mean density as Earth.
4. **Not proven:** same composition, atmosphere, or layering.

<!-- slide template=section v=3 -->
# 2.2 Temperature and orbit
## Energy context is not climate

<!-- slide quad -->
## Four controls in a simple energy picture
<!-- @tl -->
**Star**

luminosity and spectrum
<!-- @tr -->
**Orbit**

distance and eccentricity
<!-- @bl -->
**Reflectivity**

fraction absorbed
<!-- @br -->
**Redistribution**

day–night energy transport

<!-- slide 2col -->
## Equilibrium temperature versus surface climate
<!-- @left -->
{{sp[info] Estimate}}

- selected energy balance
- useful comparison value
- explicit albedo/redistribution assumptions
<!-- @right -->
{{sp[warning] Actual climate}}

- atmosphere and greenhouse behavior
- clouds and circulation
- surface and internal heat

<!-- slide 2col -->
## Habitable zone is a conditional screen
<!-- @left -->
**It can ask:**

- Could a suitable planet maintain liquid surface water under this model?
- Which orbits deserve follow-up?
<!-- @right -->
**It cannot alone show:**

- an atmosphere exists
- liquid water is present
- the planet is inhabited

<!-- slide step -->
## Example — reflectivity
**Question:** Same star, orbit, and redistribution; Planet A reflects more than B.

1. A absorbs a smaller fraction of incoming energy.
2. A has the lower equilibrium-temperature estimate.
3. Surface temperatures remain unknown.
4. Atmosphere, clouds, circulation, and internal heat still matter.

<!-- slide template=section v=4 -->
# 2.3 Atmospheres from spectra
## Compare light before, during, and after

<!-- slide main-side 3/2 -->
## Two geometries isolate small signals
<!-- @main -->
![Transmission and secondary-eclipse spectroscopy](https://alembic.orz.how/d/doc-dc18sm0ivs1e =660x)
<!-- @side -->
**Transit:** wavelength-dependent effective radius

**Secondary eclipse:** star + planet minus star only

**Direct light:** favorable separated systems

<!-- slide main-side -->
## Instruments make the comparison possible
<!-- @main -->
![Assembled James Webb Space Telescope primary mirror](https://alembic.orz.how/d/doc-yyc1r3efqryb =640x)
<!-- @side -->
- segmented 6.5 m primary mirror
- light collection enables sensitive spectroscopy
- measurement still requires calibration and models
- instrument power does not remove degeneracy

*NASA/Goddard/Chris Gunn; public domain.*

<!-- slide quad -->
## Why spectra remain ambiguous
<!-- @tl -->
**Clouds / haze**

mute deeper features
<!-- @tr -->
**Overlap**

gases share wavelength regions
<!-- @bl -->
**Coverage**

missing bands hide distinctions
<!-- @br -->
**Model state**

temperature and chemistry matter

<!-- slide step -->
## Example — a flat spectrum
**Question:** What could a nearly flat transmission spectrum mean?

1. High clouds or haze could mask absorption.
2. A compact atmosphere could produce a tiny signal.
3. No substantial atmosphere could also fit.
4. Limited precision, wavelength range, or stellar contamination may contribute.

<!-- slide template=section v=5 -->
# 2.4 Evidence for habitability
## Stop at the supported rung

<!-- slide main-side 3/2 -->
## Claim strength has levels
<!-- @main -->
![Evidence ladder from recorded signal to possible evidence of life](https://alembic.orz.how/d/doc-8tjhq2wv6xik =670x)
<!-- @side -->
1. recorded signal
2. inferred property
3. habitability-relevant possibility
4. evidence of life

:::warning
Every rise needs new evidence and alternative tests.
:::

<!-- slide 2col -->
## Calibrated wording preserves uncertainty
<!-- @left -->
{{sp[danger] Overclaim}}

“The spectrum proves life.”

“The planet is habitable.”
<!-- @right -->
{{sp[success] Bounded claim}}

“The spectrum is consistent with X under tested models; Y remains an alternative.”

“The orbit lies within this model’s habitable-zone range.”

<!-- slide quad -->
## Characterized planets are selected planets
<!-- @tl -->
**Bright star**

better signal-to-noise
<!-- @tr -->
**Large signal**

deeper or stronger contrast
<!-- @bl -->
**Favorable geometry**

repeated transit or separation
<!-- @br -->
**Feasible follow-up**

time and instrument access

<!-- slide step -->
## Example — two careful sentences
**Evidence:** habitable-zone orbit + spectrum consistent with water vapor.

1. State the modeled orbital context.
2. State the spectral interpretation and model family.
3. Name atmosphere and climate alternatives.
4. Do **not** claim surface water, habitability, or life.

<!-- slide template=closing v=6 -->
# One thread: combine, then qualify
- Mass + radius constrain mean density, not a unique interior
- Orbit + star constrain energy context, not surface climate
- Spectra test atmosphere models, not automatic biosignatures

**Coursewerk demonstration—not intended for direct teaching**
