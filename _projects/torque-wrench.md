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
.tw-hero{background:linear-gradient(135deg,#142d40,#244a60);color:#fff;padding:clamp(1.2rem,4vw,2.4rem);border-radius:16px;margin:1.5rem 0}
.tw-hero h2{color:white;margin:.3rem 0;font-size:1.65rem}.tw-kicker{font-size:.75rem;letter-spacing:.15em;text-transform:uppercase;color:#c9e1ec;font-weight:700}
.tw-hero p{color:#e5f0f5}.tw-nav{display:flex;flex-wrap:wrap;gap:.55rem;margin:1rem 0 2rem}.tw-nav a{border:1px solid #819ba9;border-radius:6px;padding:.5rem .8rem;text-decoration:none;font-weight:600;font-size:.85rem}
.tw-statgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:.7rem;margin:1rem 0 1.5rem}.tw-stat{border:1px solid #9eafba;border-radius:10px;padding:1rem;border-top:3px solid #4b899d}.tw-stat strong{display:block;font-size:1.6rem;line-height:1.2}.tw-stat small{opacity:.8}
.tw-note{border-left:4px solid #4b899d;padding:.8rem 1rem;margin:1rem 0;background:rgba(75,137,157,.09)}.tw-sectionlabel{font-size:.75rem;letter-spacing:.13em;text-transform:uppercase;font-weight:700;color:#668491;margin-top:2rem}.tw-figuregrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:1rem}.tw-figuregrid figure{margin:0;border:1px solid #aabac4;border-radius:10px;overflow:hidden}.tw-figuregrid img{width:100%;display:block}.tw-figuregrid figcaption{padding:.8rem;font-size:.85rem}
.tw-nav{position:sticky;top:0;z-index:5;background:var(--background-color,#fff);padding:.6rem;border-bottom:1px solid #aabac4;box-shadow:0 3px 10px #142d4010}.tw-nav a:hover,.tw-nav a:focus{background:#244a60;color:#fff}.tw-sectionlabel,#tw-live{scroll-margin-top:110px}.tw-method{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:.8rem;margin:1rem 0}.tw-method article{border:1px solid #aabac4;border-radius:10px;padding:1rem}.tw-method h4{margin:0 0 .5rem;color:inherit}.tw-method .formula{font-family:Georgia,serif;font-size:1.15rem}.tw-comparison{border:1px solid #aabac4;border-radius:10px;padding:1rem;margin:1rem 0}.tw-comparison .track{height:14px;background:#e2e8ec;border-radius:4px;margin:.25rem 0 .7rem}.tw-comparison .fill{height:100%;border-radius:4px;background:#4b899d}.tw-comparison .fem{background:#244a60}.tw-comparison small{display:block}.tw-reflection{border-left:3px solid #7894a8;padding:.6rem 1rem;margin:1rem 0}.tw-reflection h4{margin:.2rem 0}
@media(prefers-color-scheme:dark){.tw-nav{background:#17252e}} 
</style>
<div class="tw-hero"><div class="tw-kicker">Design study / MAE 3270 / Fall 2026</div><h2>Designing for controlled compliance</h2><p>A comparison of classical beam theory, finite element analysis, a revised 4340 steel geometry.</p><p><small>Baseline FEM completed · 4340 steel directional deflection verified at selected location</small></p></div>
<div class="tw-statgrid"><div class="tw-stat"><strong>600</strong><small>Rated torque (in-lbf)</small></div><div class="tw-stat"><strong>3/8″</strong><small>Square drive</small></div><div class="tw-stat"><strong>≥ 1″</strong><small>Target deflection</small></div><div class="tw-stat"><strong>10⁵</strong><small>Fatigue cycles</small></div></div>
<nav class="tw-nav" aria-label="Project sections"><a href="#baseline">01 / Baseline</a><a href="#baseline-fem">02 / FEM comparison</a><a href="#redesign">03 / Redesign</a><a href="#tw-live">04 / Interactive calculator</a><a href="#cad-validation">05 / CAD & validation</a><a href="#impact">06 / Cost & impact</a><a href="#reflection">07 / Reflection</a></nav>

| Design requirement | Minimum |
|---|---:|
| Horizontal deflection at rated torque | 1 in |
| Static safety factor | 2 |
| Crack growth safety factor (0.04 in crack) | 2 |
| Fatigue safety factor (100,000 cycles, R = −1) | 1.5 |

<div id="baseline" class="tw-sectionlabel">01 / Reference design</div>

## 1. Baseline design — M42 steel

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

<div id="baseline-fem" class="tw-sectionlabel">02 / Finite element verification</div>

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

<div class="tw-comparison"><strong>Baseline comparison at a glance</strong><p><small>Maximum normal stress · ksi</small></p><small>Hand calculation · 35.56</small><div class="track"><div class="fill" style="width:37%"></div></div><small>FEM · 96.16</small><div class="track"><div class="fill fem" style="width:100%"></div></div><p><small>Displacement · in (preliminary comparison)</small></p><small>Hand calculation · 0.4214</small><div class="track"><div class="fill" style="width:90.3%"></div></div><small>FEM maximum total · 0.4667</small><div class="track"><div class="fill fem" style="width:100%"></div></div></div>

#### Why do the stresses differ?

The stress peak occurs near the head and drive rather than in the uniform lever alone. The simplified beam model neglects the local three-dimensional stress concentration and constraint effects. Mesh refinement and stress sampling away from the constraint are needed to distinguish a physical concentration from a constraint-induced peak.

#### Why do the displacements differ?

The analytical solution assumes a perfectly rigid support and a uniform prismatic beam. The three-dimensional head and drive introduce a different compliance and load-transfer path. These effects can change the measured deflection; the present result is roughly 11% greater than the beam estimate.

<div class="tw-note"><strong>Displacement comparison:</strong> The reported FEM value is the maximum total deformation, not yet the horizontal displacement at the specified load point. A directional probe is needed for a strictly like-for-like comparison.</div>

<div id="redesign" class="tw-sectionlabel">03 / Material and geometry</div>

## 2. Improved design — 4340 steel

The revised wrench uses 4340 alloy steel and a non-I-section geometry with a wider head and slender handle. The design aims to maintain adequate horizontal flexibility while reducing peak stresses. The exact heat-treatment condition and dimensioned CAD drawing will be documented alongside the final material data.

### Analytical model

For a uniform rectangular approximation of the handle, with width h in the bending direction and thickness b perpendicular to it:

<div class="tw-equations"><p>F = T/L</p><p>I = bh³/12</p><p>σ = T(h/2)/I</p><p>δ = TL²/(3EI)</p></div>

The actual head transition is not a uniform rectangular beam; the FEM captures this geometry. Final analytical inputs will be updated from the revised CAD dimensions.

<div id="tw-live"><h3>Rectangular handle parameter study</h3><p>Enter the actual handle dimensions to estimate nominal bending stress and displacement. These are illustrative inputs, not confirmed final CAD dimensions.</p><div class="tw-grid"><label>Lever arm (in)<input id="rect-L" type="number" value="16" step="0.1" min="0.01"></label><label>Width in bending direction (in)<input id="rect-h" type="number" value="0.35" step="0.01" min="0.01"></label><label>Thickness (in)<input id="rect-b" type="number" value="0.5" step="0.01" min="0.01"></label><label>Elastic modulus (Msi)<input id="rect-E" type="number" value="29" step="0.1" min="0.01"></label></div><p id="rect-output" aria-live="polite"></p><details><summary>MATLAB equations</summary><pre><code>T = 600;
F = T/L;
I = b*h^3/12;
sigma = T*(h/2)/I;
delta = T*L^2/(3*E*I); % E in psi</code></pre></details></div>
<style>#tw-live{border:1px solid #aabac4;border-radius:10px;padding:1rem;margin:1rem 0}#tw-live .tw-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:12px}#tw-live label{display:block;font-weight:600;font-size:.9rem}#tw-live input{width:100%;box-sizing:border-box;padding:.5rem;border:1px solid #aabac4;border-radius:5px;background:#fff;color:#213344}</style>

<div id="cad-validation" class="tw-sectionlabel">05 / Detailed verification</div>

### CAD and FEM validation

#### Revised geometry — 4340 steel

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

The earlier total-deformation maximum was 1.0584 in, but the scoped directional value of 1.0106 in is the relevant comparison if Y aligns with the applied horizontal load. Final safety factors depend on verified 4340 material properties and the local stress state. The revised CAD dimensions, material condition, and loading details are still to be documented.

#### Verification checklist

| Model output | Status |
|---|---|
| Dimensioned CAD drawing | CAD completed; drawing to be inserted |
| Loads and constraint diagram | To document |
| Normal and equivalent stress contours | Revised 4340 plots recorded |
| Horizontal load-point displacement | 1.0106 in scoped Y result; confirm load point and reference |
| Mesh sensitivity at drive and transitions | To investigate |

<div id="impact" class="tw-sectionlabel">06 / Manufacturing and sustainability</div>

### Weight, cost and sustainability

Final mass and material cost will use the complete 4340 CAD volume and confirmed material density and price. Material selection should also consider milling access, stock utilization, corrosion protection and the ability to recover steel machining scrap.

<div id="reflection" class="tw-sectionlabel">07 / Reflection</div>

### Reflection and next steps

<div class="tw-reflection"><h4>Manufacture and sale</h4><p>Consider calibration accuracy, durability under repeated torque, ergonomics, surface finish, and the consequences of drive or handle failure.</p></div>
<div class="tw-reflection"><h4>Information and skills needed</h4><p>Verify material allowables, machining tolerances, stress concentration sensitivity and calibration procedures; develop a realistic process and cost model.</p></div>
<div class="tw-reflection"><h4>Learning beyond online searches</h4><p>Potential resources include machinists, testing engineers, material suppliers, standards, calibration laboratories and physical prototype testing.</p></div>
<div class="tw-reflection"><h4>Continuous learning</h4><p>Personal reflection to complete after final FEM validation.</p></div>

Final FEM stress, displacement, mesh convergence, material cost, machinability, corrosion resistance and recyclability will be documented when verified. The analytical model is not a certification of a functional wrench.

**Reference:** MAE 3270 Fall 2026, Last HW Design Project, pp. 2–5 (baseline inputs, sample outputs and design requirements).

<script>
(function(){const ids=['L','h','b','E'];const el=k=>document.getElementById('rect-'+k);function run(){const [L,h,b,E]=ids.map(k=>Number(el(k).value));if(![L,h,b,E].every(v=>Number.isFinite(v)&&v>0)){el('output').textContent='Enter positive values.';return;}const I=b*h**3/12;el('output').textContent='Nominal bending stress: '+(600*h/2/I/1000).toFixed(2)+' ksi | Deflection: '+(600*L**2/(3*E*1e6*I)).toFixed(3)+' in';}ids.forEach(k=>el(k).addEventListener('input',run));run();})();
</script>
