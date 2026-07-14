# Chapter 1: Detecting Exoplanets—Signals, Geometry, and Bias

:::warning
**Demonstration only:** This chapter shows what Coursewerk can produce. It is not a course package intended for direct use in real teaching.
:::

:::info
**Reference:** Revision-bound English Wikipedia corpus, five articles; exact revisions in `metadata/SOURCE_RECORD.json` (CC BY-SA 4.0)
**Audience:** Introductory undergraduate astronomy learners
**Package license:** CC BY-SA 4.0
**Note:** AI-drafted Coursewerk demonstration; not classroom-validated or subject-matter edited
:::

:::success
**Chapter Learning Objectives**

- **1.1a–b:** Separate observation from inference and trace a planet-to-data causal chain.
- **1.2a–b:** Interpret a simplified transit light curve and explain its geometric and false-positive limits.
- **1.3a–b:** Explain stellar reflex motion, Doppler shifts, minimum mass, and stellar-activity confusion.
- **1.4a–b:** Evaluate confirmation evidence and predict major discovery biases.
:::

## Chapter Logic{{attrs[#blk-cu7nfpbmd26x]}}

An exoplanet detection is an argument, not merely a dot on an image. A physical system produces a signal; an instrument records flux or wavelength; a model connects a pattern to planet parameters; and follow-up observations test other explanations. The same geometry and thresholds that make a detection possible also shape the catalog astronomers later interpret.

{{mermaid
flowchart LR
  A[Planet-star interaction] --> B[Observable signal]
  B --> C[Instrument record]
  C --> D[Physical model]
  D --> E[Candidate parameters]
  E --> F[Alternative tests]
  F --> G[Calibrated claim]
  C --> H[Detection limits]
  H --> I[Observed population bias]
}}

**Visual description:** A planet–star interaction produces an observable signal and instrument record. A model maps that record to candidate parameters, alternative tests qualify the claim, and instrument limits create biases in the observed population.

:::warning
**Model boundary:** “Detected” does not mean “photographed,” and “not detected” does not mean “absent.” It means the available observations support a claim to a stated level under explicit assumptions.
:::

## 1.1 From an Unseen Planet to a Measured Signal{{attrs[#blk-signal01]}}

:::success
**Learning Objectives**

- Distinguish a directly recorded quantity from a model-derived planetary property.
- Trace the causal chain from an orbiting planet to a time series or spectrum.
:::

Most exoplanets are much fainter than their host stars and are not spatially resolved in ordinary detection data. Astronomers often observe the **star–planet system** instead. A planet may remove a small fraction of starlight when it crosses the stellar disk, or its gravity may move the star toward and away from the observer. Those effects are translated into measurements such as flux versus time or spectral-line position versus time.

![Diagram showing a planet-star system producing a recorded signal that is modeled and checked](https://alembic.orz.how/d/doc-drn8y22pkw8u)

*Figure 1.1. Detection as an evidence chain. Original diagram by Yu Wang for this package.*

A useful discipline is to label every statement:

| Layer | Example | Status |
|---|---|---|
| Physical cause | A companion gravitationally accelerates the star. | Model of the system |
| Recorded quantity | A spectral line shifts by a measured amount. | Observation after calibration |
| Pattern | The shift repeats with a stable period. | Data analysis |
| Inference | An orbiting companion is a good explanation. | Model-supported claim |
| Planet property | The companion has a constrained minimum mass. | Derived quantity |

This resembles hearing a washing machine thump from another room. You did not see the unbalanced load, but the repeating vibration, its timing, and checks against other causes can support an inference. Astronomy differs in scale, not in the need to connect cause, signal, and alternatives.

:::: tabs
::: tab Problem
A telescope records a star’s brightness every two minutes. The brightness decreases by the same small fraction every 4.2 days. Which parts of the statement are observations, and which possible conclusion is an inference?
:::
::: tab Solution
The time stamps and calibrated brightness values are observations. “A repeating 4.2-day dimming pattern” is a result of analyzing those observations. “A planet orbits every 4.2 days” is an inference that requires a transit model and tests of alternatives such as stellar variability or an eclipsing stellar system.
:::
::::

**Self-check:**

- Name the directly recorded quantity in a transit search and in a radial-velocity search.
- Why should an uncertainty statement accompany a model-derived planet property?
- Give one non-planet cause that could alter a star’s brightness or spectrum.

## 1.2 Transit Photometry{{attrs[#blk-transit02]}}

:::success
**Learning Objectives**

- Use the simplified relation $\delta\approx(R_p/R_\star)^2$ to connect transit depth and radius ratio.
- Explain why alignment, stellar properties, noise, and false positives constrain a transit claim.
:::

A **transit** occurs when a planet passes across part of its star’s visible disk from our viewpoint. The recorded stellar flux falls during ingress, stays lower while the planet overlaps the disk, and returns during egress. Repeated dips can reveal the orbital period. In the simplest picture—a dark planet, uniformly bright spherical star, and no blending—the fractional depth is

$$
\delta \approx \left(\frac{R_p}{R_\star}\right)^2.
$$

![Schematic planet positions and the corresponding transit light-curve dip](https://alembic.orz.how/d/doc-um0d07g74wn2)

*Figure 1.2. Schematic transit geometry and light curve; not measured data. Original diagram by Yu Wang.*

The equation gives a **radius ratio**, not the planet radius by itself. A stellar-radius estimate is required. Real light curves also depend on where the planet crosses the disk, the star’s nonuniform brightness, orbital eccentricity, other light blended into the aperture, and instrument noise.

Geometry makes transits powerful but selective. The orbital plane must be nearly edge-on to the observer. Close-in planets are more likely to align and transit more often during a fixed survey. Large planets block more light. A transit survey therefore favors larger, shorter-period, well-aligned planets even if the underlying population contains many other worlds.

:::warning
**A shallow dip is not automatically a small planet.** A diluted eclipsing binary, a grazing stellar eclipse, or a small star with a planet-like radius can imitate a transit. Shape, color, imaging, repeatability, and dynamical follow-up help test these alternatives.
:::

:::: tabs
::: tab Problem
A simplified transit has depth $\delta=0.0100$. What is $R_p/R_\star$? If the stellar radius is later revised upward by 8% while the measured depth stays the same, what happens to the inferred planet radius?
:::
::: tab Solution
Use $R_p/R_\star\approx\sqrt{\delta}$:

$$
\frac{R_p}{R_\star}\approx\sqrt{0.0100}=0.100.
$$

The ratio is unchanged because the depth is unchanged. Since $R_p=0.100R_\star$, an 8% larger stellar radius produces an 8% larger inferred planet radius. The example shows why a transit result depends on knowledge of the star.
:::
::::

**Self-check:**

- What does the spacing between similar transit dips constrain?
- Why does a non-transiting geometry hide a planet from this method?
- How could extra light from a nearby star alter an inferred radius?

## 1.3 Radial Velocity{{attrs[#blk-radvel03]}}

:::success
**Learning Objectives**

- Explain how stellar reflex motion produces alternating Doppler shifts.
- Interpret the inclination dependence of $M_p\sin i$ and identify stellar activity as a competing signal.
:::

A planet and star both orbit their common center of mass. The star’s orbit is much smaller, but its line-of-sight motion can shift spectral lines through the Doppler effect. Lines shift toward shorter wavelengths while the star approaches and toward longer wavelengths while it recedes. Converting repeated spectral measurements into velocity produces a **radial-velocity curve**.

![Diagram connecting a star's reflex orbit to a repeating radial-velocity curve](https://alembic.orz.how/d/doc-cin5fy6uts4o)

*Figure 1.3. Reflex motion and a schematic radial-velocity curve. Original diagram by Yu Wang.*

The repetition period is tied to the orbit. The velocity amplitude depends on the companion’s influence, the host star, the orbit, and its inclination. If the orbit is tilted so that much motion is across the sky rather than along our line of sight, the observed radial component is smaller. For a single-lined system with unknown inclination, the method generally constrains a **minimum-mass quantity**, commonly expressed as $M_p\sin i$, rather than the exact mass.

The star itself is not a perfect test particle. Spots, magnetic activity, pulsation, rotation, and changing spectral-line shapes can create apparent velocity patterns. Sparse sampling can support more than one period. An orbital signal should be checked for coherence and against activity indicators and other data.

:::: tabs
::: tab Problem
Two otherwise similar systems contain the same planet. System A is viewed nearly edge-on; System B is viewed closer to face-on. Which produces the larger line-of-sight stellar velocity, and what does that imply for detection?
:::
::: tab Solution
System A produces the larger radial-velocity amplitude because more of the orbital motion lies along the observer’s line of sight. System B can contain the same planet but show a weaker radial signal. Thus inclination affects detectability and explains why an unknown inclination turns the mass inference into a minimum mass.
:::
::::

**Self-check:**

- What part of a radial-velocity curve constrains an orbital period?
- Why can stellar rotation and spots imitate a companion?
- What additional geometric information can a transit provide for a radial-velocity system?

## 1.4 Confirmation and Selection Bias{{attrs[#blk-confirm04]}}

:::success
**Learning Objectives**

- Explain how independent or complementary observations strengthen a planet claim.
- Predict how method sensitivity and target selection bias a discovered catalog.
:::

No single checklist confirms every planet. The appropriate tests depend on the signal and system. A candidate may be challenged with higher-resolution imaging, color-dependent photometry, repeated spectroscopy, activity indicators, timing consistency, or dynamical checks. Transit and radial velocity are especially complementary: one constrains size and alignment while the other supplies dynamical evidence and a mass constraint.

![NASA's Kepler spacecraft standing in a clean processing facility before launch](https://alembic.orz.how/d/doc-reoiglzcpiv6)

*Figure 1.4. NASA’s Kepler spacecraft prepared in a clean facility before its 2009 launch. NASA/Troy Cryder; public domain; resized for this package.*

Kepler illustrates the scale advantage of photometric surveys: one instrument can monitor many stars repeatedly. Yet a catalog is not a census without a **selection function**—a description of what the survey could detect. Transit depth favors large planets relative to their stars; alignment favors close orbits; observing duration favors short periods; precision depends on star brightness and variability. Radial velocity favors larger gravitational effects and stars whose spectral lines can be measured precisely. Follow-up adds another filter because faint or active stars are harder to characterize.

The everyday analogy is a motion-activated camera. Its photo album may contain many large animals near the sensor, but that does not prove the forest lacks small, distant, or slow-moving animals. A responsible population statement corrects for detection efficiency or clearly limits itself to the observed sample.

:::: tabs
::: tab Problem
Survey X watches stars for 30 days and reliably detects three repeated transits. Survey Y watches comparable stars for 300 days at the same precision. Which survey is better positioned to find longer-period planets, and why is a raw catalog comparison misleading?
:::
::: tab Solution
Survey Y samples a much longer time baseline, so planets with longer periods have more opportunities to transit repeatedly. A raw catalog comparison mixes the underlying population with different observing windows. Detection efficiency as a function of period and other properties must be considered before interpreting a difference in counts.
:::
::::

**Self-check:**

- Why is a second kind of signal often stronger evidence than simply collecting more of the first kind?
- List three planet or star properties that affect detectability.
- What must be known before a catalog can support a population-frequency claim?

## Synthesis{{attrs[#blk-mckbc3uwetr8]}}

Transit photometry and radial velocity begin with different observables, but they share one logic: physical interaction → recorded pattern → model → alternative tests → qualified claim. Transit depth can constrain radius ratio; stellar spectral motion can constrain a minimum mass. Geometry, noise, false positives, cadence, and target selection remain part of the result. Chapter 2 will combine these partial views to characterize a planet, while keeping the same distinction between measurement and inference.

## Asset and License Record for This Chapter{{attrs[#blk-8ph2bp6wxiuu]}}

| Asset | Source URL | License | Attribution |
|---|---|---|---|
| `detection-signal-chain.svg` | Original for this package | CC BY-SA 4.0 | Yu Wang |
| `transit-light-curve.svg` | Original for this package | CC BY-SA 4.0 | Yu Wang |
| `radial-velocity-wobble.svg` | Original for this package | CC BY-SA 4.0 | Yu Wang |
| `kepler-clean-room.jpg` | [Wikimedia Commons description page](https://commons.wikimedia.org/wiki/File:Kepler_in_Astrotech%27s_Hazardous_Processing_Facility_%28KSC-2009-1430%29.jpg) | Public domain (NASA) | NASA/Troy Cryder; resized |

**Text adaptation:** Adapted and reorganized from [Methods of detecting exoplanets](https://en.wikipedia.org/wiki/Methods_of_detecting_exoplanets), [Exoplanet](https://en.wikipedia.org/wiki/Exoplanet), and [Doppler spectroscopy](https://en.wikipedia.org/wiki/Doppler_spectroscopy) by Wikipedia contributors, CC BY-SA 4.0. Exact revisions are recorded in `metadata/SOURCE_RECORD.json`.
