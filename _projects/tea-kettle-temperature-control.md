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

---

## THE BEST TEA KETTLE EVER TO EXIST

*MAE 3260 Final Group Work: Exploring a System of Interest*

**Topic of Interest:** TEA KETTLE

### Abstract

Our group, all avid tea drinkers, decided to come together to solve the 8th millennium problem: how to make the best tea kettle with our knowledge of the system dynamics learned in this class. We plan to bring the techniques learned in an Ivy League highly technical system dynamics course to the average American’s home. Instead of the classic (boring) mechanical on/off switch, which we will also study, we propose a PID controller to bring your morning beverage to the perfect sipping temperature. Through analyzing both kettles' ideas, we will decide if the complexity added by a PID controller is worth the proposed effectiveness of achieving the perfect temperature. [1]

### Students / Roles

| Student | Task / Role |
|---|---|
| Kate Collard | MATLAB of PID controller and math behind it |
| Annika Terezakis | Calculations of the current model |
| Ari Ben-Zvi | Block diagrams of current model, PID, transfer functions |
| Sam Smiley | Feedback control law, steady-state behavior, state space model |

## Open loop

### Governing equation

$$
mc_p\frac{dT}{dt}=\frac{dQ_{in}}{dt}-\frac{dQ_{out}}{dt}
$$

$Q_{in}$ = heat from power source

For normal tea kettle, $Q_{in}$ is constant, and equal to

For our tea kettle, $\dot Q_{in}=\frac{dQ_{in}}{dt}$ is proportional to $u(t)$, or the power command.

In this case, $u(t)$ is constant, which we can just call $u_o$.

$Q_{out}$ = heat loss from steam/atmosphere

$$
\dot Q_{out}=hA_s(T(t)-T_\infty)
$$

$h$ = heat transfer coefficient for water

Assuming kettle is perfectly insulated and heat loss only occurs from the area of water to the atmosphere ($A_s$) and that the effect of the mass of the water leaving the kettle is negligible.

### State space model

$$
x_1=T(t)
$$

$$
\dot x_1=-\frac{dT}{dt}=-\dot T
$$

$$
\dot x=Ax+Bu
$$

### Using governing equations to solve for the state space model

$$
mc_p\frac{dT}{dt}=\frac{dQ_{in}}{dt}-\frac{dQ_{out}}{dt}
$$

$$
mc_p\frac{dT}{dt}=u_o-hA_s(T(t)-T_\infty)
$$

$$
-mc_p\dot x_1=u_o-hA_s(x_1-T_\infty)
$$

$$
\dot x_1=\frac{u_o-hA_s(x_1-T_\infty)}{-mc_p}
=-\frac{hA_s}{mc_p}x_1+\frac{1}{mc_p}u_o+\frac{hA_s}{mc_p}T_\infty
$$

$\dot x$ is the state space model for the actual temperature $T(t)$.

## Closed loop

### Governing equation

$$
mc_p\frac{dT}{dt}=\frac{dQ_{in}}{dt}-\frac{dQ_{out}}{dt}
$$

$Q_{in}$ = heat from power source

For normal tea kettle, $Q_{in}$ is constant, and equal to

For our tea kettle, $\dot Q_{in}=\frac{dQ_{in}}{dt}$ is proportional to $u(t)$, or the power command.

$$
u(s)=\frac{K_i}{s}E(s)-(K_p+sK_d)T(s)
$$

Where we assume 100% efficiency so $\dot Q_{in}=u(t)$.

$$
e(t)=T_{desired}-T(t)
$$

$T_{desired}$ is a known value.

$$
u(t)=-K_pT(t)+K_i\int_0^t e(\tau)d\tau-K_d\frac{dT}{dt}
$$

Plugging in for $e(t)$:

$$
u(t)=-K_pT(t)+K_i\left(T_{desired}t-\int_0^t T(\tau)d\tau\right)+K_d\frac{dT}{dt}
$$

$Q_{out}$ = heat loss from steam/atmosphere

$$
\dot Q_{out}=hA_s(T(t)-T_\infty)
$$

$h$ = heat transfer coefficient for water

Assuming kettle is perfectly insulated and heat loss only occurs from the area of water to the atmosphere ($A_s$) and that the effect of the mass of the water leaving the kettle is negligible.

### State space model

$$
x_1=e(t)=T_{desired}-T(t)
$$

$$
\dot x_1=-\frac{dT}{dt}=-\dot T
$$

$$
x_2=\int_0^t e(\tau)d\tau
$$

$$
\dot x_2=x_1
$$

$$
\dot x=Ax+Bu
$$

$$
y=T(t)=T_{desired}-x_1
$$

### Using governing equations to solve for the state space model

$$
mc_p\frac{dT}{dt}=\frac{dQ_{in}}{dt}-\frac{dQ_{out}}{dt}
$$

$$
mc_p\frac{dT}{dt}=-K_pT(t)+K_i\left(T_{desired}t-\int_0^t T(\tau)d\tau\right)+K_d\frac{dT}{dt}-hA_s(T(t)-T_\infty)
$$

$$
-mc_p\dot x_1=-K_p(T_{desired}-x_1)+K_ix_2+K_d\dot x_1-hA_s(T_{desired}-x_1-T_\infty)
$$

$$
-(mc_p+K_d)\dot x_1=-K_p(T_{desired}-x_1)+K_ix_2-hA_s(T_{desired}-x_1-T_\infty)
$$

$$
\dot x_1=
\frac{-(K_p+hA_s)x_1-K_ix_2+(K_p+hA_s)T_{desired}-hA_sT_\infty}{mc_p+K_d}
$$

$$
\dot x_1=
-\frac{K_p+hA_s}{mc_p+K_d}x_1
+\frac{-K_i}{mc_p+K_d}x_2
+\frac{K_p+hA_s}{mc_p+K_d}T_{desired}
-\frac{hA_s}{mc_p+K_d}T_\infty
$$

$\dot x_1$ is the state space model for the error $e(t)$, the difference between the desired temperature $T_{desired}$ and the actual temperature $T(t)$, and the output $y$ is the state space model for the actual temperature $T(t)$.

## MAE 3260 concepts or skills used

- PID Controller
- Feedback control law
- Open loop block diagrams
- Closed loop block diagrams
- State Space model

## References

[1] “What’s the Point of a PID Controller in an Electric Kettle?,” *Fellow*. Accessed: Nov. 30, 2026. [Online]. Available: [fellowproducts.com/blogs/learn/what-s-the-point-of-a-pid-controller-in-an-electric-kettle](https://fellowproducts.com/blogs/learn/what-s-the-point-of-a-pid-controller-in-an-electric-kettle)

---

<details>
<summary><strong>Note on the online simulation vs. report equations</strong></summary>
<p>The report equations above are kept as written in the group's submitted draft, including the signs shown in the state-space algebra. The report contains some sign inconsistencies: for example, the open-loop definition of <em>x₁ = T</em> should give <em>ẋ₁ = Ṫ</em>, and the expanded PID derivative term has a different sign from the stated PID control law. The interactive simulation uses the stated control law with heater saturation and derivative filtering rather than interpreting those inconsistent intermediate lines as separate control instructions.</p>
</details>
