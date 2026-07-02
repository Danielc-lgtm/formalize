# Minimal mediator

- If a minimal mediator exists, then the minimum mediator is a minimal mediator:
    - Minimum mediator:
        - Mediator $\Lambda$ with minimum entropy
    - (Approximately) minimal mediator
        - Mediator $\Lambda$ such that for any other mediator $\Lambda_2$ we have $H(\Lambda|\Lambda_2)<\epsilon$
- Proof sketch:
    - Let $Y$ be a minimal mediator and $Z$ be a minimum mediator
    - Since $Y$ is a minimal mediator and $Z$ is a mediator, we have $H(Y|Z)<\epsilon$ which means $I(Y;Z)\geq H(Y)-\epsilon$
    - $H(Z|Y)=H(Z)-I(Z;Y)<H(Z)-H(Y)+\epsilon$
    - Since $Z$ has minimal entropy, we have $H(Z)-H(Y)<0$ which means $H(Z|Y)<\epsilon$
    - For any other latent $\Lambda$, we have $H(Z|\Lambda)<=H(Z|Y)+H(Y|\Lambda)<2\epsilon$