# Transposes of Sums and Products

Code

Published

Last modified: 2026-12-24 07:47:19 (PST)

# 1 Transpose of a sum

> **NOTE:**
>
> **Theorem 1 (Transpose of a sum)** For $m \times n$ matrices $\mathbf{A}$ and $\mathbf{B}$:
>
> $${(\mathbf{A} + \mathbf{B})}^{\top} = {\mathbf{A}}^{\top} + {\mathbf{B}}^{\top}$$
>
> In particular, for column vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ of the same length:
>
> $${(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})}^{\top} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} + {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}^{\top}$$

> **NOTE:**
>
> *Proof*. Entry $(i, j)$ of each side:
>
> $$\begin{aligned}
> \mathopen{}\left[{(\mathbf{A} + \mathbf{B})}^{\top}\right]\mathclose{}_{ij}
> &= (\mathbf{A} + \mathbf{B})_{ji}
> && \text{(definition of the transpose)}
> \\
> &= a_{ji} + b_{ji}
> && \text{(definition of matrix addition)}
> \\
> &= ({\mathbf{A}}^{\top})_{ij} + ({\mathbf{B}}^{\top})_{ij}
> && \text{(definition of the transpose)}
> \\
> &= \mathopen{}\left[{\mathbf{A}}^{\top} + {\mathbf{B}}^{\top}\right]\mathclose{}_{ij}
> && \text{(definition of matrix addition)}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 1 (Transposing a sum of two matrices)** [Theorem 1](#thm-transpose-sum) lets a [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) be taken before or after adding, whichever is less work. Let
>
> $$\mathbf{A} = \begin{bmatrix}1 & 2 & 0 \\ 3 & -1 & 4\end{bmatrix},
> \qquad
> \mathbf{B} = \begin{bmatrix}0 & 1 & 1 \\ 2 & 2 & -3\end{bmatrix}.$$
>
> Find ${(\mathbf{A} + \mathbf{B})}^{\top}$.
>
> > **TIP:**
> >
> > Add first with [Definition 8 in Matrices](linear-algebra-matrices.llms.md#def-matrix-addition), then take the [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose).

> **NOTE:**
>
> *Solution 1*. Adding entry by entry,
>
> $$\mathbf{A} + \mathbf{B} = \begin{bmatrix}1 & 3 & 1 \\ 5 & 1 & 1\end{bmatrix},$$
>
> so
>
> $${(\mathbf{A} + \mathbf{B})}^{\top} = \begin{bmatrix}1 & 5 \\ 3 & 1 \\ 1 & 1\end{bmatrix}.$$
>
> By [Theorem 1](#thm-transpose-sum), adding ${\mathbf{A}}^{\top} = \begin{bmatrix}1 & 3 \\ 2 & -1 \\ 0 & 4\end{bmatrix}$ and ${\mathbf{B}}^{\top} = \begin{bmatrix}0 & 2 \\ 1 & 2 \\ 1 & -3\end{bmatrix}$ gives the same [matrix](linear-algebra-matrices.llms.md#def-matrix).

# 2 Transpose of a product

> **NOTE:**
>
> **Theorem 2 (Transpose of a product)** For an $m \times k$ matrix $\mathbf{A}$ and a $k \times n$ matrix $\mathbf{B}$:
>
> $$\underbrace{{(\mathbf{A}\mathbf{B})}^{\top}}_{n \times m}
> = \underbrace{{\mathbf{B}}^{\top}}_{n \times k}\,\underbrace{{\mathbf{A}}^{\top}}_{k \times m}$$

> **NOTE:**
>
> *Proof*. Entry $(i, j)$ of each side:
>
> $$\begin{aligned}
> \mathopen{}\left[{(\mathbf{A}\mathbf{B})}^{\top}\right]\mathclose{}_{ij}
> &= (\mathbf{A}\mathbf{B})_{ji}
> && \text{(definition of the transpose)}
> \\
> &= \sum_{s=1}^{k} a_{js}\, b_{si}
> && \text{(definition of matrix multiplication)}
> \\
> &= \sum_{s=1}^{k} ({\mathbf{B}}^{\top})_{is}\, ({\mathbf{A}}^{\top})_{sj}
> && \text{(definition of the transpose; reorder each product)}
> \\
> &= \mathopen{}\left[{\mathbf{B}}^{\top}\,{\mathbf{A}}^{\top}\right]\mathclose{}_{ij}
> && \text{(definition of matrix multiplication)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 1 (One entry of a product and of its transpose)** Take
>
> $$\mathbf{A} = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 0 & 1 \end{bmatrix},
> \qquad
> \mathbf{B} = \begin{bmatrix} 2 & 1 \\ 0 & 4 \\ 1 & 5 \end{bmatrix}.
> \tag{1}$$
>
> Entry $(1, 2)$ of the [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) $\mathbf{A}\mathbf{B}$ is the [dot product](linear-algebra-vectors.llms.md#def-dot-product) of the first [row of](linear-algebra-matrices.llms.md#def-matrix-row) $\mathbf{A}$ with the second [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{B}$:
>
> $$\begin{aligned}
> (\mathbf{A}\mathbf{B})_{12}
> &= 1 \cdot 1 + 2 \cdot 4 + 0 \cdot 5
> && \text{(definition of matrix multiplication)}
> \\
> &= 9.
> && \text{(multiply and add)}
> \end{aligned}
> \tag{2}$$
>
> [Transposing](linear-algebra-matrices.llms.md#def-matrix-transpose) turns that column of $\mathbf{B}$ into row $2$ of ${\mathbf{B}}^{\top}$, and that row of $\mathbf{A}$ into column $1$ of ${\mathbf{A}}^{\top}$. So the same numbers are multiplied and added at entry $(2, 1)$ of ${\mathbf{B}}^{\top}\,{\mathbf{A}}^{\top}$:
>
> $$\begin{aligned}
> ({\mathbf{B}}^{\top}\,{\mathbf{A}}^{\top})_{21}
> &= 1 \cdot 1 + 4 \cdot 2 + 5 \cdot 0
> && \text{(definition of matrix multiplication)}
> \\
> &= 9.
> && \text{(multiply and add)}
> \end{aligned}
> \tag{3}$$
>
> By the definition of the transpose, entry $(2, 1)$ of ${(\mathbf{A}\mathbf{B})}^{\top}$ is $(\mathbf{A}\mathbf{B})_{12}$, which is also $9$. So ${(\mathbf{A}\mathbf{B})}^{\top}$ and ${\mathbf{B}}^{\top}\,{\mathbf{A}}^{\top}$ agree in this entry, as [Theorem 2](#thm-transpose-product) says they do in every entry.
>
> [Figure 1](#fig-transpose-product) shades both computations.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > entries_a <- c(1, 3, 2, 0, 0, 1)
> > entries_b <- c(2, 0, 1, 1, 4, 5)
> > mat_a <- matrix(entries_a, nrow = 2)
> > mat_b <- matrix(entries_b, nrow = 3)
> > mat_ab <- mat_a %*% mat_b
> > trans_a <- t(mat_a)
> > trans_b <- t(mat_b)
> > trans_ab <- trans_b %*% trans_a
> > matrices <- list(mat_a, mat_b, mat_ab, trans_b, trans_a, trans_ab)
> > panel_names <- c("A", "B", "A~B", "B^T", "A^T", "B^T~A^T")
> > panel_order <- factor(panel_names, levels = panel_names)
> > # The shaded row and column of each panel; NA shades every row or column.
> > shaded_rows <- c(1, NA, 1, 2, NA, 2)
> > shaded_columns <- c(NA, 2, 2, NA, 1, 1)
> > panels <- tibble::tibble(
> >   panel = panel_order,
> >   mat = matrices,
> >   shaded_row = shaded_rows,
> >   shaded_column = shaded_columns
> > )
> > cells <- panels |>
> >   dplyr::rowwise(panel, shaded_row, shaded_column) |>
> >   dplyr::reframe(
> >     row = as.vector(row(mat)),
> >     column = as.vector(col(mat)),
> >     entry = as.vector(mat)
> >   ) |>
> >   dplyr::mutate(
> >     in_row = is.na(shaded_row) | row == shaded_row,
> >     in_column = is.na(shaded_column) | column == shaded_column,
> >     is_shaded = in_row & in_column,
> >     row = as.character(row),
> >     column = as.character(column)
> >   )
> > shades <- c("TRUE" = "#E69F00", "FALSE" = "white")
> > # No tick labels: the panels differ in size, so shared ticks would number
> > # rows and columns that the smaller matrices do not have.
> > blank <- ggplot2::element_blank()
> > large_text <- ggplot2::element_text(size = 13)
> >
> > cells |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = column, y = row, fill = is_shaded) +
> >   ggplot2::geom_tile(colour = "grey40") +
> >   ggplot2::geom_text(ggplot2::aes(label = entry), size = 5) +
> >   ggplot2::facet_wrap(
> >     ggplot2::vars(panel),
> >     nrow = 2,
> >     labeller = ggplot2::label_parsed
> >   ) +
> >   ggplot2::scale_y_discrete(limits = rev) +
> >   ggplot2::scale_fill_manual(values = shades, guide = "none") +
> >   ggplot2::coord_fixed() +
> >   ggplot2::theme_minimal() +
> >   ggplot2::theme(
> >     panel.grid = blank,
> >     axis.text = blank,
> >     strip.text = large_text
> >   )
> > ```
> >
> > [![Two rows of number grids. The top row shows A, B, and their product AB, whose rows are 2, 9 and 7, 8. Row 1 of A, column 2 of B, and the entry 9 in row 1, column 2 of AB are shaded. The bottom row shows B transpose, A transpose, and their product, whose rows are 2, 7 and 9, 8. Row 2 of B transpose, column 1 of A transpose, and the entry 9 in row 2, column 1 of the product are shaded.](linear-algebra-transposes_files/figure-html/transpose-product-plot-1.png)](linear-algebra-transposes_files/figure-html/transpose-product-plot-1.png "Figure 1: The shaded row of \mathbf{A} and the shaded column of \mathbf{B} give the shaded entry of \mathbf{A}\mathbf{B}. In the bottom panels, the same numbers, now in the transposed matrices, give the shaded entry of {\mathbf{B}}^{\top}\,{\mathbf{A}}^{\top}.")
> >
> > Figure 1: The shaded [row of](linear-algebra-matrices.llms.md#def-matrix-row) $\mathbf{A}$ and the shaded [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{B}$ give the shaded entry of $\mathbf{A}\mathbf{B}$. In the bottom panels, the same numbers, now in the transposed [matrices](linear-algebra-matrices.llms.md#def-matrix), give the shaded entry of ${\mathbf{B}}^{\top}\,{\mathbf{A}}^{\top}$.

> **NOTE:**
>
> *Remark 1* (The order of the factors reverses). Transposing a product reverses the order of the factors. Keeping the original order usually gives an undefined product or a different matrix. For example, with $\mathbf{A} = [1,\; 2]$ ($1 \times 2$) and $\mathbf{B} = \begin{bmatrix} 3 \\ 4 \end{bmatrix}$ ($2 \times 1$),
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{B} &= 1 \cdot 3 + 2 \cdot 4 \\
> &= 11,
> \end{aligned}$$
>
> so ${(\mathbf{A}\mathbf{B})}^{\top} = 11$, and
>
> $${\mathbf{B}}^{\top}\,{\mathbf{A}}^{\top}
> = [3,\; 4] \begin{bmatrix} 1 \\ 2 \end{bmatrix}
> = 11,
> \qquad
> {\mathbf{A}}^{\top}\,{\mathbf{B}}^{\top}
> = \begin{bmatrix} 1 \\ 2 \end{bmatrix} [3,\; 4]
> = \begin{bmatrix} 3 & 4 \\ 6 & 8 \end{bmatrix}.$$
>
> If instead $\mathbf{A}$ is $2 \times 3$ and $\mathbf{B}$ is $3 \times 1$, then ${\mathbf{B}}^{\top}\,{\mathbf{A}}^{\top}$ is a $(1 \times 3)(3 \times 2)$ product, but ${\mathbf{A}}^{\top}\,{\mathbf{B}}^{\top}$ is a $(3 \times 2)(1 \times 3)$ product, which is undefined.

> **NOTE:**
>
> **Exercise 2 (The order of the factors in a transposed square product)** [Remark 1](#rem-transpose-product-order) shows that, for factors that are not [square](linear-algebra-matrices.llms.md#def-square-matrix), keeping the original order of the factors in the [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) of a [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) can give an undefined product. For two [square matrices](linear-algebra-matrices.llms.md#def-square-matrix) of the same size, both ${\mathbf{A}}^{\top}{\mathbf{B}}^{\top}$ and ${\mathbf{B}}^{\top}{\mathbf{A}}^{\top}$ are defined, so the shapes alone cannot settle which order gives ${(\mathbf{A}\mathbf{B})}^{\top}$. Let
>
> $$\mathbf{A} = \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix},
> \qquad
> \mathbf{B} = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}.$$
>
> Does ${\mathbf{A}}^{\top}{\mathbf{B}}^{\top}$ equal ${(\mathbf{A}\mathbf{B})}^{\top}$ for these $\mathbf{A}$ and $\mathbf{B}$?
>
> > **TIP:**
> >
> > Compute $\mathbf{A}\mathbf{B}$ with [Definition 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) and take its [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose), then compute ${\mathbf{A}}^{\top}{\mathbf{B}}^{\top}$ and compare the two entry by entry.

> **NOTE:**
>
> *Solution 2*. No: the two [matrices](linear-algebra-matrices.llms.md#def-matrix) differ, so keeping the order of the factors gives the wrong [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose).
>
> The [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) $\mathbf{A}\mathbf{B}$ and its transpose are
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{B}
> &= \begin{bmatrix}
> 1 \cdot 1 + 2 \cdot 1 & 1 \cdot 0 + 2 \cdot 1 \\
> 0 \cdot 1 + 1 \cdot 1 & 0 \cdot 0 + 1 \cdot 1
> \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matrix-mult}{\text{Definition~1 in Matrix Multiplication}}\text{)}
> \\
> &= \begin{bmatrix} 3 & 2 \\ 1 & 1 \end{bmatrix},
> && \text{(multiply and add)}
> \end{aligned}$$
>
> so ${(\mathbf{A}\mathbf{B})}^{\top} = \begin{bmatrix} 3 & 1 \\ 2 & 1 \end{bmatrix}$.
>
> The transposes are ${\mathbf{A}}^{\top} = \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix}$ and ${\mathbf{B}}^{\top} = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, so
>
> $$\begin{aligned}
> {\mathbf{A}}^{\top}{\mathbf{B}}^{\top}
> &= \begin{bmatrix}
> 1 \cdot 1 + 0 \cdot 0 & 1 \cdot 1 + 0 \cdot 1 \\
> 2 \cdot 1 + 1 \cdot 0 & 2 \cdot 1 + 1 \cdot 1
> \end{bmatrix}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matrix-mult}{\text{Definition~1 in Matrix Multiplication}}\text{)}
> \\
> &= \begin{bmatrix} 1 & 1 \\ 2 & 3 \end{bmatrix}.
> && \text{(multiply and add)}
> \end{aligned}$$
>
> Entry $(1, 1)$ is $3$ in ${(\mathbf{A}\mathbf{B})}^{\top}$ and $1$ in ${\mathbf{A}}^{\top}{\mathbf{B}}^{\top}$. In the reversed order, as [Theorem 2](#thm-transpose-product) says, ${\mathbf{B}}^{\top}{\mathbf{A}}^{\top}
> = \begin{bmatrix} 1 \cdot 1 + 1 \cdot 2 & 1 \cdot 0 + 1 \cdot 1 \\ 0 \cdot 1 + 1 \cdot 2 & 0 \cdot 0 + 1 \cdot 1 \end{bmatrix}
> = \begin{bmatrix} 3 & 1 \\ 2 & 1 \end{bmatrix}$, which matches ${(\mathbf{A}\mathbf{B})}^{\top}$.

# 3 Transpose of a product that is a number

> **NOTE:**
>
> **Theorem 3 (A** $1 \times 1$ product equals its own transpose) If $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ are vectors of length $p$ and $\mathbf{M}$ is a $p \times p$ matrix, then ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is a number, and
>
> $${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
> = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,{\mathbf{M}}^{\top}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}.$$
>
> In particular, ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$.

> **NOTE:**
>
> *Proof*. The product ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is a $(1 \times p)(p \times p)(p \times 1)$ product, so it is a $1 \times 1$ matrix. The transpose of a $1 \times 1$ matrix is itself, so
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
> &= {\mathopen{}\left({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right)\mathclose{}}^{\top}
> && \text{(a } 1 \times 1 \text{ matrix equals its transpose)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,{\mathbf{M}}^{\top}\,{\mathopen{}\left({\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\right)\mathclose{}}^{\top}
> && \text{(transpose of a product, twice)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,{\mathbf{M}}^{\top}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}
> && \text{(transposing twice changes nothing)}
> \end{aligned}$$
>
> The transpose step is [Theorem 2](#thm-transpose-product). Taking $\mathbf{M} = \mathbf{I}$ gives the last statement.

> **NOTE:**
>
> **Example 2 (Two ways to write the same number)** Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = (1, 2)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (3, -1)$ and $\mathbf{M} = \begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$. Then $\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, -3)$, so
>
> $${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = 1 \cdot 1 + 2 \cdot (-3) = -5.$$
>
> Also ${\mathbf{M}}^{\top} = \begin{bmatrix} 1 & 0 \\ 2 & 3 \end{bmatrix}$ and ${\mathbf{M}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = (1, 8)$, so
>
> $${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,{\mathbf{M}}^{\top}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = 3 \cdot 1 + (-1) \cdot 8 = -5.$$
>
> The two products are equal, as the theorem says. In least squares, this is why the two cross terms of ${(\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})}^{\top}(\mathbf{X}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$ are equal and can be combined.

> **NOTE:**
>
> **Exercise 3 (Evaluating a product of a vector, a matrix and a vector)** [Theorem 3](#thm-scalar-transpose) turns ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,{\mathbf{M}}^{\top}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ back into ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$, which can be the easier [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) of a vector, a [matrix](linear-algebra-matrices.llms.md#def-matrix) and a vector to compute. Let
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = \begin{bmatrix}1 \\ -1\end{bmatrix},
> \qquad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = \begin{bmatrix}2 \\ 3\end{bmatrix},
> \qquad
> \mathbf{M} = \begin{bmatrix}0 & 1 \\ 2 & 0\end{bmatrix}.$$
>
> Find ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,{\mathbf{M}}^{\top}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$.
>
> > **TIP:**
> >
> > By [Theorem 3](#thm-scalar-transpose), it is enough to compute ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$.

> **NOTE:**
>
> *Solution 3*. By [Theorem 3](#thm-scalar-transpose), ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,{\mathbf{M}}^{\top}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$. By [Definition 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult),
>
> $$\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = \begin{bmatrix}0 \cdot 2 + 1 \cdot 3 \\ 2 \cdot 2 + 0 \cdot 3\end{bmatrix} = \begin{bmatrix}3 \\ 4\end{bmatrix},$$
>
> so
>
> $${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathbf{M}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = 1 \cdot 3 + (-1) \cdot 4 = -1.$$
>
> The answer is $-1$.

Back to top
