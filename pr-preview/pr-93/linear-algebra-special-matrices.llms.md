# Special Matrices

Code

Published

Last modified: 2027-01-02 02:11:41 (PST)

Some special matrices appeared earlier:

- the zero matrix ([Definition 7 in Matrices](linear-algebra-matrices.llms.md#def-zero-matrix)), in the section on matrix addition
- [square matrices](linear-algebra-matrices.llms.md#def-square-matrix), in the section that also defines [diagonal entries](linear-algebra-matrices.llms.md#def-diagonal-entry)
- the [identity matrix](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix), in the section on identity matrices

# 1 Powers, symmetry, and diagonal matrices

> **NOTE:**
>
> **Definition 1 (Order of a square matrix)** The **order** of a square matrix ([Definition 10 in Matrices](linear-algebra-matrices.llms.md#def-square-matrix)) is its number of rows, which equals its number of columns.

> **NOTE:**
>
> **Example 1 (Orders of square matrices)** $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ has order $2$, and $[5]$ has order $1$. A $2 \times 3$ matrix has no order, since it is not square ([Example 8 in Matrices](linear-algebra-matrices.llms.md#exm-square-matrix)).

> **NOTE:**
>
> **Definition 2 (Matrix power)** For a square matrix $\mathbf{A}$ of order $p$ and a positive integer $k$, the $k$-th **power** of $\mathbf{A}$ is:
>
> $$\mathbf{A}^k = \underbrace{\mathbf{A}\,\mathbf{A}\cdots\mathbf{A}}_{k \text{ copies}}$$
>
> In particular, $\mathbf{A}^2 = \mathbf{A}\mathbf{A}$.

> **NOTE:**
>
> **Example 2 (Powers of a** $2 \times 2$ matrix) Let $\mathbf{A} = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$. Then
>
> $$\begin{aligned}
> \mathbf{A}^2
> &= \begin{bmatrix} 1 \cdot 1 + 1 \cdot 0 & 1 \cdot 1 + 1 \cdot 1 \\ 0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \end{bmatrix}
> && \text{(definition of matrix multiplication)}
> \\
> &= \begin{bmatrix} 1 & 2 \\ 0 & 1 \end{bmatrix},
> && \text{(multiply and add)}
> \\
> \mathbf{A}^3 = \mathbf{A}^2 \mathbf{A}
> &= \begin{bmatrix} 1 \cdot 1 + 2 \cdot 0 & 1 \cdot 1 + 2 \cdot 1 \\ 0 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 \end{bmatrix}
> && \text{(definition of matrix multiplication)}
> \\
> &= \begin{bmatrix} 1 & 3 \\ 0 & 1 \end{bmatrix}.
> && \text{(multiply and add)}
> \end{aligned}$$
>
> A $2 \times 3$ matrix $\mathbf{B}$ is not square ([Definition 10 in Matrices](linear-algebra-matrices.llms.md#def-square-matrix)), so $\mathbf{B}^2$ is not defined; indeed $\mathbf{B} \mathbf{B}$ would multiply a matrix with $3$ columns by one with $2$ rows, which [Definition 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) does not allow.

> **NOTE:**
>
> **Definition 3 (Symmetric matrix)** A [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) $\mathbf{A}$ is **symmetric** [\[1\]](#ref-wikipedia_symmetric_matrix) if ${\mathbf{A}}^{\top} = \mathbf{A}$, i.e., $a_{ij} = a_{ji}$ for all $i$ and $j$.

> **NOTE:**
>
> *Remark 1* (Symmetric matrices in statistics). Covariance matrices are symmetric: entry $(i, j)$ of the covariance matrix of a random vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{Y}}\vphantom{Y}}$ is ${\operatorname{Cov}\mathopen{}\left(Y_i, Y_j\right)\mathclose{}}$, and ${\operatorname{Cov}\mathopen{}\left(Y_i, Y_j\right)\mathclose{}} = {\operatorname{Cov}\mathopen{}\left(Y_j, Y_i\right)\mathclose{}}$. For example, if ${\operatorname{Var}\mathopen{}\left(Y_1\right)\mathclose{}} = 4$, ${\operatorname{Var}\mathopen{}\left(Y_2\right)\mathclose{}} = 9$, and ${\operatorname{Cov}\mathopen{}\left(Y_1, Y_2\right)\mathclose{}} = 1$, the covariance matrix of $(Y_1, Y_2)$ is
>
> $$\begin{bmatrix} 4 & 1 \\ 1 & 9 \end{bmatrix}.$$

> **NOTE:**
>
> **Example 3 (A matrix that is not symmetric)** $\mathbf{A} = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ is not symmetric:
>
> $$\begin{aligned}
> a_{12} &= 2 \\
> &\ne 3 \\
> &= a_{21}.
> \end{aligned}$$

> **NOTE:**
>
> **Definition 4 (Diagonal matrix)** A [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) $\mathbf{D}$ is a **diagonal matrix** [\[2\]](#ref-wikipedia_diagonal_matrix) if all off-diagonal entries are zero: $d_{ij} = 0$ whenever $i \neq j$:
>
> $$\mathbf{D} =
> \begin{bmatrix}
> d_1    & 0      & \cdots & 0      \\
> 0      & d_2    & \cdots & 0      \\
> \vdots & \vdots & \ddots & \vdots \\
> 0      & 0      & \cdots & d_p
> \end{bmatrix}$$

> **NOTE:**
>
> *Remark 2* ($\operatorname{diag}$ notation). For numbers $d_1, \ldots, d_p$, $\operatorname{diag}(d_1, \ldots, d_p)$ is the $p \times p$ diagonal matrix with diagonal entries $d_1, \ldots, d_p$. For example,
>
> $$\operatorname{diag}(2, 5) = \begin{bmatrix} 2 & 0 \\ 0 & 5 \end{bmatrix},$$
>
> and the $p \times p$ identity matrix is $\mathbf{I}_p = \operatorname{diag}(1, \ldots, 1)$.

> **NOTE:**
>
> **Example 4 (A matrix that is not diagonal)** $\mathbf{D} = \begin{bmatrix} 2 & 1 \\ 0 & 5 \end{bmatrix}$ is not diagonal: its off-diagonal entry $d_{12} = 1 \ne 0$.

> **NOTE:**
>
> **Theorem 1 (Multiplying by a diagonal matrix is an elementwise product)** For any two [vectors](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ in $\mathbb{R}^p$, [multiplying](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ by the [diagonal matrix](#def-diagonal-matrix) that holds $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ gives the [elementwise product](linear-algebra-matrix-multiplication.llms.md#def-elementwise-product) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$:
>
> $${\operatorname{diag}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}}\, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\odot\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \tag{1}$$
>
> where ${\operatorname{diag}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}}$ is the $p \times p$ diagonal matrix whose [diagonal entries](linear-algebra-matrices.llms.md#def-diagonal-entry) are the entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$.

> **NOTE:**
>
> *Proof*. For each [row](linear-algebra-matrices.llms.md#def-matrix-row) $i$,
>
> $$\begin{aligned}
> \mathopen{}\left({\operatorname{diag}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}}\, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}_i
> &= \sum_{j=1}^p\mathopen{}\left({\operatorname{diag}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}}\right)\mathclose{}_{ij}\, y_j
> && \text{(definition of the matrix-vector product)}
> \\
> &= \mathopen{}\left({\operatorname{diag}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}}\right)\mathclose{}_{ii}\, y_i
> && \text{(definition of a diagonal matrix)}
> \\
> &= x_i\, y_i
> && \text{(diagonal entry } i \text{ is } x_i \text{)}
> \\
> &= \mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\odot\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}_i
> && \text{(definition of the elementwise product)}
> \end{aligned}
> \tag{2}$$
>
> The two sides of [Equation 1](#eq-elementwise-diagonal) agree in every entry.

> **NOTE:**
>
> **Example 5 (Converting three heights to one unit)** Three people report their heights in different units, as 70 inches, 165 centimeters, and 1.8 meters. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (70, 165, 1.8)$ hold the reported numbers, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (2.54, 1, 100)$ hold the number of centimeters in each person’s unit. The heights in centimeters are the [elementwise product](linear-algebra-matrix-multiplication.llms.md#def-elementwise-product) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\odot\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$. By [Theorem 1](#thm-elementwise-diagonal), a [diagonal matrix](#def-diagonal-matrix) gives the same numbers:
>
> $$\begin{aligned}
> {\operatorname{diag}\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}}\, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> &= \begin{bmatrix} 2.54 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 100 \end{bmatrix}
> \begin{bmatrix} 70 \\ 165 \\ 1.8 \end{bmatrix}
> && \text{(diagonal matrix of } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\odot\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{#eq-elementwise-diagonal}{\text{Equation~1}}\text{)}
> \\
> &= \begin{bmatrix} 2.54 \cdot 70 \\ 1 \cdot 165 \\ 100 \cdot 1.8 \end{bmatrix}
> && \text{(definition of the elementwise product)}
> \\
> &= \begin{bmatrix} 177.8 \\ 165 \\ 180 \end{bmatrix}
> && \text{(multiply)}
> \end{aligned}
> \tag{3}$$

# 2 Inverse matrices

> **NOTE:**
>
> **Definition 5 (Matrix inverse)**  
>
> For a $p \times p$ [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) $\mathbf{A}$, the **inverse** $\mathbf{A}^{-1}$ (if it exists) is the unique matrix satisfying:
>
> $$\begin{aligned}
> \mathbf{A}\,\mathbf{A}^{-1}
> &= \mathbf{A}^{-1}\,\mathbf{A} \\
> &= \mathbf{I}_p
> \end{aligned}$$

> **NOTE:**
>
> **Definition 6 (Invertible matrix, non-singular matrix)**  
>
> A $p \times p$ [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) $\mathbf{A}$ is **invertible** [\[3\]](#ref-wikipedia_invertible_matrix) (or **non-singular**) if some $p \times p$ matrix $\mathbf{B}$ satisfies
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{B}
> &= \mathbf{B}\mathbf{A} \\
> &= \mathbf{I}_p,
> \end{aligned}$$
>
> where $\mathbf{I}_p$ is the identity matrix ([Definition 3 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix)).

> **NOTE:**
>
> **Example 6 (An invertible matrix)**  
>
> The matrix $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$ is invertible, with $\mathbf{A}^{-1} = \begin{bmatrix} 0.5 & -0.5 \\ 0 & 1 \end{bmatrix}$: multiplying out gives
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{A}^{-1} &= \mathbf{A}^{-1}\mathbf{A} \\
> &= \mathbf{I}_2.
> \end{aligned}$$

> **NOTE:**
>
> *Remark 3* (Invertible matrices and inverses).
>
> Let $\mathbf{A}$ be a $p \times p$ matrix, and suppose that two $p \times p$ matrices $\mathbf{B}$ and $\mathbf{C}$ satisfy
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{B} &= \mathbf{B}\mathbf{A} \\
> &= \mathbf{I}_p
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{C} &= \mathbf{C}\mathbf{A} \\
> &= \mathbf{I}_p.
> \end{aligned}$$
>
> Then
>
> $$\begin{aligned}
> \mathbf{B}
> &= \mathbf{B}\,\mathbf{I}_p
> && \text{(identity matrix)}
> \\
> &= \mathbf{B}(\mathbf{A}\mathbf{C})
> && \text{(} \mathbf{A}\mathbf{C} = \mathbf{I}_p \text{)}
> \\
> &= (\mathbf{B}\mathbf{A})\mathbf{C}
> && \text{(matrix multiplication is associative)}
> \\
> &= \mathbf{I}_p\,\mathbf{C}
> && \text{(} \mathbf{B}\mathbf{A} = \mathbf{I}_p \text{)}
> \\
> &= \mathbf{C}
> && \text{(identity matrix)}
> \end{aligned}$$
>
> The steps use [Theorem 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-matmul-assoc) and [Theorem 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-identity). Since $\mathbf{B} = \mathbf{C}$, at most one matrix satisfies these equations, which is the uniqueness that [Definition 5](#def-matrix-inverse) asserts. When $\mathbf{A}$ is invertible, the matrix $\mathbf{B}$ in [Definition 6](#def-invertible-matrix) is therefore the inverse $\mathbf{A}^{-1}$ of $\mathbf{A}$, and $\mathbf{A}$ is invertible exactly when it has an inverse. For example, for $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$ in [Example 6](#exm-invertible-matrix), $\begin{bmatrix} 0.5 & -0.5 \\ 0 & 1 \end{bmatrix}$ is the only $2 \times 2$ matrix $\mathbf{B}$ with
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{B} &= \mathbf{B}\mathbf{A} \\
> &= \mathbf{I}_2,
> \end{aligned}$$
>
> so it is $\mathbf{A}^{-1}$.

> **NOTE:**
>
> **Exercise 1 (Invertibility of the matrix of ones)** Let $\mathbf{M} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$.
>
> Decide whether $\mathbf{M}$ is [invertible](#def-invertible-matrix).
>
> > **TIP:**
> >
> > Compare the [products](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) of $\mathbf{M}$ with the [vectors](linear-algebra-vectors.llms.md#def-column-vector) $(1, 0)$ and $(0, 1)$.

> **NOTE:**
>
> *Solution 1*.
>
> Each [product](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) is one of the two [columns](linear-algebra-matrices.llms.md#def-matrix-column) in $\mathbf{M}$, and these columns are [equal](linear-algebra-matrices.llms.md#def-matrix-equality):
>
> $$\begin{aligned}
> \mathbf{M} \begin{bmatrix} 1 \\ 0 \end{bmatrix} &= \begin{bmatrix} 1 \\ 1 \end{bmatrix},
> \\
> \mathbf{M} \begin{bmatrix} 0 \\ 1 \end{bmatrix} &= \begin{bmatrix} 1 \\ 1 \end{bmatrix}.
> \end{aligned}
> \tag{4}$$
>
> Suppose that $\mathbf{M}$ were [invertible](#def-invertible-matrix), with [inverse](#def-matrix-inverse) ${\mathbf{M}^{-1}}$. Then for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ in $\mathbb{R}^2$,
>
> $$\begin{aligned}
> {\mathbf{M}^{-1}} (\mathbf{M} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> &= ({\mathbf{M}^{-1}} \mathbf{M})\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-assoc}{\text{Theorem~1 in Matrix Multiplication}}\text{)}
> \\
> &= \mathbf{I}_2\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(}\href{#def-matrix-inverse}{\text{Definition~5}}\text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}.
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-identity}{\text{Theorem~4 in Matrix Multiplication}}\text{)}
> \end{aligned}
> \tag{5}$$
>
> So ${\mathbf{M}^{-1}}(1, 1)$ would equal both $(1, 0)$ and $(0, 1)$, which are different [vectors](linear-algebra-vectors.llms.md#def-column-vector). One product cannot equal two different vectors, so $\mathbf{M}$ is not [invertible](#def-invertible-matrix).

> **NOTE:**
>
> **Definition 7 (Singular matrix)**  
>
> A [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) is **singular** if it is not [invertible](#def-invertible-matrix) [\[3\]](#ref-wikipedia_invertible_matrix).

> **NOTE:**
>
> **Example 7 (A singular matrix flattens the unit square)** The [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{M} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ is [singular](#def-singular-matrix), by [Exercise 1](#exr-matrix-without-inverse). The [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$ from [Example 6](#exm-invertible-matrix) is not. [Figure 1](#fig-singular-matrix) shows where each of them sends every [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) of the unit square. $\mathbf{A}$ sends different points to different points, so its [inverse](#def-matrix-inverse) can send each one back. $\mathbf{M}$ sends $(x_1, x_2)$ to $(x_1 + x_2, x_1 + x_2)$, so all the points with the same [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) land together on a line, and nothing can tell them apart afterwards.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > square_sm <- tibble::tribble(
> >   ~x1, ~x2,
> >   0, 0,
> >   1, 0,
> >   1, 1,
> >   0, 1
> > )
> > image_a <- square_sm |>
> >   dplyr::mutate(
> >     matrix = "Invertible matrix A",
> >     image_x1 = 2 * x1 + x2,
> >     image_x2 = x2
> >   )
> > image_m <- square_sm |>
> >   dplyr::mutate(
> >     matrix = "Singular matrix M",
> >     image_x1 = x1 + x2,
> >     image_x2 = x1 + x2
> >   )
> > images_sm <- image_a |>
> >   dplyr::bind_rows(image_m) |>
> >   labelled::set_variable_labels(
> >     image_x1 = "First coordinate",
> >     image_x2 = "Second coordinate"
> >   )
> > images_sm |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = image_x1, y = image_x2) +
> >   ggplot2::geom_polygon(
> >     fill = "#0072B2",
> >     alpha = 0.3,
> >     colour = "#0072B2",
> >     linewidth = 1
> >   ) +
> >   ggplot2::geom_polygon(
> >     ggplot2::aes(x = x1, y = x2),
> >     fill = NA,
> >     colour = "#D55E00",
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::facet_wrap("matrix") +
> >   ggplot2::coord_fixed()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> > import numpy as np
> > from matplotlib.colors import to_rgba
> >
> > square = np.array([[0, 1, 1, 0], [0, 0, 1, 1]])
> > matrices = {
> >     "Invertible matrix A": np.array([[2, 1], [0, 1]]),
> >     "Singular matrix M": np.ones((2, 2)),
> > }
> > pale_blue = to_rgba("#0072B2", 0.3)
> > fig, axes = plt.subplots(
> >     1, 2, figsize=(7, 3.5), sharex=True, sharey=True, layout="constrained"
> > )
> > for ax, name in zip(axes, matrices):
> >     image = matrices[name] @ square
> >     ax.fill(
> >         *image, facecolor=pale_blue, edgecolor="#0072B2", linewidth=2
> >     )
> >     ax.fill(*square, fill=False, edgecolor="#D55E00", linestyle="dashed")
> >     ax.set_title(name)
> >     ax.set_aspect("equal")
> >     ax.set_xlabel("First coordinate")
> > axes[0].set_ylabel("Second coordinate")
> > plt.show();
> > ```
> >
> > ## R
> >
> > [![Two panels on equal axes. In both, a dashed square has corners (0, 0), (1, 0), (1, 1) and (0, 1). In the panel for the invertible matrix A, the solid blue image of the square is a parallelogram with corners (0, 0), (2, 0), (3, 1) and (1, 1). In the panel for the singular matrix M, the image is a line segment from (0, 0) to (2, 2), with no area.](linear-algebra-special-matrices_files/figure-html/singular-matrix-fig-r-1.png)](linear-algebra-special-matrices_files/figure-html/singular-matrix-fig-r-1.png "Figure 1: The unit square (dashed, vermilion) and its image (solid, blue) under \mathbf{A} = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}, which is a parallelogram, and under \mathbf{M} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}, which is a line segment.")
> >
> > ## Python
> >
> > [![Two panels on equal axes. In both, a dashed square has corners (0, 0), (1, 0), (1, 1) and (0, 1). In the panel for the invertible matrix A, the solid blue image of the square is a parallelogram with corners (0, 0), (2, 0), (3, 1) and (1, 1). In the panel for the singular matrix M, the image is a line segment from (0, 0) to (2, 2), with no area.](linear-algebra-special-matrices_files/figure-html/singular-matrix-fig-python-1.png)](linear-algebra-special-matrices_files/figure-html/singular-matrix-fig-python-1.png "Figure 1: The unit square (dashed, vermilion) and its image (solid, blue) under \mathbf{A} = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}, which is a parallelogram, and under \mathbf{M} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}, which is a line segment.")
> >
> > Figure 1: The unit square (dashed, vermilion) and its [image](https://morrison-lab.github.io/mcs/chapters/functions.html#def-image) (solid, blue) under $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$, which is a parallelogram, and under $\mathbf{M} = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$, which is a [line segment](https://morrison-lab.github.io/mds/algebra-convexity.html#def-line-segment).

> **NOTE:**
>
> **Theorem 2 (Inverse of a product)** If $\mathbf{A}$ and $\mathbf{B}$ are invertible $p \times p$ matrices, then $\mathbf{A}\mathbf{B}$ is invertible, and
>
> $$(\mathbf{A}\mathbf{B})^{-1} = \mathbf{B}^{-1}\mathbf{A}^{-1}$$

> **NOTE:**
>
> *Proof*. Multiply $\mathbf{A}\mathbf{B}$ by the candidate inverse on the right:
>
> $$\begin{aligned}
> (\mathbf{A}\mathbf{B})(\mathbf{B}^{-1}\mathbf{A}^{-1})
> &= \mathbf{A}(\mathbf{B}\mathbf{B}^{-1})\mathbf{A}^{-1}
> && \text{(matrix multiplication is associative)}
> \\
> &= \mathbf{A}\,\mathbf{I}_p\,\mathbf{A}^{-1}
> && \text{(definition of } \mathbf{B}^{-1} \text{)}
> \\
> &= \mathbf{A}\mathbf{A}^{-1}
> && \text{(identity matrix)}
> \\
> &= \mathbf{I}_p
> && \text{(definition of } \mathbf{A}^{-1} \text{)}
> \end{aligned}$$
>
> and on the left:
>
> $$\begin{aligned}
> (\mathbf{B}^{-1}\mathbf{A}^{-1})(\mathbf{A}\mathbf{B})
> &= \mathbf{B}^{-1}(\mathbf{A}^{-1}\mathbf{A})\mathbf{B}
> && \text{(matrix multiplication is associative)}
> \\
> &= \mathbf{B}^{-1}\,\mathbf{I}_p\,\mathbf{B}
> && \text{(definition of } \mathbf{A}^{-1} \text{)}
> \\
> &= \mathbf{B}^{-1}\mathbf{B}
> && \text{(identity matrix)}
> \\
> &= \mathbf{I}_p
> && \text{(definition of } \mathbf{B}^{-1} \text{)}
> \end{aligned}$$
>
> So $\mathbf{B}^{-1}\mathbf{A}^{-1}$ satisfies [Definition 5](#def-matrix-inverse) for $\mathbf{A}\mathbf{B}$. The steps use [Theorem 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-matmul-assoc) and [Theorem 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-identity).

> **NOTE:**
>
> **Theorem 3 (Inverse of a transpose)** If $\mathbf{A}$ is an invertible $p \times p$ matrix, then ${\mathbf{A}}^{\top}$ is invertible, and
>
> $${\mathopen{}\left({\mathbf{A}}^{\top}\right)\mathclose{}}^{-1} = {\mathopen{}\left(\mathbf{A}^{-1}\right)\mathclose{}}^{\top}$$

> **NOTE:**
>
> *Proof*. Multiply ${\mathbf{A}}^{\top}$ by the candidate inverse on each side:
>
> $$\begin{aligned}
> {\mathbf{A}}^{\top}\,{\mathopen{}\left(\mathbf{A}^{-1}\right)\mathclose{}}^{\top}
> &= {\mathopen{}\left(\mathbf{A}^{-1}\mathbf{A}\right)\mathclose{}}^{\top}
> && \text{(transpose of a product)}
> \\
> &= {\mathbf{I}_p}^{\top}
> && \text{(definition of } \mathbf{A}^{-1} \text{)}
> \\
> &= \mathbf{I}_p
> && \text{(} \mathbf{I}_p \text{ is symmetric)}
> \end{aligned}$$
>
> $$\begin{aligned}
> {\mathopen{}\left(\mathbf{A}^{-1}\right)\mathclose{}}^{\top}\,{\mathbf{A}}^{\top}
> &= {\mathopen{}\left(\mathbf{A}\mathbf{A}^{-1}\right)\mathclose{}}^{\top}
> && \text{(transpose of a product)}
> \\
> &= {\mathbf{I}_p}^{\top}
> && \text{(definition of } \mathbf{A}^{-1} \text{)}
> \\
> &= \mathbf{I}_p
> && \text{(} \mathbf{I}_p \text{ is symmetric)}
> \end{aligned}$$
>
> So ${\mathopen{}\left(\mathbf{A}^{-1}\right)\mathclose{}}^{\top}$ satisfies [Definition 5](#def-matrix-inverse) for ${\mathbf{A}}^{\top}$. The first step of each display is [Theorem 2 in Transposes of Sums and Products](linear-algebra-transposes.llms.md#thm-transpose-product).

> **NOTE:**
>
> **Example 8 (Inverting a transpose)** For $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$, [Example 6](#exm-invertible-matrix) gives $\mathbf{A}^{-1} = \begin{bmatrix} 0.5 & -0.5 \\ 0 & 1 \end{bmatrix}$, so [Theorem 3](#thm-inverse-transpose) says
>
> $$\begin{aligned}
> {\mathopen{}\left({\mathbf{A}}^{\top}\right)\mathclose{}}^{-1}
> &= {\mathopen{}\left(\begin{bmatrix} 2 & 0 \\ 1 & 1 \end{bmatrix}\right)\mathclose{}}^{-1} \\
> &= {\mathopen{}\left(\mathbf{A}^{-1}\right)\mathclose{}}^{\top} \\
> &= \begin{bmatrix} 0.5 & 0 \\ -0.5 & 1 \end{bmatrix},
> \end{aligned}$$
>
> and multiplying $\begin{bmatrix} 2 & 0 \\ 1 & 1 \end{bmatrix}\begin{bmatrix} 0.5 & 0 \\ -0.5 & 1 \end{bmatrix}$ out does give $\mathbf{I}_2$.

> **NOTE:**
>
> **Corollary 1 (The inverse of a symmetric matrix is symmetric)** If $\mathbf{A}$ is symmetric and invertible, then $\mathbf{A}^{-1}$ is symmetric.

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\mathopen{}\left(\mathbf{A}^{-1}\right)\mathclose{}}^{\top}
> &= {\mathopen{}\left({\mathbf{A}}^{\top}\right)\mathclose{}}^{-1}
> && \text{(inverse of a transpose)}
> \\
> &= \mathbf{A}^{-1}
> && \text{(} \mathbf{A} \text{ is symmetric)}
> \end{aligned}$$
>
> The first step is [Theorem 3](#thm-inverse-transpose).

> **NOTE:**
>
> **Example 9 (Inverting a symmetric matrix)** $\mathbf{S} = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ is symmetric, and $\mathbf{S}^{-1} = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$ is symmetric too, as [Corollary 1](#cor-inverse-symmetric) says.

> **NOTE:**
>
> **Theorem 4 (An invertible factor can be canceled)** Let $\mathbf{A}$ be an invertible $p \times p$ matrix ([Definition 6](#def-invertible-matrix)), and let $\mathbf{B}$ and $\mathbf{C}$ be $p \times n$ matrices. If $\mathbf{A}\mathbf{B} = \mathbf{A}\mathbf{C}$, then $\mathbf{B} = \mathbf{C}$.

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> \mathbf{B}
> &= \mathbf{I}_p\,\mathbf{B}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-identity}{\text{Theorem~4 in Matrix Multiplication}}\text{)}
> \\
> &= (\mathbf{A}^{-1}\mathbf{A})\,\mathbf{B}
> && \text{(}\href{#def-matrix-inverse}{\text{Definition~5}}\text{)}
> \\
> &= \mathbf{A}^{-1}(\mathbf{A}\mathbf{B})
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-assoc}{\text{Theorem~1 in Matrix Multiplication}}\text{)}
> \\
> &= \mathbf{A}^{-1}(\mathbf{A}\mathbf{C})
> && \text{(} \mathbf{A}\mathbf{B} = \mathbf{A}\mathbf{C} \text{)}
> \\
> &= (\mathbf{A}^{-1}\mathbf{A})\,\mathbf{C}
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-matmul-assoc}{\text{Theorem~1 in Matrix Multiplication}}\text{)}
> \\
> &= \mathbf{I}_p\,\mathbf{C}
> && \text{(}\href{#def-matrix-inverse}{\text{Definition~5}}\text{)}
> \\
> &= \mathbf{C}.
> && \text{(}\href{linear-algebra-matrix-multiplication.html#thm-identity}{\text{Theorem~4 in Matrix Multiplication}}\text{)}
> \end{aligned}$$
>
> $\square$

> **NOTE:**
>
> **Corollary 2 (An invertible factor can be canceled on the right)** Let $\mathbf{A}$ be an invertible $p \times p$ matrix, and let $\mathbf{B}$ and $\mathbf{C}$ be $n \times p$ matrices. If $\mathbf{B}\mathbf{A} = \mathbf{C}\mathbf{A}$, then $\mathbf{B} = \mathbf{C}$.
>
> The proof of [Theorem 4](#thm-invertible-cancel) works with every product reversed: multiply both sides on the right by $\mathbf{A}^{-1}$.

> **NOTE:**
>
> **Example 10 (Solving for a matrix by canceling an invertible factor)** Let $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$, which is invertible with $\mathbf{A}^{-1} = \begin{bmatrix} 0.5 & -0.5 \\ 0 & 1 \end{bmatrix}$ ([Example 6](#exm-invertible-matrix)). If $\mathbf{A}\mathbf{B} = \begin{bmatrix} 3 \\ 1 \end{bmatrix}$ for a $2 \times 1$ matrix $\mathbf{B}$, then multiplying both sides on the left by $\mathbf{A}^{-1}$, as in the proof of [Theorem 4](#thm-invertible-cancel),
>
> $$\begin{aligned}
> \mathbf{B}
> &= \mathbf{A}^{-1} \begin{bmatrix} 3 \\ 1 \end{bmatrix} \\
> &= \begin{bmatrix} 1 \\ 1 \end{bmatrix}.
> \end{aligned}$$
>
> Check: $\mathbf{A} \begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 2 + 1 \\ 0 + 1 \end{bmatrix} = \begin{bmatrix} 3 \\ 1 \end{bmatrix}$.

> **NOTE:**
>
> **Example 11 (A product of two nonzero matrices can be the zero matrix)** With
>
> $$\mathbf{A} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix},
> \qquad
> \mathbf{B} = \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix},$$
>
> neither matrix is the zero matrix ([Definition 7 in Matrices](linear-algebra-matrices.llms.md#def-zero-matrix)), but
>
> $$\begin{aligned}
> \mathbf{A}\mathbf{B}
> &= \begin{bmatrix} 1 \cdot 0 + 0 \cdot 0 & 1 \cdot 0 + 0 \cdot 1 \\ 0 \cdot 0 + 0 \cdot 0 & 0 \cdot 0 + 0 \cdot 1 \end{bmatrix} \\
> &= \mathbf{0}_{2 \times 2}.
> \end{aligned}$$
>
> For numbers, $ab = 0$ forces $a = 0$ or $b = 0$. For matrices it does not.
>
> Because $\mathbf{A}\mathbf{0}_{2 \times 2} = \mathbf{0}_{2 \times 2} = \mathbf{A}\mathbf{B}$ while $\mathbf{B} \neq \mathbf{0}_{2 \times 2}$, the factor $\mathbf{A}$ cannot be canceled from $\mathbf{A}\mathbf{B} = \mathbf{A}\mathbf{0}_{2 \times 2}$. This does not contradict [Theorem 4](#thm-invertible-cancel), because $\mathbf{A}$ is singular: its second row is zero, so $\mathbf{A}\mathbf{C}$ has a zero second row for every $2 \times 2$ matrix $\mathbf{C}$, and $\mathbf{A}\mathbf{C}$ can never be $\mathbf{I}_2$.

> **NOTE:**
>
> *Remark 4* (Matrix addition compared with addition of numbers). Matrix addition has every property that addition of numbers has: it is commutative ([Theorem 3 in Matrices](linear-algebra-matrices.llms.md#thm-matadd-commutative)), associative ([Theorem 4 in Matrices](linear-algebra-matrices.llms.md#thm-matadd-assoc)), has the zero matrix as its identity ([Theorem 5 in Matrices](linear-algebra-matrices.llms.md#thm-matadd-identity)), and gives each matrix a negative ([Theorem 6 in Matrices](linear-algebra-matrices.llms.md#thm-matadd-inverse)). The only new condition is that $\mathbf{A} + \mathbf{B}$ is defined only when $\mathbf{A}$ and $\mathbf{B}$ have the same dimensions.

> **NOTE:**
>
> *Remark 5* (Matrix multiplication compared with multiplication of numbers). Matrix multiplication keeps three properties of multiplication of numbers: it is associative ([Theorem 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-matmul-assoc)), it is distributive over addition ([Theorem 2 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-matmul-distrib)), and it has an identity, $\mathbf{I}_p$ ([Theorem 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-identity)). It differs from multiplication of numbers in four ways:
>
> - $\mathbf{A}\mathbf{B}$ is defined only when the number of columns of $\mathbf{A}$ equals the number of rows of $\mathbf{B}$ ([Definition 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult)).
> - It is not commutative: $\mathbf{A}\mathbf{B} \neq \mathbf{B}\mathbf{A}$ in general ([Remark 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#rem-matmul-not-commutative)).
> - A nonzero [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) need not have an [inverse](#def-matrix-inverse) ([Example 7](#exm-singular-matrix)).
> - $\mathbf{A}\mathbf{B} = \mathbf{0}$ can hold with $\mathbf{A} \neq \mathbf{0}$ and $\mathbf{B} \neq \mathbf{0}$ ([Example 11](#exm-matmul-zero-divisors)), so a factor cannot be canceled from $\mathbf{A}\mathbf{B} = \mathbf{A}\mathbf{C}$ unless it is invertible ([Theorem 4](#thm-invertible-cancel)).

# 3 Idempotent and projection matrices

> **NOTE:**
>
> **Definition 8 (Idempotent matrix (projection matrix))** A [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) $\mathbf{A}$ is **idempotent** [\[4\]](#ref-wikipedia_idempotent_matrix), or a **projection matrix** [\[5\]](#ref-wikipedia_projection_linear_algebra), if
>
> $$\mathbf{A}^2 = \mathbf{A}$$

> **NOTE:**
>
> **Example 12 (An idempotent matrix)** For $\mathbf{P} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$,
>
> $$\begin{aligned}
> \mathbf{P}^2
> &= \begin{bmatrix} 1 \cdot 1 + 0 \cdot 0 & 1 \cdot 0 + 0 \cdot 0 \\ 0 \cdot 1 + 0 \cdot 0 & 0 \cdot 0 + 0 \cdot 0 \end{bmatrix}
> && \text{(definition of matrix multiplication)}
> \\
> &= \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix} \\
> &= \mathbf{P},
> && \text{(multiply and add)}
> \end{aligned}$$
>
> so $\mathbf{P}$ is idempotent.

> **NOTE:**
>
> **Example 13 (A matrix that is not idempotent)** For $\mathbf{A} = \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix}$,
>
> $$\begin{aligned}
> \mathbf{A}^2
> &= \begin{bmatrix} 2 \cdot 2 + 0 \cdot 0 & 2 \cdot 0 + 0 \cdot 0 \\ 0 \cdot 2 + 0 \cdot 0 & 0 \cdot 0 + 0 \cdot 0 \end{bmatrix} \\
> &= \begin{bmatrix} 4 & 0 \\ 0 & 0 \end{bmatrix} \\
> &\ne \mathbf{A},
> \end{aligned}$$
>
> so $\mathbf{A}$ is not idempotent.

> **NOTE:**
>
> **Definition 9 (Orthogonal projection matrix)** A [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) $\mathbf{P}$ is an **orthogonal projection matrix** (also called an **orthogonal projector**) if it is both symmetric ([Definition 3](#def-symmetric-matrix)) and idempotent ([Definition 8](#def-idempotent-matrix)):
>
> $${\mathbf{P}}^{\top} = \mathbf{P}
> \qquad \text{and} \qquad
> \mathbf{P}^2 = \mathbf{P}$$

> **NOTE:**
>
> **Definition 10 (Oblique projection)** A square matrix is an **oblique projection** if it is idempotent ([Definition 8](#def-idempotent-matrix)) but not symmetric ([Definition 3](#def-symmetric-matrix)).

> **NOTE:**
>
> **Example 14 (An orthogonal projection matrix)** $\mathbf{P} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ is [symmetric](#def-symmetric-matrix), and $\mathbf{P}^2 = \mathbf{P}$, so $\mathbf{P}$ is an [orthogonal projection matrix](#def-projection-matrix); it maps $(v_1, v_2)$ to $(v_1, 0)$. For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 2)$, $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 0)$, and the [vector](linear-algebra-vectors.llms.md#def-column-vector) from $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} - \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (0, 2)$, which is [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to the horizontal axis: $(0, 2) \cdot (1, 0) = 0$. [Figure 2](#fig-projection-matrix-2d) draws $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$, $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ and the segment between them.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > arrow_length <- grid::unit(0.12, "inches")
> > vector_arrow <- grid::arrow(length = arrow_length)
> > orth_vectors <- tibble::tribble(
> >   ~x, ~y, ~xend, ~yend, ~vector,
> >   0, 0, 1, 2, "v = (1, 2)",
> >   0, 0, 1, 0, "Pv = (1, 0)"
> > ) |>
> >   labelled::set_variable_labels(
> >     x = "first coordinate",
> >     y = "second coordinate"
> >   )
> > orth_residual <- tibble::tibble(
> >   x = 1,
> >   y = 2,
> >   xend = 1,
> >   yend = 0,
> >   segment = "from v to Pv"
> > ) |>
> >   labelled::set_variable_labels(
> >     x = "first coordinate",
> >     y = "second coordinate"
> >   )
> > segment_aes <- ggplot2::aes(x = x, y = y, xend = xend, yend = yend)
> > vector_aes <- ggplot2::aes(colour = vector)
> > vector_colours <- c("#D55E00", "#0072B2")
> > names(vector_colours) <- c("v = (1, 2)", "Pv = (1, 0)")
> > residual_aes <- ggplot2::aes(linetype = segment)
> > x_limits <- c(-0.5, 3.5)
> > y_limits <- c(-0.5, 2.5)
> > orth_vectors |>
> >   ggplot2::ggplot() +
> >   segment_aes +
> >   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
> >   ggplot2::geom_segment(
> >     data = orth_residual,
> >     mapping = residual_aes
> >   ) +
> >   ggplot2::geom_segment(
> >     mapping = vector_aes,
> >     arrow = vector_arrow,
> >     linewidth = 1
> >   ) +
> >   ggplot2::scale_linetype_manual(values = "dashed") +
> >   ggplot2::scale_colour_manual(values = vector_colours) +
> >   ggplot2::coord_fixed(xlim = x_limits, ylim = y_limits) +
> >   ggplot2::labs(
> >     colour = NULL,
> >     linetype = NULL
> >   ) +
> >   ggplot2::theme(legend.position = "bottom", legend.direction = "vertical")
> > ```
> >
> > [![A grey horizontal line, the first-coordinate axis. An arrow from the origin to v = (1, 2) and an arrow from the origin to Pv = (1, 0) on the axis. A dashed segment drops straight down from v to Pv, meeting the axis at a right angle.](linear-algebra-special-matrices_files/figure-html/projection-matrix-2d-plot-3.png)](linear-algebra-special-matrices_files/figure-html/projection-matrix-2d-plot-3.png "Figure 2: The orthogonal projection matrix \mathbf{P} of Example 14 maps \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 2) to \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 0) on the horizontal axis (gray). The segment from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} to \mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} (dashed) meets the axis at a right angle.")
> >
> > Figure 2: The [orthogonal projection matrix](#def-projection-matrix) $\mathbf{P}$ of [Example 14](#exm-projection-matrix) [maps](https://morrison-lab.github.io/mcs/functions.html#def-function) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 2)$ to $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 0)$ on the horizontal axis (gray). The segment from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ to $\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ (dashed) meets the axis at a right [angle](linear-algebra-angles.llms.md#def-angle).
>
> The same holds in $\mathbb{R}^3$. $\mathbf{P}_3 = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ is [symmetric](#def-symmetric-matrix), and, since it is [diagonal](#def-diagonal-matrix) with entries $0$ and $1$, $\mathbf{P}_3^2 = \operatorname{diag}(1^2, 1^2, 0^2) = \mathbf{P}_3$. It [maps](https://morrison-lab.github.io/mcs/functions.html#def-function) $(v_1, v_2, v_3)$ to $(v_1, v_2, 0)$, a [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) on the horizontal plane. For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 1, 2)$, $\mathbf{P}_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 1, 0)$, and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} - \mathbf{P}_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (0, 0, 2)$ points straight up, [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to every [vector](linear-algebra-vectors.llms.md#def-column-vector) $(a, b, 0)$ in the plane: $(0, 0, 2) \cdot (a, b, 0) = 0$. [Figure 3](#fig-projection-matrix-3d) draws them.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > plane_grid <- c(-0.5, 3.5)
> > plane_height <- matrix(0, nrow = 2, ncol = 2)
> > plane_colours <- c("#56B4E9", "#56B4E9")
> > plane_stops <- c(0, 1)
> > plane_scale <- list(plane_stops, plane_colours)
> > v_path <- tibble::tribble(
> >   ~x1, ~x2, ~x3, ~tip,
> >   0, 0, 0, "",
> >   1, 1, 2, "v"
> > )
> > pv_path <- tibble::tribble(
> >   ~x1, ~x2, ~x3, ~tip,
> >   0, 0, 0, "",
> >   1, 1, 0, "Pv"
> > )
> > gap_path <- tibble::tribble(
> >   ~x1, ~x2, ~x3,
> >   1, 1, 2,
> >   1, 1, 0
> > )
> > v_line <- list(color = "#D55E00", width = 6)
> > pv_line <- list(color = "#0072B2", width = 6)
> > gap_line <- list(color = "#000000", width = 4, dash = "dash")
> > x1_axis <- list(title = "x<sub>1</sub>")
> > x2_axis <- list(title = "x<sub>2</sub>")
> > x3_axis <- list(title = "x<sub>3</sub>")
> > scene_eye <- list(x = 1.8, y = -1.6, z = 0.9)
> > scene_camera <- list(eye = scene_eye)
> > scene <- list(
> >   xaxis = x1_axis,
> >   yaxis = x2_axis,
> >   zaxis = x3_axis,
> >   aspectmode = "data",
> >   camera = scene_camera
> > )
> > legend_below <- list(orientation = "h", x = 0, y = 0)
> > plotly::plot_ly() |>
> >   plotly::add_surface(
> >     x = plane_grid,
> >     y = plane_grid,
> >     z = plane_height,
> >     colorscale = plane_scale,
> >     showscale = FALSE,
> >     opacity = 0.5,
> >     name = "plane x3 = 0",
> >     showlegend = TRUE
> >   ) |>
> >   plotly::add_trace(
> >     data = v_path,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~x3,
> >     text = ~tip,
> >     type = "scatter3d",
> >     mode = "lines+text",
> >     line = v_line,
> >     name = "v = (1, 1, 2)"
> >   ) |>
> >   plotly::add_trace(
> >     data = pv_path,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~x3,
> >     text = ~tip,
> >     type = "scatter3d",
> >     mode = "lines+text",
> >     line = pv_line,
> >     name = "Pv = (1, 1, 0)"
> >   ) |>
> >   plotly::add_trace(
> >     data = gap_path,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~x3,
> >     type = "scatter3d",
> >     mode = "lines",
> >     line = gap_line,
> >     name = "from v to Pv"
> >   ) |>
> >   plotly::layout(scene = scene, legend = legend_below)
> > ```
> >
> > Figure 3: The [orthogonal projection matrix](#def-projection-matrix) $\mathbf{P}_3$ of [Example 14](#exm-projection-matrix) [maps](https://morrison-lab.github.io/mcs/functions.html#def-function) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 1, 2)$ to $\mathbf{P}_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 1, 0)$ in the plane $x_3 = 0$ (blue). The segment from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ to $\mathbf{P}_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ (dashed) is perpendicular to the plane.

> **NOTE:**
>
> **Example 15 (An oblique projection matrix)** $\mathbf{Q} = \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$ is [idempotent](#def-idempotent-matrix):
>
> $$\begin{aligned}
> \mathbf{Q}^2
> &= \begin{bmatrix} 1 \cdot 1 + 1 \cdot 0 & 1 \cdot 1 + 1 \cdot 0 \\ 0 \cdot 1 + 0 \cdot 0 & 0 \cdot 1 + 0 \cdot 0 \end{bmatrix} \\
> &= \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix} \\
> &= \mathbf{Q},
> \end{aligned}
> \tag{6}$$
>
> but ${\mathbf{Q}}^{\top} \neq \mathbf{Q}$, so $\mathbf{Q}$ is an [oblique projection](#def-oblique-projection), not an [orthogonal projection matrix](#def-projection-matrix). It [maps](https://morrison-lab.github.io/mcs/functions.html#def-function) $(v_1, v_2)$ to $(v_1 + v_2, 0)$, a [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) on the horizontal axis, as $\mathbf{P}$ in [Example 14](#exm-projection-matrix) does, but along a slanted line instead of straight down. For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 2)$, $\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (3, 0)$, and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} - \mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (-2, 2)$, which is not [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to the axis: $(-2, 2) \cdot (1, 0) = -2 \neq 0$. Every [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} - \mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (-v_2, v_2)$ lies on the line $\operatorname{span}\mathopen{}\left\{(1, -1)\right\}\mathclose{}$, so $\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is the [projection](linear-algebra-direct-sums.llms.md#def-projection) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ onto the horizontal axis along that line. [Figure 4](#fig-oblique-projection-matrix-2d) draws $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$, $\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ and the segment between them.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > arrow_length <- grid::unit(0.12, "inches")
> > vector_arrow <- grid::arrow(length = arrow_length)
> > oblique_vectors <- tibble::tribble(
> >   ~x, ~y, ~xend, ~yend, ~vector,
> >   0, 0, 1, 2, "v = (1, 2)",
> >   0, 0, 3, 0, "Qv = (3, 0)"
> > ) |>
> >   labelled::set_variable_labels(
> >     x = "first coordinate",
> >     y = "second coordinate"
> >   )
> > oblique_residual <- tibble::tibble(
> >   x = 1,
> >   y = 2,
> >   xend = 3,
> >   yend = 0,
> >   segment = "from v to Qv"
> > ) |>
> >   labelled::set_variable_labels(
> >     x = "first coordinate",
> >     y = "second coordinate"
> >   )
> > segment_aes <- ggplot2::aes(x = x, y = y, xend = xend, yend = yend)
> > vector_aes <- ggplot2::aes(colour = vector)
> > vector_colours <- c("#D55E00", "#0072B2")
> > names(vector_colours) <- c("v = (1, 2)", "Qv = (3, 0)")
> > residual_aes <- ggplot2::aes(linetype = segment)
> > x_limits <- c(-0.5, 3.5)
> > y_limits <- c(-0.5, 2.5)
> > oblique_vectors |>
> >   ggplot2::ggplot() +
> >   segment_aes +
> >   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
> >   ggplot2::geom_segment(
> >     data = oblique_residual,
> >     mapping = residual_aes
> >   ) +
> >   ggplot2::geom_segment(
> >     mapping = vector_aes,
> >     arrow = vector_arrow,
> >     linewidth = 1
> >   ) +
> >   ggplot2::scale_linetype_manual(values = "dashed") +
> >   ggplot2::scale_colour_manual(values = vector_colours) +
> >   ggplot2::coord_fixed(xlim = x_limits, ylim = y_limits) +
> >   ggplot2::labs(
> >     colour = NULL,
> >     linetype = NULL
> >   ) +
> >   ggplot2::theme(legend.position = "bottom", legend.direction = "vertical")
> > ```
> >
> > [![A grey horizontal line, the first-coordinate axis. An arrow from the origin to v = (1, 2) and an arrow from the origin to Qv = (3, 0) on the axis. A dashed segment runs down and to the right from v to Qv, meeting the axis at a 45-degree angle, not a right angle.](linear-algebra-special-matrices_files/figure-html/oblique-projection-matrix-2d-plot-1.png)](linear-algebra-special-matrices_files/figure-html/oblique-projection-matrix-2d-plot-1.png "Figure 4: The oblique projection \mathbf{Q} of Example 15 maps \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 2) to \mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (3, 0) on the horizontal axis (gray). The segment from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} to \mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} (dashed) runs along (1, -1) and meets the axis at 45 degrees, not at a right angle. ")
> >
> > Figure 4: The [oblique projection](#def-oblique-projection) $\mathbf{Q}$ of [Example 15](#exm-oblique-projection-matrix) [maps](https://morrison-lab.github.io/mcs/functions.html#def-function) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 2)$ to $\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (3, 0)$ on the horizontal axis (gray). The segment from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ to $\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ (dashed) runs along $(1, -1)$ and meets the axis at $45$ degrees, not at a right [angle](linear-algebra-angles.llms.md#def-angle).
>
> The same holds in $\mathbb{R}^3$. Let
>
> $$\mathbf{Q}_3 = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix}.
> \tag{7}$$
>
> Then
>
> $$\begin{aligned}
> \mathbf{Q}_3^2
> &= \begin{bmatrix}
> 1 \cdot 1 + 0 \cdot 0 + 1 \cdot 0 & 1 \cdot 0 + 0 \cdot 1 + 1 \cdot 0 & 1 \cdot 1 + 0 \cdot 1 + 1 \cdot 0 \\
> 0 \cdot 1 + 1 \cdot 0 + 1 \cdot 0 & 0 \cdot 0 + 1 \cdot 1 + 1 \cdot 0 & 0 \cdot 1 + 1 \cdot 1 + 1 \cdot 0 \\
> 0 & 0 & 0
> \end{bmatrix} \\
> &= \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix} \\
> &= \mathbf{Q}_3,
> \end{aligned}
> \tag{8}$$
>
> and ${\mathbf{Q}_3}^{\top} \neq \mathbf{Q}_3$, so $\mathbf{Q}_3$ is an [oblique projection](#def-oblique-projection). It [maps](https://morrison-lab.github.io/mcs/functions.html#def-function) $(v_1, v_2, v_3)$ to $(v_1 + v_3, v_2 + v_3, 0)$, a [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) on the horizontal plane. For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 1, 2)$, $\mathbf{Q}_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (3, 3, 0)$, and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} - \mathbf{Q}_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (-2, -2, 2)$, which is not [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to the plane: $(-2, -2, 2) \cdot (1, 0, 0) = -2 \neq 0$. Every [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} - \mathbf{Q}_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (-v_3, -v_3, v_3)$ lies on the line $\operatorname{span}\mathopen{}\left\{(1, 1, -1)\right\}\mathclose{}$, so $\mathbf{Q}_3$ projects onto the plane along that line. [Figure 5](#fig-oblique-projection-matrix-3d) draws them.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > plane_grid <- c(-0.5, 3.5)
> > plane_height <- matrix(0, nrow = 2, ncol = 2)
> > plane_colours <- c("#56B4E9", "#56B4E9")
> > plane_stops <- c(0, 1)
> > plane_scale <- list(plane_stops, plane_colours)
> > v_path <- tibble::tribble(
> >   ~x1, ~x2, ~x3, ~tip,
> >   0, 0, 0, "",
> >   1, 1, 2, "v"
> > )
> > qv_path <- tibble::tribble(
> >   ~x1, ~x2, ~x3, ~tip,
> >   0, 0, 0, "",
> >   3, 3, 0, "Qv"
> > )
> > gap_path <- tibble::tribble(
> >   ~x1, ~x2, ~x3,
> >   1, 1, 2,
> >   3, 3, 0
> > )
> > v_line <- list(color = "#D55E00", width = 6)
> > qv_line <- list(color = "#0072B2", width = 6)
> > gap_line <- list(color = "#000000", width = 4, dash = "dash")
> > x1_axis <- list(title = "x<sub>1</sub>")
> > x2_axis <- list(title = "x<sub>2</sub>")
> > x3_axis <- list(title = "x<sub>3</sub>")
> > scene_eye <- list(x = 1.8, y = -1.6, z = 0.9)
> > scene_camera <- list(eye = scene_eye)
> > scene <- list(
> >   xaxis = x1_axis,
> >   yaxis = x2_axis,
> >   zaxis = x3_axis,
> >   aspectmode = "data",
> >   camera = scene_camera
> > )
> > legend_below <- list(orientation = "h", x = 0, y = 0)
> > plotly::plot_ly() |>
> >   plotly::add_surface(
> >     x = plane_grid,
> >     y = plane_grid,
> >     z = plane_height,
> >     colorscale = plane_scale,
> >     showscale = FALSE,
> >     opacity = 0.5,
> >     name = "plane x3 = 0",
> >     showlegend = TRUE
> >   ) |>
> >   plotly::add_trace(
> >     data = v_path,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~x3,
> >     text = ~tip,
> >     type = "scatter3d",
> >     mode = "lines+text",
> >     line = v_line,
> >     name = "v = (1, 1, 2)"
> >   ) |>
> >   plotly::add_trace(
> >     data = qv_path,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~x3,
> >     text = ~tip,
> >     type = "scatter3d",
> >     mode = "lines+text",
> >     line = qv_line,
> >     name = "Qv = (3, 3, 0)"
> >   ) |>
> >   plotly::add_trace(
> >     data = gap_path,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~x3,
> >     type = "scatter3d",
> >     mode = "lines",
> >     line = gap_line,
> >     name = "from v to Qv"
> >   ) |>
> >   plotly::layout(scene = scene, legend = legend_below)
> > ```
> >
> > Figure 5: The [oblique projection](#def-oblique-projection) $\mathbf{Q}_3$ of [Example 15](#exm-oblique-projection-matrix) [maps](https://morrison-lab.github.io/mcs/functions.html#def-function) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (1, 1, 2)$ to $\mathbf{Q}_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (3, 3, 0)$ in the plane $x_3 = 0$ (blue). The segment from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ to $\mathbf{Q}_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ (dashed) runs along $(1, 1, -1)$, at a slant to the plane.

> **NOTE:**
>
> *Remark 6* (“Projection matrix” in regression texts). In these notes, a [projection matrix](#def-idempotent-matrix) is any [idempotent matrix](#def-idempotent-matrix) [\[5\]](#ref-wikipedia_projection_linear_algebra), so both $\mathbf{P}$ in [Example 14](#exm-projection-matrix) and $\mathbf{Q}$ in [Example 15](#exm-oblique-projection-matrix) are projection matrices. Regression texts often say “projection matrix” when they mean an [orthogonal projection matrix](#def-projection-matrix), such as the [hat matrix](https://morrison-lab.github.io/sds/correlation-regression.html#def-hat-matrix). These notes write “orthogonal projection matrix” whenever a result needs the [matrix](linear-algebra-matrices.llms.md#def-matrix) to be [symmetric](#def-symmetric-matrix).

> **NOTE:**
>
> **Theorem 5 (The complement of an orthogonal projection matrix is an orthogonal projection matrix)** If $\mathbf{P}$ is a $p \times p$ [orthogonal projection matrix](#def-projection-matrix), then $\mathbf{I}_p - \mathbf{P}$ is also an orthogonal projection matrix:
>
> $${\mathopen{}\left(\mathbf{I}_p - \mathbf{P}\right)\mathclose{}}^{\top} = \mathbf{I}_p - \mathbf{P}
> \quad \text{and} \quad
> \mathopen{}\left(\mathbf{I}_p - \mathbf{P}\right)\mathclose{}^2 = \mathbf{I}_p - \mathbf{P}
> \tag{9}$$

> **NOTE:**
>
> *Proof*. We verify symmetry and idempotency.
>
> **Symmetry:** $$\begin{aligned}
> {(\mathbf{I} - \mathbf{P})}^{\top}
> &= {\mathbf{I}}^{\top} - {\mathbf{P}}^{\top} \\
> &= \mathbf{I} - \mathbf{P}
> \end{aligned}$$
>
> **Idempotency:** $$\begin{aligned}
> (\mathbf{I} - \mathbf{P})^2
> &= (\mathbf{I} - \mathbf{P})(\mathbf{I} - \mathbf{P}) \\
> &= \mathbf{I} - \mathbf{P} - \mathbf{P} + \mathbf{P}^2 \\
> &= \mathbf{I} - \mathbf{P} - \mathbf{P} + \mathbf{P} \\
> &= \mathbf{I} - \mathbf{P}
> \end{aligned}$$

> **NOTE:**
>
> **Theorem 6 (Orthogonal projection matrices produce orthogonal decompositions)** If $\mathbf{P}$ is a $p \times p$ orthogonal projection matrix ([Definition 9](#def-projection-matrix)) and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is any vector of length $p$, then the two components of the decomposition
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = \underbrace{\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}_{\text{projected}} + \underbrace{(\mathbf{I}_p - \mathbf{P})\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}_{\text{residual}}$$
>
> are orthogonal:
>
> $$\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \;\perp\; (\mathbf{I}_p - \mathbf{P})\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {(\mathbf{P}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}})}^{\top}\,(\mathbf{I} - \mathbf{P})\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,{\mathbf{P}}^{\top}\,(\mathbf{I} - \mathbf{P})\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,\mathbf{P}\,(\mathbf{I} - \mathbf{P})\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,(\mathbf{P} - \mathbf{P}^2)\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,(\mathbf{P} - \mathbf{P})\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}}^{\top}\,\mathbf{0}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \\
> &= 0
> \end{aligned}$$
>
> where the second line uses symmetry (${\mathbf{P}}^{\top} = \mathbf{P}$) and the fourth line uses idempotency ($\mathbf{P}^2 = \mathbf{P}$).

> **NOTE:**
>
> **Theorem 7 (The diagonal of an orthogonal projection matrix lies between 0 and 1)** Let $\mathbf{P}$ be an $n \times n$ [orthogonal projection matrix](#def-projection-matrix) with entries $p_{ij}$. Then
>
> $$0 \le p_{ii} \le 1
> \qquad \text{for every } i = 1, \dots, n.$$

> **NOTE:**
>
> *Proof*. Since $\mathbf{P}$ is [idempotent](#def-idempotent-matrix) and [symmetric](#def-symmetric-matrix), $p_{ij} = p_{ji}$ and $\mathbf{P}^2 = \mathbf{P}$. Compare the $(i, i)$ entries of $\mathbf{P}^2$ and $\mathbf{P}$:
>
> $$\begin{aligned}
> p_{ii}
> &= (\mathbf{P}^2)_{ii}
> && \text{(idempotent)}
> \\
> &= \sum_{j=1}^{n} p_{ij}\, p_{ji}
> && \text{(definition of matrix multiplication)}
> \\
> &= \sum_{j=1}^{n} p_{ij}^2
> && \text{(symmetric)}
> \\
> &= p_{ii}^2 + \sum_{j \ne i} p_{ij}^2.
> && \text{(separate the term } j = i \text{)}
> \end{aligned}$$
>
> Each $p_{ij}^2$ is non-negative, so $p_{ii} \ge 0$. The same equation also gives $p_{ii} \ge p_{ii}^2$, so $p_{ii}(1 - p_{ii}) \ge 0$. Since $p_{ii} \ge 0$, this requires $p_{ii} \le 1$.

> **NOTE:**
>
> **Example 16 (Diagonal of a projection onto a line)** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = (1, 1, 0)$. The [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{P} = \frac{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}}{{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}}$ is the [orthogonal projection](linear-algebra-projections.llms.md#def-orthogonal-projection) onto the line through $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$. To see this, take the [unit vector](linear-algebra-orthogonality.llms.md#def-unit-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}/\sqrt{2}$, for which $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{q}}\vphantom{q}}}^{\top} = \mathbf{P}$, and apply [projecting with an orthonormal basis](linear-algebra-projections.llms.md#thm-projector-onb):
>
> $$\mathbf{P} = \frac{1}{2}
> \begin{bmatrix} 1 & 1 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix}.$$
>
> Its diagonal is $(\frac{1}{2}, \frac{1}{2}, 0)$. Each entry is between $0$ and $1$, as [Theorem 7](#thm-projection-diagonal-bounds) says. The entry $0$ belongs to a coordinate that $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ does not involve. For $\mathbf{P} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ from [Example 14](#exm-projection-matrix) the diagonal is $(1, 0)$, so $p_{ii}$ can be $0$ and can be $1$.

# 4 Orthogonal matrices

> **NOTE:**
>
> **Definition 11 (Orthogonal matrix (orthonormal matrix))** A $p \times p$ [square matrix](linear-algebra-matrices.llms.md#def-square-matrix) $\mathbf{Q}$ is **orthogonal** (also called **orthonormal**) [\[6\]](#ref-wikipedia_orthogonal_matrix) if
>
> $$\underbrace{{\mathbf{Q}}^{\top}}_{p \times p}\,\underbrace{\mathbf{Q}}_{p \times p} = \mathbf{I}_p$$

> **NOTE:**
>
> **Example 17 (A rotation matrix)** The matrix
>
> $$\mathbf{Q} = \begin{bmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{bmatrix}$$
>
> rotates each vector in the plane counterclockwise by the angle $\theta$ with $\cos\theta= 0.6$ and $\sin\theta= 0.8$ (about $53$ degrees) [\[7, Ch. 8\]](#ref-banerjee2014linear), Example 8.1, p. 207. It is orthogonal:
>
> $$\begin{aligned}
> {\mathbf{Q}}^{\top}\mathbf{Q}
> &= \begin{bmatrix} 0.6 & 0.8 \\ -0.8 & 0.6 \end{bmatrix}
> \begin{bmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{bmatrix}
> && \text{(definition of the transpose)}
> \\
> &= \begin{bmatrix}
> 0.36 + 0.64 & -0.48 + 0.48 \\
> -0.48 + 0.48 & 0.64 + 0.36
> \end{bmatrix}
> && \text{(definition of matrix multiplication)}
> \\
> &= \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}
> && \text{(add)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 18 (Orthogonal columns are not enough)** $\mathbf{Q} = 2 \mathbf{I}_2$ has orthogonal columns $(2, 0)$ and $(0, 2)$, but
>
> $$\begin{aligned}
> {\mathbf{Q}}^{\top} \mathbf{Q}
> &= \begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix} \begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix} \\
> &= \begin{bmatrix} 4 & 0 \\ 0 & 4 \end{bmatrix} \\
> &\ne \mathbf{I}_2,
> \end{aligned}$$
>
> so $\mathbf{Q}$ is not an orthogonal matrix: its columns have norm $2$, not $1$.

> **NOTE:**
>
> *Remark 7* (The columns of an orthogonal matrix are orthonormal). Entry $(i, j)$ of ${\mathbf{Q}}^{\top}\mathbf{Q}$ is the dot product of column $i$ and column $j$ of $\mathbf{Q}$, so ${\mathbf{Q}}^{\top}\mathbf{Q} = \mathbf{I}_p$ says that the columns of $\mathbf{Q}$ are orthonormal ([Definition 11 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#def-orthonormal-vectors)). For a square matrix, ${\mathbf{Q}}^{\top}\mathbf{Q} = \mathbf{I}_p$ also implies $\mathbf{Q}{\mathbf{Q}}^{\top} = \mathbf{I}_p$, so $\mathbf{Q}^{-1} = {\mathbf{Q}}^{\top}$ ([Definition 5](#def-matrix-inverse)) [\[7, Ch. 8\]](#ref-banerjee2014linear), Theorem 8.1 and Definition 8.1, p. 209.
>
> For example, the columns of $\mathbf{Q}$ in [Example 17](#exm-orthogonal-matrix) are $(0.6, 0.8)$ and $(-0.8, 0.6)$. The diagonal entries $0.36 + 0.64 = 1$ of ${\mathbf{Q}}^{\top}\mathbf{Q}$ are their squared norms, and the off-diagonal entries $-0.48 + 0.48 = 0$ are their dot product. Multiplying in the other order also gives $\mathbf{I}_2$:
>
> $$\begin{aligned}
> \mathbf{Q}{\mathbf{Q}}^{\top}
> &= \begin{bmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{bmatrix}
> \begin{bmatrix} 0.6 & 0.8 \\ -0.8 & 0.6 \end{bmatrix}
> && \text{(definition of the transpose)}
> \\
> &= \begin{bmatrix}
> 0.36 + 0.64 & 0.48 - 0.48 \\
> 0.48 - 0.48 & 0.64 + 0.36
> \end{bmatrix}
> && \text{(definition of matrix multiplication)}
> \\
> &= \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}
> && \text{(add)}
> \end{aligned}$$
>
> So $\mathbf{Q}^{-1} = {\mathbf{Q}}^{\top}$.

> **NOTE:**
>
> **Definition 12 (Semi-orthogonal matrix (matrix with orthonormal columns))** An $n \times k$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{Q}$ with $n \ge k$ is **semi-orthogonal**, or a **matrix with orthonormal columns** [\[8\]](#ref-wikipedia_semi_orthogonal_matrix), if
>
> $$\underbrace{{\mathbf{Q}}^{\top}}_{k \times n}\,\underbrace{\mathbf{Q}}_{n \times k} = \mathbf{I}_k
> \tag{10}$$

> **NOTE:**
>
> **Example 19 (A semi-orthogonal matrix that is not orthogonal)**  
>
> Let
>
> $$\mathbf{Q} = \begin{bmatrix} 0.6 & 0 \\ 0.8 & 0 \\ 0 & 1 \end{bmatrix}.
> \tag{11}$$
>
> Then
>
> $$\begin{aligned}
> {\mathbf{Q}}^{\top}\mathbf{Q}
> &= \begin{bmatrix} 0.6 & 0.8 & 0 \\ 0 & 0 & 1 \end{bmatrix}
> \begin{bmatrix} 0.6 & 0 \\ 0.8 & 0 \\ 0 & 1 \end{bmatrix}
> && \text{(definition of the transpose)}
> \\
> &= \begin{bmatrix}
> 0.36 + 0.64 + 0 & 0 + 0 + 0 \\
> 0 + 0 + 0 & 0 + 0 + 1
> \end{bmatrix}
> && \text{(definition of matrix multiplication)}
> \\
> &= \mathbf{I}_2,
> && \text{(add)}
> \end{aligned}
> \tag{12}$$
>
> so $\mathbf{Q}$ is [semi-orthogonal](#def-semi-orthogonal-matrix). It is not a [square matrix](linear-algebra-matrices.llms.md#def-square-matrix), so it is not an [orthogonal matrix](#def-orthogonal-matrix). [Multiplying](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) in the other order does not give $\mathbf{I}_3$:
>
> $$\begin{aligned}
> \mathbf{Q}{\mathbf{Q}}^{\top}
> &= \begin{bmatrix} 0.6 & 0 \\ 0.8 & 0 \\ 0 & 1 \end{bmatrix}
> \begin{bmatrix} 0.6 & 0.8 & 0 \\ 0 & 0 & 1 \end{bmatrix}
> && \text{(definition of the transpose)}
> \\
> &= \begin{bmatrix}
> 0.36 & 0.48 & 0 \\
> 0.48 & 0.64 & 0 \\
> 0 & 0 & 1
> \end{bmatrix}
> && \text{(definition of matrix multiplication)}
> \\
> &\neq \mathbf{I}_3.
> \end{aligned}
> \tag{13}$$
>
> Instead, $\mathbf{Q}{\mathbf{Q}}^{\top}$ is an [orthogonal projection matrix](#def-projection-matrix). It is [symmetric](#def-symmetric-matrix), as its entries show, and it is [idempotent](#def-idempotent-matrix):
>
> $$\begin{aligned}
> \mathopen{}\left(\mathbf{Q}{\mathbf{Q}}^{\top}\right)\mathclose{}\mathopen{}\left(\mathbf{Q}{\mathbf{Q}}^{\top}\right)\mathclose{}
> &= \mathbf{Q}\mathopen{}\left({\mathbf{Q}}^{\top}\mathbf{Q}\right)\mathclose{}{\mathbf{Q}}^{\top}
> && \text{(associativity of matrix multiplication)}
> \\
> &= \mathbf{Q}\,\mathbf{I}_2\,{\mathbf{Q}}^{\top}
> && \text{(}{\mathbf{Q}}^{\top}\mathbf{Q} = \mathbf{I}_2\text{, }\href{#eq-semi-orthogonal-example-qtq}{\text{Equation~12}}\text{)}
> \\
> &= \mathbf{Q}{\mathbf{Q}}^{\top}.
> && \text{(}\mathbf{I}_2 \text{ is the identity)}
> \end{aligned}
> \tag{14}$$
>
> It projects onto the [column space](linear-algebra-column-null-space.llms.md#def-column-space) of $\mathbf{Q}$, as the [orthonormal-basis formula for an orthogonal projection matrix](linear-algebra-projections.llms.md#thm-projector-onb) says.

> **NOTE:**
>
> *Remark 8* (“Orthonormal matrix” is ambiguous). For a [square matrix](linear-algebra-matrices.llms.md#def-square-matrix), “[orthogonal matrix](#def-orthogonal-matrix)” and “[orthonormal matrix](#def-orthogonal-matrix)” are two names for the same [matrices](linear-algebra-matrices.llms.md#def-matrix), and its [columns](linear-algebra-matrices.llms.md#def-matrix-column) are orthonormal ([Remark 7](#rem-orthogonal-matrix-columns)). Some texts also say “orthonormal matrix”, or even “orthogonal matrix”, for a non-square [matrix with orthonormal columns](#def-semi-orthogonal-matrix) [\[6\]](#ref-wikipedia_orthogonal_matrix). These notes call such a [matrix](linear-algebra-matrices.llms.md#def-matrix) [semi-orthogonal](#def-semi-orthogonal-matrix), and keep the names “orthogonal matrix” and “orthonormal matrix” for square matrices, because only for a square matrix $\mathbf{Q}$ does ${\mathbf{Q}}^{\top}\mathbf{Q} = \mathbf{I}$ imply $\mathbf{Q}{\mathbf{Q}}^{\top} = \mathbf{I}$ ([Example 19](#exm-semi-orthogonal-matrix)).

> **NOTE:**
>
> **Theorem 8 (Orthogonal matrices preserve length)** If $\mathbf{Q}$ is a $p \times p$ orthogonal matrix ([Definition 11](#def-orthogonal-matrix)) and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is a vector of length $p$, then
>
> $$\mathopen{}\left\lVert\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> \mathopen{}\left\lVert\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2
> &= (\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \cdot (\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> && \text{(definition of the Euclidean norm)}
> \\
> &= {(\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})}^{\top}\,(\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> && \text{(dot product as a matrix product)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\,{\mathbf{Q}}^{\top}\,(\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> && \text{(transpose of a product)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\,({\mathbf{Q}}^{\top}\mathbf{Q})\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(regroup; matrix multiplication is associative)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\,\mathbf{I}_p\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(definition of an orthogonal matrix)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(identity matrix)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2
> && \text{(definition of the Euclidean norm)}
> \end{aligned}$$
>
> Both norms are nonnegative square roots, so equal squares give $\mathopen{}\left\lVert\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$. The second step is [Example 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#exm-dot-product-matmul), the third is [Theorem 2 in Transposes of Sums and Products](linear-algebra-transposes.llms.md#thm-transpose-product), and the fourth is [Theorem 1 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#thm-matmul-assoc).

> **NOTE:**
>
> **Example 20 (Rotating a vector keeps its length)** With $\mathbf{Q}$ from [Example 17](#exm-orthogonal-matrix) and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, 4)$ from [Example 2 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#exm-euclidean-norm):
>
> $$\begin{aligned}
> \mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= \begin{bmatrix} 0.6 \cdot 3 - 0.8 \cdot 4 \\ 0.8 \cdot 3 + 0.6 \cdot 4 \end{bmatrix}
> && \text{(definition of matrix-vector multiplication)}
> \\
> &= \begin{bmatrix} 1.8 - 3.2 \\ 2.4 + 2.4 \end{bmatrix}
> && \text{(multiply)}
> \\
> &= \begin{bmatrix} -1.4 \\ 4.8 \end{bmatrix}
> && \text{(add)}
> \end{aligned}$$
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> &= \sqrt{(-1.4)^2 + 4.8^2}
> && \text{(definition of the norm)}
> \\
> &= \sqrt{1.96 + 23.04}
> && \text{(square)}
> \\
> &= \sqrt{25}
> && \text{(add)}
> \\
> &= 5
> && \text{(take the square root)}
> \end{aligned}$$
>
> which is $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = 5$.

> **NOTE:**
>
> *Remark 9* (Why an orthogonal matrix is called “orthogonal”). The name “orthogonal” in “[orthogonal matrix](#def-orthogonal-matrix)” describes what [multiplying](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) by $\mathbf{Q}$ does to [vectors](linear-algebra-vectors.llms.md#def-column-vector), not the [columns of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{Q}$: it keeps [dot products](linear-algebra-vectors.llms.md#def-dot-product) unchanged [\[6\]](#ref-wikipedia_orthogonal_matrix). For vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ of length $p$,
>
> $$\begin{aligned}
> \mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> &= {\mathopen{}\left(\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right)\mathclose{}}^{\top}\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(dot product as a matrix product)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}{\mathbf{Q}}^{\top}\mathbf{Q}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(transpose of a product)}
> \\
> &= {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\mathbf{I}_p\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{#def-orthogonal-matrix}{\text{Definition~11}}\text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}.
> && \text{(}\mathbf{I}_p \text{ is the identity)}
> \end{aligned}
> \tag{15}$$
>
> The second step uses the [transpose of a product](linear-algebra-transposes.llms.md#thm-transpose-product).
>
> So $\mathbf{Q}$ [maps](https://morrison-lab.github.io/mcs/functions.html#def-function) [orthogonal vectors](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to orthogonal vectors, and, with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, [keeps Euclidean norms unchanged](#thm-orthogonal-norm). The [columns](linear-algebra-matrices.llms.md#def-matrix-column) being orthonormal ([Remark 7](#rem-orthogonal-matrix-columns)) is a consequence, which is why some texts prefer the name “[orthonormal matrix](#def-orthogonal-matrix)”.
>
> For example, $\mathbf{Q}$ in [Example 17](#exm-orthogonal-matrix) maps $(1, 0)$ and $(0, 1)$, which are [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors), to its columns $(0.6, 0.8)$ and $(-0.8, 0.6)$, whose dot product is $-0.48 + 0.48 = 0$.

> **NOTE:**
>
> *Remark 10* (An orthogonal projection matrix is not an orthogonal matrix). In “[orthogonal projection matrix](#def-projection-matrix)” and “[orthogonal matrix](#def-orthogonal-matrix)”, “orthogonal” has two different senses. In the first, a [vector](linear-algebra-vectors.llms.md#def-column-vector) and its [image](https://morrison-lab.github.io/mcs/functions.html#def-image) differ by a vector [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to the [column space](linear-algebra-column-null-space.llms.md#def-column-space) of the [matrix](linear-algebra-matrices.llms.md#def-matrix). In the second, [multiplying](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) by the matrix keeps [dot products](linear-algebra-vectors.llms.md#def-dot-product) unchanged, as [Remark 9](#rem-orthogonal-matrix-name) shows. The only [matrix](linear-algebra-matrices.llms.md#def-matrix) that is both is the [identity matrix](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix) $\mathbf{I}_p$. If $\mathbf{P}$ is a $p \times p$ orthogonal projection matrix and also an orthogonal matrix, then
>
> $$\begin{aligned}
> \mathbf{P}
> &= \mathbf{P}^2
> && \text{(idempotent)}
> \\
> &= {\mathbf{P}}^{\top}\,\mathbf{P}
> && \text{(symmetric)}
> \\
> &= \mathbf{I}_p.
> && \text{(orthogonal matrix)}
> \end{aligned}
> \tag{16}$$
>
> For example, $\mathbf{P} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ in [Example 14](#exm-projection-matrix) is an orthogonal projection matrix, but ${\mathbf{P}}^{\top}\,\mathbf{P} = \mathbf{P} \neq \mathbf{I}_2$, so it is not an orthogonal matrix.

# Definitions on this page

- [Definition 1 (Order of a square matrix)](#def-matrix-order)
- [Definition 2 (Matrix power)](#def-matrix-power)
- [Definition 3 (Symmetric matrix)](#def-symmetric-matrix)
- [Definition 4 (Diagonal matrix)](#def-diagonal-matrix)
- [Definition 5 (Matrix inverse)](#def-matrix-inverse)
- [Definition 6 (Invertible matrix, non-singular matrix)](#def-invertible-matrix)
- [Definition 7 (Singular matrix)](#def-singular-matrix)
- [Definition 8 (Idempotent matrix (projection matrix))](#def-idempotent-matrix)
- [Definition 9 (Orthogonal projection matrix)](#def-projection-matrix)
- [Definition 10 (Oblique projection)](#def-oblique-projection)
- [Definition 11 (Orthogonal matrix (orthonormal matrix))](#def-orthogonal-matrix)
- [Definition 12 (Semi-orthogonal matrix (matrix with orthonormal columns))](#def-semi-orthogonal-matrix)

Back to top

## References

\[1\]

Wikipedia contributors, “Symmetric matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Symmetric_matrix>

\[2\]

Wikipedia contributors, “Diagonal matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Diagonal_matrix>

\[3\]

Wikipedia contributors, “Invertible matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Invertible_matrix>

\[4\]

Wikipedia contributors, “Idempotent matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Idempotent_matrix>

\[5\]

Wikipedia contributors, “Projection (linear algebra) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Projection_(linear_algebra)>

\[6\]

Wikipedia contributors, “Orthogonal matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Orthogonal_matrix>

\[7\]

S. Banerjee and A. Roy, *Linear algebra and matrix analysis for statistics*, vol. 181. Crc Press Boca Raton, 2014. Available: <https://www.routledge.com/Linear-Algebra-and-Matrix-Analysis-for-Statistics/Banerjee-Roy/p/book/9781420095388>

\[8\]

Wikipedia contributors, “Semi-orthogonal matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Semi-orthogonal_matrix>
