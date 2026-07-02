# A bayesian account of ontology identification

Maintain the “relational-centric” mindset

Setup:

- We have a joint probability distribution of all variables
- Conditional on the state of our variable of interest(VoI), it casts conditional probability distribution on all the other variables (High/low entropy of conditional probability distribution)
- Some variables may represent how our VoI relates to some observable, they are marginalized over (Relational variables)
    - The marginal distribution vs the min entropy conditional distribution represents how much “ontology shifts” can happen
    - We call this strong invarance vs weak invariance
- Estimating the state of our VoI
    - Perform updates+ cast predictions over variables with strong invariance
    - At this stage the VoI can still cast weak predictions over variables with weak invariance, even if they might have strong correlations in the territory
    - When we gain more information on relational variables, variables with weak invariance might become strongly invariant
    - Now the newly strongly invariant variables can be used to estimate the state of our VoI
- Example: Water and H2O
    - We make strong predictions w.r.t macroproperties of water
    - But our distribution has high uncertainty regarding how macro-properties relate to micro-properties (what shows up when you aim a microscope at water)
    - But once we learn about their relationship, we can then use the molecular compostion to estimate the macro-properties
- How this work with function pointers:
    - Meta-learning modules generates components $\to$ relational variables
    - Strong invariance $\to$ invariance of functional relationship as we vary over relational variables
    - Invariance of functional relationship= Invariance of relationship controlling for the values of other variables
- Open problems:
    - Formalize the notion of “strong predictions invariant to changes in relational variables”, and use these “invariant relationships” as the basis for grounding the semantics of an object
    - Extend this analysis to include actions of the agent, and analyze whether our model can avoid situations wireheading in simple settings
    - Formalize the notion of equivalence between two “variables” in this setting: If we have two variables, under what conditions will they “remain the same” in some meaningful but flexible sense after bayesian updates
    - Extend this analysis to the different instances of the same “type” of object (different instances of a strawberry), as well as the same object “persisting through time”