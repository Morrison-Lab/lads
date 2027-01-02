# Orthogonality, Length, and Distance

Code

Published

Last modified: 2027-01-02 02:11:41 (PST)

# 1 Orthogonal vectors

> **NOTE:**
>
> **Definition 1 (Orthogonal vectors)** Two vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ of the same length are **orthogonal** [\[1\]](#ref-wikipedia_orthogonality) (written $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\perp \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$) if their dot product ([Definition 12 in Vectors](linear-algebra-vectors.llms.md#def-dot-product)) is zero:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\perp \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\iff \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= 0$$

> **NOTE:**
>
> *Remark 1* (Orthogonal means perpendicular). Orthogonality extends the geometric idea of [perpendicular lines](https://en.wikipedia.org/wiki/Perpendicular) to vectors with any number of entries. In the plane, $(1, 2)$ and $(-2, 1)$ are perpendicular, and their dot product is $1 \cdot(-2) + 2 \cdot 1 = 0$. The same test works in $\mathbb{R}^3$, where pictures are harder to draw:
>
> $$\begin{aligned}
> (1, 1, 0) \cdot (1, -1, 5) &= 1 - 1 + 0 \\
> &= 0,
> \end{aligned}$$
>
> so $(1, 1, 0) \perp (1, -1, 5)$.

> **NOTE:**
>
> **Example 1 (Vectors that are not orthogonal)** $$\begin{aligned}
> (1, 2) \cdot (1, 1) &= 1 \cdot 1 + 2 \cdot 1 \\
> &= 3 \\
> &\ne 0,
> \end{aligned}$$
>
> so $(1, 2)$ and $(1, 1)$ are not orthogonal.

> **NOTE:**
>
> **Exercise 1 (Choosing** $c$ to make two vectors orthogonal) Principal component analysis describes data along [orthogonal vectors](#def-orthogonal-vectors), so testing for orthogonality comes up often. For $c \in \mathbb{R}$, let
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}2 \\ c \\ 1\end{bmatrix},
> \qquad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \begin{bmatrix}1 \\ 3 \\ -5\end{bmatrix}.$$
>
> Find the value of $c$ for which $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\perp \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$.
>
> > **TIP:**
> >
> > By [Definition 1](#def-orthogonal-vectors), solve $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= 0$ for $c$, using [Definition 12 in Vectors](linear-algebra-vectors.llms.md#def-dot-product).

> **NOTE:**
>
> *Solution 1*. $c = 1$. By [Definition 1](#def-orthogonal-vectors), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\perp \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ exactly when
>
> $$\begin{aligned}
> 0
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{#def-orthogonal-vectors}{\text{Definition~1}}\text{)}
> \\
> &= 2 \cdot 1 + c \cdot 3 + 1 \cdot(-5)
> && \text{(}\href{linear-algebra-vectors.html#def-dot-product}{\text{Definition~12 in Vectors}}\text{)}
> \\
> &= 3c - 3,
> && \text{(multiply and collect terms)}
> \end{aligned}$$
>
> which holds only for $c = 1$.

# 2 The length of a vector

> **NOTE:**
>
> **Definition 2 (Euclidean norm (length,** $L_2$ norm)) The **Euclidean norm** [\[2\]](#ref-wikipedia_euclidean_vector) (or **length**, also called the $L_2$ norm and written $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_2$) of a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ of length $p$ is the [square root](https://morrison-lab.github.io/mds/algebra-basics.html#def-square-root) of the [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) of the [squares](https://morrison-lab.github.io/mds/algebra-basics.html#def-square) of its entries:
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} \stackrel{\text{def}}{=}\sqrt{\sum_{i=1}^px_i^2} \tag{1}$$

> **NOTE:**
>
> **Example 2 (The length of a vector)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, 4)$:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> &= \sqrt{3^2 + 4^2}
> && \text{(definition of the norm)}
> \\
> &= \sqrt{25}
> && \text{(square and add)}
> \\
> &= 5
> \end{aligned}$$
>
> The vector $(0.6, 0.8)$ has norm $\sqrt{0.36 + 0.64} = 1$.

> **NOTE:**
>
> **Theorem 1 (Euclidean norm from the dot product)** The [Euclidean norm](#def-euclidean-norm) of a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is the [square root](https://morrison-lab.github.io/mds/algebra-basics.html#def-square-root) of the [dot product](linear-algebra-vectors.llms.md#def-dot-product) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ with itself:
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \sqrt{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}} \tag{2}$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> &= \sqrt{\sum_{i=1}^px_i^2}
> && \text{(}\href{#eq-l2-norm}{\text{Equation~1}}\text{)}
> \\
> &= \sqrt{\sum_{i=1}^px_i x_i}
> && \text{(} x_i^2 = x_i x_i \text{)}
> \\
> &= \sqrt{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}
> && \text{(}\href{linear-algebra-vectors.html#eq-inner-product}{\text{Equation~1 in Vectors}}\text{, with } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\text{)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 3 (The length of a vector from its dot product)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, 4)$ from [Example 2](#exm-euclidean-norm):
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= 3 \cdot 3 + 4 \cdot 4
> && \text{(}\href{linear-algebra-vectors.html#eq-inner-product}{\text{Equation~1 in Vectors}}\text{)}
> \\
> &= 9 + 16
> && \text{(multiply)}
> \\
> &= 25
> && \text{(add)}
> \end{aligned}$$
>
> so [Theorem 1](#thm-norm-dot-product) gives $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \sqrt{25} = 5$, the same [length](#def-euclidean-norm) that [Example 2](#exm-euclidean-norm) found from [Equation 1](#eq-l2-norm).

> **NOTE:**
>
> **Exercise 2 (Finding the norm of a vector with four entries)** The [Euclidean norm](#def-euclidean-norm) works the same way in $\mathbb{R}^4$ as in the plane, although there is no picture to draw. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ be the vector
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}1 \\ 2 \\ 2 \\ 4\end{bmatrix}.$$
>
> Find $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$.
>
> > **TIP:**
> >
> > Use [Definition 2](#def-euclidean-norm) with $p = 4$, as in [Example 2](#exm-euclidean-norm).

> **NOTE:**
>
> *Solution 2*. By [Definition 2](#def-euclidean-norm),
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \sqrt{1^2 + 2^2 + 2^2 + 4^2} = \sqrt{25} = 5.$$

> **NOTE:**
>
> **Definition 3 (Unit vector)** A **unit vector** [\[3\]](#ref-wikipedia_unit_vector) is a vector whose Euclidean norm ([Definition 2](#def-euclidean-norm)) is $1$. A unit vector is said to have *unit length*.

> **NOTE:**
>
> **Example 4 (A unit vector and a vector that is not one)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (0.6, 0.8)$:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> &= \sqrt{0.6^2 + 0.8^2}
> && \text{(definition of the norm)}
> \\
> &= \sqrt{0.36 + 0.64}
> && \text{(square)}
> \\
> &= \sqrt{1}
> && \text{(add)}
> \\
> &= 1
> && \text{(take the square root)}
> \end{aligned}$$
>
> so $(0.6, 0.8)$ is a unit vector. The vector $(1, 1)$ is not:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert(1, 1)\right\rVert\mathclose{} &= \sqrt{1^2 + 1^2} \\
> &= \sqrt{2} \\
> &\ne 1.
> \end{aligned}$$

# 3 Distance

> **NOTE:**
>
> **Exercise 3 (How far apart are two points?)** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (4, 6)$.
>
> 1.  Compute the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$.
> 2.  Compute the length of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, using the [Euclidean norm](#def-euclidean-norm).
> 3.  Is the result the same if you compute the length of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ instead?

> **NOTE:**
>
> *Solution 3*.
>
> 1.  $$\begin{aligned}
>     \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}&= (1 - 4, 2 - 6) \\
>     &= (-3, -4).
>     \end{aligned}$$
>
> 2.  $$\begin{aligned}
>     \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} &= \sqrt{(-3)^2 + (-4)^2} \\
>     &= \sqrt{25} \\
>     &= 5.
>     \end{aligned}$$
>
> 3.  $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, 4)$, and
>
>     $$\begin{aligned}
>     \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} &= \sqrt{3^2 + 4^2} \\
>     &= 5.
>     \end{aligned}$$
>
>     Yes, the result is the same.

A rule that measures how far apart two objects are should meet three conditions. The next three definitions state them, one at a time.

> **NOTE:**
>
> **Definition 4 (Identity of indiscernibles)**  
>
> Let $S$ be a [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set). A [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $d : S \times S \to \mathbb{R}$ has the **identity of indiscernibles** if its value is zero when its two [arguments](https://morrison-lab.github.io/mcs/chapters/functions.html#def-argument) are the same element of $S$, and only then [\[4\]](#ref-wikipedia_metric_space). That is, [for all](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $x$ and $y$ in $S$,
>
> $$d(x, y) = 0 \iff x = y.
> \tag{3}$$

> **NOTE:**
>
> **Example 5 (Ignoring one coordinate loses the identity of indiscernibles)**  
>
> Define $d : \mathbb{R}^2 \times \mathbb{R}^2 \to \mathbb{R}$ as the [absolute](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) difference of the first entries:
>
> $$d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}\mathopen{}\left|x_1 - y_1\right|\mathclose{}.
> \tag{4}$$
>
> The [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $(3, 1)$ and $(3, 5)$ are different, but
>
> $$\begin{aligned}
> d((3, 1), (3, 5))
> &= \mathopen{}\left|3 - 3\right|\mathclose{}
> && \text{(}\href{#eq-first-entry-difference}{\text{Equation~4}}\text{)}
> \\
> &= 0.
> && \text{(subtract)}
> \end{aligned}
> \tag{5}$$
>
> So $d$ does not have the [identity of indiscernibles](#def-identity-of-indiscernibles).

> **NOTE:**
>
> **Definition 5 (Symmetry of a function of two arguments)**  
>
> Let $S$ be a [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set). A [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $d : S \times S \to \mathbb{R}$ has **symmetry** if swapping its two [arguments](https://morrison-lab.github.io/mcs/chapters/functions.html#def-argument) never changes its value [\[4\]](#ref-wikipedia_metric_space). That is, [for all](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $x$ and $y$ in $S$,
>
> $$d(x, y) = d(y, x).
> \tag{6}$$

> **NOTE:**
>
> **Example 6 (Driving around a one-way loop is not symmetric)** A one-way road runs around the four sides of a square, each 1 km long. [Figure 1](#fig-one-way-loop) shows the road and its four corners, $A$, $B$, $C$, and $D$. Let $d(x, y)$ be the number of kilometers that a car must drive to get from corner $x$ to corner $y$. Driving from $A$ to $B$ takes one side of the square, but driving from $B$ back to $A$ takes the other three sides:
>
> $$\begin{aligned}
> d(A, B) &= 1
> \\
> d(B, A) &= 3
> \end{aligned}
> \tag{7}$$
>
> So $d$ does not have [symmetry](#def-metric-symmetry).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > loop_corners <- tibble::tribble(
> >   ~corner, ~east, ~north, ~label_east, ~label_north,
> >   "A", 0, 0, -0.12, -0.12,
> >   "B", 1, 0, 1.12, -0.12,
> >   "C", 1, 1, 1.12, 1.12,
> >   "D", 0, 1, -0.12, 1.12
> > )
> > loop_sides <- tibble::tribble(
> >   ~start_east, ~start_north, ~end_east, ~end_north,
> >   0, 0, 1, 0,
> >   1, 0, 1, 1,
> >   1, 1, 0, 1,
> >   0, 1, 0, 0
> > ) |>
> >   dplyr::mutate(
> >     mid_east = (start_east + end_east) / 2,
> >     mid_north = (start_north + end_north) / 2
> >   )
> > arrow_length <- grid::unit(0.15, "inches")
> > side_arrow <- grid::arrow(length = arrow_length)
> >
> > loop_corners |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = east, y = north) +
> >   ggplot2::geom_segment(
> >     data = loop_sides,
> >     mapping = ggplot2::aes(
> >       x = start_east,
> >       y = start_north,
> >       xend = end_east,
> >       yend = end_north
> >     ),
> >     arrow = side_arrow
> >   ) +
> >   ggplot2::geom_point(size = 3) +
> >   ggplot2::geom_text(
> >     mapping = ggplot2::aes(x = label_east, y = label_north, label = corner)
> >   ) +
> >   ggplot2::geom_label(
> >     data = loop_sides,
> >     mapping = ggplot2::aes(x = mid_east, y = mid_north),
> >     label = "1 km",
> >     fill = "white"
> >   ) +
> >   ggplot2::coord_fixed(clip = "off") +
> >   ggplot2::theme_void()
> > ```
> >
> > [![A square with corners labeled A at the bottom left, B at the bottom right, C at the top right, and D at the top left. Arrows along the four sides point from A to B, B to C, C to D, and D to A, and each side is labeled 1 km.](linear-algebra-orthogonality_files/figure-html/one-way-loop-plot-1.png)](linear-algebra-orthogonality_files/figure-html/one-way-loop-plot-1.png "Figure 1: A one-way road around a square whose sides are each 1 km long. The arrows show the direction in which cars may drive.")
> >
> > Figure 1: A one-way road around a square whose sides are each 1 km long. The arrows show the direction in which cars may drive.

> **NOTE:**
>
> **Definition 6 (Triangle inequality for a function of two arguments)**  
>
> Let $S$ be a [set](https://morrison-lab.github.io/mcs/chapters/sets.html#def-set). A [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $d : S \times S \to \mathbb{R}$ satisfies the **triangle inequality** if its value from $x$ to $z$ is at most its value from $x$ to $y$ plus its value from $y$ to $z$ [\[4\]](#ref-wikipedia_metric_space), [\[5\]](#ref-wikipedia_triangle_inequality). That is, [for all](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $x$, $y$, and $z$ in $S$,
>
> $$d(x, z) \le d(x, y) + d(y, z).
> \tag{8}$$

> **NOTE:**
>
> **Example 7 (A longer way around the one-way loop)**  
>
> Let $d(x, y)$ be the driving distance from corner $x$ to corner $y$ of the one-way road in [Example 6](#exm-not-metric-symmetry). Driving from $A$ to $C$ passes $B$ and takes 2 km. Going to $D$ first takes 3 km, and driving on from $D$ to $C$ takes another 3 km:
>
> $$\begin{aligned}
> d(A, C) &= 2
> \\
> d(A, D) + d(D, C) &= 3 + 3
> \\
> &= 6
> \end{aligned}
> \tag{9}$$
>
> Since $2 \le 6$, [Equation 8](#eq-metric-triangle) holds for these three corners. It holds for every three corners, because $d$ is the shortest legal driving distance, and driving through a third corner is one of the legal drives. So $d$ satisfies the [triangle inequality](#def-metric-triangle), even though it does not have [symmetry](#def-metric-symmetry).

> **NOTE:**
>
> **Definition 7 (Metric (distance function))**  
>
> Let $S$ be a [set](https://morrison-lab.github.io/mcs/sets.html#def-set). A **metric** (or **distance function**) on $S$ [\[4\]](#ref-wikipedia_metric_space) is a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $d : S \times S \to \mathbb{R}$ from the [Cartesian product](https://morrison-lab.github.io/mcs/sets.html#def-cartesian-product) of $S$ with itself to the [real numbers](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) that meets three conditions:
>
> - the [identity of indiscernibles](#def-identity-of-indiscernibles);
> - [symmetry](#def-metric-symmetry);
> - the [triangle inequality](#def-metric-triangle).

> **NOTE:**
>
> **Example 8 (Absolute difference is a metric, and squared difference is not)** The [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) of a difference, $d(x, y) = \mathopen{}\left|x - y\right|\mathclose{}$, is a [metric](#def-distance-metric) on $\mathbb{R}$:
>
> - $\mathopen{}\left|x - y\right|\mathclose{} = 0$ exactly when $x - y = 0$, that is, when $x = y$;
> - $\mathopen{}\left|x - y\right|\mathclose{} = \mathopen{}\left|y - x\right|\mathclose{}$, since $y - x = -(x - y)$;
> - $\mathopen{}\left|x - z\right|\mathclose{} = \mathopen{}\left|(x - y) + (y - z)\right|\mathclose{} \le \mathopen{}\left|x - y\right|\mathclose{} + \mathopen{}\left|y - z\right|\mathclose{}$, by the triangle inequality for numbers [\[5\]](#ref-wikipedia_triangle_inequality).
>
> The squared difference, $e(x, y) = (x - y)^2$, meets the first two conditions but not the third. Take the [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $0$, $1$ and $2$ of $\mathbb{R}$:
>
> $$\begin{aligned}
> e(0, 2) &= (0 - 2)^2
> && \text{(definition of } e \text{)}
> \\
> &= 4,
> && \text{(square } -2 \text{)}
> \\
> e(0, 1) + e(1, 2) &= (0 - 1)^2 + (1 - 2)^2
> && \text{(definition of } e \text{)}
> \\
> &= 2.
> && \text{(square and add)}
> \end{aligned}
> \tag{10}$$
>
> Since $4 > 2$, [Equation 8](#eq-metric-triangle) fails for $e$, so $e$ is not a metric. [Figure 2](#fig-squared-difference-not-metric) draws the three points with both [functions’](https://morrison-lab.github.io/mcs/functions.html#def-function) values.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > points <- tibble::tibble(x = 0:2, y = 0) |>
> >   labelled::set_variable_labels(x = "point on the real line")
> > pairs <- tibble::tribble(
> >   ~from, ~to, ~side,
> >   0, 1, "above",
> >   1, 2, "above",
> >   0, 2, "below"
> > ) |>
> >   dplyr::mutate(
> >     absolute = abs(to - from),
> >     squared = (to - from)^2,
> >     label = paste0("|x - y| = ", absolute, ", (x - y)^2 = ", squared),
> >     label_x = (from + to) / 2,
> >     label_y = dplyr::if_else(side == "above", 0.75, -1.12)
> >   ) |>
> >   labelled::set_variable_labels(from = "point on the real line")
> > above <- pairs |> dplyr::filter(side == "above")
> > below <- pairs |> dplyr::filter(side == "below")
> > vertical_room <- c(-1.2, 0.85)
> >
> > points |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x, y = y) +
> >   ggplot2::geom_point(size = 3) +
> >   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
> >   ggplot2::geom_curve(
> >     data = above,
> >     mapping = ggplot2::aes(x = from, xend = to, y = 0, yend = 0),
> >     curvature = -0.5
> >   ) +
> >   ggplot2::geom_curve(
> >     data = below,
> >     mapping = ggplot2::aes(x = from, xend = to, y = 0, yend = 0),
> >     curvature = 0.4
> >   ) +
> >   ggplot2::geom_label(
> >     data = pairs,
> >     mapping = ggplot2::aes(x = label_x, y = label_y, label = label),
> >     size = 3.2
> >   ) +
> >   # Ticks only at the three points; the vertical position carries no value.
> >   ggplot2::scale_x_continuous(breaks = 0:2) + # check-unexplained-choices: allow
> >   ggplot2::scale_y_continuous(NULL, NULL) +
> >   ggplot2::coord_cartesian(ylim = vertical_room, clip = "off") +
> >   ggplot2::labs(y = NULL)
> > ```
> >
> > [![Three points at 0, 1 and 2 on a horizontal number line. Arcs above the line join 0 to 1 and 1 to 2, and an arc below the line joins 0 to 2. Each arc is labeled with the absolute difference and the squared difference of its two ends. The arcs above carry 1 and 1 for both functions. The arc below carries 2 for the absolute difference and 4 for the squared difference, which is more than the sum 1 + 1 of the arcs above.](linear-algebra-orthogonality_files/figure-html/squared-difference-not-metric-plot-1.png)](linear-algebra-orthogonality_files/figure-html/squared-difference-not-metric-plot-1.png "Figure 2: The absolute difference and the squared difference between each pair of the points 0, 1 and 2. The squared difference from 0 to 2 is more than the sum of the squared differences from 0 to 1 and from 1 to 2, so the squared difference is not a metric.")
> >
> > Figure 2: The absolute difference and the squared difference between each pair of the [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $0$, $1$ and $2$. The squared difference from $0$ to $2$ is more than the [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) of the squared differences from $0$ to $1$ and from $1$ to $2$, so the squared difference is not a [metric](#def-distance-metric).

> **NOTE:**
>
> **Definition 8 (Euclidean distance)** The **Euclidean distance** [\[6\]](#ref-wikipedia_euclidean_distance) between two vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ of length $p$ is the [Euclidean norm](#def-euclidean-norm) of their difference:
>
> $$d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = \sqrt{\sum_{i=1}^p(x_i - y_i)^2} \tag{11}$$

> **NOTE:**
>
> *Remark 2* (Distance from the origin). The distance from the origin $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ to a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is the norm of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$:
>
> $$\begin{aligned}
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\right\rVert\mathclose{} \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> \end{aligned}$$
>
> [\[7, p. 39\]](#ref-goodfellow2016deep).
>
> For example, the distance from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ to $(3, 4)$ is $\mathopen{}\left\lVert(3, 4)\right\rVert\mathclose{} = 5$, as in [Example 2](#exm-euclidean-norm).

> **NOTE:**
>
> **Exercise 4 (Finding the distance between two customers’ feature vectors)** A nearest-neighbor method compares two customers through the [Euclidean distance](#def-euclidean-distance) between their feature vectors. Two customers have feature vectors
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix}1 \\ 0 \\ 3\end{bmatrix},
> \qquad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \begin{bmatrix}3 \\ 1 \\ 1\end{bmatrix}.$$
>
> Find $d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$.
>
> > **TIP:**
> >
> > Use [Definition 8](#def-euclidean-distance) with $p = 3$.

> **NOTE:**
>
> *Solution 4*. By [Definition 8](#def-euclidean-distance),
>
> $$\begin{aligned}
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> &= \sqrt{(1 - 3)^2 + (0 - 1)^2 + (3 - 1)^2}
> && \text{(}\href{#def-euclidean-distance}{\text{Definition~8}}\text{)}
> \\
> &= \sqrt{4 + 1 + 4}
> && \text{(subtract and square)}
> \\
> &= 3.
> && \text{(add and take the square root)}
> \end{aligned}$$

# 4 Circles and ellipses

> **NOTE:**
>
> **Definition 9 (Circle)** For a [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}$ in the [real plane](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathbb{R}^2$ and a number $r > 0$, the **circle** [\[8\]](#ref-wikipedia_circle) with center $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}$ and radius $r$ is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of points in $\mathbb{R}^2$ at [Euclidean distance](#def-euclidean-distance) $r$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}$:
>
> $$\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2 : \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}\right\rVert\mathclose{} = r\right\}\mathclose{}$$

> **NOTE:**
>
> **Example 9 (Points on a circle)** Take the [circle](#def-circle) with center $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}= (1, 2)$ and radius $r = 5$. The [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (4, 6)$ is on it:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}\right\rVert\mathclose{}
> &= \sqrt{(4 - 1)^2 + (6 - 2)^2}
> && \text{(}\href{#def-euclidean-distance}{\text{Definition~8}}\text{)}
> \\
> &= \sqrt{9 + 16}
> && \text{(subtract and square)}
> \\
> &= 5.
> && \text{(add and take the square root)}
> \end{aligned}$$
>
> The center $(1, 2)$ itself is not on the circle, because its distance from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}$ is $0$, not $5$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > # The circle with center (1, 2) and radius 5, traced by its angle.
> > angle <- seq(0, 2 * pi, length.out = 400)
> > circle <- tibble::tibble(
> >   x1 = 1 + 5 * cos(angle),
> >   x2 = 2 + 5 * sin(angle)
> > )
> > marks <- tibble::tribble(
> >   ~x1, ~x2, ~label, ~kind,
> >   1, 2, "center (1, 2)", "center",
> >   4, 6, "(4, 6)", "on the circle"
> > )
> > radius <- tibble::tibble(x1 = 1, x2 = 2, x1_end = 4, x2_end = 6)
> > shapes <- c(center = 1, "on the circle" = 16)
> >
> > circle |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2) +
> >   ggplot2::geom_path() +
> >   ggplot2::geom_segment(
> >     data = radius,
> >     mapping = ggplot2::aes(xend = x1_end, yend = x2_end),
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_point(
> >     data = marks,
> >     mapping = ggplot2::aes(shape = kind),
> >     size = 3
> >   ) +
> >   ggplot2::geom_text(
> >     data = marks,
> >     mapping = ggplot2::aes(label = label),
> >     vjust = -1
> >   ) +
> >   ggplot2::scale_shape_manual(values = shapes, guide = "none") +
> >   ggplot2::coord_fixed() +
> >   ggplot2::labs(x = "first coordinate", y = "second coordinate")
> > ```
> >
> > [![A circle of radius 5 around the point (1, 2), drawn on equal axes. A hollow dot marks the center (1, 2), a solid dot marks the point (4, 6) on the circle, and a dashed segment of length 5 joins them.](linear-algebra-orthogonality_files/figure-html/circle-example-plot-1.png)](linear-algebra-orthogonality_files/figure-html/circle-example-plot-1.png "Figure 3: The circle with center (1, 2) and radius 5. The dashed segment from the center to (4, 6) is 5 units long.")
> >
> > Figure 3: The [circle](#def-circle) with center $(1, 2)$ and radius $5$. The dashed segment from the center to $(4, 6)$ is $5$ units long.

> **NOTE:**
>
> **Definition 10 (Ellipse)** For two [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ in the [real plane](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathbb{R}^2$ and a number $s > \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rVert\mathclose{}$, the **ellipse** [\[9\]](#ref-wikipedia_ellipse) with foci $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of points in $\mathbb{R}^2$ whose [Euclidean distances](#def-euclidean-distance) to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ add up to $s$:
>
> $$\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2 : \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rVert\mathclose{} = s\right\}\mathclose{}$$

> **NOTE:**
>
> **Example 10 (Points on an ellipse)** Take the [ellipse](#def-ellipse) with foci $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}= (-4, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}= (4, 0)$ and $s = 10$, which is larger than $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rVert\mathclose{} = 8$. The [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (0, 3)$ is on it:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rVert\mathclose{}
> &= \sqrt{(0 + 4)^2 + 3^2} + \sqrt{(0 - 4)^2 + 3^2}
> && \text{(}\href{#def-euclidean-distance}{\text{Definition~8}}\text{)}
> \\
> &= \sqrt{25} + \sqrt{25}
> && \text{(square and add)}
> \\
> &= 10.
> && \text{(take the square roots and add)}
> \end{aligned}$$
>
> So is $(5, 0)$, whose distances to the foci are $9$ and $1$. When the foci coincide, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$, both distances are $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}\right\rVert\mathclose{}$, so $2\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}\right\rVert\mathclose{} = s$. Every point of the ellipse is therefore at distance $s / 2$ from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$, so the ellipse is the [circle](#def-circle) with center $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and radius $s / 2$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > # With foci (-4, 0) and (4, 0) and s = 10, the ellipse reaches s / 2 = 5 along
> > # the axis through the foci and sqrt(5^2 - 4^2) = 3 across it.
> > angle <- seq(0, 2 * pi, length.out = 400)
> > ellipse <- tibble::tibble(
> >   x1 = 5 * cos(angle),
> >   x2 = 3 * sin(angle)
> > )
> > marks <- tibble::tribble(
> >   ~x1, ~x2, ~label, ~kind, ~nudge,
> >   -4, 0, "focus (-4, 0)", "focus", -0.6,
> >   4, 0, "focus (4, 0)", "focus", -0.6,
> >   0, 3, "(0, 3)", "on the ellipse", 0.6,
> >   5, 0, "(5, 0)", "on the ellipse", 0.6
> > )
> > to_foci <- tibble::tribble(
> >   ~x1, ~x2, ~x1_end, ~x2_end,
> >   0, 3, -4, 0,
> >   0, 3, 4, 0
> > )
> > shapes <- c(focus = 1, "on the ellipse" = 16)
> >
> > ellipse |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2) +
> >   ggplot2::geom_path() +
> >   ggplot2::geom_segment(
> >     data = to_foci,
> >     mapping = ggplot2::aes(xend = x1_end, yend = x2_end),
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_point(
> >     data = marks,
> >     mapping = ggplot2::aes(shape = kind),
> >     size = 3
> >   ) +
> >   ggplot2::geom_text(
> >     data = marks,
> >     mapping = ggplot2::aes(y = x2 + nudge, label = label)
> >   ) +
> >   ggplot2::scale_shape_manual(values = shapes, guide = "none") +
> >   ggplot2::coord_fixed() +
> >   ggplot2::labs(x = "first coordinate", y = "second coordinate")
> > ```
> >
> > [![An ellipse centered at the origin, 10 units wide and 6 units tall, drawn on equal axes. Hollow dots mark the foci (-4, 0) and (4, 0) on the horizontal axis. Solid dots mark the points (0, 3) and (5, 0) on the ellipse, and two dashed segments, each of length 5, join (0, 3) to the two foci.](linear-algebra-orthogonality_files/figure-html/ellipse-example-plot-1.png)](linear-algebra-orthogonality_files/figure-html/ellipse-example-plot-1.png "Figure 4: The ellipse with foci (-4, 0) and (4, 0) and s = 10. The two dashed segments from (0, 3) to the foci are each 5 units long.")
> >
> > Figure 4: The [ellipse](#def-ellipse) with foci $(-4, 0)$ and $(4, 0)$ and $s = 10$. The two dashed segments from $(0, 3)$ to the foci are each $5$ units long.

# 5 Orthonormal vectors

> **NOTE:**
>
> **Definition 11 (Orthonormal vectors)** A set of vectors $\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_2, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k\}$ is **orthonormal** if the vectors are mutually orthogonal ([Definition 1](#def-orthogonal-vectors)) and each has norm $1$ ([Definition 2](#def-euclidean-norm)), that is, [unit length](#def-unit-vector):
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_i \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_j =
> \begin{cases}
> 1 & \text{if } i = j \\
> 0 & \text{if } i \neq j
> \end{cases}$$

> **NOTE:**
>
> **Example 11 (Indicator vectors are orthonormal)** The indicator vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_p$ ([Definition 23 in Vectors](linear-algebra-vectors.llms.md#def-indicator-vector)) form an orthonormal set. By [Theorem 3 in Vectors](linear-algebra-vectors.llms.md#thm-indicator-selection), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_i \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$ is entry $i$ of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$, which is $1$ if $i = j$ and $0$ if $i \neq j$. For $p = 2$:
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 &= 1 \cdot 1 + 0 \cdot 0 \\
> &= 1,
> \end{aligned}$$
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 &= 0 \cdot 0 + 1 \cdot 1 \\
> &= 1,
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2 &= 1 \cdot 0 + 0 \cdot 1 \\
> &= 0.
> \end{aligned}$$

> **NOTE:**
>
> **Example 12 (Two ways to fail to be orthonormal)**  
>
> - $(1, 1)$ and $(1, -1)$ are orthogonal, since $1 \cdot 1 + 1 \cdot(-1) = 0$, but not orthonormal: $(1, 1) \cdot (1, 1) = 2 \ne 1$.
>
> - $(1, 0)$ and $(0.6, 0.8)$ both have unit length, since $(1, 0) \cdot (1, 0) = 1$ and
>
>   $$\begin{aligned}
>   (0.6, 0.8) \cdot (0.6, 0.8) &= 0.36 + 0.64 \\
>   &= 1,
>   \end{aligned}$$
>
>   but they are not orthonormal: $(1, 0) \cdot (0.6, 0.8) = 0.6 \ne 0$.

> **NOTE:**
>
> **Exercise 5 (Compute an inner product and a norm)** Let
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}= \begin{bmatrix} 3 \\ -1 \\ 2 \end{bmatrix},
> \qquad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \begin{bmatrix} 0 \\ 4 \\ -2 \end{bmatrix}$$
>
> Compute $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ and $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}\right\rVert\mathclose{}_2$.

> **NOTE:**
>
> *Solution 5*. Multiply entry by entry and add:
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}
> &=(3)(0) + (-1)(4) + (2)(-2) \\
> &= 0 - 4 - 4 \\
> &= -8
> \end{aligned}$$
>
> For the norm, take the inner product of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}$ with itself first:
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}
> &= 3^2 + (-1)^2 + 2^2 \\
> &= 9 + 1 + 4 \\
> &= 14
> \end{aligned}$$
>
> so
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}\right\rVert\mathclose{}_2 = \sqrt{14} \approx 3.742$$
>
> The inner product came out negative while the norm cannot: a norm is a square root of a sum of squares, so it is never below zero.
>
> Python has both operations built in, and R builds them from `sum`.
>
> ``` python
> import numpy as np
>
> a = np.array([3.0, -1.0, 2.0])
> b = np.array([0.0, 4.0, -2.0])
>
> inner = float(a @ b)
> norm_a = round(float(np.linalg.norm(a)), 3)
>
> print(inner, norm_a)
> #> -8.0 3.742
> ```
>
> ``` downlit
> a <- c(3, -1, 2)
> b <- c(0, 4, -2)
>
> print(c(sum(a * b), round(sqrt(sum(a^2)), 3)))
> #> [1] -8.000  3.742
> ```
>
> Both print -8 and 3.742.

> **TIP:**
>
> Hutchinson’s [Linear Function Basics](https://facultyweb.cs.wwu.edu/~hutchib2/video_lectures/data371/#linear_function_basics) (24 min) covers dot products and the Euclidean norm, and goes on to hyperplanes ([Definition 6 in Affine Maps](linear-algebra-affine-maps.llms.md#def-hyperplane)) and [level sets](https://morrison-lab.github.io/mds/vector-calculus-gradients.html#def-level-set) [\[10\]](#ref-hutchinson_wwu_ml_videos). The login for the video site is posted [on Canvas](https://wwu.instructure.com/courses/1906010/modules#module_3922392).

# Definitions on this page

- [Definition 1 (Orthogonal vectors)](#def-orthogonal-vectors)
- [Definition 2 (Euclidean norm (length,](#def-euclidean-norm) $L_2$ norm))
- [Definition 3 (Unit vector)](#def-unit-vector)
- [Definition 4 (Identity of indiscernibles)](#def-identity-of-indiscernibles)
- [Definition 5 (Symmetry of a function of two arguments)](#def-metric-symmetry)
- [Definition 6 (Triangle inequality for a function of two arguments)](#def-metric-triangle)
- [Definition 7 (Metric (distance function))](#def-distance-metric)
- [Definition 8 (Euclidean distance)](#def-euclidean-distance)
- [Definition 9 (Circle)](#def-circle)
- [Definition 10 (Ellipse)](#def-ellipse)
- [Definition 11 (Orthonormal vectors)](#def-orthonormal-vectors)

Back to top

## References

\[1\]

Wikipedia contributors, “Orthogonality — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Orthogonality>

\[2\]

Wikipedia contributors, “Euclidean vector — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Euclidean_vector>

\[3\]

Wikipedia contributors, “Unit vector — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Unit_vector>

\[4\]

Wikipedia contributors, “Metric space — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Metric_space>

\[5\]

Wikipedia contributors, “Triangle inequality — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Triangle_inequality>

\[6\]

Wikipedia contributors, “Euclidean distance — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Euclidean_distance>

\[7\]

I. Goodfellow, Y. Bengio, and A. Courville, *Deep learning*. MIT Press, 2016. Available: <https://www.deeplearningbook.org/>

\[8\]

Wikipedia contributors, “Circle — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Circle>

\[9\]

Wikipedia contributors, “Ellipse — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Ellipse>

\[10\]

B. Hutchinson, “DATA 471/571 (machine learning) and CSCI 481/581 (deep learning) video lectures.” Western Washington University. Accessed: Sep. 28, 2026. \[Online\]. Available: <https://facultyweb.cs.wwu.edu/~hutchib2/video_lectures/data371/>
