***

```          
                 Comparison and characterization of Bragg Curve equation utilizing
                    Monte-Carlo simulation (Geant4) and numerical approximation
                        (Python Script) vs Beer and Lambert equation.
```

***
			
# Summary:
This effort is intended to understand the Bragg Curve as an avenue to implement Proton Beam
Therapy (PBT) to deliver a high dose of radiation to a much-localized cancer tissue after penetrating
through the normal tissues in a human body. An alternative approach has been to use photon (X-ray)
radiation therapy. Firstly, a Monte Carlo experiment is constructed using Geant4 simulating a Proton
gun traveling through a water tank. The energy deposit of the Proton particle with kinetic energy level
from 25 [MeV] to 75 [MeV] is evaluated and they are plotted versus its penetration distance in figure (3).
Secondly, the Bragg Curve [Ref 1] is implemented using Python script and the collision stopping
power is calculated and is plotted versus the penetrating distance in figure (2). Thirdly, the Beer-
Lambert equation [Ref 2] is plotted using the MATLAB for the same penetration range. This study
demonstrates that the Proton Beam Therapy, detailed in the Bragg Curve equation, is in indeed an
effective method to treat cancer that has not spread (not metastatic) and the tumors are in or near
critical areas such as the brain, heart, and lungs. In conclusion protons, unlike X-rays, decelerate
faster than photons and deposit more energy right before they slowdown in figure (3). These
phenomena, characterized in the interaction heavy charged particles with matter, makes PBT a great
candidate for radiation cancer treatment.

PDF Format of the form:

[bragg_peak_beer_lambert_report.pdf](https://github.com/aradf/Scientific_inquiries/blob/master/bragg_curve/data/bragg_peak_beer_lambert_report.pdf)
