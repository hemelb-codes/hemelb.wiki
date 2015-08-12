<!-- Name: HemeLBIntroQuestionnaire -->
<!-- Version: 2 -->
<!-- Author: miguel -->
# Getting around HemeLB

We have used this set of questions in the past to get new developers to explore the code and get some insight.

1. Which object is responsible for setting up and running the simulation?
1. Which 4/5 things are done every iteration?
1. Where do we perform the mapping from a R^15^ space of velocity distributions to physical quantities like density and velocity?
1. Images made during the simulation have two possible destinations. What are they?
1. What are the different types of image we can create?
1. No all computers support steering. How do we turn this feature off on certain computers?
1. What do the 13th and 14th steering parameters control (vector components `[12]` & `[13]`)?
1. What are the velocity distributions initialised to?
1. The file `RegressionTests/diffTest/config.xml` describes the positions and pressure function of each inlet & outlet. How does this information get into HemeLB, and how does it get applied at inlets & outlets?
1. Where is data about the number of lattice sites in the simulation stored?
1. If you were going to change the order in which we deal with velocity distributions, how would you do it?
1. If you were going to change the way inlet & outlet boundary conditions get into the code, how could you do it?
1. If you were going to change the fundamentals of how streaming and collision are performed, how could you do it?

