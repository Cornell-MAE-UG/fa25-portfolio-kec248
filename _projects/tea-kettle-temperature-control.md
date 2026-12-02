---
layout: project
title: "Tea Kettle Temperature Control"
permalink: /projects/tea-kettle-temperature-control/
description: "Interactive comparison of ON/OFF thermostat and PID temperature control using a lumped thermal model."
technologies: [MATLAB, System Dynamics, PID Control, Numerical Modeling, JavaScript]
image: /assets/images/kettle-control.svg
imagealt: "Illustrated tea kettle with temperature-response curves"
show_on_home: true
order: 8
---

## Tea Kettle Temperature Control: ON/OFF vs. PID

*MAE 3260 | System Dynamics | Group project, Fall 2026*

We modeled a household electric tea kettle as a first-order thermal system to compare a basic ON/OFF thermostat with a PID-controlled heater. The goal was to see how both controllers responded to a chosen water temperature, and whether the added complexity of PID control improved the response.

### Interactive temperature model

Change the water mass, setpoint, heat loss, thermostat hysteresis, or PID gains below. The temperature plots and performance metrics update automatically. The simulator runs directly in the browser, with no MATLAB installation needed.

<div style="margin: 1.5rem 0; border: 1px solid #dce6e9; border-radius: 12px; overflow: hidden;">
  <iframe
    title="Interactive tea kettle temperature control simulator"
    src="{{ '/assets/kettle-simulator.html' | relative_url }}"
    style="display:block;width:100%;height:1120px;border:0;background:#f6f8f9"
    loading="lazy"
    allowfullscreen
  ></iframe>
</div>

<p><a href="{{ '/assets/kettle-simulator.html' | relative_url }}" target="_blank" rel="noopener noreferrer"><strong>Open the full-screen interactive simulation</strong></a></p>

### System model

The energy balance is

$$
mc_p\frac{dT}{dt}=\eta P(t)-UA(T-T_\infty).
$$

Here, $m$ is the water mass, $c_p$ is water's specific heat, $\eta$ is the fraction of electrical power transferred to the water, and $UA$ represents heat loss to the surroundings. Both controllers act on the same thermal model.

For the ON/OFF kettle, the heater runs at full power or is switched off based on a hysteresis band centered at the target temperature.

The PID simulation uses the specific control expression developed in our group report:

$$
P_{\mathrm{command}}=-K_pT+K_i\int_0^t (T_{\mathrm{target}}-T)\,dt-K_d\dot T_{\mathrm{filtered}}.
$$

The heater is limited to $0\leq P\leq P_{\mathrm{max}}$. The simulation also applies derivative filtering and conditional anti-windup. Because this proportional term acts on measured temperature rather than setpoint error, the behavior differs from a conventional proportional-on-error PID controller.

### What we compared

We studied the temperature response, rise time, maximum overshoot, settling time, final temperature error, and electrical energy consumption. The model uses a lumped heat capacity and combined heat-loss coefficient, so it does not resolve spatial temperature differences or simulate boiling and evaporation.

**Project note:** The browser version implements the report's stated PID control law, rather than silently substituting a different PID form. Like the MATLAB model, it is a simulation, not measured experimental data.
