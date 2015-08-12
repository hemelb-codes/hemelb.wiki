<!-- Name: RetinalFlowMethodsReview -->
<!-- Version: 8 -->
<!-- Author: miguel -->
## Needs doing:
 * Get more images from LRI. Compare premature and advanced state of remodelling.
 * Plot histograms of WSS across the network. May lead to interesting results.
 * Implement convergence check for steady flow simulations in HemeLB (#653). Check whether WSS>20Pa areas improve in Figure 7.
 * Convergence analysis of realistic geometry.
 * Provide evidence that the proposed methodology is better than solving Hagen-Poiseuille flow in a 1D network.
  * Simulate a subset of the geometry with a 1D HP solver (based on Rupert's script).
 * Consider more elaborate rheology models that take into account haematocrit as a function of vessel diameter (check Pries work).

## Difficult due to time constraints:
* Model blood as a particle suspension

## Some thoughts
 * In general, I feel that the reviewers have no clue about how difficult is to get those experiments done. In places they are asking for the moon on a stick (auto-regulation? lol, WSS pruning threshold? in case that could be estimated, we would be submitting those results to Nature!). In any case, that's what reviewers are for...
 * Note that mice are sacrificed in order to obtain the samples. It is currently not possible to image the same retina at different remodelling stages. There's value in having simulations at various remodelling stages and I'm gonna ask the LRI people to send me whatever is available. However, expect results to be difficult to compare and differences qualitative at best. Forget about "statistically meaningful number of samples", the LRI guys are not gonna kill hundreds of mice for a proof of principle study!
 * Regarding autoregulation (reviewer 2). Precapillary arterioles probably auto-regulate flow, but so do many other up/downstream systemic effects. Not even in our wildest dreams we have enough data to model such effects. 
 * The title claims that the flow patterns recovered are complex because of what goes on in regions A--F in Figure 7, not because the geometry is complex. When we started, the LRI guys expected a more or less homogeneous distribution of flow across all the capillaries in the domain. We find that it is much lower in the sprouting front that next to optic disc (two areas at different stage of remodelling). We have failed to convince them that we expect pruning to increase flow in the surviving segments of peripheral vasculature. Again, such claim could be supported with simulations at different remodelling stages.