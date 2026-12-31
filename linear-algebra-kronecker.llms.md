# Kronecker Products

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-31 10:10:06 (PST)

The [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) puts a multiple of one [matrix](linear-algebra-matrices.llms.md#def-matrix) in each [block](linear-algebra-cholesky.llms.md#def-block-matrix) of a larger one. Its [products](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult), [inverses](linear-algebra-special-matrices.llms.md#def-matrix-inverse), and [determinants](linear-algebra-determinants.llms.md#def-determinant) can be computed from the two small matrices alone.

# 1 Products of Kronecker products

> **NOTE:**
>
> **Exercise 1 (Multiplying two Kronecker products)** Let
>
> $$\begin{aligned}
> \mathbf{A}&= \begin{bmatrix}1 & 2 \\ 3 & 4\end{bmatrix},
> &
> \mathbf{B}&= \begin{bmatrix}0 & 1 \\ 1 & 0\end{bmatrix},
> &
> \mathbf{C}&= \begin{bmatrix}1 \\ 1\end{bmatrix},
> &
> \mathbf{D}&= \begin{bmatrix}5 \\ 6\end{bmatrix}.
> \end{aligned}
> \tag{1}$$
>
> Compare the [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) $(\mathbf{A}\otimes \mathbf{B})(\mathbf{C}\otimes \mathbf{D})$ of two [Kronecker products](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) with the Kronecker product $\mathbf{A}\mathbf{C}\otimes \mathbf{B}\mathbf{D}$ of two products.

> **NOTE:**
>
> *Solution 1*. First, form the two [Kronecker products](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product), and then take their [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult):
>
> $$\begin{aligned}
> (\mathbf{A}\otimes \mathbf{B})(\mathbf{C}\otimes \mathbf{D})
> &= \begin{bmatrix}
> 0 & 1 & 0 & 2 \\
> 1 & 0 & 2 & 0 \\
> 0 & 3 & 0 & 4 \\
> 3 & 0 & 4 & 0
> \end{bmatrix}
> \begin{bmatrix}5 \\ 6 \\ 5 \\ 6\end{bmatrix}
> && \text{(definition of the Kronecker product)}
> \\
> &= \begin{bmatrix}18 \\ 15 \\ 42 \\ 35\end{bmatrix}
> && \text{(multiply)}
> \end{aligned}
> \tag{2}$$
>
> Second, form the two products, and then take their Kronecker product:
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{C}\otimes \mathbf{B}\mathbf{D}
> &= \begin{bmatrix}3 \\ 7\end{bmatrix} \otimes \begin{bmatrix}6 \\ 5\end{bmatrix}
> && \text{(multiply)}
> \\
> &= \begin{bmatrix}3 \cdot 6 \\ 3 \cdot 5 \\ 7 \cdot 6 \\ 7 \cdot 5\end{bmatrix}
> && \text{(definition of the Kronecker product)}
> \\
> &= \begin{bmatrix}18 \\ 15 \\ 42 \\ 35\end{bmatrix}
> && \text{(multiply)}
> \end{aligned}
> \tag{3}$$
>
> The two results are the same [vector](linear-algebra-vectors.llms.md#def-column-vector).

> **NOTE:**
>
> **Theorem 1 (The product of two Kronecker products is the Kronecker product of the products)** Let $\mathbf{A}$, $\mathbf{B}$, $\mathbf{C}$, and $\mathbf{D}$ be [matrices](linear-algebra-matrices.llms.md#def-matrix) whose sizes let the [products](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) $\mathbf{A}\mathbf{C}$ and $\mathbf{B}\mathbf{D}$ be formed. The product of the two [Kronecker products](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is the Kronecker product of the products [\[1\]](#ref-wikipedia_kronecker_product):
>
> $$(\mathbf{A}\otimes \mathbf{B})(\mathbf{C}\otimes \mathbf{D})
> = \mathbf{A}\mathbf{C}\otimes \mathbf{B}\mathbf{D}
> \tag{4}$$

> **NOTE:**
>
> *Proof*. [Definition 5 in Orthonormal Bases, Outer Products and Hilbert Spaces](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) says that [block](linear-algebra-cholesky.llms.md#def-block-matrix) $(i, k)$ of $\mathbf{A}\otimes \mathbf{B}$ is ${a_{i k}} \mathbf{B}$, and block $(k, j)$ of $\mathbf{C}\otimes \mathbf{D}$ is ${c_{k j}} \mathbf{D}$. Entry $(r, s)$ of block $(i, j)$ of the left side is
>
> $$\begin{aligned}
> \sum_{k} \sum_{l}
> \mathopen{}\left({a_{i k}} {b_{r l}}\right)\mathclose{}
> \mathopen{}\left({c_{k j}} {d_{l s}}\right)\mathclose{}
> &= \sum_{k} {a_{i k}} {c_{k j}}
> \sum_{l} {b_{r l}} {d_{l s}}
> && \text{(factor out of the inner sum)}
> \\
> &= \mathopen{}\left(\sum_{k} {a_{i k}} {c_{k j}}\right)\mathclose{}
> \mathopen{}\left(\sum_{l} {b_{r l}} {d_{l s}}\right)\mathclose{}
> && \text{(factor out of the outer sum)}
> \\
> &= (\mathbf{A}\mathbf{C})_{ij} (\mathbf{B}\mathbf{D})_{rs},
> && \text{(matrix multiplication, twice)}
> \end{aligned}
> \tag{5}$$
>
> where the last step uses the definition of [matrix multiplication](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult). The result is entry $(r, s)$ of block $(i, j)$ of the right side.

> **NOTE:**
>
> **Example 1 (Two ways to multiply Kronecker products)** Let
>
> $$\begin{aligned}
> \mathbf{A}&= \begin{bmatrix}2 & 1\end{bmatrix},
> &
> \mathbf{B}&= \begin{bmatrix}1 \\ 3\end{bmatrix},
> &
> \mathbf{C}&= \begin{bmatrix}1 \\ 4\end{bmatrix},
> &
> \mathbf{D}&= \begin{bmatrix}5 & 0\end{bmatrix}.
> \end{aligned}
> \tag{6}$$
>
> [Multiplying](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) the two [Kronecker products](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) gives
>
> $$\begin{aligned}
> (\mathbf{A}\otimes \mathbf{B})(\mathbf{C}\otimes \mathbf{D})
> &= \begin{bmatrix}2 & 1 \\ 6 & 3\end{bmatrix}
> \begin{bmatrix}5 & 0 \\ 20 & 0\end{bmatrix}
> && \text{(definition of the Kronecker product)}
> \\
> &= \begin{bmatrix}30 & 0 \\ 90 & 0\end{bmatrix}.
> && \text{(multiply)}
> \end{aligned}
> \tag{7}$$
>
> [Theorem 1](#thm-kronecker-mixed-product) gives the same [matrix](linear-algebra-matrices.llms.md#def-matrix) from two smaller [products](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult):
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{C}\otimes \mathbf{B}\mathbf{D}
> &= \begin{bmatrix}6\end{bmatrix}
> \otimes \begin{bmatrix}5 & 0 \\ 15 & 0\end{bmatrix}
> && \text{(multiply)}
> \\
> &= \begin{bmatrix}30 & 0 \\ 90 & 0\end{bmatrix}.
> && \text{(definition of the Kronecker product)}
> \end{aligned}
> \tag{8}$$

# 2 Transposes

> **NOTE:**
>
> **Exercise 2 (Transposing a Kronecker product)** Let $\mathbf{A}= \begin{bmatrix}1 & 2 \\ 0 & 1\end{bmatrix}$ and $\mathbf{B}= \begin{bmatrix}3 & 4\end{bmatrix}$.
>
> Compare the [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) of the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) $\mathbf{A}\otimes \mathbf{B}$ with the Kronecker product ${\mathbf{A}}^{\top} \otimes {\mathbf{B}}^{\top}$ of the transposes.

> **NOTE:**
>
> *Solution 2*. First, form the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product), and then [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) it:
>
> $$\begin{aligned}
> {(\mathbf{A}\otimes \mathbf{B})}^{\top}
> &= {\begin{bmatrix}
> 3 & 4 & 6 & 8 \\
> 0 & 0 & 3 & 4
> \end{bmatrix}}^{\top}
> && \text{(definition of the Kronecker product)}
> \\
> &= \begin{bmatrix}
> 3 & 0 \\
> 4 & 0 \\
> 6 & 3 \\
> 8 & 4
> \end{bmatrix}
> && \text{(definition of the transpose)}
> \end{aligned}
> \tag{9}$$
>
> Second, transpose the two [matrices](linear-algebra-matrices.llms.md#def-matrix), and then form the Kronecker product:
>
> $$\begin{aligned}
> {\mathbf{A}}^{\top} \otimes {\mathbf{B}}^{\top}
> &= \begin{bmatrix}1 & 0 \\ 2 & 1\end{bmatrix} \otimes \begin{bmatrix}3 \\ 4\end{bmatrix}
> && \text{(definition of the transpose)}
> \\
> &= \begin{bmatrix}
> 3 & 0 \\
> 4 & 0 \\
> 6 & 3 \\
> 8 & 4
> \end{bmatrix}
> && \text{(definition of the Kronecker product)}
> \end{aligned}
> \tag{10}$$
>
> The two results are the same matrix.

> **NOTE:**
>
> **Theorem 2 (The transpose of a Kronecker product is the Kronecker product of the transposes)** Let $\mathbf{A}$ and $\mathbf{B}$ be [matrices](linear-algebra-matrices.llms.md#def-matrix). The [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) of their [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is the Kronecker product of their transposes, in the same order [\[1\]](#ref-wikipedia_kronecker_product):
>
> $${(\mathbf{A}\otimes \mathbf{B})}^{\top} = {\mathbf{A}}^{\top} \otimes {\mathbf{B}}^{\top}
> \tag{11}$$

> **NOTE:**
>
> *Proof*. [Definition 5 in Orthonormal Bases, Outer Products and Hilbert Spaces](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) says that entry $(r, s)$ of [block](linear-algebra-cholesky.llms.md#def-block-matrix) $(i, j)$ of $\mathbf{A}\otimes \mathbf{B}$ is ${a_{i j}} {b_{r s}}$. The [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) swaps the [row](linear-algebra-matrices.llms.md#def-matrix-row) and the [column](linear-algebra-matrices.llms.md#def-matrix-column), both of the block and within the block, so this number is entry $(s, r)$ of block $(j, i)$ of the left side. Entry $(s, r)$ of block $(j, i)$ of the right side is
>
> $$\begin{aligned}
> \mathopen{}\left({\mathbf{A}}^{\top}\right)\mathclose{}_{ji} \mathopen{}\left({\mathbf{B}}^{\top}\right)\mathclose{}_{sr}
> &= {a_{i j}} {b_{r s}},
> && \text{(}\href{linear-algebra-matrices.html#def-matrix-transpose}{\text{Definition~6 in Matrices}}\text{, twice)}
> \end{aligned}
> \tag{12}$$
>
> which is the same number.

> **NOTE:**
>
> **Example 2 (Transposing the product of a row and a column)** Let $\mathbf{A}= \begin{bmatrix}2 & 1\end{bmatrix}$ and $\mathbf{B}= \begin{bmatrix}1 \\ 3\end{bmatrix}$. The [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) of their [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is
>
> $$\begin{aligned}
> {(\mathbf{A}\otimes \mathbf{B})}^{\top}
> &= {\begin{bmatrix}2 & 1 \\ 6 & 3\end{bmatrix}}^{\top}
> && \text{(definition of the Kronecker product)}
> \\
> &= \begin{bmatrix}2 & 6 \\ 1 & 3\end{bmatrix}
> && \text{(definition of the transpose)}
> \\
> &= \begin{bmatrix}2 \\ 1\end{bmatrix} \otimes \begin{bmatrix}1 & 3\end{bmatrix},
> && \text{(definition of the Kronecker product)}
> \end{aligned}
> \tag{13}$$
>
> which is ${\mathbf{A}}^{\top} \otimes {\mathbf{B}}^{\top}$, as [Theorem 2](#thm-kronecker-transpose) says.

# 3 Inverses

> **NOTE:**
>
> **Exercise 3 (Undoing a Kronecker product)** Let $\mathbf{A}$ and $\mathbf{B}$ be [invertible matrices](linear-algebra-special-matrices.llms.md#def-invertible-matrix).
>
> Find a [matrix](linear-algebra-matrices.llms.md#def-matrix) whose [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) with the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) $\mathbf{A}\otimes \mathbf{B}$ is an [identity matrix](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix).

> **NOTE:**
>
> *Solution 3*. [Theorem 1](#thm-kronecker-mixed-product) builds the [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) of two [Kronecker products](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) from the product of their first factors and the product of their second factors. Both of these smaller products should be [identity matrices](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix), which ${\mathbf{A}^{-1}}$ and ${\mathbf{B}^{-1}}$ achieve:
>
> $$\begin{aligned}
> (\mathbf{A}\otimes \mathbf{B})\mathopen{}\left({\mathbf{A}^{-1}} \otimes {\mathbf{B}^{-1}}\right)\mathclose{}
> &= \mathbf{A}{\mathbf{A}^{-1}} \otimes \mathbf{B}{\mathbf{B}^{-1}}
> && \text{(product of Kronecker products)}
> \\
> &= \mathbb{I}\otimes \mathbb{I}
> && \text{(definition of the inverse, twice)}
> \\
> &= \mathbb{I}
> && \text{(definition of the Kronecker product)}
> \end{aligned}
> \tag{14}$$
>
> In the last step, the [blocks](linear-algebra-cholesky.llms.md#def-block-matrix) of $\mathbb{I}\otimes \mathbb{I}$ on the diagonal are identity [matrices](linear-algebra-matrices.llms.md#def-matrix), and every other block holds only zeros. The whole [matrix](linear-algebra-matrices.llms.md#def-matrix) is a larger identity matrix.

> **NOTE:**
>
> **Theorem 3 (The inverse of a Kronecker product is the Kronecker product of the inverses)** Let $\mathbf{A}$ and $\mathbf{B}$ be [invertible matrices](linear-algebra-special-matrices.llms.md#def-invertible-matrix). Their [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is [invertible](linear-algebra-special-matrices.llms.md#def-invertible-matrix), and its [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) is the Kronecker [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) of their inverses, in the same order [\[1\]](#ref-wikipedia_kronecker_product):
>
> $${\mathopen{}\left(\mathbf{A}\otimes \mathbf{B}\right)\mathclose{}}^{-1} = {\mathbf{A}^{-1}} \otimes {\mathbf{B}^{-1}}
> \tag{15}$$

> **NOTE:**
>
> *Proof*. [Equation 14](#eq-sol-kronecker-inverse) shows that $\mathbf{A}\otimes \mathbf{B}$ times ${\mathbf{A}^{-1}} \otimes {\mathbf{B}^{-1}}$ is the [identity matrix](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix). In the other order, the same steps give
>
> $$\begin{aligned}
> \mathopen{}\left({\mathbf{A}^{-1}} \otimes {\mathbf{B}^{-1}}\right)\mathclose{}(\mathbf{A}\otimes \mathbf{B})
> &= {\mathbf{A}^{-1}}\mathbf{A}\otimes {\mathbf{B}^{-1}}\mathbf{B}
> && \text{(}\href{#thm-kronecker-mixed-product}{\text{Theorem~1}}\text{)}
> \\
> &= \mathbb{I}\otimes \mathbb{I}
> && \text{(definition of the inverse, twice)}
> \\
> &= \mathbb{I}.
> && \text{(definition of the Kronecker product)}
> \end{aligned}
> \tag{16}$$
>
> Both products are identity matrices, so ${\mathbf{A}^{-1}} \otimes {\mathbf{B}^{-1}}$ is the [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) of $\mathbf{A}\otimes \mathbf{B}$.

> **NOTE:**
>
> **Example 3 (Inverting a large matrix by inverting two small ones)** Let $\mathbf{A}= \begin{bmatrix}2 & 0 \\ 0 & 1\end{bmatrix}$ and $\mathbf{B}= \begin{bmatrix}1 & 1 \\ 0 & 1\end{bmatrix}$. Their [inverses](linear-algebra-special-matrices.llms.md#def-matrix-inverse) are ${\mathbf{A}^{-1}} = \begin{bmatrix}1/2 & 0 \\ 0 & 1\end{bmatrix}$ and ${\mathbf{B}^{-1}} = \begin{bmatrix}1 & -1 \\ 0 & 1\end{bmatrix}$.
>
> [Theorem 3](#thm-kronecker-inverse) gives the inverse of the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product):
>
> $$\begin{aligned}
> {\mathopen{}\left(\mathbf{A}\otimes \mathbf{B}\right)\mathclose{}}^{-1}
> &= {\mathbf{A}^{-1}} \otimes {\mathbf{B}^{-1}}
> && \text{(inverse of a Kronecker product)}
> \\
> &= \begin{bmatrix}
> 1/2 & -1/2 & 0 & 0 \\
> 0 & 1/2 & 0 & 0 \\
> 0 & 0 & 1 & -1 \\
> 0 & 0 & 0 & 1
> \end{bmatrix}.
> && \text{(definition of the Kronecker product)}
> \end{aligned}
> \tag{17}$$
>
> [Figure 1](#fig-kronecker-inverse) shows both of these [matrices](linear-algebra-matrices.llms.md#def-matrix). Every [block](linear-algebra-cholesky.llms.md#def-block-matrix) on the left is a multiple of $\mathbf{B}$, and every block on the right is a multiple of ${\mathbf{B}^{-1}}$.
>
> Show code
>
> ``` downlit
> entries_a <- c(2, 0, 0, 1)
> entries_b <- c(1, 0, 1, 1)
> matrix_a <- matrix(entries_a, nrow = 2)
> matrix_b <- matrix(entries_b, nrow = 2)
> inverse_a <- solve(matrix_a)
> inverse_b <- solve(matrix_b)
> kronecker_ab <- kronecker(matrix_a, matrix_b)
> kronecker_inverses <- kronecker(inverse_a, inverse_b)
> panel_names <- c("Kronecker product", "Its inverse")
> # R stores a matrix column by column, so the row number changes fastest.
> entries <- tidyr::expand_grid(
>   panel = panel_names,
>   column = 1:4,
>   row = 1:4
> ) |>
>   dplyr::mutate(
>     panel = factor(panel, levels = panel_names),
>     entry = c(kronecker_ab, kronecker_inverses)
>   ) |>
>   labelled::set_variable_labels(
>     row = "Row",
>     column = "Column",
>     entry = "Entry"
>   )
>
> entries |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = column, y = row, fill = entry) +
>   ggplot2::geom_tile(colour = "grey60") +
>   ggplot2::geom_text(ggplot2::aes(label = entry)) +
>   ggplot2::geom_hline(yintercept = 2.5, linewidth = 1.2) +
>   ggplot2::geom_vline(xintercept = 2.5, linewidth = 1.2) +
>   ggplot2::scale_fill_gradient2(low = "#e6a08c", high = "#8fa3e6") +
>   ggplot2::scale_y_reverse() +
>   ggplot2::facet_wrap(ggplot2::vars(panel)) +
>   ggplot2::coord_equal()
> ```
>
> > **NOTE:**
> >
> > [![Two four by four grids of numbers, each cut into four two by two blocks. In the Kronecker product, the top left block is twice B, the bottom right block is B, and the other two blocks are zero. In the inverse, the top left block is half of the inverse of B, the bottom right block is the inverse of B, and the other two blocks are zero.](linear-algebra-kronecker_files/figure-html/fig-kronecker-inverse-1.png)](linear-algebra-kronecker_files/figure-html/fig-kronecker-inverse-1.png "Figure 1: The entries of a Kronecker product and of its inverse, with thick lines between the blocks")
> >
> > Figure 1: The entries of a Kronecker product and of its inverse, with thick lines between the blocks

# 4 Vectorized products

> **NOTE:**
>
> **Exercise 4 (Stacking the columns of a product)** Let
>
> $$\begin{aligned}
> \mathbf{A}&= \begin{bmatrix}1 & 2 \\ 0 & 1\end{bmatrix},
> &
> \mathbf{B}&= \begin{bmatrix}5 \\ 6\end{bmatrix},
> &
> \mathbf{C}&= \begin{bmatrix}1 & 4\end{bmatrix}.
> \end{aligned}
> \tag{18}$$
>
> Compare the [vectorization](linear-algebra-orthonormal-bases.llms.md#def-vectorization) ${\operatorname{vec}\mathopen{}\left(\mathbf{A}\mathbf{B}\mathbf{C}\right)\mathclose{}}$ with the [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) $\mathopen{}\left({\mathbf{C}}^{\top} \otimes \mathbf{A}\right)\mathclose{} {\operatorname{vec}\mathopen{}\left(\mathbf{B}\right)\mathclose{}}$.

> **NOTE:**
>
> *Solution 4*. First, find the [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) of the three [matrices](linear-algebra-matrices.llms.md#def-matrix), and then stack its [columns](linear-algebra-matrices.llms.md#def-matrix-column):
>
> $$\begin{aligned}
> {\operatorname{vec}\mathopen{}\left(\mathbf{A}\mathbf{B}\mathbf{C}\right)\mathclose{}}
> &= {\operatorname{vec}\mathopen{}\left(\begin{bmatrix}17 \\ 6\end{bmatrix} \begin{bmatrix}1 & 4\end{bmatrix}\right)\mathclose{}}
> && \text{(multiply the first two)}
> \\
> &= {\operatorname{vec}\mathopen{}\left(\begin{bmatrix}17 & 68 \\ 6 & 24\end{bmatrix}\right)\mathclose{}}
> && \text{(multiply)}
> \\
> &= \begin{bmatrix}17 \\ 6 \\ 68 \\ 24\end{bmatrix}
> && \text{(definition of vectorization)}
> \end{aligned}
> \tag{19}$$
>
> Second, form the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product), and then its product with the [vectorization](linear-algebra-orthonormal-bases.llms.md#def-vectorization) of $\mathbf{B}$. The [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{B}$ has only one [column](linear-algebra-matrices.llms.md#def-matrix-column), so its vectorization is $\mathbf{B}$ itself:
>
> $$\begin{aligned}
> \mathopen{}\left({\mathbf{C}}^{\top} \otimes \mathbf{A}\right)\mathclose{} {\operatorname{vec}\mathopen{}\left(\mathbf{B}\right)\mathclose{}}
> &= \mathopen{}\left(\begin{bmatrix}1 \\ 4\end{bmatrix} \otimes \begin{bmatrix}1 & 2 \\ 0 & 1\end{bmatrix}\right)\mathclose{} \begin{bmatrix}5 \\ 6\end{bmatrix}
> && \text{(substitute)}
> \\
> &= \begin{bmatrix}1 & 2 \\ 0 & 1 \\ 4 & 8 \\ 0 & 4\end{bmatrix}
> \begin{bmatrix}5 \\ 6\end{bmatrix}
> && \text{(definition of the Kronecker product)}
> \\
> &= \begin{bmatrix}17 \\ 6 \\ 68 \\ 24\end{bmatrix}
> && \text{(multiply)}
> \end{aligned}
> \tag{20}$$
>
> The two results are the same [vector](linear-algebra-vectors.llms.md#def-column-vector).

> **NOTE:**
>
> **Theorem 4 (The vectorization of a product of three matrices is a Kronecker product times the vectorization of the middle matrix)** Let $\mathbf{A}$, $\mathbf{B}$, and $\mathbf{C}$ be [matrices](linear-algebra-matrices.llms.md#def-matrix) whose sizes let the [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) $\mathbf{A}\mathbf{B}\mathbf{C}$ be formed. The [vectorization](linear-algebra-orthonormal-bases.llms.md#def-vectorization) of this product is the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) of ${\mathbf{C}}^{\top}$ and $\mathbf{A}$, times the vectorization of the middle [matrix](linear-algebra-matrices.llms.md#def-matrix), $\mathbf{B}$ [\[2\]](#ref-wikipedia_vectorization):
>
> $${\operatorname{vec}\mathopen{}\left(\mathbf{A}\mathbf{B}\mathbf{C}\right)\mathclose{}}
> = \mathopen{}\left({\mathbf{C}}^{\top} \otimes \mathbf{A}\right)\mathclose{} {\operatorname{vec}\mathopen{}\left(\mathbf{B}\right)\mathclose{}}
> \tag{21}$$

> **NOTE:**
>
> *Proof*. Let $\mathbf{B}_{:,k}$ [denote](https://morrison-lab.github.io/mcs/chapters/expressions-algorithms.html#def-denotes) [column](linear-algebra-matrices.llms.md#def-matrix-column) $k$ of $\mathbf{B}$. Column $j$ of $\mathbf{A}\mathbf{B}\mathbf{C}$ is $\mathbf{A}\mathbf{B}$ times [column](linear-algebra-matrices.llms.md#def-matrix-column) $j$ of $\mathbf{C}$:
>
> $$\begin{aligned}
> (\mathbf{A}\mathbf{B}\mathbf{C})_{:,j}
> &= \mathbf{A}\mathopen{}\left(\mathbf{B}\mathbf{C}_{:,j}\right)\mathclose{}
> && \text{(associativity)}
> \\
> &= \mathbf{A}\sum_{k} {c_{k j}} \mathbf{B}_{:,k}
> && \text{(combine the columns)}
> \\
> &= \sum_{k} \mathopen{}\left({c_{k j}} \mathbf{A}\right)\mathclose{} \mathbf{B}_{:,k}
> && \text{(distribute, and regroup the scalar)}
> \end{aligned}
> \tag{22}$$
>
> These steps are [Theorem 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-matmul-assoc), [Theorem 3 in Subspaces and Rank](linear-algebra-subspaces.llms.md#thm-matvec-columns), and [Theorem 2 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-matmul-distrib) with [Theorem 1 in Generalized Inverses and Linear Systems](linear-algebra-generalized-inverses.llms.md#thm-scalar-matmul).
>
> [Definition 6 in Matrices](linear-algebra-matrices.llms.md#def-matrix-transpose) says that ${c_{k j}}$ is entry $(j, k)$ of ${\mathbf{C}}^{\top}$, so ${c_{k j}} \mathbf{A}$ is [block](linear-algebra-cholesky.llms.md#def-block-matrix) $(j, k)$ of ${\mathbf{C}}^{\top} \otimes \mathbf{A}$. The last line of [Equation 22](#eq-vec-triple-product-column) is therefore the [sum](linear-algebra-vectors.llms.md#def-vector-addition) of the [products](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) of the blocks in the $j$th block [row of](linear-algebra-matrices.llms.md#def-matrix-row) ${\mathbf{C}}^{\top} \otimes \mathbf{A}$ with the matching [columns of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{B}$. That [vector](linear-algebra-vectors.llms.md#def-column-vector) is the $j$th part of $\mathopen{}\left({\mathbf{C}}^{\top} \otimes \mathbf{A}\right)\mathclose{} {\operatorname{vec}\mathopen{}\left(\mathbf{B}\right)\mathclose{}}$, since ${\operatorname{vec}\mathopen{}\left(\mathbf{B}\right)\mathclose{}}$ stacks the [columns](linear-algebra-matrices.llms.md#def-matrix-column) of $\mathbf{B}$. Stacking [Equation 22](#eq-vec-triple-product-column) over all the values of $j$ gives [Equation 21](#eq-vec-triple-product).

> **NOTE:**
>
> **Example 4 (Multiplying on one side only)** Let $\mathbf{A}= \begin{bmatrix}1 & 2 \\ 0 & 1\end{bmatrix}$ and $\mathbf{B}= \begin{bmatrix}1 & 3 \\ 2 & 4\end{bmatrix}$. [Multiplying](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) their [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) by an [identity matrix](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix) does not change it. [Theorem 4](#thm-vec-triple-product) then gives its [vectorization](linear-algebra-orthonormal-bases.llms.md#def-vectorization):
>
> $$\begin{aligned}
> {\operatorname{vec}\mathopen{}\left(\mathbf{A}\mathbf{B}\right)\mathclose{}}
> &= {\operatorname{vec}\mathopen{}\left(\mathbf{A}\mathbf{B}\mathbb{I}\right)\mathclose{}}
> && \text{(multiply by the identity)}
> \\
> &= \mathopen{}\left({\mathbb{I}}^{\top} \otimes \mathbf{A}\right)\mathclose{} {\operatorname{vec}\mathopen{}\left(\mathbf{B}\right)\mathclose{}}
> && \text{(vectorize the product)}
> \\
> &= \begin{bmatrix}
> 1 & 2 & 0 & 0 \\
> 0 & 1 & 0 & 0 \\
> 0 & 0 & 1 & 2 \\
> 0 & 0 & 0 & 1
> \end{bmatrix}
> \begin{bmatrix}1 \\ 2 \\ 3 \\ 4\end{bmatrix}
> && \text{(definition of the Kronecker product)}
> \\
> &= \begin{bmatrix}5 \\ 2 \\ 11 \\ 4\end{bmatrix}.
> && \text{(multiply)}
> \end{aligned}
> \tag{23}$$
>
> Each [block](linear-algebra-cholesky.llms.md#def-block-matrix) on the diagonal is $\mathbf{A}$, and its product with one [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{B}$ is two entries of the answer. Multiplying first gives $\mathbf{A}\mathbf{B}= \begin{bmatrix}5 & 11 \\ 2 & 4\end{bmatrix}$, whose stacked [columns](linear-algebra-matrices.llms.md#def-matrix-column) are the same [vector](linear-algebra-vectors.llms.md#def-column-vector).

# 5 Determinants

> **NOTE:**
>
> **Exercise 5 (The determinant of a diagonal Kronecker product)** Let $\mathbf{A}= \begin{bmatrix}3 & 0 \\ 0 & 1\end{bmatrix}$ and $\mathbf{B}= \begin{bmatrix}1 & 0 \\ 0 & 2\end{bmatrix}$.
>
> Express the [determinant](linear-algebra-determinants.llms.md#def-determinant) of the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) $\mathbf{A}\otimes \mathbf{B}$ in terms of the determinants of $\mathbf{A}$ and $\mathbf{B}$.

> **NOTE:**
>
> *Solution 5*. The [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is a [diagonal matrix](linear-algebra-special-matrices.llms.md#def-diagonal-matrix). Each of its [diagonal entries](linear-algebra-matrices.llms.md#def-diagonal-entry) is a diagonal entry of $\mathbf{A}$ times a diagonal entry of $\mathbf{B}$. Its [determinant](linear-algebra-determinants.llms.md#def-determinant) is the [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) of all four:
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\mathbf{A}\otimes \mathbf{B}\right)\mathclose{}}
> &= (3 \cdot 1)(3 \cdot 2)(1 \cdot 1)(1 \cdot 2)
> && \text{(determinant of a diagonal matrix)}
> \\
> &= (3 \cdot 1)^2 (1 \cdot 2)^2
> && \text{(each entry appears twice)}
> \\
> &= {\mathopen{}\left({\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}\right)\mathclose{}}^{2} {\mathopen{}\left({\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}}\right)\mathclose{}}^{2}
> && \text{(determinant of a diagonal matrix, twice)}
> \end{aligned}
> \tag{24}$$

> **NOTE:**
>
> **Theorem 5 (The determinant of a Kronecker product raises each determinant to the size of the other matrix)** Let $\mathbf{A}$ and $\mathbf{B}$ be [symmetric matrices](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) with [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) entries. Let $n$ [denote](https://morrison-lab.github.io/mcs/chapters/expressions-algorithms.html#def-denotes) the number of [rows of](linear-algebra-matrices.llms.md#def-matrix-row) $\mathbf{A}$, and let $p$ denote the number of [rows](linear-algebra-matrices.llms.md#def-matrix-row) of $\mathbf{B}$. The [determinant](linear-algebra-determinants.llms.md#def-determinant) of their [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is the determinant of $\mathbf{A}$ raised to the number of rows of $\mathbf{B}$, times the determinant of $\mathbf{B}$ raised to the number of rows of $\mathbf{A}$ [\[1\]](#ref-wikipedia_kronecker_product):
>
> $${\det\mathopen{}\left(\mathbf{A}\otimes \mathbf{B}\right)\mathclose{}}
> = {\mathopen{}\left({\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}\right)\mathclose{}}^{p} {\mathopen{}\left({\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}}\right)\mathclose{}}^{n}
> \tag{25}$$

> **NOTE:**
>
> *Proof*. [Theorem 1 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#thm-spectral) gives each of the two [matrices](linear-algebra-matrices.llms.md#def-matrix) an [eigendecomposition](linear-algebra-decompositions.llms.md#def-eigendecomposition):
>
> $$\begin{aligned}
> \mathbf{A}&= \mathbf{Q}\mathbf{\Lambda} {\mathbf{Q}}^{\top},
> &
> \mathbf{B}&= \mathbf{R}\mathbf{M}{\mathbf{R}}^{\top}.
> \end{aligned}
> \tag{26}$$
>
> Let $\lambda_{i}$ [denote](https://morrison-lab.github.io/mcs/chapters/expressions-algorithms.html#def-denotes) [diagonal entry](linear-algebra-matrices.llms.md#def-diagonal-entry) $i$ of $\mathbf{\Lambda}$, and let $\mu_{j}$ denote diagonal entry $j$ of $\mathbf{M}$. The [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) of the two matrices is
>
> $$\begin{aligned}
> \mathbf{A}\otimes \mathbf{B}
> &= \mathopen{}\left(\mathbf{Q}\mathbf{\Lambda} {\mathbf{Q}}^{\top}\right)\mathclose{} \otimes \mathopen{}\left(\mathbf{R}\mathbf{M}{\mathbf{R}}^{\top}\right)\mathclose{}
> && \text{(}\href{#eq-kronecker-det-decompositions}{\text{Equation~26}}\text{)}
> \\
> &= (\mathbf{Q}\otimes \mathbf{R})(\mathbf{\Lambda} \otimes \mathbf{M})\mathopen{}\left({\mathbf{Q}}^{\top} \otimes {\mathbf{R}}^{\top}\right)\mathclose{}
> && \text{(}\href{#thm-kronecker-mixed-product}{\text{Theorem~1}}\text{, twice)}
> \\
> &= (\mathbf{Q}\otimes \mathbf{R})(\mathbf{\Lambda} \otimes \mathbf{M}){(\mathbf{Q}\otimes \mathbf{R})}^{\top}.
> && \text{(}\href{#thm-kronecker-transpose}{\text{Theorem~2}}\text{)}
> \end{aligned}
> \tag{27}$$
>
> The outer factor $\mathbf{Q}\otimes \mathbf{R}$ is an [orthogonal matrix](linear-algebra-special-matrices.llms.md#def-orthogonal-matrix):
>
> $$\begin{aligned}
> {(\mathbf{Q}\otimes \mathbf{R})}^{\top}(\mathbf{Q}\otimes \mathbf{R})
> &= \mathopen{}\left({\mathbf{Q}}^{\top} \otimes {\mathbf{R}}^{\top}\right)\mathclose{}(\mathbf{Q}\otimes \mathbf{R})
> && \text{(}\href{#thm-kronecker-transpose}{\text{Theorem~2}}\text{)}
> \\
> &= {\mathbf{Q}}^{\top} \mathbf{Q} \otimes {\mathbf{R}}^{\top} \mathbf{R}
> && \text{(}\href{#thm-kronecker-mixed-product}{\text{Theorem~1}}\text{)}
> \\
> &= \mathbb{I}\otimes \mathbb{I}
> && \text{(}\href{linear-algebra-special-matrices.html#def-orthogonal-matrix}{\text{Definition~11 in Special Matrices}}\text{, twice)}
> \\
> &= \mathbb{I}
> && \text{(definition of the Kronecker product)}
> \end{aligned}
> \tag{28}$$
>
> The middle factor $\mathbf{\Lambda} \otimes \mathbf{M}$ is a [diagonal matrix](linear-algebra-special-matrices.llms.md#def-diagonal-matrix), whose diagonal entries are the [products](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) $\lambda_{i} \mu_{j}$. [Equation 27](#eq-kronecker-eigendecomposition) is therefore an eigendecomposition of $\mathbf{A}\otimes \mathbf{B}$, and these products are its [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue). The [determinant](linear-algebra-determinants.llms.md#def-determinant) is
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\mathbf{A}\otimes \mathbf{B}\right)\mathclose{}}
> &= \prod_{i=1}^{n} \prod_{j=1}^{p} \lambda_{i} \mu_{j}
> && \text{(}\href{linear-algebra-determinants.html#thm-det-eigenvalues}{\text{Theorem~4 in Determinants}}\text{)}
> \\
> &= \prod_{i=1}^{n} \mathopen{}\left({\mathopen{}\left(\lambda_{i}\right)\mathclose{}}^{p} \prod_{j=1}^{p} \mu_{j}\right)\mathclose{}
> && \text{(the inner product repeats } \lambda_{i} \text{)}
> \\
> &= {\mathopen{}\left(\prod_{i=1}^{n} \lambda_{i}\right)\mathclose{}}^{p} {\mathopen{}\left(\prod_{j=1}^{p} \mu_{j}\right)\mathclose{}}^{n}
> && \text{(the outer product repeats the second factor)}
> \\
> &= {\mathopen{}\left({\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}\right)\mathclose{}}^{p} {\mathopen{}\left({\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}}\right)\mathclose{}}^{n}.
> && \text{(}\href{linear-algebra-determinants.html#thm-det-eigenvalues}{\text{Theorem~4 in Determinants}}\text{, twice)}
> \end{aligned}
> \tag{29}$$
>
> The formula holds for every pair of [square matrices](linear-algebra-matrices.llms.md#def-square-matrix) [\[1\]](#ref-wikipedia_kronecker_product). This proof assumes [symmetric matrices](linear-algebra-special-matrices.llms.md#def-symmetric-matrix) because [Theorem 1 in Eigenvalues and Matrix Decompositions](linear-algebra-decompositions.llms.md#thm-spectral) needs them.

> **NOTE:**
>
> **Example 5 (A determinant of a** $4 \times 4$ matrix from two $2 \times 2$ determinants) Let $\mathbf{A}= \begin{bmatrix}2 & 1 \\ 1 & 2\end{bmatrix}$ and $\mathbf{B}= \begin{bmatrix}1 & 0 \\ 0 & 2\end{bmatrix}$. Their [determinants](linear-algebra-determinants.llms.md#def-determinant) are 3 and 2, and both [matrices](linear-algebra-matrices.llms.md#def-matrix) have two [rows](linear-algebra-matrices.llms.md#def-matrix-row). [Theorem 5](#thm-kronecker-det) gives the determinant of their [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product):
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\begin{bmatrix}
> 2 & 0 & 1 & 0 \\
> 0 & 4 & 0 & 2 \\
> 1 & 0 & 2 & 0 \\
> 0 & 2 & 0 & 4
> \end{bmatrix}\right)\mathclose{}}
> &= 3^2 \cdot 2^2
> && \text{(determinant of a Kronecker product)}
> \\
> &= 36.
> && \text{(multiply)}
> \end{aligned}
> \tag{30}$$

# 6 Eigenvalues

> **NOTE:**
>
> **Exercise 6 (The eigenvalues of a Kronecker product)** Let $\mathbf{A}= \begin{bmatrix}2 & 1 \\ 1 & 2\end{bmatrix}$, which has [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) 3 and 1, and let $\mathbf{B}= \begin{bmatrix}1 & 0 \\ 0 & 2\end{bmatrix}$, which has eigenvalues 1 and 2.
>
> Find the four eigenvalues of the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) $\mathbf{A}\otimes \mathbf{B}$.

> **NOTE:**
>
> *Solution 6*. [Equation 27](#eq-kronecker-eigendecomposition) shows that each [eigenvalue](linear-algebra-decompositions.llms.md#def-eigenvalue) of the [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is an eigenvalue of $\mathbf{A}$ times an eigenvalue of $\mathbf{B}$:
>
> $$\begin{aligned}
> 3 \cdot 1 &= 3,
> &
> 3 \cdot 2 &= 6,
> &
> 1 \cdot 1 &= 1,
> &
> 1 \cdot 2 &= 2.
> \end{aligned}
> \tag{31}$$

> **NOTE:**
>
> **Corollary 1 (The Kronecker product of two positive definite matrices is positive definite)** Let $\mathbf{A}$ and $\mathbf{B}$ be [positive definite matrices](linear-algebra-definite-matrices.llms.md#def-positive-definite). Their [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is also [positive definite](linear-algebra-definite-matrices.llms.md#def-positive-definite):
>
> $${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} (\mathbf{A}\otimes \mathbf{B}) \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} > 0
> \quad \text{for every } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}
> \tag{32}$$

> **NOTE:**
>
> *Proof*. Each of the two [matrices](linear-algebra-matrices.llms.md#def-matrix) is its own [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose). [Theorem 2](#thm-kronecker-transpose) shows that their [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is its own transpose too, which makes it a [symmetric matrix](linear-algebra-special-matrices.llms.md#def-symmetric-matrix). [Equation 27](#eq-kronecker-eigendecomposition) shows that each of its [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) is an eigenvalue of $\mathbf{A}$ times an eigenvalue of $\mathbf{B}$. [Theorem 2 in Definite Matrices](linear-algebra-definite-matrices.llms.md#thm-definite-eigenvalues) shows that both of these eigenvalues are positive, so every eigenvalue of the Kronecker [product](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) is positive. Read in the other direction, [Theorem 2 in Definite Matrices](linear-algebra-definite-matrices.llms.md#thm-definite-eigenvalues) shows that the Kronecker product is [positive definite](linear-algebra-definite-matrices.llms.md#def-positive-definite).

> **NOTE:**
>
> **Example 6 (A Kronecker product of two correlation matrices)** Let $\mathbf{A}= \begin{bmatrix}1 & 0.5 \\ 0.5 & 1\end{bmatrix}$, which has [eigenvalues](linear-algebra-decompositions.llms.md#def-eigenvalue) 1.5 and 0.5, and let $\mathbf{B}= \begin{bmatrix}1 & -0.6 \\ -0.6 & 1\end{bmatrix}$, which has eigenvalues 1.6 and 0.4. Their [Kronecker product](linear-algebra-orthonormal-bases.llms.md#def-kronecker-product) is
>
> $$\mathbf{A}\otimes \mathbf{B}
> = \begin{bmatrix}
> 1 & -0.6 & 0.5 & -0.3 \\
> -0.6 & 1 & -0.3 & 0.5 \\
> 0.5 & -0.3 & 1 & -0.6 \\
> -0.3 & 0.5 & -0.6 & 1
> \end{bmatrix}.
> \tag{33}$$
>
> Its eigenvalues are the four [products](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) 2.4, 0.6, 0.8, and 0.2. All four are positive, as [Corollary 1](#cor-kronecker-pd) says they must be.

Back to top

## References

\[1\]

Wikipedia contributors, “Kronecker product — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Kronecker_product>

\[2\]

Wikipedia contributors, “Vectorization (mathematics) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Vectorization_(mathematics)>
