# Chapter 1 Assessment Guide: Detecting Exoplanets—Signals, Geometry, and Bias

> **Demonstration only:** This guide shows what Coursewerk can produce. It is not intended for direct use in real teaching.

## Source and Format

Adapted and reorganized from the revision-bound Wikipedia sources listed in `metadata/SOURCE_RECORD.json` (CC BY-SA 4.0). Audience: introductory undergraduate astronomy. This document is assessment-design guidance, not a question bank or an instructor answer key.

## General Assessment Priorities

- Require learners to name the observable before the inferred planet property.
- Mix qualitative reasoning, graph reading, calculation, and critique of claims.
- Credit explicit assumptions and alternative explanations, not just a numerical result.
- Use complementary methods and selection effects in synthesis tasks.

## Objective 1.1a: Distinguish a directly observed quantity from a planetary property inferred through a model

### Target understanding

Mastery means correctly labeling recorded flux, wavelength, time, and uncertainty as observations while labeling period, radius, mass, and planet status as model-supported inferences.

### Question guides

#### Guide A — Claim-layer classification

- **Variables & ranges:** 5–9 statements drawn from a light curve or spectrum; include raw/calibrated observation, pattern, model, and inference.
- **Constraint / relationship:** every set must contain at least one ambiguous statement that requires justification.
- **Contexts:** transit survey, spectrograph night, archival reanalysis.
- **Answer formats:** sorting, multiple choice with rationale, annotated paragraph.
- **Worked instantiation:** “The star dimmed 0.4%; therefore its planet has radius 2 Earth radii.” The dimming is observed; the radius is inferred and also requires the stellar radius and a transit model.

#### Guide B — Repair an overclaim

- **Variables & ranges:** one 15–35-word claim; vary signal type and confidence.
- **Constraint / relationship:** revision must identify observation, model, uncertainty, and one alternative.
- **Contexts:** press release, lab report, figure caption.
- **Answer formats:** short rewrite, rubric-scored explanation, peer review.
- **Worked instantiation:** Replace “We saw a planet” with “We measured periodic stellar dimming consistent with a transit; stellar variability and eclipsing-star alternatives require testing.”

### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Analyze | Annotate every clause in a short discovery narrative. |
| Group discussion | Evaluate | Compare two headlines for evidential accuracy. |
| Quiz | Understand | Classify five statements with one-sentence rationales. |
| Exam | Evaluate | Repair an overclaim using supplied uncertainty. |
| Project/activity | Create | Write a layered caption for a provided plot. |

## Objective 1.1b: Trace the causal chain from an orbiting planet to a recorded time series or spectrum

### Target understanding

Learners connect physical interaction, observable effect, instrument record, model, and test rather than jumping directly from “planet” to “data.”

### Question guides

#### Guide A — Reconstruct the chain

- **Variables & ranges:** 5–7 shuffled stages; choose transit or radial velocity.
- **Constraint / relationship:** each arrow must include a causal verb.
- **Contexts:** photometer, spectrograph, simulated observing proposal.
- **Answer formats:** ordering, flow explanation, oral reasoning.
- **Worked instantiation:** Planet crosses star → blocks light → photometer records lower flux → periodic model is fit → eclipsing-binary alternatives are tested.

#### Guide B — Missing-link diagnosis

- **Variables & ranges:** remove one stage from a complete chain.
- **Constraint / relationship:** learner supplies the missing stage and explains why the chain otherwise fails.
- **Contexts:** methods section, instrument diagram, observation log.
- **Answer formats:** short answer, multiple choice plus rationale, concept map.
- **Worked instantiation:** “Star moves toward Earth → ___ → spectrograph records shifted lines.” Missing link: emitted/absorbed spectral features are Doppler-shifted to shorter wavelengths.

### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Apply | Build both method chains and compare them. |
| Group discussion | Analyze | Find the weakest link in a proposed claim. |
| Quiz | Understand | Order shuffled stages. |
| Exam | Analyze | Supply and justify two missing links. |
| Project/activity | Create | Design an evidence-chain infographic in plain language. |

## Objective 1.2a: Use the simplified transit relation $\delta\approx(R_p/R_\star)^2$

### Target understanding

Learners solve forward and inverse radius-ratio problems with units or relative radii and recognize that stellar-radius uncertainty propagates linearly to planet radius.

### Question guides

#### Guide A — Forward and inverse calculation

- **Variables & ranges:** $\delta=10^{-4}$–$0.03$; $R_\star=0.2$–$2.0R_\odot$; rotate the unknown.
- **Constraint / relationship:** $R_p/R_\star=\sqrt{\delta}$ under the stated simplified model.
- **Contexts:** candidate table, stellar-radius revision, survey threshold.
- **Answer formats:** numerical short answer, multiple choice, worked solution.
- **Worked instantiation:** $delta=0.0025$ gives $R_p/R_\star=0.050$.

#### Guide B — Error propagation reasoning

- **Variables & ranges:** stellar-radius revision of −15% to +15%; fixed measured depth.
- **Constraint / relationship:** $R_p=R_\star\sqrt{\delta}$, so the fractional planet-radius revision matches the stellar-radius revision when depth is fixed.
- **Contexts:** new stellar catalog, binary contamination correction.
- **Answer formats:** prediction, calculation, explanation.
- **Worked instantiation:** a 6% smaller $R_\star$ makes the inferred $R_p$ 6% smaller at unchanged depth.

### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Apply | Rotate depth, radius ratio, and planet radius as unknowns. |
| Group discussion | Analyze | Compare two stars with the same depth. |
| Quiz | Apply | One square-root calculation and one trend item. |
| Exam | Analyze | Include a stellar-radius revision and interpretation. |
| Project/activity | Create | Build a transparent radius-calculation spreadsheet. |

## Objective 1.2b: Explain alignment, stellar size, noise, and false-positive limits of transits

### Target understanding

Learners distinguish detectability from existence and can propose tests for blending, grazing binaries, and stellar variability.

### Question guides

#### Guide A — Detectability ranking

- **Variables & ranges:** 3–5 systems varying radius ratio, period, inclination, noise, and observing duration.
- **Constraint / relationship:** rank by expected transit detectability, with no claim about intrinsic abundance.
- **Contexts:** mission target selection, ground versus space survey.
- **Answer formats:** ranking with rationale, matrix, multiple choice.
- **Worked instantiation:** a large close-in planet around a quiet small star ranks above a small long-period planet around a variable large star.

#### Guide B — False-positive triage

- **Variables & ranges:** light-curve depth, odd/even depth difference, color dependence, nearby source, secondary eclipse.
- **Constraint / relationship:** choose the most informative next test and state which alternative it targets.
- **Contexts:** blended aperture, grazing binary, planet candidate.
- **Answer formats:** short plan, decision tree, structured response.
- **Worked instantiation:** alternating shallow/deep events motivate testing an eclipsing binary rather than declaring one planet period.

### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Analyze | Rank cases and identify decisive follow-up. |
| Group discussion | Evaluate | Defend competing explanations for one curve. |
| Quiz | Understand | Interpret why no transit is inconclusive. |
| Exam | Evaluate | Diagnose a blended binary with supplied clues. |
| Project/activity | Create | Draft a candidate-vetting protocol. |

## Objective 1.3a: Explain reflex motion, Doppler shifts, and a radial-velocity curve

### Target understanding

Learners connect direction of stellar motion to red/blueshift and connect repeated velocity extrema to orbital period without treating the schematic curve as raw wavelength data.

### Question guides

#### Guide A — Curve interpretation

- **Variables & ranges:** period 1–300 days; amplitude 1–200 m/s; phase shifted plots.
- **Constraint / relationship:** identify toward/away phases, zero crossings, and period from a supplied curve.
- **Contexts:** observing proposal, candidate comparison.
- **Answer formats:** plot annotation, short answer, multiple choice.
- **Worked instantiation:** maxima 12 days apart on consecutive cycles imply a 12-day period; positive-velocity convention must be stated.

#### Guide B — Cause-to-spectrum explanation

- **Variables & ranges:** select star position at 4–8 orbital phases.
- **Constraint / relationship:** use line-of-sight motion and Doppler direction consistently.
- **Contexts:** orbit sketch, animated spectrum, instrument log.
- **Answer formats:** caption, ordered sequence, oral explanation.
- **Worked instantiation:** when the star approaches, its lines shift to shorter wavelengths; half an orbit later they shift longer.

### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Apply | Annotate a full curve and orbit sketch. |
| Group discussion | Analyze | Reconcile two sign conventions. |
| Quiz | Understand | Match motion direction and line shift. |
| Exam | Analyze | Infer period and phase from a graph. |
| Project/activity | Create | Explain a radial-velocity animation for a public audience. |

## Objective 1.3b: Interpret $M_p\sin i$ and identify stellar activity as a competing signal

### Target understanding

Learners explain why unknown inclination produces a minimum mass and use activity indicators or signal coherence to distinguish planet and star hypotheses.

### Question guides

#### Guide A — Inclination comparison

- **Variables & ranges:** inclination 10°–90°; same true system or same observed amplitude.
- **Constraint / relationship:** observed radial component scales with $\sin i$ in the simplified comparison.
- **Contexts:** transiting versus non-transiting candidates.
- **Answer formats:** ranking, qualitative trend, simple sine calculation when supplied.
- **Worked instantiation:** the same planet at 30° has half the line-of-sight amplitude of the edge-on case because $\sin30°=0.5$.

#### Guide B — Activity versus planet

- **Variables & ranges:** velocity period, rotation period, line-shape indicator, spot signal, multi-season stability.
- **Constraint / relationship:** evidence tied to stellar rotation/activity weakens a pure orbital interpretation.
- **Contexts:** active dwarf, sparse data, multi-planet fit.
- **Answer formats:** evidence table, hypothesis comparison, next-observation plan.
- **Worked instantiation:** a velocity period matching both starspot modulation and changing line shape favors activity until an orbital signal is separated.

### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Apply | Compare amplitudes across inclinations. |
| Group discussion | Evaluate | Weigh planet and activity evidence. |
| Quiz | Understand | Explain “minimum mass.” |
| Exam | Analyze | Combine inclination and activity clues. |
| Project/activity | Create | Propose a cadence that tests signal coherence. |

## Objective 1.4a: Explain why complementary observations strengthen confirmation

### Target understanding

Learners select follow-up that probes an independent consequence or a specific alternative rather than merely repeating the same ambiguous observation.

### Question guides

#### Guide A — Follow-up selection

- **Variables & ranges:** one candidate plus 3–6 possible observations.
- **Constraint / relationship:** each chosen observation must name the alternative or parameter it tests.
- **Contexts:** transit candidate, RV candidate, blended field.
- **Answer formats:** ranked plan, multiple response, memo.
- **Worked instantiation:** high-resolution imaging tests nearby blends; radial velocity tests dynamical mass for a transit candidate.

#### Guide B — Evidence convergence

- **Variables & ranges:** 2–4 partially independent signals with uncertainties.
- **Constraint / relationship:** claim strength must reflect agreement and remaining conflicts.
- **Contexts:** validation report, telescope-allocation decision.
- **Answer formats:** confidence ranking, argument map, written conclusion.
- **Worked instantiation:** matching transit and RV periods strengthen one-orbit interpretation, while an activity-correlated RV signal keeps uncertainty open.

### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Analyze | Match each test to the alternative it addresses. |
| Group discussion | Evaluate | Allocate limited follow-up time. |
| Quiz | Apply | Choose the most complementary observation. |
| Exam | Evaluate | Write a bounded confirmation conclusion. |
| Project/activity | Create | Design a candidate-validation workflow. |

## Objective 1.4b: Predict how detection thresholds and geometry bias a discovered catalog

### Target understanding

Learners separate observed counts from underlying occurrence and reason about geometry, signal size, cadence, target properties, and follow-up feasibility.

### Question guides

#### Guide A — Survey comparison

- **Variables & ranges:** baselines 20–1000 days; precision 20–1000 ppm; host samples 1,000–200,000.
- **Constraint / relationship:** compare detection opportunity while holding stated factors fixed.
- **Contexts:** two missions, old versus revised pipeline.
- **Answer formats:** trend prediction, table, short essay.
- **Worked instantiation:** a 300-day baseline is better positioned than 30 days to record multiple long-period transits at equal precision.

#### Guide B — Catalog claim audit

- **Variables & ranges:** one frequency claim plus a stated detection threshold or missing completeness correction.
- **Constraint / relationship:** learner must identify selection variables and rewrite the claim’s scope.
- **Contexts:** conference abstract, popular article, catalog release.
- **Answer formats:** critique, corrected caption, rubric-scored memo.
- **Worked instantiation:** “Hot Jupiters dominate nature” becomes “Large, short-period planets dominate this raw detected sample; occurrence requires detection-efficiency correction.”

### Design guidance by purpose

| Purpose | Cognitive level | How to design the task |
|---|---|---|
| Homework | Analyze | Compare two survey windows and precisions. |
| Group discussion | Evaluate | Audit a catalog headline. |
| Quiz | Understand | Identify the direction of one bias. |
| Exam | Evaluate | Separate completeness from abundance. |
| Project/activity | Create | Draft a selection-function checklist for a mock survey. |

## Rubric Themes for Chapter 1

| Evidence of mastery | What to look for |
|---|---|
| Observation–inference separation | Recorded quantities and model-derived properties are labeled correctly. |
| Causal reasoning | Every arrow from system to claim has a physical or analytical justification. |
| Quantitative accuracy | Transit ratios, periods, units, and inclination trends are handled correctly. |
| Alternative testing | False positives and stellar activity are tied to discriminating observations. |
| Bias awareness | Claims distinguish detected samples from underlying populations. |
| Claim calibration | Conclusions state assumptions, uncertainty, and unresolved alternatives. |
