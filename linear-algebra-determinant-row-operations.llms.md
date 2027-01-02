# Determinants and Row Operations

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-01 20:26:50 (PST)

# 1 Changing one row

> **NOTE:**
>
> **Theorem 1 (The determinant is linear in each row)** Let $\mathbf{A}$, $\mathbf{B}$, and $\mathbf{C}$ be $p \times p$ [matrices](linear-algebra-matrices.llms.md#def-matrix) with the same [rows](linear-algebra-matrices.llms.md#def-matrix-row), except for row $k$. Let [row](linear-algebra-matrices.llms.md#def-matrix-row) $k$ of $\mathbf{C}$ be $c$ times row $k$ of $\mathbf{A}$ plus $d$ times row $k$ of $\mathbf{B}$. Then the [determinants](linear-algebra-determinants.llms.md#def-determinant) combine in the same way:
>
> $${\det\mathopen{}\left(\mathbf{C}\right)\mathclose{}} = c {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} + d {\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}} \tag{1}$$

> **NOTE:**
>
> *Proof*. By [induction](https://morrison-lab.github.io/mcs/chapters/induction.html#def-proof-by-induction) on $p$. For $p = 1$, the [determinants](linear-algebra-determinants.llms.md#def-determinant) are the entries themselves, so [Equation 1](#eq-det-row-linear) is the assumption on [row](linear-algebra-matrices.llms.md#def-matrix-row) $1$.
>
> For $p \ge 2$, suppose that the result holds for [matrices](linear-algebra-matrices.llms.md#def-matrix) of size $p - 1$.
>
> **Row** $1$ differs. Deleting row $1$ leaves the same smaller matrices in the three cases. So
>
> $$\begin{aligned}
> &\phantom{{}={}} {\det\mathopen{}\left(\mathbf{C}\right)\mathclose{}}
> \\
> &= \sum_{j=1}^p(-1)^{1+j} \mathopen{}\left(c\, {a_{1 j}} + d\, {b_{1 j}}\right)\mathclose{} {\det\mathopen{}\left(\mathbf{A}_{(1j)}\right)\mathclose{}}
> \\
> &= c {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} + d {\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}}.
> \end{aligned}
> \tag{2}$$
>
> **A lower row differs.** Row $1$ is then the same in all three matrices. For each $j$, the smaller matrices $\mathbf{A}_{(1j)}$, $\mathbf{B}_{(1j)}$, and $\mathbf{C}_{(1j)}$ differ only in row $k - 1$. That [row of](linear-algebra-matrices.llms.md#def-matrix-row) $\mathbf{C}_{(1j)}$ is the same combination of the other two. So
>
> $$\begin{aligned}
> &\phantom{{}={}} {\det\mathopen{}\left(\mathbf{C}\right)\mathclose{}}
> \\
> &= \sum_{j=1}^p(-1)^{1+j} {a_{1 j}} {\det\mathopen{}\left(\mathbf{C}_{(1j)}\right)\mathclose{}}
> && \text{(expand)}
> \\
> &= c \sum_{j=1}^p(-1)^{1+j} {a_{1 j}} {\det\mathopen{}\left(\mathbf{A}_{(1j)}\right)\mathclose{}}
> && \text{(split)}
> \\
> &\phantom{{}={}} {} + d \sum_{j=1}^p(-1)^{1+j} {a_{1 j}} {\det\mathopen{}\left(\mathbf{B}_{(1j)}\right)\mathclose{}}
> \\
> &= c {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} + d {\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}}.
> && \text{(expand)}
> \end{aligned}
> \tag{3}$$
>
> The second step uses the result for size $p - 1$.

> **NOTE:**
>
> **Example 1 (Splitting the second row)**  
>
> The second [row](linear-algebra-matrices.llms.md#def-matrix-row) below is $(5, 4) = (3, 4) + 2 (1, 0)$. So [Theorem 1](#thm-det-row-linear) splits the [determinant](linear-algebra-determinants.llms.md#def-determinant) in two:
>
> $$\begin{aligned}
> &\phantom{{}={}} {\det\mathopen{}\left(\begin{bmatrix} 1 & 2 \\ 5 & 4 \end{bmatrix}\right)\mathclose{}}
> \\
> &= {\det\mathopen{}\left(\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}\right)\mathclose{}} + 2 {\det\mathopen{}\left(\begin{bmatrix} 1 & 2 \\ 1 & 0 \end{bmatrix}\right)\mathclose{}}
> && \text{(linear)}
> \\
> &= -2 + 2 (-2)
> && \text{(values)}
> \\
> &= -6
> \end{aligned}
> \tag{4}$$
>
> The formula for a $2 \times 2$ [matrix](linear-algebra-matrices.llms.md#def-matrix) gives the same number: $1 \cdot 4 - 2 \cdot 5 = -6$.

> **NOTE:**
>
> **Theorem 2 (A matrix with two equal rows has determinant zero)** Let $\mathbf{A}$ be a $p \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix). If two [rows of](linear-algebra-matrices.llms.md#def-matrix-row) $\mathbf{A}$ are equal, then its [determinant](linear-algebra-determinants.llms.md#def-determinant) is zero:
>
> $${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} = 0 \tag{5}$$

> **NOTE:**
>
> *Proof*. By [induction](https://morrison-lab.github.io/mcs/chapters/induction.html#def-proof-by-induction) on $p$. For $p = 2$, let both [rows](linear-algebra-matrices.llms.md#def-matrix-row) be $(a, b)$. The [determinant](linear-algebra-determinants.llms.md#def-determinant) is then $ab - ba = 0$.
>
> For $p \ge 3$, suppose that the result holds for [matrices](linear-algebra-matrices.llms.md#def-matrix) of size $p - 1$.
>
> **Both rows are below row** $1$. Then every smaller matrix $\mathbf{A}_{(1j)}$ has two equal rows. So every term of the determinant is $0$.
>
> **Rows** $1$ and $2$ are equal. Expand along row $1$. Then expand each smaller determinant along its own first row. Each term picks a [column](linear-algebra-matrices.llms.md#def-matrix-column) for row $1$ and a different column for row $2$. For $j < k$, let $\mathbf{M}$ be $\mathbf{A}$ without rows $1$ and $2$ and without columns $j$ and $k$. Two terms hold ${\det\mathopen{}\left(\mathbf{M}\right)\mathclose{}}$:
>
> - Row $1$ picks column $j$, and row $2$ picks column $k$. Column $k$ is number $k - 1$ among the columns that are left. So the term is $(-1)^{1+j} (-1)^{k} {a_{1 j}} {a_{2 k}} {\det\mathopen{}\left(\mathbf{M}\right)\mathclose{}}$.
> - Row $1$ picks column $k$, and row $2$ picks column $j$. Column $j$ keeps its number. So the term is $(-1)^{1+k} (-1)^{1+j} {a_{1 k}} {a_{2 j}} {\det\mathopen{}\left(\mathbf{M}\right)\mathclose{}}$.
>
> The signs are opposite. The products ${a_{1 j}} {a_{2 k}}$ and ${a_{1 k}} {a_{2 j}}$ are equal, because rows $1$ and $2$ are equal. So the two terms add to $0$. Every term has such a partner, so the determinant is $0$.
>
> **Rows** $1$ and $k$ are equal, with $k > 2$. Let $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}})$ be the determinant after [row](linear-algebra-matrices.llms.md#def-matrix-row) $2$ of $\mathbf{A}$ is replaced by $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and row $k$ by $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}$ be row $1$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}$ be row $2$. Row $k$ is also $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}$. Then
>
> $$\begin{aligned}
> 0
> &= g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}})
> && \text{(equal)}
> \\
> &= g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}) + g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}})
> && \text{(linear)}
> \\
> &\phantom{{}={}} {} + g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}) + g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}})
> \\
> &= g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}})
> && \text{(zeros)}
> \\
> &= {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}.
> && \text{(definition)}
> \end{aligned}
> \tag{6}$$
>
> The first step holds because rows $2$ and $k$ are equal. The second step uses [Theorem 1](#thm-det-row-linear) for row $2$ and for row $k$. In the third step, $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}})$ and $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}})$ have two equal rows below row $1$. In $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}})$, rows $1$ and $2$ are equal.

> **NOTE:**
>
> **Example 2 (First and third rows equal)**  
>
> The first and third [rows of](linear-algebra-matrices.llms.md#def-matrix-row) this [matrix](linear-algebra-matrices.llms.md#def-matrix) are equal. [So its determinant is zero](#thm-det-equal-rows). The [definition](linear-algebra-determinants.llms.md#def-determinant) gives the same number. The smaller determinants along the first [row](linear-algebra-matrices.llms.md#def-matrix-row) are $3$, $6$, and $3$:
>
> $$\begin{aligned}
> &\phantom{{}={}} {\det\mathopen{}\left(\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 1 & 2 & 3 \end{bmatrix}\right)\mathclose{}}
> \\
> &= 1 \cdot 3 - 2 \cdot 6 + 3 \cdot 3
> && \text{(expand)}
> \\
> &= 3 - 12 + 9
> && \text{(multiply)}
> \\
> &= 0
> \end{aligned}
> \tag{7}$$

# 2 Row operations

> **NOTE:**
>
> **Theorem 3 (Each row operation multiplies the determinant by a nonzero number)** Let one [elementary row operation](linear-algebra-gaussian-elimination.llms.md#def-elementary-row-operation) change the $p \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ into $\mathbf{C}$. Then its [determinant](linear-algebra-determinants.llms.md#def-determinant) changes as follows:
>
> $${\det\mathopen{}\left(\mathbf{C}\right)\mathclose{}} =
> \begin{cases}
> -{\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} & \text{swap two rows} \\
> c {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} & \text{multiply a row by } c \\
> {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} & \text{add a multiple of a row}
> \end{cases}
> \tag{8}$$

> **NOTE:**
>
> *Proof*. **One [row](linear-algebra-matrices.llms.md#def-matrix-row) multiplied by** $c$. Take $d = 0$ in [Theorem 1](#thm-det-row-linear).
>
> **Row** $l$ times $c$ added to row $k$. Let $\mathbf{B}$ be $\mathbf{A}$ with row $k$ replaced by a copy of row $l$. Then
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\mathbf{C}\right)\mathclose{}}
> &= {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} + c {\det\mathopen{}\left(\mathbf{B}\right)\mathclose{}}
> && \text{(linear)}
> \\
> &= {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}.
> && \text{(equal)}
> \end{aligned}
> \tag{9}$$
>
> **Rows** $k$ and $l$ swapped. Let $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}})$ be the [determinant](linear-algebra-determinants.llms.md#def-determinant) after [row](linear-algebra-matrices.llms.md#def-matrix-row) $k$ of $\mathbf{A}$ is replaced by $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and row $l$ by $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}$ be rows $k$ and $l$ of $\mathbf{A}$. Then
>
> $$\begin{aligned}
> 0
> &= g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}})
> && \text{(equal)}
> \\
> &= g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}) + g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}})
> && \text{(linear)}
> \\
> &\phantom{{}={}} {} + g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}) + g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}})
> \\
> &= g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}) + g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{r}}\vphantom{r}})
> && \text{(equal)}
> \\
> &= {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} + {\det\mathopen{}\left(\mathbf{C}\right)\mathclose{}}.
> && \text{(definition)}
> \end{aligned}
> \tag{10}$$
>
> Each step uses [Theorem 1](#thm-det-row-linear) or [Theorem 2](#thm-det-equal-rows).

> **NOTE:**
>
> **Example 3 (Row operations on a parallelogram)** The [rows](linear-algebra-matrices.llms.md#def-matrix-row) $(3, 1)$ and $(1, 2)$ are two sides of a parallelogram. The [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) of the [determinant](linear-algebra-determinants.llms.md#def-determinant) is its area [\[1\]](#ref-wikipedia_determinant):
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}\right)\mathclose{}} &= 3 \cdot 2 - 1 \cdot 1
> \\
> &= 5
> \end{aligned}
> \tag{11}$$
>
> [Figure 1](#fig-det-row-operations) shows what two [row operations](linear-algebra-gaussian-elimination.llms.md#def-elementary-row-operation) do to the area:
>
> - Adding row $1$ to row $2$ gives the rows $(3, 1)$ and $(4, 3)$. The determinant is still $3 \cdot 3 - 1 \cdot 4 = 5$.
> - [Multiplying](linear-algebra-matrices.llms.md#def-scalar-mult) row $2$ by $2$ gives the rows $(3, 1)$ and $(2, 4)$. The determinant is $3 \cdot 4 - 1 \cdot 2 = 10$.
>
> Swapping the rows keeps the parallelogram and changes the sign: $1 \cdot 1 - 2 \cdot 3 = -5$.
>
> Code: three parallelograms with the rows as sides
>
> ``` downlit
> stage_names <- c(
>   "start: area 5",
>   "row 1 added to row 2: area 5",
>   "row 2 doubled: area 10"
> )
> corners <- tibble::tribble(
>   ~stage, ~x_end, ~y_end,
>   1, 0, 0,
>   1, 3, 1,
>   1, 4, 3,
>   1, 1, 2,
>   2, 0, 0,
>   2, 3, 1,
>   2, 7, 4,
>   2, 4, 3,
>   3, 0, 0,
>   3, 3, 1,
>   3, 5, 5,
>   3, 2, 4
> ) |>
>   dplyr::mutate(
>     stage = factor(
>       stage,
>       labels = stage_names
>     )
>   ) |>
>   labelled::set_variable_labels(
>     x_end = "first entry of a row",
>     y_end = "second entry of a row"
>   )
> sides <- tibble::tribble(
>   ~stage, ~side, ~x_end, ~y_end,
>   1, "row 1", 3, 1,
>   1, "row 2", 1, 2,
>   2, "row 1", 3, 1,
>   2, "row 2", 4, 3,
>   3, "row 1", 3, 1,
>   3, "row 2", 2, 4
> ) |>
>   dplyr::mutate(
>     stage = factor(
>       stage,
>       labels = stage_names
>     )
>   )
> side_colours <- c("#D55E00", "#0072B2")
> corners |>
>   ggplot2::ggplot() +
>   ggplot2::aes(
>     x = x_end,
>     y = y_end
>   ) +
>   ggplot2::geom_polygon(fill = "grey70") +
>   ggplot2::geom_segment(
>     data = sides,
>     mapping = ggplot2::aes(
>       xend = 0,
>       yend = 0,
>       colour = side,
>       linetype = side
>     ),
>     linewidth = 1
>   ) +
>   ggplot2::facet_wrap("stage") +
>   ggplot2::coord_equal() +
>   ggplot2::scale_colour_manual(
>     name = NULL,
>     values = side_colours
>   ) +
>   ggplot2::scale_linetype_discrete(name = NULL) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![Three panels, each with a shaded parallelogram that has a corner at the origin and the segment from the origin to (3, 1) as its lower side. The other segment from the origin goes to (1, 2) in the first panel, to (4, 3) in the second and to (2, 4) in the third. The second parallelogram is longer and thinner than the first. The third is twice as tall.](linear-algebra-determinant-row-operations_files/figure-html/fig-det-row-operations-1.png)](linear-algebra-determinant-row-operations_files/figure-html/fig-det-row-operations-1.png "Figure 1: The parallelogram whose sides are the rows of a matrix, before and after two row operations on row 2. Adding row 1 slides the top side along its own line, so the area stays 5. Doubling row 2 doubles the area to 10.")
> >
> > Figure 1: The parallelogram whose sides are the rows of a matrix, before and after two row operations on row 2. Adding row 1 slides the top side along its own line, so the area stays 5. Doubling row 2 doubles the area to 10.

> **NOTE:**
>
> **Theorem 4 (The determinant of an upper triangular matrix is the product of its diagonal entries)** Let $\mathbf{U}$ be a $p \times p$ [upper triangular matrix](linear-algebra-least-squares.llms.md#def-triangular-matrix) with entries $u_{ij}$. Its [determinant](linear-algebra-determinants.llms.md#def-determinant) is the product of the entries on its [main diagonal](linear-algebra-matrices.llms.md#def-main-diagonal):
>
> $${\det\mathopen{}\left(\mathbf{U}\right)\mathclose{}} = \prod_{i=1}^{p} u_{ii} \tag{12}$$

> **NOTE:**
>
> *Proof*. First, a [matrix](linear-algebra-matrices.llms.md#def-matrix) whose first [column](linear-algebra-matrices.llms.md#def-matrix-column) is zero has [determinant](linear-algebra-determinants.llms.md#def-determinant) $0$, by [induction](https://morrison-lab.github.io/mcs/chapters/induction.html#def-proof-by-induction) on its size. At size $1$, the matrix is $\begin{bmatrix}0\end{bmatrix}$. At a larger size, the first term of the determinant has the factor $0$. Every other term has a smaller matrix whose first column is zero.
>
> Now use induction on $p$ for [Equation 12](#eq-det-triangular). For $p = 1$, both sides are $u_{11}$. For $p \ge 2$, the entries of $\mathbf{U}$ below $u_{11}$ are $0$. So for $j \ge 2$, $\mathbf{U}_{(1j)}$ has a zero first [column](linear-algebra-matrices.llms.md#def-matrix-column). Therefore
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\mathbf{U}\right)\mathclose{}}
> &= u_{11} {\det\mathopen{}\left(\mathbf{U}_{(11)}\right)\mathclose{}}
> && \text{(zeros)}
> \\
> &= u_{11} \cdot u_{22} \cdots u_{pp}
> && \text{(size } p - 1 \text{)}
> \\
> &= \prod_{i=1}^{p} u_{ii}.
> && \text{(combine)}
> \end{aligned}
> \tag{13}$$

> **NOTE:**
>
> **Example 4 (A determinant by elimination)**  
>
> [Row operations](linear-algebra-gaussian-elimination.llms.md#def-elementary-row-operation) change this [matrix](linear-algebra-matrices.llms.md#def-matrix) into an [upper triangular](linear-algebra-least-squares.llms.md#def-triangular-matrix) one:
>
> $$\begin{aligned}
> &\phantom{{}\to{}}\begin{bmatrix} 0 & 1 & 2 \\ 1 & 1 & 1 \\ 2 & 1 & 3 \end{bmatrix}
> \\
> &\to \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 2 & 1 & 3 \end{bmatrix}
> && \text{(swap rows 1 and 2)}
> \\
> &\to \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & -1 & 1 \end{bmatrix}
> && \text{(row 3 minus 2 row 1)}
> \\
> &\to \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 2 \\ 0 & 0 & 3 \end{bmatrix}
> && \text{(row 3 plus row 2)}
> \end{aligned}
> \tag{14}$$
>
> The last [determinant](linear-algebra-determinants.llms.md#def-determinant) is $1 \cdot 1 \cdot 3 = 3$ by [Theorem 4](#thm-det-triangular). The swap changed the sign. The other two row operations changed nothing. So the determinant of the first matrix is $-3$.
>
> [Definition 1 in Determinants](linear-algebra-determinants.llms.md#def-determinant) gives the same number: $0 (1 \cdot 3 - 1 \cdot 1) - 1 (1 \cdot 3 - 1 \cdot 2) + 2 (1 \cdot 1 - 1 \cdot 2) = -3$.

# 3 Invertible matrices

> **NOTE:**
>
> **Theorem 5 (A matrix is invertible exactly when its determinant is not zero)** A $p \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ is [invertible](linear-algebra-special-matrices.llms.md#def-invertible-matrix) exactly when its [determinant](linear-algebra-determinants.llms.md#def-determinant) is not zero:
>
> $$\mathopen{}\left(\mathbf{A} \text{ is invertible}\right)\mathclose{} \iff \mathopen{}\left({\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} \ne 0\right)\mathclose{} \tag{15}$$

> **NOTE:**
>
> *Proof*. [Row operations change](linear-algebra-gaussian-elimination.llms.md#thm-rref-exists) $\mathbf{A}$ into a matrix $\mathbf{R}$ in reduced row echelon form. [Each one multiplies the determinant by a nonzero number](#thm-det-row-operations). So ${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} \ne 0$ exactly when ${\det\mathopen{}\left(\mathbf{R}\right)\mathclose{}} \ne 0$.
>
> The [rank](linear-algebra-subspaces.llms.md#def-rank) of $\mathbf{A}$ is [the number of pivots of](linear-algebra-gaussian-elimination.llms.md#thm-pivot-columns) $\mathbf{R}$.
>
> - **The rank is** $p$. Then each of the $p$ [columns of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{R}$ has a [pivot](linear-algebra-gaussian-elimination.llms.md#def-pivot), so $\mathbf{R} = \mathbf{I}_p$ and ${\det\mathopen{}\left(\mathbf{R}\right)\mathclose{}} = 1$.
> - **The rank is less than** $p$. Then the last [row of](linear-algebra-matrices.llms.md#def-matrix-row) $\mathbf{R}$ is zero. [Multiplying](linear-algebra-matrices.llms.md#def-scalar-mult) that [row](linear-algebra-matrices.llms.md#def-matrix-row) by $0$ changes nothing in $\mathbf{R}$. [It also multiplies the determinant by](#thm-det-row-linear) $0$. So the determinant of $\mathbf{R}$ is $0$.
>
> So ${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} \ne 0$ exactly when the rank is $p$. [The rank is](linear-algebra-diagonalization.llms.md#thm-invertible-rank) $p$ exactly when $\mathbf{A}$ is invertible.

> **NOTE:**
>
> **Example 5 (One matrix with an inverse and one without)**  
>
> The [determinants](linear-algebra-determinants.llms.md#def-determinant) of two [matrices](linear-algebra-matrices.llms.md#def-matrix) are
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}\right)\mathclose{}} &= 2 \cdot 2 - 1 \cdot 1
> \\
> &= 3
> \end{aligned}
> \tag{16}$$
>
> and
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}\right)\mathclose{}} &= 1 \cdot 4 - 2 \cdot 2
> \\
> &= 0.
> \end{aligned}
> \tag{17}$$
>
> [A matrix is invertible exactly when its determinant is not zero](#thm-det-invertible). So only the first matrix is [invertible](linear-algebra-special-matrices.llms.md#def-invertible-matrix). In the second matrix, [row](linear-algebra-matrices.llms.md#def-matrix-row) $2$ is twice row $1$.

> **NOTE:**
>
> **Corollary 1 (The determinant of the inverse is the reciprocal of the determinant)** Let $\mathbf{A}$ be a $p \times p$ [invertible matrix](linear-algebra-special-matrices.llms.md#def-invertible-matrix). The [determinant](linear-algebra-determinants.llms.md#def-determinant) of its [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) is
>
> $${\det\mathopen{}\left({\mathbf{A}^{-1}}\right)\mathclose{}} = \frac{1}{{\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}} \tag{18}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> {\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}} {\det\mathopen{}\left({\mathbf{A}^{-1}}\right)\mathclose{}}
> &= {\det\mathopen{}\left(\mathbf{A} {\mathbf{A}^{-1}}\right)\mathclose{}}
> && \text{(product)}
> \\
> &= {\det\mathopen{}\left(\mathbf{I}_p\right)\mathclose{}}
> && \text{(inverse)}
> \\
> &= 1
> && \text{(diagonal)}
> \end{aligned}
> \tag{19}$$
>
> Divide both sides by ${\det\mathopen{}\left(\mathbf{A}\right)\mathclose{}}$, which [is not zero](#thm-det-invertible). The first step is [Theorem 2 in Determinants](linear-algebra-determinants.llms.md#thm-det-product).

> **NOTE:**
>
> **Example 6 (The determinant of an inverse)**  
>
> The [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A} = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ has [determinant](linear-algebra-determinants.llms.md#def-determinant) $3$. Its [inverse](linear-algebra-special-matrices.llms.md#def-matrix-inverse) is
>
> $${\mathbf{A}^{-1}} = \begin{bmatrix} 2/3 & -1/3 \\ -1/3 & 2/3 \end{bmatrix} \tag{20}$$
>
> and the determinant of the inverse is
>
> $$\begin{aligned}
> {\det\mathopen{}\left({\mathbf{A}^{-1}}\right)\mathclose{}} &= \frac{2}{3} \cdot\frac{2}{3} - \frac{1}{3} \cdot\frac{1}{3}
> \\
> &= \frac{1}{3}.
> \end{aligned}
> \tag{21}$$

Back to top

## References

\[1\]

Wikipedia contributors, “Determinant — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Determinant>
