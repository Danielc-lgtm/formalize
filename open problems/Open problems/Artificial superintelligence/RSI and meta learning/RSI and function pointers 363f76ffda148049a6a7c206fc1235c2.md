# RSI and function pointers

- [Confluence](RSI%20and%20function%20pointers/Confluence%20364f76ffda1480a28ea4cc74f8dc9c46.md)
- Reusable function pointers represent atomic unit of credit assignment and update
- Function pointer generators from the past generate new components
- When those “new function pointers” require updates, we assume that the target of modification is “close” to the current version of the “new function pointer”
    - Think of this as: New function pointer (pareto-optimally) converts randomness to correct answers, we need to modify it to improve that capability
    - It’s an assumption that the optimal function pointers are algorithmically close to the ones who can pareto-optimally leverage randomness to achieve this
        - Original function pointer converts input+ randomness to ground truth
        - There exists a program that computes (parts of) randomness from the input
        - That program itself is the information distance between optimal function pointers at different time bounds
            - (So pareto-optimal program is a proxy towards the optimal one)
            - We seek mutual info between that program and past observations
        - (Randomness tells you the sort of modification you have to make)
        - [Incrementalism and computational uncertainty](RSI%20and%20function%20pointers/Incrementalism%20and%20computational%20uncertainty%20365f76ffda1480558ccbd574ebcbd7b0.md)
- Think about approximators with different levels of efficiency/accuracy, and you’re modifying one into the other (& modularity means that you do it in a targeted way)
- [Examples of modifications](RSI%20and%20function%20pointers/Examples%20of%20modifications%20364f76ffda1480589abdf37d4bae3fc7.md)