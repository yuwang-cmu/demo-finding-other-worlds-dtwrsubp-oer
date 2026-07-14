<!-- deck
title: Chapter 1: Detecting Exoplanets—Signals, Geometry, and Bias
theme: neon
ratio: 16:9
author: Yu Wang
footer: Coursewerk demonstration · Not for direct teaching · CC BY-SA 4.0
-->

<!-- slide template=title v=5 -->
# Chapter 1: Detecting Exoplanets
## Signals, geometry, and bias

**Coursewerk demonstration—not intended for direct use in real teaching**

<!-- slide 2col -->
## Learning objectives
<!-- @left -->
- {{sp[info] 1.1a–b}} Separate observation from inference
- {{sp[info] 1.2a–b}} Read transit signals and limits
<!-- @right -->
- {{sp[info] 1.3a–b}} Explain radial velocity and $M_p\sin i$
- {{sp[info] 1.4a–b}} Evaluate confirmation and bias

:::success
**Repeated question:** What was measured, what was inferred, and what assumptions connect them?
:::

<!-- slide template=outline v=5 -->
# What we’ll cover
- 1.1 From an unseen planet to a measured signal
- 1.2 Transit photometry
- 1.3 Radial velocity
- 1.4 Confirmation and selection bias

<!-- slide -->
## Chapter logic
{{mermaid
flowchart LR
  A[Physical system] --> B[Signal]
  B --> C[Instrument record]
  C --> D[Model]
  D --> E[Candidate]
  E --> F[Alternative tests]
  F --> G[Calibrated claim]
}}

**Visual description:** A physical system creates a signal, an instrument records it, a model produces a candidate interpretation, and tests of alternatives determine the strength of the final claim.

<!-- slide template=section v=2 -->
# 1.1 From planet to signal
## Detection is an evidence chain

<!-- slide main-side 3/2 -->
## The planet is often not the measured object
<!-- @main -->
![Planet-star interaction leading to recorded signals and a tested claim](https://alembic.orz.how/d/doc-drn8y22pkw8u =640x)
<!-- @side -->
- **Transit search:** flux vs time
- **Doppler search:** line position vs time
- Planet properties arrive through a model
- Alternatives remain part of the test

<!-- slide 2col -->
## Observation is not inference
<!-- @left -->
{{sp[success] Recorded}}

- calibrated brightness
- wavelength or velocity
- time stamp
- uncertainty
<!-- @right -->
{{sp[warning] Inferred}}

- orbital period
- planet radius
- minimum mass
- candidate status

<!-- slide step -->
## Example — label the claim layers
**Observation:** A star dims by a repeatable fraction every 4.2 days.

1. {{sp[info] Pattern}} The dimming is periodic.
2. {{sp[warning] Model}} An orbiting object could cross the star.
3. {{sp[success] Inference}} A 4.2-day planet is one explanation.
4. **Next:** test stellar variability and eclipsing-star alternatives.

<!-- slide template=section v=3 -->
# 1.2 Transit photometry
## Geometry written in starlight

<!-- slide main-side 3/2 -->
## Read the light curve
<!-- @main -->
![Schematic transit geometry and light curve](https://alembic.orz.how/d/doc-um0d07g74wn2 =650x)
<!-- @side -->
- dip spacing → period
- depth → radius ratio
- shape → geometry clues
- repeatability → stronger case

<!-- slide 2col -->
## Transit depth is a ratio
<!-- @left -->
$$
\delta\approx\left(\frac{R_p}{R_\star}\right)^2
$$

**Measured:** fractional depth $\delta$
<!-- @right -->
**To infer $R_p$:**

- take $\sqrt{\delta}$
- multiply by stellar radius
- propagate stellar uncertainty

:::warning
Simplified model—not a complete light-curve fit.
:::

<!-- slide 2col -->
## Transit geometry selects the sample
<!-- @left -->
{{sp[success] Easier to detect}}

- larger planet-to-star ratio
- short orbital period
- near edge-on orbit
- quiet, well-measured star
<!-- @right -->
{{sp[warning] Easier to miss}}

- small planet
- long period
- non-transiting orientation
- noisy or blended target

<!-- slide quad -->
## A shallow dip has alternatives
<!-- @tl -->
**Planet transit**

target explanation
<!-- @tr -->
**Blended binary**

deep eclipse diluted
<!-- @bl -->
**Grazing binary**

small overlap
<!-- @br -->
**Stellar variability**

brightness changes

<!-- slide step -->
## Example — depth to radius ratio
**Question:** $delta=0.0100$. What is $R_p/R_\star$?

1. $R_p/R_\star\approx\sqrt{\delta}$
2. $\sqrt{0.0100}=0.100$
3. Therefore $R_p\approx0.100R_\star$.
4. If $R_\star$ rises by 8%, the inferred $R_p$ also rises by 8%.

<!-- slide template=section v=4 -->
# 1.3 Radial velocity
## Gravity shifts stellar spectra

<!-- slide main-side 3/2 -->
## Reflex motion creates a repeating curve
<!-- @main -->
![Stellar reflex orbit and radial-velocity curve](https://alembic.orz.how/d/doc-cin5fy6uts4o =660x)
<!-- @side -->
- toward us → blueshift
- away from us → redshift
- repetition → orbital period
- amplitude → dynamical constraint

<!-- slide 2col -->
## Inclination hides part of the motion
<!-- @left -->
**Edge-on**

- large line-of-sight component
- favorable for radial velocity
- can also transit
<!-- @right -->
**Face-on**

- motion mostly across sky
- small radial component
- same planet, weaker signal

:::warning
Unknown $i$ generally yields the minimum-mass quantity $M_p\sin i$.
:::

<!-- slide 3col -->
## A periodic velocity is still a hypothesis
<!-- @left -->
**Planet**

coherent orbital motion
<!-- @mid -->
**Stellar activity**

spots and magnetic cycles
<!-- @right -->
**Sampling**

aliases and multiple fits

:::success
Check line shape, activity indicators, stability, and other observations.
:::

<!-- slide step -->
## Example — same planet, different view
**Question:** Which gives the larger radial signal: edge-on or face-on?

1. The planet and star have the same true orbital motion.
2. Radial velocity measures only the line-of-sight component.
3. Edge-on places more motion along that line.
4. ==Edge-on gives the larger observed amplitude.==

<!-- slide template=section v=5 -->
# 1.4 Confirmation and bias
## A catalog carries its instrument’s fingerprints

<!-- slide main-side 3/2 -->
## Surveys trade detail for scale
<!-- @main -->
![Kepler spacecraft in a clean processing facility](https://alembic.orz.how/d/doc-reoiglzcpiv6 =500x)
<!-- @side -->
- Kepler monitored many stars repeatedly
- transit surveys scale through simultaneous photometry
- follow-up can add dynamics and rule out blends
- each step filters the sample

*NASA/Troy Cryder; public domain.*

<!-- slide -->
## Complementary signals strengthen a claim
{{mermaid
flowchart LR
  A[Transit candidate] --> B[Shape + color checks]
  A --> C[High-resolution imaging]
  A --> D[Radial velocity]
  B --> E[Alternatives reduced]
  C --> E
  D --> E
  E --> F[Validated or confirmed planet]
}}

**Visual description:** A transit candidate is tested using light-curve shape and color, higher-resolution imaging, and radial velocity. Converging results reduce alternative explanations and strengthen validation or confirmation.

<!-- slide quad -->
## Four filters shape the catalog
<!-- @tl -->
**Geometry**

Does it transit?
<!-- @tr -->
**Signal size**

Is the dip or wobble large enough?
<!-- @bl -->
**Time**

Were enough cycles observed?
<!-- @br -->
**Follow-up**

Is the star bright and quiet enough?

<!-- slide step -->
## Example — observing window bias
**Question:** 30-day and 300-day surveys have equal precision. Which favors longer periods?

1. Longer periods produce fewer events per unit time.
2. The 300-day survey samples more possible cycles.
3. Repeated-event requirements reject fewer long-period systems.
4. Raw catalog counts remain incomparable without detection efficiency.

<!-- slide template=closing v=5 -->
# One thread: signal → model → check
- Transit: light loss constrains size and timing
- Radial velocity: stellar motion constrains dynamics
- Geometry, alternatives, and thresholds belong inside every conclusion

**Coursewerk demonstration—not intended for direct teaching**
