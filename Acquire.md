# Acquire Page
Numerical simulation of MR signals using the Bloch equation
## Methods
  The current simulation method is based on [this paper](https://www.ncbi.nlm.nih.gov/pubmed/28550818).
A numerical phantom consists of 3 volume arrays: T1 map, T2 map, and PD map. This results in a 3 x [A x B x C] data structure where there is a single isochromat each location and A, B, C are the number of points in each spatial dimension.   

The simulator reads a Pulseq format "Sequence" object and stores it as a series of commands with gradient, RF, and ADC information before applying them one by one on each spin group. 

Four types of events are possible: 
* RF (with optional gradient)
* fpwg ("free precession with gradient")
* readout (ADC with gradient, applied in discrete steps)
* delay (equivalent to fpwg without gradient). 

This k-space data is summed across all spin groups at the end and then reconstructed into an image.

## Run in GUI
To run the registration page using the UI, please follow the instructions at https://bit.ly/2xB7qB4

## Run with Python scripts
See API documentation (link) for detailed description of individual functions.

**To run**
* utest_pulseq_blochsim.py
  Defaults: 15 x 15 phantom, 
  Expected output:
* utest_pulseq_blochsim_epi.py
  Defaults: 15 x 15 phantom, 
  Note that the EPI script realigns readout lines before reconstruction. 
  Expected output:

Run functions from pulseq_library.py to generate custom 2D Cartesian GRE, SE, IRSE, and EPI sequences.

## Feedback
Please post issues in the Virtual Scanner repository for any bugs you encounter.