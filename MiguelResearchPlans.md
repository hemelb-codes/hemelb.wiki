<!-- Name: MiguelResearchPlans -->
<!-- Version: 4 -->
<!-- Author: miguel -->
== Generalized Newtonian rheology: extend the VPH abstract towards journal publication. This includes:
 * Validate Newtonian and Carreau-Yasuda with Poiseuille flow:
   * Implement validation framework. Ideally something that can be reused as a validation test in the future (#249).
   * Check velocity and shear stress against analytical solutions.
   * Wall shear stress estimates are pretty poor at the moment, we will have to look into shear stress boundary conditions.
 * Implement pulsatile flow simulation protocol
   * In principle with pressure boundary conditions.
   * Evaluate how much work would it be to implement velocity-based boundary conditions.
 * Study wall shear stress throughout the cardiac cycle with network geometry.
 * Write up.

== 2020 Science collaboration on vascular remodelling:
 * Get Chaste discrete mechanics framework working on a cylinder:
   * ~~Write a STL to Chaste file format converter (`.{node,ele,face}`).~~ If you can place caps at the iolets of the stl file, tetgen will do the job: `tetgen -p <file.stl>`
 * Output force acting on a surface point (`\sigma \dot \vec{n}`)
   * Add the option of extracting hydrodynamic variables at points (#271).
   * Add force acting at a point as an extractable property (#272).
 * Code coupling:
   * 1-way coupling: geometry stays constant in HemeLB and it deforms only in Chaste (unrealistic proof of concept).
   * 2-way coupling: changes in geometry are passed into HemeLB. Many things to sort out...
 * Implement code coupling:
   * With files.
   * Via MAPPER.
 * Literature review for mechanobiology models.
