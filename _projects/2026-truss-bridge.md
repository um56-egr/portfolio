---
layout: project
title: Pedestrian Truss Bridge Design
description: Warren truss design for a 12 m pedestrian bridge 
technologies:
  - Statics
  - Mechanics of Materials
  - Excel
featured: true
image: /assets/images/truss-final.png
imagealt: Dimensioned drawing of a Warren truss bridge with joints A to I
---

## Summary

I designed a Warren truss for a 12 m pedestrian bridge (2.6 m tall, 4 panels of 3 m) using A36 steel round tubes. I found member forces with the method of joints, sized each member for stress and buckling (FS ≥ 2), calculated deflection with the unit-load method, and checked self-weight. Buckling controlled the design.

![Final bridge design]({{ "/assets/images/truss-final.png" | relative_url }})

**Final design (Iteration 2):** top chord and diagonals 48.3 × 2.6 mm tubes, bottom chord 33.7 × 2.6 mm. Min FS = 2.29, deflection = 2.58 mm (limit 25 mm), mass = 241 kg.

## Calculations

![Iteration 1]({{ "/assets/images/iter1-excel.png" | relative_url }})
![Iteration 2]({{ "/assets/images/iter2-excel.png" | relative_url }})

[Download my Excel calculations (both iterations)]({{ "/assets/images/truss-design.xlsx" | relative_url }})

I chose Iteration 2 because Iteration 1 had FS = 2.01, with no margin for real world uncertainty. Iteration 2 adds 18 kg (8%) for FS ≥ 2.29.

[Full hand calculations, FBDs, drawings and AI disclosure (PDF)]({{ "/assets/images/truss-calculations.pdf" | relative_url }})
