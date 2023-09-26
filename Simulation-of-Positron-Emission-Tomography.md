***
---

                    Simulation of Positron Emission Tomography system utilizing 
                              utilizing Monte-Carlo simulation (Geant4)

---
***

# Summary
This effort is intended to simulate the decay of Fluorine 18 isotope as an avenue to understand Positron
Emission Tomography (PET) and become acquainted with Geant4 Monte Carlo Libraries [3]. Firstly, a
Monte Carlo experiment is constructed using Geant4 tool kit (exampleB3) [1]. The radioactive trace is
constructed from Fluorine 18 inside a brain tissue. An array of crystals is constructed simulating Lu2SiO5
as sensitive detector. The crystals are circularly arranged to from a PET ring. The head of a patient is
schematized as a cylinder of brain tissue and placed at the center of detector. The gammas produced
from positron and electron annihilation are captured in crystals and their dose is measured. The
location and energy of the gammas can be used to reveres engineer the position of the radioactive
tracer. In conclusion, this study increases the understanding of the nuclear physics behind the PET
scans, deepens the understanding of the Geant4 Monte Carlo application and characterizes the impact
of ionic radiations as it applies to the medical field of cancer diagnosis.

[Simulation of PET pdf file.](https://github.com/aradf/Scientific_inquiries/blob/master/exampleB1/data/collimated%20Proton%20beam.pdf)
