---
layout: project
title: "Fluid Dynamics"
description: "Fluid-mechanical dissection of a Keurig coffee maker, including pump head, continuity at the needle, and viscous losses."
technologies: [Fluid Mechanics, Bernoulli Equation, Continuity Equation, Darcy-Weisbach Equation]
image: /assets/images/fluid-dynamics.svg
imagealt: "Illustration of fluid flow streamlines"
show_on_home: true
order: 6
---

<style>
.keurig-media { display: grid; grid-template-columns: minmax(0, 1.65fr) minmax(0, 1fr); gap: 1.25rem; align-items: start; margin: 1rem 0 2rem; }
.keurig-media > div { min-width: 0; }
.keurig-video { position: relative; width: 100%; aspect-ratio: 16 / 9; background: #111; overflow: hidden; border-radius: 8px; }
.keurig-video.short { width: 100%; max-width: 230px; aspect-ratio: 9 / 16; }
.keurig-video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
.keurig-figure { margin: 1.1rem 0 1.8rem; }
.keurig-figure img { display: block; width: 100%; height: auto; border: 1px solid #ddd; border-radius: 6px; }
.keurig-figure figcaption { margin-top: .45rem; font-size: .87em; color: #666; }
.keurig-equation { border-left: 3px solid #b31b1b; padding: .75rem 1rem; margin: .8rem 0; overflow-x: auto; font-size: 1.08em; font-family: Georgia, "Times New Roman", serif; line-height: 1.8; }
.keurig-equation strong { font-family: inherit; }
.keurig-pdf-link { margin: 1.2rem 0 2rem; }
@media (max-width: 650px) { .keurig-media { grid-template-columns: 1fr; } .keurig-video.short { max-width: 240px; } }
</style>

## Fluid-Mechanical Dissection of a Keurig Coffee Maker

**MAE 3230 – Fluid Dynamics**

By: Kate Collard, Kathryn Moskal, Constance Argenson, Charlotte Huber, Olivia Polsky

## Project Videos

<div class="keurig-media">
  <div>
    <h3>Full Project Video</h3>
    <div class="keurig-video">
      <iframe src="https://www.youtube-nocookie.com/embed/ZSENMgkt6Io" title="Keurig fluid mechanics project video" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    </div>
    <p><a href="https://www.youtube.com/watch?v=ZSENMgkt6Io" target="_blank" rel="noopener noreferrer">Watch the full video on YouTube</a></p>
  </div>
  <div>
    <h3>Project Short</h3>
    <div class="keurig-video short">
      <iframe src="https://www.youtube-nocookie.com/embed/qLBL3v_mm3A" title="Keurig fluid mechanics project short" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    </div>
    <p><a href="https://www.youtube.com/shorts/qLBL3v_mm3A" target="_blank" rel="noopener noreferrer">Watch the YouTube Short</a></p>
  </div>
</div>

## How the Keurig Coffee Machine Works

The fluid-mechanical dissection identified five components:

1. Water reservoir
2. Diaphragm pump
3. Heating chamber
4. Solenoid valve
5. Needle

<figure class="keurig-figure">
  <a href="{{ '/assets/images/keurig/slide-2.jpg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/keurig/slide-2.jpg' | relative_url }}" alt="Pictures of the disassembled Keurig with five numbered components: water reservoir, diaphragm pump, heating chamber, solenoid valve, and needle." loading="lazy"></a>
  <figcaption>Original dissection photographs and component identification.</figcaption>
</figure>

## Assumptions

- Water is incompressible.
- Assume steady flow.
- Darcy-Weisbach flow: saturated, flow dominated by viscosity.

## Diaphragm (Positive Displacement Pump) + Bernoulli Equation

**Reservoir → Heating Chamber → Needle**

Extended Bernoulli equation:

<div class="keurig-equation">
  (P + ½ρv² + ρgz)<sub>1</sub> + ρgH<sub>pump</sub> = (P + ½ρv² + ρgz)<sub>3</sub> + ρgh<sub>L</sub>
</div>

With the inlet and outlet pressures taken to be atmospheric, the final equation is:

<div class="keurig-equation">
  H + (z<sub>1</sub> − z<sub>3</sub>) = (v<sub>3</sub>² − v<sub>1</sub>²)/(2g) + h<sub>L</sub>
</div>

Rotary diaphragm liquid pump: max pressure 200 kPa. The maximum pressure rating gives the corresponding theoretical pump head:

<div class="keurig-equation">
  H = P/(ρg) = 200,000 Pa/(1000 kg/m³ × 9.81 m/s²) = <strong>20.4 m</strong>
</div>

<figure class="keurig-figure">
  <a href="{{ '/assets/images/keurig/slide-4.jpg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/keurig/slide-4.jpg' | relative_url }}" alt="Hand-drawn flow path through the reservoir, pump, heating chamber and needle with the extended Bernoulli equation and 20.4 meter maximum pump head calculation." loading="lazy"></a>
  <figcaption>Original Bernoulli analysis, pump photograph and flow-path schematic.</figcaption>
</figure>

## Continuity Equation Approaching the Needle

From conservation of mass and the incompressible flow assumption:

<div class="keurig-equation">
  A<sub>1</sub>u<sub>1</sub> = A<sub>2</sub>u<sub>2</sub><br>
  A = πD²/4<br>
  D<sub>1</sub>²u<sub>1</sub> = D<sub>2</sub>²u<sub>2</sub><br>
  u<sub>2</sub> = u<sub>1</sub>(D<sub>1</sub>/D<sub>2</sub>)²
</div>

Using the tube diameter of 1/8 in and needle diameter of 1/16 in from our slide:

<div class="keurig-equation">
  u<sub>2</sub> = u<sub>1</sub>[(1/8)/(1/16)]² = <strong>4u<sub>1</sub></strong>
</div>

The fluid speeds up as the area decreases. In the ideal Bernoulli comparison at equal elevation, the increase in velocity corresponds to a reduction in static pressure.

<figure class="keurig-figure">
  <a href="{{ '/assets/images/keurig/slide-5.jpg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/keurig/slide-5.jpg' | relative_url }}" alt="Handwritten continuity derivation and streamline sketches showing that the needle's smaller diameter increases the water velocity fourfold." loading="lazy"></a>
  <figcaption>Original continuity analysis and needle geometry.</figcaption>
</figure>

## Viscous Losses Modeled by Darcy-Weisbach

### Major Losses

Using the Darcy friction factor f<sub>D</sub>, tube length L, tube diameter D, fluid density ρ and volumetric flow rate Q:

<div class="keurig-equation">
  ΔP<sub>f</sub> = f<sub>D</sub>(L/D)(½ρu²)<br>
  u = Q/A = 4Q/(πD²)<br>
  ΔP<sub>f</sub> = 8f<sub>D</sub>ρLQ²/(π²D⁵)
</div>

For a fixed flow rate, friction factor and tube length, the pressure loss is proportional to 1/D⁵. Decreasing the tube diameter increases the flow velocity and the frictional pressure loss.

### Total Head Loss

Major losses arise from pipe friction; minor losses arise from components such as bends and valves. With K<sub>L</sub> the minor-loss coefficient:

<div class="keurig-equation">
  h<sub>L</sub> = h<sub>major</sub> + h<sub>minor</sub><br>
  h<sub>L</sub> = f<sub>D</sub>(L/D)(u²/2g) + K<sub>L</sub>(u²/2g)<br>
  h<sub>L</sub> = [8Q²/(gπ²)] [f<sub>D</sub>L/D⁵ + K<sub>L</sub>/D⁴]
</div>

For fixed Q, f<sub>D</sub>, L and K<sub>L</sub>, the major and minor head-loss terms scale as 1/D⁵ and 1/D⁴, respectively.

<figure class="keurig-figure">
  <a href="{{ '/assets/images/keurig/slide-6.jpg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/keurig/slide-6.jpg' | relative_url }}" alt="Original handwritten Darcy-Weisbach major and minor loss derivations showing the dependence of pressure and head losses on tube diameter." loading="lazy"></a>
  <figcaption>Original viscous-loss analysis. The equations above are typeset in standard head-loss notation.</figcaption>
</figure>

## Original Presentation

<details>
  <summary>View the original assumptions slide</summary>
  <figure class="keurig-figure">
    <a href="{{ '/assets/images/keurig/slide-3.jpg' | relative_url }}" target="_blank" rel="noopener"><img src="{{ '/assets/images/keurig/slide-3.jpg' | relative_url }}" alt="Original assumptions slide: water is incompressible, assume steady flow, Darcy-Weisbach flow saturated and dominated by viscosity." loading="lazy"></a>
  </figure>
</details>

<p class="keurig-pdf-link"><a href="{{ '/assets/images/keurig/fluid-mechanics-keurig.pdf' | relative_url }}" target="_blank" rel="noopener"><strong>View the complete original presentation (PDF)</strong></a></p>
