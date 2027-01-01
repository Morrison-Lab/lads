# Operator Norms

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-01 13:42:40 (PST)

The [operator norm](#def-operator-norm) of a [matrix](linear-algebra-matrices.llms.md#def-matrix) is the most that it can lengthen a [vector](linear-algebra-vectors.llms.md#def-column-vector). It explains the [condition number](linear-algebra-definite-matrices.llms.md#def-matrix-condition-number): how much rounding can change the [solution of a linear system](linear-algebra-matrix-multiplication.llms.md#def-linear-system).

# 1 Operator norm

> **NOTE:**
>
> **Definition 1 (Operator norm (spectral norm,** $2$-norm of a matrix)) Let $\mathbf{A}$ be an $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) entries. The **operator norm** of $\mathbf{A}$ (also the **spectral norm** or the $2$-norm of $\mathbf{A}$) [\[1\]](#ref-wikipedia_operator_norm) is the largest [ratio](https://morrison-lab.github.io/mds/algebra-sums.html#def-ratio) of the [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm) of $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to the length of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, over the nonzero [vectors](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$:
>
> $$\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_2 \stackrel{\text{def}}{=}\max_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}} \frac{\mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}.
> \tag{1}$$
>
> A largest ratio always exists: a later result, [Theorem 1](#thm-operator-norm-svd), proves it.

> **NOTE:**
>
> **Example 1 (The operator norm of a** $2 \times 2$ matrix) Let $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. [Multiplying](linear-algebra-matrices.llms.md#def-scalar-mult) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ by a nonzero [scalar](linear-algebra-vectors.llms.md#def-scalar) multiplies both [lengths](linear-algebra-orthogonality.llms.md#def-euclidean-norm) by the same number, so it is enough to look at the [unit vectors](linear-algebra-orthogonality.llms.md#def-unit-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (\cos \theta, \sin \theta)$. For them, the [ratio](https://morrison-lab.github.io/mds/algebra-sums.html#def-ratio) in [Equation 1](#eq-operator-norm) is the length of $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$:
>
> $$\begin{aligned}
> {\mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}^2
> &= \mathopen{}\left(2 \cos \theta + \sin \theta\right)\mathclose{}^2 + \mathopen{}\left(\cos \theta + 2 \sin \theta\right)\mathclose{}^2
> && \text{(multiply)}
> \\
> &= 5 \cos^2 \theta + 5 \sin^2 \theta + 8 \cos \theta \sin \theta
> && \text{(expand)}
> \\
> &= 5 + 8 \cos \theta \sin \theta
> && \text{(} \cos^2 \theta + \sin^2 \theta = 1 \text{)}
> \\
> &= 5 + 4 \sin 2\theta
> && \text{(double angle)}
> \end{aligned}
> \tag{2}$$
>
> The largest value of $\sin 2\theta$ is $1$, at $\theta = 45°$. So the largest squared length is $9$, and the [operator norm](#def-operator-norm) is
>
> $$\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_2 = 3. \tag{3}$$
>
> [Figure 1](#fig-operator-norm) draws the length for every direction. Its horizontal axis marks every $45°$, because the largest and smallest lengths are at $45°$ and $135°$.
>
> Show code
>
> ``` downlit
> degrees <- seq(0, 180, by = 1)
> theta <- degrees * pi / 180
> image_length <- sqrt(5 + 4 * sin(2 * theta))
> stopifnot(
>   which.max(image_length) == which(degrees == 45),
>   which.min(image_length) == which(degrees == 135),
>   round(range(image_length), 8) == c(1, 3)
> )
>
> tibble::tibble(degrees, image_length) |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = degrees, y = image_length) +
>   ggplot2::geom_hline(yintercept = 3, linetype = "dashed") +
>   ggplot2::geom_line(linewidth = 0.8) +
>   ggplot2::scale_x_continuous(breaks = seq(0, 180, by = 45)) +
>   ggplot2::expand_limits(y = 0) +
>   ggplot2::labs(
>     x = "angle of the vector (degrees)",
>     y = "length of its image"
>   )
> ```
>
> > **NOTE:**
> >
> > [![A smooth curve against the angle of the vector, from 0 to 180 degrees. It starts at about 2.2, rises to its highest value, 3, at 45 degrees, falls to its lowest value, 1, at 135 degrees, and rises again to about 2.2. A dashed horizontal line at 3 touches the curve at its highest point.](linear-algebra-operator-norms_files/figure-html/fig-operator-norm-1.png)](linear-algebra-operator-norms_files/figure-html/fig-operator-norm-1.png "Figure 1: Length of \mathbf{A}x for the unit vector x at each angle. The highest value, 3, is the operator norm of the matrix.")
> >
> > Figure 1: Length of $\mathbf{A}x$ for the unit vector $x$ at each angle. The highest value, 3, is the operator norm of the matrix.

> **NOTE:**
>
> **Theorem 1 (The operator norm of a matrix is its largest singular value)** Let $\mathbf{A}$ be an $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) entries, and let $\sigma_1$ be its largest [singular value](linear-algebra-decompositions.llms.md#def-singular-values), with zeros counted ([Remark 7 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#rem-svd-zero-singular-values)). Then the [operator norm](#def-operator-norm) of $\mathbf{A}$ is $\sigma_1$:
>
> $$\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_2 = \sigma_1.
> \tag{4}$$

> **NOTE:**
>
> *Proof*. Let $r$ be the [rank](linear-algebra-subspaces.llms.md#def-rank) of $\mathbf{A}$. If the rank is $0$, then every entry of $\mathbf{A}$ is $0$. Every [ratio](https://morrison-lab.github.io/mds/algebra-sums.html#def-ratio) in [Equation 1](#eq-operator-norm) is then $0$, and so is every [singular value](linear-algebra-decompositions.llms.md#def-singular-values).
>
> Now suppose that the rank is at least $1$. Take a [singular value decomposition](linear-algebra-decompositions.llms.md#def-svd) $\mathbf{A} = \mathbf{U}\mathbf{D}{\mathbf{V}}^{\top}$, a nonzero [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = {\mathbf{V}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$. The [matrices](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{U}$ and ${\mathbf{V}}^{\top}$ are [orthogonal](linear-algebra-special-matrices.llms.md#def-orthogonal-matrix), so they keep every [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm), as [Theorem 8 in Special Matrices](linear-algebra-special-matrices.llms.md#thm-orthogonal-norm) shows. In particular, $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$. Then
>
> $$\begin{aligned}
> {\mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}^2
> &= {\mathopen{}\left\lVert\mathbf{U}\mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}}^2
> && \text{(substitute)}
> \\
> &= {\mathopen{}\left\lVert\mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}}^2
> && \text{(} \mathbf{U} \text{ keeps lengths)}
> \\
> &= \sum_{i=1}^{r} \sigma_i^2 y_i^2
> && \text{(entries of } \mathbf{D} \text{)}
> \\
> &\le \sigma_1^2 \sum_{i=1}^{r} y_i^2
> && \text{(} \sigma_i \le \sigma_1 \text{)}
> \\
> &\le \sigma_1^2 {\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}}^2
> && \text{(} r \le p \text{)}
> \\
> &= \sigma_1^2 {\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}^2
> && \text{(} {\mathbf{V}}^{\top} \text{ keeps lengths)}
> \end{aligned}
> \tag{5}$$
>
> So no ratio $\mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} / \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$ is larger than $\sigma_1$.
>
> The first [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{V}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1$, reaches $\sigma_1$. For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1$, the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ has first entry $1$ and every other entry $0$. The third line of [Equation 5](#eq-operator-norm-proof) is then $\sigma_1^2$. The [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1$ is $1$, so its ratio is $\sigma_1$, the largest one.

> **NOTE:**
>
> **Example 2 (The operator norm of a** $3 \times 2$ matrix from its singular values) The [matrix](linear-algebra-matrices.llms.md#def-matrix) in [Example 5 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#exm-svd) has [singular values](linear-algebra-decompositions.llms.md#def-singular-values) $2$ and $\sqrt{2}$, so its [operator norm](#def-operator-norm) is $2$, as [Theorem 1](#thm-operator-norm-svd) shows. The first [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{V}$ there is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1 = \frac{1}{\sqrt{2}} (1, 1)$, a [vector](linear-algebra-vectors.llms.md#def-column-vector) of [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm) $1$. [Multiplying](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) it by $\mathbf{A}$ gives a vector of length $2$:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1\right\rVert\mathclose{}
> &= \frac{1}{\sqrt{2}} \mathopen{}\left\lVert(1 + 1, 1 - 1, 1 + 1)\right\rVert\mathclose{}
> && \text{(multiply)}
> \\
> &= \frac{1}{\sqrt{2}} \sqrt{2^2 + 0^2 + 2^2}
> && \text{(length)}
> \\
> &= \frac{\sqrt{8}}{\sqrt{2}}
> && \text{(add)}
> \\
> &= 2
> && \text{(divide)}
> \end{aligned}
> \tag{6}$$
>
> [Figure 2](#fig-operator-norm-svd) draws the length of $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ for the [unit vector](linear-algebra-orthogonality.llms.md#def-unit-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ in each direction. Its highest value is the larger singular value, and its lowest value is the smaller one. The horizontal axis marks every $45°$, because these two values are at $45°$ and $135°$.
>
> Show code
>
> ``` downlit
> a_tall <- matrix(c(1, 1, 1, 1, -1, 1), nrow = 3)
> degrees <- seq(0, 180, by = 1)
> theta <- degrees * pi / 180
> images <- a_tall %*% rbind(cos(theta), sin(theta))
> tall_length <- sqrt(colSums(images^2))
> tall_singular <- svd(a_tall)$d
> stopifnot(
>   which.max(tall_length) == which(degrees == 45),
>   which.min(tall_length) == which(degrees == 135),
>   all.equal(range(tall_length), rev(tall_singular)),
>   all.equal(tall_singular, c(2, sqrt(2)))
> )
>
> tibble::tibble(degrees, tall_length) |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = degrees, y = tall_length) +
>   ggplot2::geom_hline(
>     yintercept = tall_singular,
>     linetype = "dashed"
>   ) +
>   ggplot2::geom_line(linewidth = 0.8) +
>   ggplot2::scale_x_continuous(breaks = seq(0, 180, by = 45)) +
>   ggplot2::expand_limits(y = 0) +
>   ggplot2::labs(
>     x = "angle of the vector (degrees)",
>     y = "length of its image"
>   )
> ```
>
> > **NOTE:**
> >
> > [![A smooth curve against the angle of the vector, from 0 to 180 degrees. It starts at about 1.7, rises to its highest value, 2, at 45 degrees, falls to its lowest value, about 1.4, at 135 degrees, and rises again to about 1.7. Dashed horizontal lines at 2 and at 1.4 touch the curve at its highest and lowest points.](linear-algebra-operator-norms_files/figure-html/fig-operator-norm-svd-1.png)](linear-algebra-operator-norms_files/figure-html/fig-operator-norm-svd-1.png "Figure 2: Length of \mathbf{A}x for the unit vector x at each angle, for the 3 \times 2 matrix. The dashed lines mark its two singular values.")
> >
> > Figure 2: Length of $\mathbf{A}x$ for the unit vector $x$ at each angle, for the $3 \times 2$ matrix. The dashed lines mark its two singular values.

> **NOTE:**
>
> **Corollary 1 (The length of a matrix-vector product is at most the operator norm times the length of the vector)** Let $\mathbf{A}$ be an $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) entries, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$. The [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm) of $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is at most the [operator norm](#def-operator-norm) of $\mathbf{A}$ times the length of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$:
>
> $$\mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} \le \mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_2 \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}.
> \tag{7}$$

> **NOTE:**
>
> *Proof*. If $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, both sides are $0$. Otherwise, [Theorem 1](#thm-operator-norm-svd) shows that a largest [ratio](https://morrison-lab.github.io/mds/algebra-sums.html#def-ratio) of $\mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$ to $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$ exists, and [Equation 1](#eq-operator-norm) gives it the name $\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_2$. The ratio for this $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is no larger. Multiply both sides by $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$.

> **NOTE:**
>
> **Example 3 (A bound on the length of a matrix-vector product)**  
>
> [Example 1](#exm-operator-norm) finds the [operator norm](#def-operator-norm) $3$ for the [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. The [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, -4)$ has [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm) $5$, so [Corollary 1](#cor-operator-norm-bound) says that $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ has length at most $15$. The product is $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (2, -5)$. Its length is less than $15$:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> &= \sqrt{2^2 + (-5)^2}
> && \text{(length)}
> \\
> &= \sqrt{29}
> && \text{(add)}
> \\
> &\approx 5.4
> && \text{(round)}
> \end{aligned}
> \tag{8}$$

> **NOTE:**
>
> *Remark 1* (Other vector norms give other operator norms). [Definition 1](#def-operator-norm) measures both $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ with the [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm). Another [norm](linear-algebra-inner-products.llms.md#def-norm) in both places, such as the $\ell_1$ norm or the [infinity norm](linear-algebra-inner-products.llms.md#def-infinity-norm), gives another [operator norm](#def-operator-norm) of the same [matrix](linear-algebra-matrices.llms.md#def-matrix) [\[1\]](#ref-wikipedia_operator_norm).

# 2 Condition number from two operator norms

> **NOTE:**
>
> **Theorem 2 (The smallest ratio of lengths is the smallest singular value, for a matrix with at least as many rows as columns)** Let $\mathbf{A}$ be an $n \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) entries and at least as many [rows](linear-algebra-matrices.llms.md#def-matrix-row) as [columns](linear-algebra-matrices.llms.md#def-matrix-column) ($n \ge p$). Let $\sigma_p$ be the smallest of its $p$ [singular values](linear-algebra-decompositions.llms.md#def-singular-values), with zeros counted ([Remark 7 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#rem-svd-zero-singular-values)). The smallest [ratio](https://morrison-lab.github.io/mds/algebra-sums.html#def-ratio) of the [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm) of $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to the length of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is $\sigma_p$:
>
> $$\min_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}} \frac{\mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}} = \sigma_p.
> \tag{9}$$

> **NOTE:**
>
> *Proof*. Take a [singular value decomposition](linear-algebra-decompositions.llms.md#def-svd) $\mathbf{A} = \mathbf{U}\mathbf{D}{\mathbf{V}}^{\top}$, a nonzero [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = {\mathbf{V}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, as in the proof of [Theorem 1](#thm-operator-norm-svd). With zeros counted, the first $p$ entries of $\mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ are $\sigma_1 y_1, \ldots, \sigma_p y_p$, and its other entries are zeros. Then
>
> $$\begin{aligned}
> {\mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}^2
> &= \sum_{i=1}^{p} \sigma_i^2 y_i^2
> && \text{(entries of } \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \text{)}
> \\
> &\ge \sigma_p^2 \sum_{i=1}^{p} y_i^2
> && \text{(} \sigma_i \ge \sigma_p \text{)}
> \\
> &= \sigma_p^2 {\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}^2
> && \text{(} {\mathbf{V}}^{\top} \text{ keeps lengths)}
> \end{aligned}
> \tag{10}$$
>
> So no [ratio](https://morrison-lab.github.io/mds/algebra-sums.html#def-ratio) is smaller than $\sigma_p$. The last [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{V}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_p$, reaches $\sigma_p$. For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_p$, the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ has last entry $1$ and every other entry $0$, so the first line of [Equation 10](#eq-smallest-stretch-proof) is $\sigma_p^2$.

> **NOTE:**
>
> **Example 4 (The smallest ratio for a** $2 \times 2$ matrix)  
>
> Take the [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ from [Example 1](#exm-operator-norm). For it, [Equation 2](#eq-operator-norm-angle) gives the squared [ratio](https://morrison-lab.github.io/mds/algebra-sums.html#def-ratio) $5 + 4 \sin 2\theta$. Its smallest value is $1$, at $\theta = 135°$. It is the lowest place on the curve in [Figure 1](#fig-operator-norm). The [singular values](linear-algebra-decompositions.llms.md#def-singular-values) agree. $\mathbf{A}$ is [positive definite](linear-algebra-definite-matrices.llms.md#def-positive-definite) with [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) $3$ and $1$ ([Example 5 in Definite Matrices](linear-algebra-definite-matrices.llms.md#exm-definite-eigenvalues)), and [Theorem 3 in Definite Matrices](linear-algebra-definite-matrices.llms.md#thm-pd-singular-values) shows that its singular values are the same two numbers.

> **NOTE:**
>
> **Corollary 2 (The operator norm of the inverse is one over the smallest singular value)** Let $\mathbf{A}$ be a $p \times p$ [invertible matrix](linear-algebra-special-matrices.llms.md#def-invertible-matrix) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) entries, and let $\sigma_p$ be its smallest [singular value](linear-algebra-decompositions.llms.md#def-singular-values). The [operator norm](#def-operator-norm) of the [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) is one over that singular value:
>
> $$\mathopen{}\left\lVert{\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\right\rVert\mathclose{}_2 = \frac{1}{\sigma_p}.
> \tag{11}$$

> **NOTE:**
>
> *Proof*. Because $\mathbf{A}$ is [invertible](linear-algebra-special-matrices.llms.md#def-invertible-matrix), it sends no nonzero [vector](linear-algebra-vectors.llms.md#def-column-vector) to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. So the smallest [ratio](https://morrison-lab.github.io/mds/algebra-sums.html#def-ratio) in [Theorem 2](#thm-smallest-stretch) is positive, and that ratio is $\sigma_p$.
>
> Every nonzero vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \in \mathbb{R}^p$ is $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ for one nonzero $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, namely $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$. Then
>
> $$\begin{aligned}
> \mathopen{}\left\lVert{\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\right\rVert\mathclose{}_2
> &= \max_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}} \frac{\mathopen{}\left\lVert{\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}\right\rVert\mathclose{}}
> && \text{(definition)}
> \\
> &= \max_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}} \frac{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}
> && \text{(substitute)}
> \\
> &= \frac{1}{\sigma_p}
> && \text{(}\href{#thm-smallest-stretch}{\text{Theorem~2}}\text{)}
> \end{aligned}
> \tag{12}$$
>
> The last step holds because the largest value of a ratio is one over the smallest value of the ratio turned upside down.

> **NOTE:**
>
> **Example 5 (The operator norm of an inverse)**  
>
> [Example 10 in Definite Matrices](linear-algebra-definite-matrices.llms.md#exm-pd-inverse) finds the [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) of $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. The smallest [singular value](linear-algebra-decompositions.llms.md#def-singular-values) of $\mathbf{A}$ is $1$ ([Example 4](#exm-smallest-stretch)), so the inverse has [operator norm](#def-operator-norm) $1$, as [Corollary 2](#cor-operator-norm-inverse) shows. The [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = (1, -1)$ reaches this [ratio](https://morrison-lab.github.io/mds/algebra-sums.html#def-ratio), because the inverse leaves it as it is:
>
> $$\begin{aligned}
> {\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}
> &= \frac{1}{3} \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} \begin{bmatrix} 1 \\ -1 \end{bmatrix}
> && \text{(insert)}
> \\
> &= \frac{1}{3} \begin{bmatrix} 3 \\ -3 \end{bmatrix}
> && \text{(multiply)}
> \\
> &= \begin{bmatrix} 1 \\ -1 \end{bmatrix}
> && \text{(divide)}
> \end{aligned}
> \tag{13}$$

> **NOTE:**
>
> **Corollary 3 (The condition number of an invertible matrix is the product of two operator norms)** Let $\mathbf{A}$ be a $p \times p$ [invertible matrix](linear-algebra-special-matrices.llms.md#def-invertible-matrix) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) entries. Its [condition number](linear-algebra-definite-matrices.llms.md#def-matrix-condition-number) is its [operator norm](#def-operator-norm) times the operator norm of its [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse):
>
> $$\kappa(\mathbf{A}) = \mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_2 \mathopen{}\left\lVert{\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\right\rVert\mathclose{}_2.
> \tag{14}$$

> **NOTE:**
>
> *Proof*. In [Definition 3 in Definite Matrices](linear-algebra-definite-matrices.llms.md#def-matrix-condition-number), the [condition number](linear-algebra-definite-matrices.llms.md#def-matrix-condition-number) is $\sigma_1 / \sigma_p$, the largest [singular value](linear-algebra-decompositions.llms.md#def-singular-values) over the smallest. [Theorem 1](#thm-operator-norm-svd) gives $\sigma_1$ as the first factor in [Equation 14](#eq-condition-number-norms), and [Corollary 2](#cor-operator-norm-inverse) gives $1 / \sigma_p$ as the second.

> **NOTE:**
>
> **Example 6 (A condition number from two operator norms)**  
>
> For $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$, [Example 1](#exm-operator-norm) gives $\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_2 = 3$ and [Example 5](#exm-operator-norm-inverse) gives $\mathopen{}\left\lVert{\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\right\rVert\mathclose{}_2 = 1$. Their product is the [condition number](linear-algebra-definite-matrices.llms.md#def-matrix-condition-number), as [Corollary 3](#cor-condition-number-norms) shows:
>
> $$\begin{aligned}
> \kappa(\mathbf{A})
> &= 3 \cdot 1
> \\
> &= 3
> \end{aligned}
> \tag{15}$$
>
> [Example 7 in Definite Matrices](linear-algebra-definite-matrices.llms.md#exm-condition-number) finds the same number from the [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue).

# 3 Changes in the solution of a linear system

> **NOTE:**
>
> **Theorem 3 (The relative change of the solution of a linear system is at most the condition number times the relative change of the right-hand side)** Let $\mathbf{A}$ be a $p \times p$ [invertible matrix](linear-algebra-special-matrices.llms.md#def-invertible-matrix) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) entries, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ be the [solution of the linear system](linear-algebra-matrix-multiplication.llms.md#def-linear-system) $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$, where the right-hand side is a nonzero [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$. Change that side to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}}$ be the new [solution](linear-algebra-matrix-multiplication.llms.md#def-linear-system). The relative change of the solution is at most the [condition number](linear-algebra-definite-matrices.llms.md#def-matrix-condition-number) times the relative change of the right-hand side [\[2, Lecture 12\]](#ref-trefethen1997numerical):
>
> $$\frac{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}
> \le \kappa(\mathbf{A}) \cdot\frac{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}\right\rVert\mathclose{}}.
> \tag{16}$$

> **NOTE:**
>
> *Proof*. Subtract $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ from $\mathbf{A}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}}\right)\mathclose{} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}$. What is left is $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}$. Multiply it by ${\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}$:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}} = {\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}. \tag{17}$$
>
> Use [Corollary 1](#cor-operator-norm-bound) twice, first for ${\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}$ and then for $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}}\right\rVert\mathclose{} &\le \mathopen{}\left\lVert{\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\right\rVert\mathclose{}_2 \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}\right\rVert\mathclose{}
> \\
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}\right\rVert\mathclose{} &\le \mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_2 \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> \end{aligned}
> \tag{18}$$
>
> The [lengths](linear-algebra-orthogonality.llms.md#def-euclidean-norm) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ are positive, because $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ is not $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ and $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Divide the second bound by $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}\right\rVert\mathclose{}$. Then
>
> $$\begin{aligned}
> \frac{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}
> &\le \mathopen{}\left\lVert{\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\right\rVert\mathclose{}_2 \cdot\frac{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}
> && \text{(first bound)}
> \\
> &\le \mathopen{}\left\lVert{\mathopen{}\left(\mathbf{A}\right)\mathclose{}}^{-1}\right\rVert\mathclose{}_2 \mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_2 \cdot\frac{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}\right\rVert\mathclose{}}
> && \text{(second bound)}
> \\
> &= \kappa(\mathbf{A}) \cdot\frac{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}\right\rVert\mathclose{}}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}\right\rVert\mathclose{}}
> && \text{(}\href{#cor-condition-number-norms}{\text{Corollary~3}}\text{)}
> \end{aligned}
> \tag{19}$$

> **NOTE:**
>
> **Example 7 (Rounding the normal equations changes a parabola’s coefficients by more than half)** R’s `women` data hold the [average](linear-algebra-vectors.llms.md#def-mean) body weight, in pounds, of American women aged 30 to 39 at each of 15 heights, in inches. Fit a parabola: at height $h$, the predicted weight is $c_0 + c_1 h + c_2 h^2$. Let $\mathbf{X}$ have the [rows](linear-algebra-matrices.llms.md#def-matrix-row) $(1, h, h^2)$, one for each height. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ hold the weights. The [least squares](linear-algebra-least-squares.llms.md#def-least-squares) [coefficients](linear-algebra-vectors.llms.md#def-lincom-coefficient) solve the [normal equations](linear-algebra-least-squares.llms.md#def-normal-equations) ${\mathbf{X}}^{\top} \mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = {\mathbf{X}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$, a [linear system](linear-algebra-matrix-multiplication.llms.md#def-linear-system) with a $3 \times 3$ [matrix](linear-algebra-matrices.llms.md#def-matrix). The code solves this [system](linear-algebra-matrix-multiplication.llms.md#def-linear-system), rounds the right-hand side to five significant digits, and solves it again:
>
> ## R
>
> Show code
>
> ``` downlit
> x_women <- cbind(1, women$height, women$height^2)
> gram_women <- crossprod(x_women)
> b_women <- crossprod(x_women, women$weight)
> b_rounded <- signif(b_women, 5)
> c_women <- solve(gram_women, b_women)
> c_rounded <- solve(gram_women, b_rounded)
> cbind(b_women, b_rounded)
> #>         [,1]    [,2]
> #> [1,]    2051    2051
> #> [2,]  134281  134280
> #> [3,] 8829683 8829700
> cbind(c_women, c_rounded)
> #>              [,1]        [,2]
> #> [1,] 261.87818359 411.9966387
> #> [2,]  -7.34831933 -11.9842437
> #> [3,]   0.08306399   0.1186975
>
> # relative changes, and the condition number
> length_of <- function(v) sqrt(sum(v^2))
> rel_b <- length_of(b_rounded - b_women) / length_of(b_women)
> rel_c <- length_of(c_rounded - c_women) / length_of(c_women)
> sv_gram <- svd(gram_women)$d
> condition <- sv_gram[1] / sv_gram[3]
> c(rel_b, rel_c, condition, condition * rel_b)
> #> [1] 1.928429e-06 5.732853e-01 1.184447e+12 2.284123e+06
> ```
>
> ## Python
>
> Show code
>
> ``` python
> import numpy as np
>
> height = np.linspace(58, 72, num=15)
> shorter = [115, 117, 120, 123, 126, 129, 132, 135]
> taller = [139, 142, 146, 150, 154, 159, 164]
> weight = np.array(shorter + taller)
> ones = np.ones_like(height)
> x_women = np.column_stack([ones, height, height**2])
> gram_women = x_women.T @ x_women
> b_women = x_women.T @ weight
> b_rounded = np.array([float(f"{entry:.5g}") for entry in b_women])
> c_women = np.linalg.solve(gram_women, b_women)
> c_rounded = np.linalg.solve(gram_women, b_rounded)
> np.set_printoptions(suppress=True, precision=5)
> print(b_women)
> #> [   2051.  134281. 8829683.]
> print(b_rounded)
> #> [   2051.  134280. 8829700.]
> print(c_women)
> #> [261.87818  -7.34832   0.08306]
> print(c_rounded)
> #> [411.99664 -11.98424   0.1187 ]
>
> # relative changes, and the condition number
> b_change = np.linalg.norm(b_rounded - b_women)
> c_change = np.linalg.norm(c_rounded - c_women)
> rel_b = b_change / np.linalg.norm(b_women)
> rel_c = c_change / np.linalg.norm(c_women)
> condition = np.linalg.cond(gram_women)
> print(f"{rel_b:.3e}  {rel_c:.3e}")
> #> 1.928e-06  5.733e-01
> print(f"{condition:.3e}  {condition * rel_b:.3e}")
> #> 1.184e+12  2.284e+06
> ```
>
> Rounding changes the right-hand side by about $1.9$ parts in a million, and it changes the coefficients by 57%. The [condition number](linear-algebra-definite-matrices.llms.md#def-matrix-condition-number) is about $1.2 \times 10^{12}$, so [Theorem 3](#thm-relative-change-solution) allows even larger changes.
>
> [Figure 3](#fig-rounding-normal-equations) draws the two parabolas. At the heights in the data, they differ by at most 1.1 pounds, although the coefficients are far apart. The parabolas separate at heights below the data.
>
> Show code
>
> ``` downlit
> curve_height <- seq(40, 75, by = 0.5)
> curve_x <- cbind(1, curve_height, curve_height^2)
> parabolas <- tibble::tibble(
>   height = rep(curve_height, 2),
>   weight = c(curve_x %*% c_women, curve_x %*% c_rounded),
>   equations = rep(c("exact", "rounded"), each = length(curve_height))
> )
> parabolas |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = height, y = weight) +
>   ggplot2::geom_line(
>     ggplot2::aes(linetype = equations),
>     linewidth = 0.8
>   ) +
>   ggplot2::geom_point(data = women, size = 2) +
>   ggplot2::scale_linetype_manual(
>     values = c(exact = "solid", rounded = "dashed")
>   ) +
>   ggplot2::labs(x = "height (inches)", y = "weight (pounds)") +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![Weight in pounds against height in inches, from 40 to 75 inches. Fifteen points rise from 115 pounds at 58 inches to 164 at 72 inches. Both curves pass through the points and look like one curve there. Below 55 inches they separate: at 40 inches the solid curve is near 101 pounds and the dashed curve near 123.](linear-algebra-operator-norms_files/figure-html/fig-rounding-normal-equations-1.png)](linear-algebra-operator-norms_files/figure-html/fig-rounding-normal-equations-1.png "Figure 3: Parabolas from the exact normal equations (solid) and from the rounded ones (dashed), with the data as points.")
> >
> > Figure 3: Parabolas from the exact normal equations (solid) and from the rounded ones (dashed), with the data as points.

> **NOTE:**
>
> *Remark 2* (R’s [`lm()`](https://rdrr.io/r/stats/lm.html) does not solve the normal equations). [Theorem 4 in Definite Matrices](linear-algebra-definite-matrices.llms.md#thm-condition-number-gram) says that forming ${\mathbf{X}}^{\top} \mathbf{X}$ [squares](https://morrison-lab.github.io/mds/algebra-basics.html#def-square) the [condition number](linear-algebra-definite-matrices.llms.md#def-matrix-condition-number). In [Example 7](#exm-rounding-normal-equations), $\mathbf{X}$ itself has a condition number of about $1.1 \times 10^6$. R’s [`lm()`](https://rdrr.io/r/stats/lm.html) works with a factorization of $\mathbf{X}$ and never forms ${\mathbf{X}}^{\top} \mathbf{X}$, so it loses fewer digits.

# Definitions on this page

- [Definition 1 (Operator norm (spectral norm,](#def-operator-norm) $2$-norm of a matrix))

Back to top

## References

\[1\]

Wikipedia contributors, “Operator norm — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Operator_norm>

\[2\]

L. N. Trefethen and D. Bau III, *Numerical linear algebra*. SIAM, 1997. doi: [10.1137/1.9780898719574](https://doi.org/10.1137/1.9780898719574).
