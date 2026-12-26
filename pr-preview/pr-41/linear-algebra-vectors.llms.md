# Vectors

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-26 01:34:24 (PST)

# 1 Column vectors

> **NOTE:**
>
> **Exercise 1 (Store a data point as one object)** A house has a floor area of $120$ square meters, $3$ bedrooms, and an age of $15$ years.
>
> 1.  Write these three numbers as a single vertical list $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, in the order given, and call its entries $x_1$, $x_2$ and $x_3$. What is $x_2$?
> 2.  Does the list $(3, 120, 15)$ describe the same house?

> **NOTE:**
>
> *Solution 1*.
>
> 1.  Stacking the three numbers in order gives
>
>     $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}=
>     \begin{bmatrix}
>     120 \\
>     3 \\
>     15
>     \end{bmatrix},$$
>
>     so $x_2 = 3$, the number of bedrooms.
>
> 2.  No. The list $(3, 120, 15)$ would describe a house with $3$ square meters of floor area and $120$ bedrooms. An entry’s position says what it measures, so the order of the entries matters.

> **NOTE:**
>
> **Definition 1 (Array)**  
>
> An **array** is an arrangement of [finitely many](https://morrison-lab.github.io/mcs/chapters/cardinality.html#def-finite-set) entries, with each entry’s position given by the same number of [positive integers](https://morrison-lab.github.io/mcs/chapters/divisibility.html#def-positive-integer) [\[1\]](#ref-wikipedia_array), [\[2\]](#ref-wiktionary_array).

> **NOTE:**
>
> **Definition 2 (Index of an entry)**  
>
> The **indices** (singular: **index**) of an entry of an [array](#def-array) are the [positive integers](https://morrison-lab.github.io/mcs/chapters/divisibility.html#def-positive-integer) that give its position [\[1\]](#ref-wikipedia_array).

> **NOTE:**
>
> **Example 1 (An array with one index and an array with two)** The three sale prices \$4, \$7, and \$1, in that order, are an [array](#def-array) with one [index](#def-array-index): the entry with index $2$ is $7$.
>
> The array in [Figure 1](#fig-array) has two [indices](#def-array-index). The first counts down from the top, and the second counts across from the left. The entry with indices $2$ and $3$ is $9$, and the entry with indices $1$ and $2$ is $5$.
>
> Show code
>
> ``` downlit
> array_cells <- tibble::tribble(
>   ~from_top, ~from_left, ~entry, ~indices,
>   1, 1, 8, "(1, 1)",
>   1, 2, 5, "(1, 2)",
>   1, 3, 2, "(1, 3)",
>   2, 1, 3, "(2, 1)",
>   2, 2, 6, "(2, 2)",
>   2, 3, 9, "(2, 3)"
> ) |>
>   labelled::set_variable_labels(
>     from_top = "First index",
>     from_left = "Second index"
>   )
> array_entry_aes <- ggplot2::aes(label = entry)
> array_index_aes <- ggplot2::aes(label = indices)
> array_rows <- c(1, 2)
>
> array_cells |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = from_left, y = from_top) +
>   ggplot2::geom_tile(fill = "white", colour = "black") +
>   ggplot2::geom_text(array_entry_aes, size = 8, nudge_y = -0.1) +
>   ggplot2::geom_text(
>     array_index_aes,
>     size = 4,
>     nudge_y = 0.3,
>     colour = "grey30"
>   ) +
>   ggplot2::scale_y_reverse(
>     breaks = array_rows # check-unexplained-choices: allow
>   )
> ```
>
> > **NOTE:**
> >
> > [![A grid of cells, two high and three wide. The top cells hold 8, 5, and 2, and the bottom cells hold 3, 6, and 9. Each cell also shows its indices, from (1, 1) at the top left to (2, 3) at the bottom right.](linear-algebra-vectors_files/figure-html/fig-array-1.png)](linear-algebra-vectors_files/figure-html/fig-array-1.png "Figure 1: An array of six numbers. The small text in each cell gives the two indices of the entry: its position from the top, and then its position from the left.")
> >
> > Figure 1: An array of six numbers. The small text in each cell gives the two indices of the entry: its position from the top, and then its position from the left.

> **NOTE:**
>
> **Definition 3 (Column vector)** A **column vector** [\[3\]](#ref-wikipedia_row_and_column_vectors) of length $p$ is an ordered list of $p$ [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers), written vertically as a $p \times 1$ [array](#def-array):
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}=
> \begin{bmatrix}
> x_{1} \\
> x_{2} \\
> \vdots \\
> x_{p}
> \end{bmatrix}$$

> **NOTE:**
>
> *Remark 1* (Vectors are columns by default). In these notes, as in most statistics textbooks, a vector is a column vector unless stated otherwise. A vector written inline as a list in parentheses is still a column vector: for example, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (2, -1, 5)$ means
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}=
> \begin{bmatrix}
> 2 \\
> -1 \\
> 5
> \end{bmatrix}.$$

> **NOTE:**
>
> *Remark 2* (Why the vector mark sits under the symbol). In these notes, the mark that shows a symbol is a vector is a tilde under the letter, as in $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$. Many books instead use a bold letter or an arrow over the letter. We chose a mark underneath because bold letters are hard to write by hand on a board, and because the space above a letter is already used by the hat that marks an estimated value, as in $\hat{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}}$. The [notation choices page](https://morrison-lab.github.io/macros/notation-choices.html#sec-vector-mark) gives the full reasons and an example of an estimated vector.

> **NOTE:**
>
> **Exercise 2 (Reading one entry of a column vector of temperatures)** A week of daily readings is often stored as a [column vector](#def-column-vector), with the reading for day $i$ in entry $i$. The noon temperatures on the Celsius scale on the first four days of a week are
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}12 \\ 15 \\ 9 \\ 11\end{bmatrix}.$$
>
> Find $x_3$.
>
> > **TIP:**
> >
> > In [Definition 3](#def-column-vector), $x_i$ is the entry in position $i$, counting from the top.

> **NOTE:**
>
> *Solution 2*. $x_3 = 9$, the third entry from the top, so the noon temperature on day $3$ was $9$ on the Celsius scale.

> **NOTE:**
>
> **Definition 4 (The set** $\mathbb{R}^p$) For a [positive integer](https://morrison-lab.github.io/mcs/number-systems.html#def-positive-integer) $p$, $\mathbb{R}^p$ is the set of all [column vectors](#def-column-vector) of length $p$ whose entries are [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers).

> **NOTE:**
>
> *Remark 3* (Reading $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$). Writing $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$ says, in one symbol, that $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is a column vector with $p$ real entries. For example, $(1, -2, 0.5) \in \mathbb{R}^3$. The vector $(1, 2)$ is not in $\mathbb{R}^3$, because it has only $2$ entries; it is in $\mathbb{R}^2$. In [Exercise 1](#exr-list-as-vector), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^3$.

> **NOTE:**
>
> **Exercise 3 (Testing whether a vector with entries** $\sqrt{2}$ and $\pi$ lies in $\mathbb{R}^3$) Entries such as $\sqrt{2}$ and $\pi$ have no exact decimal form, but they are still [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers). Let
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = \begin{bmatrix}\sqrt{2} \\ \pi \\ -1\end{bmatrix}.$$
>
> Is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ in $\mathbb{R}^3$?
>
> > **TIP:**
> >
> > [Definition 4](#def-real-coordinate-space) has two conditions: the number of entries of the [column vector](#def-column-vector), and the kind of number in each entry.

> **NOTE:**
>
> *Solution 3*. Yes. $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is a [column vector](#def-column-vector) with $3$ entries, and each of $\sqrt{2}$, $\pi$ and $-1$ is a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers), so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in \mathbb{R}^3$ by [Definition 4](#def-real-coordinate-space).

> **NOTE:**
>
> **Definition 5 (**$k$-sparse vector) For a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ in $\mathbb{R}^p$ and a whole number $k \le p$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is $k$-sparse if at most $k$ of its $p$ entries are nonzero.

> **NOTE:**
>
> **Example 2 (A** $2$-sparse vector) Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {(0, 3, 0, 0, -1)}^{\top} \in \mathbb{R}^5$. It has two nonzero entries, $x_2 = 3$ and $x_5 = -1$, so it is $2$-sparse. It is also $3$-sparse, $4$-sparse and $5$-sparse, since “at most $k$” allows fewer. It is not $1$-sparse, because two of its entries are nonzero. [Figure 2](#fig-sparse-vector) draws each entry as a stem from zero.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > values <- c(0, 3, 0, 0, -1)
> > entries <- tibble::tibble(position = 1:5, value = values)
> >
> > entries |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = position, y = value) +
> >   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
> >   ggplot2::geom_segment(
> >     mapping = ggplot2::aes(xend = position, yend = 0)
> >   ) +
> >   ggplot2::geom_point(size = 3) +
> >   ggplot2::labs(x = "entry position", y = "entry value")
> > ```
> >
> > [![Stem plot of the five entries of the vector (0, 3, 0, 0, -1) against their positions 1 to 5. Only position 2, with a stem up to 3, and position 5, with a stem down to -1, leave the horizontal zero line; the other three entries sit on it.](linear-algebra-vectors_files/figure-html/sparse-vector-plot-1.png)](linear-algebra-vectors_files/figure-html/sparse-vector-plot-1.png "Figure 2: The entries of {(0, 3, 0, 0, -1)}^{\top}. Only two stems leave zero, so the vector is 2-sparse.")
> >
> > Figure 2: The entries of ${(0, 3, 0, 0, -1)}^{\top}$. Only two stems leave zero, so the vector is $2$-sparse.

> **NOTE:**
>
> **Definition 6 (Sparsity)** The **sparsity** of a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ in $\mathbb{R}^p$ [\[4\]](#ref-wikipedia_sparse_matrix) is the [fraction](https://morrison-lab.github.io/mds/algebra-sums.html#def-quotient) of its $p$ entries that are zero.

> **NOTE:**
>
> **Example 3 (The sparsity of a** $2$-sparse vector) The vector ${(0, 3, 0, 0, -1)}^{\top}$ of [Example 2](#exm-sparse-vector) has three zero entries out of five, so its [sparsity](#def-sparsity) is $3/5$. In [Figure 2](#fig-sparse-vector), the three zero entries are the ones whose stems do not leave zero.

# 2 Scalars and vector-valued functions

> **NOTE:**
>
> **Definition 7 (Scalar)** In linear algebra, a **scalar** [\[5\]](#ref-wikipedia_scalar_mathematics) is a single [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers), as opposed to a vector or a matrix, which holds several numbers.

> **NOTE:**
>
> **Example 4 (Scalars and a vector)** The numbers $5$ and $-0.2$ are scalars. The column vector $(5, -0.2)$ is not a scalar: it has $2$ entries, so it is in $\mathbb{R}^2$ ([Definition 4](#def-real-coordinate-space)), and each of its $2$ entries is a scalar.

> **NOTE:**
>
> **Exercise 4 (Picking out the scalars among class summaries)** A summary of a class of $30$ students can report single numbers or whole lists of numbers. Consider these three quantities:
>
> - the height of the tallest student in the class,
> - the list of every student’s height,
> - the number of students in the class.
>
> Which of these three quantities are [scalars](#def-scalar)?
>
> > **TIP:**
> >
> > By [Definition 7](#def-scalar), a [scalar](#def-scalar) is one [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers). Count the numbers in each quantity.

> **NOTE:**
>
> *Solution 4*. The tallest student’s height and the number of students are [scalars](#def-scalar): each is one [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers). The list of heights holds $30$ numbers, so it is a [column vector](#def-column-vector) in $\mathbb{R}^{30}$, not a scalar.

> **NOTE:**
>
> **Definition 8 (Real-valued function, scalar-valued function)** A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : A \to \mathbb{R}$, whose values are numbers, is **real-valued** (also called **scalar-valued**, since its values are [scalars](#def-scalar)).

> **NOTE:**
>
> **Definition 9 (Vector-valued function)** A function $f : A \to \mathbb{R}^m$, whose values are vectors ([Definition 4](#def-real-coordinate-space)), is **vector-valued**.

> **NOTE:**
>
> **Example 5 (A real-valued and a vector-valued function)** On $\mathbb{R}^2$, $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = x_1 + x_2$ is real-valued and $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \begin{bmatrix}x_1 + x_2 \\ x_1 - x_2\end{bmatrix}$ is vector-valued:
>
> $$f\mathopen{}\left(\begin{bmatrix}3 \\ 4\end{bmatrix}\right)\mathclose{} = 3 + 4 = 7,
> \qquad
> g\mathopen{}\left(\begin{bmatrix}3 \\ 4\end{bmatrix}\right)\mathclose{} = \begin{bmatrix}3 + 4 \\ 3 - 4\end{bmatrix} = \begin{bmatrix}7 \\ -1\end{bmatrix}$$

> **NOTE:**
>
> **Exercise 5 (Testing whether a price prediction is real-valued)** A model predicts a house’s price from three of its features, stored in $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^3$, with the [function](https://morrison-lab.github.io/mcs/functions.html#def-function)
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 2 x_1 + 5 x_2 - x_3.$$
>
> Is $f$ [real-valued](#def-real-vector-valued)?
>
> > **TIP:**
> >
> > Evaluate $f$ at one point, and count the numbers in the result.

> **NOTE:**
>
> *Solution 5*. Yes. For every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^3$, $2 x_1 + 5 x_2 - x_3$ is one [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers), so $f : \mathbb{R}^3 \to \mathbb{R}$ is [real-valued](#def-real-vector-valued). For example, $f\mathopen{}\left(\begin{bmatrix}1 \\ 1 \\ 1\end{bmatrix}\right)\mathclose{} = 2 + 5 - 1 = 6$.

> **NOTE:**
>
> **Exercise 6 (Evaluating a vector-valued function at one input)** A [vector-valued function](#def-vector-valued) returns several numbers for one input. Let $g : \mathbb{R}^2 \to \mathbb{R}^3$ be
>
> $$g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \begin{bmatrix}x_1 + x_2 \\ x_1 x_2 \\ x_1 - x_2\end{bmatrix}.$$
>
> Find $g\mathopen{}\left(\begin{bmatrix}2 \\ 3\end{bmatrix}\right)\mathclose{}$.
>
> > **TIP:**
> >
> > Substitute $x_1 = 2$ and $x_2 = 3$ into each entry, as in [Example 5](#exm-real-vector-valued).

> **NOTE:**
>
> *Solution 6*. Substituting $x_1 = 2$ and $x_2 = 3$,
>
> $$g\mathopen{}\left(\begin{bmatrix}2 \\ 3\end{bmatrix}\right)\mathclose{} = \begin{bmatrix}2 + 3 \\ 2 \cdot 3 \\ 2 - 3\end{bmatrix} = \begin{bmatrix}5 \\ 6 \\ -1\end{bmatrix},$$
>
> a [column vector](#def-column-vector) in $\mathbb{R}^3$.

# 3 Transposes, addition, and linear combinations

> **NOTE:**
>
> **Definition 10 (Transpose)** The **transpose** of a column vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is the row vector with the same [sequence](https://morrison-lab.github.io/mcs/functions.html#def-sequence) of entries, written horizontally:
>
> $${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} \equiv \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}' \equiv [x_1,\; x_2,\; \ldots,\; x_p]$$

> **NOTE:**
>
> **Example 6 (Transposing a column vector)** The transpose of the column vector with entries $2$, $-1$, $5$ is the row vector with the same entries:
>
> $${\begin{bmatrix} 2 \\ -1 \\ 5 \end{bmatrix}}^{\top}
> = [2,\; -1,\; 5].$$

> **NOTE:**
>
> **Exercise 7 (Writing one observation as a row vector)** A data table stores each observation on its own line, so an observation held as a [column vector](#def-column-vector) is written in the table as its [transpose](#def-transpose). Let
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}4 \\ -1 \\ 0\end{bmatrix}.$$
>
> Find ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}$.
>
> > **TIP:**
> >
> > By [Definition 10](#def-transpose), keep the entries in the same order and write them horizontally.

> **NOTE:**
>
> *Solution 7*. By [Definition 10](#def-transpose),
>
> $${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top} = [4,\; -1,\; 0].$$

> **NOTE:**
>
> **Definition 11 (Vector addition)** The **sum** of two column vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ of the same length $p$ is the column vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ of length $p$ obtained by adding entry by entry:
>
> $$(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})_i \stackrel{\text{def}}{=}x_i + y_i, \quad i = 1, \ldots, p$$

> **NOTE:**
>
> **Example 7 (Adding two vectors)** $$\begin{aligned}
> \begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}
> +
> \begin{bmatrix} 4 \\ 5 \\ 6 \end{bmatrix}
> &=
> \begin{bmatrix} 1 + 4 \\ 2 + 5 \\ 3 + 6 \end{bmatrix} \\
> &=
> \begin{bmatrix} 5 \\ 7 \\ 9 \end{bmatrix}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 8 (Adding two months of sales for three items)** A shop records how many units of each of three items it sells in a month, as a [column vector](#def-column-vector) in $\mathbb{R}^3$. In two months it sells
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}12 \\ 5 \\ 8\end{bmatrix}
> \quad \text{and} \quad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \begin{bmatrix}10 \\ 7 \\ 3\end{bmatrix}$$
>
> units.
>
> Find $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, the units of each item sold over both months.
>
> > **TIP:**
> >
> > Use [Definition 11](#def-vector-addition), as in [Example 7](#exm-vector-addition).

> **NOTE:**
>
> *Solution 8*. By [Definition 11](#def-vector-addition),
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \begin{bmatrix}12 + 10 \\ 5 + 7 \\ 8 + 3\end{bmatrix} = \begin{bmatrix}22 \\ 12 \\ 11\end{bmatrix}.$$

> **NOTE:**
>
> **Definition 12 (Dot product)** For any two real-valued vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, \ldots, x_p)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (y_1, \ldots, y_p)$ of the same length $p$, the **dot product** of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\stackrel{\text{def}}{=}\sum_{i=1}^px_i y_i \tag{1}$$

See also the definitions in:

- Dobson and Barnett [\[6\]](#ref-dobson4e), Section 1.3 (equation 1.1, page 7)

- Kaplan [\[7\]](#ref-mosaiccalc), chapter on vectors

- [wikipedia](https://en.wikipedia.org/wiki/Linear_combination)

The dot product has a different generalization for two matrices; see [wikipedia](https://en.wikipedia.org/wiki/Dot_product#Dyadics_and_matrices) for more.

> **NOTE:**
>
> **Example 8 (A dot product)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2, 3)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (4, 5, 6)$:
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> &= 1 \cdot 4 + 2 \cdot 5 + 3 \cdot 6
> && \text{(definition of the dot product)}
> \\
> &= 4 + 10 + 18
> && \text{(multiply)}
> \\
> &= 32
> && \text{(add)}
> \end{aligned}$$

> **NOTE:**
>
> **Definition 13 (Linear combination)** A **linear combination** of the numbers $a_1, \ldots, a_k$ with coefficients $c_1, \ldots, c_k$ is the [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation)
>
> $$c_1 a_1 + \cdots + c_k a_k = \sum_{i=1}^{k} c_i a_i$$
>
> A linear combination of vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_k$ of the same length is defined entry by entry: entry $j$ of $\sum_{i=1}^{k} c_i \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_i$ is the linear combination of the $j$th entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_k$ with the same coefficients.

> **NOTE:**
>
> **Definition 14 (Coefficients of a linear combination)** The numbers $c_1, \ldots, c_k$ in a linear combination ([Definition 13](#def-linear-combination)) $\sum_{i=1}^{k} c_i a_i$ are its **coefficients**.

> **NOTE:**
>
> **Example 9 (Coefficients of a linear combination of numbers)** The linear combination of the numbers $4$ and $5$ with coefficients $2$ and $3$ is $2 \cdot 4 + 3 \cdot 5 = 8 + 15 = 23$.

> **NOTE:**
>
> **Definition 15 (Weighted sum)** A **weighted sum** of the [numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $a_1, \ldots, a_k$ is a [linear combination](#def-linear-combination) of them, with [coefficients](#def-lincom-coefficient) $w_1, \ldots, w_k$:
>
> $$w_1 a_1 + \cdots + w_k a_k = \sum_{i=1}^{k} w_i a_i$$
>
> Multiply each $a_i$ by its coefficient $w_i$, then add.

> **NOTE:**
>
> **Definition 16 (Weight)** The [coefficients](#def-lincom-coefficient) $w_1, \ldots, w_k$ of a [weighted sum](#def-weighted-sum) $\sum_{i=1}^{k} w_i a_i$ are called its **weights**. The weight $w_i$ says how much $a_i$ counts.

> **NOTE:**
>
> **Example 10 (The total price of a shopping basket)** A basket holds $3$ items that cost $\$2$ each and $2$ items that cost $\$5$ each. The total price is the [weighted sum](#def-weighted-sum) of the prices $2$ and $5$ with [weights](#def-weight) $3$ and $2$, the count of items at each price:
>
> $$\begin{aligned}
> 3 \cdot 2 + 2 \cdot 5
> &= 6 + 10
> && \text{(multiply each price by its weight)}
> \\
> &= 16
> && \text{(add)}
> \end{aligned}$$

> **NOTE:**
>
> **Definition 17 (Weighted average, weighted mean)** A **weighted average** (or **weighted mean**) of the [numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) $a_1, \ldots, a_k$ is a [weighted sum](#def-weighted-sum) of them whose [weights](#def-weight) $w_1, \ldots, w_k$ are non-negative and add to $1$:
>
> $$\sum_{i=1}^{k} w_i a_i
> \quad\text{with}\quad
> w_i \ge 0 \text{ for each } i
> \quad\text{and}\quad
> \sum_{i=1}^{k} w_i = 1$$
>
> An $a_i$ with a larger [weight](#def-weight) counts for more.

> **NOTE:**
>
> **Example 11 (A course grade)** A course grade counts the midterm for $1/4$ and the final for $3/4$. A student scores $70$ on the midterm and $90$ on the final. The [weights](#def-weight) $1/4$ and $3/4$ are non-negative and add to $1$, so the grade is a [weighted average](#def-weighted-average) of $70$ and $90$:
>
> $$\begin{aligned}
> \frac{1}{4} \cdot 70 + \frac{3}{4} \cdot 90
> &= 17.5 + 67.5
> && \text{(multiply each score by its weight)}
> \\
> &= 85
> && \text{(add)}
> \end{aligned}$$
>
> The grade $85$ lies between $70$ and $90$, and nearer to $90$, which has the larger [weight](#def-weight).

> **NOTE:**
>
> **Example 12 (A linear combination of two vectors)** The linear combination of ${(1, 0)}^{\top}$ and ${(0, 1)}^{\top}$ with coefficients $2$ and $3$ is ${(2 \cdot 1 + 3 \cdot 0,\ 2 \cdot 0 + 3 \cdot 1)}^{\top} = {(2, 3)}^{\top}$.

> **NOTE:**
>
> *Remark 4* (The dot product is a linear combination). The dot product $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is a linear combination ([Definition 13](#def-linear-combination)) of the entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, with coefficients $x_1, \ldots, x_p$. In [Example 8](#exm-dot-product), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= 1 \cdot 4 + 2 \cdot 5 + 3 \cdot 6$ is the linear combination of $4$, $5$, and $6$ with coefficients $1$, $2$, and $3$.
>
> The dot product is also the standard *inner product* on $\mathbb{R}^p$; “inner product” is the general notion ([Definition 5 in Inner Products and the Cauchy-Schwarz Inequality](linear-algebra-inner-products.llms.md#def-inner-product), later in these notes), of which the dot product is one example.

> **NOTE:**
>
> **Theorem 1 (Dot product is symmetric)** The dot product is symmetric:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> &= \sum_{i=1}^px_i y_i
> && \text{(definition of the dot product)}
> \\
> &= \sum_{i=1}^py_i x_i
> && \text{(products of numbers are symmetric)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(definition of the dot product)}
> \end{aligned}$$

# 4 Special vectors

> **NOTE:**
>
> **Definition 18 (Zero vector)** The **zero vector** $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ of length $p$ has all entries equal to zero:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}=
> \begin{bmatrix}
> 0 \\
> 0 \\
> \vdots \\
> 0
> \end{bmatrix}$$

> **NOTE:**
>
> *Remark 5* (The zero vector is the additive identity). Adding the zero vector to a vector leaves it unchanged ([Definition 11](#def-vector-addition)): $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ for any vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ of the same length, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is the [identity element](https://morrison-lab.github.io/mds/algebra-sums.html#def-identity-element) for [vector addition](#def-vector-addition). For example,
>
> $$\begin{aligned}
> (2, -1) + (0, 0) &= (2 + 0, -1 + 0) \\
> &= (2, -1).
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 9 (Picking the zero vector with three entries from three candidates)** A [zero vector](#def-zero-vector) has a number of entries as well as zero entries, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\in \mathbb{R}^2$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\in \mathbb{R}^3$ are different vectors. Consider three candidates:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}} = \begin{bmatrix}0 \\ 0\end{bmatrix},
> \qquad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \begin{bmatrix}0 \\ 0 \\ 0\end{bmatrix},
> \qquad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = \begin{bmatrix}0 \\ 1 \\ 0\end{bmatrix}.$$
>
> Which of the three candidates is the zero vector with $3$ entries?
>
> > **TIP:**
> >
> > [Definition 18](#def-zero-vector) has two conditions: $3$ entries, and $0$ in every entry.

> **NOTE:**
>
> *Solution 9*. Only $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$. $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}$ has only $2$ entries, so it is the [zero vector](#def-zero-vector) in $\mathbb{R}^2$, and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}$ has a nonzero second entry.

> **NOTE:**
>
> **Definition 19 (Mean, average)** The **mean** [\[8\]](#ref-wikipedia_arithmetic_mean) (or **average**) of $n$ numbers $y_1, \ldots, y_n$ is their [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) divided by how many there are:
>
> $$\bar{y} \stackrel{\text{def}}{=}\frac{1}{n}\sum_{i=1}^ny_i$$

> **NOTE:**
>
> **Example 13 (The mean of three numbers)** For $y_1 = 2$, $y_2 = -1$ and $y_3 = 5$:
>
> $$\begin{aligned}
> \bar{y}
> &= \frac{1}{3}\,\mathopen{}\left(2 + (-1) + 5\right)\mathclose{}
> && \text{(definition of the mean, with } n = 3 \text{)}
> \\
> &= \frac{1}{3} \cdot 6
> && \text{(add)}
> \\
> &= 2
> && \text{(multiply)}
> \end{aligned}$$

> **NOTE:**
>
> *Remark 6* (The sample mean estimates the population mean). When the numbers are observed data values, $\bar{y}$ is also called the sample mean, an estimator of the [population mean](https://morrison-lab.github.io/pds/expectation.html#def-expectation).

> **NOTE:**
>
> **Exercise 10 (Finding the mean age of four siblings)** Four siblings are $3$, $7$, $10$ and $12$ years old.
>
> Find the [mean](#def-mean) of their ages.
>
> > **TIP:**
> >
> > Use [Definition 19](#def-mean) with $n = 4$, as in [Example 13](#exm-mean).

> **NOTE:**
>
> *Solution 10*. By [Definition 19](#def-mean) with $n = 4$,
>
> $$\bar{y} = \frac{1}{4}\,\mathopen{}\left(3 + 7 + 10 + 12\right)\mathclose{} = \frac{32}{4} = 8,$$
>
> so the [mean](#def-mean) age is $8$ years.

> **NOTE:**
>
> **Definition 20 (Harmonic mean)** The **harmonic mean** of two positive numbers $x$ and $y$ is the [reciprocal](https://morrison-lab.github.io/mcs/number-systems.html#def-reciprocal) of the [average](#def-mean) of their reciprocals:
>
> $$H(x, y) \stackrel{\text{def}}{=}\frac{2}{\frac{1}{x} + \frac{1}{y}} \tag{2}$$
>
> Source: Wikipedia contributors [\[9\]](#ref-wikipedia_harmonic_mean).

> **NOTE:**
>
> **Example 14 (Harmonic mean of 0.5 and 1)** By [Definition 20](#def-harmonic-mean):
>
> $$\begin{aligned}
> H(0.5, 1)
> &= \frac{2}{\frac{1}{0.5} + \frac{1}{1}}
> && \text{(definition of } H \text{)} \\
> &= \frac{2}{2 + 1}
> && \text{(take each reciprocal)} \\
> &= \frac{2}{3}
> && \text{(add)} \\
> &\approx 0.667
> && \text{(divide)}
> \end{aligned}
> \tag{3}$$
>
> The ordinary [average](#def-mean) of 0.5 and 1 is 0.75; the [harmonic mean](#def-harmonic-mean) sits closer to the smaller number.

> **NOTE:**
>
> **Definition 21 (Ones vector)** The **ones vector** $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}}$ of length $p$ has all entries equal to one:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} =
> \begin{bmatrix}
> 1 \\
> 1 \\
> \vdots \\
> 1
> \end{bmatrix}$$

> **NOTE:**
>
> **Exercise 11 (Adding one to every entry with the ones vector)** Adding the [ones vector](#def-ones-vector) to a vector raises every entry by $1$, for example to shift a list of counts that start at $0$ so that they start at $1$. Let
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}2 \\ 0 \\ -1\end{bmatrix}.$$
>
> Find $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}}$, where $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}}$ has $3$ entries.
>
> > **TIP:**
> >
> > Write out $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}}$ with [Definition 21](#def-ones-vector), then use [Definition 11](#def-vector-addition).

> **NOTE:**
>
> *Solution 11*. By [Definition 21](#def-ones-vector), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} = {(1, 1, 1)}^{\top}$, so by [Definition 11](#def-vector-addition)
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} = \begin{bmatrix}2 + 1 \\ 0 + 1 \\ -1 + 1\end{bmatrix} = \begin{bmatrix}3 \\ 1 \\ 0\end{bmatrix}.$$

> **NOTE:**
>
> **Definition 22 (Sum of the elements of a vector)** The **sum of the elements** of a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$ is the [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) of its entries:
>
> $${s_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}} \stackrel{\text{def}}{=}\sum_{i=1}^px_i.$$
>
> In words, ${s_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}}$ is the entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ added together.

> **NOTE:**
>
> **Example 15 (The sum of the elements of a vector with three entries)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (2, -1, 5)$,
>
> $$\begin{aligned}
> {s_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}}
> &= 2 + (-1) + 5
> && \text{(definition of the sum of the elements, with } p = 3 \text{)}
> \\
> &= 6.
> && \text{(add)}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 12 (Totaling the units sold across three items)** A shop sells $22$, $12$ and $11$ units of three items over two months, stored as
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}22 \\ 12 \\ 11\end{bmatrix}.$$
>
> Find ${s_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}}$, the [sum of the elements](#def-sum-of-elements) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$.
>
> > **TIP:**
> >
> > Use [Definition 22](#def-sum-of-elements) with $p = 3$, as in [Example 15](#exm-sum-of-elements).

> **NOTE:**
>
> *Solution 12*. By [Definition 22](#def-sum-of-elements),
>
> $${s_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}} = 22 + 12 + 11 = 45,$$
>
> so the shop sold $45$ units in all.

> **NOTE:**
>
> **Theorem 2 (The ones vector sums the entries)** For every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$, the [sum of the elements](#def-sum-of-elements) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is the [dot product](#def-dot-product) of the [ones vector](#def-ones-vector) with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$:
>
> $${s_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}.$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= \sum_{i=1}^p1 \cdot x_i
> && \text{(}\href{#def-dot-product}{\text{Definition~12}}\text{, with every entry of } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} \text{ equal to } 1 \text{)}
> \\
> &= \sum_{i=1}^px_i
> && \text{(multiply each entry by } 1 \text{)}
> \\
> &= {s_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}}.
> && \text{(}\href{#def-sum-of-elements}{\text{Definition~22}}\text{)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 16 (The ones vector applied to a vector with three entries)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (2, -1, 5)$ and the [ones vector](#def-ones-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}}$ with three entries,
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= 1 \cdot 2 + 1 \cdot(-1) + 1 \cdot 5
> && \text{(}\href{#def-dot-product}{\text{Definition~12}}\text{)}
> \\
> &= 6,
> && \text{(multiply and add)}
> \end{aligned}$$
>
> which is ${s_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}}$, as in [Example 15](#exm-sum-of-elements). Dividing by $p = 3$ gives the [mean](#def-mean) of the entries, $6 / 3 = 2$.

> **NOTE:**
>
> **Exercise 13 (Summing entries with a dot product against the ones vector)** Software that computes [dot products](#def-dot-product) quickly can total the entries of a vector through [Theorem 2](#thm-sum-dot-ones). Let
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}4 \\ -2 \\ 7 \\ 1\end{bmatrix},$$
>
> and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}}$ be the [ones vector](#def-ones-vector) with $4$ entries.
>
> Find $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$.
>
> > **TIP:**
> >
> > By [Theorem 2](#thm-sum-dot-ones), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is the [sum of the elements](#def-sum-of-elements) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$.

> **NOTE:**
>
> *Solution 13*. By [Theorem 2](#thm-sum-dot-ones),
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{1}}\vphantom{1}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {s_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}} = 4 + (-2) + 7 + 1 = 10.$$

> **NOTE:**
>
> **Definition 23 (Indicator vector, standard basis vector)** The $j$-th **indicator vector** (or **standard basis vector** [\[10\]](#ref-wikipedia_standard_basis) ) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$ of length $p$ has a $1$ in position $j$ and $0$s elsewhere:
>
> $$(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)_i =
> \begin{cases}
> 1 & \text{if } i = j \\
> 0 & \text{if } i \neq j
> \end{cases}
> \qquad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j =
> \begin{bmatrix}
> 0 \\
> \vdots \\
> 0 \\
> 1 \\
> 0 \\
> \vdots \\
> 0
> \end{bmatrix}
> \leftarrow \text{position } j$$

> **NOTE:**
>
> *Remark 7* (Indicator vectors build every vector). For $p = 3$, the indicator vectors are $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 = (1, 0, 0)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 = (0, 1, 0)$, and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3 = (0, 0, 1)$. Every vector of length $3$ is a weighted sum $c_1\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 + c_2\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 + c_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3$ of them, with weights equal to its entries; for example, $(2, -1, 5) = 2\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 - 1\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 + 5\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3$. No other weights work: entry $j$ of $c_1\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 + c_2\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 + c_3\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3$ is $c_j$, so each weight $c_j$ must equal entry $j$ of the vector.

> **NOTE:**
>
> **Exercise 14 (Encoding the second of four categories as an indicator vector)** One-hot encoding stores a value that falls in one of $p$ categories as the [indicator vector](#def-indicator-vector) of its category. A survey answer falls in the second of $4$ categories.
>
> Find $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2$ with $4$ entries, the one-hot encoding of that answer.
>
> > **TIP:**
> >
> > By [Definition 23](#def-indicator-vector), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2$ has a $1$ in position $2$ and $0$s elsewhere.

> **NOTE:**
>
> *Solution 14*. By [Definition 23](#def-indicator-vector) with $j = 2$ and $p = 4$,
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 = \begin{bmatrix}0 \\ 1 \\ 0 \\ 0\end{bmatrix}.$$

> **NOTE:**
>
> **Theorem 3 (Indicator vectors select entries)** For any vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ of length $p$ and any $j \in \{1, \ldots, p\}$:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= x_j$$

> **NOTE:**
>
> *Proof*. Writing the dot product componentwise:
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= \sum_{i=1}^p(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)_i\, x_i
> && \text{(definition of the dot product)}
> \\&= \sum_{i=1}^p
>    \begin{cases}
>    1 \cdot x_i & \text{if } i = j \\
>    0 \cdot x_i & \text{if } i \neq j
>    \end{cases}
> && \text{(definition of } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j \text{)}
> \\&= x_j
> && \text{(only the } i = j \text{ term is nonzero)}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 15 (Selecting one entry with an indicator vector)** [Theorem 3](#thm-indicator-selection) turns reading one entry of a vector into a [dot product](#def-dot-product). Let
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}5 \\ -1 \\ 8 \\ 2\end{bmatrix}.$$
>
> Find $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3 \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, where $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3$ is the [indicator vector](#def-indicator-vector) with $4$ entries.
>
> > **TIP:**
> >
> > Use [Theorem 3](#thm-indicator-selection) with $j = 3$.

> **NOTE:**
>
> *Solution 15*. By [Theorem 3](#thm-indicator-selection) with $j = 3$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3 \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= x_3 = 8$. Computing the [dot product](#def-dot-product) directly gives the same answer:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3 \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= 0 \cdot 5 + 0 \cdot(-1) + 1 \cdot 8 + 0 \cdot 2 = 8.$$

> **NOTE:**
>
> **Theorem 4 (A vector is a linear combination of indicator vectors)** Every vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$ is the linear combination ([Definition 13](#def-linear-combination)) of the indicator vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_p$ ([Definition 23](#def-indicator-vector)) with coefficients $x_1, \ldots, x_p$:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \sum_{j=1}^px_j \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$$

> **NOTE:**
>
> *Proof*. Compare the two sides entry by entry. For each $i \in \{1, \ldots, p\}$:
>
> $$\begin{aligned}
> \mathopen{}\left(\sum_{j=1}^px_j \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right)\mathclose{}_i
> &= \sum_{j=1}^px_j (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)_i
> && \text{(}\href{#def-linear-combination}{\text{Definition~13}}\text{, entry by entry)}
> \\&= \sum_{j=1}^p
>    \begin{cases}
>    x_j \cdot 1 & \text{if } j = i \\
>    x_j \cdot 0 & \text{if } j \neq i
>    \end{cases}
> && \text{(}\href{#def-indicator-vector}{\text{Definition~23}}\text{)}
> \\&= x_i \cdot 1 + \sum_{j \neq i} x_j \cdot 0
> && \text{(split off the } j = i \text{ term)}
> \\&= x_i + 0
> && \text{(times } 1 \text{ changes nothing; times } 0 \text{ gives } 0 \text{)}
> \\&= x_i
> && \text{(adding } 0 \text{ changes nothing)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 17 (Expanding a vector in indicator vectors)** $$\begin{aligned}
> \begin{bmatrix}4 \\ -1 \\ 2\end{bmatrix}
> &= 4 \begin{bmatrix}1 \\ 0 \\ 0\end{bmatrix} + (-1) \begin{bmatrix}0 \\ 1 \\ 0\end{bmatrix} + 2 \begin{bmatrix}0 \\ 0 \\ 1\end{bmatrix} \\
> &= 4 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 + 2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 16 (Writing a vector as a linear combination of indicator vectors)** By [Theorem 4](#thm-standard-basis-expansion), every vector in $\mathbb{R}^3$ is a [linear combination](#def-linear-combination) of the [indicator vectors](#def-indicator-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3$. Let
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}-3 \\ 0 \\ 6\end{bmatrix}.$$
>
> Find the numbers $c_1$, $c_2$ and $c_3$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= c_1 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 + c_2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 + c_3 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3$.
>
> > **TIP:**
> >
> > Use [Theorem 4](#thm-standard-basis-expansion), as in [Example 17](#exm-standard-basis-expansion).

> **NOTE:**
>
> *Solution 16*. By [Theorem 4](#thm-standard-basis-expansion), the numbers $c_j$ are the entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$: $c_1 = -3$, $c_2 = 0$ and $c_3 = 6$. As a check,
>
> $$-3 \begin{bmatrix}1 \\ 0 \\ 0\end{bmatrix} + 0 \begin{bmatrix}0 \\ 1 \\ 0\end{bmatrix} + 6 \begin{bmatrix}0 \\ 0 \\ 1\end{bmatrix} = \begin{bmatrix}-3 \\ 0 \\ 6\end{bmatrix}.$$

# Definitions on this page

- [Definition 1 (Array)](#def-array)
- [Definition 2 (Index of an entry)](#def-array-index)
- [Definition 3 (Column vector)](#def-column-vector)
- [Definition 4 (The set](#def-real-coordinate-space) $\mathbb{R}^p$)
- [Definition 5 (](#def-sparse-vector)$k$-sparse vector)
- [Definition 6 (Sparsity)](#def-sparsity)
- [Definition 7 (Scalar)](#def-scalar)
- [Definition 8 (Real-valued function, scalar-valued function)](#def-real-vector-valued)
- [Definition 9 (Vector-valued function)](#def-vector-valued)
- [Definition 10 (Transpose)](#def-transpose)
- [Definition 11 (Vector addition)](#def-vector-addition)
- [Definition 12 (Dot product)](#def-dot-product)
- [Definition 13 (Linear combination)](#def-linear-combination)
- [Definition 14 (Coefficients of a linear combination)](#def-lincom-coefficient)
- [Definition 15 (Weighted sum)](#def-weighted-sum)
- [Definition 16 (Weight)](#def-weight)
- [Definition 17 (Weighted average, weighted mean)](#def-weighted-average)
- [Definition 18 (Zero vector)](#def-zero-vector)
- [Definition 19 (Mean, average)](#def-mean)
- [Definition 20 (Harmonic mean)](#def-harmonic-mean)
- [Definition 21 (Ones vector)](#def-ones-vector)
- [Definition 22 (Sum of the elements of a vector)](#def-sum-of-elements)
- [Definition 23 (Indicator vector, standard basis vector)](#def-indicator-vector)

Back to top

## References

\[1\]

Wikipedia contributors, “Array (data structure) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Array_(data_structure)>

\[2\]

Wiktionary contributors, “Array — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/array>

\[3\]

Wikipedia contributors, “Row and column vectors — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Row_and_column_vectors>

\[4\]

Wikipedia contributors, “Sparse matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Sparse_matrix>

\[5\]

Wikipedia contributors, “Scalar (mathematics) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Scalar_(mathematics)>

\[6\]

A. J. Dobson and A. G. Barnett, *An introduction to generalized linear models*, 4th ed. CRC press, 2018. doi: [10.1201/9781315182780](https://doi.org/10.1201/9781315182780).

\[7\]

D. Kaplan, *MOSAIC calculus*. www.mosaic-web.org, 2022. Available: [www.mosaic-web.org](https://www.mosaic-web.org)

\[8\]

Wikipedia contributors, “Arithmetic mean — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Arithmetic_mean>

\[9\]

Wikipedia contributors, “Harmonic mean — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Harmonic_mean>

\[10\]

Wikipedia contributors, “Standard basis — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Standard_basis>
