# Recursive Institutional Architecture: A Complete Mechanism Design Stack

## Overview

A layered system of interlocking mechanisms that replaces the core functions of government (law enforcement, courts, taxation, monetary policy, public goods funding, collective deliberation) with incentive-compatible on-chain mechanisms running on a self-enforcing computational substrate.

**Core design philosophy:** Build a computational substrate whose maintenance is a Schelling point, and use that substrate to implement arbitrary mechanisms. Each mechanism inherits enforcement from the substrate rather than needing its own enforcement story. Push as much as possible into clean mechanisms with known incentive properties; use collective prediction for everything else.

**Deployment ordering:** Blockchain → Recursive decision markets (including recursive prediction market for long reflection) → Crime futarchy → Public goods funding → Taxation mechanism (last, requires system dominance)

---

## Part I: The Substrate — Scalable Consensus Mechanism

### 1.1 Design Goals

- Atomic composability (global consistent state, prerequisite for mechanism design)
- Scalability via parallelism (without sacrificing composability)
- Self-enforcing via inductive Schelling point argument

### 1.2 Transaction Ordering via Time Servers

- Global cryptographic time signal (e.g. verifiable delay function)
- Multiple time servers receive transactions; upon new time signal, each broadcasts: time signal + merkle root of received transactions
- Hashchain-of-messages structure: time servers include hashes of other time servers' messages, creating verifiable evidence of broadcast timing
- Incentive for early broadcast (other time servers reference your message)
- Messages recorded as transactions by future time servers within finite interval
- Result: deterministic transaction ordering from timestamps, without single-sequencer bottleneck
- **Localism benefit:** submit to nearest time server (cf. Solana PoH which centralizes through single leader)
- Duplicate transactions (same tx submitted to multiple time servers) handled via counter/nonce mechanism — later copy doesn't execute

### 1.3 Large Blocks with Internal Ordering

- Consensus operates on merkle roots of large blocks
- Transaction ordering within blocks determined by time server metadata
- Only need consensus on block identity, not on internal ordering

### 1.4 Parallelism via Monotonic Writelist/Readlist

- Transactions specify initial accounts/subcomponents to read/write
- Based on state of those subcomponents, can monotonically append additional read/write targets
- Monotonicity ensures dependency graph only becomes more constrained, never oscillates
- Transactions touching disjoint resource sets execute in parallel
- Conflicts resolved by timestamp ordering from time servers

### 1.5 Block Selection via Voting with Probabilistic Scoring

- Three desiderata: data availability, verifiability, transaction fee revenue
- Voters vote on blocks; rewarded retroactively based on probabilistic scores
- Probabilistic scoring: within top-K voted blocks, assign score where mean correlates with desired metric but has controlled variance (via random rank assignment)
- Voters incentivized to vote for blocks with high expected score AND high transaction fees
- Variance creates exploration (blocks with lower expected quality but high fees can win)
- System dynamically adjusts block size based on network capacity

### 1.6 Data Availability via Adversarial Sampling

- **Commitment phase:** nodes sign transactions they've seen, commit merkle root of signatures
- **Adversarial sampling phase:** nodes pick the position they expect is *least* sampled (incentivized to hunt for gaps)
- **Verification:** nodes that committed to ALL adversarially picked positions can prove it and earn rewards
- **Exponential coverage:** probability of passing all n checks scales as p^n where p = fraction of data stored — tuning n sets coverage requirement
- No systematic gaps possible (detectable, would be targeted by adversarial samplers)
- **Tricking mechanism:** nodes can make false claims about transaction hashes at positions; nodes that blindly confirm false claims are punished. Equilibrium: nodes that don't actually store data get tricked and lose money

### 1.7 Verifiability via Adversarial Sampling on Execution Traces

- Same structure as data availability but applied to computation
- Nodes commit merkle root of intermediate states in execution trace
- Adversarial sampling checks committed intermediate states
- Probabilistic score measures "how many nodes verified the entire execution"
- Same tricking mechanism ensures nodes actually compute

### 1.8 Node Selection via Prediction Markets

- Normalized prediction market on relative expected future reward of each node
- Low barrier to entry: nodes predicted to perform only slightly below average are admitted
- Fixed stake requirement per node (Sybil resistance)
- **Anti-collusion argument:** if colluder tries to control >50% of nodes, anyone with sufficient stake can create suboptimal-but-honest nodes to dilute colluder below 50%. Colluder must then acquire more nodes (more stake), which triggers further dilution. Recursive cost argument makes collusion arbitrarily expensive.
- Sybil nodes performing random actions predicted to have very low reward (well below threshold), so they can't enter. But honest-but-weak nodes performing slightly below average can enter.
- Key insight: doing work well enough to be predicted as slightly below average IS being a real node

### 1.9 The Inductive Enforcement Argument

- Block at time T+k evaluates and assigns rewards/punishments for transactions at time T
- Block at T+2k enforces rules for block at T+k, and so on
- Inductive argument: IF blocks at T+n+k satisfy property X, THEN incentives ensure block at T+n also satisfies property X
- "Inducting from infinity" — the chain's correctness is a fixed point
- Must ensure this is the attracting Schelling point at T=0
- **Decomposition of robustness:**
  - Censorship resistance: holds by voters maximizing expected reward
  - Node quality: prediction market filters incompetent/malicious nodes
  - Correctness: verification + data availability ensures outcomes computed correctly
  - On-chain mechanism manipulation: handled by specific mechanism's incentive design
  - Voting manipulation: handled by cost of collusion from low entry threshold
- Each component has its own Schelling point argument; composition works because components are sufficiently independent

---

## Part II: Recursive Decision Markets — Core Resource Allocation

### 2.1 Overview

- Self-improving resource allocation combining prediction markets, futarchy, and novel accounting structures
- Firms are evaluated via prediction markets; capital allocated based on predicted performance
- The market itself selects which firms participate (including selecting which prediction market participants participate, recursively)

### 2.2 Normalized Prediction Markets

- [Detail the normalization mechanism]

### 2.3 Futarchy Integration

- [Detail how prediction market outputs drive resource allocation decisions]

### 2.4 Automatic Interest Rates

- Replaces central bank monetary policy
- Interest rates emerge from recursive decision market dynamics
- [Detail mechanism]

### 2.5 Self-Improvement via Recursion

- The mechanism selects its own participants
- New firms can enter; underperforming firms exit
- The market for evaluating firms is itself evaluated by a meta-market
- [Detail recursive structure and convergence argument]

---

## Part III: Crime Futarchy — The Enforcement Layer

### 3.1 Core Mechanism

- Agents commit money to smart contracts that burn under specified conditions
- Burned money encodes "disutility function" (e.g. "if I get robbed, burn X")
- Futarchy's objective: minimize total money burnt
- Futarchy automatically steers toward outcomes minimizing total disutility

### 3.2 Deterrence Tokens — The Enforcement Primitive

- Crime futarchy can burn 1 dollar to receive X "deterrence tokens"
- 1 deterrence token = the power to delete 1 coin from any account (person or firm)
- This is the primary enforcement mechanism: economic punishment via direct account deduction
- The exchange rate (burn-to-deterrence ratio X) is a key parameter [set by recursive prediction market?]
- Crime futarchy can also hire soldiers, buy weapons, etc. — but the deterrence token is the distinguishing feature that separates it from any other firm
- The futarchy decides how to deploy deterrence tokens to minimize total money burnt across all commitments

### 3.3 Commitment Races and Coasian Resolution

- If burning money is the best deterrence, all actors burn → futarchy minimizes total burns
- Burnt money redistributed as UBI → no net deadweight loss from deterrence
- Competing burn commitments (environment futarchy vs. business) resolved by relative willingness to burn
- Endogenous "pricing" of externalities without requiring regulator to calculate optimal Pigouvian tax
- All contracts run through crime futarchy with externality accounting automatically baked in (if A's commitment to B harms C, futarchy won't enforce it)

### 3.4 Legibility and Bureaucratic Override

- Commitments are on-chain → legible to any oversight mechanism
- A bureaucracy (recursive prediction market) can easily read commitments and cancel/override
- Much easier than overriding covert threats or implicit social pressure
- System degrades gracefully: crime futarchy handles routine enforcement, recursive prediction market handles exceptions

### 3.5 Replacing Government Functions

- Law enforcement: crime futarchy deters crime via economic commitment
- Courts: contract disputes resolved by futarchy minimizing total burns
- Contract law: contracts enforced through burn commitments; externalities automatically accounted for
- Domain-specific regulation: domain futarchies (environment, safety, etc.) place burn commitments within crime futarchy

### 3.6 Domain Futarchies as a Pattern

- Environment futarchy maximizes environmental metric → places burns on pollution detection
- Crime futarchy weighs environmental burns against all other commitments
- Budget allocation to domain futarchies determines relative societal priorities
- Budget allocation itself decided by recursive prediction market (see Part VI)

---

## Part IV: Public Goods Funding — Counterfactual Impact Markets

### 4.1 Core Mechanism

- Conditional counterfactual market: "If I commit to invent technology X, what would stock price of firm Y be?"
- For selected firms: compute difference between counterfactual market revenue and original market revenue
- If total difference is large enough → execute counterfactual market, inventor receives the difference
- Original shareholders receive what they would have received in original market (held harmless)

### 4.2 Incentive Compatibility

- Inventor captures counterfactual impact (difference in market value attributable to their contribution)
- Investor attempting to inflate original market price bears the cost themselves
- Inflating "stock price without technology X" doesn't benefit investor but harms inventor
- Inventor can use crime futarchy to prevent this manipulation

### 4.3 Consumer Public Goods via Dominant Assurance Contracts

- Expected to handle consumer-facing public goods
- Open question: why haven't DACs been adopted more widely?
- Possible unlock: integration with recursive decision market interest rates allows commitment to DAC through subaccount where capital still compounds (vs. locking in a vault)
- Infrastructure hypothesis: DAC adoption bottleneck may be creation friction, not capital opportunity cost

---

## Part V: Taxation Mechanism — Pareto-Optimal Revenue & Efficiency

### 5.1 Baseline: Bounded Tax Firms

- Each person assigned a "baseline" tax firm
- Tax firm operates via bounded smart contract (can only use mundane instruments: tax rates, brackets, etc.)
- Bounded = cannot use crime futarchy commitments to force labor
- Tax firm reward = total tax revenue − c × log(disutility cost to person)
- Parameter c tunes the revenue-efficiency tradeoff
- Higher c → lower revenue, lower deadweight loss (and vice versa)

### 5.2 Pareto Improvement via Unbounded Tax Firms

- Unbounded tax firms (with full crime futarchy access) bid in auction for right to be considered by person
- Largest bid is burnt (truthful signal of expected additional extractable revenue)
- Person must prefer new arrangement (veto power)
- Pareto improvement: person works more (better incentives), tax revenue increases, person prefers it
- Tax policies designed to be simple enough for person to evaluate and prefer
- No need for planner to know distribution of types — tax firm discovers optimal policy for each individual

### 5.3 The Parameter c

- c determines baseline tradeoff point
- Pareto improvement pushes from baseline toward the Pareto frontier
- c is set by recursive prediction market (meta-governance)

### 5.4 Deployment Considerations

- Last mechanism to deploy (requires system dominance — no one voluntarily opts into taxation)
- Only viable after entire system is already the dominant coordination infrastructure

---

## Part VI: Recursive Prediction Market — Meta-Governance & Long Reflection

*Note: This is not a separate invention. It is a recursive decision market (Part II) where the "object-level firms" are replaced by prediction market participants performing long reflection. The recursive decision market is the core invention; this is an application of it.*

### 6.1 Core Mechanism

- Prediction market at time T predicts the predictions of prediction market at T+k
- "Predict the long-run stable prediction" = formalized long reflection
- Participants are investment firms selected via the same recursive decision market structure (firms predicted to perform well are selected, underperformers exit)
- The long reflection idea has precedent in existing literature; the contribution here is implementing it via the recursive decision market framework

### 6.2 Collusion Resistance

- Collusion can be reported; recursive prediction market decides punishment/reward for reporting
- Even firms susceptible to collusion are incentivized to stake on non-colluding firms (collusion leads to punishment)
- Reflectively stable: the combination of punishment + recursive selection filters out collusion-susceptible firms

### 6.3 Scope of Meta-Governance (Residual Governance)

- Sets parameters for all other mechanisms (e.g. c in taxation, budgets for domain futarchies)
- Decides when to override crime futarchy
- Handles value questions: relative weighting of societal objectives
- Handles edge cases and exceptions
- **Key claim: residual governance scope is much smaller than current government**
  - Crime futarchy absorbs law enforcement, courts, contract law
  - Recursive decision markets absorb central banking (monetary policy, interest rates)
  - Taxation mechanism absorbs tax collection (IRS)
  - Public goods funding absorbs grant agencies

### 6.4 Initial Seeding

- Must be seeded with firms that have converged on a Schelling point of "good values"
- This is the irreducible non-mechanical component (the "constitutional moment")
- Analogous to: every government requires some initial value commitment
- Difference from current systems: current governments re-approximate long reflection at every decision (every law, court case, regulatory ruling); this system only needs the seed, then recursive structure refines

---

## Part VII: System Properties & Cross-Cutting Themes

### 7.1 The Three Irreducible Components

1. A Schelling point on values (the initial seed of the recursive prediction market)
2. A Schelling point on the computational substrate (the blockchain)
3. Mechanism design for everything in between

### 7.2 Layered Enforcement Architecture

- **Layer 0:** Blockchain substrate — enforces computational correctness
- **Layer 1:** Crime futarchy — enforces real-world outcomes via economic commitment
- **Layer 1.5:** Domain futarchies — encode domain-specific objectives as burn commitments
- **Layer 2:** Specific mechanisms — taxation, public goods funding, recursive decision markets
- **Layer 3:** Recursive prediction market — meta-governance, parameter tuning, overrides

### 7.3 Coasian Externality Resolution

- All externalities mediated through burn commitments in crime futarchy
- No need for centralized externality pricing
- Relative burn willingness determines endogenous prices
- UBI redistribution of burned money eliminates deadweight loss

### 7.4 The Inductive/Fixed-Point Structure

- Present throughout: blockchain consensus, crime futarchy enforcement, recursive prediction market
- Each component works because future instances enforce current instances
- Structural analogy to fiat money, folk theorem in repeated games, constitutional self-enforcement
- Vulnerability: correlated belief shocks can unravel the induction (but this applies to all institutions including fiat money and existing governments)

---

## Part VIII: Additional Design Ideas & Extensions

### 8.1 Event-Driven Hooks

- "If condition X is satisfied, execute this transaction; I pay Y to whoever executes it"
- Block producers see global state during execution → naturally insert triggered transactions
- Event-driven system emerges from incentives without explicit event bus infrastructure
- Enables cascading responses to state changes in globally consistent order
- Open question: bounding hook propagation depth (gas-like cost? worst-case commitment?)

### 8.2 The Entire Internet on Blockchain

- Atomic composability allows freezing global state for decisions depending on world state
- Epistemological puzzle: we can't easily imagine applications because we've never had this capability (cf. imagining internet applications in 1970)
- Possible direction: conditional preferences that reference global state (housing + job + partner decisions resolved simultaneously)
- Open question: is "space-like separation" a feature (preventing analysis paralysis) or a constraint we should overcome?

### 8.3 Consumer Public Goods & Dominant Assurance Contracts

- Integration with automatic interest rates (capital compounds even while committed to DAC)
- Infrastructure for frictionless DAC creation as potential unlock

---

## Appendix: Key Theoretical Arguments to Formalize

- [ ] The inductive enforcement argument for blockchain consensus (fixed-point existence, uniqueness, stability)
- [ ] Anti-collusion cost recursion for node selection (closed-form collusion cost as function of stake and node count)
- [ ] Exponential coverage guarantee from adversarial sampling (p^n argument, optimal n)
- [ ] Incentive compatibility of the tricking mechanism (equilibrium characterization)
- [ ] Crime futarchy as Coasian resolution (conditions under which burn-minimization yields efficient outcomes)
- [ ] Commitment race resolution via mutual burning (equivalence to social welfare maximization under what conditions?)
- [ ] Pareto improvement existence in taxation mechanism (when does an unbounded tax firm strictly improve on bounded baseline?)
- [ ] Recursive prediction market convergence (under what conditions does "predict T+k's prediction" converge to stable values?)
- [ ] Composition of mechanisms (do the interlocking incentives produce a unique equilibrium? Multiple equilibria? Which are stable?)
