# Generalized functions

- Suppose that we have some functions on $x_1…x_n$, which induces a partition/equivalence class
- The idea is that variables are binary where you can decide to look at them, or not look at them, but when you do you incur a cost of the (conditional) shannon codelength
- Suppose that upon observing particular values, none of the remaining variables can change the partition, then we can ignore them and save the retrieval cost
- If I have a coarser partition over equivalence classes, and I can determine the partition given certain values, then I can ignore other variables
- Essentially we’re minimizing retrival costs
    - This is the most general way that you can do it that has this binary property
- Redundancy:
    - We have a set of all possible optimal traces
    - If every possible trace of a function determines another variable, then that determines the ordering
- Formalization:
    - Partial disjoint union → Subset of variables
- What does this say about science?
    - Task-driven discovery → The minimal amount of knowledge I need to gain to perform a task
        - State is a function from actions to utilities
        - Similar mappings can be merged
    - Shannon code-length → Number of experiments that you need to pin down the variable
- Connnections with dynamic bayesnet→ What is the optimal discovery function

(This is blockchain computational formalism)