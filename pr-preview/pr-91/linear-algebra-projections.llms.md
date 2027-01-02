# Projections

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-01 20:49:30 (PST)

# 1 Projection onto a column space

> **NOTE:**
>
> The [design matrix](https://morrison-lab.github.io/sds/correlation-regression.html#def-design-matrix) and the [hat matrix](https://morrison-lab.github.io/sds/correlation-regression.html#def-hat-matrix) of a regression model, with their examples and results, are in [Statistics for Data Science](https://morrison-lab.github.io/sds/correlation-regression.html#sec-hat-matrix). This page states the linear algebra they rely on, for a general [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{X}$.

> **NOTE:**
>
> **Theorem 1 (**${\mathbf{X}}^{\top}\mathbf{X}$ is invertible when $\mathbf{X}$ has full column rank) If $\mathbf{X}$ is an $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with [rank](linear-algebra-subspaces.llms.md#def-rank) $\operatorname{rank}(\mathbf{X}) = p$, then the $p \times p$ matrix ${\mathbf{X}}^{\top}\mathbf{X}$ is [invertible](linear-algebra-special-matrices.llms.md#def-invertible-matrix): its [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) exists and satisfies
>
> $${\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}\,\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{} = \mathbf{I}_p.
> \tag{1}$$

> **NOTE:**
>
> *Proof*. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}$ be a vector of length $p$ with ${\mathbf{X}}^{\top}\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Then
>
> $$\begin{aligned}
> 0
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}^{\top}\,{\mathbf{X}}^{\top}\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}
> && \text{(multiply } {\mathbf{X}}^{\top}\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\text{ on the left by } {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}^{\top} \text{)}
> \\
> &= {\mathopen{}\left(\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}\right)\mathclose{}}^{\top}\mathopen{}\left(\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}\right)\mathclose{}
> && \text{(transpose of a product)}
> \\
> &= \mathopen{}\left\lVert\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}\right\rVert\mathclose{}^2
> && \text{(definition of the Euclidean norm)}
> \end{aligned}$$
>
> so $\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Because $\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = c_1 (\text{column } 1) + \cdots + c_p (\text{column } p)$ and the columns of $\mathbf{X}$ are linearly independent, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. So the only solution of ${\mathbf{X}}^{\top}\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, which says that the columns of the square matrix ${\mathbf{X}}^{\top}\mathbf{X}$ are linearly independent, and a square matrix with linearly independent columns is invertible [\[1\]](#ref-banerjee2014linear), Corollary 5.7, p. 143.

> **NOTE:**
>
> **Example 1 (Inverting** ${\mathbf{X}}^{\top}\mathbf{X}$) For the rank-$2$ matrix $\mathbf{X}= \begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix}$ from [Example 2 in Subspaces and Rank](linear-algebra-subspaces.llms.md#exm-rank):
>
> $${\mathbf{X}}^{\top}\mathbf{X}= \begin{bmatrix} 3 & 6 \\ 6 & 14 \end{bmatrix},
> \qquad
> {\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1} = \frac{1}{6}\begin{bmatrix} 14 & -6 \\ -6 & 3 \end{bmatrix},$$
>
> and multiplying the two out gives $\mathbf{I}_2$.

> **NOTE:**
>
> **Definition 1 (Projection matrix onto a column space)**  
>
> For an $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{X}$ with [rank](linear-algebra-subspaces.llms.md#def-rank) $\operatorname{rank}(\mathbf{X}) = p$, the **projection matrix onto the column space** of $\mathbf{X}$ [\[2\]](#ref-wikipedia_projection_matrix) is the $n \times n$ matrix
>
> $$\underbrace{\mathbf{P}_{\mathbf{X}}}_{n \times n}
> \stackrel{\text{def}}{=}
> \underbrace{\mathbf{X}}_{n \times p}
> \underbrace{{\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}}_{p \times p}
> \underbrace{{\mathbf{X}}^{\top}}_{p \times n}.
> \tag{2}$$
>
> The [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) exists by [Theorem 1](#thm-gram-invertible).

> **NOTE:**
>
> **Example 2 (Projecting onto the span of a column of ones)**  
>
> Let $\mathbf{X}= \begin{bmatrix} 1 \\ 1 \end{bmatrix}$, a $2 \times 1$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with [rank](linear-algebra-subspaces.llms.md#def-rank) $1$. Then ${\mathbf{X}}^{\top}\mathbf{X}= 2$, so
>
> $$\begin{aligned}
> \mathbf{P}_{\mathbf{X}}
> &= \begin{bmatrix} 1 \\ 1 \end{bmatrix} \cdot\frac{1}{2} \cdot\begin{bmatrix} 1 & 1 \end{bmatrix}
> && \text{(}\href{#eq-column-space-projector}{\text{Equation~2}}\text{)}
> \\
> &= \begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}.
> && \text{(definition of matrix multiplication)}
> \end{aligned}
> \tag{3}$$
>
> For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (y_1, y_2)$, $\mathbf{P}_{\mathbf{X}}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (\bar{y}, \bar{y})$ with $\bar{y} = (y_1 + y_2)/2$: [multiplying](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) by $\mathbf{P}_{\mathbf{X}}$ replaces each entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ with the [mean](linear-algebra-vectors.llms.md#def-mean) of its entries.

> **NOTE:**
>
> **Theorem 2 (The projection matrix onto a column space is an orthogonal projection matrix)** If $\mathbf{X}$ is an $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with [rank](linear-algebra-subspaces.llms.md#def-rank) $\operatorname{rank}(\mathbf{X}) = p$, then the [projection matrix onto its column space](#def-column-space-projector), $\mathbf{P}_{\mathbf{X}}$, is an [orthogonal projection matrix](linear-algebra-special-matrices.llms.md#def-projection-matrix):
>
> $${\mathbf{P}_{\mathbf{X}}}^{\top} = \mathbf{P}_{\mathbf{X}}
> \quad \text{and} \quad
> \mathbf{P}_{\mathbf{X}}^2 = \mathbf{P}_{\mathbf{X}}.
> \tag{4}$$

> **NOTE:**
>
> *Proof*. We verify symmetry and idempotency. Both use that ${\mathbf{X}}^{\top}\mathbf{X}$ is symmetric,
>
> $$\begin{aligned}
> {\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{\top} &= {\mathbf{X}}^{\top}\,{\mathopen{}\left({\mathbf{X}}^{\top}\right)\mathclose{}}^{\top} \\
> &= {\mathbf{X}}^{\top}\mathbf{X}
> \end{aligned}
> \tag{5}$$
>
> ([Theorem 2 in Transposes of Sums and Products](linear-algebra-transposes.llms.md#thm-transpose-product)), so its inverse is symmetric too ([Corollary 1 in Special Matrices](linear-algebra-special-matrices.llms.md#cor-inverse-symmetric)).
>
> **Symmetry:** $$\begin{aligned}
> {\mathbf{P}_{\mathbf{X}}}^{\top}
> &= {\mathopen{}\left(\mathbf{X}{\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}{\mathbf{X}}^{\top}\right)\mathclose{}}^{\top}
> && \text{(}\href{#eq-column-space-projector}{\text{Equation~2}}\text{)}
> \\
> &= {({\mathbf{X}}^{\top})}^{\top} \cdot {\mathopen{}\left({\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}\right)\mathclose{}}^{\top} \cdot {\mathbf{X}}^{\top}
> && \text{(transpose of a product, twice)}
> \\
> &= \mathbf{X}\cdot {\mathopen{}\left({\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}\right)\mathclose{}}^{\top} \cdot {\mathbf{X}}^{\top}
> && \text{(transposing twice changes nothing)}
> \\
> &= \mathbf{X}\cdot {\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1} \cdot {\mathbf{X}}^{\top}
> && \text{(the inverse of a symmetric matrix is symmetric)}
> \\
> &= \mathbf{P}_{\mathbf{X}}
> && \text{(}\href{#eq-column-space-projector}{\text{Equation~2}}\text{)}
> \end{aligned} \tag{6}$$
>
> **Idempotency:** $$\begin{aligned}
> \mathbf{P}_{\mathbf{X}}^2
> &= \mathbf{X}{\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}{\mathbf{X}}^{\top} \cdot \mathbf{X}{\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}{\mathbf{X}}^{\top}
> && \text{(}\href{#eq-column-space-projector}{\text{Equation~2}}\text{)}
> \\
> &= \mathbf{X}{\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}({\mathbf{X}}^{\top}\mathbf{X}){\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}{\mathbf{X}}^{\top}
> && \text{(regroup; matrix multiplication is associative)}
> \\
> &= \mathbf{X}\,\mathbf{I}_p\,{\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}{\mathbf{X}}^{\top}
> && \text{(definition of the inverse)}
> \\
> &= \mathbf{X}{\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1}{\mathbf{X}}^{\top}
> && \text{(identity matrix)}
> \\
> &= \mathbf{P}_{\mathbf{X}}
> && \text{(}\href{#eq-column-space-projector}{\text{Equation~2}}\text{)}
> \end{aligned} \tag{7}$$

> **NOTE:**
>
> **Example 3 (The projection onto the span of a column of ones is an orthogonal projection matrix)**  
>
> For $\mathbf{P}_{\mathbf{X}} = \begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}$ from [Example 2](#exm-column-space-projector), ${\mathbf{P}_{\mathbf{X}}}^{\top} = \mathbf{P}_{\mathbf{X}}$, and
>
> $$\begin{aligned}
> \mathbf{P}_{\mathbf{X}}^2
> &= \begin{bmatrix} 0.5 \cdot 0.5 + 0.5 \cdot 0.5 & 0.5 \cdot 0.5 + 0.5 \cdot 0.5 \\ 0.5 \cdot 0.5 + 0.5 \cdot 0.5 & 0.5 \cdot 0.5 + 0.5 \cdot 0.5 \end{bmatrix}
> && \text{(definition of matrix multiplication)}
> \\
> &= \begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix}
> && \text{(multiply and add)}
> \\
> &= \mathbf{P}_{\mathbf{X}},
> \end{aligned}
> \tag{8}$$
>
> as [Theorem 2](#thm-column-space-projector) says.

# 2 Orthogonal projection onto a subspace

> **NOTE:**
>
> This section is adapted from the second half of Zhou [\[3\]](#ref-zhou2024orthproj), used under the MIT License (see the license text in [Section 3 in Subspaces and Rank](linear-algebra-subspaces.llms.md#sec-subspaces)). It connects the orthogonal projection matrices of [Definition 9 in Special Matrices](linear-algebra-special-matrices.llms.md#def-projection-matrix), defined by an algebraic property, to the geometric decomposition of [Theorem 4 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#thm-orthogonal-direct-sum).

> **NOTE:**
>
> **Definition 2 (Orthogonal projection onto a subspace)** Let $\mathcal{S}$ be a subspace of $\mathbb{R}^p$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$. By [Theorem 4 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#thm-orthogonal-direct-sum), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ for exactly one $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} \in \mathcal{S}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in \mathcal{S}^\perp$. The vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ is the **orthogonal projection** of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{S}$. It is the projection of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{S}$ along $\mathcal{S}^\perp$ ([Definition 4 in Sums and Direct Sums](linear-algebra-direct-sums.llms.md#def-projection)).

> **NOTE:**
>
> **Example 4 (Projecting onto a line in** $\mathbb{R}^3$) In [Example 5 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#exm-orthogonal-direct-sum), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = (3, 1, 2)$ splits as $(2, 2, 0) + (1, -1, 2)$, with $(2, 2, 0) \in \mathcal{S} = \operatorname{span}\mathopen{}\left\{(1, 1, 0)\right\}\mathclose{}$ and $(1, -1, 2) \in \mathcal{S}^\perp$. So the orthogonal projection of $(3, 1, 2)$ onto $\mathcal{S}$ is $(2, 2, 0)$. A vector already in $\mathcal{S}$, such as $(5, 5, 0)$, is its own projection, since $(5, 5, 0) = (5, 5, 0) + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\in \mathcal{S}^\perp$ ([Theorem 2 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#thm-orthogonal-complement-subspace), [Theorem 1 in Subspaces and Rank](linear-algebra-subspaces.llms.md#thm-subspace-zero)); a vector of $\mathcal{S}^\perp$, such as $(1, -1, 2)$, projects to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, since $(1, -1, 2) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}+ (1, -1, 2)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\in \mathcal{S}$ ([Theorem 1 in Subspaces and Rank](linear-algebra-subspaces.llms.md#thm-subspace-zero)).

> **NOTE:**
>
> **Example 5 (A split that is not the orthogonal one)** $(3, 1, 2) = (3, 3, 0) + (0, -2, 2)$ also writes $(3, 1, 2)$ as a vector of $\mathcal{S} = \operatorname{span}\mathopen{}\left\{(1, 1, 0)\right\}\mathclose{}$ plus a remainder, but $(1, 1, 0) \cdot (0, -2, 2) = -2 \ne 0$, so the remainder is not in $\mathcal{S}^\perp$, and $(3, 3, 0)$ is not the orthogonal projection of $(3, 1, 2)$ onto $\mathcal{S}$.

> **NOTE:**
>
> **Theorem 3 (The orthogonal projection is the closest point)** Let $\mathcal{S}$ be a subspace of $\mathbb{R}^p$, let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ be the orthogonal projection of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{S}$ ([Definition 2](#def-orthogonal-projection)). Then for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \in \mathcal{S}$,
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}\right\rVert\mathclose{} \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\right\rVert\mathclose{},$$
>
> with equality only when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$.

> **NOTE:**
>
> *Proof*. By [Definition 2](#def-orthogonal-projection), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} \in \mathcal{S}^\perp$. Both $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ are in $\mathcal{S}$, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + (-1)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \in \mathcal{S}$ ([Definition 5 in Subspaces and Rank](linear-algebra-subspaces.llms.md#def-subspace)), and therefore $(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}) \perp (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}})$ ([Definition 1 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#def-orthogonal-complement)). Then
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\right\rVert\mathclose{}^2
> &= \mathopen{}\left\lVert(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}) + (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}})\right\rVert\mathclose{}^2
> && \text{(add and subtract } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} \text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}\right\rVert\mathclose{}^2 + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\right\rVert\mathclose{}^2
> && \text{(Pythagorean theorem, }\href{linear-algebra-inner-products.html#thm-norm-sum-square}{\text{Theorem~2 in Inner Products and the Cauchy-Schwarz Inequality}}\text{)}
> \\
> &\ge \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}\right\rVert\mathclose{}^2,
> && \text{(} \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\right\rVert\mathclose{}^2 \ge 0 \text{, }\href{linear-algebra-inner-products.html#thm-norm-properties}{\text{Theorem~1 in Inner Products and the Cauchy-Schwarz Inequality}}\text{)}
> \end{aligned}$$
>
> with equality exactly when $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\right\rVert\mathclose{} = 0$, that is, when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ ([Theorem 1 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#thm-norm-properties), part 1). Taking nonnegative square roots preserves the inequality.

> **NOTE:**
>
> **Example 6 (No point of the line is closer)** In [Example 4](#exm-orthogonal-projection), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = (3, 1, 2)$ has projection $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = (2, 2, 0)$ onto $\mathcal{S} = \operatorname{span}\mathopen{}\left\{(1, 1, 0)\right\}\mathclose{}$, at distance $\mathopen{}\left\lVert(1, -1, 2)\right\rVert\mathclose{} = \sqrt{6}$. Another point of $\mathcal{S}$, such as $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (3, 3, 0)$, is farther:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\right\rVert\mathclose{} &= \mathopen{}\left\lVert(0, -2, 2)\right\rVert\mathclose{} \\
> &= \sqrt{8} \\
> &> \sqrt{6},
> \end{aligned}$$
>
> and the difference of squares is
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\right\rVert\mathclose{}^2 &= \mathopen{}\left\lVert(-1, -1, 0)\right\rVert\mathclose{}^2 \\
> &= 2 \\
> &= 8 - 6,
> \end{aligned}$$
>
> by the Pythagorean theorem ([Theorem 2 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#thm-norm-sum-square)), since $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} \in \mathcal{S}^\perp$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \in \mathcal{S}$.

> **NOTE:**
>
> **Theorem 4 (Projecting with an orthonormal basis)** Let $\mathcal{S}$ be a subspace of $\mathbb{R}^p$ with $\dim(\mathcal{S}) = r \ge 1$, and let $\mathbf{Q}$ be the $p \times r$ matrix whose columns $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_r$ are an orthonormal basis of $\mathcal{S}$ ([Definition 1 in Orthonormal Bases, Outer Products and Hilbert Spaces](linear-algebra-orthonormal-bases.llms.md#def-orthonormal-basis), [Corollary 1 in Orthonormal Bases, Outer Products and Hilbert Spaces](linear-algebra-orthonormal-bases.llms.md#cor-orthonormal-basis-exists)). Then for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$, $\mathbf{Q} {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is the orthogonal projection of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{S}$, and $\mathbf{Q} {\mathbf{Q}}^{\top}$ is an orthogonal projection matrix ([Definition 9 in Special Matrices](linear-algebra-special-matrices.llms.md#def-projection-matrix)).

> **NOTE:**
>
> *Proof*. ${\mathbf{Q}}^{\top} \mathbf{Q} = \mathbf{I}_r$. Write $q_{ki}$ for entry $k$ of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i$, which is entry $(k, i)$ of $\mathbf{Q}$. Then
>
> $$\begin{aligned}
> ({\mathbf{Q}}^{\top} \mathbf{Q})_{ij}
> &= \sum_{k=1}^{p} ({\mathbf{Q}}^{\top})_{ik}\, q_{kj}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matrix-mult}{\text{Definition~1 in Matrix Multiplication}}\text{)}
> \\
> &= \sum_{k=1}^{p} q_{ki}\, q_{kj}
> && \text{(}\href{linear-algebra-matrices.html#def-matrix-transpose}{\text{Definition~6 in Matrices}}\text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_i \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_j,
> && \text{(}\href{linear-algebra-vectors.html#def-dot-product}{\text{Definition~12 in Vectors}}\text{)}
> \end{aligned}$$
>
> which is $1$ if $i = j$ and $0$ otherwise ([Definition 11 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#def-orthonormal-vectors)), so ${\mathbf{Q}}^{\top} \mathbf{Q} = \mathbf{I}_r$ ([Definition 3 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix)).
>
> **The split.** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = \mathbf{Q} {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$. $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = \mathbf{Q}\,({\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$ ([Theorem 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-matmul-assoc)) is in $\mathcal{C}(\mathbf{Q})$ ([Definition 1 in Column Space and Null Space](linear-algebra-column-null-space.llms.md#def-column-space)), which is $\operatorname{span}\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_r\right\}\mathclose{} = \mathcal{S}$ ([Theorem 1 in Column Space and Null Space](linear-algebra-column-null-space.llms.md#thm-column-space-span)). For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$,
>
> $$\begin{aligned}
> {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
> &= {\mathbf{Q}}^{\top}\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{Q} {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> && \text{(substitute)}
> \\
> &= {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - {\mathbf{Q}}^{\top}\,(\mathbf{Q} {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> && \text{(}\href{linear-algebra-subspaces.html#thm-matvec-linear}{\text{Theorem~4 in Subspaces and Rank}}\text{, with coefficients } 1 \text{ and } -1 \text{)}
> \\
> &= {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - ({\mathbf{Q}}^{\top} \mathbf{Q})\,{\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-assoc}{\text{Theorem~1 in Matrix Multiplication}}\text{)}
> \\
> &= {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{I}_r\,{\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(} {\mathbf{Q}}^{\top} \mathbf{Q} = \mathbf{I}_r \text{, from the first part of the proof)}
> \\
> &= {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - {\mathbf{Q}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-identity}{\text{Theorem~4 in Matrix Multiplication}}\text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_r,
> && \text{(arithmetic)}
> \end{aligned}$$
>
> so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in \mathcal{N}({\mathbf{Q}}^{\top})$, and
>
> $$\begin{aligned}
> \mathcal{N}({\mathbf{Q}}^{\top}) &= \mathcal{C}(\mathbf{Q})^\perp \\
> &= \mathcal{S}^\perp
> \end{aligned}$$
>
> ([Theorem 3 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#thm-complement-null-space)). By the uniqueness in [Theorem 4 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#thm-orthogonal-direct-sum), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ is the orthogonal projection of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{S}$.
>
> $\mathbf{Q} {\mathbf{Q}}^{\top}$ is symmetric and idempotent.
>
> $$\begin{aligned}
> {(\mathbf{Q} {\mathbf{Q}}^{\top})}^{\top}
> &= {({\mathbf{Q}}^{\top})}^{\top}\,{\mathbf{Q}}^{\top}
> && \text{(}\href{linear-algebra-transposes.html#thm-transpose-product}{\text{Theorem~2 in Transposes of Sums and Products}}\text{)}
> \\
> &= \mathbf{Q} {\mathbf{Q}}^{\top},
> && \text{(transposing twice, }\href{linear-algebra-matrices.html#def-matrix-transpose}{\text{Definition~6 in Matrices}}\text{)}
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> (\mathbf{Q} {\mathbf{Q}}^{\top})(\mathbf{Q} {\mathbf{Q}}^{\top})
> &= \mathbf{Q}\,({\mathbf{Q}}^{\top} \mathbf{Q})\,{\mathbf{Q}}^{\top}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-assoc}{\text{Theorem~1 in Matrix Multiplication}}\text{)}
> \\
> &= \mathbf{Q}\,\mathbf{I}_r\,{\mathbf{Q}}^{\top}
> && \text{(} {\mathbf{Q}}^{\top} \mathbf{Q} = \mathbf{I}_r \text{, from the first part of the proof)}
> \\
> &= \mathbf{Q} {\mathbf{Q}}^{\top}.
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-identity}{\text{Theorem~4 in Matrix Multiplication}}\text{)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 7 (The orthogonal projection matrix onto a line)**  
>
> For $\mathcal{S} = \operatorname{span}\mathopen{}\left\{(1, 1, 0)\right\}\mathclose{}$, the single vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1 = \tfrac{1}{\sqrt{2}}\,(1, 1, 0)$ is an orthonormal basis: it spans $\mathcal{S}$, it is nonzero and so linearly independent, and
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1\right\rVert\mathclose{} &= \sqrt{\tfrac{1}{2} + \tfrac{1}{2} + 0} \\
> &= 1.
> \end{aligned}$$
>
> With $\mathbf{Q} = [\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1]$,
>
> $$\begin{aligned}
> \mathbf{Q} {\mathbf{Q}}^{\top}
> &= \tfrac{1}{2} \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix} \begin{bmatrix} 1 & 1 & 0 \end{bmatrix} \\
> &= \begin{bmatrix} \tfrac{1}{2} & \tfrac{1}{2} & 0 \\ \tfrac{1}{2} & \tfrac{1}{2} & 0 \\ 0 & 0 & 0 \end{bmatrix}.
> \end{aligned}$$
>
> Applied to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = (3, 1, 2)$, it gives $\mathopen{}\left(\tfrac{3 + 1}{2}, \tfrac{3 + 1}{2}, 0\right)\mathclose{} = (2, 2, 0)$, the projection found in [Example 4](#exm-orthogonal-projection).

> **NOTE:**
>
> **Theorem 5 (An orthogonal projection matrix projects orthogonally onto its column space, and is the only one that does)**  
>
> 1.  If $\mathbf{P}$ is a $p \times p$ orthogonal projection matrix ([Definition 9 in Special Matrices](linear-algebra-special-matrices.llms.md#def-projection-matrix)), then for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$, $\mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is the orthogonal projection of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{C}(\mathbf{P})$ ([Definition 2](#def-orthogonal-projection)).
> 2.  If $\mathbf{P}_1$ and $\mathbf{P}_2$ are $p \times p$ matrices such that, for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, both $\mathbf{P}_1 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and $\mathbf{P}_2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ are the orthogonal projection of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto the same subspace $\mathcal{S}$, then $\mathbf{P}_1 = \mathbf{P}_2$.
>
> In symbols, part 1 says that for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$,
>
> $$\mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathcal{C}(\mathbf{P})
> \quad \text{and} \quad
> \mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{} \perp \mathcal{C}(\mathbf{P})
> \tag{9}$$

> **NOTE:**
>
> *Proof*. **Part 1.** Write $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} + (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$. The first term is in $\mathcal{C}(\mathbf{P})$ ([Definition 1 in Column Space and Null Space](linear-algebra-column-null-space.llms.md#def-column-space)). For the second,
>
> $$\begin{aligned}
> \mathbf{P}\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> &= \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}\,(\mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> && \text{(}\href{linear-algebra-subspaces.html#thm-matvec-linear}{\text{Theorem~4 in Subspaces and Rank}}\text{, with coefficients } 1 \text{ and } -1 \text{)}
> \\
> &= \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - (\mathbf{P} \mathbf{P})\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-assoc}{\text{Theorem~1 in Matrix Multiplication}}\text{)}
> \\
> &= \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}^2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-special-matrices.html#def-matrix-power}{\text{Definition~2 in Special Matrices}}\text{)}
> \\
> &= \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(} \mathbf{P} \text{ is idempotent)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_p,
> && \text{(arithmetic)}
> \end{aligned}$$
>
> so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathcal{N}(\mathbf{P})$. Since $\mathbf{P} = {\mathbf{P}}^{\top}$,
>
> $$\begin{aligned}
> \mathcal{N}(\mathbf{P}) &= \mathcal{N}({\mathbf{P}}^{\top}) \\
> &= \mathcal{C}(\mathbf{P})^\perp
> \end{aligned}$$
>
> ([Theorem 3 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#thm-complement-null-space)). By the uniqueness in [Theorem 4 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#thm-orthogonal-direct-sum), $\mathbf{P} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is the orthogonal projection of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{C}(\mathbf{P})$.
>
> **Part 2.** The orthogonal projection of a vector onto $\mathcal{S}$ is unique ([Definition 2](#def-orthogonal-projection)), so $\mathbf{P}_1 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j = \mathbf{P}_2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$ for each indicator vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$ ([Definition 23 in Vectors](linear-algebra-vectors.llms.md#def-indicator-vector)). $\mathbf{P}_1 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$ is column $j$ of $\mathbf{P}_1$: by [Theorem 3 in Subspaces and Rank](linear-algebra-subspaces.llms.md#thm-matvec-columns) it is the combination of the columns of $\mathbf{P}_1$ with coefficients the entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$, which are $1$ in place $j$ and $0$ elsewhere ([Definition 23 in Vectors](linear-algebra-vectors.llms.md#def-indicator-vector)). Likewise for $\mathbf{P}_2$, so the two matrices have the same columns.

> **NOTE:**
>
> **Example 8 (Two routes to the same orthogonal projection matrix)**  
>
> The matrix $\mathbf{P} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ of [Example 14 in Special Matrices](linear-algebra-special-matrices.llms.md#exm-projection-matrix) is an orthogonal projection matrix, and its column space is $\operatorname{span}\mathopen{}\left\{(1, 0)\right\}\mathclose{}$, the horizontal axis. By part 1, $\mathbf{P}(v_1, v_2) = (v_1, 0)$ is the orthogonal projection onto that axis: the remainder $(0, v_2)$ is orthogonal to $(1, 0)$. The vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1 = (1, 0)$ has length $1$ and spans the axis, so it is an orthonormal basis of it, and with $\mathbf{B} = [\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1]$,
>
> $$\begin{aligned}
> \mathbf{B} {\mathbf{B}}^{\top} &= \begin{bmatrix} 1 \\ 0 \end{bmatrix} \begin{bmatrix} 1 & 0 \end{bmatrix} \\
> &= \mathbf{P},
> \end{aligned}$$
>
> as part 2 and [Theorem 4](#thm-projector-onb) require.
>
> The oblique projection $\mathbf{Q} = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ of the [oblique projection example](linear-algebra-special-matrices.llms.md#exm-oblique-projection-matrix) also [maps](https://morrison-lab.github.io/mcs/functions.html#def-function) every vector into the horizontal axis. It sends $(0, 1)$ to $(1, 0)$, but the remainder $(0, 1) - (1, 0) = (-1, 1)$ is not orthogonal to the axis, so $(1, 0)$ is not the orthogonal projection of $(0, 1)$ onto the axis, which is $\mathbf{P}(0, 1) = (0, 0)$.

> **NOTE:**
>
> **Theorem 6 (Multiplying by the projection matrix onto a column space gives the orthogonal projection onto that column space)** If $\mathbf{X}$ is an $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with [rank](linear-algebra-subspaces.llms.md#def-rank) $\operatorname{rank}(\mathbf{X}) = p$, and $\mathbf{Q}$ is an $n \times p$ matrix whose [columns](linear-algebra-matrices.llms.md#def-matrix-column) are an [orthonormal basis](linear-algebra-orthonormal-bases.llms.md#def-orthonormal-basis) of the [column space](linear-algebra-column-null-space.llms.md#def-column-space) $\mathcal{C}(\mathbf{X})$, then for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^n$, $\mathbf{P}_{\mathbf{X}} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is the [orthogonal projection](#def-orthogonal-projection) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{C}(\mathbf{X})$, and
>
> $$\mathbf{P}_{\mathbf{X}} = \mathbf{Q} {\mathbf{Q}}^{\top}.
> \tag{10}$$

> **NOTE:**
>
> *Proof*. $\mathbf{P}_{\mathbf{X}}$ is an [orthogonal projection matrix](#thm-column-space-projector), so $\mathbf{P}_{\mathbf{X}} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is [the orthogonal projection of](#thm-projection-matrix-projects) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{C}(\mathbf{P}_{\mathbf{X}})$ (part 1). It remains to show $\mathcal{C}(\mathbf{P}_{\mathbf{X}}) = \mathcal{C}(\mathbf{X})$.
>
> $\mathcal{C}(\mathbf{P}_{\mathbf{X}}) \subseteq \mathcal{C}(\mathbf{X})$. By [associativity](linear-algebra-matrix-multiplication.llms.md#thm-matmul-assoc), $\mathbf{P}_{\mathbf{X}} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} = \mathbf{X}\,\mathopen{}\left({\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1} {\mathbf{X}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right)\mathclose{}$, which is in $\mathcal{C}(\mathbf{X})$ ([Definition 1 in Column Space and Null Space](linear-algebra-column-null-space.llms.md#def-column-space)).
>
> $\mathcal{C}(\mathbf{X}) \subseteq \mathcal{C}(\mathbf{P}_{\mathbf{X}})$. First,
>
> $$\begin{aligned}
> \mathbf{P}_{\mathbf{X}} \mathbf{X}
> &= \mathbf{X}{\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1} {\mathbf{X}}^{\top} \mathbf{X}
> && \text{(}\href{#eq-column-space-projector}{\text{Equation~2}}\text{)}
> \\
> &= \mathbf{X}\,\mathopen{}\left({\mathopen{}\left({\mathbf{X}}^{\top}\mathbf{X}\right)\mathclose{}}^{-1} ({\mathbf{X}}^{\top}\mathbf{X})\right)\mathclose{}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-assoc}{\text{Theorem~1 in Matrix Multiplication}}\text{)}
> \\
> &= \mathbf{X}\,\mathbf{I}_p
> && \text{(}\href{linear-algebra-special-matrices.html#def-matrix-inverse}{\text{Definition~5 in Special Matrices}}\text{)}
> \\
> &= \mathbf{X}.
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-identity}{\text{Theorem~4 in Matrix Multiplication}}\text{)}
> \end{aligned}
> \tag{11}$$
>
> So for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \in \mathbb{R}^p$, $\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = (\mathbf{P}_{\mathbf{X}} \mathbf{X})\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$, since $\mathbf{P}_{\mathbf{X}} \mathbf{X}= \mathbf{X}$, and by [associativity](linear-algebra-matrix-multiplication.llms.md#thm-matmul-assoc), $(\mathbf{P}_{\mathbf{X}} \mathbf{X})\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \mathbf{P}_{\mathbf{X}}\,(\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}})$, which is in $\mathcal{C}(\mathbf{P}_{\mathbf{X}})$.
>
> $\mathcal{C}(\mathbf{X})$ has dimension $p \ge 1$ ([Theorem 1 in Rank-Nullity and Rank Factorization](linear-algebra-rank-nullity.llms.md#thm-rank-dim)), so an orthonormal basis of it has $p$ vectors ([Definition 4 in Bases and Dimension](linear-algebra-bases.llms.md#def-dimension)), and $\mathbf{Q} {\mathbf{Q}}^{\top}$ also gives the orthogonal projection onto $\mathcal{C}(\mathbf{X})$ ([Theorem 4](#thm-projector-onb), with $n$ in place of $p$ and $r = p$). By [Theorem 5](#thm-projection-matrix-projects), part 2, $\mathbf{P}_{\mathbf{X}} = \mathbf{Q} {\mathbf{Q}}^{\top}$.

> **NOTE:**
>
> **Example 9 (The projection onto the span of a column of ones, from an orthonormal basis)**  
>
> For $\mathbf{X}= \begin{bmatrix} 1 \\ 1 \end{bmatrix}$ of [Example 2](#exm-column-space-projector), $\mathcal{C}(\mathbf{X}) = \operatorname{span}\mathopen{}\left\{(1, 1)\right\}\mathclose{}$, with orthonormal basis $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1 = \tfrac{1}{\sqrt{2}}\,(1, 1)$, since
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1\right\rVert\mathclose{} &= \sqrt{\tfrac{1}{2} + \tfrac{1}{2}} \\
> &= 1.
> \end{aligned}
> \tag{12}$$
>
> With $\mathbf{Q} = [\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}_1]$,
>
> $$\begin{aligned}
> \mathbf{Q} {\mathbf{Q}}^{\top}
> &= \tfrac{1}{2} \begin{bmatrix} 1 \\ 1 \end{bmatrix} \begin{bmatrix} 1 & 1 \end{bmatrix} \\
> &= \begin{bmatrix} 0.5 & 0.5 \\ 0.5 & 0.5 \end{bmatrix},
> \end{aligned}
> \tag{13}$$
>
> the [matrix](linear-algebra-matrices.llms.md#def-matrix) found in [Example 2](#exm-column-space-projector). The [projection](linear-algebra-direct-sums.llms.md#def-projection) $(\bar{y}, \bar{y})$ is the closest [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ on the line of [vectors](linear-algebra-vectors.llms.md#def-column-vector) with equal entries ([Theorem 3](#thm-closest-point)), and the difference $(y_1 - \bar{y}, y_2 - \bar{y})$ is [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to $(1, 1)$:
>
> $$\begin{aligned}
> (1, 1) \cdot (y_1 - \bar{y}, y_2 - \bar{y}) &= y_1 + y_2 - 2\bar{y} \\
> &= 0,
> \end{aligned}
> \tag{14}$$
>
> since $2\bar{y} = y_1 + y_2$.

# 3 Projection along a complement

> **NOTE:**
>
> **Definition 3 (Projector onto a subspace along a complement)** Let $\mathcal{S}$ and $\mathcal{T}$ be [subspaces](linear-algebra-subspaces.llms.md#def-subspace) of $\mathbb{R}^p$ whose [direct sum](linear-algebra-direct-sums.llms.md#def-direct-sum) is $\mathbb{R}^p$. A [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{P}$ is a **projector** onto $\mathcal{S}$ along $\mathcal{T}$ if [multiplying](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) any [vector](linear-algebra-vectors.llms.md#def-column-vector) by $\mathbf{P}$ gives the [projection](linear-algebra-direct-sums.llms.md#def-projection) of that vector onto $\mathcal{S}$ along $\mathcal{T}$ [\[1, Definition 6.4, p. 164\]](#ref-banerjee2014linear), [\[4\]](#ref-wiktionary_projector):
>
> $$\mathbf{P}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right)\mathclose{} \stackrel{\text{def}}{=}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}
> \quad \text{for every } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} \in \mathcal{S} \text{ and } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in \mathcal{T}.
> \tag{15}$$

> **NOTE:**
>
> **Example 10 (Two projectors onto the same line)** [Example 10 in Sums and Direct Sums](linear-algebra-direct-sums.llms.md#exm-projection) projects onto the horizontal axis along $\mathcal{T}_1$, the line through $(1, -1)$, and along $\mathcal{T}_2$, the line through $(0, 1)$. Any [vector](linear-algebra-vectors.llms.md#def-column-vector) $(y_1, y_2)$ splits along each of them:
>
> $$\begin{aligned}
> (y_1, y_2) &= (y_1 + y_2, 0) - y_2 \cdot(1, -1)
> && \text{(along } \mathcal{T}_1 \text{)}
> \\
> (y_1, y_2) &= (y_1, 0) + y_2 \cdot(0, 1).
> && \text{(along } \mathcal{T}_2 \text{)}
> \end{aligned}
> \tag{16}$$
>
> The first term of each split is the [projection](linear-algebra-direct-sums.llms.md#def-projection), so the two [projectors](#def-projector) are
>
> $$\mathbf{P}_1 = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}
> \quad \text{and} \quad
> \mathbf{P}_2 = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}.
> \tag{17}$$
>
> They send $(3, 2)$ to $(5, 0)$ and to $(3, 0)$, as [Figure 1](#fig-projector-complements) shows.
>
> Show code
>
> ``` downlit
> arrow_length <- grid::unit(0.1, "inches")
> arrow_head <- grid::arrow(length = arrow_length)
> vector_colours <- c("#0072B2", "#D55E00")
> projected_vectors <- tibble::tribble(
>   ~complement, ~vector, ~first, ~second,
>   "along (1, -1)", "y", 3, 2,
>   "along (1, -1)", "projection of y", 5, 0,
>   "along (0, 1)", "y", 3, 2,
>   "along (0, 1)", "projection of y", 3, 0
> ) |>
>   dplyr::mutate(complement = forcats::fct_inorder(complement)) |>
>   labelled::set_variable_labels(
>     first = "first coordinate",
>     second = "second coordinate"
>   )
> complement_steps <- projected_vectors |>
>   dplyr::filter(vector == "projection of y")
>
> projected_vectors |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = first, y = second) +
>   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
>   ggplot2::geom_segment(
>     ggplot2::aes(xend = 3, yend = 2),
>     data = complement_steps,
>     linetype = "dashed"
>   ) +
>   ggplot2::geom_segment(
>     ggplot2::aes(
>       x = 0,
>       y = 0,
>       xend = first,
>       yend = second,
>       colour = vector
>     ),
>     arrow = arrow_head,
>     linewidth = 1
>   ) +
>   ggplot2::facet_wrap(~complement) +
>   ggplot2::scale_colour_manual(values = vector_colours) +
>   ggplot2::coord_fixed() +
>   ggplot2::labs(colour = NULL) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![Two panels, each with an arrow from the origin to (3, 2). In the first, a dashed line slants down to the right from the arrow's tip and meets the horizontal axis at 5. In the second, a dashed line drops straight down from the tip and meets the axis at 3. An arrow along the axis ends at each meeting point.](linear-algebra-projections_files/figure-html/fig-projector-complements-1.png)](linear-algebra-projections_files/figure-html/fig-projector-complements-1.png "Figure 1: One vector projected onto the horizontal axis along two complements. Each dashed line runs from y = (3, 2) in the direction of the complement and ends at the projection of y. Only the second one meets the axis at a right angle.")
> >
> > Figure 1: One vector projected onto the horizontal axis along two complements. Each dashed line runs from y = (3, 2) in the direction of the complement and ends at the projection of y. Only the second one meets the axis at a right angle.

> **NOTE:**
>
> **Exercise 1 (Projecting a linear combination)** Let $\mathbb{R}^p$ be the [direct sum](linear-algebra-direct-sums.llms.md#def-direct-sum) of the [subspaces](linear-algebra-subspaces.llms.md#def-subspace) $\mathcal{S}$ and $\mathcal{T}$, and let $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$ be the [projection of](linear-algebra-direct-sums.llms.md#def-projection) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{S}$ along $\mathcal{T}$.
>
> Show that $f$ is a [linear map](linear-algebra-linear-maps.llms.md#def-linear-map).
>
> > **TIP:**
> >
> > Split two [vectors](linear-algebra-vectors.llms.md#def-column-vector) along $\mathcal{S}$ and $\mathcal{T}$, and collect the parts of their [linear combination](linear-algebra-vectors.llms.md#def-linear-combination) that lie in $\mathcal{S}$ and in $\mathcal{T}$.

> **NOTE:**
>
> *Solution 1*. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}' = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}' + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}'$ be the splits of two [vectors](linear-algebra-vectors.llms.md#def-column-vector), with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}' \in \mathcal{S}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}' \in \mathcal{T}$. For any [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $a$ and $b$,
>
> $$\begin{aligned}
> a \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} + b \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}'
> &= a\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}) + b\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}' + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}')
> && \text{(substitute the two splits)}
> \\
> &= (a \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + b \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}') + (a \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} + b \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}').
> && \text{(regroup the terms)}
> \end{aligned}
> \tag{18}$$
>
> The first group is in $\mathcal{S}$ and the second is in $\mathcal{T}$, because each is a [subspace](linear-algebra-subspaces.llms.md#def-subspace). By [Theorem 4 in Sums and Direct Sums](linear-algebra-direct-sums.llms.md#thm-direct-sum-equiv), a vector has only one split, so the first group is the [projection](linear-algebra-direct-sums.llms.md#def-projection):
>
> $$\begin{aligned}
> f(a \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} + b \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}')
> &= a \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + b \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}'
> && \text{(}\href{linear-algebra-direct-sums.html#def-projection}{\text{Definition~4 in Sums and Direct Sums}}\text{)}
> \\
> &= a f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + b f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}').
> && \text{(}\href{linear-algebra-direct-sums.html#def-projection}{\text{Definition~4 in Sums and Direct Sums}}\text{)}
> \end{aligned}
> \tag{19}$$
>
> So $f$ is a [linear map](linear-algebra-linear-maps.llms.md#def-linear-map).

> **NOTE:**
>
> **Theorem 7 (Each pair of complementary subspaces has exactly one projector)** Let $\mathbb{R}^p$ be the [direct sum](linear-algebra-direct-sums.llms.md#def-direct-sum) of the [subspaces](linear-algebra-subspaces.llms.md#def-subspace) $\mathcal{S}$ and $\mathcal{T}$, and let $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$ be the [projection of](linear-algebra-direct-sums.llms.md#def-projection) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto $\mathcal{S}$ along $\mathcal{T}$. Exactly one [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{P}$ is a [projector](#def-projector) onto $\mathcal{S}$ along $\mathcal{T}$. Its [columns](linear-algebra-matrices.llms.md#def-matrix-column) are the values of $f$ at the [indicator vectors](linear-algebra-vectors.llms.md#def-indicator-vector):
>
> $$\mathbf{P} = \begin{bmatrix} f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) & \cdots & f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_p) \end{bmatrix}.
> \tag{20}$$

> **NOTE:**
>
> *Proof*. By the solution to [Exercise 1](#exr-projector-unique), $f$ is a [linear map](linear-algebra-linear-maps.llms.md#def-linear-map). By [Theorem 5 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-linear-map-matrix), exactly one [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{P}$ satisfies $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, and [Equation 20](#eq-projector-columns) is that matrix.

> **NOTE:**
>
> **Example 11 (A projector from the projections of two vectors)** [Exercise 9 in Sums and Direct Sums](linear-algebra-direct-sums.llms.md#exr-projection-practice) projects onto the horizontal axis along the line through $(1, 1)$. The two [indicator vectors](linear-algebra-vectors.llms.md#def-indicator-vector) split as
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 &= (1, 0) + 0 \cdot(1, 1)
> && \text{(already on the axis)}
> \\
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 &= (-1, 0) + 1 \cdot(1, 1),
> && \text{(match the second entry first)}
> \end{aligned}
> \tag{21}$$
>
> as [Figure 2](#fig-projector-indicators) shows. By [Theorem 7](#thm-projector-unique), the [projector](#def-projector) is
>
> $$\mathbf{P} = \begin{bmatrix} 1 & -1 \\ 0 & 0 \end{bmatrix}.
> \tag{22}$$
>
> It sends $(4, 3)$ to $(1, 0)$, the [projection](linear-algebra-direct-sums.llms.md#def-projection) that [Solution 9 in Sums and Direct Sums](linear-algebra-direct-sums.llms.md#sol-projection-practice) found by splitting $(4, 3)$ itself.
>
> Show code
>
> ``` downlit
> indicator_arrow_length <- grid::unit(0.1, "inches")
> indicator_arrow_head <- grid::arrow(
>   length = indicator_arrow_length,
>   ends = "first"
> )
> indicator_colours <- c("#D55E00", "#009E73", "#0072B2")
> indicator_vectors <- tibble::tribble(
>   ~vector, ~first, ~second,
>   "first indicator vector, which is its own projection", 1, 0,
>   "second indicator vector", 0, 1,
>   "projection of the second", -1, 0
> ) |>
>   dplyr::mutate(vector = forcats::fct_inorder(vector)) |>
>   labelled::set_variable_labels(
>     first = "first coordinate",
>     second = "second coordinate"
>   )
> indicator_step <- tibble::tribble(
>   ~first, ~second, ~first_end, ~second_end,
>   0, 1, -1, 0
> )
>
> indicator_vectors |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = first, y = second) +
>   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
>   ggplot2::geom_segment(
>     ggplot2::aes(xend = 0, yend = 0, colour = vector),
>     arrow = indicator_arrow_head,
>     linewidth = 1
>   ) +
>   ggplot2::geom_segment(
>     ggplot2::aes(xend = first_end, yend = second_end),
>     data = indicator_step,
>     linetype = "dashed"
>   ) +
>   ggplot2::scale_colour_manual(values = indicator_colours) +
>   ggplot2::coord_fixed() +
>   ggplot2::labs(colour = NULL) +
>   ggplot2::theme(
>     legend.position = "bottom",
>     legend.direction = "vertical"
>   )
> ```
>
> > **NOTE:**
> >
> > [![Three arrows from the origin: one to (1, 0) and one to (-1, 0), both along a gray horizontal line, and one straight up to (0, 1). A dashed line of slope 1 joins the tips at (-1, 0) and (0, 1).](linear-algebra-projections_files/figure-html/fig-projector-indicators-1.png)](linear-algebra-projections_files/figure-html/fig-projector-indicators-1.png "Figure 2: The two indicator vectors projected onto the horizontal axis along the line through (1, 1). The first one is on the axis already, so it does not move. The second one moves along the dashed line to (-1, 0).")
> >
> > Figure 2: The two indicator vectors projected onto the horizontal axis along the line through (1, 1). The first one is on the axis already, so it does not move. The second one moves along the dashed line to (-1, 0).

> **NOTE:**
>
> **Exercise 2 (Applying a projector twice)** Let $\mathbf{P}$ be a [square matrix](linear-algebra-matrices.llms.md#def-square-matrix).
>
> Show that $\mathbf{P}$ is a [projector](#def-projector) onto some [subspace](linear-algebra-subspaces.llms.md#def-subspace) $\mathcal{S}$ along some complement $\mathcal{T}$ exactly when $\mathbf{P}$ is [idempotent](linear-algebra-special-matrices.llms.md#def-idempotent-matrix).
>
> > **TIP:**
> >
> > A [vector](linear-algebra-vectors.llms.md#def-column-vector) that is already in $\mathcal{S}$ is its own [projection](linear-algebra-direct-sums.llms.md#def-projection). In the other direction, split $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ into $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$.

> **NOTE:**
>
> *Solution 2*. **First direction.** Let $\mathbf{P}$ be a [projector](#def-projector) onto $\mathcal{S}$ along $\mathcal{T}$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$. Then $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathcal{S}$, and $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is its split along $\mathcal{S}$ and $\mathcal{T}$, so $\mathbf{P}\,(\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$. Therefore $\mathbf{P}^2\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, the [indicator vectors](linear-algebra-vectors.llms.md#def-indicator-vector) included, so $\mathbf{P}^2$ and $\mathbf{P}$ have the same [columns](linear-algebra-matrices.llms.md#def-matrix-column), and $\mathbf{P}$ is [idempotent](linear-algebra-special-matrices.llms.md#def-idempotent-matrix).
>
> The two [subspaces](linear-algebra-subspaces.llms.md#def-subspace) can be read off $\mathbf{P}$:
>
> - $\mathcal{S} = \mathcal{C}(\mathbf{P})$, because every $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is in $\mathcal{S}$ and every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} \in \mathcal{S}$ is $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$.
> - $\mathcal{T} = \mathcal{N}(\mathbf{P})$, because the [projection](linear-algebra-direct-sums.llms.md#def-projection) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$, which is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$, a [vector](linear-algebra-vectors.llms.md#def-column-vector) of $\mathcal{T}$.
>
> **Second direction.** Let $\mathbf{P}^2 = \mathbf{P}$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$. Split it as $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} + (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$. The first term is in the [column space](linear-algebra-column-null-space.llms.md#def-column-space) $\mathcal{C}(\mathbf{P})$. The second is in the [null space](linear-algebra-column-null-space.llms.md#def-null-space) $\mathcal{N}(\mathbf{P})$:
>
> $$\begin{aligned}
> \mathbf{P}\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> &= \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}\,(\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> && \text{(}\href{linear-algebra-subspaces.html#thm-matvec-linear}{\text{Theorem~4 in Subspaces and Rank}}\text{)}
> \\
> &= \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}^2\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-assoc}{\text{Theorem~1 in Matrix Multiplication}}\text{)}
> \\
> &= \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-special-matrices.html#def-idempotent-matrix}{\text{Definition~8 in Special Matrices}}\text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}.
> && \text{(subtract)}
> \end{aligned}
> \tag{23}$$
>
> The two subspaces share only $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ be in both, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ for some $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$, and $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Then
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}
> && \text{(}\href{linear-algebra-column-null-space.html#def-column-space}{\text{Definition~1 in Column Space and Null Space}}\text{)}
> \\
> &= \mathbf{P}^2\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}
> && \text{(}\href{linear-algebra-special-matrices.html#def-idempotent-matrix}{\text{Definition~8 in Special Matrices}}\text{)}
> \\
> &= \mathbf{P}\,(\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}})
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-assoc}{\text{Theorem~1 in Matrix Multiplication}}\text{)}
> \\
> &= \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} \text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}.
> && \text{(}\href{linear-algebra-column-null-space.html#def-null-space}{\text{Definition~3 in Column Space and Null Space}}\text{)}
> \end{aligned}
> \tag{24}$$
>
> So $\mathbb{R}^p$ is the [direct sum](linear-algebra-direct-sums.llms.md#def-direct-sum) of $\mathcal{C}(\mathbf{P})$ and $\mathcal{N}(\mathbf{P})$, and $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is the projection of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ onto the first along the second.

> **NOTE:**
>
> **Theorem 8 (The projectors are the idempotent matrices)** A [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) $\mathbf{P}$ is a [projector](#def-projector) exactly when it is [idempotent](linear-algebra-special-matrices.llms.md#def-idempotent-matrix). It then projects onto its [column space](linear-algebra-column-null-space.llms.md#def-column-space) $\mathcal{C}(\mathbf{P})$ along its [null space](linear-algebra-column-null-space.llms.md#def-null-space) $\mathcal{N}(\mathbf{P})$, and every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$ splits as
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> = \underbrace{\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}_{\in\, \mathcal{C}(\mathbf{P})}
> + \underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}_{\in\, \mathcal{N}(\mathbf{P})}.
> \tag{25}$$

> **NOTE:**
>
> *Proof*. By the solution to [Exercise 2](#exr-projector-idempotent). See also Banerjee and Roy [\[1, Theorem 6.4 and Corollary 6.6, pp. 164–166\]](#ref-banerjee2014linear).

> **NOTE:**
>
> **Example 12 (Reading the two lines off an idempotent matrix)** Let
>
> $$\mathbf{P} = \begin{bmatrix} 2 & -1 \\ 2 & -1 \end{bmatrix}.
> \tag{26}$$
>
> It is [idempotent](linear-algebra-special-matrices.llms.md#def-idempotent-matrix):
>
> $$\begin{aligned}
> \mathbf{P}^2
> &= \begin{bmatrix} 2 \cdot 2 - 1 \cdot 2 & 2 \cdot(-1) - 1 \cdot(-1) \\ 2 \cdot 2 - 1 \cdot 2 & 2 \cdot(-1) - 1 \cdot(-1) \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matrix-mult}{\text{Definition~1 in Matrix Multiplication}}\text{)}
> \\
> &= \begin{bmatrix} 2 & -1 \\ 2 & -1 \end{bmatrix}
> && \text{(arithmetic)}
> \\
> &= \mathbf{P}.
> && \text{(}\href{#eq-projector-slanted}{\text{Equation~26}}\text{)}
> \end{aligned}
> \tag{27}$$
>
> Both [columns](linear-algebra-matrices.llms.md#def-matrix-column) are multiples of $(1, 1)$, so the [column space](linear-algebra-column-null-space.llms.md#def-column-space) is the line through $(1, 1)$. The product $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ when $2 x_1 = x_2$, so the [null space](linear-algebra-column-null-space.llms.md#def-null-space) is the line through $(1, 2)$. By [Theorem 8](#thm-projector-idempotent), $\mathbf{P}$ projects onto the first line along the second. It sends $(3, 2)$ to $(4, 4)$, and the remainder $(3, 2) - (4, 4)$ is $-1 \cdot(1, 2)$. [Figure 3](#fig-projector-slanted) draws them.
>
> Show code
>
> ``` downlit
> slanted_arrow_length <- grid::unit(0.1, "inches")
> slanted_arrow_head <- grid::arrow(
>   length = slanted_arrow_length,
>   ends = "first"
> )
> slanted_colours <- c("#0072B2", "#D55E00")
> axis_limits <- c(0, 5)
> slanted_vectors <- tibble::tribble(
>   ~vector, ~first, ~second,
>   "y", 3, 2,
>   "projection of y", 4, 4
> ) |>
>   labelled::set_variable_labels(
>     first = "first coordinate",
>     second = "second coordinate"
>   )
> slanted_step <- tibble::tribble(
>   ~first, ~second, ~first_end, ~second_end,
>   3, 2, 4, 4
> )
>
> slanted_vectors |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = first, y = second) +
>   ggplot2::geom_abline(slope = 1, colour = "grey60") +
>   ggplot2::geom_abline(slope = 2, linetype = "dotted") +
>   ggplot2::geom_segment(
>     ggplot2::aes(xend = 0, yend = 0, colour = vector),
>     arrow = slanted_arrow_head,
>     linewidth = 1
>   ) +
>   ggplot2::geom_segment(
>     ggplot2::aes(xend = first_end, yend = second_end),
>     data = slanted_step,
>     linetype = "dashed"
>   ) +
>   ggplot2::scale_colour_manual(values = slanted_colours) +
>   ggplot2::coord_fixed(xlim = axis_limits, ylim = axis_limits) +
>   ggplot2::labs(colour = NULL) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![A solid gray line of slope 1 and a steeper dotted line of slope 2, both through the origin. An arrow from the origin ends at y = (3, 2), below the gray line. A second arrow runs along the gray line to (4, 4). A dashed line of slope 2 joins the two arrow tips.](linear-algebra-projections_files/figure-html/fig-projector-slanted-1.png)](linear-algebra-projections_files/figure-html/fig-projector-slanted-1.png "Figure 3: The vector y = (3, 2) and its projection (4, 4). The gray line is the column space, and the dotted line is the null space. The dashed line from y to its projection is parallel to the null space.")
> >
> > Figure 3: The vector y = (3, 2) and its projection (4, 4). The gray line is the column space, and the dotted line is the null space. The dashed line from y to its projection is parallel to the null space.

> **NOTE:**
>
> **Exercise 3 (Symmetric projectors)** Let $\mathbf{P}$ be an [idempotent matrix](linear-algebra-special-matrices.llms.md#def-idempotent-matrix).
>
> Show that $\mathbf{P}$ is [symmetric](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) exactly when its [null space](linear-algebra-column-null-space.llms.md#def-null-space) is the [orthogonal complement](linear-algebra-orthogonal-complements.llms.md#def-orthogonal-complement) of its [column space](linear-algebra-column-null-space.llms.md#def-column-space).
>
> > **TIP:**
> >
> > For the harder direction, compare $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ with $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$.

> **NOTE:**
>
> *Solution 3*. **First direction.** Let $\mathbf{P}$ be [symmetric](linear-algebra-special-matrices.llms.md#def-symmetric-matrix). By [Theorem 3 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#thm-complement-null-space), the [orthogonal complement](linear-algebra-orthogonal-complements.llms.md#def-orthogonal-complement) of $\mathcal{C}(\mathbf{P})$ is $\mathcal{N}({\mathbf{P}}^{\top})$. Then
>
> $$\begin{aligned}
> \mathcal{C}(\mathbf{P})^\perp
> &= \mathcal{N}({\mathbf{P}}^{\top})
> && \text{(the theorem)}
> \\
> &= \mathcal{N}(\mathbf{P}).
> && \text{(} {\mathbf{P}}^{\top} = \mathbf{P} \text{)}
> \end{aligned}
> \tag{28}$$
>
> **Second direction.** Let $\mathcal{N}(\mathbf{P}) = \mathcal{C}(\mathbf{P})^\perp$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$. By [Theorem 8](#thm-projector-idempotent), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is in $\mathcal{N}(\mathbf{P})$, so by [Definition 1 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#def-orthogonal-complement), its [dot product](linear-algebra-vectors.llms.md#def-dot-product) with $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is $0$:
>
> $$\begin{aligned}
> \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> &= \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} + \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} - \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> && \text{(split } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \text{)}
> \\
> &= \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}.
> && \text{(the last term is } 0 \text{)}
> \end{aligned}
> \tag{29}$$
>
> Swapping $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ gives $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ too, so $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$. For the [indicator vectors](linear-algebra-vectors.llms.md#def-indicator-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i$, the left side is $p_{ij}$ and the right side is $p_{ji}$, so $\mathbf{P}$ is symmetric.

> **NOTE:**
>
> **Theorem 9 (A projector is symmetric exactly when it projects along the orthogonal complement)** An [idempotent matrix](linear-algebra-special-matrices.llms.md#def-idempotent-matrix) $\mathbf{P}$ is [symmetric](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) exactly when its [null space](linear-algebra-column-null-space.llms.md#def-null-space) is the [orthogonal complement](linear-algebra-orthogonal-complements.llms.md#def-orthogonal-complement) of its [column space](linear-algebra-column-null-space.llms.md#def-column-space):
>
> $$\mathcal{N}(\mathbf{P}) = \mathcal{C}(\mathbf{P})^\perp.
> \tag{30}$$

> **NOTE:**
>
> *Proof*. By the solution to [Exercise 3](#exr-projector-symmetric).

> **NOTE:**
>
> **Example 13 (Comparing three projectors)** [Figure 4](#fig-projector-angles) draws the two lines of each [projector](#def-projector) in the earlier examples. Only the second pair meets at a right [angle](linear-algebra-angles.llms.md#def-angle), and only the second [matrix](linear-algebra-matrices.llms.md#def-matrix) is [symmetric](linear-algebra-special-matrices.llms.md#def-symmetric-matrix), as [Theorem 9](#thm-projector-symmetric) says. So the second one is an [orthogonal projection matrix](linear-algebra-special-matrices.llms.md#def-projection-matrix), and the other two are [oblique projections](linear-algebra-special-matrices.llms.md#def-oblique-projection).
>
> Show code
>
> ``` downlit
> projector_lines <- tibble::tribble(
>   ~rows, ~space, ~first, ~second,
>   "(1, 1), (0, 0)", "column space", 1, 0,
>   "(1, 1), (0, 0)", "null space", 1, -1,
>   "(1, 0), (0, 0)", "column space", 1, 0,
>   "(1, 0), (0, 0)", "null space", 0, 1,
>   "(2, -1), (2, -1)", "column space", 1, 1,
>   "(2, -1), (2, -1)", "null space", 1, 2
> ) |>
>   dplyr::mutate(
>     rows = forcats::fct_inorder(rows),
>     len = sqrt(first^2 + second^2),
>     first = first / len,
>     second = second / len
>   ) |>
>   labelled::set_variable_labels(
>     first = "first coordinate",
>     second = "second coordinate"
>   )
>
> projector_lines |>
>   ggplot2::ggplot() +
>   ggplot2::aes(
>     x = first,
>     y = second,
>     xend = -first,
>     yend = -second,
>     linetype = space
>   ) +
>   ggplot2::geom_segment(linewidth = 1) +
>   ggplot2::facet_wrap(~rows) +
>   ggplot2::coord_fixed() +
>   ggplot2::labs(linetype = NULL) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![Three panels, each with a solid and a dashed line through the origin. In the first, the solid line is horizontal and the dashed one falls at 45 degrees. In the second, the solid line is horizontal and the dashed one vertical. In the third, both rise, with slopes 1 and 2, and the angle between them is small.](linear-algebra-projections_files/figure-html/fig-projector-angles-1.png)](linear-algebra-projections_files/figure-html/fig-projector-angles-1.png "Figure 4: The column space and the null space of three projectors, each named by its two rows. The lines meet at a right angle only for the symmetric matrix, in the middle panel.")
> >
> > Figure 4: The column space and the null space of three projectors, each named by its two rows. The lines meet at a right angle only for the symmetric matrix, in the middle panel.

# Definitions on this page

- [Definition 1 (Projection matrix onto a column space)](#def-column-space-projector)
- [Definition 2 (Orthogonal projection onto a subspace)](#def-orthogonal-projection)
- [Definition 3 (Projector onto a subspace along a complement)](#def-projector)

Back to top

## References

\[1\]

S. Banerjee and A. Roy, *Linear algebra and matrix analysis for statistics*, vol. 181. Crc Press Boca Raton, 2014. Available: <https://www.routledge.com/Linear-Algebra-and-Matrix-Analysis-for-Statistics/Banerjee-Roy/p/book/9781420095388>

\[2\]

Wikipedia contributors, “Projection matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Projection_matrix>

\[3\]

H. Zhou, “Orthogonal projections.” Lecture notes for Biostat 216, Mathematical Methods for Biostatistics, University of California, Los Angeles, 2024. Accessed: Oct. 05, 2026. \[Online\]. Available: <https://ucla-biostat-216.github.io/2024fall/slides/06-orthproj/06-orthproj.html>

\[4\]

Wiktionary contributors, “Projector — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/projector>
