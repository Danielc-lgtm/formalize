# Notes on information bottleneck

- We have an initial mutual pass of selected set of function pointers (with behavioral equivalence) between the shared repository and the rest of the world model (prevents passing an entire TM via function pointer)
    - Tradeoff: We want less function pointers, but function pointers are helpful when different hypotheses make use of different pieces of info (function pointer grows as log(N), lumping requires isolating hypotheses by the set of all hypotheses)
        - Replacing function pointer with argument also increases conditional complexity
    - After the passing, function pointer has no cost
    - Function pointer is also useful when you need to call it multiple times
    - There’s absolutely no information passing other than function pointer, argument and outputs, which we’ve all accounted for
- Function pointer portion is global because it’s accessible in a shared tape, whereas return output is only accessible via function calls (two functions accessing the same data needs twice as much information throughput), behavioural equivalence implies a cut
- Separation into remaining bits, input, shared repository of abstractions
    - Information bottleneck applies to the input
    - Conditioning: Remaining bits are accessible, inputs are likely screened off by output of function call, you only have the shared repository to condition on, but the output is probably smaller
    - Shared repository consists of universal functions that hold for all inputs
    - Complexity of output is by definition $\leq$ input+ code (we only need incompressibility)