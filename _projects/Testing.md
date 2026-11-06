---
layout: project
title: "Testing"
description: "Designed Instron test fixtures and used controlled experiments, beam theory, and failure analysis to isolate apparent compliance in FSAE structural-equivalency tests."
technologies: [CAD, Instron, Experimental Mechanics, MATLAB, Composite Testing, FSAE SES]
image: /assets/images/racecar.jpeg
imagealt: "Cornell Racing Formula SAE vehicle"
show_on_home: true
order: 2
---

# Testing | Designing an Instron Test Program and Diagnosing Unexpected Compliance

*Cornell Racing | Monocoque and Composites | 2026–27*

> **Engineering challenge:** Our new Instron setup appeared to measure only **60–80% of steel's nominal Young's modulus** in thin-wall reference-tube three-point bending. Rather than assume the new machine or my fixtures were inaccurate, I designed a set of comparison tests that isolated the cause. A thicker-steel control returned **99.7% of the reference modulus**. Together with deformation observed in the thin-walled specimens, that result pointed toward local wall indentation and section distortion as major contributors to *apparent* compliance. We are now investigating square tubing as an alternative baseline geometry, subject to SES acceptance and revalidation.

## 1 | The engineering problem

As Monocoque Lead, I helped move our FSAE composite structural-equivalency testing to a new Instron machine. I CAD-modeled and designed fixtures for our mechanical tests, considering how the load would be introduced into each specimen, support conditions, machine integration, and repeatability. The campaign includes composite sandwich-panel three-point bending and a steel-tube comparison test used to establish the baseline for the Structural Equivalency Spreadsheet (SES).

For the three-point-bend comparison, the objective is not simply to produce a force-versus-displacement curve. We must relate the measured response to **known section stiffness and material behavior**, and distinguish actual beam bending from compliance contributed by load introduction, local deformation, and the apparatus.

**Suggested figure 1:** *CAD isometric view of my Instron bending fixture beside a photograph of the installed assembly.* Add images to /assets/images/ and replace this note with a figure. Annotate the 400 mm support span, 50 mm-radius loading nose, two steel specimens, and the support rollers.

## 2 | First results: an implausibly low apparent modulus

Our early thin-wall tube tests gave values corresponding to approximately **60–80% of a nominal 200 GPa steel modulus**. In other words, the stiffness derived from the initial force–crosshead-displacement curves suggested an apparent modulus on the order of **120–160 GPa**, depending on the test and selected linear interval.

That discrepancy mattered. If interpreted as a true material property, it would imply that ordinary structural steel was behaving far outside its expected elastic range. But the measurement was of the **entire specimen–contact–fixture–machine system**, not an isolated uniaxial material test. I treated the discrepancy as a test-method problem to investigate, rather than immediately altering the composite design to fit questionable data.

**Suggested figure 2:** *Overlay of representative force–displacement curves for thin-wall tubes, with the fitted linear segments explicitly highlighted.* Include units, specimen dimensions, span, fitting window, and whether displacement is crosshead travel or an independent sensor measurement. These raw curves and fitting endpoints should be added before drawing quantitative conclusions about local-crush magnitude.

## 3 | Beam theory: what should the test measure?

For a simply supported beam with a central point load, under small-deflection, linear-elastic Euler–Bernoulli assumptions:

$$
\delta_{\mathrm{beam}}=\frac{P L^3}{48 E I}
$$

The elastic force–deflection slope is therefore

$$
k_{\mathrm{beam}}=\frac{\Delta P}{\Delta\delta_{\mathrm{beam}}}=\frac{48EI}{L^3},
\qquad
E_{\mathrm{app}}=\frac{L^3}{48I}\left(\frac{\Delta P}{\Delta\delta_{\mathrm{measured}}}\right).
$$

Here, $P$ is load, $L$ is support span, $E$ is Young's modulus, and $I$ is the second moment of area about the bending axis. For **two identical tubes loaded in parallel**, the ideal total stiffness doubles:

$$
k_{\mathrm{pair}}=\frac{96EI}{L^3}
$$

and the apparent modulus inferred from the **total measured load** is

$$
\boxed{E_{\mathrm{app,pair}}=\frac{L^3}{96I}\frac{\Delta P_{\mathrm{total}}}{\Delta\delta_{\mathrm{measured}}}}
$$

The two-tube equation assumes equal load sharing, identical geometry, and a common displacement. A factor-of-two error is possible if the *pair's total force* is mistakenly processed using a *single-tube* equation.

### Reference round tube: section-property calculation

For an ideal round hollow tube with outer diameter $D$ and wall thickness $t$,

$$
I_{\mathrm{round}}=\frac{\pi}{64}\left[D^4-(D-2t)^4\right].
$$

Taking a nominal **25.4 mm outside diameter** and **1.60 mm wall thickness** gives

$$
D_{\mathrm{inner}}=25.4-2(1.60)=22.2\ \mathrm{mm}
$$

$$
I_{\mathrm{round}}=\frac{\pi}{64}(25.4^4-22.2^4)
\approx \boxed{8{,}509\ \mathrm{mm^4}}.
$$

With $E=200{,}000\ \mathrm{N/mm^2}$ and $L=400\ \mathrm{mm}$, the theoretical **initial linear slope** for two ideal tubes is

$$
k_{\mathrm{pair,round}}
=\frac{96(200{,}000)(8{,}509)}{400^3}
\approx \boxed{2{,}553\ \mathrm{N/mm}}.
$$

This is a theoretical elastic benchmark, **not** a claim that our measured load curve followed it. Actual tube dimensions, material certification, contact compliance, geometric nonlinearity, and the fitting interval all matter.

### Converting our 60–80% readings

If $E_{\mathrm{app}}/E_{\mathrm{reference}}=0.60$ to $0.80$ and the reference modulus is assumed to be 200 GPa:

$$
E_{\mathrm{app}}=0.60(200)\ \text{to}\ 0.80(200)
=\boxed{120\text{–}160\ \mathrm{GPa}}.
$$

Since the apparent modulus is proportional to measured slope, these figures represent **20–40% lower force/displacement slope** than the idealized reference value. They do **not** establish that the steel's intrinsic modulus decreased by 20–40%.

## 4 | Testing the hypothesis: was it the Instron or the fixture?

My first hypothesis was that the new Instron arrangement or fixture flexibility could be contaminating displacement measurements. To challenge it, we ran a **thicker-steel control specimen** that was less susceptible to local wall collapse.

That specimen returned **99.7% accuracy relative to the assumed steel-modulus reference**.

For example, using a 200 GPa reference solely to interpret that percentage:

$$
E_{\mathrm{app,control}}=0.997(200)=\boxed{199.4\ \mathrm{GPa}}
$$

$$
\mathrm{Accuracy}=100\left(1-\frac{|E_{\mathrm{app}}-E_{\mathrm{ref}}|}{E_{\mathrm{ref}}}\right)=99.7\%.
$$

The agreement strongly **reduced the likelihood of a large, universal calibration or fixture-stiffness error**: the setup could reproduce a reasonable modulus under a different specimen condition. It did **not** prove zero fixture compliance for every load, force range, contact geometry, or test configuration.

This was the turning point in our troubleshooting. Rather than repeating the same thin-wall experiment and hoping the error disappeared, we changed a variable that could discriminate between competing explanations.

| Experiment / observation | Result | What it supports |
|---|---|---|
| Thin-wall baseline tube bending | Apparent modulus ~60–80% of nominal steel | Large system-level compliance and/or analysis discrepancy exists |
| Thicker-steel control | 99.7% of reference modulus | A universal machine/fixture modulus error is unlikely to explain the entire discrepancy |
| Thin-wall specimen inspection | Visible localized crushing/distortion at load contact | Local deformation is a plausible contributor to excess displacement |
| Proposed square-tube comparison | **Not yet validated here** | Can test whether changing load-contact geometry reduces indentation |

**Suggested figure 3:** *Side-by-side thin-wall and thick-wall force–displacement plots, same axis units and clearly stated geometries, plus photographs showing the thick-wall control test.*

## 5 | Diagnosing the displacement: global bending versus local crushing

A critical lesson was that **crosshead travel is not automatically midspan beam deflection**. A useful first-order accounting model is

$$
\boxed{
\delta_{\mathrm{crosshead}}
=
\delta_{\mathrm{global\ bending}}
+\delta_{\mathrm{contact/indentation}}
+\delta_{\mathrm{supports}}
+\delta_{\mathrm{machine/fixture}}
+\delta_{\mathrm{seating}}
}
$$

Local indentation includes deformation of the steel wall under the upper loading nose and potentially flattening where the tube rests on supports. Some components are nonlinear, and the decomposition is an engineering model rather than a directly measured breakdown.

For a **thin-walled round tube**, a curved wall under concentrated contact loading can ovalize and indent before the entire specimen responds as an ideal beam. That local movement adds crosshead displacement without the corresponding global bending assumed by the elementary beam equation. Inverting the equation then returns an artificially low **apparent** Young's modulus.

In our tests, we observed local crushing in the thinner sections. The initial SES-based local-crush correction did not appear to represent the complete deformation we observed. I therefore treated the correction as a model to question, not as proof that every additional millimeter must be true beam flexure.

**Important mathematical check:** A previously circulated expression,

$$
\delta_{\mathrm{local}}=\frac{P^2R^2t}{16\pi S_y^2I^2},
$$

should **not** be presented as a validated SES law without checking the original spreadsheet formula, its cell definitions, and its units. If $P$ is force, $R,t$ are lengths, $S_y$ is stress, and $I$ is area moment of inertia, its right-hand side has dimensions of **inverse length**, not displacement. That mismatch is a reason to audit the workbook rather than repeat a potentially miscopied equation as fact.

**Suggested figure 4:** *Close-up photographs of a deformed thin-walled round tube beneath the loading nose and at the support contacts.* Label where local indentation is distinct from global bending. If possible, photograph cross-sections before and after testing.

## 6 | Engineering response: evaluate a square cross-section

Our next design iteration is to evaluate **1 in × 1 in × 0.065 in square steel tubing**. The purpose is to change the way load enters the thin-walled section and reduce the severe local crushing seen with round tubing. The flat upper surface may improve contact behavior, but **it does not eliminate local plate bending or buckling**. This is a hypothesis to verify experimentally.

The geometry also affects the *global beam stiffness*. For a nominal square hollow section, ignoring rounded corners:

$$
I_{\mathrm{square}}=\frac{b^4-(b-2t)^4}{12}.
$$

Using $b=25.4$ mm and $t=1.60$ mm for an apples-to-apples geometric comparison:

$$
I_{\mathrm{square}}
=\frac{25.4^4-22.2^4}{12}
\approx \boxed{14{,}445\ \mathrm{mm^4}}.
$$

Comparing the idealized round and square sections:

$$
\frac{I_{\mathrm{square}}}{I_{\mathrm{round}}}
=\frac{14{,}445}{8{,}509}
\approx \boxed{1.70}.
$$

Therefore, for the same material, force and span:

$$
\frac{\delta_{\mathrm{square}}}{\delta_{\mathrm{round}}}
=\frac{I_{\mathrm{round}}}{I_{\mathrm{square}}}
\approx \boxed{0.589}.
$$

**The ideal square section would bend approximately 41% less under the same elastic force.** This is an effect of *section moment of inertia*, separate from any reduction in local contact crushing.

For two ideal square tubes at 400 mm span:

$$
k_{\mathrm{pair,square}}
=\frac{96(200{,}000)(14{,}445)}{400^3}
\approx \boxed{4{,}334\ \mathrm{N/mm}}.
$$

These values use a **1.60 mm illustrative wall**, whereas the proposed purchased **0.065 in wall is 1.651 mm nominal**; the actual measured wall thickness and manufacturing corner radii must be entered into the final calculation. A fair assessment must not mistake a stiffer geometric baseline for a recovered material modulus.

**SES compliance checkpoint:** A square section's meeting a Size B dimensional/section-property criterion is **not itself confirmation that it is an authorized substitute for the specified two-tube comparison baseline**. Before using the new geometry for submission, we must verify the current 2027 rules and SES instructions or obtain organizer clarification. A stiffer steel reference can also raise the composite panel equivalency benchmark.

**Suggested figure 5:** *Dimensioned round-versus-square cross-section CAD comparison, with actual wall thickness and computed second moments of area; then show the measured force–displacement curves once square-tube data exist.*

## 7 | What I would validate next

1. **Audit the computation.** Verify the pair-versus-single-tube factor, force and displacement units, support span, actual tube dimensions, and the linear fit used to determine $\Delta P/\Delta\delta$.
2. **Measure local displacement independently.** Use an appropriately positioned displacement sensor or DIC to distinguish global midspan bending from load-nose indentation. A sensor under the tube is useful, but is **not automatically immune** to local cross-section deformation.
3. **Quantify fixture effects.** Use a sufficiently stiff control and, where appropriate, an independently measured fixture-compliance curve over the relevant force range.
4. **Compare matched specimens.** Keep support span, loading-nose radius, loading rate, specimen preparation, and analysis method consistent across tests; record whether both tubes share load equally.
5. **Validate the baseline with SES.** Confirm the required tube geometry, treatment of crushing and supports, displacement to the specified endpoint, and permitted corrections before reporting equivalency.
6. **Publish the full evidence.** Include raw CSVs, a reproducible MATLAB analysis script, measured dimensions, fit windows, photos, and sensitivity to the fitting interval.

## 8 | What I learned

The most valuable result was not the 99.7% control measurement by itself. It was the **sequence of reasoning**:

**Discrepant result → competing hypotheses → controlled test → interpretation → redesigned experiment.**

I learned that a test can be repeatable and still measure the wrong physical quantity. I also learned to distinguish three things that are easy to conflate: **material modulus** ($E$), **section stiffness** ($EI$), and **system stiffness** (the slope of load versus measured crosshead displacement). A convincing engineering conclusion requires those to be separated by theory, independent measurements, and deliberate test design.

This work brought together **CAD/fixture design, hands-on Instron experimentation, solid mechanics, numerical data processing, failure-mode observation, and regulatory validation**. It also reinforced the engineering habit I value most: when results contradict physics, do not change the expected physics to match the plot. Find out what the test actually measured.

---

### References and data transparency

- Formula SAE Structural Equivalency Spreadsheet (SES), **2027 edition**: governing calculations and rules must be confirmed against the version submitted by the team.
- Cornell Racing monocoque technical reports and historical test documentation.
- Elementary Euler–Bernoulli simply supported center-load beam model; assumptions and limitations stated above.
- **Measurements supplied in this case study:** 60–80% initial apparent modulus and 99.7% thick-steel control agreement, as reported during our team's troubleshooting. Raw force–displacement CSVs and photo documentation are not yet embedded; calculated example stiffnesses use explicitly stated nominal dimensions and assumed $E$.

*Image/graph placeholders are intentional: add original photographs and datasets before using this as a finalized experimental report.*
