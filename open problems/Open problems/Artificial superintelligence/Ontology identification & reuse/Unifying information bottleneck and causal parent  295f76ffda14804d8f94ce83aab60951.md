# Unifying information bottleneck and causal parent formulation

- Two views:
    - Two bits of information are about the same object if they are always “caused” by the same bits of information
    - Information bottleneck principle $\implies$different hypotheses accessing different info $\implies$ distinction of function pointer
- Unification through continuity
    - if I have different hypotheses that needs access to different pieces of information for different inputs, and hypotheses are made out of function pointers, then either:
        - There is a function pointer that is universally shared between hypotheses
        - or there are different downstream function pointers
        - Either way the function pointers are “caused” by the same bits of info