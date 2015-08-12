<!-- Name: PublicationPlan -->
<!-- Version: 10 -->
<!-- Author: miguel -->
# Plan for Publications based on HemeLB (2014)

Preliminary discussion:
 * Weighted decomposition journal paper.
 * NHNN validation (Aditya's work).
 * 3D-3D coupling (PALABOS-HemeLB, CER2EBRAL).
 * Other aspects of physics validation (e.g. haemodynamics/forcing/biocolloids).
 * Comparison against Finite Volume with Alistair Revell (U. Manchester).
 * Work with Moorfields eye hospital.
 * Quasi-static dynamics.
 * RBC models (depends on ARCHER funding).
 * Vascular remodelling.

# Plan for Publications based on HemeLB (2013 Q1-2)

Running:

* PVR: Physics validation revision (RN 20%).
* NBC: Nash Boundary Condition paper (RN 80%).
 * Submit abstract to DSFD (5th March).
* Traction estimates for LRI (MOB 80%).
* Vascular remodelling (FSG) (MOB 20%).
 * Find and submit to biomedical eng. conference.
* Heart rate sampling (DG 100%).

Queued:

* BV: Biology validation paper.
* CL: Colloids project.
* Multiscale follow-up.
* JYU collaboration.
* BM: Biomarkers paper [This will be determined following discussions with @neurist people]


# Plan for Publications based on HemeLB (November 2011 – April 2012)

*Strategy:* We consider that HemeLB is approaching the level of functionality necessary to be used for production runs. Before this can be done, a good characterization of the code performance and accuracy needs to be carried out. The output of this task will be a series of reference papers that, in future publications, can be cited when arguing about HemeLB’s accuracy and performance.

HemeLB version 0.1 was recently released internally. Version 0.1 will be used to determine what development is needed to to complete the publications. Version 0.2 will be used as the baseline for the publications listed below.

*Target journals/conferences:* Supercomputing 2012, DSFD 2012, Phil. Trans. A, Phys. Rev. E, J. Biomech. Eng.  _(please complete)_


## Paper A: Validation

A paper or series of papers establishing against analytical solutions, other LB codes, and physical intuition, the correctness of HemeLB physics. This paper will cover many combinations of choices from each of several parameters for runs. Ideally the full combinatoric product of these options will be covered, but this depends on available simulation time:

* Each wall boundary condition
* Each lattice
* Each inlet/outlet boundary condition
  * Simple pressure
  * Flow profile across inlet
* Each collision operator
* Each of several geometries:
  * Cylinder with Poiseuille and Womersley flow
  * Backward facing step
  * Single bifurcation
  * Sparse bifurcating network (regular geometric model of vascular network)
  * Realistic biological geometry

We will select physiologically relevant parameters and a convergence analysis for some of these cases will be included (at least one per geometry).

The paper will evaluate the accuracy and stability of the various BCs in 3D complex geometries, c.f. Lätt _et al._ who did so for simple geometry.

Authors: Nash, Carver, Bernabeu,  Hetherington, Coveney. (Nash and Carver joint first? Two papers?)

## Paper B: Generalised Newtonian rheology

Title: "Validation of a generalised Newtonian fluid framework for a massively parallel LB sparse solver"

Authors: Bernabeu, Nash, Carver, Hetherington, Coveney.

* Survey of available generalised Newtonian rheology models of blood flow.
* Validation against analytic solutions of Poiseuille flow (Womersley flow could be also be considered).
* Performance comparison.
* Evaluation of impact on wall shear stress in simulations with realistic geometries (aneurysms, complete brain vasculature). This will hopefully help justifying the use of generalised Newtonian models in future work related to tissue remodelling.

## Paper C: Performance measurement

A paper covering the efficiency of HemeLB, by comparison with OpenLB. Again, this will cover the combinatoric product of several factors.
Part of HemeLB contribution to CRESTA.

Authors: Hetherington, Carver, Nash, Bernabeu, Coveney.

* Boundary conditions
* Visualisation
  * No visualisation
  * Ray casting
  * Streaklines
* Steering
  * No steering
  * A model of steady steering such as continuous pole orbit for visualisation
  * A model of stress steering such as a jerky, pseudorandom course.
* Each of several geometries:
  * Poiseuille flow
  * Womersley flow
  * Backward facing step
  * Single bifurcation
  * Sparse bifurcating network (regular geometric model of vascular network)
  * Realistic sparse biological geometry
