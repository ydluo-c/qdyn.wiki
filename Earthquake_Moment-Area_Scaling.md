## Earthquake Moment-Area Scaling 

-------
### Summary

In the paper we used *QDYN* to simulate earthquake cycles and obtained events spanning a broad range of magnitudes to study earthquake scaling relations:  
  Y. Luo, J. P. Ampuero, K. Miyakoshi and K. Irikura (2017)  
  *Surface effects on earthquake moment-area scaling relations*   
  PAGEOPH, Topical Volume on *"Best Practices in Physics-based Fault Rupture Models for Seismic Hazard Assessment of Nuclear Installations"*  
  doi:10.1007/s00024-017-1467-4  [PDF](https://rdcu.be/oOL9)

-------------
### Introduction

Empirical earthquake scaling relations play a centralrole in fundamental studies of earthquake physics and in currentpractice of earthquake hazard assessment, and are being reﬁned byadvances in earthquake source analysis. A scaling relation betweenseismic moment (M0) and rupture area (A) currently in use for ground motion prediction in Japan features a transition regime of the form M0–A^2, between the well-recognized small (self-similar) and very large (W-model) earthquake regimes, which has counter-intuitive attributes and uncertain theoretical underpinnings. 

---------------
### 3-Stage Moment-Area Scaling and A Rate-and-State Earthquake Cycle Model 


![](https://goo.gl/aMyhgv)

**Figure 1. Earthquake M0–A scaling in empirical data, synthetic catalogs and theoretical models.**
**_Green circles_** strike-slip earthquake data (fromkinematic inversion of vertical strike-slip faults (Somerville et al.1999; Miyakoshi et al. 2015; Murotani et al. 2015)). 
**_Green curve_** empirical 3-stage relation. 
**_Red circles and squares_** synthetic earthquake data from earthquake cycle simulations of ‘‘reduced-scale’’ and ‘‘full-scale’’ models, respectively. 
**_Dark blue curve_** dislocation model with free surface. 
**_Grey curve_** crackmodel. 
**_Black curve_** proposed simple equation with best fitting. The crack model fits the data better than the dislocation model, and the simple equation ﬁts both the simulation and observation data extremely well.


---------------
### Surface Rupturing Earthquakes 

![](https://goo.gl/kCCuna)

**Figure 2 Rupture geometry in different models considered in this study.** 
**_a_** Dislocation model with square to rectangular rupture transition. 
**_b_** Crackmodel with circular to elongated rupture transition. 
**_c_** Rate-and-state model with self-similar to elongated rupture transition. The free surfacemirror image effect applies to all models. The ‘attractor effect’ (coalescence between real and mirror image ruptures) enhances Stage 2 in therate-and-state model

----------------
### Sample "QDYN" Rate-and-State Earthquake Model Setting



![](https://goo.gl/bO8C8A)

**Figure 3 Rate-and-state model settings.**
**_Left_** effective normal stress (blue curve) and a/b ratio (red curve) as a function of depth. The seismogenic zone(a/b< 1) extends roughly from 2 to 20 km depth. 
**_Right_** an example of heterogeneous distribution of characteristic slip distance Dcwithcorrelation length of 1 km


