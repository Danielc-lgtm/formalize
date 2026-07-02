# Implementation

- [How to do science](Implementation/How%20to%20do%20science%202caf76ffda14807896d7c1fb29a2552a.md)
- Attention mechanism:
    - Every function takes function pointer as input
    - Query vector as current state
        - Reverse discount rate aggregation to bias “new information”
        - Query vector computed from both function pointer and output
    - Each component has two key vectors:
        - One is used to compute the actual attention
        - The other estimates the magnitude of query vector
    - Function for computing argument from current state & function pointer
- Two ways of influencing a computation
    - Influence the final result
    - “Point” to the computation that should influence the final result