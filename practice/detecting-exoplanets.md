# Chapter 1 Practice: Detecting Exoplanets—Signals, Geometry, and Bias

:::warning
**Demonstration only:** This practice set shows what Coursewerk can produce. It is not intended for direct use in real teaching.
:::

These 15 items instantiate the Chapter 1 assessment guides and cover every major objective. Reveal each worked answer after attempting the question.

**(Obj 1.1a · classification)**

:::: tabs
::: tab Q
Classify each as **recorded/derived from data** or **model-supported inference**: (a) calibrated flux at 02:14 UTC; (b) a repeating 6.0-day dip; (c) a planet radius of $1.7R_\oplus$; (d) an orbiting planet is the best explanation.
:::
::: tab Answer
(a) recorded observation; (b) pattern derived from the data; (c) model-supported derived property requiring stellar radius and transit modeling; (d) inference requiring alternatives to be tested.
:::
::::

**(Obj 1.1a · error analysis)**

:::: tabs
::: tab Q
Repair this claim: “The telescope photographed a planet every 3.1 days because the star’s brightness dipped.”
:::
::: tab Answer
“The telescope recorded stellar brightness dips repeating every 3.1 days. A transiting planet is one model-supported explanation, but the data are not a spatially resolved photograph and stellar or eclipsing-system alternatives must be tested.”
:::
::::

**(Obj 1.1b · causal chain)**

:::: tabs
::: tab Q
Put these transit stages in order: model fit; planet blocks part of star; photometer records lower flux; candidate period and radius ratio inferred; false positives tested.
:::
::: tab Answer
Planet blocks part of star → photometer records lower flux → model fit → candidate period and radius ratio inferred → false positives tested.
:::
::::

**(Obj 1.2a · calculation)**

:::: tabs
::: tab Q
In the simplified model, a transit depth is $\delta=0.0036$. Find $R_p/R_\star$.
:::
::: tab Answer
$$
\frac{R_p}{R_\star}\approx\sqrt{0.0036}=0.060.
$$
The planet radius is about 6.0% of the stellar radius under the stated model.
:::
::::

**(Obj 1.2a · inverse calculation)**

:::: tabs
::: tab Q
A planet has $R_p/R_\star=0.040$. Predict the simplified transit depth as a fraction and percent.
:::
::: tab Answer
$$
\delta\approx(0.040)^2=0.0016=0.16\%.
$$
:::
::::

**(Obj 1.2a–b · dependency)**

:::: tabs
::: tab Q
The measured depth stays fixed, but a new stellar model makes $R_\star$ 12% larger. How does inferred $R_p$ change? Does the transit become deeper?
:::
::: tab Answer
$R_p=R_\star\sqrt{\delta}$, so inferred $R_p$ becomes 12% larger. The measured depth does not change; only the physical scale assigned to the same radius ratio changes.
:::
::::

**(Obj 1.2b · multiple choice)**

:::: tabs
::: tab Q
Which statement is defensible after no transit is found?

A. The star has no planets.  
B. No planet crossed the stellar disk with a detectable signal during these observations.  
C. Every planet must be face-on.  
D. Radial velocity will also find nothing.
:::
::: tab Answer
**B.** A planet may have an unfavorable orientation, small signal, long period, or event outside the observing window. Non-detection is conditional on method sensitivity and coverage.
:::
::::

**(Obj 1.2b · false-positive triage)**

:::: tabs
::: tab Q
Odd-numbered dips are noticeably deeper than even-numbered dips. What alternative deserves attention, and why?
:::
::: tab Answer
An eclipsing binary deserves attention. Alternating primary and secondary eclipses can have different depths, while a single planet on a stable orbit should not normally alternate between two eclipse depths this way.
:::
::::

**(Obj 1.3a · graph interpretation)**

:::: tabs
::: tab Q
A radial-velocity curve reaches positive maxima at days 4, 16, and 28. What period is indicated?
:::
::: tab Answer
Consecutive equivalent phases are $16-4=12$ days and $28-16=12$ days apart, so the indicated period is **12 days**.
:::
::::

**(Obj 1.3a · Doppler direction)**

:::: tabs
::: tab Q
When a star moves toward Earth, do its spectral lines shift to shorter or longer wavelengths? What happens about half an orbit later in a simple circular view?
:::
::: tab Answer
Toward Earth produces a shift to shorter wavelengths (blueshift). About half an orbit later the star moves away and the lines shift to longer wavelengths (redshift).
:::
::::

**(Obj 1.3b · inclination)**

:::: tabs
::: tab Q
For the same true system, compare simplified radial amplitudes at $i=90°$ and $i=30°$ using the $\sin i$ dependence.
:::
::: tab Answer
$\sin90°=1$ and $\sin30°=0.5$. The 30° system shows half the line-of-sight amplitude of the edge-on system. This is why unknown inclination leads to a minimum-mass quantity.
:::
::::

**(Obj 1.3b · evidence comparison)**

:::: tabs
::: tab Q
The velocity period equals the star’s rotation period, and spectral-line shapes change in phase. Which hypothesis gains support, and what should happen next?
:::
::: tab Answer
Stellar activity gains support because rotation and changing line shapes can imitate velocity. Continue multi-season observations, compare activity indicators, and model or separate the activity before claiming a planet.
:::
::::

**(Obj 1.4a · follow-up choice)**

:::: tabs
::: tab Q
A transit candidate lies in a crowded field. Choose one follow-up aimed at blending and one aimed at dynamical confirmation.
:::
::: tab Answer
Higher-resolution imaging can identify nearby contaminating stars or blended binaries. Radial-velocity monitoring can seek a dynamical signal with the same period and constrain companion mass.
:::
::::

**(Obj 1.4b · comparison)**

:::: tabs
::: tab Q
At equal photometric precision, rank these for transit detectability: (A) large planet, 3-day orbit, quiet small star; (B) small planet, 300-day orbit, variable large star. Explain.
:::
::: tab Answer
A ranks much higher: its radius ratio is larger, its transits repeat often, and the quiet small star produces a cleaner, deeper fractional signal. The ranking describes detectability, not intrinsic abundance.
:::
::::

**(Obj 1.4a–b · synthesis)**

:::: tabs
::: tab Q
A 40-day survey reports mostly large planets with periods below 10 days. Write a two-sentence catalog conclusion that avoids claiming those planets dominate the underlying population.
:::
::: tab Answer
“Large, short-period planets dominate the detections in this 40-day survey, consistent with their deeper signals and repeated transit opportunities. The underlying planet population cannot be inferred from raw counts until geometry, detection efficiency, observing window, target properties, and follow-up selection are modeled.”
:::
::::

**Text adaptation:** Chapter concepts are adapted and reorganized from the revision-bound Wikipedia sources in `metadata/SOURCE_RECORD.json`, CC BY-SA 4.0.
