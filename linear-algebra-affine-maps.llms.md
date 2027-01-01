# Affine Maps

Code

Published

Last modified: 2027-01-01 11:35:16 (PST)

# 1 Translations and affine maps

> **NOTE:**
>
> **Definition 1 (Translation)** For a fixed vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \in \mathbb{R}^m$, the **translation** [\[1\]](#ref-wikipedia_translation_geometry) by $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ is the function $t_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}} : \mathbb{R}^m \to \mathbb{R}^m$ defined by
>
> $$t_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$$

> **NOTE:**
>
> **Example 1 (Translating two points)** The translation by $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = {(1, -2)}^{\top}$ sends
>
> $$t_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}}\mathopen{}\left(\begin{bmatrix}0 \\ 0\end{bmatrix}\right)\mathclose{} = \begin{bmatrix}0 + 1 \\ 0 + (-2)\end{bmatrix} = \begin{bmatrix}1 \\ -2\end{bmatrix},
> \qquad
> t_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}}\mathopen{}\left(\begin{bmatrix}3 \\ 4\end{bmatrix}\right)\mathclose{} = \begin{bmatrix}3 + 1 \\ 4 + (-2)\end{bmatrix} = \begin{bmatrix}4 \\ 2\end{bmatrix}$$
>
> Both points move one unit right and two units down.

> **NOTE:**
>
> *Remark 1* (A translation moves every point by the same vector). A translation by $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ moves every point by the same vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$.

> **NOTE:**
>
> **Exercise 1 (Finding the translation that moves one point to another)** A [translation](#def-translation) moves every point by the same vector, so where it sends one point fixes the whole translation. A translation $t_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}}$ of $\mathbb{R}^2$ sends ${(2, 3)}^{\top}$ to ${(5, 1)}^{\top}$.
>
> Find $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$.
>
> > **TIP:**
> >
> > Solve ${(2, 3)}^{\top} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = {(5, 1)}^{\top}$ entry by entry.

> **NOTE:**
>
> *Solution 1*. By [Definition 1](#def-translation), $t_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}}\mathopen{}\left({(2, 3)}^{\top}\right)\mathclose{} = {(2, 3)}^{\top} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$. Matching this vector with ${(5, 1)}^{\top}$ entry by entry gives
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \begin{bmatrix}5 - 2 \\ 1 - 3\end{bmatrix} = \begin{bmatrix}3 \\ -2\end{bmatrix}.$$

> **NOTE:**
>
> **Definition 2 (Affine map, affine transformation, affine function)**  
>
> A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f: \mathbb{R}^p \to \mathbb{R}^m$ is an **affine map** (also called an **affine transformation** or **affine function**) if it is a matrix product followed by a translation ([Definition 1](#def-translation)) (a [composition](https://morrison-lab.github.io/mcs/functions.html#def-composition), with the matrix product as the [inner function](https://morrison-lab.github.io/mcs/functions.html#def-inner-function)): there are an $m \times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ and a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \in \mathbb{R}^m$ such that
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> &= t_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}}(\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \\
> &= \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \quad \text{for all } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p
> \end{aligned}
> \tag{1}$$

> **NOTE:**
>
> **Exercise 2 (Testing whether a rescale-and-shift is an affine map)** Rescaling a measurement and then shifting it, as when converting units with a different zero point, is the typical [affine map](#def-affine-map). Let $f: \mathbb{R}^2 \to \mathbb{R}^2$ be
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (2 x_1 + 1,\ x_2 - 3).$$
>
> Is $f$ an [affine map](#def-affine-map)?
>
> > **TIP:**
> >
> > Look for a $2 \times 2$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ and a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ with $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$.

> **NOTE:**
>
> *Solution 2*. Yes. Let
>
> $$\mathbf{A} = \begin{bmatrix}2 & 0 \\ 0 & 1\end{bmatrix},
> \qquad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \begin{bmatrix}1 \\ -3\end{bmatrix}.$$
>
> By [Definition 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult), $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {(2 x_1, x_2)}^{\top}$, so
>
> $$\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \begin{bmatrix}2 x_1 + 1 \\ x_2 - 3\end{bmatrix} = f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})$$
>
> for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2$. So $f$ is an [affine map](#def-affine-map).

# 2 Offset and slope

> **NOTE:**
>
> **Definition 3 (Offset of an affine map, intercept, bias)** In [Definition 2](#def-affine-map), the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ is called the **offset** of $f$, also called the **intercept** in statistics, or the **bias** in machine learning.

> **NOTE:**
>
> *Remark 2* (Real-valued affine maps). For a real-valued function ([Definition 8 in Vectors](linear-algebra-vectors.llms.md#def-real-vector-valued), $m = 1$), $\mathbf{A}$ is a single row, written $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top}$, and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ is a single number $b$, so an affine function is a linear function $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ ([Corollary 1 in Linear Maps](linear-algebra-linear-maps.llms.md#cor-linear-scalar)) plus an offset:
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b, \qquad \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \in \mathbb{R}^p, \quad b \in \mathbb{R} \tag{2}$$

> **NOTE:**
>
> **Example 2 (An affine function of two inputs)**  
>
> The [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f: \mathbb{R}^2 \to \mathbb{R}$ given by $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 1 + 2 x_1 - 3 x_2$ is a [real-valued](linear-algebra-vectors.llms.md#def-real-vector-valued) [affine map](#def-affine-map). In the form of [Equation 2](#eq-linear-scalar), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = {[2, -3]}^{\top}$ and $b = 1$. The steps of [Equation 3](#eq-affine-function-two-inputs) use the [definition of the dot product](linear-algebra-vectors.llms.md#def-dot-product) and the [commutativity of addition](https://morrison-lab.github.io/mds/algebra-sums.html#thm-sum-symmetric):
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b
> &= (2 x_1 + (-3) x_2) + 1
> && \text{(definition of dot product)}
> \\&= (2 x_1 - 3 x_2) + 1
> && \text{(adding a negative is subtracting)}
> \\&= 1 + (2 x_1 - 3 x_2)
> && \text{(addition is commutative)}
> \\&= f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> && \text{(definition of } f \text{)}
> \end{aligned}
> \tag{3}$$

> **NOTE:**
>
> **Definition 4 (Slope of an input)** The **slope** of [input](https://morrison-lab.github.io/mcs/functions.html#def-argument) $j$ in a [real-valued](linear-algebra-vectors.llms.md#def-real-vector-valued) [affine map](#def-affine-map) $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ ([Equation 2](#eq-linear-scalar)) is the [coefficient](linear-algebra-vectors.llms.md#def-lincom-coefficient) $w_j$ of that input: $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = b + w_1 x_1 + \cdots + \underbrace{w_j}_{\text{slope of input } j} x_j + \cdots + w_p x_p. \tag{4}$$
>
> With one input ($p = 1$), the slope of that input is the [slope](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-slope) of an [affine function of one variable](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-affine-function).

> **NOTE:**
>
> **Example 3 (Reading off the slopes)**  
>
> In the [affine function of two inputs](#exm-affine-function-two-inputs) $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 1 + 2 x_1 - 3 x_2$, the [slope](#def-slope-affine-map) of input 1 is $w_1 = 2$, and the slope of input 2 is $w_2 = -3$.

> **NOTE:**
>
> *Remark 3* (Reading an affine function’s intercept term and slopes). The [intercept term](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-intercept-term) $b$ of a [real-valued](linear-algebra-vectors.llms.md#def-real-vector-valued) [affine map](#def-affine-map) $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ reads as the [output](https://morrison-lab.github.io/mcs/functions.html#def-value) when every [input](https://morrison-lab.github.io/mcs/functions.html#def-argument) is zero, and each [slope](#def-slope-affine-map) $w_j$ reads as how much the output changes when input $j$ goes up by one and the others stay fixed. With one input, an [affine function](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-affine-function) is $$f(x) = b + w_1 x, \tag{5}$$ the [affine function of one variable](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-affine-function), and these readings are the [intercept term and slope of an affine function of one variable](https://morrison-lab.github.io/mds/algebra-polynomials.html#thm-affine-function-props).

> **NOTE:**
>
> **Exercise 3 (Reading off the offset of an affine map)** In a fitted model, the [offset](#def-affine-offset) is the part of the output that does not depend on the input. Let $f: \mathbb{R}^2 \to \mathbb{R}^2$ be the [affine map](#def-affine-map)
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (x_1 - x_2 + 4,\ 3 x_2 - 1).$$
>
> Find the [offset of](#def-affine-offset) $f$.
>
> > **TIP:**
> >
> > Write $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})$ as $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ as in [Definition 2](#def-affine-map).

> **NOTE:**
>
> *Solution 3*. $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \begin{bmatrix}1 & -1 \\ 0 & 3\end{bmatrix} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \begin{bmatrix}4 \\ -1\end{bmatrix},$$
>
> so the [offset of](#def-affine-offset) $f$ is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = {(4, -1)}^{\top}$. Each entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ is the term with no $x_j$ in the matching entry of $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})$.

# 3 Augmented vectors

> **NOTE:**
>
> **Definition 5 (Augmented vector)** The **augmented vector** of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$ is the vector ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}} \in \mathbb{R}^{p+1}$ formed by placing a $1$ above the entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$:
>
> $$\begin{aligned}
> {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}
> &= \begin{bmatrix}1 \\ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\end{bmatrix} \\
> &= {(1, x_1, \ldots, x_p)}^{\top}
> \end{aligned}$$

> **NOTE:**
>
> **Example 4 (An affine function as a dot product with an augmented vector)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {(2, 5)}^{\top}$, the augmented vector is ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}} = {(1, 2, 5)}^{\top}$. With $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = {(3, -1)}^{\top}$ and $b = 4$, the affine function $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ ([Equation 2](#eq-linear-scalar)) equals the dot product of ${(b, w_1, w_2)}^{\top} = {(4, 3, -1)}^{\top}$ with ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}$:
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b
> &= 3 \cdot 2 + (-1) \cdot 5 + 4 \\
> &= 5, \\
> {(4, 3, -1)}^{\top} \cdot {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}
> &= 4 \cdot 1 + 3 \cdot 2 + (-1) \cdot 5 \\
> &= 5
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 4 (Absorbing an offset into a dot product with the augmented vector)** The [augmented vector](#def-augmented-vector) lets software treat an [affine](#def-affine-map) score as a [dot product](linear-algebra-vectors.llms.md#def-dot-product), with the [offset](#def-affine-offset) as one more [weight](linear-algebra-vectors.llms.md#def-weight). Let $f: \mathbb{R}^2 \to \mathbb{R}$ be
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 2 x_1 - x_2 + 5.$$
>
> Find the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in \mathbb{R}^3$ with $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \cdot {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}$ for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2$.
>
> > **TIP:**
> >
> > Follow [Example 4](#exm-augmented-vector). The first entry of ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}$ is $1$.

> **NOTE:**
>
> *Solution 4*. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = {(5, 2, -1)}^{\top}$. Since ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}} = {(1, x_1, x_2)}^{\top}$ by [Definition 5](#def-augmented-vector),
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \cdot {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}} = 5 \cdot 1 + 2 x_1 + (-1) x_2 = f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}).$$
>
> The first entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ is the [offset](#def-affine-offset) $5$, and the other two are the numbers multiplying $x_1$ and $x_2$.

> **NOTE:**
>
> **Theorem 1 (An affine function is a dot product with the augmented vector)** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \in \mathbb{R}^p$ and $b \in \mathbb{R}$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = {(b, w_1, \ldots, w_p)}^{\top} \in \mathbb{R}^{p+1}$. Then for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$, the [affine function](#def-affine-map) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ ([Equation 2](#eq-linear-scalar)) is the [dot product](linear-algebra-vectors.llms.md#def-dot-product) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ with the [augmented vector](#def-augmented-vector) ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}$:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \cdot {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b.
> \tag{6}$$

> **NOTE:**
>
> *Proof*. By [Definition 5](#def-augmented-vector), ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}} = {(1, x_1, \ldots, x_p)}^{\top}$. Index the entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ and ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}$ from $0$, so that $v_0 = b$ and the zeroth entry of ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}$ is $1$.
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \cdot {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}
> &= b \cdot 1 + \sum_{i=1}^{p} w_i x_i
> && \text{(definition of the dot product)} \\
> &= b + \sum_{i=1}^{p} w_i x_i
> && \text{($b \cdot 1 = b$)} \\
> &= b + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(definition of the dot product)} \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b
> && \text{(addition is commutative)}
> \end{aligned}
> \tag{7}$$

> **NOTE:**
>
> **Example 5 (One input)**  
>
> With one [input](https://morrison-lab.github.io/mcs/functions.html#def-argument) ($p = 1$), the [affine function of one variable](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-affine-function) $f(x) = 7 - 2x$ has $w_1 = -2$ and $b = 7$, so [Theorem 1](#thm-augmented-vector-affine) writes it with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = {(7, -2)}^{\top}$ and ${x}^{\mathrm{aug}} = {(1, x)}^{\top}$. At $x = 3$:
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \cdot {x}^{\mathrm{aug}}
> &= 7 \cdot 1 + (-2) \cdot 3 \\
> &= 1, \\
> f(3)
> &= 7 - 2 \cdot 3 \\
> &= 1.
> \end{aligned}
> \tag{8}$$

> **NOTE:**
>
> **Exercise 5 (Putting the 1 at the wrong end)** Software that uses [Theorem 1](#thm-augmented-vector-affine) has to put the $1$ of the [augmented vector](#def-augmented-vector) in the same position as the [offset](#def-affine-offset) $b$ in $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \in \mathbb{R}^p$ and $b \in \mathbb{R}$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = {(b, w_1, \ldots, w_p)}^{\top}$, as in [Theorem 1](#thm-augmented-vector-affine). Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {(x_1, \ldots, x_p)}^{\top}$ be the [input](https://morrison-lab.github.io/mcs/functions.html#def-argument). Suppose the $1$ is put at the end of the input vector instead, giving $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = {(x_1, \ldots, x_p, 1)}^{\top} \in \mathbb{R}^{p+1}$.
>
> Compute $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$.

> **NOTE:**
>
> *Solution 5*. By the [definition of the dot product](linear-algebra-vectors.llms.md#def-dot-product), each entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ multiplies the entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ in the same position:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = b x_1 + w_1 x_2 + \cdots + w_{p-1} x_p + w_p.
> \tag{9}$$
>
> The [offset](#def-affine-offset) $b$ now multiplies $x_1$, each $w_i$ multiplies the next [input](https://morrison-lab.github.io/mcs/functions.html#def-argument), and $w_p$ multiplies the $1$.

> **NOTE:**
>
> **Exercise 6 (The wrong end for a two-input function)** Let $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 2 x_1 - x_2 + 5$ be the [function](https://morrison-lab.github.io/mcs/functions.html#def-function) of [Exercise 4](#exr-augmented-vector-practice), and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ be as in [Exercise 5](#exr-augmented-vector-misaligned).
>
> Compare the value of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {(1, 0)}^{\top}$ with $f({(1, 0)}^{\top})$.

> **NOTE:**
>
> *Solution 6*. [Solution 4](#sol-augmented-vector-practice) gives $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = {(5, 2, -1)}^{\top}$. At $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= {(1, 0)}^{\top}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} = {(1, 0, 1)}^{\top}$, so
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}
> &= 5 \cdot 1 + 2 \cdot 0 + (-1) \cdot 1 \\
> &= 4, \\
> f({(1, 0)}^{\top})
> &= 2 \cdot 1 - 0 + 5 \\
> &= 7.
> \end{aligned}
> \tag{10}$$
>
> The two vectors still have $p + 1$ entries each, so the [dot product](linear-algebra-vectors.llms.md#def-dot-product) is defined. No software reports an error. The result is simply the wrong [function](https://morrison-lab.github.io/mcs/functions.html#def-function).

# 4 Affine maps that are linear

> **NOTE:**
>
> **Theorem 2 (An affine map sends zero to its offset)** An [affine map](#def-affine-map) $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ sends the [zero vector](linear-algebra-vectors.llms.md#def-zero-vector) to its [offset](#def-affine-offset) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$:
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}.
> \tag{11}$$

> **NOTE:**
>
> *Proof*. First, $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$: for each $i$,
>
> $$\begin{aligned}
> (\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})_i
> &= \sum_{j=1}^pa_{ij} \cdot 0
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~4 in Matrix Multiplication}}\text{)}
> \\&= \sum_{j=1}^p0
> && \text{(any number times } 0 \text{ is } 0 \text{)}
> \\&= 0
> && \text{(a sum of zeros is } 0 \text{)}
> \end{aligned}$$
>
> Then
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})
> &= \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}
> && \text{(}\href{#def-affine-map}{\text{Definition~2}}\text{)}
> \\&= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}
> && (\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})
> \\&= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}
> && \text{(adding } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\text{ changes no entry; }\href{linear-algebra-vectors.html#def-vector-addition}{\text{Definition~11 in Vectors}}\text{)}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 7 (Recovering a column of an affine map’s matrix from two values)** [Theorem 2](#thm-affine-map-zero) says that the value of an [affine map](#def-affine-map) at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is its [offset](#def-affine-offset), so subtracting that value isolates the [matrix](linear-algebra-matrices.llms.md#def-matrix) part. Let $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ be an affine map from $\mathbb{R}^2$ to $\mathbb{R}^2$ with
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = \begin{bmatrix}1 \\ 2\end{bmatrix},
> \qquad
> f\mathopen{}\left(\begin{bmatrix}1 \\ 0\end{bmatrix}\right)\mathclose{} = \begin{bmatrix}4 \\ 2\end{bmatrix}.$$
>
> Find the first [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{A}$.
>
> > **TIP:**
> >
> > $\mathbf{A} \begin{bmatrix}1 \\ 0\end{bmatrix}$ is the first [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{A}$.

> **NOTE:**
>
> *Solution 7*. By [Theorem 2](#thm-affine-map-zero), $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = {(1, 2)}^{\top}$. So
>
> $$\begin{aligned}
> \mathbf{A} \begin{bmatrix}1 \\ 0\end{bmatrix}
> &= f\mathopen{}\left(\begin{bmatrix}1 \\ 0\end{bmatrix}\right)\mathclose{} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}
> && \text{(}\href{#def-affine-map}{\text{Definition~2}}\text{)}
> \\&= \begin{bmatrix}4 - 1 \\ 2 - 2\end{bmatrix}
> && \text{(the given values)}
> \\&= \begin{bmatrix}3 \\ 0\end{bmatrix}.
> \end{aligned}$$
>
> By [Definition 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult), $\mathbf{A} {(1, 0)}^{\top}$ is the first [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{A}$, which is therefore ${(3, 0)}^{\top}$.

> **NOTE:**
>
> **Theorem 3 (An affine map is linear exactly when its offset is zero)** An [affine map](#def-affine-map) $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ is [linear](linear-algebra-linear-maps.llms.md#def-linear-map) [if and only if](https://morrison-lab.github.io/mcs/proof-writing.html#def-iff) its [offset](#def-affine-offset) is zero:
>
> $$f \text{ is linear} \iff \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}.
> \tag{12}$$

> **NOTE:**
>
> *Proof*. If $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, then
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\\
> &= \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}},
> \end{aligned}$$
>
> which is linear by [Theorem 3 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-matrix-map-linear). Conversely, if $f$ is linear, then $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ by [Theorem 2 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-linear-map-zero), and $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ by [Theorem 2](#thm-affine-map-zero), so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.

> **NOTE:**
>
> **Example 6 (Two affine maps with the same matrix)** Let $\mathbf{A} = \begin{bmatrix}2 & 0 \\ 1 & 1\end{bmatrix}$, the matrix of the linear map in [Example 10 in Linear Maps](linear-algebra-linear-maps.llms.md#exm-linear-map). $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ has offset $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, so it is linear. $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \begin{bmatrix}1 \\ 0\end{bmatrix}$ has offset $\begin{bmatrix}1 \\ 0\end{bmatrix} \neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, so by [Theorem 3](#thm-affine-linear-iff) it is not linear: indeed $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = \begin{bmatrix}1 \\ 0\end{bmatrix}$, not $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.

> **NOTE:**
>
> **Exercise 8 (Choosing a constant that makes an affine map linear)** By [Theorem 3](#thm-affine-linear-iff), an [affine map](#def-affine-map) is a [linear map](linear-algebra-linear-maps.llms.md#def-linear-map) exactly when its [offset](#def-affine-offset) is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. For $c \in \mathbb{R}$, let $f: \mathbb{R}^2 \to \mathbb{R}^2$ be
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (x_1 - x_2 + c - 2,\ 3 x_1 + c^2 - 4).$$
>
> For which values of $c$ is $f$ linear?
>
> > **TIP:**
> >
> > Find the [offset of](#def-affine-offset) $f$ as a function of $c$.

> **NOTE:**
>
> *Solution 8*. Only for $c = 2$. The map is
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \begin{bmatrix}1 & -1 \\ 3 & 0\end{bmatrix} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \begin{bmatrix}c - 2 \\ c^2 - 4\end{bmatrix},$$
>
> so its [offset](#def-affine-offset) is ${(c - 2,\ c^2 - 4)}^{\top}$. By [Theorem 3](#thm-affine-linear-iff), $f$ is linear exactly when both entries are $0$. The first entry is $0$ only for $c = 2$, and then the second entry is $2^2 - 4 = 0$ too.

> **NOTE:**
>
> **Corollary 1 (Every linear map is affine)** Every [linear map](linear-algebra-linear-maps.llms.md#def-linear-map) $f : \mathbb{R}^p \to \mathbb{R}^m$ is an [affine map](#def-affine-map) with [offset](#def-affine-offset) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. With $\mathbf{A}$ the [matrix of](linear-algebra-linear-maps.llms.md#def-matrix-of-linear-map) $f$,
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}
> \quad \text{for all } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p.
> \tag{13}$$

> **NOTE:**
>
> *Proof*. If $f$ is linear, [Theorem 5 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-linear-map-matrix) gives a matrix $\mathbf{A}$ with
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\\
> &= \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}},
> \end{aligned}$$
>
> which is an [affine map](#def-affine-map) with [offset](#def-affine-offset) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.

> **NOTE:**
>
> **Exercise 9 (Testing whether a linear score is an affine map)** Some results hold only for [affine maps](#def-affine-map), so it helps to check whether a given score qualifies. Let $f: \mathbb{R}^2 \to \mathbb{R}$ be $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = x_1 - 4 x_2$, a [linear map](linear-algebra-linear-maps.llms.md#def-linear-map).
>
> Is $f$ an [affine map](#def-affine-map)?
>
> > **TIP:**
> >
> > Use [Corollary 1](#cor-linear-is-affine).

> **NOTE:**
>
> *Solution 9*. Yes. By [Corollary 1](#cor-linear-is-affine), every [linear map](linear-algebra-linear-maps.llms.md#def-linear-map) is an [affine map](#def-affine-map) with [offset](#def-affine-offset) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Here
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \begin{bmatrix}1 & -4\end{bmatrix} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ 0,$$
>
> with the $1 \times 2$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\begin{bmatrix}1 & -4\end{bmatrix}$ and offset $0$.

> **NOTE:**
>
> **Theorem 4 (An affine map determines its matrix and offset)** If an [affine map](#def-affine-map) $f$ satisfies $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ and $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}'\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}'$ [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$, then the two [formulas](https://morrison-lab.github.io/mcs/expressions-algorithms.html#def-closed-form-expression) have the same [matrix](linear-algebra-matrices.llms.md#def-matrix) and the same [offset](#def-affine-offset):
>
> $$\mathbf{A}' = \mathbf{A}
> \quad \text{and} \quad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}' = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}.
> \tag{14}$$

> **NOTE:**
>
> *Proof*. By [Theorem 2](#thm-affine-map-zero), applied to each formula,
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} &= f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}'.
> \end{aligned}$$
>
> Then
>
> $$\begin{aligned}
> \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}&= f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}} \\
> &= \mathbf{A}'\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> \end{aligned}$$
>
> for all $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, so $\mathbf{A}$ and $\mathbf{A}'$ are both matrices ([Definition 9 in Linear Maps](linear-algebra-linear-maps.llms.md#def-matrix-of-linear-map)) of the linear map $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\mapsto f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$ (linear by [Theorem 3 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-matrix-map-linear)), and the uniqueness in [Theorem 5 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-linear-map-matrix) gives $\mathbf{A}' = \mathbf{A}$.

> **NOTE:**
>
> **Exercise 10 (Matching the offsets of two formulas for one affine map)** [Theorem 4](#thm-affine-map-unique) says that an [affine map](#def-affine-map) has only one [matrix](linear-algebra-matrices.llms.md#def-matrix) and one [offset](#def-affine-offset), so two ways of writing the same map must agree term by term. For $c \in \mathbb{R}$, suppose that
>
> $$\begin{bmatrix}1 & 0 \\ 2 & 1\end{bmatrix} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \begin{bmatrix}3 \\ 1\end{bmatrix}
> = \begin{bmatrix}1 & 0 \\ 2 & 1\end{bmatrix} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \begin{bmatrix}c \\ 1\end{bmatrix}
> \quad \text{for every } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2.$$
>
> Find $c$.
>
> > **TIP:**
> >
> > Compare the [offsets](#def-affine-offset) of the two sides.

> **NOTE:**
>
> *Solution 10*. $c = 3$. Both sides describe the same [affine map](#def-affine-map). By [Theorem 4](#thm-affine-map-unique), the two sides have the same [offset](#def-affine-offset), so ${(3, 1)}^{\top} = {(c, 1)}^{\top}$ and $c = 3$. Setting $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ gives the same answer directly.

> **NOTE:**
>
> *Remark 4* (“Linear” in this site, and in machine learning and statistics). This site uses “linear” only in the sense of [Definition 7 in Linear Maps](linear-algebra-linear-maps.llms.md#def-linear-map), so by [Theorem 3](#thm-affine-linear-iff) a function with a nonzero offset is affine but not linear. For functions of one variable, this is the same split as [affine](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-affine-function) $a x + b$ versus [linear](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-linear-function) $a x$ on the algebra page. (The algebra page writes these as $m x + b$ and $m x$; here $m$ already names the number of outputs.)
>
> Machine learning and statistics often call any function of the form [Equation 2](#eq-linear-scalar) “linear”, as in a *linear model* in statistics or a *linear layer* in a neural network, and call the offset $b$ the bias (machine learning) or the intercept (statistics), as [Definition 2](#def-affine-map) notes. A model with an intercept is affine in $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ but linear in its coefficients $(b, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}})$, and that is the sense of “linear” in “linear model”: it stays linear in the coefficients even when the inputs are transformed: $w_1 x + w_2 x^2 + b$ is not affine in $x$, but it is linear in $(b, w_1, w_2)$. Separately, the affine function $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ is a linear function of the augmented vector ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\mathrm{aug}}$ ([Definition 5](#def-augmented-vector)), with $b$ as the coefficient on its first entry.

> **TIP:**
>
> - Zhou [\[2\]](#ref-zhou2024matrix), sections 6 (“Linear functions and operators”; see [Definition 8 in Linear Maps](linear-algebra-linear-maps.llms.md#def-linear-operator)) and 7 (“Affine functions”), proves that every linear function is a matrix-vector product by the same route as [Theorem 5 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-linear-map-matrix), and that every affine function has the form $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$. It defines “affine” differently, by $f(\alpha\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \beta\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \alpha f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) + \beta f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$ whenever $\alpha+ \beta= 1$, and shows that this condition holds exactly for the maps $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{b}}\vphantom{b}}$, so the two definitions agree.
> - Boyd and Vandenberghe [\[3\]](#ref-boyd2018vmls), chapter 2 (“Linear functions”), covers the vector-to-number case: linear functions as inner products, affine functions, the [first-order Taylor approximation](https://morrison-lab.github.io/mds/calculus-derivatives.html#def-linear-approximation) as an affine function, and the regression model. Section 8.1 (“Linear and affine functions”) covers the vector-to-vector case. A free PDF is on the book’s website.

# 5 Hyperplanes

> **NOTE:**
>
> **Definition 6 (Hyperplane)** A **[hyperplane](https://en.wikipedia.org/wiki/Hyperplane)** in $\mathbb{R}^{p}$ is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^{p}$ satisfying
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}= 0 \tag{15}$$
>
> for some [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}\in \mathbb{R}^{p} \setminus \{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\}$ and number $\beta_{0}\in \mathbb{R}$ [\[4\]](#ref-wikipedia_hyperplane). The number $\beta_{0}$ is the [offset of](#def-affine-offset) the hyperplane.

> **NOTE:**
>
> **Definition 7 (Normal vector of a hyperplane)** A **normal vector** of a [hyperplane](#def-hyperplane) $\mathcal{H}$ in $\mathbb{R}^{p}$ is a [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\in \mathbb{R}^{p} \setminus \{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\}$ that is [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to the difference of every two [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) of $\mathcal{H}$ [\[5\]](#ref-wikipedia_normal_geometry):
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\perp {\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}} \quad \text{for all } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathcal{H}. \tag{16}$$

> **NOTE:**
>
> **Theorem 5 (A hyperplane’s coefficient vector is a normal vector of the hyperplane)** Let $\mathcal{H}$ be the [hyperplane](#def-hyperplane) of [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^{p}$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}= 0$ ([Equation 15](#eq-hyperplane)). Then $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ is a [normal vector of](#def-normal-vector) $\mathcal{H}$: $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ is nonzero, and
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}\perp {\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}} \quad \text{for all } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathcal{H}. \tag{17}$$

> **NOTE:**
>
> *Proof*. [Definition 6](#def-hyperplane) requires $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ to be nonzero. Take any two [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ of $\mathcal{H}$. Each satisfies [Equation 15](#eq-hyperplane), so
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot {\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right)\mathclose{}}
> &= \sum_{j=1}^p\beta_{j} {\mathopen{}\left(x_j - y_j\right)\mathclose{}}
> && \text{(}\href{linear-algebra-vectors.html#def-dot-product}{\text{Definition~12 in Vectors}}\text{, with } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ (-1) \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\text{, }\href{linear-algebra-vectors.html#def-vector-addition}{\text{Definition~11 in Vectors}}\text{, }\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{)}
> \\
> &= \sum_{j=1}^p\mathopen{}\left(\beta_{j} x_j - \beta_{j} y_j\right)\mathclose{}
> && \text{(distribute each } \beta_{j} \text{)}
> \\
> &= \sum_{j=1}^p\beta_{j} x_j - \sum_{j=1}^p\beta_{j} y_j
> && \text{(split the finite sum)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-vectors.html#def-dot-product}{\text{Definition~12 in Vectors}}\text{)}
> \\
> &= (-\beta_{0}) - (-\beta_{0})
> && \text{(both points satisfy }\href{#eq-hyperplane}{\text{Equation~15}}\text{)}
> \\
> &= 0.
> && \text{(arithmetic)}
> \end{aligned}
> \tag{18}$$
>
> So $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ is [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to the difference of any two points of $\mathcal{H}$. Being nonzero as well, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ meets [Definition 7](#def-normal-vector).

> **NOTE:**
>
> **Example 7 (A line in** $\mathbb{R}^2$, its normal vector, and why $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ must be nonzero)  
>
> - With $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}= (1, 1)$ and $\beta_{0}= -1$, the [hyperplane](#def-hyperplane) in $\mathbb{R}^2$ is the line $x_1 + x_2 - 1 = 0$. The [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) $(1, 0)$ is on it, since $1 + 0 - 1 = 0$; the point $(1, 1)$ is not, since $1 + 1 - 1 = 1 > 0$, so it lies in the [half-space](linear-algebra-affine-subspaces.llms.md#def-half-space) (a [set](https://morrison-lab.github.io/mcs/sets.html#def-set) defined later, on that page) where $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}> 0$.
>
> - The points $(1, 0)$ and $(0, 1)$ are both on the line, and their difference is $(1, 0) - (0, 1) = (1, -1)$. Then
>
>   $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot (1, -1) &= 1 - 1 \\
>   &= 0,
>   \end{aligned}
>   \tag{19}$$
>
>   so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}= (1, 1)$ is [orthogonal](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors) to that difference, as a [normal vector](#def-normal-vector) must be. [Theorem 5](#thm-hyperplane-coefficients-normal) shows the same holds for every two points of the line.
>
> - With $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, the equation reads $\beta_{0}= 0$: if $\beta_{0}\ne 0$, no point satisfies it, and if $\beta_{0}= 0$, every point does, so the set is empty or all of $\mathbb{R}^2$, not a line. That degenerate case is why [Definition 6](#def-hyperplane) requires $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}\ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.
>
> [Figure 1](#fig-hyperplane-line) draws the line of the first bullet and its normal vector.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > hp_line_hp <- tibble::tribble(
> >   ~x1, ~x2,
> >   -0.5, 1.5,
> >   2, -1
> > )
> > hp_points_hp <- tibble::tribble(
> >   ~x1, ~x2, ~label,
> >   1, 0, "(1, 0)",
> >   1, 1, "(1, 1)"
> > )
> > hp_normal_hp <- tibble::tibble(x = 0.5, y = 0.5, xend = 1.5, yend = 1.5)
> > hp_head_hp <- grid::unit(0.15, "inches")
> > hp_arrow_hp <- grid::arrow(length = hp_head_hp)
> > hp_aes_hp <- ggplot2::aes(x = x1, y = x2)
> > hp_label_aes_hp <- ggplot2::aes(label = label)
> > hp_seg_aes_hp <- ggplot2::aes(x = x, y = y, xend = xend, yend = yend)
> > hp_line_hp |>
> >   ggplot2::ggplot() +
> >   hp_aes_hp +
> >   ggplot2::geom_line(colour = "#0072B2") +
> >   ggplot2::geom_segment(
> >     hp_seg_aes_hp,
> >     data = hp_normal_hp,
> >     colour = "#D55E00",
> >     arrow = hp_arrow_hp
> >   ) +
> >   ggplot2::geom_point(data = hp_points_hp, size = 2) +
> >   ggplot2::geom_text(
> >     hp_label_aes_hp,
> >     data = hp_points_hp,
> >     nudge_x = 0.25
> >   ) +
> >   ggplot2::coord_fixed()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > fig, ax = plt.subplots(figsize=(4, 3.5), layout="constrained")
> > ax.plot([-0.5, 2], [1.5, -1], color="#0072B2")
> > ax.annotate("", xy=(1.5, 1.5), xytext=(0.5, 0.5),
> >             arrowprops={"arrowstyle": "->", "color": "#D55E00"})
> > ax.plot([1, 1], [0, 1], "ko")
> > ax.annotate("(1, 0)", xy=(1, 0), xytext=(1.1, 0))
> > ax.annotate("(1, 1)", xy=(1, 1), xytext=(1.1, 1))
> > ax.set_aspect("equal")
> > ax.set_xlabel("x1")
> > ax.set_ylabel("x2")
> > plt.show();
> > ```
> >
> > ## R
> >
> > [![The line x1 + x2 - 1 = 0 in the plane, drawn in blue for x1 from -0.5 to 2. The point (1, 0) lies on the line. The point (1, 1) lies above and to the right of it. A vermilion arrow from (0.5, 0.5), a point on the line, to (1.5, 1.5) shows the normal vector (1, 1), at a right angle to the line and pointing toward (1, 1).](linear-algebra-affine-maps_files/figure-html/hyperplane-line-fig-r-1.png)](linear-algebra-affine-maps_files/figure-html/hyperplane-line-fig-r-1.png "Figure 1: The hyperplane \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}= 0 in Example 7, with \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}= (1, 1) and \beta_{0}= -1, is the blue line. The normal vector \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} (vermilion arrow) is at a right angle to the line, a term defined later, on the angles page. The arrow aims at the side that holds (1, 1).")
> >
> > ## Python
> >
> > [![The line x1 + x2 - 1 = 0 in the plane, drawn in blue for x1 from -0.5 to 2. The point (1, 0) lies on the line. The point (1, 1) lies above and to the right of it. A vermilion arrow from (0.5, 0.5), a point on the line, to (1.5, 1.5) shows the normal vector (1, 1), at a right angle to the line and pointing toward (1, 1).](linear-algebra-affine-maps_files/figure-html/hyperplane-line-fig-python-1.png)](linear-algebra-affine-maps_files/figure-html/hyperplane-line-fig-python-1.png "Figure 1: The hyperplane \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}= 0 in Example 7, with \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}= (1, 1) and \beta_{0}= -1, is the blue line. The normal vector \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} (vermilion arrow) is at a right angle to the line, a term defined later, on the angles page. The arrow aims at the side that holds (1, 1).")
> >
> > Figure 1: The [hyperplane](#def-hyperplane) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}= 0$ in [Example 7](#exm-hyperplane), with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}= (1, 1)$ and $\beta_{0}= -1$, is the blue line. The [normal vector](#def-normal-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ (vermilion arrow) is at a right [angle](linear-algebra-angles.llms.md#def-angle) to the line, a term defined later, on the angles page. The arrow aims at the side that holds $(1, 1)$.

> **NOTE:**
>
> **Exercise 11 (Testing whether a vertical line is a hyperplane)** A vertical line in $\mathbb{R}^2$ is parallel to the $x_2$-axis. It cannot be written as $x_2 = m x_1 + k$ for any numbers $m$ and $k$. Let $L$ be the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of points $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2$ with $x_1 = 3$.
>
> Is $L$ a [hyperplane](#def-hyperplane) in $\mathbb{R}^2$?
>
> > **TIP:**
> >
> > Look for $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ and $b$ in [Definition 6](#def-hyperplane).

> **NOTE:**
>
> *Solution 11*. Yes. Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = {(1, 0)}^{\top} \ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ and $b = -3$. Then
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b = x_1 - 3,$$
>
> which is $0$ exactly when $x_1 = 3$. So $L$ is the [hyperplane](#def-hyperplane) with these $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ and $b$.

> **NOTE:**
>
> **Exercise 12 (Finding a normal vector of a plane in** $\mathbb{R}^3$) In $\mathbb{R}^3$ a [hyperplane](#def-hyperplane) is a plane, and a [normal vector](#def-normal-vector) points straight out of it. Let $H$ be the hyperplane of points $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^3$ with
>
> $$2 x_1 - x_2 + 4 x_3 = 7.$$
>
> Find a [normal vector of](#def-normal-vector) $H$.
>
> > **TIP:**
> >
> > Rewrite the equation in the form of [Definition 6](#def-hyperplane).

> **NOTE:**
>
> *Solution 12*. Subtracting $7$ from both sides gives
>
> $$2 x_1 - x_2 + 4 x_3 - 7 = 0,$$
>
> which is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b = 0$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = {(2, -1, 4)}^{\top}$ and $b = -7$. So ${(2, -1, 4)}^{\top}$ is a [normal vector of this hyperplane](#def-normal-vector), by [Theorem 5](#thm-hyperplane-coefficients-normal). Any nonzero multiple of it is one too, since multiplying the equation by a nonzero number leaves $H$ unchanged.

Move the sliders in [Figure 2](#fig-tilt-a-plane): the [weights](linear-algebra-vectors.llms.md#def-weight) $w_1$ and $w_2$ tilt the plane, and the [offset](linear-algebra-affine-maps.llms.md#def-affine-offset) $b$ moves it up or down.

> **NOTE:**
>
> Show code
>
> ``` js
> viewof planeW1 = Inputs.range([-1.5, 1.5], {value: 1, step: 0.1, label: "w1"})
> viewof planeW2 = Inputs.range([-1.5, 1.5], {value: 0.5, step: 0.1, label: "w2"})
> viewof planeB = Inputs.range([-2, 2], {value: 0, step: 0.1, label: "b"})
> viewof planeTurn = Inputs.range([0, 360], {value: 30, step: 5, label: "turn the view"})
> ```
>
> Show code
>
> ``` js
> {
>   const sign = (v) => (v < 0 ? "\u2212" : "+");
>   const fmt = (v) => Math.abs(v).toFixed(1);
>   return md`f(x1, x2) = ${planeW1.toFixed(1)} x1 ${sign(planeW2)} ${fmt(planeW2)} x2 ${sign(planeB)} ${fmt(planeB)}.
> The orange slice, along x1 with x2 = 0, rises ${planeW1.toFixed(1)} for each unit of x1;
> the green slice, along x2, rises ${planeW2.toFixed(1)} for each unit of x2.
> Both slices cross the vertical axis at height b = ${planeB.toFixed(1)}.`;
> }
> ```
>
> Show code
>
> ``` js
> // The graph z = f(x1, x2) over the square [-2, 2] x [-2, 2], drawn in 3-D:
> // turn the square about the vertical axis, then look down on it from 30 degrees.
> planeView = {
>   const f = (x1, x2) => planeW1 * x1 + planeW2 * x2 + planeB;
>   const w = 340, h = 300, s = 38, sz = 16, elev = 30 * Math.PI / 180;
>   const turn = planeTurn * Math.PI / 180;
>   const at = (x1, x2, z) => {
>     const u = x1 * Math.cos(turn) - x2 * Math.sin(turn);
>     const v = x1 * Math.sin(turn) + x2 * Math.cos(turn);
>     return [w / 2 + s * u, h / 2 - s * Math.sin(elev) * v - sz * Math.cos(elev) * z];
>   };
>   const path = (pts) => d3.line()(pts.map(([a, b, z]) => at(a, b, z)));
>   const svg = d3.create("svg").attr("width", w).attr("height", h)
>     .attr("role", "img")
>     .attr("aria-label", "A tilted plane drawn in three dimensions over a square of inputs, " +
>       "with its two slices through the origin highlighted, " +
>       "and a vertical marker at the origin showing the height b.");
>   const ticks = d3.range(-2, 2.01, 0.5);
>   const corners = [[-2, -2], [2, -2], [2, 2], [-2, 2], [-2, -2]];
>   // the floor, z = 0, and the three axes
>   svg.append("path").attr("d", path(corners.map(([a, b]) => [a, b, 0])))
>     .attr("fill", "#eee").attr("stroke", "#bbb");
>   const axis = (p, q, name) => {
>     svg.append("path").attr("d", path([p, q])).attr("stroke", "#888");
>     const [tx, ty] = at(...q);
>     svg.append("text").attr("x", tx + 4).attr("y", ty).attr("font-size", 13).text(name);
>   };
>   axis([0, 0, 0], [2.6, 0, 0], "x1");
>   axis([0, 0, 0], [0, 2.6, 0], "x2");
>   axis([0, 0, -8], [0, 0, 8], "f");
>   // the plane itself, as a mesh of lines along each input
>   svg.append("path").attr("d", path(corners.map(([a, b]) => [a, b, f(a, b)])))
>     .attr("fill", "#1f77b4").attr("fill-opacity", 0.18).attr("stroke", "#1f77b4");
>   for (const t of ticks) {
>     svg.append("path").attr("d", path([[t, -2, f(t, -2)], [t, 2, f(t, 2)]]))
>       .attr("stroke", "#1f77b4").attr("stroke-opacity", 0.35).attr("fill", "none");
>     svg.append("path").attr("d", path([[-2, t, f(-2, t)], [2, t, f(2, t)]]))
>       .attr("stroke", "#1f77b4").attr("stroke-opacity", 0.35).attr("fill", "none");
>   }
>   // the slice along x1 (x2 = 0) has slope w1; the slice along x2 has slope w2
>   svg.append("path").attr("d", path([[-2, 0, f(-2, 0)], [2, 0, f(2, 0)]]))
>     .attr("stroke", "#ff7f0e").attr("stroke-width", 3);
>   svg.append("path").attr("d", path([[0, -2, f(0, -2)], [0, 2, f(0, 2)]]))
>     .attr("stroke", "#2ca02c").attr("stroke-width", 3);
>   const [ox, oy] = at(0, 0, planeB);
>   svg.append("circle").attr("cx", ox).attr("cy", oy).attr("r", 4).attr("fill", "#222");
>   svg.append("text").attr("x", ox + 6).attr("y", oy - 6).attr("font-size", 13).text("b");
>   return svg.node();
> }
> ```
>
> Show code
>
> ``` js
> Plot.plot({
>   ariaLabel: 'Contour map of the same plane seen from directly above, ' +
>     'with x1 across and x2 up, ' +
>     'shaded by the value of f, ' +
>     'with straight level lines one unit of f apart.',
>   width: 300, height: 300, marginLeft: 40,
>   x: {domain: [-2, 2], label: "x1"},
>   y: {domain: [-2, 2], label: "x2"},
>   color: {type: "diverging", scheme: "RdBu", domain: [-8, 8], legend: true, label: "f(x1, x2)"},
>   marks: [
>     Plot.contour({
>       x1: -2, y1: -2, x2: 2, y2: 2,
>       fill: (x1, x2) => planeW1 * x1 + planeW2 * x2 + planeB,
>       thresholds: d3.range(-8, 8.01, 1), stroke: "#333", strokeOpacity: 0.5
>     }),
>     Plot.ruleY([0], {stroke: "#ff7f0e", strokeWidth: 3}),
>     Plot.ruleX([0], {stroke: "#2ca02c", strokeWidth: 3})
>   ]
> })
> ```
>
> Figure 2: The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f(x_1, x_2) = w_1 x_1 + w_2 x_2 + b$, drawn as a surface in $\mathbb{R}^3$ and as seen from above.

# 6 Practice

> **NOTE:**
>
> **Exercise 13 (Write a rule in matrix form)** A clinic scores a patient’s risk from three measurements.
>
> | symbol | meaning                 | units    |
> |--------|-------------------------|----------|
> | $x_1$  | age                     | years    |
> | $x_2$  | systolic blood pressure | mmHg     |
> | $x_3$  | body mass index         | kg/m$^2$ |
>
> The rule in use is
>
> $$\text{score} = 0.4\,x_1 + 0.2\,x_2 + 1.5\,x_3 - 30$$
>
> Write this rule in the form of [Equation 2](#eq-linear-scalar), naming $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$, $b$ and $p$ explicitly.

> **NOTE:**
>
> *Solution 13*. Read the [coefficients](linear-algebra-vectors.llms.md#def-lincom-coefficient) straight off the rule. There are three inputs, so $p = 3$:
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = \begin{bmatrix} 0.4 \\ 0.2 \\ 1.5 \end{bmatrix},
> \qquad b = -30$$
>
> and the rule is $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ b$.

> **NOTE:**
>
> **Exercise 14 (Score a patient)** Give the score from the rule in [Exercise 13](#exr-write-in-matrix-form) for a patient aged $50$ with blood pressure $130$ and BMI $28$.

> **NOTE:**
>
> *Solution 14*. For the patient,
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix} 50 \\ 130 \\ 28 \end{bmatrix}$$
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= (0.4)(50) + (0.2)(130) + (1.5)(28) \\
> &= 20 + 26 + 42 \\
> &= 88
> \end{aligned}$$
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> &= 88 - 30 \\
> &= 58
> \end{aligned}$$
>
> Two things are worth noticing. The [coefficients](linear-algebra-vectors.llms.md#def-lincom-coefficient) are not comparable as they stand. The [weight](linear-algebra-vectors.llms.md#def-weight) on BMI, $1.5$, is $7.5$ times the weight on blood pressure, $0.2$, but the contribution of BMI, $42$, is less than twice the contribution of blood pressure, $26$, because the BMI [value](https://morrison-lab.github.io/mcs/functions.html#def-value), $28$, is much smaller than the blood pressure value, $130$. So the weight on a feature says nothing on its own about how much that feature contributes to the score. And $b = -30$ changes the score: without it, the score would be $88$ instead of $58$.

> **NOTE:**
>
> **Exercise 15 (Which of these are affine in** $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$?) Each of the five expressions is a function of the weights $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \in \mathbb{R}^p$, with the data $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $y$ held fixed. Say which ones are [affine](#def-affine-map), that is, have the form [Equation 2](#eq-linear-scalar) — an [inner product](linear-algebra-inner-products.llms.md#def-inner-product) plus an [offset](#def-affine-offset) — and which of the affine ones are also [linear](linear-algebra-linear-maps.llms.md#def-linear-map).
>
> 1.  $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$
> 2.  $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- y$
> 3.  $(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- y)^2$
> 4.  $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\right\rVert\mathclose{}_2^2$
> 5.  $w_1 x_1 + 3$

> **NOTE:**
>
> *Solution 15*.
>
> 1.  **Affine, and linear.** It is [Equation 2](#eq-linear-scalar) with $b = 0$, which is a linear map by [Theorem 3 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-matrix-map-linear): the matrix ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}$ times $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$.
> 2.  **Affine.** Still an inner product plus an offset; here the offset is $b = -y$, which is a constant because $y$ is held fixed. It is linear only when $y = 0$: otherwise $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ gives $-y \ne 0$, and a linear map sends $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ to $0$ ([Theorem 2 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-linear-map-zero)).
> 3.  **Not affine.** Squaring is not an inner product plus an offset. This expression is the squared error of one observation, and its curvature in $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ is exactly why fitting a model is an optimization problem rather than a lookup.
> 4.  **Not affine.** By [Equation 2 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#eq-norm-dot-product), the squared [norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm) $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\right\rVert\mathclose{}_2^2$ is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$, which has $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ in both slots at once. Hold either slot fixed and it is linear in the other; as a function of the single variable $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ it is quadratic.
> 5.  **Affine, not linear.** It is [Equation 2](#eq-linear-scalar) with coefficient vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}= (x_1, 0, \dots, 0)^{\top}$ and $b = 3$; at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ it equals $3 \ne 0$, so it is not linear ([Theorem 2 in Linear Maps](linear-algebra-linear-maps.llms.md#thm-linear-map-zero)). The data $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is untouched — $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{a}}\vphantom{a}}$ is a new vector built from its first entry.
>
> Items 1, 2 and 5 are affine and items 3 and 4 are not, which is the split that matters: a *model* can be affine in its weights while the *quantity we minimize* is not. Squared error and the norm penalty are both curved in $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$, and that curvature is what makes fitting an optimization problem at all: there is always a downhill direction to follow. Curvature alone does not promise a *single* answer. The squared error of one observation is completely flat along a whole line of weight vectors, every one of which fits that observation exactly, and pinning down one of them is part of what the norm penalty is added for in week 3.

# Definitions on this page

- [Definition 1 (Translation)](#def-translation)
- [Definition 2 (Affine map, affine transformation, affine function)](#def-affine-map)
- [Definition 3 (Offset of an affine map, intercept, bias)](#def-affine-offset)
- [Definition 4 (Slope of an input)](#def-slope-affine-map)
- [Definition 5 (Augmented vector)](#def-augmented-vector)
- [Definition 6 (Hyperplane)](#def-hyperplane)
- [Definition 7 (Normal vector of a hyperplane)](#def-normal-vector)

Back to top

## References

\[1\]

Wikipedia contributors, “Translation (geometry) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Translation_(geometry)>

\[2\]

H. Zhou, “Matrices.” Lecture notes for Biostat 216, Mathematical Methods for Biostatistics, University of California, Los Angeles, 2024. Accessed: Oct. 05, 2026. \[Online\]. Available: <https://ucla-biostat-216.github.io/2024fall/slides/03-matrix/03-matrix.html>

\[3\]

S. Boyd and L. Vandenberghe, *Introduction to applied linear algebra: Vectors, matrices, and least squares*. Cambridge University Press, 2018. doi: [10.1017/9781108583664](https://doi.org/10.1017/9781108583664).

\[4\]

Wikipedia contributors, “Hyperplane — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Hyperplane>

\[5\]

Wikipedia contributors, “Normal (geometry) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Normal_(geometry)>
