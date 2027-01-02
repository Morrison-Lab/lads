# Gaussian Elimination

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-02 02:28:42 (PST)

> **NOTE:**
>
> Daniel Kim Murphy’s [section notes](https://github.com/Morrison-Lab/MATH51/tree/master/Notes/Lecture%20Notes) for Stanford’s Math 51 course (2013) gave the order of topics (sections 3 and 7). The wording, the examples, and the proofs here are not from those notes.

# 1 Row operations

> **NOTE:**
>
> **Definition 1 (Augmented matrix)** Let $\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ be a [linear system](linear-algebra-matrix-multiplication.llms.md#def-linear-system) with $m$ equations in $n$ unknowns. Its **augmented matrix** is the $m \times (n + 1)$ [matrix](linear-algebra-matrices.llms.md#def-matrix)
>
> $$\mathbf{M} \stackrel{\text{def}}{=}\begin{bmatrix} \mathbf{A} & \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \end{bmatrix} \tag{1}$$
>
> which holds the [columns of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{A}$ followed by $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ [\[1\]](#ref-wikipedia_augmented_matrix), [\[2\]](#ref-wiktionary_augmented_matrix).

> **NOTE:**
>
> **Example 1 (The augmented matrix of two equations)**  
>
> Take the [linear system](linear-algebra-matrix-multiplication.llms.md#def-linear-system)
>
> $$\begin{aligned}
> x_1 + x_2 &= 3 \\
> x_1 - x_2 &= 1
> \end{aligned}
> \tag{2}$$
>
> Its [augmented matrix](#def-augmented-matrix) is
>
> $$\begin{bmatrix} 1 & 1 & 3 \\ 1 & -1 & 1 \end{bmatrix} \tag{3}$$
>
> Each [row](linear-algebra-matrices.llms.md#def-matrix-row) is one equation. Its last entry is the right-hand side, and its other entries are the [coefficients](linear-algebra-vectors.llms.md#def-lincom-coefficient) of the unknowns.

> **NOTE:**
>
> **Definition 2 (Elementary row operation)** An **elementary row operation** on a [matrix](linear-algebra-matrices.llms.md#def-matrix) is one of these three changes [\[3\]](#ref-wikipedia_elementary_matrix):
>
> - swapping two [rows](linear-algebra-matrices.llms.md#def-matrix-row)
> - [multiplying](linear-algebra-matrices.llms.md#def-scalar-mult) one row by a nonzero [number](linear-algebra-vectors.llms.md#def-scalar)
> - adding a multiple of one row to a different row.

> **NOTE:**
>
> **Example 2 (Solving two equations by row operations)** Start from the [augmented matrix](#def-augmented-matrix) of [Example 1](#exm-augmented-matrix), and apply three [elementary row operations](#def-elementary-row-operation):
>
> $$\begin{aligned}
> &\phantom{{}\to{}}\begin{bmatrix} 1 & 1 & 3 \\ 1 & -1 & 1 \end{bmatrix}
> \\
> &\to \begin{bmatrix} 1 & 1 & 3 \\ 0 & -2 & -2 \end{bmatrix}
> && \text{(row 2 minus row 1)}
> \\
> &\to \begin{bmatrix} 1 & 1 & 3 \\ 0 & 1 & 1 \end{bmatrix}
> && \text{(row 2 divided by } -2 \text{)}
> \\
> &\to \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & 1 \end{bmatrix}
> && \text{(row 1 minus row 2)}
> \end{aligned}
> \tag{4}$$
>
> The last [matrix](linear-algebra-matrices.llms.md#def-matrix) stands for the equations $x_1 = 2$ and $x_2 = 1$. So the [solution](linear-algebra-matrix-multiplication.llms.md#def-linear-system) is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (2, 1)$. [Figure 1](#fig-row-operations) draws the equations at each stage.
>
> Code: the lines of each pair of equations
>
> ``` downlit
> stage_names <- c(
>   "start",
>   "after changing row 2",
>   "after changing row 1"
> )
> line_colours <- c("#D55E00", "#0072B2")
> line_ends <- tibble::tribble(
>   ~stage, ~equation, ~x_from, ~y_from, ~x_to, ~y_to,
>   1, "row 1", -1, 4, 5, -2,
>   1, "row 2", -1, -2, 5, 4,
>   2, "row 1", -1, 4, 5, -2,
>   2, "row 2", -1, 1, 5, 1,
>   3, "row 1", 2, -2, 2, 4,
>   3, "row 2", -1, 1, 5, 1
> ) |>
>   dplyr::mutate(
>     stage = factor(
>       stage,
>       labels = stage_names
>     )
>   ) |>
>   labelled::set_variable_labels(
>     x_from = "first unknown",
>     y_from = "second unknown",
>     equation = "equation"
>   )
> solution_point <- tibble::tibble(
>   x_from = 2,
>   y_from = 1
> )
>
> line_ends |>
>   ggplot2::ggplot() +
>   ggplot2::aes(
>     x = x_from,
>     y = y_from
>   ) +
>   ggplot2::geom_segment(
>     ggplot2::aes(
>       xend = x_to,
>       yend = y_to,
>       colour = equation,
>       linetype = equation
>     ),
>     linewidth = 1
>   ) +
>   ggplot2::geom_point(
>     data = solution_point,
>     size = 3
>   ) +
>   ggplot2::facet_wrap("stage") +
>   ggplot2::scale_colour_manual(values = line_colours) +
>   ggplot2::coord_equal() +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![Three panels side by side, each with two lines that cross at the point (2, 1). In the first panel, one line falls and the other rises. In the second, the rising line has become the horizontal line at height 1. In the third, the falling line has become the vertical line at 2.](linear-algebra-gaussian-elimination_files/figure-html/fig-row-operations-1.png)](linear-algebra-gaussian-elimination_files/figure-html/fig-row-operations-1.png "Figure 1: The two equations as lines, before and after each row operation that moves a line. Each operation turns one line around the point (2, 1), which stays on both lines. At the end, one line is vertical and the other is horizontal, so the solution can be read from the axes.")
> >
> > Figure 1: The two equations as lines, before and after each row operation that moves a line. Each operation turns one line around the point (2, 1), which stays on both lines. At the end, one line is vertical and the other is horizontal, so the solution can be read from the axes.

> **NOTE:**
>
> **Theorem 1 (Row operations keep the solutions of a linear system)** Suppose that [elementary row operations](#def-elementary-row-operation) change the [augmented matrix](#def-augmented-matrix) $\begin{bmatrix} \mathbf{A} & \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \end{bmatrix}$ into $\begin{bmatrix} \mathbf{C} & \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}} \end{bmatrix}$. Then the two [linear systems](linear-algebra-matrix-multiplication.llms.md#def-linear-system) have the same [solutions](linear-algebra-matrix-multiplication.llms.md#def-linear-system):
>
> $$\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}: \mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}\right\}\mathclose{} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}: \mathbf{C} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}}\right\}\mathclose{} \tag{5}$$

> **NOTE:**
>
> *Proof*. A single [operation](#def-elementary-row-operation) is enough to check, because the same argument then applies to each one in turn.
>
> First, let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ be a [solution of](linear-algebra-matrix-multiplication.llms.md#def-linear-system) $\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$. Every new equation holds at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$:
>
> - Swapping two [rows](linear-algebra-matrices.llms.md#def-matrix-row) only reorders the equations.
> - [Multiplying](linear-algebra-matrices.llms.md#def-scalar-mult) a row by $c$ multiplies both sides of one equation by $c$.
> - Adding $c$ times one row to another adds the same number to both sides of an equation.
>
> So $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is a solution of $\mathbf{C} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}}$.
>
> Next, an operation of the same kind undoes each operation:
>
> - swap the same two rows again
> - multiply the row by $1/c$, with $c \ne 0$
> - add $-c$ times the one row to the other.
>
> So the first part also applies from $\mathbf{C} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{d}}\vphantom{d}}$ back to $\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$.

> **NOTE:**
>
> **Example 3 (Checking one solution at two stages)**  
>
> In [Example 2](#exm-row-operations), the second [augmented matrix](#def-augmented-matrix) stands for the equations $x_1 + x_2 = 3$ and $-2 x_2 = -2$. The [solution](linear-algebra-matrix-multiplication.llms.md#def-linear-system) $(2, 1)$ satisfies both: $2 + 1 = 3$ and $-2 \cdot 1 = -2$. It also satisfies the two equations at the start: $2 + 1 = 3$ and $2 - 1 = 1$.

# 2 Echelon forms

> **NOTE:**
>
> **Definition 3 (Pivot)** The **pivot** of a nonzero [row](linear-algebra-matrices.llms.md#def-matrix-row) is its leftmost nonzero entry [\[4\]](#ref-wikipedia_pivot_element), [\[5, Sec. 1.3\]](#ref-hogben2007handbook).

> **NOTE:**
>
> **Definition 4 (Row echelon form)** A [matrix](linear-algebra-matrices.llms.md#def-matrix) is in **row echelon form** if both of these conditions hold [\[6\]](#ref-wikipedia_row_echelon_form), [\[7\]](#ref-wiktionary_row_echelon_form):
>
> - every zero [row](linear-algebra-matrices.llms.md#def-matrix-row) is below every nonzero row
> - each [pivot](#def-pivot) is to the right of the pivots above it.

> **NOTE:**
>
> **Definition 5 (Reduced row echelon form)** A [matrix](linear-algebra-matrices.llms.md#def-matrix) in [row echelon form](#def-row-echelon-form) is in **reduced row echelon form** if both of these conditions hold [\[6\]](#ref-wikipedia_row_echelon_form), [\[8\]](#ref-wiktionary_reduced_row_echelon_form):
>
> - every [pivot](#def-pivot) is $1$
> - every pivot is the only nonzero entry in its [column](linear-algebra-matrices.llms.md#def-matrix-column).

> **NOTE:**
>
> **Example 4 (Three matrices and their pivots)**  
>
> Each [pivot](#def-pivot) is in a box:
>
> $$\begin{bmatrix} 0 & \boxed{2} & 1 \\ \boxed{1} & 0 & 3 \end{bmatrix}
> \;
> \begin{bmatrix} \boxed{2} & 1 & 5 \\ 0 & \boxed{3} & 1 \\ 0 & 0 & 0 \end{bmatrix}
> \;
> \begin{bmatrix} \boxed{1} & 4 & 0 \\ 0 & 0 & \boxed{1} \\ 0 & 0 & 0 \end{bmatrix}
> \tag{6}$$
>
> - The first [matrix](linear-algebra-matrices.llms.md#def-matrix) is not in [row echelon form](#def-row-echelon-form), because its second pivot is to the left of its first.
> - The second matrix is in row echelon form. It is not in [reduced row echelon form](#def-reduced-row-echelon-form), because its pivots are $2$ and $3$.
> - The third matrix is in reduced row echelon form. The $4$ may stay, because its [column](linear-algebra-matrices.llms.md#def-matrix-column) has no pivot.

# 3 The elimination algorithm

> **NOTE:**
>
> **Definition 6 (Gaussian elimination)** **Gaussian elimination** is this [algorithm](https://morrison-lab.github.io/mcs/chapters/expressions-algorithms.html#def-algorithm), which changes a [matrix](linear-algebra-matrices.llms.md#def-matrix) into [row echelon form](#def-row-echelon-form) by [elementary row operations](#def-elementary-row-operation) [\[9\]](#ref-wikipedia_gaussian_elimination), [\[10\]](#ref-wiktionary_gaussian_elimination):
>
> 1.  Find the leftmost [column](linear-algebra-matrices.llms.md#def-matrix-column) that is not all zeros. If every column is all zeros, stop.
> 2.  Swap [rows](linear-algebra-matrices.llms.md#def-matrix-row), if needed, to put a nonzero entry at the top of that column. This entry is the [pivot](#def-pivot) of the top row.
> 3.  Add multiples of the top row to the rows below it, to make every entry below the pivot $0$.
> 4.  Repeat these steps on the rows below the top row.

> **NOTE:**
>
> **Definition 7 (Gauss-Jordan elimination)** **Gauss-Jordan elimination** is [Gaussian elimination](#def-gaussian-elimination) followed by two more steps, in this order, that reach [reduced row echelon form](#def-reduced-row-echelon-form) [\[5, Sec. 1.3\]](#ref-hogben2007handbook), [\[6\]](#ref-wikipedia_row_echelon_form):
>
> 1.  Divide each nonzero [row](linear-algebra-matrices.llms.md#def-matrix-row) by its [pivot](#def-pivot).
> 2.  Then take the pivots from left to right. Add multiples of each pivot’s row to the rows above it, to make every entry above the pivot $0$.

> **NOTE:**
>
> **Example 5 (Reducing a** $3 \times 3$ matrix)  
>
> Below, $R_i$ stands for the $i$th [row of](linear-algebra-matrices.llms.md#def-matrix-row) the current [matrix](linear-algebra-matrices.llms.md#def-matrix):
>
> $$\begin{aligned}
> &\phantom{{}\to{}}\begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 7 \\ 1 & 2 & 4 \end{bmatrix}
> \\
> &\to \begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 1 \\ 0 & 0 & 1 \end{bmatrix}
> && \text{(} R_2 - 2 R_1 \text{ and } R_3 - R_1 \text{)}
> \\
> &\to \begin{bmatrix} 1 & 2 & 3 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}
> && \text{(} R_3 - R_2 \text{)}
> \\
> &\to \begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}
> && \text{(} R_1 - 3 R_2 \text{)}
> \end{aligned}
> \tag{7}$$
>
> [Gaussian elimination](#def-gaussian-elimination) ends at the third matrix, which is in [row echelon form](#def-row-echelon-form). Both of its [pivots](#def-pivot) are already $1$. So [Gauss-Jordan elimination](#def-gauss-jordan-elimination) only has to clear the $3$ above the second pivot.

> **NOTE:**
>
> **Theorem 2 (Every matrix has a reduced row echelon form)** [Elementary row operations](#def-elementary-row-operation) can change every [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ into a matrix $\mathbf{R}$ in [reduced row echelon form](#def-reduced-row-echelon-form):
>
> $$\mathbf{A} \to \cdots \to \mathbf{R} \tag{8}$$
>
> Each arrow is one elementary row operation.

> **NOTE:**
>
> *Proof*. Apply [Gauss-Jordan elimination](#def-gauss-jordan-elimination) to $\mathbf{A}$.
>
> [Gaussian elimination](#def-gaussian-elimination) stops, because each pass leaves one [row](linear-algebra-matrices.llms.md#def-matrix-row) fewer to work on. It ends in [row echelon form](#def-row-echelon-form):
>
> - After each pass, the [column](linear-algebra-matrices.llms.md#def-matrix-column) with the [pivot](#def-pivot) and all columns to its left are zero below the top row. So each later pivot is further to the right.
> - The passes stop only when the remaining rows are all zero. So the zero rows are at the bottom.
>
> The last two steps end in [reduced row echelon form](#def-reduced-row-echelon-form):
>
> - Dividing by the pivots makes each pivot $1$ and changes no zero.
> - Clearing the entries above a pivot adds multiples of its row. That row is $0$ to the left of the pivot, so the columns that were cleared earlier do not change.

> **NOTE:**
>
> **Example 6 (Counting the passes)**  
>
> In [Example 5](#exm-gauss-jordan-elimination), the first pass clears [column](linear-algebra-matrices.llms.md#def-matrix-column) 1 below its [pivot](#def-pivot). Column 2 is then zero below the first [row](linear-algebra-matrices.llms.md#def-matrix-row). So the second pass finds its pivot in column 3. The third pass finds only a zero row and stops. Three rows needed three passes, and two of the passes found a pivot.

# 4 Reading the rank and the solutions from the pivots

> **NOTE:**
>
> **Theorem 3 (The pivot columns are a basis of the column space)** Let [elementary row operations](#def-elementary-row-operation) change the $m \times n$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ into a matrix $\mathbf{R}$ in [reduced row echelon form](#def-reduced-row-echelon-form). Let the [pivots](#def-pivot) of $\mathbf{R}$ be in [columns](linear-algebra-matrices.llms.md#def-matrix-column) $j_1, \ldots, j_r$. Then the same [columns of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{A}$ are a [basis](linear-algebra-bases.llms.md#def-basis) of its [column space](linear-algebra-column-null-space.llms.md#def-column-space) ${\mathcal{C}\mathopen{}\left(\mathbf{A}\right)\mathclose{}}$. The [rank](linear-algebra-subspaces.llms.md#def-rank) of $\mathbf{A}$ is the number of pivots:
>
> $$\operatorname{rank}(\mathbf{A}) = r \tag{9}$$

> **NOTE:**
>
> *Proof*. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_j$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}_j$ be the [columns of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{A}$ and $\mathbf{R}$. [Elementary row operations](#def-elementary-row-operation) keep a zero [column](linear-algebra-matrices.llms.md#def-matrix-column). So they change $\begin{bmatrix} \mathbf{A} & \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_m \end{bmatrix}$ into $\begin{bmatrix} \mathbf{R} & \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_m \end{bmatrix}$. [These two linear systems have the same solutions](#thm-row-operations-solutions), and [a matrix-vector product is a linear combination of the columns](linear-algebra-subspaces.llms.md#thm-matvec-columns). Therefore the columns of $\mathbf{A}$ and $\mathbf{R}$ obey the same relations:
>
> $$\begin{aligned}
> x_1 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_1 + \cdots + x_n \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}_n &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_m
> \\
> \iff x_1 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}_1 + \cdots + x_n \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}_n &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_m
> \end{aligned}
> \tag{10}$$
>
> In $\mathbf{R}$, the column with the $i$th [pivot](#def-pivot) has $1$ in [row](linear-algebra-matrices.llms.md#def-matrix-row) $i$ and $0$ elsewhere. So the $r$ pivot columns of $\mathbf{R}$ are [linearly independent](linear-algebra-subspaces.llms.md#def-linearly-independent). Every [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{R}$ is $0$ below row $r$. So every column is a [linear combination](linear-algebra-vectors.llms.md#def-linear-combination) of the pivot columns.
>
> By [Equation 10](#eq-same-relations), both statements also hold for $\mathbf{A}$:
>
> - Its columns $j_1, \ldots, j_r$ are linearly independent.
> - Each of its columns is a linear combination of those $r$ columns.
>
> [The columns of](linear-algebra-column-null-space.llms.md#thm-column-space-span) $\mathbf{A}$ span ${\mathcal{C}\mathopen{}\left(\mathbf{A}\right)\mathclose{}}$, so those $r$ columns span it too, and they are a [basis](linear-algebra-bases.llms.md#def-basis). A basis of $r$ [vectors](linear-algebra-vectors.llms.md#def-column-vector) has [dimension](linear-algebra-bases.llms.md#def-dimension) $r$, and [that dimension is the rank](linear-algebra-rank-nullity.llms.md#thm-rank-dim).

> **NOTE:**
>
> **Example 7 (A rank and a basis read from the pivots)**  
>
> The reduced [matrix](linear-algebra-matrices.llms.md#def-matrix) in [Example 5](#exm-gauss-jordan-elimination) has [pivots](#def-pivot) in [columns](linear-algebra-matrices.llms.md#def-matrix-column) 1 and 3. So the matrix at the start has [rank](linear-algebra-subspaces.llms.md#def-rank) $2$. Its own columns 1 and 3 are a [basis](linear-algebra-bases.llms.md#def-basis) of its [column space](linear-algebra-column-null-space.llms.md#def-column-space):
>
> $$\mathopen{}\left\{(1, 2, 1),\; (3, 7, 4)\right\}\mathclose{} \tag{11}$$
>
> In the reduced matrix, column 2 is $2$ times column 1. The same relation holds at the start: $(2, 4, 2) = 2\,(1, 2, 1)$.
>
> The basis has to come from the matrix at the start. The pivot [columns of](linear-algebra-matrices.llms.md#def-matrix-column) the reduced matrix are $(1, 0, 0)$ and $(0, 1, 0)$. Their last entries are $0$, so they do not [span](linear-algebra-subspaces.llms.md#def-span) $(1, 2, 1)$.

> **NOTE:**
>
> **Theorem 4 (A matrix has only one reduced row echelon form)** Suppose that [elementary row operations](#def-elementary-row-operation) can change a [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ into $\mathbf{R}$. Suppose that other elementary row operations can change $\mathbf{A}$ into $\mathbf{S}$. If $\mathbf{R}$ and $\mathbf{S}$ are both in [reduced row echelon form](#def-reduced-row-echelon-form), then they are [equal](linear-algebra-matrices.llms.md#def-matrix-equality):
>
> $$\mathbf{R} = \mathbf{S} \tag{12}$$

> **NOTE:**
>
> *Proof*. By [Equation 10](#eq-same-relations), the [columns of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{A}$, $\mathbf{R}$, and $\mathbf{S}$ obey the same relations.
>
> First, $\mathbf{R}$ and $\mathbf{S}$ have their [pivots](#def-pivot) in the same [columns](linear-algebra-matrices.llms.md#def-matrix-column). In a [reduced row echelon form](#def-reduced-row-echelon-form), the columns with pivots are the ones that are not [linear combinations](linear-algebra-vectors.llms.md#def-linear-combination) of the columns to their left:
>
> - A column with a pivot has a $1$ in the pivot’s [row](linear-algebra-matrices.llms.md#def-matrix-row). The columns to its left have $0$ there.
> - A column with no pivot has nonzero entries only in rows whose pivots are to its left. So it is a linear combination of those pivot columns. A zero column counts as a linear combination of no columns.
>
> So the relations between the columns decide which columns have pivots. $\mathbf{R}$ and $\mathbf{S}$ have the same relations, and therefore the same pivot columns.
>
> Next, the columns themselves are [equal](linear-algebra-matrices.llms.md#def-matrix-equality). In both [matrices](linear-algebra-matrices.llms.md#def-matrix), the column with the $i$th pivot has $1$ in row $i$ and $0$ elsewhere. Every other column is a linear combination of the pivot columns to its left. The same relation holds in $\mathbf{R}$ and $\mathbf{S}$, with the same [coefficients](linear-algebra-vectors.llms.md#def-lincom-coefficient).

> **NOTE:**
>
> **Example 8 (Two orders of the rows, one result)**  
>
> Swap the first and last [rows of](linear-algebra-matrices.llms.md#def-matrix-row) the [matrix](linear-algebra-matrices.llms.md#def-matrix) in [Example 5](#exm-gauss-jordan-elimination), and then reduce it:
>
> $$\begin{aligned}
> &\phantom{{}\to{}}\begin{bmatrix} 1 & 2 & 4 \\ 2 & 4 & 7 \\ 1 & 2 & 3 \end{bmatrix}
> \\
> &\to \begin{bmatrix} 1 & 2 & 4 \\ 0 & 0 & -1 \\ 0 & 0 & -1 \end{bmatrix}
> && \text{(} R_2 - 2 R_1 \text{ and } R_3 - R_1 \text{)}
> \\
> &\to \begin{bmatrix} 1 & 2 & 4 \\ 0 & 0 & -1 \\ 0 & 0 & 0 \end{bmatrix}
> && \text{(} R_3 - R_2 \text{)}
> \\
> &\to \begin{bmatrix} 1 & 2 & 4 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}
> && \text{(} R_2 / (-1) \text{)}
> \\
> &\to \begin{bmatrix} 1 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}
> && \text{(} R_1 - 4 R_2 \text{)}
> \end{aligned}
> \tag{13}$$
>
> The steps and the matrices between differ from [Equation 7](#eq-gauss-jordan). The last matrix is the same.

> **NOTE:**
>
> **Definition 8 (Free variable)** Let $\mathbf{A} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ be a [linear system](linear-algebra-matrix-multiplication.llms.md#def-linear-system). Let $\mathbf{R}$ be the [reduced row echelon form](#def-reduced-row-echelon-form) of $\mathbf{A}$. [There is only one](#thm-rref-unique). The unknown $x_j$ is a **free variable** if the [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{R}$ with number $j$ has no [pivot](#def-pivot) [\[5, Sec. 1.4\]](#ref-hogben2007handbook).

> **NOTE:**
>
> **Example 9 (A linear system with a line of solutions)** Take the [linear system](linear-algebra-matrix-multiplication.llms.md#def-linear-system) with these two equations:
>
> $$\begin{aligned}
> x_1 + x_2 + x_3 &= 3 \\
> x_1 + 2 x_2 - x_3 &= 4
> \end{aligned}
> \tag{14}$$
>
> [Gauss-Jordan elimination](#def-gauss-jordan-elimination) reduces its [augmented matrix](#def-augmented-matrix) in two steps:
>
> $$\begin{aligned}
> &\phantom{{}\to{}}\begin{bmatrix} 1 & 1 & 1 & 3 \\ 1 & 2 & -1 & 4 \end{bmatrix}
> \\
> &\to \begin{bmatrix} 1 & 1 & 1 & 3 \\ 0 & 1 & -2 & 1 \end{bmatrix}
> && \text{(row 2 minus row 1)}
> \\
> &\to \begin{bmatrix} 1 & 0 & 3 & 2 \\ 0 & 1 & -2 & 1 \end{bmatrix}
> && \text{(row 1 minus row 2)}
> \end{aligned}
> \tag{15}$$
>
> [Column](linear-algebra-matrices.llms.md#def-matrix-column) 3 has no [pivot](#def-pivot), so $x_3$ is a [free variable](#def-free-variable). The last [matrix](linear-algebra-matrices.llms.md#def-matrix) stands for $x_1 = 2 - 3 x_3$ and $x_2 = 1 + 2 x_3$. Each value $x_3 = t$ gives one [solution](linear-algebra-matrix-multiplication.llms.md#def-linear-system):
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (2, 1, 0) + t\,(-3, 2, 1) \tag{16}$$
>
> Together the solutions are a [line](linear-algebra-affine-subspaces.llms.md#def-affine-subspace) in $\mathbb{R}^3$, shown in [Figure 2](#fig-free-variable).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > free_x1 <- c(-1, 5)
> > free_x2 <- c(-1, 3)
> > free_grid <- tidyr::expand_grid(
> >   x2 = free_x2,
> >   x1 = free_x1
> > ) |>
> >   dplyr::mutate(
> >     first = 3 - x1 - x2,
> >     second = x1 + 2 * x2 - 4
> >   )
> > free_first <- matrix(
> >   free_grid$first,
> >   nrow = 2,
> >   byrow = TRUE
> > )
> > free_second <- matrix(
> >   free_grid$second,
> >   nrow = 2,
> >   byrow = TRUE
> > )
> > free_line <- tibble::tribble(
> >   ~x1, ~x2, ~x3,
> >   5, -1, -1,
> >   -1, 3, 1
> > )
> > free_stops <- c(0, 1)
> > free_blue <- c("#0072B2", "#0072B2")
> > free_orange <- c("#E69F00", "#E69F00")
> > free_blue_scale <- list(free_stops, free_blue)
> > free_orange_scale <- list(free_stops, free_orange)
> > free_eye <- list(
> >   x = 1.5,
> >   y = -1.7,
> >   z = 0.8
> > )
> > free_camera <- list(eye = free_eye)
> > free_xtitle <- list(text = "first unknown, x<sub>1</sub>")
> > free_xaxis <- list(title = free_xtitle)
> > free_ytitle <- list(text = "second unknown, x<sub>2</sub>")
> > free_yaxis <- list(title = free_ytitle)
> > free_ztitle <- list(text = "third unknown, x<sub>3</sub>")
> > free_zaxis <- list(title = free_ztitle)
> > free_scene <- list(
> >   xaxis = free_xaxis,
> >   yaxis = free_yaxis,
> >   zaxis = free_zaxis,
> >   aspectmode = "cube",
> >   camera = free_camera
> > )
> > free_stroke <- list(
> >   color = "#000000",
> >   width = 8
> > )
> > plotly::plot_ly() |>
> >   plotly::add_surface(
> >     x = free_x1,
> >     y = free_x2,
> >     z = free_first,
> >     colorscale = free_blue_scale,
> >     showscale = FALSE,
> >     opacity = 0.6,
> >     name = "first equation"
> >   ) |>
> >   plotly::add_surface(
> >     x = free_x1,
> >     y = free_x2,
> >     z = free_second,
> >     colorscale = free_orange_scale,
> >     showscale = FALSE,
> >     opacity = 0.6,
> >     name = "second equation"
> >   ) |>
> >   plotly::add_trace(
> >     data = free_line,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~x3,
> >     type = "scatter3d",
> >     mode = "lines",
> >     line = free_stroke,
> >     name = "solutions",
> >     showlegend = FALSE
> >   ) |>
> >   plotly::layout(scene = free_scene)
> > ```
> >
> > Figure 2: The equation $x_1 + x_2 + x_3 = 3$ is the blue [plane](linear-algebra-affine-maps.llms.md#def-hyperplane), and $x_1 + 2 x_2 - x_3 = 4$ is the orange one. The black [line](linear-algebra-affine-subspaces.llms.md#def-affine-subspace) where they cross holds the [solutions](linear-algebra-matrix-multiplication.llms.md#def-linear-system) of both equations.

# Definitions on this page

- [Definition 1 (Augmented matrix)](#def-augmented-matrix)
- [Definition 2 (Elementary row operation)](#def-elementary-row-operation)
- [Definition 3 (Pivot)](#def-pivot)
- [Definition 4 (Row echelon form)](#def-row-echelon-form)
- [Definition 5 (Reduced row echelon form)](#def-reduced-row-echelon-form)
- [Definition 6 (Gaussian elimination)](#def-gaussian-elimination)
- [Definition 7 (Gauss-Jordan elimination)](#def-gauss-jordan-elimination)
- [Definition 8 (Free variable)](#def-free-variable)

Back to top

## References

\[1\]

Wikipedia contributors, “Augmented matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Augmented_matrix>

\[2\]

Wiktionary contributors, “Augmented matrix — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/augmented_matrix>

\[3\]

Wikipedia contributors, “Elementary matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Elementary_matrix>

\[4\]

Wikipedia contributors, “Pivot element — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Pivot_element>

\[5\]

L. Hogben, Ed., *Handbook of linear algebra*. Chapman; Hall/CRC, 2007. doi: [10.1201/9781420010572](https://doi.org/10.1201/9781420010572).

\[6\]

Wikipedia contributors, “Row echelon form — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Row_echelon_form>

\[7\]

Wiktionary contributors, “Row echelon form — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/row_echelon_form>

\[8\]

Wiktionary contributors, “Reduced row echelon form — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/reduced_row_echelon_form>

\[9\]

Wikipedia contributors, “Gaussian elimination — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Gaussian_elimination>

\[10\]

Wiktionary contributors, “Gaussian elimination — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/Gaussian_elimination>
