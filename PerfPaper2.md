<!-- Name: PerfPaper2 -->
<!-- Version: 2 -->
<!-- Author: derek -->
### Topics
The paper will focus on three primary topics.

* single-core optimization.
* domain decomposition, applying different libraries and methods.
* domain decomposition, using weighted decomposition graphs.

## Sections and summary content


### Introduction

Everyone else also optimizes for performance. What makes us so special? ;)


### Optimizing single-core performance

#### Applying SSE
Done by Jiri

#### Applying AVX
Done by David


#### Optimizig performance vs. flexibility/readability of the code

Why do we *not* revise data structures rigorously? Is it only due to lack of effort available, or is there a solid rationale not to do so?


### Optimizating scalability

#### Applying different domain decomposition libraries



#### Weighted domain decomposition graphs
David is working on this now.


### Experiments
Perhaps we can run on HECToR, and get the code running on BlueJoule as well? We may have to apply for hours there though.


__minor optimization topics that could be worth considering...__
* Initialization performance.
* Steering client performance.
* multiscale coupling performance.
