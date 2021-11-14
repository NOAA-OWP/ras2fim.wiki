# Reach Average Depth Primer <img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_agency_20211018.png" align="right" alt="ras2fim agency" height="80"><br><br>

<img src="https://github.com/NOAA-OWP/ras2fim/blob/main/doc/ras2fim_logo_20211018.png" align="right"
     alt="ras2fim logo" width="160" height="160">

RAS2FIM is based on determining a **'reach averaged'** flooded depth along a one-dimensional river for a constant steady state flow rate.  One dimensional hydraulic models are composed of a minimum of two cross sections where the distance between cross sections (reach lengths) are specified.  RAS2FIM utilizes the computational engine in the [HEC-RAS software](https://www.hec.usace.army.mil/software/hec-ras/) developed by the U.S. Army Corp of Engineers.  The HEC-RAS engine calculates water surface elevations for 1-D models from one cross section to the next by solving the energy balance equation with an iterative procedure called the [standard step method](https://en.wikipedia.org/wiki/Standard_step_method).

For RAS2FIM a few considerations are made when computing water surface profiles in HEC-RAS:
1. **All flow is considered to be [sub-critical](https://www.civilengineeringterms.com/hydraulic-engineering/critical-sub-critical-supercritical-flow/).** 
2. Reach boundary conditions are set at the downstream most cross section by **assuming a normal depth with an energy slope of 0.5%.**
3. Flow is constant down the reach being analyzed. 

***
## Reach Average Depth Equation 

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141702360-ad99835a-d007-4829-a95d-3552d4cf3de6.png" alt="reach-avg-depth-eqn" width="400">
</p>

***
## Sample Average Depth Calculation

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141702364-64cfaccb-8d55-4368-a3a8-1e40f1ef221b.png" alt="reach-avg-depth-profile" width="1000">
</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/79324516/141702371-db1288c3-6d89-4449-844f-0b45c7946629.png" alt="sample-calc" width="1000">
</p>