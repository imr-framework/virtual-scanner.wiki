# Acquire Page: Bloch simulation 
## General
  The current simulation method is based on [this paper](https://www.ncbi.nlm.nih.gov/pubmed/28550818).
A numerical phantom consists of 3 volume arrays: T1 map, T2 map, and PD map. Off-resonance will be added later, resulting in a 3 x [A x B x C x q] data structure where q is the number of isochromats @ each location and A, B, C are the # points in each spatial dimension.   

  A pulse sequence consists of a list of events. Four types of events are possible: RF (with optional gradient), fpwg ("free precession with gradient"), readout (ADC with gradient, applied in discrete steps), and delay (equivalent to fpwg without gradient). It also has lists of RF pulses (offset-able), gradients (typically trapezoidal, and scalable), ADCs, and delay intervals which the simulator accesses.
For each spin group (an isochromat with definite location and T1, T2, PD), the simulator goes through the event list and applies the entire pulse sequence to its magnetization and stores the readout data. This data is summed across all spin groups at the end and then reconstructed into an image.

## Version notes (up to 03/24/2019):
link: https://github.com/imr-framework/Virtual-Scanner/tree/ISMRM2019/src/server/simulation/bloch

**To run**
* utest_bloch.py
 You will see a 5 x 5 simulated image of an artificially constructed spherical phantom. Try changing the phantom and acquire parameters to see the change in contrast. 
* utest_bloch_parallel.py: 
 This utest does the same thing as utest_bloch.py, but uses Python's multiprocessing module (specifically, pool.starmap_async()) to accelerate the simulation.

With n=9, you should get the following output:
![](https://raw.githubusercontent.com/imr-framework/Virtual-Scanner/ISMRM2019/src/server/simulation/bloch/im9.png)

For pulseq-based simulation:
* pulseq_gre_try.py -> generates gre_python_forsim.seq (n=9)
* pulseqblochsim.py 
Run these two scripts for a simulation using a pulseq gre demo sequence (using multiprocessing). 
Note: it is extremely slow right now (>5 min for 9x9 simulation); direct simulation from pulseq file (without conversion to bloch objects) is in the works



