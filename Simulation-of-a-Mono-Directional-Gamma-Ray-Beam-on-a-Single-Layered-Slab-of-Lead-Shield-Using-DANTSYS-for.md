***
'''
                        Analysis of Shield Thickness Simulation
                    Implemented Using DANTSYS for a Mono-Directional
                        Gamma-Ray Beam on a Single Layered Slab
                                    of Lead Shield
                                          By
                                     Faramarz Arad
                                      Submitted to
                               NEEP 408, Ionizing Radiation
                                    May 8th, 2017

'''
***

# Abstract

The objective of this work was to analyze the shield thickness for a photon source of a mono‐directional beam incident on a single layer lead hield with a slab geometry.  The analysis entails the comparison of two different methodologies. In the first method, a DANTSYS simulated module was implemented to estimate dose rate. In the second method, the analytical equations of buildup factor and exposure rates [Ref 1] were  implemented in Simulink [Ref 3]. The two methods were programmatically executed to calculate exposure rates for two different scenarios. In  he first scenario, the exposure rates were estimated for a single layer lead slab from 1 to 20 cm in thickness. In the second scenario, the  exposure rates were calculated for a single layer slab of 10 cm, while the photon energy was varied from 0.5 to 5 MeV. The margin of error in the first scenario was 0.7 % at 1 cm. The margin of error decreased to 0.07 % at 20 cm (see table 1). The second  scenario had similar results. The margin of error was 30 % at 0.5 MeV, however it decreased to 0.2 % at 5 MeV (see table 2). It was concluded that the simulation method implemented in DANTSYS, produced a remarkably accurate approximation for dose rate in a hypothetical experiment of a beam at a photon energy of 5 MeV, a Gamma intensity ], and a shield thickness of 20 cm. 

A copy of the report in pdf format:
[NE408_Project_Arad_Faramarz_Final.pdf](https://github.com/aradf/DeepLearning/files/10471475/NE408_Project_Arad_Faramarz_Final.pdf)
