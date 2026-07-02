# Ontology identification & reuse

- Newest thought
    - We can transport beliefs
    - [Shape of examples](Ontology%20identification%20&%20reuse/Shape%20of%20examples%202b9f76ffda1480ccbdc8d8797a6b3ce0.md)
- The algorithmic causality frame:
    - Probability distribution over functions
        - Function pointer as redundant information that carries out computation: Minimize conditional complexity, total time and information bottleneck (on inputs as well)
            - Bound on sum of complexity of reusable functions
        - Interleaved shared computation (back & forth between hypotheses and shared repository)
        - Distinction of function pointers based on modularity: Each bit depends on the least number of input bits, minimum number of function pointers
            - Only merge bits that depend on the same inputs
            - [Unifying information bottleneck and causal parent formulation](Ontology%20identification%20&%20reuse/Unifying%20information%20bottleneck%20and%20causal%20parent%20%20295f76ffda14804d8f94ce83aab60951.md)
        - Information bottleneck:
            - You need communication to do work, so it captures minimally relevant info about input (valid when minimally relevant info is small/abstraction hypothesis)
                
                [Notes on information bottleneck](Ontology%20identification%20&%20reuse/Notes%20on%20information%20bottleneck%20290f76ffda1480f3b02fd10d8187696d.md)
                
            - [Toy model of concept distinction](Ontology%20identification%20&%20reuse/Toy%20model%20of%20concept%20distinction%202b9f76ffda1480e8ad82ce7d08f3b957.md)
            - Function pointer reduces input size
            - Function pointer doesn’t vary with input, argument does
        - Distribution over projection & function pointers to generate predictions (incorporate time bounds at this stage)
    - Arbitrary function calls extends fixed causal structure
    - Anti-pattern: Any pattern about a single program can be subsumed by turing completeness
    - [Open problems for function pointers](Ontology%20identification%20&%20reuse/Open%20problems%20for%20function%20pointers%2028bf76ffda1480f39c9ff424375dbede.md)
- Diverse world models frame:
    - Wide variety of world models querying the same function, but these functions might depend on different background beliefs provided by the world model
    - Plug in your beliefs → out comes intermediate states for prediction
- The addressable closure/closing the inferential distance
    - How many more function pointers do I need to implement a function? Minimize that
    - [Addressable closure framing](Ontology%20identification%20&%20reuse/Addressable%20closure%20framing%20294f76ffda148032bad6dfa1910e463c.md)
    - Every computation that is instrumentally useful should be reinforced
        - Combine this with meta-learning covers everything
        - Toggle bit for outputting prediction vs component
- Formalization of computational uncertainty
    - Different layers of function calls having access to the same source of randomness
    - Think of this as modelling uncertainty over outputs of a function call with a conditional distribution
    - Function pointers have access to multi monotone random tapes
- Computational implications:
    - Every instance of reuse corresponds to a function pointer (forced modularity)
    - Non-recursive code for:
        - Making new function calls based on existing ones
        - Computing output using existing function calls
    - Formalization of inferential distance (close the inferential distance to a wide variety of hypotheses)
- Combine with [RSI and meta learning](RSI%20and%20meta%20learning%20278f76ffda1480d98667ca1f381f211b.md)
    - Completing the addressable closure: Code for every reusable module becomes a learning target
- Modularity as the basis for objects:
    - Vase $\to$ Rotational symmetry implies that everything that influences one part of the vase will influence the other parts $\to$ The bits share the same causal parents
    - Naturally satisfied with function pointers given suitable modularity loss