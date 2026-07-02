# Addressable closure framing

- We have a collection of function pointers, we can call them but there may be a bound on recursion depth/number of function calls
- Bounds on recursion depth incentivizes using non-recursive computation to do work, but there is a limit (without increasing description complexity)
    - FSA lookup table is compressible by TM
    - Probably also matrix in an NN
- Equivalent to greediness of minimizing recursion required
- (Perhaps apply information bottleneck)