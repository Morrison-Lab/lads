# Trace and Matrix Inner Product

Code

Published

Last modified: 2026-12-23 10:39:09 (PST)

# 1 The trace of a square matrix

> **NOTE:**
>
> **Definition 1 (Trace)** The **trace** [\[1\]](#ref-wikipedia_trace_linear_algebra) of a $p \times p$ [square matrix](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) $\mathbf{M}$ is the sum of its diagonal entries:
>
> $$\operatorname{tr}(\mathbf{M}) \stackrel{\text{def}}{=}\sum_{i=1}^pM_{ii}$$

> **NOTE:**
>
> **Example 1 (The trace of a** $2 \times 2$ matrix) $$\begin{aligned}
> {\operatorname{tr}\mathopen{}\left(\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}\right)\mathclose{}}
> &= 1 + 4 \\
> &= 5
> \end{aligned}$$

> **NOTE:**
>
> **Example 2 (The trace adds the diagonal entries only)** Take
>
> $$\mathbf{M} = \begin{bmatrix} 2 & 5 & 1 \\ 0 & 3 & 7 \\ 4 & 6 & -1 \end{bmatrix}.
> \tag{1}$$
>
> Its [trace](#def-trace) is the [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) of the three [diagonal entries](linear-algebra-matrix-multiplication.llms.md#def-diagonal-entry) shaded in [Figure 1](#fig-trace-diagonal):
>
> $$\begin{aligned}
> {\operatorname{tr}\mathopen{}\left(\mathbf{M}\right)\mathclose{}}
> &= 2 + 3 + (-1)
> && \text{(definition of the trace)}
> \\
> &= 4.
> && \text{(add)}
> \end{aligned}
> \tag{2}$$
>
> Changing any entry off the diagonal, such as the $5$ or the $7$, leaves the trace at $4$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > entries <- c(2, 0, 4, 5, 3, 6, 1, 7, -1)
> > cells <- tidyr::expand_grid(column = 1:3, row = 1:3) |>
> >   dplyr::mutate(entry = entries, on_diagonal = row == column)
> > shades <- c("TRUE" = "#E69F00", "FALSE" = "white")
> >
> > cells |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = column, y = row, fill = on_diagonal) +
> >   ggplot2::geom_tile(colour = "grey40") +
> >   ggplot2::geom_text(ggplot2::aes(label = entry), size = 6) +
> >   ggplot2::scale_y_reverse() +
> >   ggplot2::scale_fill_manual(values = shades, guide = "none") +
> >   ggplot2::coord_fixed() +
> >   ggplot2::theme_minimal() +
> >   ggplot2::theme(panel.grid = ggplot2::element_blank())
> > ```
> >
> > [![A 3 by 3 grid of the entries of M. The first row is 2, 5, 1, the second is 0, 3, 7, and the third is 4, 6, -1. The diagonal cells, from top left to bottom right, are shaded and hold 2, 3, and -1.](linear-algebra-trace_files/figure-html/trace-diagonal-plot-1.png)](linear-algebra-trace_files/figure-html/trace-diagonal-plot-1.png "Figure 1: The entries of \mathbf{M}, with the diagonal shaded. The trace adds the shaded entries only.")
> >
> > Figure 1: The entries of $\mathbf{M}$, with the [diagonal](linear-algebra-matrix-multiplication.llms.md#def-diagonal-entry) shaded. The [trace](#def-trace) adds the shaded entries only.

> **NOTE:**
>
> **Theorem 1 (The trace of a product does not depend on the order)** For an $m \times n$ matrix $\mathbf{A}$ and an $n \times m$ matrix $\mathbf{B}$:
>
> $${\operatorname{tr}\mathopen{}\left(\underbrace{\mathbf{A}\mathbf{B}}_{m \times m}\right)\mathclose{}}
> = {\operatorname{tr}\mathopen{}\left(\underbrace{\mathbf{B}\mathbf{A}}_{n \times n}\right)\mathclose{}}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> \operatorname{tr}(\mathbf{A}\mathbf{B})
> &= \sum_{i=1}^{m} (\mathbf{A}\mathbf{B})_{ii}
> && \text{(definition of the trace)}
> \\
> &= \sum_{i=1}^{m} \sum_{s=1}^{n} a_{is}\, b_{si}
> && \text{(definition of matrix multiplication)}
> \\
> &= \sum_{s=1}^{n} \sum_{i=1}^{m} a_{is}\, b_{si}
> && \text{(swap the order of two finite sums)}
> \\
> &= \sum_{s=1}^{n} \sum_{i=1}^{m} b_{si}\, a_{is}
> && \text{(multiplication of numbers is commutative)}
> \\
> &= \sum_{s=1}^{n} (\mathbf{B}\mathbf{A})_{ss}
> && \text{(definition of matrix multiplication)}
> \\
> &= \operatorname{tr}(\mathbf{B}\mathbf{A})
> && \text{(definition of the trace)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 3 (Traces of the two products of a** $2 \times 3$ and a $3 \times 2$ matrix) Let
>
> $$\mathbf{A} = \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 3 \end{bmatrix}
> \qquad
> \mathbf{B} = \begin{bmatrix} 1 & 0 \\ 2 & 1 \\ 0 & 1 \end{bmatrix}$$
>
> The products are
>
> $$\mathbf{A}\mathbf{B} = \begin{bmatrix} 5 & 2 \\ 2 & 4 \end{bmatrix}
> \qquad
> \mathbf{B}\mathbf{A} = \begin{bmatrix} 1 & 2 & 0 \\ 2 & 5 & 3 \\ 0 & 1 & 3 \end{bmatrix}$$
>
> The trace needs only the diagonal entries. For $\mathbf{A}\mathbf{B}$, which is $2 \times 2$:
>
> $$\begin{aligned}
> \operatorname{tr}(\mathbf{A}\mathbf{B})
> &= (\mathbf{A}\mathbf{B})_{11} + (\mathbf{A}\mathbf{B})_{22}
> && \text{(definition of the trace)}
> \\
> &= (1 \cdot 1 + 2 \cdot 2 + 0 \cdot 0) + (0 \cdot 0 + 1 \cdot 1 + 3 \cdot 1)
> && \text{(definition of matrix multiplication)}
> \\
> &= (1 + 4 + 0) + (0 + 1 + 3)
> && \text{(multiply)}
> \\
> &= 5 + 4
> && \text{(add within each entry)}
> \\
> &= 9
> && \text{(add)}
> \end{aligned}$$
>
> For $\mathbf{B}\mathbf{A}$, which is $3 \times 3$:
>
> $$\begin{aligned}
> \operatorname{tr}(\mathbf{B}\mathbf{A})
> &= (\mathbf{B}\mathbf{A})_{11} + (\mathbf{B}\mathbf{A})_{22} + (\mathbf{B}\mathbf{A})_{33}
> && \text{(definition of the trace)}
> \\
> &= (1 \cdot 1 + 0 \cdot 0) + (2 \cdot 2 + 1 \cdot 1) + (0 \cdot 0 + 1 \cdot 3)
> && \text{(definition of matrix multiplication)}
> \\
> &= (1 + 0) + (4 + 1) + (0 + 3)
> && \text{(multiply)}
> \\
> &= 1 + 5 + 3
> && \text{(add within each entry)}
> \\
> &= 9
> && \text{(add)}
> \end{aligned}$$
>
> The products have different sizes, but their traces agree.

> **NOTE:**
>
> *Remark 1* (Moving a factor of a triple product). Let $\mathbf{A}$ be $m \times n$, $\mathbf{B}$ be $n \times k$, and $\mathbf{C}$ be $k \times m$, so that $\mathbf{A}\mathbf{B}$ is $m \times k$ and $\mathbf{A}\mathbf{B}\mathbf{C}$ is square. Applying [Theorem 1](#thm-trace-cyclic) to the $m \times k$ matrix $\mathbf{A}\mathbf{B}$ and the $k \times m$ matrix $\mathbf{C}$ moves the last factor of the triple product to the front [\[2, Ch. 1\]](#ref-banerjee2014linear), Theorem 1.5 and eq. 1.17, p. 19:
>
> $$\begin{aligned}
> \operatorname{tr}(\mathbf{A}\mathbf{B}\mathbf{C})
> &= {\operatorname{tr}\mathopen{}\left((\mathbf{A}\mathbf{B})\,\mathbf{C}\right)\mathclose{}}
> && \text{(matrix multiplication is associative)}
> \\
> &= {\operatorname{tr}\mathopen{}\left(\mathbf{C}\,(\mathbf{A}\mathbf{B})\right)\mathclose{}}
> && \text{(the theorem, applied to the two factors } \mathbf{A}\mathbf{B} \text{ and } \mathbf{C} \text{)}
> \\
> &= \operatorname{tr}(\mathbf{C}\mathbf{A}\mathbf{B})
> && \text{(matrix multiplication is associative)}
> \end{aligned}$$
>
> For example, let
>
> $$\mathbf{A} = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix}
> \qquad
> \mathbf{B} = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}
> \qquad
> \mathbf{C} = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$$
>
> Then
>
> $$\mathbf{A}\mathbf{B}
> = \begin{bmatrix} 1 \cdot 1 + 2 \cdot 1 & 1 \cdot 0 + 2 \cdot 1 \\ 0 \cdot 1 + 1 \cdot 1 & 0 \cdot 0 + 1 \cdot 1 \end{bmatrix}
> = \begin{bmatrix} 3 & 2 \\ 1 & 1 \end{bmatrix}
> \qquad
> \mathbf{C}\mathbf{A}
> = \begin{bmatrix} 0 \cdot 1 + 1 \cdot 0 & 0 \cdot 2 + 1 \cdot 1 \\ 1 \cdot 1 + 0 \cdot 0 & 1 \cdot 2 + 0 \cdot 1 \end{bmatrix}
> = \begin{bmatrix} 0 & 1 \\ 1 & 2 \end{bmatrix}$$
>
> so
>
> $$(\mathbf{A}\mathbf{B})\,\mathbf{C}
> = \begin{bmatrix} 3 \cdot 0 + 2 \cdot 1 & 3 \cdot 1 + 2 \cdot 0 \\ 1 \cdot 0 + 1 \cdot 1 & 1 \cdot 1 + 1 \cdot 0 \end{bmatrix}
> = \begin{bmatrix} 2 & 3 \\ 1 & 1 \end{bmatrix}
> \qquad
> (\mathbf{C}\mathbf{A})\,\mathbf{B}
> = \begin{bmatrix} 0 \cdot 1 + 1 \cdot 1 & 0 \cdot 0 + 1 \cdot 1 \\ 1 \cdot 1 + 2 \cdot 1 & 1 \cdot 0 + 2 \cdot 1 \end{bmatrix}
> = \begin{bmatrix} 1 & 1 \\ 3 & 2 \end{bmatrix}$$
>
> and both traces are the same:
>
> $$\begin{aligned}
> \operatorname{tr}(\mathbf{A}\mathbf{B}\mathbf{C}) &= 2 + 1 \\
> &= 3
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> \operatorname{tr}(\mathbf{C}\mathbf{A}\mathbf{B}) &= 1 + 2 \\
> &= 3.
> \end{aligned}$$

> **NOTE:**
>
> **Theorem 2 (The trace of an outer product is a dot product)** For two vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ with the same number $n$ of entries, the [trace](#def-trace) of the [outer product](linear-algebra-orthonormal-bases.llms.md#def-outer-product) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}$ and the [dot product](linear-algebra-vectors.llms.md#def-dot-product) ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ are the same number:
>
> $${\operatorname{tr}\mathopen{}\left(\underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}}_{n \times n}\right)\mathclose{}}
> = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\operatorname{tr}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\right)\mathclose{}}
> &= \sum_{i=1}^{n} \mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\right)\mathclose{}_{ii}
> && \text{(definition of the trace)}
> \\
> &= \sum_{i=1}^{n} u_i v_i
> && \text{(entries of an outer product)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
> && \text{(definition of the dot product)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 4 (The trace of an outer product)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}} = (1, 2)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = (3, 4)$, [the remark on outer and dot products](linear-algebra-orthonormal-bases.llms.md#rem-outer-vs-dot-product) found the [outer product](linear-algebra-orthonormal-bases.llms.md#def-outer-product) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}}^{\top}$ and the [dot product](linear-algebra-vectors.llms.md#def-dot-product) ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = 11$. The [trace](#def-trace) of the outer product is
>
> $$\begin{aligned}
> {\operatorname{tr}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}}^{\top}\right)\mathclose{}}
> &= {\operatorname{tr}\mathopen{}\left(\begin{bmatrix} 3 & 4 \\ 6 & 8 \end{bmatrix}\right)\mathclose{}}
> && \text{(the outer product found in the remark)}
> \\
> &= 3 + 8
> && \text{(definition of the trace)}
> \\
> &= 11
> && \text{(add)}
> \end{aligned}$$
>
> The trace and the dot product are the same number, as [Theorem 2](#thm-outer-product-trace) says.

> **NOTE:**
>
> **Corollary 1 (The trace of a self outer product is a squared norm)** For a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, the [trace](#def-trace) of the [self outer product](linear-algebra-orthonormal-bases.llms.md#def-self-outer-product) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}$ and the [square](https://morrison-lab.github.io/mds/algebra-basics.html#def-square) of the [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm) $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$ are the same number:
>
> $${\operatorname{tr}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\right)\mathclose{}} = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\operatorname{tr}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\right)\mathclose{}}
> &= {\operatorname{tr}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\right)\mathclose{}}
> && \text{(definition of the self outer product)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(the trace of an outer product is a dot product)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2
> && \text{(the Euclidean norm from the dot product, squared)}
> \end{aligned}$$
>
> The second step is [Theorem 2](#thm-outer-product-trace), with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ in place of both $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$. The third step takes the [square](https://morrison-lab.github.io/mds/algebra-basics.html#def-square) of both sides of [the formula for the Euclidean norm from the dot product](linear-algebra-orthogonality.llms.md#thm-norm-dot-product).

> **NOTE:**
>
> **Example 5 (The trace of a self outer product)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2)$, [the example of a self outer product](linear-algebra-orthonormal-bases.llms.md#exm-self-outer-product) found $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$. Its [trace](#def-trace) and the squared [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ are
>
> $$\begin{aligned}
> {\operatorname{tr}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\right)\mathclose{}}
> &= 1 + 4
> && \text{(definition of the trace)}
> \\
> &= 5
> && \text{(add)}
> \\
> &= 1^2 + 2^2
> && \text{(write each diagonal entry as a square)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2
> && \text{(definition of the Euclidean norm, squared)}
> \end{aligned}$$
>
> as [Corollary 1](#cor-self-outer-product-trace) says.

# 2 Matrix inner product and Frobenius norm

> **NOTE:**
>
> **Definition 2 (Matrix inner product)** The **inner product** of two $n \times p$ matrices $\mathbf{A}$ and $\mathbf{B}$ is
>
> $${\mathopen{}\left\langle \mathbf{A}, \mathbf{B}\right\rangle\mathclose{}}
> \stackrel{\text{def}}{=}
> {\operatorname{tr}\mathopen{}\left(\underbrace{{\mathbf{A}}^{\top}\mathbf{B}}_{p \times p}\right)\mathclose{}}$$

Banerjee and Roy [\[2, Ch. 15\]](#ref-banerjee2014linear), eq. 15.7, p. 491 defines the same inner product on $n \times p$ matrices with the trace.

> **NOTE:**
>
> **Theorem 3 (The matrix inner product multiplies matching entries)** For two $n \times p$ matrices $\mathbf{A}$ and $\mathbf{B}$:
>
> $${\mathopen{}\left\langle \mathbf{A}, \mathbf{B}\right\rangle\mathclose{}} = \sum_{i=1}^n\sum_{j=1}^pa_{ij}\, b_{ij}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\mathopen{}\left\langle \mathbf{A}, \mathbf{B}\right\rangle\mathclose{}}
> &= \operatorname{tr}({\mathbf{A}}^{\top}\mathbf{B})
> && \text{(definition of the inner product)}
> \\
> &= \sum_{j=1}^p({\mathbf{A}}^{\top}\mathbf{B})_{jj}
> && \text{(definition of the trace)}
> \\
> &= \sum_{j=1}^p\sum_{i=1}^n({\mathbf{A}}^{\top})_{ji}\, b_{ij}
> && \text{(definition of matrix multiplication)}
> \\
> &= \sum_{j=1}^p\sum_{i=1}^na_{ij}\, b_{ij}
> && \text{(definition of the transpose)}
> \\
> &= \sum_{i=1}^n\sum_{j=1}^pa_{ij}\, b_{ij}
> && \text{(swap the order of two finite sums)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 6 (The inner product of two** $2 \times 2$ matrices) Let
>
> $$\mathbf{A} = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}
> \qquad
> \mathbf{B} = \begin{bmatrix} 0 & 1 \\ -1 & 2 \end{bmatrix}$$
>
> From [Definition 2](#def-matrix-inner-product):
>
> $$\begin{aligned}
> {\mathopen{}\left\langle \mathbf{A}, \mathbf{B}\right\rangle\mathclose{}}
> &= {\operatorname{tr}\mathopen{}\left({\mathbf{A}}^{\top}\mathbf{B}\right)\mathclose{}}
> && \text{(definition of the inner product)}
> \\
> &= {\operatorname{tr}\mathopen{}\left(
> {\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}}^{\top}
> \begin{bmatrix} 0 & 1 \\ -1 & 2 \end{bmatrix}
> \right)\mathclose{}}
> && \text{(substitute)}
> \\
> &= {\operatorname{tr}\mathopen{}\left(
> \begin{bmatrix} 1 & 3 \\ 2 & 4 \end{bmatrix}
> \begin{bmatrix} 0 & 1 \\ -1 & 2 \end{bmatrix}
> \right)\mathclose{}}
> && \text{(definition of the transpose)}
> \\
> &= {\operatorname{tr}\mathopen{}\left(\begin{bmatrix} -3 & 7 \\ -4 & 10 \end{bmatrix}\right)\mathclose{}}
> && \text{(multiply)}
> \\
> &= -3 + 10
> && \text{(definition of the trace)}
> \\
> &= 7
> && \text{(add)}
> \end{aligned}$$
>
> From [Theorem 3](#thm-matrix-inner-product-entries):
>
> $$\begin{aligned}
> {\mathopen{}\left\langle \mathbf{A}, \mathbf{B}\right\rangle\mathclose{}}
> &= 1 \cdot 0 + 2 \cdot 1 + 3 \cdot(-1) + 4 \cdot 2
> && \text{(multiply matching entries and add)}
> \\
> &= 0 + 2 - 3 + 8
> && \text{(multiply)}
> \\
> &= 7
> && \text{(add)}
> \end{aligned}$$

> **NOTE:**
>
> *Remark 2* (The matrix inner product as a dot product). [Theorem 3](#thm-matrix-inner-product-entries) says that the matrix inner product is the dot product ([Definition 10 in Vectors](linear-algebra-vectors.llms.md#def-dot-product)) of the two matrices’ entries, each listed as one vector of length $np$, with both matrices’ entries listed in the same order.
>
> For example, listing the entries of $\mathbf{A}$ and $\mathbf{B}$ in [Example 6](#exm-matrix-inner-product) row by row gives $(1, 2, 3, 4)$ and $(0, 1, -1, 2)$, and
>
> $$\begin{aligned}
> (1, 2, 3, 4) \cdot (0, 1, -1, 2) &= 7 \\
> &= {\mathopen{}\left\langle \mathbf{A}, \mathbf{B}\right\rangle\mathclose{}}.
> \end{aligned}$$

> **NOTE:**
>
> **Definition 3 (Frobenius norm)** The **Frobenius norm** [\[3\]](#ref-wikipedia_frobenius_norm) of an $n \times p$ matrix $\mathbf{A}$ is
>
> $$\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_F \stackrel{\text{def}}{=}\sqrt{{\mathopen{}\left\langle \mathbf{A}, \mathbf{A}\right\rangle\mathclose{}}}$$
>
> where ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ is the matrix inner product ([Definition 2](#def-matrix-inner-product)).

> **NOTE:**
>
> **Example 7 (The Frobenius norm of a** $2 \times 2$ matrix) For $\mathbf{A} = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_F
> &= \sqrt{{\mathopen{}\left\langle \mathbf{A}, \mathbf{A}\right\rangle\mathclose{}}}
> && \text{(definition of the Frobenius norm)}
> \\
> &= \sqrt{1 \cdot 1 + 2 \cdot 2 + 3 \cdot 3 + 4 \cdot 4}
> && \text{(sum of products of matching entries)}
> \\
> &= \sqrt{1 + 4 + 9 + 16}
> && \text{(multiply)}
> \\
> &= \sqrt{30}
> && \text{(add)}
> \end{aligned}$$
>
> The second step is [Theorem 3](#thm-matrix-inner-product-entries).

> **NOTE:**
>
> *Remark 3* (The Frobenius norm is the Euclidean norm of the entries). By [Theorem 3](#thm-matrix-inner-product-entries), $\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_F^2 = \sum_{i=1}^n\sum_{j=1}^pa_{ij}^2$, a sum of squares, so the square root is always defined. $\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_F$ is the Euclidean norm ([Definition 2 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#def-euclidean-norm)) of the entries of $\mathbf{A}$, listed as one vector of length $np$ [\[2, Ch. 15\]](#ref-banerjee2014linear), Definition 15.4, p. 492.
>
> For example, listing the entries of $\mathbf{A}$ in [Example 7](#exm-frobenius-norm) row by row gives the vector $(1, 2, 3, 4)$ of length $2 \cdot 2 = 4$, and
>
> $$\begin{aligned}
> \mathopen{}\left\lVert(1, 2, 3, 4)\right\rVert\mathclose{} &= \sqrt{1 + 4 + 9 + 16} \\
> &= \sqrt{30} \\
> &= \mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_F.
> \end{aligned}$$

> **NOTE:**
>
> **Theorem 4 (The squared Frobenius norm adds up the squared column norms)** If $\mathbf{A}$ is an $n \times p$ matrix with columns $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_p$, then
>
> $$\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_F^2 = \sum_{j=1}^p\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_j\right\rVert\mathclose{}^2.$$

> **NOTE:**
>
> *Proof*. Entry $i$ of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_j$ is $a_{ij}$, so
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_F^2
> &= \sum_{i=1}^n\sum_{j=1}^pa_{ij}^2
> && \text{(}\href{#rem-frobenius-norm-entries}{\text{Remark~3}}\text{)}
> \\
> &= \sum_{j=1}^p\sum_{i=1}^na_{ij}^2
> && \text{(swap the order of two finite sums)}
> \\
> &= \sum_{j=1}^p\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_j\right\rVert\mathclose{}^2
> && \text{(}\href{linear-algebra-orthogonality.html#def-euclidean-norm}{\text{Definition~2 in Orthogonality, Length, and Distance}}\text{, applied to each column)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 8 (The Frobenius norm of a** $2 \times 2$ matrix, column by column) The matrix $\mathbf{A} = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ in [Example 7](#exm-frobenius-norm) has columns $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_1 = (1, 3)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_2 = (2, 4)$, so
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_F^2
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_1\right\rVert\mathclose{}^2 + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_2\right\rVert\mathclose{}^2
> && \text{(}\href{#thm-frobenius-norm-columns}{\text{Theorem~4}}\text{)}
> \\
> &= (1^2 + 3^2) + (2^2 + 4^2)
> && \text{(definition of the norm)}
> \\
> &= 10 + 20
> && \text{(square and add)}
> \\
> &= 30
> && \text{(add)}
> \end{aligned}$$
>
> which matches $\mathopen{}\left\lVert\mathbf{A}\right\rVert\mathclose{}_F = \sqrt{30}$ from [Example 7](#exm-frobenius-norm).

# Definitions on this page

- [Definition 1 (Trace)](#def-trace)
- [Definition 2 (Matrix inner product)](#def-matrix-inner-product)
- [Definition 3 (Frobenius norm)](#def-frobenius-norm)

Back to top

## References

\[1\]

Wikipedia contributors, “Trace (linear algebra) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Trace_(linear_algebra)>

\[2\]

S. Banerjee and A. Roy, *Linear algebra and matrix analysis for statistics*, vol. 181. Crc Press Boca Raton, 2014. Available: <https://www.routledge.com/Linear-Algebra-and-Matrix-Analysis-for-Statistics/Banerjee-Roy/p/book/9781420095388>

\[3\]

Wikipedia contributors, “Frobenius norm — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Frobenius_norm>
