<!-- Name: HemeLB Thrombus -->
<!-- Version: 4 -->
<!-- Author: derek -->
## Goal

* Achieve 1-on-1 resolution coupling within a cylinder.

## Quantities to exchange

For each lattice point:
* x,y,z velocity
* pressure 
* shear stress 

.. no explicit fs.

f*->dump ghost fs.
f*->quantities->MUSCLE->quantities->g*
f*<-quantities<-MUSCLE<-quantities<-g*
                     dump ghost gs<-g*

force imposing should done in the Streamer stage.

### Simplified approach

Use uniform hydrodynamic quantities for each lattice site.

## Steps to take to proceed

* Merge the multiscale branch back into the main one.
* Construct an Object structure to store hydrodynamic quantities.
* Obtain outlet hydrodynamic quantities.
* Obtain inlet hydrodynamic quantities.
* Impose outlet hydrodynamic quantities.
* Impose inlet hydrodynamic quantities.
* Instrument HemeLB for MUSCLE.
* Run/deploy HemeLB with MUSCLE.
* Pick a geometry (Cylinder), share/discuss it with UNIGE.

## start of this
19 Feb. 2012
