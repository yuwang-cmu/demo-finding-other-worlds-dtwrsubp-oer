# Chapter 1 Concept Map: Detecting Exoplanets—Signals, Geometry, and Bias

## Source and Scope

This chapter is adapted and reorganized from the revision-bound Wikipedia articles recorded in `metadata/SOURCE_RECORD.json`, chiefly “Methods of detecting exoplanets,” “Exoplanet,” and “Doppler spectroscopy.” It is Chapter 1 of a two-chapter demonstration package. This concept map uses simple Markdown only.

## Chapter Summary

Most exoplanets are inferred rather than spatially resolved. A planet and its star interact physically; that interaction changes recorded starlight or stellar motion. A detection method is therefore a chain from a cause to a signal, an instrument, a model, and a claim.

Transit photometry and radial velocity reveal complementary properties. A transit can constrain radius ratio and orbital timing when the orbit is aligned with the observer. Radial velocity can constrain period, eccentricity, and a mass quantity that depends on inclination. Noise, stellar activity, blended stars, cadence, and detection thresholds mean that a repeating signal is evidence to test, not an automatic planet. The discovered catalog is shaped by those same limitations.

## Prerequisites and Later Payoff

| Connection | Concepts needed or enabled | Why it matters |
|---|---|---|
| Prior knowledge | Orbits, gravity, light, spectra, ratios, graphs | These ideas connect physical motion to time-series measurements. |
| This chapter | Indirect signals, transit depth, Doppler shift, confirmation, selection effects | These form the discovery evidence chain. |
| Chapter 2 | Radius, mass, density, atmospheric spectra, calibrated habitability claims | Characterization combines the signals introduced here. |

## Core Dependency Chain

- A star and planet orbit a shared center of mass.
  - This enables: stellar reflex motion and periodic radial-velocity signals.
- An aligned planet crosses part of the stellar disk.
  - This enables: a periodic light-curve dip and a radius-ratio constraint.
- A time-series pattern is fit with a physical model.
  - This enables: estimates of period, geometry, radius, or minimum mass.
- Alternative sources of similar signals are tested.
  - This enables: candidate validation or confirmation.
- Detection probability varies across planet and star properties.
  - This enables: bias-aware interpretation of an observed population.

## Logical Order for Teaching

| Order | Introduce | Reason for placement |
|---:|---|---|
| 1 | Observation, model, and inference | Prevents later equations from being mistaken for direct measurement. |
| 2 | Transit photometry | A light curve makes the signal chain visually concrete. |
| 3 | Radial velocity | Adds complementary dynamical information and inclination. |
| 4 | Confirmation and selection bias | Integrates methods and qualifies population conclusions. |

## Section-Level Concept Map and Objectives

### 1.1 From an Unseen Planet to a Measured Signal

**Learning objectives:**

- Distinguish a directly observed quantity from a model-derived planetary property.
- Trace a causal chain from orbital interaction to recorded data.

**Concept flow:**

- Planet–star interaction
  - changes total light or stellar motion
  - instrument records flux, wavelength, or time
  - model maps pattern to parameters
  - independent checks test alternatives

### 1.2 Transit Photometry

**Learning objectives:**

- Use $\delta\approx(R_p/R_\star)^2$ in the simplified transit model.
- Explain geometric probability, noise, and common false positives.

**Concept flow:**

- Aligned orbit
  - periodic stellar dimming
  - depth constrains radius ratio
  - spacing constrains period
  - shape and color help test alternatives
- No detected transit
  - does not imply no planet

### 1.3 Radial Velocity

**Learning objectives:**

- Explain how reflex motion produces alternating Doppler shifts.
- Interpret $M_p\sin i$ and distinguish a stable orbital signal from stellar activity.

**Concept flow:**

- Shared center of mass
  - star moves toward and away from observer
  - spectral lines shift periodically
  - velocity amplitude and period constrain companion
- Unknown inclination
  - yields a minimum-mass quantity
- Stellar activity or sparse sampling
  - can imitate or distort periodicity

### 1.4 Confirmation and Selection Bias

**Learning objectives:**

- Explain how complementary observations strengthen a planet claim.
- Predict which planets a survey is more likely to detect.

**Concept flow:**

- Candidate signal
  - test blended binaries, stellar activity, sampling aliases, and dynamical consistency
  - combine transit and radial velocity where possible
  - classify claim strength
- Detection threshold and geometry
  - favor some radii, masses, periods, inclinations, and host stars
  - shape the observed catalog

## Common Student Bottlenecks

| Bottleneck | Conceptual repair |
|---|---|
| “The telescope sees the planet.” | Name the actual recorded quantity before naming the inferred planet property. |
| Transit depth equals planet radius. | Depth gives a squared radius ratio in a simplified model; the stellar radius is also required. |
| A small dip must be a small planet. | Blending and grazing stellar eclipses can also make shallow dips. |
| Radial velocity gives the exact planet mass. | Without inclination it generally gives a minimum-mass quantity. |
| No transit means no planet. | Most orbital orientations do not cross the stellar disk from Earth. |
| The discovered catalog mirrors the true population. | Ask which systems the method could have detected and which it systematically misses. |
