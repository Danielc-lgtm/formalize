# Toy model of concept distinction

- A function that computes control (differ from hypotheses to hypotheses), which determines which abstractions are used and what argument to pass (possibly as a result of previous computation)
- Each hypotheses takes a different complicated function of control to determine what functions are used
- With concept distinction:
    - I can call the same abstraction at no cost except for argument passing
- With single distinction:
    - There’s the background belief, there’s the abstraction that I need, which I need to specify each time
    - If I don’t want to specify that, then the shared abstraction has no way to compute tha
- The idea:
    - You know what function should be used, but the shared repository doesn’t, and it would wasteful to past that function on
    - If the internal thing is actually structured this way, the reference handle has to pass through the information bottleneck unless it’s a function call