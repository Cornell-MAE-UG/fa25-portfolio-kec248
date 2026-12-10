---
layout: project
title: "Torque Wrench Design"
permalink: /projects/torque-wrench/
description: "Analytical design and finite element verification of a compliant 4340 steel torque wrench."
technologies: [MATLAB, Fusion 360, ANSYS, Mechanics of Materials]
image: /assets/images/torque-wrench-4340-normal.svg
imagealt: "Finite element normal stress contour of the revised 4340 steel wrench"
show_on_home: true
order: 9
---

<style>
.wrench-figure{margin:1.4rem 0 1.8rem;text-align:center}
.wrench-figure img{width:100%;height:auto;display:block}
.wrench-figure figcaption{font-size:.85rem;line-height:1.5;margin:.5rem 0;text-align:left}
.wrench-nav{display:flex;gap:1.2rem;flex-wrap:wrap;border-block:1px solid #9997;padding:.7rem 0;margin:1.4rem 0}
.wrench-nav a{text-decoration:underline;text-underline-offset:3px}
.wrench-eq{font-family:Georgia,serif;padding:.25rem 1rem;margin:1rem 0;border-left:2px solid #9997}
.wrench-eq p{margin:.5rem 0}
.wrench-results{display:grid;grid-template-columns:repeat(auto-fit,minmax(125px,1fr));gap:1rem;margin:1.2rem 0}
.wrench-results strong{display:block;font-size:1.35rem}
.wrench-results span{font-size:.86rem}
.wrench-results>div{border-bottom:1px solid #9997;padding-bottom:.5rem}
</style>

<figure class="wrench-figure"><a href="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/wrench_dimensions.png"><img src="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/wrench_dimensions.png" alt="Dimensioned drawing of the 4340 torque wrench" loading="lazy"></a><figcaption>Figure 1. Final wrench dimensions (inches).</figcaption></figure>

**Katherine Collard | MAE 3270 | Fall 2026**  
Project completed in collaboration with [Aryaman Roongta](https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/projects/2026-torque-wrench-design/). The CAD, analysis and figures are shared project work.

<div class="wrench-results"><div><strong>600 in·lbf</strong><span>Rated torque</span></div><div><strong>1.0106 in</strong><span>Load-point deflection (FEA)</span></div><div><strong>1.76 lb</strong><span>Calculated weight</span></div></div>

For this project, we designed a non-ratcheting torque wrench with a 3/8-inch square drive. The idea is to use the horizontal deflection of the handle to indicate the applied torque. We needed at least one inch of deflection at 600 in·lbf without sacrificing the strength of the handle or the square drive.

<nav class="wrench-nav"><a href="#baseline">Baseline</a><a href="#design">Design</a><a href="#finite-element-results">Finite element results</a><a href="#manufacturing">Manufacturing</a><a href="#matlab">MATLAB</a><a href="#reflection">Reflection</a></nav>

| Requirement | Target |
|---|---:|
| Horizontal deflection at rated torque | ≥ 1.00 in |
| Static safety factor | ≥ 2 |
| Crack-growth safety factor (0.040 in crack) | ≥ 2 |
| Fatigue safety factor (100,000 cycles, R = −1) | ≥ 1.5 |

## Baseline

The given M42 tool steel wrench had a 16-inch lever arm, a 0.450-inch width in the horizontal bending direction and a 0.500-inch thickness. I started with a cantilever approximation so that I could compare the hand calculations with the ANSYS model.

| Material input | M42 |
|---|---:|
| Young's modulus | 32 Msi |
| Ultimate tensile strength | 370 ksi |
| Fatigue strength | 150 ksi |
| Fracture toughness | 15 ksi√in |
| Density | 0.29 lb/in³ |
| Material cost | $6/lb |

### Hand calculations

<div class="wrench-eq">
<p>F = T/L = 600/16 = 37.5 lbf</p>
<p>I = bh³/12 = 0.003796875 in⁴</p>
<p>σ = T(h/2)/I = 35.56 ksi</p>
<p>δ = FL³/(3EI) = 0.4214 in</p>
<p>Static factor (course ultimate-strength model) = 370/35.56 = 10.41</p>
<p>Crack-growth factor = K<sub>IC</sub>/(σ√(πa)) = 1.06, using Y = 1</p>
<p>Fatigue factor = 150/35.56 = 4.22</p>
</div>

| Result | Hand calculation | ANSYS | Difference |
|---|---:|---:|---:|
| Maximum tensile normal stress | 35.56 ksi | 96.156 ksi | +170.4% |
| Displacement | 0.4214 in (lateral) | 0.4667 in (total) | +10.75% |

<figure class="wrench-figure"><a href="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/baseline_normalstress.webp"><img src="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/baseline_normalstress.webp" alt="Baseline normal stress in global Z direction" loading="lazy"></a><figcaption>Figure 2. Baseline normal stress along the handle (global Z).</figcaption></figure>
<figure class="wrench-figure"><a href="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/baseline_displacement.webp"><img src="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/baseline_displacement.webp" alt="Baseline total deformation" loading="lazy"></a><figcaption>Figure 3. Baseline total deformation.</figcaption></figure>

The normal stress is considerably higher in ANSYS because the square drive and the change in cross section create a stress concentration that the cantilever model does not account for. Deflection depends on the stiffness along the entire handle, which is why the two deflection results are much closer. The ANSYS result is total deformation rather than only lateral displacement, so the comparison is approximate.

The baseline fails the one-inch deflection requirement and the crack-growth requirement. It passes the static and fatigue checks in the course hand calculation.

## Design

### Geometry

We settled on a solid rectangular handle with a wider head and a taper into the handle. The longer lever arm helps achieve the required deflection without having to make the entire wrench as thin as the most flexible portion.

| Dimension | Value (in) |
|---|---:|
| Drive axis to load point | 23.00 |
| Drive axis to end face | 24.00 |
| Overall length | 24.50 |
| Head width | 0.750 |
| Handle width | 0.375 |
| Thickness | 0.625 |
| Taper start / end from drive axis | 0.60 / 1.80 |
| Square drive | 0.375 |
| Drive height / engagement | 0.500 / 0.400 |
| Drive-root fillet | R 0.050 |

[Download the shared STEP model](https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/torque_wrench_4340.step)

For the final geometry, the width changes with position along the wrench. The bending moment and moment of inertia therefore need to be evaluated as functions of x rather than treating the entire wrench as a constant section.

<div class="wrench-eq">
<p>F = 600/23 = 26.087 lbf</p>
<p>M(x) = F(L − x)</p>
<p>I(x) = bh(x)³/12</p>
<p>σ(x) = 6F(L − x)/(bh(x)²)</p>
<p>δ = (F/E) ∫₀ᴸ (L − x)²/I(x) dx</p>
</div>

Numerical integration of the tapered geometry gives a nominal maximum bending stress of 37.75 ksi and a load-point deflection of 1.066 in.

### Material selection

We selected quenched and tempered AISI 4340 because the square drive needs a high yield strength and the handle needs good fracture toughness. In particular, a material that works well for the handle is not necessarily strong enough in torsion at the drive.

| Granta EduPack input | 4340 Q&T |
|---|---:|
| Young's modulus | 30.5 Msi |
| Poisson's ratio | 0.33 |
| Yield strength | 217 ksi |
| Fracture toughness | 71.9 ksi√in |
| Fatigue strength at 10⁵ cycles, R = −1 | ≈104 ksi |
| Density | 0.284 lb/in³ |
| Raw material price | $0.63–0.889/lb |

We used the lower strength and toughness values for the selected material condition. The fatigue strength is an estimate from the lower Granta curve. Using the nominal bending stress and an edge-crack geometry factor of 1.12, the handle checks are:

| Criterion | Hand calculation | Required |
|---|---:|---:|
| Yield factor | 5.75 | 2.00 |
| Crack-growth factor | 4.80 | 2.00 |
| Fatigue factor | 2.75 | 1.50 |

These factors apply to the nominal handle stress. The drive requires a separate check because its loading is predominantly torsional.

## Finite element results

<figure class="wrench-figure"><a href="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/loading_and_supports.png"><img src="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/loading_and_supports.png" alt="Clamped square drive and remote force at the load station" loading="lazy"></a><figcaption>Figure 4. Loading and boundary conditions.</figcaption></figure>

In ANSYS, the upper 0.400 in of the square drive is constrained. A remote force of 26.087 lbf in the global Y direction acts at the 23-inch load station. The handle runs along global X, so X-normal stress is used for the bending comparison and Y-directional deformation for the deflection requirement.

| Result | Analytical model | ANSYS |
|---|---:|---:|
| Maximum tensile normal stress | 37.75 ksi | 44.615 ksi |
| Load-point lateral deflection | 1.066 in | 1.0106 in |
| Maximum equivalent stress | — | 105.83 ksi |
| Static yield factor (equivalent stress) | — | 2.05 |

<figure class="wrench-figure"><a href="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/ansys_1_normal.webp"><img src="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/ansys_1_normal.webp" alt="Revised wrench X-normal stress" loading="lazy"></a><figcaption>Figure 5. X-normal stress in the 4340 wrench.</figcaption></figure>
<figure class="wrench-figure"><a href="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/max_deformation.webp"><img src="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/max_deformation.webp" alt="Directional Y deformation at the load point" loading="lazy"></a><figcaption>Figure 6. Directional Y deformation at the load station.</figcaption></figure>
<figure class="wrench-figure"><a href="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/ansys_1_equivalent.webp"><img src="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/ansys_1_equivalent.webp" alt="Equivalent von Mises stress" loading="lazy"></a><figcaption>Figure 7. Equivalent stress near the head and drive.</figcaption></figure>
<figure class="wrench-figure"><a href="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/ansys_1_deformation.webp"><img src="https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/assets/wrench/ansys_1_deformation.webp" alt="Total deformation of the revised wrench" loading="lazy"></a><figcaption>Figure 8. Total deformation contour.</figcaption></figure>

The FEM normal stress is about 18% higher than the tapered beam calculation, and the lateral deflection is about 5% lower. The final model reaches the one-inch deflection requirement, although only by 0.0106 in. Using the peak equivalent stress, the static yield factor is 217/105.83 = 2.05.

The margin on both of these results is small. Before manufacturing, I would want to refine the mesh near the drive and check how sensitive the results are to the root fillet and actual machining tolerances. The fatigue and fracture calculations are handle screening checks, not proof that the entire wrench passes under combined loading.

## Manufacturing

The shared CAD model has a solid volume of 6.212 in³. Using the selected 4340 density:

<div class="wrench-eq"><p>Weight = 6.212 × 0.284 = 1.76 lb</p><p>Net material cost = 1.76 × ($0.63–0.889/lb) = $1.11–1.57</p></div>

This is only the value of the steel in the finished part. It does not include the cost of the stock removed during machining, tooling, heat treatment, finishing or calibration. Granta lists the selected steel as functionally recyclable, but its limited salt-water resistance makes the finish worth considering.

## MATLAB

<details><summary>Baseline hand calculations</summary>
<pre><code>T = 600; L = 16; h = 0.45; b = 0.5;
E = 32e6; su = 370e3; Sf = 150e3;
KIC = 15e3; a = 0.04; Y = 1;
rho = 0.29; cost_lb = 6;

F = T/L;
A = b*h;
I = b*h^3/12;
sigma = T*(h/2)/I;
delta = F*L^3/(3*E*I);
Xo = su/sigma;
XK = KIC/(Y*sigma*sqrt(pi*a));
XS = Sf/sigma;
weight = rho*A*L;
cost = weight*cost_lb;</code></pre></details>

<details><summary>Final tapered handle calculation</summary>
<pre><code>T = 600;
L = 23;
b = 0.625;
E = 30.5e6;
Sy = 217e3;
KIC = 71.9e3;
Sf = 104e3;
a = 0.04;

F = T/L;
x = linspace(0,L,23001);
h = 0.750*ones(size(x));
taper = x > 0.6 &amp; x &lt; 1.8;
h(taper) = 0.750 - (0.750-0.375)*(x(taper)-0.6)/1.2;
h(x >= 1.8) = 0.375;

I = b*h.^3/12;
M = F*(L-x);
sigma = M.*(h/2)./I;
delta = F/E*trapz(x,(L-x).^2./I);
smax = max(sigma);
ny = Sy/smax;
nk = KIC/(1.12*smax*sqrt(pi*a));
nf = Sf/smax;</code></pre></details>

## Reflection

*Reflection reproduced from collaborator Aryaman Roongta's project write-up, with attribution.*

### 1. What would I consider before manufacturing and selling it?

The first thing I’d want to know is whether the 23-inch handle is actually comfortable to use. It gives us the deflection we wanted, but that length could be annoying if you’re trying to torque a bolt in a tight space. I’d also check whether the scale is easy to read from a normal working angle, what happens if someone pulls past the rated torque, and whether the finish holds up to greasy hands and a damp toolbox. On the cost side, I’d compare machining it from bar with forging closer to the final shape. The CAD weight tells me how much steel ends up in the wrench. I’d still need to account for the steel we cut away, the machining time, and the cost of calibrating each tool.

### 2. What else would I need to learn to design, cost, and manufacture it?

I know how to size the handle for a target deflection. I’d still need to learn how to turn that deflection into a reading I’d trust. That means designing the indicator, figuring out which tolerances affect the reading, and checking how much it changes depending on where someone grips the wrench. I’d also need to work out the machining and heat-treatment sequence. I’d want to know how much the part moves during heat treatment and which features need to be finished afterward. Once I had that process laid out, I could ask for quotes based on an actual drawing and process plan.

### 3. How would I get that information if my job depended on it?

I’d bring the drawing to a machinist and ask how they’d hold the part, which features would take the longest, and where they’d change the dimensions or tolerances. I’d talk to a calibration lab and ask to see a wrench go through a calibration so I could understand how the test is actually done. I’d also ask the material supplier for fatigue data for the specific heat-treated condition. For the questions that still matter after those conversations, I’d make a prototype, load it in both directions, and compare the readings with what I predicted.

### 4. Why is lifelong learning essential for engineers, and how would I approach it?

One thing I’ve noticed on Cornell Racing is that every time I take on more responsibility, I find out how much I still have to learn. I can be comfortable designing a part in CAD and still have no idea how a machinist would hold it or how we’d tell if it was starting to fail in testing. I expect that to keep happening as I work on bigger systems. The way I learn best is by having a real problem in front of me, taking a first pass at it, and bringing my reasoning to someone with more experience. I want to make a habit of asking *why* they would do it differently, so I can make a better call myself the next time.

## References

1. Cornell University, MAE 3270 Fall 2026 Design Project and supporting homeworks.
2. ANSYS Granta EduPack, AISI 4340 quenched and tempered material record (shared project data).
3. [Aryaman Roongta, 600 in·lbf Torque Wrench](https://cornell-mae-ug.github.io/fa25-portfolio-Aryaman-Roongta/projects/2026-torque-wrench-design/) — shared project CAD, finite element figures and analysis.

