# RSI and meta learning

The criterion of inductive consistency:

- If you want to become a version X at time T, then you want to be the version that receives observation then self-modifies into X at time T-1
- Probabilistic version:
    - Mapping from random string and observation to modification
    - [Ontology identification & reuse](Ontology%20identification%20&%20reuse%20277f76ffda1480718e23d21a1b9485e4.md) for computational uncertainty
    - Minimize the expected length of modifying to the right version
- Proof sketch
    - Assume existence of a “seed AI” for a LSC semimeasure defined through inductive consisency
    - Through an inductively consistent learning process (lowest KL first), bound the KL loss with k-complexity of seed AI
    - The point of ensuring “earlier” inductive consistency is that it has lower complexity
    - Additional bounds on time/randomness/prediction error
- Key assumptions/targets for proof sketch
    - Seed AI can be more simple by leveraging observations
    - Error $\to$ Increment search ordering until k-complexity reached
    - Propagation of info is through search ordering of earlier seed AI
        - low K-complexity of seed AI induces generalization

The component view:

- If you self-modify into something, you’ve just became that thing, generalization comes from invariance of information that persists through time
- World model encodes component and component generator
- A component has invariant semantics over time (whereas general modification doesn’t)
- Procedure:
    - Modify world model at any time T by adding/modifying components
    - Whenever component is added/modified, trace back the generator of that component, modify the generator to ensure inductive consistency
    - Backpropagation through time
- Randomness replacement hypothesis:
    - Credit assignment to function pointer may require backprop, but we can provide required intermediate result with time bounded randomness
- **Component view has a notion of localizing which parts need to be modified**
    - [RSI and function pointers](RSI%20and%20meta%20learning/RSI%20and%20function%20pointers%20363f76ffda148049a6a7c206fc1235c2.md)
    - You only need to be modified if you are used (if a function pointer is useful but not used, then downstream computation needs to be modified to use that)
    - If we could’ve disentangled information, we could’ve separated it into discrete function pointers. So function pointer is the unit of change
    - Localizing change bounds computational uncertainty, this compounds when you have modularity recursively
        - If you had to generate an entire program instead of just the modification, the space is much larger
        - If the modification is not modular, we can’t do targeted updates/backprop that only change it for the predictions it’s responsible for (Verification is easier)
            - If we create 10 different function pointers, we only need to update certain ones
            - Make sure that you condition on the right things (modify a function pointer conditioning on existence of other ones)
        - Modular modification can reuse intermediate results that aren’t changing
- Adequate conditioning:
    - Generation of function pointers always condition on current existing function pointers
    - Modifications through time: Generate different function pointer (that requires modification) conditioning on the existence of function pointers that don’t require modification

Concrete view

- Simple seed implies simple modification, where complexity is only forced by inductive consistency