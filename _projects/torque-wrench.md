---
layout: project
title: "Torque Wrench Design"
permalink: /projects/torque-wrench/
description: "Analytical design and finite element verification of a compliant I-section torque wrench."
technologies: [MATLAB, Fusion 360, ANSYS, Mechanics of Materials]
image: /assets/images/torque-wrench.svg
imagealt: "Concept illustration of an I-section torque wrench"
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
<div class="tw-hero"><div class="tw-kicker">Design study / MAE 3270 / Fall 2026</div><h2>Designing for controlled compliance</h2><p>A comparison of classical beam theory, finite element analysis, an aluminum I-section concept and a revised 4340 steel geometry.</p><p><small>Baseline FEM completed · 4340 steel directional deflection verified at selected location</small></p></div>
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

## 2. Initial design iteration — 7075-T6 aluminum

I chose an upright I-section to make the handle flexible in the horizontal loading direction while retaining greater vertical bending stiffness. The thick flanges and shallow symmetrical pockets allow a simple machined geometry. The head is kept solid around the drive to distribute the loads, with fillets at geometric transitions. A lower elastic modulus than the baseline steel helps increase compliance.

### Material and geometry trade study

At constant cross-section and lever arm, the elastic modulus changes deflection but not nominal bending stress. For the same baseline rectangular beam, substituting aluminum would increase compliance by approximately 32/10.4 ≈ 3.08 times. This does not automatically improve safety: fracture toughness, fatigue strength and yield must be checked independently.

| Analytical comparison | M42 baseline | 7075-T6 I-section candidate |
|---|---:|---:|
| Young's modulus (Msi) | 32 | 10.4 |
| Density (lb/in³) | 0.29 | 0.102 |
| Lever arm (in) | 16 | 18 |
| Horizontal bending inertia (in⁴) | 0.003797 | 0.006045 |
| Nominal bending stress (ksi) | 35.56 | 19.85 |
| Predicted deflection (in) | 0.421 | 1.031 |
| Handle-only weight (lb) | 1.044 | 1.016 |

<div class="tw-method"><article><h4>Compliance</h4><p>Lower modulus compensates for the larger section inertia; the nominal aluminum design is about 2.45× as compliant at the rated torque.</p></article><article><h4>Geometry</h4><p>The upright I-section retains vertical bending stiffness while the shallow symmetric pockets reduce horizontal stiffness.</p></article><article><h4>Critical tradeoff</h4><p>The drive remains a small torsion-loaded region. Improving the lever does not necessarily improve whole-tool strength; localized stress must be checked separately.</p></article></div>

### Cross-section and equations

<div id="tw-live">
<style>
#tw-live{border:1px solid #b8c6d1;border-radius:12px;padding:1rem;margin:1rem 0;color:inherit}
#tw-live .tw-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(185px,1fr));gap:12px}
#tw-live label{display:block;font-size:.9rem;font-weight:600}
#tw-live input{box-sizing:border-box;width:100%;padding:7px;border:1px solid #aab7c4;border-radius:5px;color:#1f3448;background:white}
#tw-live .tw-metric{padding:12px;border:1px solid #aab7c4;border-radius:8px}
#tw-live .tw-metric strong{font-size:1.25rem;display:block}
#tw-live button{padding:8px 14px;border:1px solid #53738a;border-radius:5px;background:#edf4f8;color:#16354b;cursor:pointer}
#tw-live table{width:100%;font-size:.9rem}
#tw-live .tw-pass{color:#18764b;font-weight:bold}#tw-live .tw-fail{color:#b43e36;font-weight:bold}
#tw-live .tw-bar{height:9px;border-radius:4px;background:#dce4eb;overflow:hidden}#tw-live .tw-fill{height:100%;background:#547f9e}
.tw-equations{border-left:3px solid #7894a8;padding:0 1rem;margin:1rem 0;font-family:Georgia,serif;font-size:1.05rem}
</style>
<h3>Interactive analytical Live Script</h3>
<p>Edit the inputs to recalculate the cross-section, stress, deflection and safety factors instantly. No MATLAB installation required. Torque = 600 in-lbf; crack depth = 0.04 in. Material properties are provisional until confirmed in Granta.</p>
<div class="tw-grid"><label>Lever arm (in)<input id="tw-L" type="number" value="18" step="0.5" min="12" max="24"></label><label>Vertical height (in)<input id="tw-b" type="number" value="1.55" step="0.05" min="0.5" max="2.5"></label><label>Horizontal width (in)<input id="tw-h" type="number" value="0.4" step="0.005" min="0.2" max="0.9"></label><label>Flange thickness (in)<input id="tw-tf" type="number" value="0.3" step="0.025" min="0.05" max="0.7"></label><label>Web thickness (in)<input id="tw-tw" type="number" value="0.33" step="0.005" min="0.05" max="0.8"></label><label>Young's modulus (Msi)<input id="tw-E" type="number" value="10.4" step="0.1" min="1" max="35"></label><label>Yield strength (ksi)<input id="tw-Sy" type="number" value="73" step="1" min="1" max="300"></label><label>Fatigue strength at 100,000 cycles (ksi)<input id="tw-Sf" type="number" value="30" step="1" min="1" max="200"></label><label>Fracture toughness (ksi√in)<input id="tw-KIC" type="number" value="20" step="1" min="1" max="150"></label><label>Density (lb/in³)<input id="tw-rho" type="number" value="0.102" step="0.001" min="0.01" max="0.4"></label><label>Crack geometry factor<input id="tw-Y" type="number" value="1.12" step="0.01" min="0.5" max="2"></label></div>
<p><button type="button" id="tw-reset">Reset to aluminum design</button></p>
<p id="tw-error" role="alert"></p>
<svg viewBox="0 0 330 220" width="100%" style="max-width:430px;display:block;margin:auto" role="img" aria-label="Upright I-section with horizontal applied force"><path id="tw-section" fill="#9db1c1" stroke="#456075" stroke-width="1.5"/><path d="M150 12V198" stroke="#388b68" stroke-dasharray="5 4"/><path d="M150 105H270L263 99M270 105L263 111" fill="none" stroke="#c45449" stroke-width="2"/><text x="278" y="109" fill="#c45449">F</text><text x="12" y="105" id="tw-height" fill="currentColor" font-size="12"/><text x="150" y="214" text-anchor="middle" id="tw-width" fill="currentColor" font-size="12"/></svg>
<div id="tw-metrics" class="tw-grid" aria-live="polite"></div>
<h4>Requirements check</h4>
<div id="tw-results" aria-live="polite"></div>
<h4>Current numerical substitution</h4>
<div id="tw-sub" class="tw-equations"></div>
<details><summary>MATLAB code with current input values</summary><pre><code id="tw-source">%% MAE 3270 - Torque wrench
% 7075-T6 aluminum, uniform I-section. Units: in, lbf, psi.
clear; clc; close all;

%% Geometry and loading
T = 600;          % in-lbf
L = 18;           % distance from drive axis to applied force
b = 1.55;         % vertical height
h = 0.40;         % horizontal width
tf = 0.30;        % flange thickness
tw = 0.33;        % web thickness

%% Material inputs
% Preliminary values; replace with verified Granta data.
E = 10.4e6;
Sy = 73000;
Sf = 30000;       % fully reversed fatigue strength at 10^5 cycles
KIC = 20000;      % psi*sqrt(in)
rho = 0.102;      % lb/in^3
a = 0.04;
Y = 1.12;         % assumed edge crack geometry factor

%% Cross-section
assert(b &gt; 2*tf &amp;&amp; tf &gt; 0 &amp;&amp; h &gt; tw &amp;&amp; tw &gt; 0 &amp;&amp; L &gt; 0, ...
    'Invalid I-section dimensions');
A = 2*h*tf + (b-2*tf)*tw;
I = (2*tf*h^3 + (b-2*tf)*tw^3)/12;
c = h/2;

%% Stress and deflection
F = T/L;
sigma = abs(T)*c/I;
delta = abs(F)*L^3/(3*E*I);
sensitivity = delta/abs(T);
weight = rho*A*L;

%% Safety factors
ny = Sy/sigma;
KI = Y*sigma*sqrt(pi*a);
nK = KIC/KI;
nf = Sf/sigma;

%% Results
fprintf('Force = %.2f lbf\n',F)
fprintf('Area = %.5f in^2\n',A)
fprintf('Moment of inertia = %.6f in^4\n',I)
fprintf('Bending stress = %.2f ksi\n',sigma/1000)
fprintf('Sensitivity = %.6f in/(in-lbf)\n',sensitivity)
fprintf('Estimated handle weight = %.3f lb\n',weight)
Requirement = ["Deflection (in)"; "Yield SF"; "Fracture SF"; "Fatigue SF"];
Calculated = [delta; ny; nK; nf];
Minimum = [1; 2; 2; 1.5];
Pass = Calculated &gt;= Minimum;
results = table(Requirement,Calculated,Minimum,Pass);
disp(results)
fprintf('All nominal handle criteria met: %d\n',all(Pass))

%% Requirements plot
bar(Calculated./Minimum)
hold on
yline(1,'--k','Minimum');
xticks(1:4)
xticklabels(Requirement)
ylabel('Calculated / required')
title('Nominal handle requirements')
grid on
% Fillets, solid head, grip and square drive are excluded from this beam
% approximation. Complete wrench safety and deflection require FEM checks.
</code></pre></details>
<p><button type="button" id="tw-download">Download current MATLAB script (.m)</button></p>
<p><small>Uniform beam approximation only. Solid head, fillets, grip and square drive are excluded; passing here does not establish whole-wrench safety.</small></p>
</div>

### Derivation

<div class="tw-equations">
<p>A = 2ht<sub>f</sub> + (b − 2t<sub>f</sub>)t<sub>w</sub></p>
<p>I<sub>z</sub> = [2t<sub>f</sub>h³ + (b − 2t<sub>f</sub>)t<sub>w</sub>³]/12</p>
<p>I<sub>y</sub> = [hb³ − (h − t<sub>w</sub>)(b − 2t<sub>f</sub>)³]/12</p>
<p>c = h/2; F = T/L; σ = Tc/I<sub>z</sub></p>
<p>δ = FL³/(3EI<sub>z</sub>) = TL²/(3EI<sub>z</sub>)</p>
<p>X<sub>o</sub> = S<sub>y</sub>/σ; X<sub>K</sub> = K<sub>IC</sub>/(Yσ√(πa)); X<sub>S</sub> = S<sub>f</sub>/σ<sub>a</sub></p>
<p>Fully reversed loading: σ<sub>a</sub> = σ; sensitivity = δ/T; W = ρAL.</p>
</div>

At the chosen nominal geometry, the I-section has an area of 0.5535 in² and a horizontal bending moment of inertia of 0.006045 in⁴. The model predicts a deflection of 1.031 in, a nominal bending stress of 19.85 ksi and a handle-only weight of approximately 1.016 lb. The fatigue and deflection margins are small, motivating the detailed FEM check.

<div id="cad-validation" class="tw-sectionlabel">05 / Detailed verification</div>

### CAD and FEM validation

#### Revised geometry — 4340 steel

The revised steel geometry was evaluated independently of the earlier aluminum I-section hand calculations. The directional deformation result supersedes earlier deformation comparisons for this revised model.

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

#### Earlier aluminum concept — analytical context


Dimensioned drawing and CAD images to be added from the completed model. The full model must retain the 3/8-inch square drive and the upper 0.4-inch clamping region specified by the assignment. For the 18-inch lever arm the applied lateral force is 33.33 lbf. The drive and pocket transitions require particular attention; the preliminary aluminum drive torsion screening indicates a potential yield failure and is not resolved by the handle calculations.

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

The earlier aluminum analytical handle mass estimate is 1.016 lb, excluding the head, drive and grip extension. Final mass and material cost will use the full CAD volume and confirmed material price. Material selection should also consider milling access, stock utilization, corrosion protection and the ability to recover steel machining scrap.

<div id="reflection" class="tw-sectionlabel">07 / Reflection</div>

### Reflection and next steps

<div class="tw-reflection"><h4>Manufacture and sale</h4><p>Consider calibration accuracy, durability under repeated torque, ergonomics, surface finish, and the consequences of drive or handle failure.</p></div>
<div class="tw-reflection"><h4>Information and skills needed</h4><p>Verify material allowables, machining tolerances, stress concentration sensitivity and calibration procedures; develop a realistic process and cost model.</p></div>
<div class="tw-reflection"><h4>Learning beyond online searches</h4><p>Potential resources include machinists, testing engineers, material suppliers, standards, calibration laboratories and physical prototype testing.</p></div>
<div class="tw-reflection"><h4>Continuous learning</h4><p>Personal reflection to complete after final FEM validation.</p></div>

Final FEM stress, displacement, mesh convergence, material cost, machinability, corrosion resistance and recyclability will be documented when verified. The analytical model is not a certification of a functional wrench.

**Reference:** MAE 3270 Fall 2026, Last HW Design Project, pp. 2–5 (baseline inputs, sample outputs and design requirements).

<script>
(function(){
const root=document.getElementById('tw-live'); if(!root)return;
const defaults={"L":18,"b":1.55,"h":0.4,"tf":0.3,"tw":0.33,"E":10.4,"Sy":73,"Sf":30,"KIC":20,"rho":0.102,"Y":1.12};
const source="%% MAE 3270 - Torque wrench\n% 7075-T6 aluminum, uniform I-section. Units: in, lbf, psi.\nclear; clc; close all;\n\n%% Geometry and loading\nT = 600;          % in-lbf\nL = 18;           % distance from drive axis to applied force\nb = 1.55;         % vertical height\nh = 0.40;         % horizontal width\ntf = 0.30;        % flange thickness\ntw = 0.33;        % web thickness\n\n%% Material inputs\n% Preliminary values; replace with verified Granta data.\nE = 10.4e6;\nSy = 73000;\nSf = 30000;       % fully reversed fatigue strength at 10^5 cycles\nKIC = 20000;      % psi*sqrt(in)\nrho = 0.102;      % lb/in^3\na = 0.04;\nY = 1.12;         % assumed edge crack geometry factor\n\n%% Cross-section\nassert(b > 2*tf && tf > 0 && h > tw && tw > 0 && L > 0, ...\n    'Invalid I-section dimensions');\nA = 2*h*tf + (b-2*tf)*tw;\nI = (2*tf*h^3 + (b-2*tf)*tw^3)/12;\nc = h/2;\n\n%% Stress and deflection\nF = T/L;\nsigma = abs(T)*c/I;\ndelta = abs(F)*L^3/(3*E*I);\nsensitivity = delta/abs(T);\nweight = rho*A*L;\n\n%% Safety factors\nny = Sy/sigma;\nKI = Y*sigma*sqrt(pi*a);\nnK = KIC/KI;\nnf = Sf/sigma;\n\n%% Results\nfprintf('Force = %.2f lbf\\n',F)\nfprintf('Area = %.5f in^2\\n',A)\nfprintf('Moment of inertia = %.6f in^4\\n',I)\nfprintf('Bending stress = %.2f ksi\\n',sigma/1000)\nfprintf('Sensitivity = %.6f in/(in-lbf)\\n',sensitivity)\nfprintf('Estimated handle weight = %.3f lb\\n',weight)\nRequirement = [\"Deflection (in)\"; \"Yield SF\"; \"Fracture SF\"; \"Fatigue SF\"];\nCalculated = [delta; ny; nK; nf];\nMinimum = [1; 2; 2; 1.5];\nPass = Calculated >= Minimum;\nresults = table(Requirement,Calculated,Minimum,Pass);\ndisp(results)\nfprintf('All nominal handle criteria met: %d\\n',all(Pass))\n\n%% Requirements plot\nbar(Calculated./Minimum)\nhold on\nyline(1,'--k','Minimum');\nxticks(1:4)\nxticklabels(Requirement)\nylabel('Calculated / required')\ntitle('Nominal handle requirements')\ngrid on\n% Fillets, solid head, grip and square drive are excluded from this beam\n% approximation. Complete wrench safety and deflection require FEM checks.\n";
const get=id=>document.getElementById('tw-'+id);
function run(){
const p=Object.fromEntries(Object.keys(defaults).map(k=>[k,Number(get(k).value)]));
const {L,b,h,tf,tw,E,Sy,Sf,KIC,rho,Y}=p;
if(Object.values(p).some(v=>!Number.isFinite(v)||v<=0)||b<=2*tf||tw>=h){get('error').textContent='Enter positive dimensions with b > 2tf and h > tw.';['metrics','results','sub'].forEach(k=>get(k).innerHTML='');get('section').setAttribute('d','');get('download').disabled=true;return;}
get('error').textContent='';get('download').disabled=false;
const A=2*h*tf+(b-2*tf)*tw,I=(2*tf*h**3+(b-2*tf)*tw**3)/12,Iy=(h*b**3-(h-tw)*(b-2*tf)**3)/12;
const F=600/L,s=600*h/2/I/1000,d=600*L**2/(3*E*1e6*I),ki=Y*s*Math.sqrt(Math.PI*.04),v=[d,Sy/s,KIC/ki,Sf/s],req=[1,2,2,1.5],names=['Deflection (in)','Yield safety factor','Fracture safety factor','Fatigue safety factor'];
const scale=Math.min(175/b,130/h),x=150,y=20+(175-b*scale)/2,l=x-h*scale/2,r=x+h*scale/2,wl=x-tw*scale/2,wr=x+tw*scale/2,t=y+tf*scale,bot=y+b*scale,bt=bot-tf*scale;
get('section').setAttribute('d','M'+l+' '+y+' H'+r+' V'+t+' H'+wr+' V'+bt+' H'+r+' V'+bot+' H'+l+' V'+bt+' H'+wl+' V'+t+' H'+l+' Z');
get('height').textContent=b.toFixed(3)+' in';get('width').textContent=h.toFixed(3)+' in';
get('metrics').innerHTML=[['Area',A.toFixed(5)+' in²'],['Moment of inertia',I.toFixed(6)+' in⁴'],['Nominal stress',s.toFixed(2)+' ksi'],['Force',F.toFixed(2)+' lbf'],['Handle weight',(rho*A*L).toFixed(3)+' lb'],['Sensitivity',(d/600).toFixed(6)+' in/(in-lbf)'],['Vertical / horizontal stiffness',(Iy/I).toFixed(2)+'×']].map(([n,a])=>'<div class="tw-metric">'+n+'<strong>'+a+'</strong></div>').join('');
get('results').innerHTML='<table><thead><tr><th>Criterion</th><th>Calculated</th><th>Minimum</th><th>Status</th></tr></thead><tbody>'+v.map((a,i)=>'<tr><td>'+names[i]+'<div class="tw-bar"><div class="tw-fill" style="width:'+Math.min(100,50*a/req[i])+'%"></div></div></td><td>'+a.toFixed(3)+'</td><td>'+req[i]+'</td><td class="'+(a>=req[i]?'tw-pass':'tw-fail')+'">'+(a>=req[i]?'Pass':'Fail')+'</td></tr>').join('')+'</tbody></table>';
get('sub').innerHTML='<p>I = [2('+tf+')('+h+')³ + ('+b+' − 2 × '+tf+')('+tw+')³]/12 = '+I.toFixed(6)+' in⁴</p><p>σ = 600('+h+'/2)/'+I.toFixed(6)+' = '+s.toFixed(2)+' ksi</p><p>δ = 600('+L+')²/[3('+E+' × 10⁶)('+I.toFixed(6)+')] = '+d.toFixed(3)+' in</p><p>K<sub>I</sub> = '+Y+' × '+s.toFixed(2)+' × √(π × 0.04) = '+ki.toFixed(3)+' ksi√in</p>';
let updated=source;Object.entries(p).forEach(([k,val])=>{const n=['Sy','Sf','KIC'].includes(k)?val*1000:k==='E'?val*1e6:val;updated=updated.replace(new RegExp('^'+k+'\\s*=\\s*[^;]+;','m'),k+' = '+n+';');});get('source').textContent=updated;
}
Object.keys(defaults).forEach(k=>get(k).addEventListener('input',run));get('reset').addEventListener('click',()=>{Object.entries(defaults).forEach(([k,v])=>get(k).value=v);run();});
get('download').addEventListener('click',()=>{const url=URL.createObjectURL(new Blob([get('source').textContent],{type:'text/plain'}));const a=document.createElement('a');a.href=url;a.download='Torque_Wrench_7075.m';a.click();setTimeout(()=>URL.revokeObjectURL(url),1000);});run();
})();
</script>
