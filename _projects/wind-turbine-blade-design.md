---
layout: project
title: "Wind Turbine Blade Design"
description: "Design and experimental validation of a small-scale wind turbine for a prescribed wind distribution."
image: /assets/images/blade-rotor-cad.png
imagealt: "CAD rendering of the three-blade wind turbine rotor"
technologies: [Aerodynamic Modeling, CAD, Wind Tunnel Testing, Data Analysis]
---

*MAE 4272 – Fluids and Heat Transfer Laboratory | Cornell University | Fall 2026*

## Project Overview

Our team designed and tested a three-blade wind turbine to maximize average power output under a prescribed Weibull wind distribution. The turbine was required to operate at a fixed rotational speed below or equal to 2,000 RPM, fit a standard hub, and meet dimensional and braking constraints. We selected a design wind speed of 4.8 m/s, corresponding to the most likely wind speed at the given site.

## Design Process

We used blade element momentum theory and the Betz optimum to determine the chord and twist distributions along the blade. The final design used a cambered airfoil, a 5-inch blade length, and a design tip-speed ratio of approximately 4.4, corresponding to 1,300 RPM at the design wind speed. The geometry was checked for hub compatibility, rotational clearance, and structural loading before the blades were manufactured and tested.

## Testing and Results

The rotor was tested in Cornell's wind tunnel at four wind speeds between 4.9 and 7.1 m/s. We varied the braking load and recorded torque and rotational speed at 32 operating points to calculate power and efficiency. Peak power increased from 55 to 222 mW across the tested wind speeds, and peak efficiency occurred close to the intended tip-speed ratio of 4.4. Although the design operating point was validated, measured power was considerably lower than predicted. A subsequent design would account for low-Reynolds-number airfoil performance and drivetrain losses.

![Measured power coefficient versus tip-speed ratio]({{ '/assets/images/blade-performance.png' | relative_url }})

*Measured power coefficient as a function of tip-speed ratio, compared with the intended design operating point.*

<!-- After uploading a real testing photo, optionally add it here:
![Wind turbine mounted in the wind tunnel]({{ '/assets/images/blade-test.jpg' | relative_url }})
-->

## My Contribution

My work focused on aerodynamic modeling and evaluating the operating conditions of the turbine. I extracted cross-sectional geometry from the CAD model and developed a spreadsheet-based model to estimate torque and power across different wind speeds and rotational speeds. I used these results to evaluate braking limits and operating-speed trade-offs under the given wind distribution.
