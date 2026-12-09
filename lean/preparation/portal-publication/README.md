# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Bäumer et al.’s absolute-value penalty inequality for the triangle network

## Original statement

    Does every triangle-local joint distribution $p(a,b,c)$ with four possible outcomes per party satisfy Eq. (9) of Bäumer et al.?
    
    $$
    s_{111}(p)-0.475\,\Delta_1(p)\le 0.289.
    $$
    
    The authors proposed this bound approximately using numerical estimates from LHV-Net at $w^*\approx 0.678$ and $\delta_{w^*}\approx 0.069$. The question uses the printed constants $0.475$ and $0.289$ as exact decimals.

## Source or original work

    Elisa Bäumer, Victor Gitton, Tamás Kriváchy, Nicolas Gisin and Renato Renner, Exploring the Local Landscape in the Triangle Network, arXiv:2405.08939v1 (14 May 2024), DOI 10.48550/arXiv.2405.08939. arXiv:2405.08939v1, §IV.B, pp. 6–7, Eq. (9) on p. 7 and its description as a conjectured Bell inequality in Fig. 6.

## Definitions and assumptions

    Let $\Omega=\{1,2,3,4\}$ be the outcome set of each party. A joint distribution $p$ is triangle-local if there are jointly measurable conditional probability distributions $p_A(\cdot\mid\beta,\gamma)$, $p_B(\cdot\mid\gamma,\alpha)$ and $p_C(\cdot\mid\alpha,\beta)$ on $\Omega$ such that, for every $(a,b,c)\in\Omega^3$,
    
    $$
    p(a,b,c)=\int_{[0,1]^3}p_A(a\mid\beta,\gamma)\,p_B(b\mid\gamma,\alpha)\,p_C(c\mid\alpha,\beta)\,d\alpha\,d\beta\,d\gamma.
    $$
    
    The three sources $\alpha,\beta,\gamma$ are independent and uniform on $[0,1]$. Each conditional distribution has nonnegative entries summing to one for every pair of source values. Allow arbitrary triangle-local distributions, including asymmetric ones.
    
    Let $I_{111}, I_{112}, I_{123}$ consist of the ordered outcome triples with one, two and three distinct outcomes, respectively. Their cardinalities are $4$, $36$ and $24$. Define
    
    $$
    s_{111}(p)=\sum_{k\in\Omega}p(k,k,k),\qquad
    M_X(p)=\frac{1}{|I_X|}\sum_{(a,b,c)\in I_X}p(a,b,c),\qquad
    \Delta_1(p)=\sum_{X\in\{111,112,123\}}\ \sum_{(a,b,c)\in I_X}|M_X(p)-p(a,b,c)|.
    $$
    
    Thus $s_{111}(p)$ is the probability of three equal outcomes, and $\Delta_1(p)$ sums absolute deviations from the mean within each outcome type.
