# Examples of modifications

- Function pointer B is an optimal intermediate computation, function pointer A requires some amount of randomness to recognize that B is useful (and make function calls to B), we modify it so that it makes the function call automatically
- Randomness replacement hypothesis comes in again (If a function pointer is useful, it will be able to make use of randomness to predict well)
    - Possible local minima: “Best” current function pointer B takes more randomness than pareto-optimal function pointer B’ to produce correct output. Function pointer A learns to do function call on B instead of B’
    - Resolution: B’ eventually gets modified to optimal, generator of B’ learns to produce optimal ones given small randomness, it just takes longer to learn but we couldn’t have known that beforehand
- Heuristic: Any change you want to make, imagine using randomness to replicate that change