# How to do science

- How to do science:
    - Given action and random bits $\to$ Observations
    - Observations+ Random bits $\to$ Components/knowledge
    - Knowledge $\to$Value of information= Argmax of expectation vs Expectation of argmax
    - Generate actions $\to$ Meta-learning
- Backtracking
    - Generate likely function pointers such that value of information is large
        - States with maximal deviation from expectation
    - Minimizing random bits + observations (+actions) that generate function pointers with maximal deviation
    - Minimize random bits while argmaxing over actions that generate observations
    - Generate components that do that