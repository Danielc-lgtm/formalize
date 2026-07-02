# RSI and meta learning V2

- Distinct function pointer is the unit of modularity. The execution trace allows you to identify which function pointers were active in which computation. “Modification” requires modifying some function pointer along that execution trace
    - Function pointer is the unit of information that is always activated together in any computation. Modular source code encoding means that we can access only the source code of function pointers that are relevant
        - The content of a single function pointer is the thing that will be changed together
    - Caching: With the execution trace of a particular function call, functions that don’t access the “changing input” can have reusable cached outputs (parallelism without redundancy)
- Two methods of updates:
    - Generating new function pointers
    - Replacing existing function pointers (Mark function pointer to be changed, add execution trace and source code)
- Source code is encoded as another collection of function pointers that just returns the source code of the function body
- The inductive closure criterion:
    - With pareto-efficient time bound to randomness tradeoff, previous versions of the world model should generate the right self-modifications given new observations
    - Inductive closure is the “verification criterion”
- Inductive closure on counterfactual observations: Generate observations using logical counterfactuals, inductive closure should similarly apply with minimal “replacement”
- Minimizing replacement also improves reuse
- Speedup:
    - World model makes replacement and generation
    - Functionally isomorphic function pointer should satisfy inductive closure
- Why are function pointers the right unit?
    - Code can be contextually activated data and more