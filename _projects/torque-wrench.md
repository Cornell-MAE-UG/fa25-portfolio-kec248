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

## MAE 3270 — Strength of Materials

Katherine Collard · Fall 2026

The goal of this project is to design a non-ratcheting, horizontally indicating 3/8-inch drive torque wrench rated for 600 in-lbf. Unlike a conventional structural design, the handle needs to be compliant enough to indicate torque while maintaining sufficient strength under fully reversed loading.

<style>
.tw-hero,.tw-statgrid,.tw-stat,.tw-method,.tw-comparison,.tw-reflection,.tw-note{background:transparent;color:inherit;box-shadow:none;border-radius:0}
.tw-hero{margin:1rem 0;padding:0;border:0}.tw-hero h2{font-size:1.25rem;margin:.5rem 0}.tw-kicker{display:none}
.tw-nav{display:flex;gap:1.15rem;flex-wrap:wrap;margin:1rem 0 2rem;padding:.65rem 0;border-top:1px solid #9998;border-bottom:1px solid #9998;font-size:.9rem}.tw-nav a{color:inherit;text-decoration:underline;text-underline-offset:.2em}
.tw-sectionlabel{display:none}.tw-statgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:1rem;margin:1rem 0}.tw-stat{border-bottom:1px solid #9998;padding:.45rem 0}.tw-stat strong{display:block;font-size:1.2rem}.tw-stat small{display:block;font-size:.8rem}
.tw-figuregrid{display:grid;grid-template-columns:1fr;gap:1.6rem;margin:1.2rem 0}.tw-figuregrid figure,.tw-figure{margin:0;text-align:center}.tw-figuregrid img,.tw-figure img{width:100%;height:auto;display:block}.tw-figuregrid figcaption,.tw-figure figcaption{font-size:.85rem;line-height:1.5;margin:.55rem auto 0;max-width:92%;text-align:left}
.tw-method{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:1rem;margin:1rem 0}.tw-method article{padding:.5rem 0;border-top:1px solid #9998}.tw-method h4{margin:0 0 .5rem}.tw-method .formula{font-family:Georgia,serif;font-size:1.1rem}
.tw-equations{border-left:2px solid #9998;padding:.25rem 1.2rem;margin:1rem 0;font-family:Georgia,serif}.tw-equations p{margin:.6rem 0}.tw-note{border-left:2px solid #9998;padding:.6rem 1rem;font-size:.9rem}.tw-reflection{margin:1.2rem 0}.tw-reflection h4{margin-bottom:.4rem}
.tw-drawing{background:#fff;padding:.5rem;border:1px solid #aaa;margin:1.4rem 0}.tw-drawing svg{display:block;width:100%;height:auto}.tw-drawing figcaption{color:#303030;font-size:.84rem;text-align:left;padding:.6rem}
.tw-comparison{display:none}.tw-section{scroll-margin-top:2rem}
</style>
<nav class="tw-nav" aria-label="Project sections"><a href="#baseline">Baseline</a><a href="#redesign">Design</a><a href="#cad-validation">Finite element results</a><a href="#impact">Manufacturing</a><a href="#matlab">MATLAB</a><a href="#reflection">Reflection</a></nav>

| Design requirement | Minimum |
|---|---:|
| Horizontal deflection at rated torque | 1 in |
| Static safety factor | 2 |
| Crack growth safety factor (0.04 in crack) | 2 |
| Fatigue safety factor (100,000 cycles, R = −1) | 1.5 |

<div id="baseline" class="tw-section"></div>

## Baseline design: M42 steel

The original rectangular wrench is treated as a cantilever loaded with a lateral force at distance L from the drive. Reproducing the assignment's sample results provides a check of the analytical model before changing the material or geometry.

| Input | Value |
|---|---:|
| Rated torque | 600 in-lbf |
| Lever arm | 16 in |
| Horizontal width h | 0.45 in |
| Vertical thickness b | 0.50 in |
| Young's modulus | 32 Msi |
| Ultimate tensile strength | 370 ksi |
| Fatigue strength | 150 ksi |
| Fracture toughness | 15 ksi√in |
| Density | 0.29 lb/in³ |
| Material price | $6/lb |

### Analytical model

<figure style="margin:1rem 0;border:1px solid #aabac4;border-radius:10px;padding:1rem">
<svg viewBox="0 0 700 230" width="100%" role="img" aria-label="Cantilever idealization with lateral force at sixteen inches from the drive axis">
<defs><marker id="tw-arrow" markerWidth="9" markerHeight="9" refX="7" refY="3" orient="auto"><path d="M0 0L7 3L0 6Z" fill="#b94638"/></marker></defs>
<rect x="115" y="89" width="500" height="38" rx="2" fill="#a8bbc7" stroke="#47697e" stroke-width="2"/><rect x="95" y="68" width="38" height="80" fill="#537389" stroke="#34576c"/><path d="M95 64V152M95 68l-15 12m15 6l-15 12m15 6l-15 12m15 6l-15 12m15 6l-15 12" stroke="#7894a8" stroke-width="2"/><path d="M615 32V88" stroke="#b94638" stroke-width="3" marker-end="url(#tw-arrow)"/><text x="600" y="22" text-anchor="end" fill="currentColor" font-size="17">F = 37.5 lbf</text><path d="M114 165V196M615 142V196M114 181H615" fill="none" stroke="#7894a8"/><path d="M114 181l10 -5v10z M615 181l-10 -5v10z" fill="#7894a8"/><text x="365" y="175" text-anchor="middle" fill="currentColor" font-size="16">L = 16 in</text><text x="112" y="210" text-anchor="middle" fill="currentColor" font-size="13">Drive axis</text><text x="366" y="112" text-anchor="middle" fill="#142d40" font-size="15">Uniform rectangular lever</text>
</svg>
<figcaption><small>Figure — plan-view idealization for hand calculations (not the detailed FEM constraint geometry).</small></figcaption></figure>

<div class="tw-method"><article><h4>01 · Applied load</h4><div class="formula">F = T/L</div><p>Convert rated torque into a lateral force at the load point.</p></article><article><h4>02 · Bending resistance</h4><div class="formula">I = bh³/12</div><p>Horizontal bending is controlled by the cubed width.</p></article><article><h4>03 · Normal stress</h4><div class="formula">σ = Tc/I</div><p>Nominal outer-fiber stress for a uniform lever.</p></article><article><h4>04 · Compliance</h4><div class="formula">δ = TL²/(3EI)</div><p>At fixed torque, decreasing EI or increasing L increases deflection.</p></article></div>

### Analytical derivation

<div class="tw-equations">
<p>F = T/L = 600/16 = 37.5 lbf</p>
<p>A = bh = 0.225 in²</p>
<p>I = bh³/12 = 0.003796875 in⁴</p>
<p>σ = Tc/I = 600(0.225)/0.003796875 = 35.56 ksi</p>
<p>δ = FL³/(3EI) = 0.4214 in</p>
<p>X<sub>o</sub> = S<sub>u</sub>/σ = 10.41</p>
<p>K<sub>I</sub> = Yσ√(πa); X<sub>K</sub> = K<sub>IC</sub>/K<sub>I</sub> = 1.06 (Y = 1)</p>
<p>X<sub>S</sub> = S<sub>f</sub>/σ = 4.22</p>
<p>W = ρAL = 1.044 lb; material cost = $6.264</p>
</div>

| Quantity | Calculated | Assignment sample | Requirement |
|---|---:|---:|---|
| Maximum nominal normal stress | 35.56 ksi | 35.56 ksi | — |
| Load-point displacement | 0.421 in | 0.421 in | Fail |
| Strength SF | 10.41 | 10.4 | Pass |
| Crack growth SF | 1.06 | 1.06 | Fail |
| Fatigue SF | 4.22 | 4.22 | Pass |
| Handle weight | 1.044 lb | 1.04 lb | — |
| Material cost | $6.26 | $6.26 | — |

The sample fracture result is reproduced using Y = 1, inferred from the supplied numerical output. The improved design uses a preliminary edge-crack approximation of Y = 1.12. For a like-for-like comparison, the baseline fracture safety factor at Y = 1.12 is approximately 0.94; it still fails.



<div id="baseline-fem" class="tw-section"></div>

### Baseline FEM and comparison

<div class="tw-statgrid"><div class="tw-stat"><strong>96.16 ksi</strong><small>Maximum Z-normal stress</small></div><div class="tw-stat"><strong>−81.32 ksi</strong><small>Minimum Z-normal stress</small></div><div class="tw-stat"><strong>0.4667 in</strong><small>Maximum total deformation</small></div><div class="tw-stat"><strong>165.49 ksi</strong><small>Peak von Mises stress</small></div></div>

<div class="tw-figuregrid" style="grid-template-columns:1fr">
<figure><a href="{{ '/assets/images/torque-wrench-baseline-normal.svg' | relative_url }}"><img src="{{ '/assets/images/torque-wrench-baseline-normal.svg' | relative_url }}" alt="ANSYS baseline Z-axis normal stress contour, maximum 96,156 psi, minimum −81,316 psi"></a><figcaption><strong>Figure 1. Normal stress (Z direction).</strong> Peak tensile and compressive stresses occur near the drive region.</figcaption></figure>
<figure><a href="{{ '/assets/images/torque-wrench-baseline-displacement.svg' | relative_url }}"><img src="{{ '/assets/images/torque-wrench-baseline-displacement.svg' | relative_url }}" alt="ANSYS baseline total deformation contour, maximum 0.4667 inches"></a><figcaption><strong>Figure 2. Total deformation.</strong> Maximum displacement is 0.4667 in at the free end.</figcaption></figure>
</div>

The additional equivalent (von Mises) stress result gives a maximum of 165.49 ksi near the drive. This is a combined-stress measure rather than the axial normal stress used in the assignment's baseline comparison. The peak requires mesh and boundary-condition checks before it is treated as a converged local stress.

| Quantity | Beam theory | ANSYS baseline | Difference |
|---|---:|---:|---:|
| Maximum tensile normal stress | 35.56 ksi | 96.16 ksi | +170.4% |
| Displacement | 0.4214 in | 0.4667 in (maximum total) | +10.7% preliminary |

#### Why do the stresses differ?

The stress peak occurs near the head and drive rather than in the uniform lever alone. The simplified beam model neglects the local three-dimensional stress concentration and constraint effects. Mesh refinement and stress sampling away from the constraint are needed to distinguish a physical concentration from a constraint-induced peak.

#### Why do the displacements differ?

The analytical solution assumes a perfectly rigid support and a uniform prismatic beam. The three-dimensional head and drive introduce a different compliance and load-transfer path. These effects can change the measured deflection; the present result is roughly 11% greater than the beam estimate.

<div class="tw-note"><strong>Displacement comparison:</strong> The reported FEM value is the maximum total deformation, not yet the horizontal displacement at the specified load point. A directional probe is needed for a strictly like-for-like comparison.</div>

<div id="redesign" class="tw-section"></div>

## Design: 4340 alloy steel

The revised wrench uses 4340 alloy steel and a geometry with a wider head and slender handle. The design aims to maintain adequate horizontal flexibility while reducing peak stresses. The selected heat-treatment condition remains to be documented.

### CAD geometry

<figure class="tw-drawing">
<svg viewBox="0 0 900 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Dimensioned top view and enlarged side drive detail of the revised torque wrench">
<defs><marker id="arr" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0 L10 5 L0 10 Z" fill="#222"/></marker></defs>
<g fill="none" stroke="#222" stroke-width="1.4"><path d="M62 100H99L138 107H856V120H138L99 127H62Z"/><rect x="70" y="107" width="13" height="13"/><path d="M76.5 92V137M58 113.5H864M823 92V136" stroke-dasharray="6 4"/><path d="M76.5 91V35M856 104V35M823 92V59"/><path d="M76.5 40H856M76.5 65H823" marker-start="url(#arr)" marker-end="url(#arr)"/>
<path d="M47 100H62M47 127H62M50 100V127" marker-start="url(#arr)" marker-end="url(#arr)"/><path d="M440 122V145H490M100 128L112 151H166M138 125L152 168H200"/>
<path d="M150 248H217Q224 248 224 241V190H273V241Q273 248 280 248H650V311H150Z" stroke-width="2"/><path d="M224 201H273" stroke-dasharray="5 3"/>
<path d="M224 190V177M273 190V177M224 180H273" marker-start="url(#arr)" marker-end="url(#arr)"/><path d="M215 190H193M216 248H193M198 190V248" marker-start="url(#arr)" marker-end="url(#arr)"/><path d="M650 248H678M650 311H678M673 248V311" marker-start="url(#arr)" marker-end="url(#arr)"/><path d="M273 208L328 201H410M280 248L328 228H410"/></g>
<g font-family="Arial,sans-serif" font-size="12" fill="#222"><text x="466" y="32" text-anchor="middle">24.00 FROM DRIVE AXIS</text><text x="450" y="57" text-anchor="middle">23.00 TO LOAD POINT</text><text x="16" y="116">.750</text><text x="75" y="151" text-anchor="middle">X=0</text><text x="170" y="155">X=.60</text><text x="205" y="173">X=1.80</text><text x="496" y="149">.375 HANDLE WIDTH</text><text x="823" y="150" text-anchor="middle">LOAD</text><text x="449" y="96" text-anchor="middle" font-weight="bold">TOP VIEW</text><text x="248" y="174" text-anchor="middle">.375 SQ</text><text x="155" y="224">.500</text><text x="415" y="205">.400 ENGAGEMENT</text><text x="415" y="232">R .050</text><text x="681" y="283">.625</text><text x="400" y="327" text-anchor="middle" font-weight="bold">DRIVE DETAIL — SIDE VIEW (NTS)</text></g></svg>
<figcaption>Revised wrench geometry. All dimensions in inches. Schematic only; head-end offset, tolerances and datum scheme are not yet specified.</figcaption></figure>

| Dimension | Value (in) |
|---|---:|
| Drive axis to load | 23.00 |
| Drive axis to handle end | 24.00 |
| Head width | 0.750 |
| Handle width | 0.375 |
| Handle thickness | 0.625 |
| Taper start / end from drive axis | 0.60 / 1.80 |
| Square drive | 0.375 |
| Drive height / engagement | 0.500 / 0.400 |
| Drive-root fillet radius | 0.050 |

### Material selection

The revised design uses 4340 alloy steel. The final strength, fatigue and fracture allowables depend on the specified heat treatment and material data. The selected geometry is a solid rectangular handle with a tapered head.

The rated torque is applied at the 23-inch load station, giving a lateral load of 600/23 = 26.087 lbf.

<div id="cad-validation" class="tw-section"></div>

## Finite element results

### Revised geometry: 4340 steel

The revised steel geometry was evaluated using ANSYS. The directional deformation result is used for comparison with the horizontal deflection target.

<div class="tw-statgrid"><div class="tw-stat"><strong>1.0106 in</strong><small>Directional Y deformation at selected location</small></div><div class="tw-stat"><strong>44.615 ksi</strong><small>Maximum X-normal stress</small></div><div class="tw-stat"><strong>105.83 ksi</strong><small>Maximum equivalent stress</small></div></div>

<div class="tw-figuregrid" style="grid-template-columns:1fr">
<figure><a href="{{ '/assets/images/torque-wrench-4340-directional.svg' | relative_url }}"><img src="{{ '/assets/images/torque-wrench-4340-directional.svg' | relative_url }}" alt="Directional deformation (Y axis)"></a><figcaption><strong>Directional deformation (Y axis).</strong> 1.0106 in at the scoped location; 1.06% above the one-inch target if this is the specified horizontal load point relative to the head.</figcaption></figure>
<figure><a href="{{ '/assets/images/torque-wrench-4340-normal.svg' | relative_url }}"><img src="{{ '/assets/images/torque-wrench-4340-normal.svg' | relative_url }}" alt="Normal stress (X axis)"></a><figcaption><strong>Normal stress (X axis).</strong> Maximum 44.615 ksi; minimum −39.679 ksi.</figcaption></figure>
<figure><a href="{{ '/assets/images/torque-wrench-4340-equivalent.svg' | relative_url }}"><img src="{{ '/assets/images/torque-wrench-4340-equivalent.svg' | relative_url }}" alt="Equivalent (von Mises) stress"></a><figcaption><strong>Equivalent (von Mises) stress.</strong> Peak 105.83 ksi near the head/handle transition.</figcaption></figure>
</div>

| Criterion | FEM-based requirement | Status |
|---|---:|---|
| Horizontal load-point deflection | 1.0106 in vs 1.0 in | Provisional pass; confirm scope and reference |
| Yield safety factor ≥ 2 | Yield strength ≥ 211.66 ksi | Verify actual heat treatment |
| Fracture safety factor ≥ 2 | KIC ≥ 35.43 ksi√in (edge-crack approximation) | Verify material data and crack orientation |
| Fatigue safety factor ≥ 1.5 | Fully reversed fatigue strength ≥ 66.92 ksi (normal-stress screening) | Verify material data and multiaxial stress |

The earlier total-deformation maximum was 1.0584 in, but the scoped directional value of 1.0106 in is the relevant comparison if Y aligns with the applied horizontal load. Final safety factors depend on verified 4340 material properties and the local stress state. The nominal geometry is shown above; the material condition and detailed boundary-condition definition remain to be verified.

#### Verification checklist

| Model output | Status |
|---|---|
| Dimensioned CAD drawing | Nominal dimensions shown; manufacturing tolerances TBD |
| Loads and constraint diagram | ANSYS setup screenshot needed |
| Normal and equivalent stress contours | Revised 4340 plots recorded |
| Horizontal load-point displacement | 1.0106 in scoped Y result; confirm load point and reference |
| Mesh sensitivity at drive and transitions | To investigate |

<div id="impact" class="tw-section"></div>

## Weight, cost and manufacturing

Final mass and material cost will use the complete 4340 CAD volume and confirmed material density and price. Material selection should also consider milling access, stock utilization, corrosion protection and the ability to recover steel machining scrap.

<div id="matlab" class="tw-section"></div>

## MATLAB

<details><summary>MATLAB — baseline calculations</summary><pre><code>%% Baseline M42 steel
T = 600; L = 16; h = 0.45; b = 0.5;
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

<div id="reflection" class="tw-section"></div>

## Reflection

<div class="tw-reflection"><h4>Manufacture and sale</h4><p>Consider calibration accuracy, durability under repeated torque, ergonomics, surface finish, and the consequences of drive or handle failure.</p></div>
<div class="tw-reflection"><h4>Information and skills needed</h4><p>Verify material allowables, machining tolerances, stress concentration sensitivity and calibration procedures; develop a realistic process and cost model.</p></div>
<div class="tw-reflection"><h4>Learning beyond online searches</h4><p>Potential resources include machinists, testing engineers, material suppliers, standards, calibration laboratories and physical prototype testing.</p></div>
<div class="tw-reflection"><h4>Continuous learning</h4><p>Personal reflection to complete after final FEM validation.</p></div>

Mesh convergence, material cost, machinability, corrosion resistance and recyclability remain to be verified. The analytical model is not a certification of a functional wrench.

## References

**Reference:** MAE 3270 Fall 2026, Last HW Design Project, pp. 2–5 (baseline inputs, sample outputs and design requirements).

