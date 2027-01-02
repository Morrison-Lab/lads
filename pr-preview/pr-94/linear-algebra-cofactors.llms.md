# Cofactors and the Matrix Inverse

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-02 02:28:42 (PST)

# 1 Cofactors

> **NOTE:**
>
> **Definition 1 (Cofactor)** Let $\mathbf{A}$ be a $p \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with $p \ge 2$. Let $\mathbf{A}_{(ij)}$ be the matrix left after deleting [row](linear-algebra-matrices.llms.md#def-matrix-row) $i$ and [column](linear-algebra-matrices.llms.md#def-matrix-column) $j$ of $\mathbf{A}$. The **cofactor** of entry $(i, j)$ is the number [\[1\]](#ref-wikipedia_minor), [\[2\]](#ref-wiktionary_cofactor)
>
> $${c_{i j}} \stackrel{\text{def}}{=}(-1)^{i+j} {\det\mathopen{}\left(\mathbf{A}_{(ij)}\right)\mathclose{}}. \tag{1}$$

> **NOTE:**
>
> **Example 1 (A cofactor of a three-by-three matrix)** Let
>
> $$\mathbf{A} = \begin{bmatrix} 1 & 2 & 3 \\ 0 & 4 & 0 \\ 5 & 6 & 7 \end{bmatrix}. \tag{2}$$
>
> Deleting [row](linear-algebra-matrices.llms.md#def-matrix-row) $2$ and [column](linear-algebra-matrices.llms.md#def-matrix-column) $3$ leaves four entries, as [Figure 1](#fig-cofactor) shows. The sign is negative for the odd number $2 + 3$:
>
> $$\begin{aligned}
> {c_{2 3}}
> &= -{\det\mathopen{}\left(\begin{bmatrix} 1 & 2 \\ 5 & 6 \end{bmatrix}\right)\mathclose{}}
> && \text{(cofactor)}
> \\
> &= -\mathopen{}\left(1 \cdot 6 - 2 \cdot 5\right)\mathclose{}
> && \text{(determinant)}
> \\
> &= 4
> && \text{(arithmetic)}
> \end{aligned}
> \tag{3}$$
>
> Code: the entries that a cofactor uses, and the signs
>
> ``` downlit
> cell_names <- c("1", "2", "3")
> panel_names <- c("entries", "signs of the cofactors")
> tile_fills <- c("white", "grey75")
> matrix_cells <- tibble::tribble(
>   ~row_id, ~column_id, ~cell_label,
>   1, 1, "1",
>   1, 2, "2",
>   1, 3, "3",
>   2, 1, "0",
>   2, 2, "4",
>   2, 3, "0",
>   3, 1, "5",
>   3, 2, "6",
>   3, 3, "7"
> ) |>
>   dplyr::mutate(
>     panel = 1,
>     is_shaded = row_id == 2 | column_id == 3
>   )
> sign_cells <- matrix_cells |>
>   dplyr::mutate(
>     panel = 2,
>     is_shaded = FALSE,
>     parity = (row_id + column_id) %% 2,
>     cell_label = dplyr::if_else(parity == 0, "+", "-")
>   )
> matrix_cells |>
>   dplyr::bind_rows(sign_cells) |>
>   dplyr::mutate(
>     panel = factor(
>       panel,
>       labels = panel_names
>     ),
>     row_id = factor(
>       row_id,
>       levels = 3:1
>     ),
>     column_id = factor(
>       column_id,
>       labels = cell_names
>     )
>   ) |>
>   labelled::set_variable_labels(
>     row_id = "row",
>     column_id = "column"
>   ) |>
>   ggplot2::ggplot() +
>   ggplot2::aes(
>     x = column_id,
>     y = row_id
>   ) +
>   ggplot2::geom_tile(
>     mapping = ggplot2::aes(fill = is_shaded),
>     colour = "black"
>   ) +
>   ggplot2::geom_text(
>     mapping = ggplot2::aes(label = cell_label),
>     size = 7
>   ) +
>   ggplot2::facet_wrap("panel") +
>   ggplot2::coord_equal() +
>   ggplot2::scale_fill_manual(
>     values = tile_fills,
>     guide = "none"
>   )
> ```
>
> > **NOTE:**
> >
> > [![Two grids of three rows and three columns. The first holds the entries 1, 2, 3, then 0, 4, 0, then 5, 6, 7. Its second row and its third column are shaded, which leaves 1, 2, 5 and 6 unshaded. The second holds plus and minus signs in a checkerboard pattern that starts with a plus sign in the top left corner.](linear-algebra-cofactors_files/figure-html/fig-cofactor-1.png)](linear-algebra-cofactors_files/figure-html/fig-cofactor-1.png "Figure 1: The entries of a matrix with row 2 and column 3 shaded, and the sign of the cofactor of each entry. The cofactor of entry (2, 3) uses the four entries that are not shaded. Its sign is negative.")
> >
> > Figure 1: The entries of a matrix with row 2 and column 3 shaded, and the sign of the cofactor of each entry. The cofactor of entry (2, 3) uses the four entries that are not shaded. Its sign is negative.

# 2 Determinant of the transpose

> **NOTE:**
>
> **Lemma 1 (Expanding down the first column gives the determinant)** Let $\mathbf{A}$ be a $p \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with at least two [rows](linear-algebra-matrices.llms.md#def-matrix-row), $p \ge 2$. Its [determinant](linear-algebra-determinants.llms.md#def-determinant) is
>
> $${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} = \sum_{i=1}^{p} {a_{i 1}} {c_{i 1}} \tag{4}$$
>
> where ${c_{i 1}}$ is the [cofactor](#def-cofactor) of entry $(i, 1)$.

> **NOTE:**
>
> *Proof*. By [induction](https://morrison-lab.github.io/mcs/chapters/induction.html#def-proof-by-induction) on $p$. For $p = 2$, both sides of [Equation 4](#eq-det-first-column) are ${a_{1 1}} {a_{2 2}} - {a_{1 2}} {a_{2 1}}$.
>
> For $p \ge 3$, suppose that the result holds for [matrices](linear-algebra-matrices.llms.md#def-matrix) of size $p - 1$. For $i \ge 2$ and $j \ge 2$, let $\mathbf{M}_{ij}$ be $\mathbf{A}$ without [rows](linear-algebra-matrices.llms.md#def-matrix-row) $1$ and $i$ and without [columns](linear-algebra-matrices.llms.md#def-matrix-column) $1$ and $j$.
>
> **The expansion along row** $1$. Its first term is ${a_{1 1}} {\det\mathopen{}\left(\mathbf{A}_{(11)}\right)\mathclose{}}$. For $j \ge 2$, expand ${\det\mathopen{}\left(\mathbf{A}_{(1j)}\right)\mathclose{}}$ down its first column. [Row](linear-algebra-matrices.llms.md#def-matrix-row) $i$ of $\mathbf{A}$ is row $i - 1$ of $\mathbf{A}_{(1j)}$. So the other terms, one for each $i$ and $j$ from $2$ to $p$, are
>
> $$(-1)^{1+j} {a_{1 j}} \cdot(-1)^{i} {a_{i 1}} {\det\mathopen{}\left(\mathbf{M}_{ij}\right)\mathclose{}}.
> \tag{5}$$
>
> **The expansion down column** $1$. Its first term is also ${a_{1 1}} {\det\mathopen{}\left(\mathbf{A}_{(11)}\right)\mathclose{}}$. For $i \ge 2$, expand ${\det\mathopen{}\left(\mathbf{A}_{(i1)}\right)\mathclose{}}$ along its first row. [Column](linear-algebra-matrices.llms.md#def-matrix-column) $j$ of $\mathbf{A}$ is column $j - 1$ of $\mathbf{A}_{(i1)}$. So its other terms, again one for each $i$ and $j$, are
>
> $$(-1)^{i+1} {a_{i 1}} \cdot(-1)^{j} {a_{1 j}} {\det\mathopen{}\left(\mathbf{M}_{ij}\right)\mathclose{}}.
> \tag{6}$$
>
> [Equation 5](#eq-det-terms-row) and [Equation 6](#eq-det-terms-column) list the same numbers, so the two [sums](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) are equal.

> **NOTE:**
>
> **Example 2 (Two expansions of the same determinant)**  
>
> Take the [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ in [Equation 2](#eq-cofactor-matrix). Its first [row](linear-algebra-matrices.llms.md#def-matrix-row) gives the [determinant](linear-algebra-determinants.llms.md#def-determinant)
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}
> &= 1 \cdot\mathopen{}\left(4 \cdot 7 - 0 \cdot 6\right)\mathclose{}
> \\
> &\phantom{{}={}} {} - 2 \cdot\mathopen{}\left(0 \cdot 7 - 0 \cdot 5\right)\mathclose{}
> \\
> &\phantom{{}={}} {} + 3 \cdot\mathopen{}\left(0 \cdot 6 - 4 \cdot 5\right)\mathclose{}
> && \text{(row 1)}
> \\
> &= 28 - 0 - 60
> && \text{(products)}
> \\
> &= -32.
> && \text{(sum)}
> \end{aligned}
> \tag{7}$$
>
> Its first [column](linear-algebra-matrices.llms.md#def-matrix-column) gives the same number:
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}
> &= 1 \cdot\mathopen{}\left(4 \cdot 7 - 0 \cdot 6\right)\mathclose{}
> \\
> &\phantom{{}={}} {} - 0 \cdot\mathopen{}\left(2 \cdot 7 - 3 \cdot 6\right)\mathclose{}
> \\
> &\phantom{{}={}} {} + 5 \cdot\mathopen{}\left(2 \cdot 0 - 3 \cdot 4\right)\mathclose{}
> && \text{(column 1)}
> \\
> &= 28 - 0 - 60
> && \text{(products)}
> \\
> &= -32
> && \text{(sum)}
> \end{aligned}
> \tag{8}$$

> **NOTE:**
>
> **Theorem 1 (A matrix and its transpose have the same determinant)** Let $\mathbf{A}$ be a $p \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix). Its [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) has the same [determinant](linear-algebra-determinants.llms.md#def-determinant):
>
> $${\det\mathopen{}\left({\mathbf{A}}^{\top}\right)\mathclose{}} = {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} \tag{9}$$

> **NOTE:**
>
> *Proof*. By [induction](https://morrison-lab.github.io/mcs/chapters/induction.html#def-proof-by-induction) on $p$. For $p = 1$, the [matrix](linear-algebra-matrices.llms.md#def-matrix) is its own [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose).
>
> For $p \ge 2$, suppose that the result holds for matrices of size $p - 1$. Entry $(1, j)$ of ${\mathbf{A}}^{\top}$ is ${a_{j 1}}$. Deleting [row](linear-algebra-matrices.llms.md#def-matrix-row) $1$ and [column](linear-algebra-matrices.llms.md#def-matrix-column) $j$ of ${\mathbf{A}}^{\top}$ leaves the transpose of $\mathbf{A}_{(j1)}$. So
>
> $${\det\mathopen{}\left({\mathbf{A}}^{\top}\right)\mathclose{}} = \sum_{j=1}^p(-1)^{1+j} {a_{j 1}} {\det\mathopen{}\left({\mathbf{A}_{(j1)}}^{\top}\right)\mathclose{}}. \tag{10}$$
>
> The matrices $\mathbf{A}_{(j1)}$ have size $p - 1$, so each has the same [determinant](linear-algebra-determinants.llms.md#def-determinant) as its transpose:
>
> $$\begin{aligned}
> {\det\mathopen{}\left({\mathbf{A}}^{\top}\right)\mathclose{}}
> &= \sum_{j=1}^p(-1)^{j+1} {a_{j 1}} {\det\mathopen{}\left(\mathbf{A}_{(j1)}\right)\mathclose{}}
> \\
> &= {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}
> \end{aligned}
> \tag{11}$$
>
> The last step is [Lemma 1](#lem-det-first-column).

> **NOTE:**
>
> **Example 3 (The determinant of a transpose)**  
>
> The [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ in [Equation 2](#eq-cofactor-matrix) has [determinant](linear-algebra-determinants.llms.md#def-determinant) $-32$. Its [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) is
>
> $${\mathbf{A}}^{\top} = \begin{bmatrix} 1 & 0 & 5 \\ 2 & 4 & 6 \\ 3 & 0 & 7 \end{bmatrix} \tag{12}$$
>
> and the first [row of](linear-algebra-matrices.llms.md#def-matrix-row) the transpose gives
>
> $$\begin{aligned}
> {\det\mathopen{}\left({\mathbf{A}}^{\top}\right)\mathclose{}}
> &= 1 \cdot\mathopen{}\left(4 \cdot 7 - 6 \cdot 0\right)\mathclose{}
> \\
> &\phantom{{}={}} {} - 0 \cdot\mathopen{}\left(2 \cdot 7 - 6 \cdot 3\right)\mathclose{}
> \\
> &\phantom{{}={}} {} + 5 \cdot\mathopen{}\left(2 \cdot 0 - 4 \cdot 3\right)\mathclose{}
> && \text{(row 1)}
> \\
> &= 28 - 0 - 60
> && \text{(products)}
> \\
> &= -32.
> && \text{(sum)}
> \end{aligned}
> \tag{13}$$

# 3 Expansion along any row or column

> **NOTE:**
>
> **Theorem 2 (The determinant is the expansion along any row or any column)** Let $\mathbf{A}$ be a $p \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with at least two [rows](linear-algebra-matrices.llms.md#def-matrix-row), $p \ge 2$. Let ${c_{i j}}$ be the [cofactor](#def-cofactor) of entry $(i, j)$. The products of the entries of any row with their cofactors add to the [determinant](linear-algebra-determinants.llms.md#def-determinant). The products for any [column](linear-algebra-matrices.llms.md#def-matrix-column) also add to the determinant.
>
> For [every](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) row $i$,
>
> $${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} = \sum_{j=1}^p{a_{i j}} {c_{i j}}. \tag{14}$$
>
> For every column $j$,
>
> $${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} = \sum_{i=1}^{p} {a_{i j}} {c_{i j}}. \tag{15}$$

> **NOTE:**
>
> *Proof*. **[Row](linear-algebra-matrices.llms.md#def-matrix-row)** $i$. Swap row $i$ with the row above it, and repeat until it is the first row. That takes $i - 1$ swaps. The other rows keep their order. Let $\mathbf{B}$ be the result. Each swap [changes the sign](linear-algebra-determinant-row-operations.llms.md#thm-det-row-operations) of the [determinant](linear-algebra-determinants.llms.md#def-determinant):
>
> $${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} = (-1)^{i-1} {\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}} \tag{16}$$
>
> The first [row of](linear-algebra-matrices.llms.md#def-matrix-row) $\mathbf{B}$ is row $i$ of $\mathbf{A}$. Deleting row $1$ and [column](linear-algebra-matrices.llms.md#def-matrix-column) $j$ of $\mathbf{B}$ leaves $\mathbf{A}_{(ij)}$. So
>
> $${\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}} = \sum_{j=1}^p(-1)^{1+j} {a_{i j}} {\det\mathopen{}\left(\mathbf{A}_{(ij)}\right)\mathclose{}}. \tag{17}$$
>
> [Multiplying](linear-algebra-matrices.llms.md#def-scalar-mult) by $(-1)^{i-1}$ makes the sign $(-1)^{i+j}$, which turns each term into ${a_{i j}} {c_{i j}}$.
>
> **[Column](linear-algebra-matrices.llms.md#def-matrix-column)** $j$. Column $j$ of $\mathbf{A}$ is row $j$ of ${\mathbf{A}}^{\top}$. $\mathbf{A}$ and its [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) [have the same determinant](#thm-det-transpose), and so do $\mathbf{A}_{(ij)}$ and its transpose. So [Equation 14](#eq-expansion-row) for row $j$ of ${\mathbf{A}}^{\top}$ is [Equation 15](#eq-expansion-column).

> **NOTE:**
>
> **Example 4 (Expanding along a row with zeros)**  
>
> The second [row of](linear-algebra-matrices.llms.md#def-matrix-row) the [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ in [Equation 2](#eq-cofactor-matrix) is $(0, 4, 0)$. Only one term of its expansion is not zero:
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}
> &= 4 {c_{2 2}}
> && \text{(row 2)}
> \\
> &= 4 \mathopen{}\left(1 \cdot 7 - 3 \cdot 5\right)\mathclose{}
> && \text{(cofactor)}
> \\
> &= -32
> && \text{(arithmetic)}
> \end{aligned}
> \tag{18}$$
>
> So one $2 \times 2$ [determinant](linear-algebra-determinants.llms.md#def-determinant) is enough here.

> **NOTE:**
>
> *Remark 1* (Large determinants need elimination). [Expanding](#thm-cofactor-expansion) a [determinant](linear-algebra-determinants.llms.md#def-determinant) of size $p$ takes $p$ determinants of size $p - 1$. Each of those takes $p - 1$ determinants of size $p - 2$. That goes on down to size $1$. So a full expansion adds $p!$ products. For $p = 20$, that is about $2.4 \times 10^{18}$ products. [Gaussian elimination](linear-algebra-gaussian-elimination.llms.md#def-gaussian-elimination) reaches a [triangular matrix](linear-algebra-determinant-row-operations.llms.md#thm-det-triangular) in a number of [operations](https://morrison-lab.github.io/mcs/chapters/functions.html#def-operation) that grows like $p^3$ [\[3\]](#ref-wikipedia_laplace_expansion), which is $8000$ for $p = 20$.

# 4 Inverse from cofactors

> **NOTE:**
>
> **Lemma 2 (The cofactors of another row give a sum of zero)** Let $\mathbf{A}$ be a $p \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with at least two [rows](linear-algebra-matrices.llms.md#def-matrix-row), $p \ge 2$. Let ${c_{k j}}$ be the [cofactor](#def-cofactor) of entry $(k, j)$. The products of the entries of one row with the cofactors of another row add to zero.
>
> For two different rows $i$ and $k$,
>
> $$\sum_{j=1}^p{a_{i j}} {c_{k j}} = 0. \tag{19}$$

> **NOTE:**
>
> *Proof*. Let $\mathbf{B}$ be $\mathbf{A}$ with [row](linear-algebra-matrices.llms.md#def-matrix-row) $k$ replaced by a copy of row $i$. Deleting row $k$ leaves the same smaller [matrices](linear-algebra-matrices.llms.md#def-matrix) for $\mathbf{A}$ and $\mathbf{B}$, so the two matrices have the same [cofactors](#def-cofactor) in row $k$. The left side of [Equation 19](#eq-wrong-row) is therefore the [expansion](#thm-cofactor-expansion) of ${\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}}$ along row $k$. $\mathbf{B}$ has two equal rows. So its [determinant](linear-algebra-determinants.llms.md#def-determinant) [is zero](linear-algebra-determinant-row-operations.llms.md#thm-det-equal-rows).

> **NOTE:**
>
> **Example 5 (Row 1 with the cofactors of row 2)**  
>
> Take the [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ in [Equation 2](#eq-cofactor-matrix). The [cofactors](#def-cofactor) of its second [row](linear-algebra-matrices.llms.md#def-matrix-row) are $4$, $-8$, and $4$. Its first row is $(1, 2, 3)$. So
>
> $$\begin{aligned}
> \sum_{j=1}^{3} {a_{1 j}} {c_{2 j}}
> &= 1 \cdot 4 + 2 \cdot(-8) + 3 \cdot 4
> \\
> &= 0.
> \end{aligned}
> \tag{20}$$

> **NOTE:**
>
> **Theorem 3 (Cofactors give every entry of the inverse)** Let $\mathbf{A}$ be a $p \times p$ [invertible matrix](linear-algebra-special-matrices.llms.md#def-invertible-matrix) with at least two [rows](linear-algebra-matrices.llms.md#def-matrix-row), $p \ge 2$. Let $\mathbf{C}$ be the [matrix](linear-algebra-matrices.llms.md#def-matrix) whose entry $(i, j)$ is the [cofactor](#def-cofactor) ${c_{i j}}$. The [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) is
>
> $${\mathbf{A}^{-1}} = \frac{1}{{\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}} {\mathbf{C}}^{\top} \tag{21}$$

> **NOTE:**
>
> *Proof*. Entry $(i, k)$ of $\mathbf{A} {\mathbf{C}}^{\top}$ is $\sum_{j=1}^p{a_{i j}} {c_{k j}}$. When $i = k$, it is the [expansion of](#thm-cofactor-expansion) ${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}$ along [row](linear-algebra-matrices.llms.md#def-matrix-row) $i$. When $i \ne k$, it [is zero](#lem-wrong-row-cofactors). So
>
> $$\mathbf{A} {\mathbf{C}}^{\top} = {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} \mathbf{I}_p. \tag{22}$$
>
> [Multiply](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) both sides on the left by ${\mathbf{A}^{-1}}$:
>
> $${\mathbf{C}}^{\top} = {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} {\mathbf{A}^{-1}} \tag{23}$$
>
> Divide by ${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}$, which [is not zero](linear-algebra-determinant-row-operations.llms.md#thm-det-invertible).

> **NOTE:**
>
> **Example 6 (The inverse of a two-by-two matrix)**  
>
> The [cofactors](#def-cofactor) of a $2 \times 2$ [matrix](linear-algebra-matrices.llms.md#def-matrix) are its entries, two of them with a minus sign:
>
> $$\mathbf{A} = \begin{bmatrix} a & b \\ c & d \end{bmatrix},
> \quad
> \mathbf{C} = \begin{bmatrix} d & -c \\ -b & a \end{bmatrix}
> \tag{24}$$
>
> When $ad - bc$ is not zero, [the theorem](#thm-inverse-cofactors) gives the [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse):
>
> $${\mathbf{A}^{-1}} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix} \tag{25}$$

> **NOTE:**
>
> **Example 7 (One entry of an inverse)**  
>
> The [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ in [Equation 2](#eq-cofactor-matrix) has [determinant](linear-algebra-determinants.llms.md#def-determinant) $-32$. Entry $(1, 2)$ of its [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) uses the [cofactor](#def-cofactor) of entry $(2, 1)$, because [Equation 21](#eq-inverse-cofactors) has the [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) of $\mathbf{C}$:
>
> $$\begin{aligned}
> \mathopen{}\left({\mathbf{A}^{-1}}\right)\mathclose{}_{12}
> &= \frac{{c_{2 1}}}{{\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}}
> && \text{(formula)}
> \\
> &= \frac{4}{-32}
> && \text{(values)}
> \\
> &= -\frac{1}{8}
> && \text{(simplify)}
> \end{aligned}
> \tag{26}$$
>
> The other eight entries are not needed.

# Definitions on this page

- [Definition 1 (Cofactor)](#def-cofactor)

Back to top

## References

\[1\]

Wikipedia contributors, “Minor (linear algebra) — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Minor_(linear_algebra)>

\[2\]

Wiktionary contributors, “Cofactor — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/cofactor>

\[3\]

Wikipedia contributors, “Laplace expansion — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Laplace_expansion>
