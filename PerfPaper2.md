h3. Topics 

The paper will focus on three primary topics.

* single-core optimization.
* domain decomposition, applying different libraries and methods.
* domain decomposition, using weighted decomposition graphs.

h2. Sections and summary content 



h3. Introduction 


Everyone else also optimizes for performance. What makes us so special? ;)


h3. Optimizing single-core performance 


h4. Applying SSE 

Done by Jiri

h4. Applying AVX 

Done by David


h4. Optimizig performance vs. flexibility/readability of the code 


Why do we *not* revise data structures rigorously? Is it only due to lack of effort available, or is there a solid rationale not to do so?


h3. Optimizating scalability 


h4. Applying different domain decomposition libraries 




h4. Weighted domain decomposition graphs 

David is working on this now.


h3. Experiments 

Perhaps we can run on HECToR, and get the code running on [[BlueJoule]] as well? We may have to apply for hours there though.


__minor optimization topics that could be worth considering...__
* Initialization performance.
* Steering client performance.
* multiscale coupling performance.
