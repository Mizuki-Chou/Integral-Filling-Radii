# Integral Filling Radii of Complex Projective Spaces

**Ruiqi Zhao — The University of Tokyo**

> **Research status:** Proposed complete computer-assisted proof — pending independent expert verification.

## Overview

This project proposes a complete solution to the integral filling-radius problem for standard complex projective spaces in every positive complex dimension.

The principal result reveals an arithmetic dependence of a classical Riemannian invariant on the largest prime-power divisor of the complex dimension, rather than on the dimension itself (for dimensions at least three).

The proposed proof combines projective geometry, characteristic classes, integral homology, extremal geometry, and Vietoris–Rips filtrations.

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

In particular, the proposed theorem gives

```math
\rho_5=\rho_{60},\qquad \rho_8=\rho_{840}.
```

It also gives $\rho_5>\rho_6$, so the integral filling radius is not monotone in the complex dimension.

## Stronger Integral Homology Result

The manuscript presents a stronger proposed theorem determining the exact order of the image of the fundamental class of every linear projective subspace

```math
\mathbb{CP}^k\subseteq\mathbb{CP}^n
```

throughout the open Kuratowski filtration, uniformly for $1\leq k\leq n$.

Let $U_t$ denote the open $t$-neighborhood of the Kuratowski embedding of $\mathbb{CP}^n$. Define $m_k^{(n)}(t)$ to be the nonnegative generator of the kernel of the homomorphism induced by inclusion

```math
\mathbb Z\cong H_{2k}(\mathbb{CP}^k;\mathbb Z)\longrightarrow H_{2k}(U_t;\mathbb Z).
```

For positive integers $k,d$, write

```math
G(k,d)=\frac{k}{\gcd(k,\mathrm{lcm}(1,\ldots,d))}.
```

For $s=2t>0$, the proposed integral order theorem is:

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

The fundamental class survives at the exact open filling radius. Its order is infinite for $n=1,2$, and is $p$ for $n\geq 3$ with $Q(n)=p^a$.

The filling-radius formula follows from this integral order theorem and the arithmetic identity

```math
\gcd_{1\leq i\leq d}\binom{k}{i}=\frac{k}{\gcd(k,\mathrm{lcm}(1,\ldots,d))}.
```

Here binomial coefficients with $i>k$ are taken to be zero.

## Mathematical Contributions

The proposed proof develops several interconnected mathematical mechanisms:

- An exact characteristic-period description of the integer relation ideal governing the image of the fundamental class.
- An oriented homotopy two-sphere structure associated with the uncharged faces of a signed configuration.
- A characteristic-class obstruction controlling the contribution of interacting geometric configurations.
- Sharp geometric thresholds for wheel configurations in complex projective spaces.
- A uniform geometric obstruction for arbitrary prime-power thresholds.
- An integral parity argument accounting for the additional two-primary obstruction.

Together, these mechanisms connect the geometry of projective configurations with the arithmetic structure of integral filling.

## Historical Background

The filling radius was introduced by Mikhail Gromov in 1983.

The problem of determining the filling radii of complex projective spaces was investigated by Mikhail Katz in his work on diameter-extremal configurations and homogeneous manifolds.

In particular, Katz's 1989 paper proposed a formula associated with regular polygonal pyramids. His subsequent work investigated the rational filling radius of complex projective spaces and additional obstructions arising with integral coefficients.

The formula proposed in this project selects the geometric threshold through the largest prime-power divisor of the complex dimension.

The precise originality boundary concerning certain first-stage integral relations in Katz's 1991 paper remains subject to further literature verification.

## Manuscript

**Integral Filling Radii of Complex Projective Spaces**

[Read the complete manuscript (PDF)](./Project_AM.pdf)

The current 112-page manuscript contains the principal theorem, mathematical arguments, detailed proof appendices, computational certificate specifications, reproducibility instructions, and historical references.

Further work is directed toward independent mathematical verification, conceptual reconstruction, and simplification of the proof.

## Computational Verification

The proposed proof contains computer-assisted components involving finite combinatorial verification and rigorous interval inequalities.

The manuscript documents the relevant computational assertions, mathematical reductions, verification procedures, and recorded results.

Verification of individual computational certificates does not by itself establish the correctness of the complete mathematical argument.

## Author Contributions and AI Assistance

The author identified the underlying arithmetic pattern in preliminary mathematical results and manually formulated the conjectured general formula. Throughout the investigation, the author determined the principal research objectives, formulated several major directions for the proof, and guided the overall research strategy.

Generative AI provided substantial assistance in developing the proposed proof along these research directions and conducting the associated computational verification.

AI assistance was also used for LaTeX typesetting, manuscript formatting, and production of the PDF document.

Independent expert verification of the complete mathematical argument remains pending.

## Research Status

**Proposed complete computer-assisted proof — pending independent expert verification.**

This repository documents the current research manuscript and its proposed mathematical results. It is intended to facilitate transparent academic discussion, independent verification, and further development.

The manuscript has not undergone formal peer review. Its mathematical conclusions remain provisional pending independent examination of the complete proof, including the mathematical reductions underlying its computational certificates.

Corrections and substantive improvements will be documented in subsequent versions.

Critical examination, counterexamples, and constructive mathematical feedback are welcome.

## Selected References

- M. Gromov, *Filling Riemannian Manifolds*, Journal of Differential Geometry, 18 (1983), 1–147.
- M. Katz, *Diameter-Extremal Subsets of Spheres*, Discrete & Computational Geometry, 4 (1989), 117–137.
- M. Katz, *The Rational Filling Radius of Complex Projective Space*, Topology and its Applications, 42 (1991), 201–215.
- S. Lim, F. Mémoli, and O. B. Okutan, *Vietoris–Rips Persistent Homology, Injective Metric Spaces, and the Filling Radius*, Algebraic & Geometric Topology, 24 (2024), 1019–1100.

## Citation

Ruiqi Zhao, *Integral Filling Radii of Complex Projective Spaces*, research manuscript, 2026.

## Author

**Ruiqi Zhao**

The University of Tokyo

ORCID: [0009-0003-7217-1319](https://orcid.org/0009-0003-7217-1319)

Contact: richard-zhao@g.ecc.u-tokyo.ac.jp
