# The Integral Filling Radius of Complex Projective Space

**Ruiqi Zhao** (The University of Tokyo) · **Zhiyuan Gan** (Tsinghua University) · **Sijin Yu** (Zhejiang University)

> **Research status:** Proposed complete non-computational proof (v1.0) — pending independent expert verification.

## Overview

This project proposes a complete solution to the integral filling-radius problem for standard complex projective spaces and their Riemannian products, together with a computation of the homology image of the Kuratowski embedding at every positive scale with arbitrary abelian coefficients and a description of its stable integral algebra under Segre multiplication.

The principal result reveals an arithmetic dependence of a classical Riemannian invariant on the largest prime-power divisor of the complex dimension (or of the greatest common divisor of the complex dimensions for a Riemannian product), rather than on the dimension itself.

The proposed proof combines projective geometry, characteristic classes, integral homology, divided power algebras, extremal spherical geometry, and Vietoris–Rips filtrations.

## Main Theorem

For $n\geq 2$, let

```math
Q(n)=\max_{p\mid n}p^{v_p(n)}
```

where $p$ ranges over prime divisors of $n$ and $v_p(n)$ is the exponent of $p$ in the prime factorization of $n$. For odd integers $j\geq 3$, define

```math
b_j=2\arccos\left(\frac{1}{2\cos(\pi/(2j))}\right).
```

Under the Fubini–Study normalization in which a complex projective line is isometric to the unit round two-sphere, write

```math
\rho_n=\mathrm{FillRad}_{\mathbb Z}(\mathbb{CP}^n).
```

The proposed formula is:

| Complex dimension | Integral filling radius |
| --- | --- |
| $n=1,2$ | $\rho_n=b_3/2$ |
| $n\geq 3$ | $\rho_n=b_{2Q(n)+1}/2$ |

Equivalently, for $n\geq 3$,

```math
\boxed{\rho_n=\arccos\left(\frac{1}{2\cos(\pi/(4Q(n)+2))}\right).}
```

For $n=1,2$,

```math
\rho_n=\frac12\arccos\left(-\frac13\right).
```

For a Riemannian product of complex projective spaces, the integral filling radius depends only on the greatest common divisor of their complex dimensions:

```math
\mathrm{FillRad}_{\mathbb Z}\!\left(\prod_{i=1}^{r}\mathbb{CP}^{n_i}\right)=\rho_{\gcd(n_1,\ldots,n_r)}.
```

In particular, the proposed theorem gives

```math
\rho_5=\rho_{60},\qquad \rho_8=\rho_{840},\qquad \rho_6=\rho_3<\rho_5,
```

so the integral filling radius is not monotone in the complex dimension, and a Riemannian product such as $\mathbb{CP}^3\times\mathbb{CP}^4$ has strictly smaller filling radius than either factor. Katz's upper bound $\rho_n\le b_{2n+1}/2$ is sharp for $n=1$ and for prime powers $n\ge 3$, and fails otherwise; since $Q(n)$ is unbounded, $\rho_n\to\pi/3$, excluding a uniform gap below $\mathrm{diam}/3$. Moreover, for $n=2^a 3^b\ge 3$, the filling radius with coefficients in any field is $b_3/2$, whereas the integral filling radius approaches $\pi/3$.

## Extension, Arbitrary Coefficients, and Stable Divided Power Image

The manuscript determines the cohomology extension criterion and the homology image of the Kuratowski embedding $i_t:X\to U_t(X)$ for $X=\prod_{i=1}^r \mathbb{CP}^{n_i}$ (with the Riemannian product metric) at every positive scale $s=2t$, with arbitrary abelian coefficients $C$ (Theorem 1.2).

For $b_N<s\le b_{N+2}$ with $N=2h+1$ odd, set $d=\max(2,h)$, $L_h=3\cdot 5\cdots N$, and $A=2L_h$. A cohomology class $F(H)\in H^*(X;C)$ extends over $U_t(X)$ if and only if

```math
F-F(0)\in A\cdot C[H],\qquad F(H+Z)-F(H)\equiv 0\pmod{(Z_1,\ldots,Z_r)^{d+1}}.
```

With coefficients in $C$, the kernel of $(i_t)_*$ is the direct sum over all multi-indices $K=(k_1,\ldots,k_r)$ with $|K|>0$ of $(m_K C + C[A])e_K$, where

```math
m_K=\frac{g_K}{\gcd(g_K,\mathrm{lcm}(1,\ldots,d))},\qquad g_K=\gcd\{k_i:k_i>0\}.
```

In the single-factor case $\mathbb{CP}^k\subseteq\mathbb{CP}^n$ over $\mathbb Z$, writing $G(k,d)=k/\gcd(k,\mathrm{lcm}(1,\ldots,d))$, the exact order $m_k^{(n)}(t)$ of $(i_t)_*[\mathbb{CP}^k]$ is:

| Scale | Value of $m_k^{(n)}(t)$ |
| --- | --- |
| $s\leq b_3$ | $0$ |
| $b_3<s\leq b_7$ | $G(k,2)$ |
| $b_{2d+1}<s\leq b_{2d+3}$, where $d\geq 3$ | $G(k,d)$ |
| $s\geq 2\pi/3$ | $1$ |

Here:

- $m_k^{(n)}(t)=0$ indicates that the image has infinite order.
- $m_k^{(n)}(t)>1$ gives its exact finite, nonzero order.
- $m_k^{(n)}(t)=1$ indicates that the class vanishes.

The fundamental class survives at the exact open filling radius. Its order is infinite for $g=1,2$, and is $p$ for $g\geq 3$ with $Q(g)=p^a$. For intermediate product metrics, orders are governed by independent-set sizes in a graph (Theorem 3.5); for example, when $b_3<2t\le b_7$, the fundamental class of $\mathbb{CP}^3\times\mathbb{CP}^3$ has order $3$ under the Riemannian product metric but vanishes under the maximum metric.

The filling-radius formula follows from this integral order theorem and the arithmetic identity

```math
\gcd_{1\leq i\leq d}\binom{k}{i}=\frac{k}{\gcd(k,\mathrm{lcm}(1,\ldots,d))}.
```

Here binomial coefficients with $i>k$ are taken to be zero.

Stabilizing by linear inclusions and multiplying via coordinatewise Segre embeddings, the stable integral homology image in the range $b_N<s\le b_{N+2}$ is naturally identified with a quotient of the integral divided power algebra $\Gamma(L)$ on $L=\mathbb Z^r$ (Theorem 1.3):

```math
\frac{\Gamma(L)}{(\text{weights }1,\ldots,d)}\cong\mathbb Z\oplus\bigoplus_p \Gamma^+(L/pL)\langle q_p\rangle,\qquad q_p=\min\{p^a:p^a>d\}.
```

Any continuous map $f:X\to Y$ between finite standard Riemannian products induces a natural homomorphism on the homology images, depending in positive degrees only on $f_*$ on $H_2$ reduced modulo the respective primes.

## Mathematical Contributions

The proposed proof develops several interconnected mathematical mechanisms:

- An exact characteristic-period description of the integer relation ideal via divided differences of families of projective lines.
- A four-point phase obstruction and an oriented homotopy two-sphere structure associated with the uncharged faces of a signed configuration.
- A three-color combinatorial classification of charged configurations, root graphs, and integration over a coloring circle controlling the universal discriminant $P=u^2-4v$ (including the extra two-primary factor).
- Sharp geometric thresholds for wheels, Gram-determinant and six-bound quadratic forms for completable triangles, subdivision active-turn bounds ($(L-1)\Delta<\pi/3$), Cartan angular and phase-chord estimates for short nonwheels, and balanced-projection / two-circle chord bounds ($a+5n\delta/6$) excluding long nonwheels without computer assistance.
- Product-metric classification via graphs, non-existence of compatible persistence retractions across $b_7$ for $\mathbb{CP}^9$, and the stable divided power algebra description.

Together, these mechanisms connect the geometry of projective configurations with the arithmetic structure of integral filling.

## Historical Background

The filling radius was introduced by Mikhail Gromov in 1983.

The problem of determining the filling radii of complex projective spaces was investigated by Mikhail Katz in his work on diameter-extremal configurations, pyramids in $\mathbb{CP}^2$, and homogeneous manifolds.

In particular, Katz established $\rho_n\ge b_3/2$ (with equality for $n=1$), computed $\rho_2=b_3/2$ and the common rational filling radius $b_3/2$ for all $n$, announced the upper bound $\rho_n\le b_{2n+1}/2$ suggesting equality, and proved $\lambda_2/2\le\rho_3\le b_7/2$.

The formula proposed in this project selects the geometric threshold through the largest prime-power divisor of the complex dimension (or of $\gcd(n_1,\ldots,n_r)$ for Riemannian products).

## Manuscript

**The Integral Filling Radius of Complex Projective Space**

[Read the complete manuscript (PDF)](./Project_AM.pdf)

The current 70-page manuscript (v1.0, superseding v0.3.0 and earlier drafts preserved in the Git history) contains the three main theorems (Sections 1–3), the combinatorial and topological discriminant reduction (Sections 4–5), a completely self-contained, non-computational proof of the metric obstruction (Sections 6–9) with 16 explanatory figures, and 45 references.

Further work is directed toward independent mathematical verification and formal peer review.

## Self-Contained Non-Computational Proof

The proposed proof is completely self-contained and requires no computer-assisted interval arithmetic, external verification scripts, or numerical certificates: all metric bounds in Sections 6–9 are proved analytically.

Earlier computer-assisted drafts remain preserved in the Git history for transparency.

## Use of AI

Gemini 4 Neon and GPT 6 Astra were used in the early stages of the project. Starting from a list of candidate formulas suggested by R. Zhao, the authors used AI to search for counterexamples to each. When one candidate resisted disproof, they asked the AI to attempt a proof, which yielded a very long and largely computational argument. After carefully checking it, R. Zhao simplified the argument substantially—using several auxiliary results established as by-products of this process—to obtain a much shorter, entirely non-computational proof of the main result. Z. Gan also contributed mathematical insights and helped write up and verify parts of the proof. All code and associated formalizations were written by S. Yu, assisted by DeepSeek v4.1 Flash. The authors have verified all results, proofs, and text, and accept full responsibility for everything contained in this article.

## Research Status

**Proposed complete non-computational proof — pending independent expert verification.**

This repository documents the current research manuscript and its proposed mathematical results. It is intended to facilitate transparent academic discussion, independent verification, and further development.

The manuscript has not undergone formal peer review. Its mathematical conclusions remain provisional pending independent examination of the complete proof.

Corrections and substantive improvements will be documented in subsequent versions.

Critical examination, counterexamples, and constructive mathematical feedback are welcome.

## Selected References

- M. Gromov, *Filling Riemannian Manifolds*, Journal of Differential Geometry, 18 (1983), 1–147.
- M. Katz, *Diameter-Extremal Subsets of Spheres*, Discrete & Computational Geometry, 4 (1989), 117–137.
- M. Katz, *The Rational Filling Radius of Complex Projective Space*, Topology and its Applications, 42 (1991), 201–215.
- S. Lim, F. Mémoli, and O. B. Okutan, *Vietoris–Rips Persistent Homology, Injective Metric Spaces, and the Filling Radius*, Algebraic & Geometric Topology, 24 (2024), 1019–1100.

## Citation

Ruiqi Zhao, Zhiyuan Gan, and Sijin Yu, *The Integral Filling Radius of Complex Projective Space*, research manuscript, 2026.

## Authors

**Ruiqi Zhao** (Corresponding author) — College of Arts and Sciences, The University of Tokyo  
ORCID: [0009-0003-7217-1319](https://orcid.org/0009-0003-7217-1319) · Contact: richard-zhao@g.ecc.u-tokyo.ac.jp

**Zhiyuan Gan** — Department of Mathematical Sciences, Tsinghua University  
Contact: ganzy22@mails.tsinghua.edu.cn

**Sijin Yu** — Ocean College, Zhejiang University  
Contact: yusijin@zju.edu.cn
