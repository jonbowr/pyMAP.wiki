# Overview
Here we outline the functionality and construction of the IMAP-lo electrostatics and conversion surface scattering simulations. All of the simulations discussed here are performed with SIMION ion simulation software in conjunction with data analysis tools I have generated for this project. Primarily we discuss generating the up-to date IMAP-lo model, but we also expand into the functionality of IBEX-lo. Having directly comparable simulations relating IMAP and IBEX is massively valuable in that we can compare the results found here to actual instrument response (IMAP-lo is very similar to IBEX-lo electrostatically).

## Instrument Geometry:  

The bulk of the simulations discussed in this document address the ion optics, and thus particle trajectories between the conversion surface chamber the the entrance to the ToF chamber. A cross section of the instrument can be seen in below. Neutrals enter the instrument from the right in this geometry, they pass between the two rejection electrodes, which sweep away charged particles, and pass through the collimator. The collimator filters the incident particles for angle using a stack of plates, restricting the particle angles to $\pm9\degree$ as compared to $\pm7\degree$ on IBEX-lo. The neutrals then  (ideally) specularly reflect off of the conversion surface, where a certain fraction of them are ionized allowing the resulting ionized neutrals to "see" the electrostatics of the instrument. The ions are accelerated between the CS chamber (region between the P2 elctrode and the Conversion surface) and the electrostatic analyzer (ESA) (Blue and Purple) where they are then filtered according to their energy per charge. The voltages on each of these electrodes are stepped through in seven steps, allowing us to sample different particles energies separately. Finally a certain fraction of the particles leave the ESA, undergo considerable post-acceleration and enter the time of flight (ToF) mass spectrometer which resolves their mass. In its entirity, the instrument resolves the incident particle's species, energy and charge state, allowing us to study the composition of the neutral wind. 
 
![image](https://github.com/jonbowr/pyMAP/assets/25371003/8b6c315e-fb44-469f-812c-1f5ac9aec9fc)

## Instrument Configurations:  
EMv1  
- ToF subsystem
- ToF subsystem Calibration

EMv2  
- EMv1 + Conversion Subsystem + ESA
- Precal1

EMv3  
- EMv2 + Bulk HVPS

EMv4
- EMv3 + EMEntrance subassembly + EMZap Trap Boards + Star Sensor
- Vibration Testing at APL with PPM development unit
- Acoustic Testing at GSFC
- precal2, Final Cal, Cross Cal
---
## Simulator Map:   
![image](https://github.com/jonbowr/pyMAP/assets/25371003/c4202376-e1a0-4054-8cc6-be75e51aa90e)

--- 

# Simulator Setup

Our simulator 

The limitation of the SIMION GUI makes addressing some of our simulation goals quite difficult, so I went forward and built a python wrapper for SIMION which automates and expands on SIMIONs functionality. Effectively this package utilizes SIMIONs backend to perform the actual particle trajectory and field calculations, but provides input and processes the output. While SIMION does integrate with LUA for programmatic input and automization, python provides a much wider breadth of functionality, in particular in data visualization in a language which is more widely used. The goal here is to generate a simulation tool which is simple and robust enough that others in the community using SIMION to refine ion optics can also utilize this tool, making some of SIMIONs more advanced features accessible at a lower entrance level. simPyon expands on SIMIONs capabilities in a number of ways, but most importantly it parallelizes the simion fly function, which greatly reduces calculation times and more effectively exploits the hardware advancements of the last decade. simPyon also exploits the vast library of python data visualization packages and directly integrates with numPy to streamline post processing.

## Ion Trajectories



