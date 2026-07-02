# Open Problem: Stochastic → Deterministic Natural Latents

---

## 1. Setup and Definitions

Let $X = (X_1, \ldots, X_k)$ be a collection of jointly distributed discrete random variables. A **latent variable** $\Lambda$ is any random variable jointly distributed with $X$.

**Definition 1 (Natural Latent).** A latent variable $\Lambda$ is a **natural latent** over $X$ if it satisfies a *mediation condition* and a *redundancy condition*, defined below in both exact and approximate forms.

---

### 1.1 The Mediation Condition

$\Lambda$ mediates between the observables if knowing $\Lambda$ renders $X_1, \ldots, X_k$ conditionally independent. In the exact case:

$P(X \mid \Lambda = \lambda) \;=\; \prod_{i=1}^k P(X_i \mid \Lambda = \lambda) \quad \text{for all } \lambda$

The degree to which this condition fails is measured by the **conditional total correlation**:

$\mathrm{Med}(\Lambda) \;:=\; \sum_{i=1}^k H(X_i \mid \Lambda) \;-\; H(X_1, \ldots, X_k \mid \Lambda)$

By subadditivity of entropy, $\mathrm{Med}(\Lambda) \geq 0$, with equality if and only if exact mediation holds.

**Approximate mediation condition:** $\mathrm{Med}(\Lambda) \leq \varepsilon$.

---

### 1.2 The Redundancy Condition

Write $\overline{X}_i = (X_j)_{j \neq i}$. There are two variants.

**Stochastic redundancy.** For each $i$, $\overline{X}_i$ provides no information about $\Lambda$ beyond what $X_i$ already provides:

$\mathrm{Red}^{\mathrm{sto}}_i(\Lambda) \;:=\; I(\Lambda;\, \overline{X}_i \mid X_i) \;\leq\; \varepsilon$

**Deterministic redundancy.** For each $i$, $\Lambda$ is approximately a deterministic function of $X_i$:

$\mathrm{Red}^{\mathrm{det}}_i(\Lambda) \;:=\; H(\Lambda \mid X_i) \;\leq\; \varepsilon$

Since $I(\Lambda; \overline{X}_i \mid X_i) = H(\Lambda \mid X_i) - H(\Lambda \mid X_i, \overline{X}_i) \leq H(\Lambda \mid X_i)$, the deterministic condition implies the stochastic condition. Hence every deterministic natural latent is also a stochastic natural latent.

**Definition 2.** $\Lambda$ is a **stochastic natural latent with error** $\varepsilon$ if $\mathrm{Med}(\Lambda) \leq \varepsilon$ and $\mathrm{Red}^{\mathrm{sto}}_i(\Lambda) \leq \varepsilon$ for all $i$.

**Definition 3.** $\Lambda$ is a **deterministic natural latent with error** $\varepsilon$ if $\mathrm{Med}(\Lambda) \leq \varepsilon$ and $\mathrm{Red}^{\mathrm{det}}_i(\Lambda) \leq \varepsilon$ for all $i$.

---

## 2. Rewriting the Errors

We show that all error terms reduce to optimising a single quantity, $\sum_i I(X_i; \Lambda)$, subject to a budget on $I(X; \Lambda)$ or $H(\Lambda)$ respectively.

---

### 2.1 Stochastic Redundancy Error

By the chain rule of mutual information:

$I(X;\, \Lambda) \;=\; I(X_i;\, \Lambda) \;+\; I(\overline{X}_i;\, \Lambda \mid X_i)$

Rearranging:

$\mathrm{Red}^{\mathrm{sto}}_i(\Lambda) \;=\; I(\overline{X}_i;\, \Lambda \mid X_i) \;=\; I(X;\, \Lambda) \;-\; I(X_i;\, \Lambda)$

Thus at fixed $I(X; \Lambda) = c$, minimising $\mathrm{Red}^{\mathrm{sto}}_i(\Lambda)$ is equivalent to maximising $I(X_i; \Lambda)$.

**Entropy budget (stochastic case).** Since $I(X_i; \Lambda) \leq H(X_i)$, we have:

$I(X;\, \Lambda) \;=\; I(X_i;\, \Lambda) \;+\; I(\overline{X}_i;\, \Lambda \mid X_i) \;\leq\; H(X_i) \;+\; \varepsilon$

Taking the tightest bound over all $i$:

$I(X;\, \Lambda) \;\leq\; c \;:=\; \min_i H(X_i) \;+\; \varepsilon$

Given a fixed joint distribution $P(X)$ and a fixed error tolerance $\varepsilon$, the bound $c$ is a known constant.

---

### 2.2 Mediation Error

Using $H(Y \mid Z) = H(Y) - I(Y; Z)$:

$\mathrm{Med}(\Lambda) \;=\; \sum_i H(X_i \mid \Lambda) \;-\; H(X \mid \Lambda)$

$=\; \sum_i \bigl(H(X_i) - I(X_i;\, \Lambda)\bigr) \;-\; \bigl(H(X) - I(X;\, \Lambda)\bigr)$

$=\; \Bigl(\sum_i H(X_i) \;-\; H(X)\Bigr) \;-\; \sum_i I(X_i;\, \Lambda) \;+\; I(X;\, \Lambda)$

The first term $\sum_i H(X_i) - H(X)$ is a constant that depends only on $P(X)$, not on $\Lambda$. Therefore, at fixed $I(X; \Lambda) = c$, minimising $\mathrm{Med}(\Lambda)$ is equivalent to maximising $\sum_i I(X_i; \Lambda)$.

---

### 2.3 Deterministic Redundancy Error

For a deterministic natural latent, $H(\Lambda \mid X) \leq \varepsilon$, so $H(\Lambda) \approx I(X; \Lambda)$. More precisely:

$H(\Lambda \mid X_i) \;=\; H(\Lambda) \;-\; I(\Lambda;\, X_i)$

so at fixed $H(\Lambda)$, minimising $H(\Lambda \mid X_i)$ is equivalent to maximising $I(X_i; \Lambda)$.

**Entropy budget (deterministic case).** The condition $H(\Lambda \mid X_i) \leq \varepsilon$ gives:

$H(\Lambda) \;=\; H(\Lambda \mid X_i) \;+\; I(\Lambda;\, X_i) \;\leq\; \varepsilon \;+\; H(X_i)$

Taking the tightest bound over all $i$:

$H(\Lambda) \;\leq\; \min_i H(X_i) \;+\; \varepsilon \;=\; c$

This is the same constant $c$ as in the stochastic case.

---

### 2.4 Summary

In both the stochastic and deterministic settings, all error terms are simultaneously minimised by maximising $\sum_i I(X_i; \Lambda)$, subject to an upper bound of $c = \min_i H(X_i) + \varepsilon$ on the entropy parameter ($I(X;\Lambda)$ in the stochastic case, $H(\Lambda)$ in the deterministic case). Varying $c$ traces out a Pareto frontier: larger $c$ reduces mediation error but increases redundancy errors, and smaller $c$ does the reverse.

---

## 3. Geometric Reformulation

---

### 3.1 Mixture Decompositions

Fix a discrete setting in which each $X_i$ takes $n_i$ values. The joint distribution $P(X)$ is a point in the probability simplex $\Delta^{\prod_i n_i - 1}$.

Any latent variable $\Lambda$ induces a **mixture decomposition** of $P(X)$:

$P(X) \;=\; \sum_\lambda P(\Lambda = \lambda) \cdot P(X \mid \Lambda = \lambda)$

Each conditional distribution $P(X \mid \Lambda = \lambda)$ is an **atom**: a point in $\Delta^{\prod_i n_i - 1}$. The distribution $P(\Lambda)$ gives the **mixing weights**. Recovering $P(X)$ requires that the weighted sum of atoms equals $P(X)$.

The mixing entropy $H(\Lambda)$ measures how spread the weights are across atoms. The mutual information $I(X; \Lambda)$ measures how much the atoms differ from one another: $I(X; \Lambda) = 0$ iff all atoms are identical and equal to $P(X)$, and $I(X; \Lambda) = H(X)$ iff each atom is a point mass.

---

### 3.2 Product-Form Atoms and the Product Locus

The exact mediation condition $X_1 \perp \cdots \perp X_k \mid \Lambda$ requires each atom to be a product of its marginals:

$P(X \mid \Lambda = \lambda) \;=\; \prod_{i=1}^k P(X_i \mid \Lambda = \lambda)$

Define the **product locus** $\mathcal{P} \subset \Delta^{\prod_i n_i - 1}$ as the set of all product distributions over $(X_1, \ldots, X_k)$. Concretely, a distribution $p$ over joint outcomes $(x_1, \ldots, x_k)$ belongs to $\mathcal{P}$ if and only if there exist marginal distributions $q_i \in \Delta^{n_i - 1}$ for each $i$ such that:

$p(X_1 = x_1, \ldots, X_k = x_k) \;=\; q_1(x_1) \cdot q_2(x_2) \cdots q_k(x_k) \quad \text{for all } (x_1, \ldots, x_k)$

That is, $p$ assigns probability to each joint outcome equal to the product of the marginal probabilities of its components. Equivalently:

$\mathcal{P} \;:=\; \Bigl\{\, q_1 \otimes q_2 \otimes \cdots \otimes q_k \;\Big|\; q_i \in \Delta^{n_i - 1} \text{ for each } i \,\Bigr\}$

where $q_1 \otimes \cdots \otimes q_k$ denotes the product measure. Each point in $\mathcal{P}$ is fully specified by the $k$ marginals $(q_1, \ldots, q_k)$, so $\mathcal{P}$ has dimension at most $\sum_i (n_i - 1)$, compared to $\prod_i n_i - 1$ for the full simplex.

A latent $\Lambda$ satisfying exact mediation is one whose atoms all lie in $\mathcal{P}$, and whose marginal distribution $P(X)$ is a convex combination of points in $\mathcal{P}$:

$P(X) \;=\; \sum_\lambda P(\Lambda = \lambda) \cdot p_\lambda, \quad p_\lambda \in \mathcal{P}$

The set of distributions $P(X)$ reachable in this way is the **convex hull** $\mathrm{conv}(\mathcal{P})$. By Caratheodory's theorem, any point in $\mathrm{conv}(\mathcal{P})$ can be expressed as a convex combination of at most $\dim(\mathcal{P}) + 1 = \sum_i(n_i - 1) + 1$ points in $\mathcal{P}$.

---

### 3.3 The Entropy Constraint

Fixing $I(X; \Lambda) = c$ is equivalent to fixing:

$H(X \mid \Lambda) \;=\; \sum_\lambda P(\Lambda = \lambda) \cdot H(X \mid \Lambda = \lambda) \;=\; H(X) - c$

This constrains the weighted average entropy of the atoms. The mixing weights and the number of atoms are otherwise unconstrained for stochastic natural latents, subject to the mixture recovering $P(X)$.

---

## 4. The Core Comparison

Given a joint distribution $P(X)$ and a budget $c = \min_i H(X_i) + \varepsilon$ (fixed by $P(X)$ and $\varepsilon$), the stochastic and deterministic natural latent problems correspond to the following two optimisation problems.

---

**Stochastic optimisation problem.**

$F_{\mathrm{sto}}(c) \;:=\; \sup_{\Lambda} \;\sum_i I(X_i;\, \Lambda)$

subject to:

(i) Each atom $P(X \mid \Lambda = \lambda)$ lies in the product locus $\mathcal{P}$.

(ii) $H(X \mid \Lambda) = H(X) - c$.

(iii) $H(\Lambda)$ is unconstrained.

---

**Deterministic optimisation problem.**

$F_{\mathrm{det}}(c) \;:=\; \sup_{\Lambda} \;\sum_i I(X_i;\, \Lambda)$

subject to:

(i) Each atom $P(X \mid \Lambda = \lambda)$ is unconstrained in $\Delta^{\prod_i n_i - 1}$.

(ii) $H(X \mid \Lambda) = H(X) - c$.

(iii) $H(\Lambda) \leq c$.

---

In the stochastic problem, the atoms are constrained to $\mathcal{P}$ but the number of atoms and their weights are free. In the deterministic problem, the entropy of the mixing weights is bounded by $c$, but the atoms may be any point in the full simplex.

**Why product-form atoms are optimal per atom.** For any fixed atom $p = P(X \mid \Lambda = \lambda)$, the contribution of that atom to $\sum_i I(X_i; \Lambda)$ is maximised when $p \in \mathcal{P}$. To see this, write the per-atom conditional entropy as $H(X \mid \Lambda = \lambda)$ and its marginals as $H(X_i \mid \Lambda = \lambda)$. By subadditivity of entropy:

$\sum_i H(X_i \mid \Lambda = \lambda) \;\geq\; H(X \mid \Lambda = \lambda)$

with equality if and only if $p \in \mathcal{P}$. Therefore, for a fixed $H(X|\Lambda = \lambda)$, the per-atom contribution to $\sum_i I(X_i; \Lambda)$ is maximised by product-form atoms.

**Why the deterministic problem allows unconstrained atoms.** Although product-form atoms are pointwise optimal, for a given joint distribution $P(X)$ it may not be possible to simultaneously satisfy the recovery constraint $\sum_\lambda P(\Lambda=\lambda) \cdot p_\lambda = P(X)$ and the average entropy constraint $H(X)\leq c$ using only atoms from $\mathcal{P}$. That is, $P(X)$ may not lie in the subset of $\mathrm{conv}(\mathcal{P})$ reachable under the entropy constraint with $H(\Lambda) \leq c$. Allowing atoms from the full simplex relaxes the recovery constraint, making it feasible for a broader class of distributions $P(X)$.

---

## 5. The Open Problem

**Conjecture (Wentworth–Lorell).** If a stochastic natural latent with error $\varepsilon$ exists over $X$, then a deterministic natural latent with error $O(\varepsilon)$ also exists over $X$.

In the reformulation above, this conjecture asks whether $F_{\mathrm{det}}(c) + O(\varepsilon)\geq F_{\mathrm{sto}}(c)$ for all $P(X)$ and $c$. The original proof contained an error in a supporting lemma (the resampling bound), and the conjecture is currently open.

The central question is whether there exists a distribution $P(X)$ such that:

$F_{\mathrm{sto}}(c) \;\gg\; F_{\mathrm{det}}(c)$

Since product-form atoms are pointwise optimal for $\sum_i I(X_i; \Lambda)$, the deterministic problem does not benefit from allowing unconstrained atoms in terms of the contribution per atom. The potential advantage of the stochastic problem over the deterministic problem is therefore the absence of the constraint $H(\Lambda) \leq c$ on the mixing weights: the stochastic problem may use arbitrarily many product-form atoms with arbitrary weights, as long as the recovery constraint and the average entropy constraint $H(X \mid \Lambda) = H(X) - c$ are satisfied. The question is whether this additional flexibility in the mixing weights can achieve significantly larger $\sum_i I(X_i; \Lambda)$ than any mixture of arbitrary atoms with $H(\Lambda) \leq c$.

A positive answer would constitute a counterexample to the Wentworth–Lorell conjecture: a distribution $P(X)$ that admits a stochastic natural latent with small error but no deterministic natural latent with comparably small error. A proof that $F_{\mathrm{sto}}(c) \leq F_{\mathrm{det}}(c)+O(\epsilon)$ for all $P(X)$ and $c$ would be progress towards resolving the conjecture affirmatively, without requiring the resampling argument.

---

## 6. A Constructive Reformulation of the Stochastic Case

The preceding framing starts from a given $P(X)$ and asks whether a natural latent with good errors exists. It is useful to also consider the problem in the reverse direction: constructing a pareto-optimal stochastic natural latent first, and then asking what joint distribution it defines.

Fix a lower bound $r \geq 0$ on the per-atom conditional entropy. Consider any collection of atoms $\{p_\lambda\}_{\lambda \in \mathcal{L}}$ with $p_\lambda \in \mathcal{P}$ and $H(X \mid \Lambda = \lambda) \geq r$ for each $\lambda$, together with any mixing weights $P(\Lambda)$. Define the resulting joint distribution by:

$P(X) \;:=\; \sum_{\lambda \in \mathcal{L}} P(\Lambda = \lambda) \cdot p_\lambda$

This construction yields a stochastic natural latent $\Lambda$ over $P(X)$ that is pareto-optimal by construction, for the following reasons.

First, $\mathrm{Med}(\Lambda) = 0$ exactly, since every atom $p_\lambda \in \mathcal{P}$ is a product distribution by assumption.

Second, the redundancy errors are minimised given the constraint $H(X \mid \Lambda = \lambda) \geq r$. As shown in Section 4, for a fixed per-atom conditional entropy $H(X \mid \Lambda = \lambda)$, the contribution to $\sum_i I(X_i; \Lambda)$ is maximised by product-form atoms. Since all atoms lie in $\mathcal{P}$, this maximum is achieved, and therefore $\mathrm{Red}^{\mathrm{sto}}_i(\Lambda) = I(X; \Lambda) - I(X_i; \Lambda)$ is minimised simultaneously for all $i$.

The resulting $P(X)$ is thus a joint distribution that admits a pareto-optimal stochastic natural latent with $\mathrm{Med}(\Lambda) = 0$ and minimal redundancy errors. The open problem then asks: given this $P(X)$ and the budget $c$ induced by $r$ and $\varepsilon$, does there exist a deterministic latent $\Lambda'$ with $H(\Lambda') \leq c$ that achieves a comparable value of $\sum_i I(X_i; \Lambda')$? That is, can the same quality of natural latent be recovered under the entropy constraint on the mixing weights that the deterministic case imposes?