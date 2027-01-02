# Inner Products and the Cauchy-Schwarz Inequality

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2027-01-02 02:28:42 (PST)

# 1 Inner products

> **NOTE:**
>
> **Definition 1 (Positivity)** A function ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ that assigns a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) to each ordered pair of vectors in $\mathbb{R}^p$ has **positivity** if
>
> $${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} \ge 0$$
>
> [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$.

> **NOTE:**
>
> **Definition 2 (Definiteness)** A function ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ that assigns a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) to each ordered pair of vectors in $\mathbb{R}^p$ has **definiteness** if
>
> $${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} = 0
> \quad\text{if and only if}\quad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_{p \times 1}$$
>
> [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$.

> **NOTE:**
>
> **Definition 3 (Linearity in the first slot)** A function ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ that assigns a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) to each ordered pair of vectors in $\mathbb{R}^p$ has **linearity in the first slot** if
>
> $${\mathopen{}\left\langle a\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rangle\mathclose{}} = a\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rangle\mathclose{}} + b\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rangle\mathclose{}}$$
>
> [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} \in \mathbb{R}^p$ and all real numbers $a, b$.

> **NOTE:**
>
> **Definition 4 (Symmetry)** A function ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ that assigns a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) to each ordered pair of vectors in $\mathbb{R}^p$ has **symmetry** if
>
> $${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}$$
>
> [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^p$.

> **NOTE:**
>
> **Definition 5 (Inner product)** An **inner product** [\[1\]](#ref-wikipedia_inner_product_space) on $\mathbb{R}^p$ is a function ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ that assigns a [real number](https://morrison-lab.github.io/mcs/number-systems.html#def-real-numbers) to each ordered pair of vectors in $\mathbb{R}^p$ and that has the following four properties:
>
> - [positivity](#def-inner-product-positivity);
> - [definiteness](#def-inner-product-definiteness);
> - [linearity in the first slot](#def-inner-product-linearity);
> - [symmetry](#def-inner-product-symmetry).

> **NOTE:**
>
> *Remark 1* (The definition in other sources). Axler [\[2\]](#ref-axler2024linear), Definition 6.2, p. 183 states the same definition for any vector space over the real or complex numbers. Axler splits linearity in the first slot into additivity and homogeneity, and his last property is *conjugate* symmetry, ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}} = \overline{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}\right\rangle\mathclose{}}}$, which for real numbers is the same as symmetry. Symmetry and linearity in the first slot together give linearity in the second slot.

> **NOTE:**
>
> **Example 1 (The dot product is an inner product)** The dot product (1) is an inner product on $\mathbb{R}^p$, called the **Euclidean** or **standard** inner product. Each of the four properties in [Definition 5](#def-inner-product) holds:
>
> - **positivity**: $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \sum_{i=1}^px_i^2$ is a sum of squares, so it is at least $0$;
> - **definiteness**: a sum of squares is $0$ exactly when every term is $0$, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= 0$ exactly when every $x_i = 0$, that is, when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_{p \times 1}$;
> - **linearity in the first slot**: this property is the first-slot half of [Theorem 1 in Orthogonal Complements and the Fundamental Theorem](linear-algebra-orthogonal-complements.llms.md#thm-dot-linear);
> - **symmetry**: this property is [Theorem 1 in Vectors](linear-algebra-vectors.llms.md#thm-lincom-symmetric).
>
> For instance, with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, -2, 2)$,
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> &= 1 \cdot 1 + (-2) \cdot(-2) + 2 \cdot 2
> && \text{(definition of the dot product)}
> \\
> &= 1 + 4 + 4
> && \text{(multiply)}
> \\
> &= 9
> && \text{(add)}
> \end{aligned}$$
>
> which is positive, as positivity and definiteness require of a nonzero vector.

> **NOTE:**
>
> **Definition 6 (Inner product space)** A **real inner product space** [\[1\]](#ref-wikipedia_inner_product_space) is a pair $(V, {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}})$ of a real vector space $V$ and an inner product ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$ on it, a function with the four properties of [Definition 5](#def-inner-product). We say that $V$ is **equipped with** that inner product: the inner product is part of the data of the space, so the same set of vectors with a different inner product is a different inner product space. [Definition 5](#def-inner-product) states the properties for $V = \mathbb{R}^p$ ([Definition 4 in Vectors](linear-algebra-vectors.llms.md#def-real-coordinate-space)), and the same four properties define an inner product on other real vector spaces, such as spaces of matrices or functions.

> **NOTE:**
>
> **Example 2 (Real coordinate space as an inner product space)** The Euclidean space $\mathbb{R}^p$ equipped with the standard dot product (1), that is, the pair $(\mathbb{R}^p, {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}})$ with ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, is an inner product space, because the dot product satisfies the four inner product axioms ([Example 1](#exm-dot-product-inner-product)). For $p = 2$, any vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, x_2) \in \mathbb{R}^2$ has squared norm ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} = x_1^2 + x_2^2 \ge 0$, which is zero if and only if
>
> $$\begin{aligned}
> x_1 &= x_2 \\
> &= 0.
> \end{aligned}$$
>
> Equipping the same vector space $\mathbb{R}^p$ with different inner products yields different inner product spaces with different geometric notions of angle and distance on the same set of vectors.

> **NOTE:**
>
> **Example 3 (A weighted inner product)** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = (c_1, \ldots, c_p)$ be a vector of positive numbers, and define
>
> $${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} \stackrel{\text{def}}{=}\sum_{i=1}^pc_i\,x_i y_i.$$
>
> This function is also an inner product on $\mathbb{R}^p$ [\[2\]](#ref-axler2024linear), Example 6.3(b), p. 184:
>
> - **positivity**: ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} = \sum_{i=1}^pc_i\,x_i^2$, and each term $c_i\,x_i^2$ is a positive number times a square, so the sum is at least $0$;
> - **definiteness**: a sum of nonnegative terms is $0$ exactly when every term is $0$, and $c_i\,x_i^2 = 0$ exactly when $x_i = 0$, because $c_i > 0$; so ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} = 0$ exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_{p \times 1}$;
> - **linearity in the first slot**: see the derivation after this list;
> - **symmetry**: $c_i\,x_i y_i = c_i\,y_i x_i$ for each $i$, so ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}$.
>
> For linearity in the first slot, take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} \in \mathbb{R}^p$ and real numbers $a, b$:
>
> $$\begin{aligned}
> {\mathopen{}\left\langle a\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}
> &= \sum_{i=1}^pc_i\,(a\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})_i\,z_i
> && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} \text{)}
> \\
> &= \sum_{i=1}^pc_i\,(a x_i + b y_i)\,z_i
> && \text{(}\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{, }\href{linear-algebra-vectors.html#def-vector-addition}{\text{Definition~11 in Vectors}}\text{)}
> \\
> &= \sum_{i=1}^p\mathopen{}\left(a\,c_i x_i z_i + b\,c_i y_i z_i\right)\mathclose{}
> && \text{(distribute, and commute the factors in each product)}
> \\
> &= \sum_{i=1}^pa\,c_i x_i z_i + \sum_{i=1}^pb\,c_i y_i z_i
> && \text{(split the finite sum)}
> \\
> &= a \sum_{i=1}^pc_i x_i z_i + b \sum_{i=1}^pc_i y_i z_i
> && \text{(factor } a \text{ and } b \text{ out of the sums)}
> \\
> &= a\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} + b\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}
> && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} \text{)}
> \end{aligned}$$
>
> Different inner products can give different numbers for the same pair of vectors. With $p = 2$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = (2, 1)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 3)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (4, -1)$:
>
> $$\begin{aligned}
> {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}
> &= 2 \cdot 1 \cdot 4 + 1 \cdot 3 \cdot(-1)
> && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} \text{)}
> \\
> &= 8 - 3
> && \text{(multiply)}
> \\
> &= 5
> && \text{(subtract)}
> \end{aligned}$$
>
> while the dot product of the same vectors is
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> &= 1 \cdot 4 + 3 \cdot(-1)
> && \text{(definition of the dot product)}
> \\
> &= 4 - 3
> && \text{(multiply)}
> \\
> &= 1
> && \text{(subtract)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 4 (Functions that are not inner products)** Each of these functions on $\mathbb{R}^2$ has some of the properties in [Definition 5](#def-inner-product), but not all four:
>
> - $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}x_1 y_1 - x_2 y_2$ is symmetric, because $x_i y_i = y_i x_i$, and linear in the first slot, because it is a linear combination of $x_1$ and $x_2$ with coefficients $y_1$ and $-y_2$. It fails positivity: for $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (0, 1)$,
>
>   $$\begin{aligned}
>   f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= 0 \cdot 0 - 1 \cdot 1 \\
>   &= -1 \\
>   &< 0.
>   \end{aligned}$$
>
>   It also fails definiteness: for $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 1)$,
>
>   $$\begin{aligned}
>   f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= 1 \cdot 1 - 1 \cdot 1 \\
>   &= 0
>   \end{aligned}$$
>
>   although $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_{2 \times 1}$.
>
> - $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}x_1 y_1$ is symmetric and linear in the first slot, for the same reasons as $f$, and has positivity, because $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = x_1^2 \ge 0$. It fails definiteness: for $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (0, 1)$,
>
>   $$\begin{aligned}
>   g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= 0 \cdot 0 \\
>   &= 0
>   \end{aligned}$$
>
>   although $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_{2 \times 1}$.
>
> - $h(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}\mathopen{}\left|x_1 y_1\right|\mathclose{} + \mathopen{}\left|x_2 y_2\right|\mathclose{}$, where $\mathopen{}\left|\cdot\right|\mathclose{}$ is the [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value), is symmetric, because $\mathopen{}\left|x_i y_i\right|\mathclose{} = \mathopen{}\left|y_i x_i\right|\mathclose{}$, and has positivity and definiteness, because $h(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = x_1^2 + x_2^2$ is a sum of squares. It is not linear in the first slot: take
>
>   $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}&= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\\
>   &= (1, 0),
>   \end{aligned}$$
>
>   $a = -1$ and $b = 0$; then
>
>   $$\begin{aligned}
>   h(a\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) &= \mathopen{}\left|(-1) \cdot 1\right|\mathclose{} + \mathopen{}\left|0 \cdot 0\right|\mathclose{} \\
>   &= 1,
>   \end{aligned}$$
>
>   while
>
>   $$\begin{aligned}
>   a\,h(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) &= (-1) \cdot(\mathopen{}\left|1 \cdot 1\right|\mathclose{} + \mathopen{}\left|0 \cdot 0\right|\mathclose{}) \\
>   &= -1.
>   \end{aligned}$$

> **NOTE:**
>
> **Definition 7 (Orthogonality in an inner product space)** In an inner product space ([Definition 6](#def-inner-product-space)) with inner product ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$, two vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ are **orthogonal with respect to** ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$, written $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\perp \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, if
>
> $${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} = 0$$
>
> [\[3\]](#ref-banerjee2014linear), Definition 7.3, p. 181.

> **NOTE:**
>
> **Example 5 (Orthogonality depends on the inner product)** Take the weighted inner product of [Example 3](#exm-weighted-inner-product) with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}} = (2, 1)$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 2)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, -1)$. Then
>
> $$\begin{aligned}
> {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}
> &= 2 \cdot 1 \cdot 1 + 1 \cdot 2 \cdot(-1)
> && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} \text{)}
> \\
> &= 2 - 2
> && \text{(multiply)}
> \\
> &= 0,
> && \text{(subtract)}
> \end{aligned}$$
>
> so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ are orthogonal with respect to ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}$. They are not orthogonal with respect to the dot product, since
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}&= 1 \cdot 1 + 2 \cdot(-1) \\
> &= -1 \\
> &\ne 0.
> \end{aligned}$$

> **NOTE:**
>
> *Remark 2* (Orthogonality for the dot product). With the dot product as the inner product ([Example 1](#exm-dot-product-inner-product)), the condition of [Definition 7](#def-orthogonal-inner-product) is orthogonality as in [Definition 1 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors).

# 2 Cauchy-Schwarz and the triangle inequality

> **NOTE:**
>
> This section is adapted from Zhou [\[4\]](#ref-zhou2024vector), used under the MIT License (see the license text in [Section 3 in Subspaces and Rank](linear-algebra-subspaces.llms.md#sec-subspaces)). The source leaves the proof of the triangle inequality to class; it is written out here. These parts of the source are not part of this section:
>
> - its table of names for the angle between two vectors (aligned, acute, orthogonal, obtuse, opposed)
> - the triangle inequality for distances
> - the identity relating the average, the standard deviation and the root mean square of a vector

> **NOTE:**
>
> **Theorem 1 (Basic properties of the Euclidean norm)** For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \in \mathbb{R}^p$ and any number $c$:
>
> 1.  $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} \ge 0$, and $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = 0$ if and only if $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$;
> 2.  $\mathopen{}\left\lVert c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \mathopen{}\left|c\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$.

> **NOTE:**
>
> *Proof*. **Part 1.** $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \sqrt{x_1^2 + \cdots + x_p^2}$ ([Equation 1 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#eq-l2-norm)) is the square root of a sum of squares, so it is at least $0$. It is $0$ exactly when $x_1^2 + \cdots + x_p^2 = 0$, and a sum of squares is $0$ exactly when every term is $0$, that is, when every $x_i = 0$: if some $x_i \ne 0$, its square is positive and the sum is positive, and if every $x_i = 0$, the sum is $0$.
>
> **Part 2.**
>
> $$\begin{aligned}
> \mathopen{}\left\lVert c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> &= \sqrt{\sum_{i=1}^p(c\,x_i)^2}
> && \text{(}\href{linear-algebra-orthogonality.html#eq-l2-norm}{\text{Equation~1 in Orthogonality, Length, and Distance}}\text{, and }\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{)}
> \\
> &= \sqrt{\sum_{i=1}^pc^2 x_i^2}
> && \text{(} (c\,x_i)^2 = c^2 x_i^2 \text{)}
> \\
> &= \sqrt{c^2 \sum_{i=1}^px_i^2}
> && \text{(factor } c^2 \text{ out of the sum)}
> \\
> &= \sqrt{c^2}\,\sqrt{\sum_{i=1}^px_i^2}
> && \text{(the square root of a product of nonnegative numbers)}
> \\
> &= \mathopen{}\left|c\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}.
> && \text{(} \sqrt{c^2} = \mathopen{}\left|c\right|\mathclose{} \text{, and }\href{linear-algebra-orthogonality.html#eq-l2-norm}{\text{Equation~1 in Orthogonality, Length, and Distance}}\text{)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 6 (Scaling a vector scales its length)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = (3, 4)$, $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = 5$ ([Example 2 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#exm-euclidean-norm)). Then $-2\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = (-6, -8)$ has norm
>
> $$\begin{aligned}
> \sqrt{36 + 64} &= 10 \\
> &= \mathopen{}\left|-2\right|\mathclose{} \cdot 5,
> \end{aligned}$$
>
> as part 2 says. Dividing by the norm gives a vector of length $1$:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\tfrac{1}{5}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} &= \tfrac{1}{5} \cdot 5 \\
> &= 1,
> \end{aligned}$$
>
> and $\tfrac{1}{5}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = (0.6, 0.8)$ is the unit vector in [Example 2 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#exm-euclidean-norm).

> **NOTE:**
>
> **Theorem 2 (The squared norm of a sum)** For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$,
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2.$$
>
> In particular, if $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \perp \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ ([Definition 1 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#def-orthogonal-vectors)), then $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2 = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2$ (the **Pythagorean theorem**) [\[5\]](#ref-wikipedia_pythagorean_theorem).

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> &= (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \cdot (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> && \text{(square both sides of }\href{linear-algebra-orthogonality.html#eq-norm-dot-product}{\text{Equation~2 in Orthogonality, Length, and Distance}}\text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \cdot (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> && \text{(}\href{linear-algebra-orthogonal-complements.html#thm-dot-linear}{\text{Theorem~1 in Orthogonal Complements and the Fundamental Theorem}}\text{, first slot, } a \text{ and } b \text{ both equal to } 1 \text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-orthogonal-complements.html#thm-dot-linear}{\text{Theorem~1 in Orthogonal Complements and the Fundamental Theorem}}\text{, second slot, } a \text{ and } b \text{ both equal to } 1 \text{, twice)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-vectors.html#thm-lincom-symmetric}{\text{Theorem~1 in Vectors}}\text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + 2\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(combine like terms)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2.
> && \text{(}\href{linear-algebra-orthogonality.html#eq-norm-dot-product}{\text{Equation~2 in Orthogonality, Length, and Distance}}\text{, squared)}
> \end{aligned}$$
>
> If $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \perp \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, then $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = 0$, and the middle term drops out.

> **NOTE:**
>
> **Example 7 (Checking the expansion)** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = (3, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = (1, 4)$: $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = (4, 4)$, so
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2 &= 16 + 16 \\
> &= 32,
> \end{aligned}$$
>
> and
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2 &= 9 + 2 \cdot 3 + 17 \\
> &= 32.
> \end{aligned}$$
>
> For the orthogonal vectors $(3, 0)$ and $(0, 4)$,
>
> $$\begin{aligned}
> \mathopen{}\left\lVert(3, 4)\right\rVert\mathclose{}^2 &= 25 \\
> &= 9 + 16,
> \end{aligned}$$
>
> the $3$-$4$-$5$ right triangle.

> **NOTE:**
>
> **Theorem 3 (Cauchy-Schwarz inequality)** For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$,
>
> $$\mathopen{}\left|\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right|\mathclose{} \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{},$$
>
> with equality exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ are linearly dependent ([Definition 1 in Subspaces and Rank](linear-algebra-subspaces.llms.md#def-linearly-independent)) [\[6\]](#ref-wikipedia_cauchy_schwarz_inequality).

> **NOTE:**
>
> *Proof*. **If** $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Then
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}&= \sum_i x_i \cdot 0 \\
> &= 0
> \end{aligned}$$
>
> 1.  and $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\right\rVert\mathclose{} = 0$ ([Theorem 1](#thm-norm-properties), part 1), so both sides are $0$ and equality holds; and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ are linearly dependent, because $0\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + 1\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.
>
> **If** $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Then $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} > 0$ ([Theorem 1](#thm-norm-properties), part 1). Let $t \stackrel{\text{def}}{=}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) / \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2$. Then
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} - t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + (-1)\,(t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})\right\rVert\mathclose{}^2
> && \text{(} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + (-1)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + (-t)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(} (-1)\,(t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = (-t)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \text{, entrywise)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,\mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot ((-t)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})\right)\mathclose{} + \mathopen{}\left\lVert(-t)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(}\href{#thm-norm-sum-square}{\text{Theorem~2}}\text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,(-t)\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \mathopen{}\left\lVert(-t)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(}\href{linear-algebra-orthogonal-complements.html#thm-dot-linear}{\text{Theorem~1 in Orthogonal Complements and the Fundamental Theorem}}\text{, special case } b = 0 \text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,(-t)\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \mathopen{}\left(\mathopen{}\left|-t\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}\right)\mathclose{}^2
> && \text{(}\href{#thm-norm-properties}{\text{Theorem~1}}\text{, part 2)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,(-t)\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \mathopen{}\left|-t\right|\mathclose{}^2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(} (ab)^2 = a^2 b^2 \text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 - 2t\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + t^2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(} 2\,(-t) = -2t \text{ and } \mathopen{}\left|-t\right|\mathclose{}^2 = t^2 \text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 - 2\,\frac{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2}
> + \frac{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^4}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(substitute } t \text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 - 2\,\frac{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2}
> + \frac{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2}
> && \text{(cancel one factor } \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2 \text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 - \frac{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2}.
> && \text{(combine the last two terms)}
> \end{aligned}
> \tag{1}$$
>
> The left side is at least $0$ ([Theorem 1](#thm-norm-properties), part 1), so
>
> $$\begin{aligned}
> 0
> &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 - \frac{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2}
> && \text{(}\href{#eq-cauchy-schwarz-chain}{\text{Equation~1}}\text{)}
> \\
> \frac{(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2}
> &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2
> && \text{(add } (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2 / \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2 \text{ to both sides)}
> \\
> (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2
> &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2,
> && \text{(multiply both sides by } \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2 > 0 \text{)}
> \end{aligned}$$
>
> and taking nonnegative square roots of both sides, which preserves the inequality, gives $\mathopen{}\left|\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right|\mathclose{} \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}$.
>
> **When equality holds (**$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$). Both sides of the inequality are nonnegative, so equality holds exactly when $(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2 = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2$, that is (dividing by $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2 > 0$ and rearranging), when $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 - (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})^2 / \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2 = 0$. By [Equation 1](#eq-cauchy-schwarz-chain), that quantity is $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} - t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2$, so equality holds exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} - t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ ([Theorem 1](#thm-norm-properties), part 1), that is, when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$.
>
> - If $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, then $1\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + (-t)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, so the two vectors are linearly dependent.
>
> - Conversely, suppose $a\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ with $a, b$ not both $0$. Then $a \ne 0$: otherwise $b \ne 0$ and $b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, so
>
>   $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} &= \tfrac{1}{b}\,(b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \\
>   &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}},
>   \end{aligned}$$
>
>   contrary to assumption. Subtracting $b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ from both sides gives $a\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = -b\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$, and multiplying by $\tfrac{1}{a}$ gives $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = s\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ with $s = -b/a$. Then
>
>   $$\begin{aligned}
>   \mathopen{}\left|\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right|\mathclose{}
>   &= \mathopen{}\left|(s\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right|\mathclose{}
>   && \text{(substitute } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = s\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \text{)}
>   \\
>   &= \mathopen{}\left|s\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})\right|\mathclose{}
>   && \text{(}\href{linear-algebra-orthogonal-complements.html#thm-dot-linear}{\text{Theorem~1 in Orthogonal Complements and the Fundamental Theorem}}\text{, special case } b = 0 \text{, first slot)}
>   \\
>   &= \mathopen{}\left|s\right|\mathclose{}\,\mathopen{}\left|\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right|\mathclose{}
>   && \text{(} \mathopen{}\left|ab\right|\mathclose{} = \mathopen{}\left|a\right|\mathclose{}\,\mathopen{}\left|b\right|\mathclose{} \text{)}
>   \\
>   &= \mathopen{}\left|s\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
>   && \text{(} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2 \ge 0 \text{, }\href{linear-algebra-orthogonality.html#eq-norm-dot-product}{\text{Equation~2 in Orthogonality, Length, and Distance}}\text{)}
>   \\
>   &= \mathopen{}\left(\mathopen{}\left|s\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}\right)\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}
>   && \text{(regroup)}
>   \\
>   &= \mathopen{}\left\lVert s\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}
>   && \text{(}\href{#thm-norm-properties}{\text{Theorem~1}}\text{, part 2)}
>   \\
>   &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{},
>   && \text{(} s\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \text{)}
>   \end{aligned}$$
>
>   so equality holds.

> **NOTE:**
>
> **Example 8 (A strict case and an equality case)**  
>
> - For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = (1, 2)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = (3, 4)$:
>
>   $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} &= 3 + 8 \\
>   &= 11,
>   \end{aligned}$$
>
>   while $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = \sqrt{5} \cdot 5 \approx 11.18$. The inequality is strict, and the vectors are linearly independent: $(3, 4)$ is not a multiple of $(1, 2)$, since $3 \cdot 2 \ne 4$.
>
> - For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = (1, 2)$ and
>
>   $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} &= (2, 4) \\
>   &= 2\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}:
>   \end{aligned}$$
>
>   $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} &= 2 + 8 \\
>   &= 10
>   \end{aligned}$$
>
>   and
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} &= \sqrt{5}\,\sqrt{20} \\
>   &= \sqrt{100} \\
>   &= 10,
>   \end{aligned}$$
>
>   so equality holds.

> **NOTE:**
>
> **Theorem 4 (Triangle inequality)** For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} \in \mathbb{R}^p$,
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}.$$

> **NOTE:**
>
> *Proof*. $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(}\href{#thm-norm-sum-square}{\text{Theorem~2}}\text{)}
> \\
> &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,\mathopen{}\left|\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right|\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(a number is at most its absolute value)}
> \\
> &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(}\href{#thm-cauchy-schwarz}{\text{Theorem~3}}\text{)}
> \\
> &= \mathopen{}\left(\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}\right)\mathclose{}^2.
> && \text{(expand the square)}
> \end{aligned}$$
>
> Both $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}$ and $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}$ are nonnegative ([Theorem 1](#thm-norm-properties)), and for nonnegative numbers $a^2 \le b^2$ implies $a \le b$.

> **NOTE:**
>
> **Example 9 (A strict case and an equality case)**  
>
> - For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = (3, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = (0, 4)$:
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} &= \mathopen{}\left\lVert(3, 4)\right\rVert\mathclose{} \\
>   &= 5,
>   \end{aligned}$$
>
>   while
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} &= 3 + 4 \\
>   &= 7.
>   \end{aligned}$$
>
> - For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} = (1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} = (2, 0)$, which point the same way:
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert(3, 0)\right\rVert\mathclose{} &= 3 \\
>   &= 1 + 2,
>   \end{aligned}$$
>
>   so equality holds.

> **NOTE:**
>
> **Definition 8 (Positivity, nonnegativity)** **Positivity** (**nonnegativity**) of a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : V \to \mathbb{R}$ on a [real vector space](linear-algebra-subspaces.llms.md#def-vector-space) $V$ is the property that $f$ assigns a nonnegative number to every vector: [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in V$,
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \ge 0
> \tag{2}$$

> **NOTE:**
>
> **Example 10 (A function without positivity)**  
>
> The [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : \mathbb{R}^2 \to \mathbb{R}$ defined by $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \stackrel{\text{def}}{=}x_1$, which returns the first entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, does not have [positivity](#def-norm-positivity): at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (-1, 0)$, $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = -1 < 0$.

> **NOTE:**
>
> **Definition 9 (Definiteness, point-separating property)** **Definiteness** (the **point-separating property**) of a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : V \to \mathbb{R}$ on a [real vector space](linear-algebra-subspaces.llms.md#def-vector-space) $V$ is the property that $f$ assigns $0$ to the [zero vector](linear-algebra-vectors.llms.md#def-zero-vector) and to no other vector: [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in V$,
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 0
> \quad\text{if and only if}\quad
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}
> \tag{3}$$

> **NOTE:**
>
> **Example 11 (A function with positivity but not definiteness)**  
>
> The [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : \mathbb{R}^2 \to \mathbb{R}$ defined by $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \stackrel{\text{def}}{=}\mathopen{}\left|x_1\right|\mathclose{}$, the [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) of the first entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, has [positivity](#def-norm-positivity) but not [definiteness](#def-norm-definiteness): the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (0, 1)$ is not the [zero vector](linear-algebra-vectors.llms.md#def-zero-vector), but $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathopen{}\left|0\right|\mathclose{} = 0$.

> **NOTE:**
>
> **Definition 10 (Absolute homogeneity)** **Absolute homogeneity** of a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : V \to \mathbb{R}$ on a [real vector space](linear-algebra-subspaces.llms.md#def-vector-space) $V$ is the property that [multiplying a vector by a scalar](linear-algebra-matrices.llms.md#def-scalar-mult) $c$ multiplies the value of $f$ at that vector by the [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) of $c$: [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in V$ and all [scalars](linear-algebra-vectors.llms.md#def-scalar) $c \in \mathbb{R}$,
>
> $$f(c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathopen{}\left|c\right|\mathclose{}\, f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> \tag{4}$$

> **NOTE:**
>
> **Example 12 (A function without absolute homogeneity)**  
>
> The [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : \mathbb{R}^2 \to \mathbb{R}$ defined by $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \stackrel{\text{def}}{=}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}^2$, the [square](https://morrison-lab.github.io/mds/algebra-basics.html#def-square) of the [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm), does not have [absolute homogeneity](#def-norm-absolute-homogeneity): at $c = 2$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 0)$, $f(2\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = {\mathopen{}\left\lVert(2, 0)\right\rVert\mathclose{}}^2 = 4$, but $\mathopen{}\left|2\right|\mathclose{}\, f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 2 \cdot 1 = 2$.

> **NOTE:**
>
> **Definition 11 (Subadditivity, triangle inequality)** **Subadditivity** (the **triangle inequality**) [\[7\]](#ref-wikipedia_triangle_inequality) of a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : V \to \mathbb{R}$ on a [real vector space](linear-algebra-subspaces.llms.md#def-vector-space) $V$ is the property that the value of $f$ at the [sum](linear-algebra-vectors.llms.md#def-vector-addition) of two vectors is at most the sum of the values of $f$ at each vector: [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in V$,
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \le f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) + f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> \tag{5}$$

> **NOTE:**
>
> **Example 13 (A function without subadditivity)**  
>
> The [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f : \mathbb{R}^2 \to \mathbb{R}$ defined by $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \stackrel{\text{def}}{=}{\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}}^2$, the [square](https://morrison-lab.github.io/mds/algebra-basics.html#def-square) of the [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm), does not have [subadditivity](#def-norm-subadditivity): at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, 0)$, $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = {\mathopen{}\left\lVert(2, 0)\right\rVert\mathclose{}}^2 = 4$, but $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) + f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 1 + 1 = 2$.

> **NOTE:**
>
> **Definition 12 (Norm)**  
>
> A **norm** on a [real vector space](linear-algebra-subspaces.llms.md#def-vector-space) $V$ is a function $\mathopen{}\left\lVert\cdot\right\rVert\mathclose{} : V \to \mathbb{R}$ that has the following four properties [\[8\]](#ref-wikipedia_norm_mathematics), [\[9\]](#ref-wiktionary_norm):
>
> - [positivity](#def-norm-positivity);
> - [definiteness](#def-norm-definiteness);
> - [absolute homogeneity](#def-norm-absolute-homogeneity);
> - [subadditivity](#def-norm-subadditivity).

> **NOTE:**
>
> **Exercise 1 (Measuring every length in half units)** Define the [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $f : \mathbb{R}^p \to \mathbb{R}$ by $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \stackrel{\text{def}}{=}2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$, twice the [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$.
>
> Show that $f$ is a [norm](#def-norm) on $\mathbb{R}^p$.

> **NOTE:**
>
> *Solution 1*.
>
> The [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) $f$ has all four properties of a [norm](#def-norm):
>
> - [Positivity](#def-norm-positivity): $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} \ge 0$ by part 1 of [Theorem 1](#thm-norm-properties), so $2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} \ge 0$.
>
> - [Definiteness](#def-norm-definiteness): $2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = 0$ exactly when $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = 0$, which by part 1 of [Theorem 1](#thm-norm-properties) is exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.
>
> - [Absolute homogeneity](#def-norm-absolute-homogeneity): for any number $c$,
>
>   $$\begin{aligned}
>   f(c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
>   &= 2\,\mathopen{}\left\lVert c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
>   && \text{(definition of } f \text{)}
>   \\
>   &= 2\,\mathopen{}\left|c\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
>   && \text{(part 2 of }\href{#thm-norm-properties}{\text{Theorem~1}}\text{)}
>   \\
>   &= \mathopen{}\left|c\right|\mathclose{}\,\mathopen{}\left(2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\right)\mathclose{}
>   && \text{(reorder the factors)}
>   \\
>   &= \mathopen{}\left|c\right|\mathclose{}\,f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}).
>   && \text{(definition of } f \text{)}
>   \end{aligned}
>   \tag{6}$$
>
> - [Subadditivity](#def-norm-subadditivity): for any [vectors](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ in $\mathbb{R}^p$,
>
>   $$\begin{aligned}
>   f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
>   &= 2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}
>   && \text{(definition of } f \text{)}
>   \\
>   &\le 2\,\mathopen{}\left(\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}\right)\mathclose{}
>   && \text{(}\href{#thm-triangle-inequality}{\text{Theorem~4}}\text{)}
>   \\
>   &= 2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} + 2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}
>   && \text{(distribute the 2)}
>   \\
>   &= f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) + f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}).
>   && \text{(definition of } f \text{)}
>   \end{aligned}
>   \tag{7}$$
>
> So $\mathbb{R}^p$ has more than one [norm](#def-norm), and naming the [vector space](linear-algebra-subspaces.llms.md#def-vector-space) alone does not say how its [vectors](linear-algebra-vectors.llms.md#def-column-vector) are measured.

> **NOTE:**
>
> **Definition 13 (Normed vector space, normed space)**  
>
> A **normed vector space** (or **normed space**) is a [real vector space](linear-algebra-subspaces.llms.md#def-vector-space) $V$ together with a [norm](#def-norm) on $V$ [\[10\]](#ref-wikipedia_normed_vector_space), [\[11\]](#ref-wiktionary_normed_vector_space).

> **NOTE:**
>
> **Example 14 (Euclidean space as a normed vector space)** The Euclidean space $\mathbb{R}^p$ equipped with the Euclidean norm ([Definition 2 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#def-euclidean-norm)) is a [normed vector space](#def-normed-vector-space):
>
> - [Positivity](#def-norm-positivity) and [definiteness](#def-norm-definiteness) hold by part 1 of [Theorem 1](#thm-norm-properties).
> - [Absolute homogeneity](#def-norm-absolute-homogeneity) holds by part 2 of [Theorem 1](#thm-norm-properties).
> - [Subadditivity (the triangle inequality)](#def-norm-subadditivity) holds by [Theorem 4](#thm-triangle-inequality).
>
> The same [vector space](linear-algebra-subspaces.llms.md#def-vector-space) $\mathbb{R}^p$ with the [norm](#def-norm) $2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}$ of [Exercise 1](#exr-norm-doubled) is a different [normed vector space](#def-normed-vector-space).

> **NOTE:**
>
> **Definition 14 (Induced norm (norm induced by an inner product))** In an [inner product space](#def-inner-product-space) $(V, {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}})$, the **induced norm** (or **norm induced by** ${\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}$) is the [function](https://morrison-lab.github.io/mcs/functions.html#def-function) that assigns to each vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in V$ the [square root](https://morrison-lab.github.io/mds/algebra-basics.html#def-square-root) of the [inner product](#def-inner-product) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ with itself:
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} \stackrel{\text{def}}{=}\sqrt{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}} \tag{8}$$

> **NOTE:**
>
> **Example 15 (The norm induced by the dot product)** In $\mathbb{R}^p$ [equipped with](#def-inner-product-space) the [dot product](linear-algebra-vectors.llms.md#def-dot-product) ([Example 2](#exm-inner-product-space)), [Equation 8](#eq-induced-norm) gives $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \sqrt{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}$. By [Theorem 1 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#thm-norm-dot-product), this [induced norm](#def-induced-norm) is the same as the [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm). For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, 4)$:
>
> $$\begin{aligned}
> \sqrt{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}
> &= \sqrt{3 \cdot 3 + 4 \cdot 4}
> && \text{(}\href{linear-algebra-vectors.html#eq-inner-product}{\text{Equation~1 in Vectors}}\text{)}
> \\
> &= \sqrt{25}
> && \text{(multiply and add)}
> \\
> &= 5
> \end{aligned}$$
>
> which is the [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm) that [Example 2 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#exm-euclidean-norm) found.

> **NOTE:**
>
> **Theorem 5 (Cauchy-Schwarz inequality: an inner product is at most the product of the induced norms)** Let $(V, {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}})$ be an [inner product space](#def-inner-product-space) with [induced norm](#def-induced-norm) $\mathopen{}\left\lVert\cdot\right\rVert\mathclose{}$. The [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) of the [inner product](#def-inner-product) of two elements of $V$ is at most the product of their induced norms:
>
> $$\mathopen{}\left|{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}\right|\mathclose{} \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\, \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{},
> \quad \forall\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in V \tag{9}$$

> **NOTE:**
>
> *Proof*. By [symmetry](#def-inner-product-symmetry), an [inner product](#def-inner-product) has [linearity](#def-inner-product-linearity) in its second slot too.
>
> **If** $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Then ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} = 0$ by linearity and $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = 0$ by [definiteness](#def-inner-product-definiteness), so both sides of [Equation 9](#eq-cauchy-schwarz-inner-product) are $0$.
>
> **If** $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$. Then ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} > 0$ by [positivity](#def-inner-product-positivity) and definiteness. Let $t \stackrel{\text{def}}{=}{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} / {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}$, so that $t\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}$. Then
>
> $$\begin{aligned}
> 0
> &\le {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> && \text{(positivity)}
> \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} - t\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} - t\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} + t^2\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> && \text{(linearity in both slots)}
> \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} - 2t\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} + t^2\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> && \text{(symmetry)}
> \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} - 2t\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} + t\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> && \text{(substitute } t\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} \text{)}
> \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} - t\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> && \text{(combine the last two terms)}
> \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} - \frac{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}^2}{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}}
> && \text{(definition of } t \text{)}
> \end{aligned}
> \tag{10}$$
>
> Adding ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}^2 / {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}$ to both sides gives
>
> $$\frac{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}^2}{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}} \le {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} \tag{11}$$
>
> so
>
> $$\begin{aligned}
> {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}^2
> &\le {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}\, {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> && \text{(multiply by } {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} > 0 \text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2\, \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(}\href{#eq-induced-norm}{\text{Equation~8}}\text{, squared)}
> \end{aligned}
> \tag{12}$$
>
> Both sides are nonnegative, so taking [square roots](https://morrison-lab.github.io/mds/algebra-basics.html#def-square-root) keeps the [inequality](https://morrison-lab.github.io/mcs/chapters/divisibility.html#def-inequality) and gives [Equation 9](#eq-cauchy-schwarz-inner-product).

> **NOTE:**
>
> **Example 16 (The Cauchy-Schwarz inequality for a weighted inner product)** Take the [inner product](#def-inner-product) ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} = 2 x_1 y_1 + x_2 y_2$ of [Example 3](#exm-weighted-inner-product), with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 3)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (4, -1)$. That example found ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} = 5$. Let $\mathopen{}\left\lVert\cdot\right\rVert\mathclose{}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}$ [denote](https://morrison-lab.github.io/mcs/chapters/expressions-algorithms.html#def-denotes) the [norm that this inner product induces](#def-induced-norm). Then
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}^2
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}
> && \text{(}\href{#eq-induced-norm}{\text{Equation~8}}\text{, squared)}
> \\
> &= 2 \cdot 1^2 + 3^2
> && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} \text{)}
> \\
> &= 11
> && \text{(square, multiply and add)}
> \end{aligned}
> \tag{13}$$
>
> and
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}^2
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}
> && \text{(}\href{#eq-induced-norm}{\text{Equation~8}}\text{, squared)}
> \\
> &= 2 \cdot 4^2 + (-1)^2
> && \text{(definition of } {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} \text{)}
> \\
> &= 33
> && \text{(square, multiply and add)}
> \end{aligned}
> \tag{14}$$
>
> so $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}\, \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} = \sqrt{11}\, \sqrt{33} \approx 19.05$, and $5 \le 19.05$, as [Theorem 5](#thm-cauchy-schwarz-inner-product) promises.

> **NOTE:**
>
> **Theorem 6 (An induced norm is a norm)** If $(V, {\mathopen{}\left\langle \cdot, \cdot\right\rangle\mathclose{}})$ is an [inner product space](#def-inner-product-space), then its [induced norm](#def-induced-norm)
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} = \sqrt{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}} \tag{15}$$
>
> is a [norm](#def-norm) on $V$.

> **NOTE:**
>
> *Proof*. We check the four properties of a [norm](#def-norm), for any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in V$ and any [scalar](linear-algebra-vectors.llms.md#def-scalar) $c$.
>
> **[Positivity](#def-norm-positivity).** The number ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}$ is at least $0$ by [positivity of the inner product](#def-inner-product-positivity), and a [square root](https://morrison-lab.github.io/mds/algebra-basics.html#def-square-root) is never negative.
>
> **[Definiteness](#def-norm-definiteness).** The square root of ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}$ is $0$ exactly when ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} = 0$, which holds exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ by [definiteness of the inner product](#def-inner-product-definiteness).
>
> **[Absolute homogeneity](#def-norm-absolute-homogeneity).**
>
> $$\begin{aligned}
> \mathopen{}\left\lVert c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> &= \sqrt{{\mathopen{}\left\langle c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}}
> && \text{(}\href{#eq-induced-norm}{\text{Equation~8}}\text{)}
> \\
> &= \sqrt{c\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}}
> && \text{(linearity in the first slot)}
> \\
> &= \sqrt{c\,{\mathopen{}\left\langle c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}}
> && \text{(symmetry)}
> \\
> &= \sqrt{c^2\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}}
> && \text{(linearity in the first slot)}
> \\
> &= \sqrt{c^2}\,\sqrt{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}}
> && \text{(square root of a product)}
> \\
> &= \mathopen{}\left|c\right|\mathclose{}\,\sqrt{{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}}}
> && \text{(} \sqrt{c^2} = \mathopen{}\left|c\right|\mathclose{} \text{)}
> \\
> &= \mathopen{}\left|c\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> && \text{(}\href{#eq-induced-norm}{\text{Equation~8}}\text{)}
> \end{aligned}
> \tag{16}$$
>
> **[Subadditivity](#def-norm-subadditivity).**
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> && \text{(}\href{#eq-induced-norm}{\text{Equation~8}}\text{, squared)}
> \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} + {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} + {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} + {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> && \text{(linearity in both slots)}
> \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rangle\mathclose{}} + 2\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} + {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}
> && \text{(symmetry)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(}\href{#eq-induced-norm}{\text{Equation~8}}\text{, squared)}
> \\
> &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,\mathopen{}\left|{\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}\right|\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(a number is at most its absolute value)}
> \\
> &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}^2 + 2\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}^2
> && \text{(}\href{#thm-cauchy-schwarz-inner-product}{\text{Theorem~5}}\text{)}
> \\
> &= \mathopen{}\left(\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}\right)\mathclose{}^2
> && \text{(factor the square)}
> \end{aligned}
> \tag{17}$$
>
> Both $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}$ and $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}$ are nonnegative, so taking square roots keeps the [inequality](https://morrison-lab.github.io/mcs/chapters/divisibility.html#def-inequality):
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} \tag{18}$$

> **NOTE:**
>
> **Example 17 (The norm that a weighted inner product induces)** The [inner product](#def-inner-product) ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rangle\mathclose{}}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} = 2 x_1 y_1 + x_2 y_2$ of [Example 3](#exm-weighted-inner-product) [induces](#def-induced-norm)
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} = \sqrt{2 x_1^2 + x_2^2} \tag{19}$$
>
> which is a [norm](#def-norm) by [Theorem 6](#thm-induced-norm-is-norm). For example, [subadditivity](#def-norm-subadditivity) holds for $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 3)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (4, -1)$, whose [sum](linear-algebra-vectors.llms.md#def-vector-addition) is $(5, 2)$. The norm of the sum is
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}
> &= \sqrt{2 \cdot 5^2 + 2^2}
> && \text{(}\href{#eq-weighted-induced-norm}{\text{Equation~19}}\text{)}
> \\
> &\approx 7.35
> && \text{(square, multiply and add, then take the root)}
> \end{aligned}
> \tag{20}$$
>
> and the sum of the norms is
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{c}}\vphantom{c}}}
> &= \sqrt{11} + \sqrt{33}
> && \text{(}\href{#eq-weighted-squared-norm-x}{\text{Equation~13}}\text{ and }\href{#eq-weighted-squared-norm-y}{\text{Equation~14}}\text{)}
> \\
> &\approx 9.06
> && \text{(take the roots and add)}
> \end{aligned}
> \tag{21}$$
>
> so the property reads $7.35 \le 9.06$.
>
> [Figure 1](#fig-weighted-unit-circle) draws the [vectors](linear-algebra-vectors.llms.md#def-column-vector) with norm 1. The factor 2 makes a step along the first axis count for more, so those vectors reach only $1 / \sqrt{2} \approx 0.71$ along that axis.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > angle <- seq(0, 2 * pi, length.out = 201)
> > unit_vectors <- tibble::tribble(
> >   ~norm, ~weight,
> >   "Euclidean", 1,
> >   "Weighted", 2
> > ) |>
> >   dplyr::reframe(
> >     x1 = cos(angle) / sqrt(weight),
> >     x2 = sin(angle),
> >     .by = c(norm, weight)
> >   ) |>
> >   labelled::set_variable_labels(
> >     norm = "Norm",
> >     x1 = "First entry",
> >     x2 = "Second entry"
> >   )
> >
> > norm_colors <- c(Euclidean = "#0072B2", Weighted = "#D55E00")
> > unit_vectors |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2, color = norm, linetype = norm) +
> >   ggplot2::geom_path() +
> >   ggplot2::scale_color_manual(values = norm_colors) +
> >   ggplot2::coord_fixed() +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > [![Two closed curves around the origin. The vectors with Euclidean norm 1 form a circle of radius 1. The vectors with weighted norm 1 form an ellipse inside it, which touches the circle at the top and bottom and reaches only 0.71 to the left and right.](linear-algebra-inner-products_files/figure-html/weighted-unit-circle-1.png)](linear-algebra-inner-products_files/figure-html/weighted-unit-circle-1.png "Figure 1: The vectors of norm 1 in \mathbb{R}^2, for the Euclidean norm and for the norm in Equation 19.")
> >
> > Figure 1: The [vectors](linear-algebra-vectors.llms.md#def-column-vector) of [norm](#def-norm) 1 in $\mathbb{R}^2$, for the [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm) and for the norm in [Equation 19](#eq-weighted-induced-norm).

> **NOTE:**
>
> **Definition 15 (Vector** $p$-norm ($\ell_p$ norm, $\ell_1$ norm, taxicab norm, Manhattan norm, $\ell_2$ norm, infinity norm)) For a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, \ldots, x_p) \in \mathbb{R}^p$ and any real number $k \ge 1$, the **vector** $p$-norm [\[12\]](#ref-wikipedia_lp_space) (or $\ell_p$ norm, traditionally named with parameter $p$ but denoted here with exponent $k$ to avoid clashing with the ambient vector dimension $p$) is:
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k \stackrel{\text{def}}{=}\mathopen{}\left(\sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}^k\right)\mathclose{}^{1/k}.$$
>
> The cases $k = 1$ and $k = 2$ are named the $\ell_1$ norm (also the **taxicab norm** or **Manhattan norm**) and the $\ell_2$ norm.

> **NOTE:**
>
> **Example 18 (Calculating** $\ell_1$, $\ell_2$, and $\ell_\infty$ norms) For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, -4) \in \mathbb{R}^2$:
>
> - $\ell_1$ norm:
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_1 &= \mathopen{}\left|3\right|\mathclose{} + \mathopen{}\left|-4\right|\mathclose{} \\
>   &= 3 + 4 \\
>   &= 7.
>   \end{aligned}$$
>
> - $\ell_2$ norm:
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_2 &= \sqrt{3^2 + (-4)^2} \\
>   &= \sqrt{9 + 16} \\
>   &= \sqrt{25} \\
>   &= 5.
>   \end{aligned}$$
>
> - $\ell_\infty$ norm:
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty &= \max(\mathopen{}\left|3\right|\mathclose{}, \mathopen{}\left|-4\right|\mathclose{}) \\
>   &= 4.
>   \end{aligned}$$
>
> Notice that $4 \le 5 \le 7$. For any vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$, the norms satisfy the chain of inequalities:
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_2 \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_1 \le \sqrt{p}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_2 \le p\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty.$$

> **NOTE:**
>
> *Remark 3* (Unit balls and regularization in machine learning). The unit ball in $\mathbb{R}^2$ under the $\ell_p$ norm is the set $\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2 : \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k \le 1\right\}\mathclose{}$:
>
> - For $k = 1$, the unit ball is a diamond (cross-polytope) with sharp vertices along the coordinate axes $(\pm 1, 0)$ and $(0, \pm 1)$.
> - For $k = 2$, the unit ball is the smooth round Euclidean unit disk.
> - For $k = \infty$, the unit ball is an axis-aligned square with vertices $(\pm 1, \pm 1)$.
>
> In regression and machine learning, adding an $\ell_1$ penalty (Lasso regularization) to an objective function encourages sparse solutions: the level curves of the loss function tend to make contact with the sharp corners of the $\ell_1$ unit ball on the coordinate axes, setting irrelevant feature weights exactly to zero. In contrast, the smooth spherical $\ell_2$ penalty (Ridge regularization) shrinks all weights toward zero without setting them exactly to zero.

> **NOTE:**
>
> **Theorem 7 (The** $\ell_{1}$ norm is the sum of the absolute values of the entries) For a [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, \ldots, x_p) \in \mathbb{R}^p$, the $\ell_{1}$ norm is the [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) of the [absolute values](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) of the entries:
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_1 = \sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}.
> \tag{22}$$

> **NOTE:**
>
> *Proof*. [Definition 15](#def-vector-p-norm) with $k = 1$ gives
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_1
> &= \mathopen{}\left(\sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}^1\right)\mathclose{}^{1/1}
> && \text{(definition)}
> \\
> &= \sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}
> && \text{(powers of } 1 \text{)}
> \end{aligned}
> \tag{23}$$

> **NOTE:**
>
> **Example 19 (The** $\ell_{1}$ norm of a vector with four entries)  
>
> For the [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, -2, 0, 5)$, [Theorem 7](#thm-l1-norm-sum) adds the [absolute values](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) of the entries:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_1
> &= \mathopen{}\left|1\right|\mathclose{} + \mathopen{}\left|-2\right|\mathclose{} + \mathopen{}\left|0\right|\mathclose{} + \mathopen{}\left|5\right|\mathclose{}
> \\
> &= 8.
> \end{aligned}
> \tag{24}$$

> **NOTE:**
>
> **Theorem 8 (The** $\ell_{2}$ norm is the Euclidean norm) For a [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, \ldots, x_p) \in \mathbb{R}^p$, the $\ell_{2}$ norm equals the [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm):
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_2 = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}.
> \tag{25}$$

> **NOTE:**
>
> *Proof*. [Definition 15](#def-vector-p-norm) with $k = 2$ gives
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_2
> &= \mathopen{}\left(\sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}^2\right)\mathclose{}^{1/2}
> && \text{(definition)}
> \\
> &= \sqrt{\sum_{i=1}^px_i^2}
> && \text{(} \mathopen{}\left|x_i\right|\mathclose{}^2 = x_i^2 \text{)}
> \\
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> && \text{(length)}
> \end{aligned}
> \tag{26}$$

> **NOTE:**
>
> **Example 20 (The** $\ell_{2}$ norm of a vector with three entries)  
>
> For the [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (2, -1, 2)$, the $\ell_{2}$ norm is the [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm) of the vector, as [Theorem 8](#thm-l2-norm-euclidean) says:
>
> $$\begin{aligned}
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_2
> &= \sqrt{2^2 + (-1)^2 + 2^2}
> && \text{(length)}
> \\
> &= \sqrt{9}
> && \text{(add)}
> \\
> &= 3
> && \text{(root)}
> \end{aligned}
> \tag{27}$$

> **NOTE:**
>
> **Definition 16 (Infinity norm (**$\ell_\infty$ norm, maximum norm, Chebyshev norm)) For a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, \ldots, x_p) \in \mathbb{R}^p$, the **infinity norm** [\[13\]](#ref-wikipedia_uniform_norm) (also the $\ell_\infty$ norm, **maximum norm**, or **Chebyshev norm**) is defined separately from the $p$-norms ([Definition 15](#def-vector-p-norm)) by
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty \stackrel{\text{def}}{=}\max_{1 \le i \le p} \mathopen{}\left|x_i\right|\mathclose{}.$$

> **NOTE:**
>
> **Theorem 9 (The vector** $p$-norm tends to the infinity norm as its exponent grows) For every [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$, the $p$-norm with exponent $k$ tends to the [infinity norm](#def-infinity-norm) as $k$ grows without bound:
>
> $$\lim_{k \to \infty} \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty.
> \tag{28}$$

> **NOTE:**
>
> *Proof*. If $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, every [norm](#def-norm) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is $0$.
>
> Otherwise, let $M = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty$. It is positive, and some entry $x_j$ has [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) $M$. Every term of $\sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}^k$ is at most $M^k$, and term $j$ equals $M^k$. So the [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) has a lower and an upper bound:
>
> $$\begin{aligned}
> M^k &\le \sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}^k
> \\
> \sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}^k &\le p\,M^k
> \end{aligned}
> \tag{29}$$
>
> Take the power $1/k$ of every side. That power keeps the order of nonnegative numbers. The results are
>
> $$\begin{aligned}
> M &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k
> \\
> \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k &\le p^{1/k} M
> \end{aligned}
> \tag{30}$$
>
> As $k$ grows, $p^{1/k} = {\operatorname{exp}\mathopen{}\left\{\frac{\ln p}{k}\right\}\mathclose{}}$ tends to $1$, so the upper bound tends to $M$. The norm lies between $M$ and that bound, so it tends to $M$ too.

> **NOTE:**
>
> **Example 21 (The** $\ell_{k}$ norm approaches the infinity norm as $k$ grows) Take the [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, -4)$ in $\mathbb{R}^2$. Its [infinity norm](#def-infinity-norm) is $4$. [Figure 2](#fig-vector-p-norm-limit) draws $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k$ for the exponents $k$ from $1$ to $12$. It falls from $7$ toward $4$, as [Theorem 9](#thm-vector-p-norm-limit) says.
>
> Show code
>
> ``` downlit
> tibble::tibble(exponents, norm_of_x) |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = exponents, y = norm_of_x) +
>   ggplot2::geom_hline(yintercept = largest_entry, linetype = "dashed") +
>   ggplot2::geom_line(linewidth = 0.8) +
>   ggplot2::expand_limits(y = 0) +
>   ggplot2::labs(x = "exponent k", y = "norm of the vector")
> ```
>
> > **NOTE:**
> >
> > [![A curve that falls as the exponent grows from 1 to 12. It is 7 at exponent 1, 5 at exponent 2, about 4.28 at exponent 4, and about 4.05 at exponent 8. A dashed horizontal line is at 4.](linear-algebra-inner-products_files/figure-html/fig-vector-p-norm-limit-1.png)](linear-algebra-inner-products_files/figure-html/fig-vector-p-norm-limit-1.png "Figure 2: The norm of (3, -4) with exponent k (solid) and its infinity norm, 4 (dashed).")
> >
> > Figure 2: The norm of $(3, -4)$ with exponent $k$ (solid) and its infinity norm, 4 (dashed).

> **NOTE:**
>
> **Theorem 10 (Every vector** $p$-norm is a norm) For every [real](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) exponent $k$ that is at least $1$, the [vector](#def-vector-p-norm) $p$-norm
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k = \mathopen{}\left(\sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}^k\right)\mathclose{}^{1/k}
> \tag{31}$$
>
> is a [norm](#def-norm) on $\mathbb{R}^p$.

> **NOTE:**
>
> *Proof*. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ be [vectors](linear-algebra-vectors.llms.md#def-column-vector) in $\mathbb{R}^p$, and let $c$ be a [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers).
>
> - *[Positivity](#def-norm-positivity) and [definiteness](#def-norm-definiteness).* No term $\mathopen{}\left|x_i\right|\mathclose{}^k$ is negative, so $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k$ is not negative. The [sum](https://morrison-lab.github.io/mds/algebra-sums.html#def-summation) of the terms is $0$ exactly when every term is $0$, and every term is $0$ exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.
>
> - *[Absolute homogeneity](#def-norm-absolute-homogeneity).*
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k
>   &= \mathopen{}\left(\sum_{i=1}^p\mathopen{}\left|c\,x_i\right|\mathclose{}^k\right)\mathclose{}^{1/k}
>   && \text{(definition)}
>   \\
>   &= \mathopen{}\left(\mathopen{}\left|c\right|\mathclose{}^k \sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}^k\right)\mathclose{}^{1/k}
>   && \text{(factor)}
>   \\
>   &= \mathopen{}\left|c\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k
>   && \text{(power } 1/k \text{)}
>   \end{aligned}
>   \tag{32}$$
>
> - *[Triangle inequality](#def-norm-subadditivity).* If $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ or $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, the two sides are equal. Otherwise, let $a = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k$ and $b = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_k$. Both numbers are positive. Scale the two vectors, and name the share of $a$ in $a + b$:
>
>   $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} &\stackrel{\text{def}}{=}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}/ a
>   \\
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} &\stackrel{\text{def}}{=}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}/ b
>   \\
>   \lambda &\stackrel{\text{def}}{=}\frac{a}{a + b}
>   \end{aligned}
>   \tag{33}$$
>
>   By absolute homogeneity, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ both have [norm](#def-vector-p-norm) $1$. Dividing $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ by $a + b$ gives a [weighted average](linear-algebra-vectors.llms.md#def-weighted-average) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$:
>
>   $$\frac{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}}{a + b} = \lambda\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + (1 - \lambda)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
>   \tag{34}$$
>
>   On the nonnegative numbers, the power function $s \mapsto s^k$ never falls, and its [graph](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) never lies above a [chord](https://morrison-lab.github.io/mds/algebra-convexity.html#def-chord), because its [second derivative](https://morrison-lab.github.io/mds/calculus-derivatives.html#def-second-derivative) $k (k - 1) s^{k - 2}$ is not negative at any positive $s$. So for each entry $i$,
>
>   $$\begin{aligned}
>   &\mathopen{}\left|\lambda u_i + (1 - \lambda) v_i\right|\mathclose{}^k
>   \\
>   &\quad\le \mathopen{}\left(\lambda \mathopen{}\left|u_i\right|\mathclose{} + (1 - \lambda) \mathopen{}\left|v_i\right|\mathclose{}\right)\mathclose{}^k
>   && \text{(never falls)}
>   \\
>   &\quad\le \lambda \mathopen{}\left|u_i\right|\mathclose{}^k + (1 - \lambda) \mathopen{}\left|v_i\right|\mathclose{}^k
>   && \text{(chord)}
>   \end{aligned}
>   \tag{35}$$
>
>   Add these [inequalities](https://morrison-lab.github.io/mcs/chapters/divisibility.html#def-inequality) over $i$. The numbers $\mathopen{}\left|u_i\right|\mathclose{}^k$ add to $1$, because $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}$ has norm $1$. The numbers $\mathopen{}\left|v_i\right|\mathclose{}^k$ add to $1$ for the same reason, so
>
>   $$\begin{aligned}
>   \mathopen{}\left\lVert\lambda\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} + (1 - \lambda)\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rVert\mathclose{}_k^k
>   &\le \lambda + (1 - \lambda)
>   \\
>   &= 1
>   \end{aligned}
>   \tag{36}$$
>
>   The left side of [Equation 34](#eq-vector-p-norm-average) therefore has norm at most $1$. Multiply by $a + b$, using absolute homogeneity:
>
>   $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_k \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_k + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_k
>   \tag{37}$$

> **NOTE:**
>
> **Example 22 (The triangle inequality for several exponents)** Take the [vectors](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, -4)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (-1, 5)$ in $\mathbb{R}^2$. Their [sum](linear-algebra-vectors.llms.md#def-vector-addition) is $(2, 1)$. [Figure 3](#fig-vector-p-norm-triangle) draws both sides of the [triangle inequality](#def-norm-subadditivity) for the exponents $k$ from $1$ to $12$. The [norm](#def-vector-p-norm) of the sum is the lower curve at every one of them, as [Theorem 10](#thm-vector-p-norm) says.
>
> Show code
>
> ``` downlit
> tibble::tibble(
>   exponent = rep(exponents, 2),
>   value = c(norm_of_sum, sum_of_norms),
>   side = rep(
>     c("norm of the sum", "sum of the norms"),
>     each = length(exponents)
>   )
> ) |>
>   ggplot2::ggplot() +
>   ggplot2::aes(x = exponent, y = value, linetype = side) +
>   ggplot2::geom_line(linewidth = 0.8) +
>   ggplot2::expand_limits(y = 0) +
>   ggplot2::labs(x = "exponent k", y = "value", linetype = NULL) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![Two curves that fall as the exponent grows from 1 to 12. The dashed curve, the sum of the two norms, falls from 13 to about 9. The solid curve, the norm of the sum, falls from 3 to about 2. It is far below the dashed curve everywhere.](linear-algebra-inner-products_files/figure-html/fig-vector-p-norm-triangle-1.png)](linear-algebra-inner-products_files/figure-html/fig-vector-p-norm-triangle-1.png "Figure 3: The norm of the sum of (3, -4) and (-1, 5) (solid) and the sum of their norms (dashed), for each exponent k.")
> >
> > Figure 3: The norm of the sum of $(3, -4)$ and $(-1, 5)$ (solid) and the sum of their norms (dashed), for each exponent $k$.

> **NOTE:**
>
> **Theorem 11 (The infinity norm is a norm)** The [infinity norm](#def-infinity-norm)
>
> $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty = \max_i \mathopen{}\left|x_i\right|\mathclose{}
> \tag{38}$$
>
> is a [norm](#def-norm) on $\mathbb{R}^p$.

> **NOTE:**
>
> *Proof*. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ be [vectors](linear-algebra-vectors.llms.md#def-column-vector) in $\mathbb{R}^p$, and let $c$ be a [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers).
>
> - *[Positivity](#def-norm-positivity) and [definiteness](#def-norm-definiteness).* No $\mathopen{}\left|x_i\right|\mathclose{}$ is negative. The largest of them is $0$ exactly when every entry is $0$.
>
> - *[Absolute homogeneity](#def-norm-absolute-homogeneity).* The entries of $c\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ have [absolute values](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) $\mathopen{}\left|c\right|\mathclose{}\,\mathopen{}\left|x_i\right|\mathclose{}$, and the largest of these numbers is $\mathopen{}\left|c\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty$.
>
> - *[Triangle inequality](#def-norm-subadditivity).* For each entry $i$,
>
>   $$\begin{aligned}
>   \mathopen{}\left|x_i + y_i\right|\mathclose{}
>   &\le \mathopen{}\left|x_i\right|\mathclose{} + \mathopen{}\left|y_i\right|\mathclose{}
>   && \text{(numbers)}
>   \\
>   &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_\infty
>   && \text{(largest)}
>   \end{aligned}
>   \tag{39}$$
>
>   The bound holds for every entry, so it holds for the largest one:
>
>   $$\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_\infty \le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_\infty + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_\infty
>   \tag{40}$$

> **NOTE:**
>
> **Example 23 (The triangle inequality for the infinity norm)**  
>
> Take the [vectors](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (3, -4)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (-1, 5)$ of [Example 22](#exm-vector-p-norm-triangle). Their [infinity norms](#def-infinity-norm) are $4$ and $5$, and the infinity norm of their [sum](linear-algebra-vectors.llms.md#def-vector-addition) $(2, 1)$ is $2$. The [triangle inequality](#def-norm-subadditivity) of [Theorem 11](#thm-infinity-norm-is-norm) holds:
>
> $$2 \le 4 + 5
> \tag{41}$$

> **NOTE:**
>
> **Definition 17 (City-block distance, Manhattan distance, taxicab distance,** $\ell_{1}$ distance) The **city-block distance** (also the **Manhattan distance**, the **taxicab distance**, or the $\ell_{1}$ distance) between two [vectors](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ in $\mathbb{R}^p$ is the $\ell_{1}$ norm of their difference [\[14\]](#ref-wikipedia_taxicab_geometry), [\[15\]](#ref-wiktionary_manhattan_distance), [\[16\]](#ref-wiktionary_taxicab_distance):
>
> $$d_1(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_1
> \tag{42}$$

> **NOTE:**
>
> *Remark 4* (The name “city-block distance”). Manhattan’s streets form a rectangular grid, and a taxi can follow only the streets [\[14\]](#ref-wikipedia_taxicab_geometry). So the taxi adds the blocks that it drives in one direction to those that it drives in the other direction, as the [city-block distance](#def-city-block-distance) adds the [absolute differences](https://morrison-lab.github.io/mds/algebra-basics.html#def-unsigned-difference) of the [coordinates](linear-algebra-bases.llms.md#def-coordinates).

> **NOTE:**
>
> **Example 24 (The city-block distance between two penguins)** The first two penguins in R’s `penguins` data [\[17\]](#ref-gorman2014penguins) have these measurements:
>
> > **NOTE:**
> >
> > |  | bill length | bill depth | flipper length |
> > |:---|---:|---:|---:|
> > | first penguin, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ | 39.1 | 18.7 | 181 |
> > | second penguin, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ | 39.5 | 17.4 | 186 |
> >
> > Table 1: Three measurements of two penguins, in millimeters
>
> The [city-block distance](#def-city-block-distance) between them adds the [absolute values](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) of the three differences:
>
> $$\begin{aligned}
> d_1(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_1
> && \text{(}\href{#eq-city-block-distance}{\text{Equation~42}}\text{)}
> \\
> &= \mathopen{}\left|39.1 - 39.5\right|\mathclose{} + \mathopen{}\left|18.7 - 17.4\right|\mathclose{} + \mathopen{}\left|181 - 186\right|\mathclose{}
> && \text{(}\href{#thm-l1-norm-sum}{\text{Theorem~7}}\text{)}
> \\
> &= 0.4 + 1.3 + 5
> && \text{(subtract)}
> \\
> &= 6.7
> && \text{(add)}
> \end{aligned}
> \tag{43}$$
>
> The [distance](#def-city-block-distance) is $6.7$ millimeters. [Figure 4](#fig-city-block-distance) lays the three [absolute differences](https://morrison-lab.github.io/mds/algebra-basics.html#def-unsigned-difference) end to end.
>
> Code: plot the three absolute differences
>
> ``` downlit
> measure_names <- c("bill length", "bill depth", "flipper length")
> gap_data <- tibble::tibble(
>   measure = measure_names,
>   gap = gaps
> ) |>
>   dplyr::mutate(measure = factor(measure, levels = measure_names)) |>
>   labelled::set_variable_labels(
>     gap = "total absolute difference (millimeters)"
>   )
> stack_order <- ggplot2::position_stack(reverse = TRUE)
> label_position <- ggplot2::position_stack(
>   vjust = 0.5,
>   reverse = TRUE
> )
>
> gap_data |>
>   ggplot2::ggplot() +
>   ggplot2::aes(
>     x = gap,
>     y = "",
>     fill = measure
>   ) +
>   ggplot2::geom_col(
>     position = stack_order,
>     width = 0.5
>   ) +
>   ggplot2::geom_text(
>     mapping = ggplot2::aes(label = gap),
>     position = label_position
>   ) +
>   ggplot2::scale_fill_brewer(palette = "Set2") +
>   ggplot2::labs(
>     y = NULL,
>     fill = NULL
>   ) +
>   ggplot2::theme(legend.position = "bottom")
> ```
>
> > **NOTE:**
> >
> > [![One horizontal bar from 0 to 6.7 millimeters, in three parts: bill length, 0.4, then bill depth, 1.3, then flipper length, 5, the longest part.](linear-algebra-inner-products_files/figure-html/fig-city-block-distance-1.png)](linear-algebra-inner-products_files/figure-html/fig-city-block-distance-1.png "Figure 4: The absolute differences between the two penguins, end to end. Their total length is the city-block distance, 6.7 millimeters.")
> >
> > Figure 4: The absolute differences between the two penguins, end to end. Their total length is the city-block distance, 6.7 millimeters.

> **NOTE:**
>
> **Definition 18 (Minkowski distance)** For a [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) $k \ge 1$, the **Minkowski distance** of order $k$ between two [vectors](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ in $\mathbb{R}^p$ is the [vector](#def-vector-p-norm) $p$-norm with exponent $k$ of their difference [\[18\]](#ref-wikipedia_minkowski_distance):
>
> $$d_k(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_k
> \tag{44}$$

> **NOTE:**
>
> *Remark 5* (The name “Minkowski distance”). The [Minkowski distance](#def-minkowski-distance) is named after the mathematician [Hermann Minkowski](https://en.wikipedia.org/wiki/Hermann_Minkowski) [\[18\]](#ref-wikipedia_minkowski_distance).

> **NOTE:**
>
> **Example 25 (Minkowski distances of several orders between two penguins)** The three measurements of the two penguins in [Example 24](#exm-city-block-distance) differ by $0.4$, $1.3$, and $5$ millimeters. Three [Minkowski distances](#def-minkowski-distance) between the penguins are:
>
> - **Order 1:** $0.4 + 1.3 + 5 = 6.7$, the [city-block distance](#def-city-block-distance).
> - **Order 2:** $\sqrt{0.4^2 + 1.3^2 + 5^2} \approx 5.18$, the [Euclidean distance](linear-algebra-orthogonality.llms.md#def-euclidean-distance).
> - **Order 4:** $\mathopen{}\left(0.4^4 + 1.3^4 + 5^4\right)\mathclose{}^{1/4} \approx 5.01$.
>
> [Figure 5](#fig-minkowski-distance) draws the [distance](#def-minkowski-distance) for every order from $1$ to $8$. In the figure, the distance falls as the order grows. It approaches the largest of the three [absolute differences](https://morrison-lab.github.io/mds/algebra-basics.html#def-unsigned-difference), $5$, as [Theorem 9](#thm-vector-p-norm-limit) says.
>
> Code: plot the distance against its order
>
> ``` downlit
> distances_by_order |>
>   ggplot2::ggplot() +
>   ggplot2::aes(
>     x = order,
>     y = distance
>   ) +
>   ggplot2::geom_hline(
>     yintercept = largest_gap,
>     linetype = "dashed"
>   ) +
>   ggplot2::geom_line(linewidth = 0.8) +
>   ggplot2::expand_limits(y = 0)
> ```
>
> > **NOTE:**
> >
> > [![A curve that falls as the order grows from 1 to 8. It is 6.7 at order 1, about 5.18 at order 2, and about 5.01 at order 4. A dashed horizontal line is at 5.](linear-algebra-inner-products_files/figure-html/fig-minkowski-distance-1.png)](linear-algebra-inner-products_files/figure-html/fig-minkowski-distance-1.png "Figure 5: The Minkowski distance between the two penguins for each order k (solid) and the largest difference, 5 millimeters (dashed).")
> >
> > Figure 5: The Minkowski distance between the two penguins for each order $k$ (solid) and the largest difference, 5 millimeters (dashed).

> **NOTE:**
>
> **Theorem 12 (The distance induced by a norm is a metric)** Let $\mathopen{}\left\lVert\cdot\right\rVert\mathclose{}$ be a [norm](#def-norm) on a [real vector space](linear-algebra-subspaces.llms.md#def-vector-space) $V$. The function $d : V \times V \to \mathbb{R}$ given by
>
> $$d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \stackrel{\text{def}}{=}\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}
> \tag{45}$$
>
> is a [metric](linear-algebra-orthogonality.llms.md#def-distance-metric) on $V$.

> **NOTE:**
>
> *Proof*. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ be vectors in $V$. The four properties of a [norm](#def-norm) give the three conditions of a [metric](linear-algebra-orthogonality.llms.md#def-distance-metric).
>
> [Positivity](#def-norm-positivity) and [definiteness](#def-norm-definiteness) give [Equation 3 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#eq-metric-zero): $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} = 0$ exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, that is, when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$.
>
> [Absolute homogeneity](#def-norm-absolute-homogeneity), with $c = -1$, gives [Equation 6 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#eq-metric-symmetric):
>
> $$\begin{aligned}
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}
> && \text{(}\href{#eq-norm-metric}{\text{Equation~45}}\text{)}
> \\
> &= \mathopen{}\left\lVert(-1)(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})\right\rVert\mathclose{}
> && \text{(} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (-1)(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \text{)}
> \\
> &= \mathopen{}\left|-1\right|\mathclose{}\,\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}
> && \text{(absolute homogeneity)}
> \\
> &= d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}).
> && \text{(} \mathopen{}\left|-1\right|\mathclose{} = 1 \text{, and }\href{#eq-norm-metric}{\text{Equation~45}}\text{)}
> \end{aligned}
> \tag{46}$$
>
> [Subadditivity](#def-norm-subadditivity) gives [Equation 8 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#eq-metric-triangle):
>
> $$\begin{aligned}
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}})
> &= \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rVert\mathclose{}
> && \text{(}\href{#eq-norm-metric}{\text{Equation~45}}\text{)}
> \\
> &= \mathopen{}\left\lVert(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}})\right\rVert\mathclose{}
> && \text{(add and subtract } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\text{)}
> \\
> &\le \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{} + \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}\right\rVert\mathclose{}
> && \text{(subadditivity)}
> \\
> &= d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}).
> && \text{(}\href{#eq-norm-metric}{\text{Equation~45}}\text{)}
> \end{aligned}
> \tag{47}$$

> **NOTE:**
>
> **Example 26 (The distance induced by the** $\ell_{1}$ norm) The $\ell_{1}$ norm $\mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\right\rVert\mathclose{}_1 = \sum_{i=1}^p\mathopen{}\left|x_i\right|\mathclose{}$ is a [norm](#def-norm) on $\mathbb{R}^p$, as [Theorem 10](#thm-vector-p-norm) shows. So by [Theorem 12](#thm-norm-metric), the [city-block distance](#def-city-block-distance) $d_1(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}_1$ is a [metric](linear-algebra-orthogonality.llms.md#def-distance-metric) on $\mathbb{R}^p$. It adds the [absolute differences](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) of the [coordinates](linear-algebra-bases.llms.md#def-coordinates), as a taxi does when it can drive only along a street grid.
>
> Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (0, 0)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}= (1, 1)$ in $\mathbb{R}^2$. Then
>
> $$\begin{aligned}
> d_1(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) &= \mathopen{}\left|0 - 1\right|\mathclose{} + \mathopen{}\left|0 - 0\right|\mathclose{} = 1,
> && \text{(}\href{#eq-norm-metric}{\text{Equation~45}}\text{)}
> \\
> d_1(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}) &= \mathopen{}\left|1 - 1\right|\mathclose{} + \mathopen{}\left|0 - 1\right|\mathclose{} = 1,
> && \text{(}\href{#eq-norm-metric}{\text{Equation~45}}\text{)}
> \\
> d_1(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}) &= \mathopen{}\left|0 - 1\right|\mathclose{} + \mathopen{}\left|0 - 1\right|\mathclose{} = 2.
> && \text{(}\href{#eq-norm-metric}{\text{Equation~45}}\text{)}
> \end{aligned}
> \tag{48}$$
>
> Here $d_1(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}) = d_1(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + d_1(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}})$, so [Equation 8 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#eq-metric-triangle) holds with equality: going from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ through $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is no longer than going straight. The [Euclidean distance](linear-algebra-orthogonality.llms.md#def-euclidean-distance) from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ is $\sqrt{2}$ instead. [Figure 6](#fig-norm-metric-l1) draws the three [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) and the two distances from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > l1_points <- tibble::tribble(
> >   ~x1, ~x2, ~label,
> >   0, 0, "x = (0, 0)",
> >   1, 0, "y = (1, 0)",
> >   1, 1, "z = (1, 1)"
> > ) |>
> >   labelled::set_variable_labels(
> >     x1 = "first coordinate",
> >     x2 = "second coordinate"
> >   )
> > l1_legs <- tibble::tribble(
> >   ~start1, ~start2, ~end1, ~end2, ~mid1, ~mid2, ~length, ~distance,
> >   0, 0, 1, 0, 0.5, -0.1, "1", "l1",
> >   1, 0, 1, 1, 1.12, 0.5, "1", "l1",
> >   0, 0, 1, 1, 0.38, 0.58, "sqrt(2) = 1.41", "Euclidean"
> > )
> >
> > l1_points |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2) +
> >   ggplot2::geom_point(size = 3) +
> >   ggplot2::geom_segment(
> >     data = l1_legs,
> >     mapping = ggplot2::aes(
> >       x = start1,
> >       y = start2,
> >       xend = end1,
> >       yend = end2,
> >       linetype = distance
> >     )
> >   ) +
> >   ggplot2::geom_label(
> >     mapping = ggplot2::aes(label = label),
> >     nudge_y = 0.14
> >   ) +
> >   ggplot2::geom_label(
> >     data = l1_legs,
> >     mapping = ggplot2::aes(x = mid1, y = mid2, label = length)
> >   ) +
> >   ggplot2::coord_fixed(clip = "off") +
> >   ggplot2::labs(linetype = NULL) +
> >   ggplot2::theme(legend.position = "bottom")
> > ```
> >
> > [![Three points on equal axes: x at (0, 0), y at (1, 0) and z at (1, 1). A dashed path runs from x right to y and then up to z, each leg labeled 1; its total length 2 is the l1 distance from x to z. A solid diagonal from x straight to z is labeled square root of 2, about 1.41, the Euclidean distance.](linear-algebra-inner-products_files/figure-html/norm-metric-l1-plot-1.png)](linear-algebra-inner-products_files/figure-html/norm-metric-l1-plot-1.png "Figure 6: The \ell_{1} distance from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} to \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} (dashed path, total length 2) and the Euclidean distance (solid diagonal, length \sqrt{2}), for the points \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} and \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} of Example 26.")
> >
> > Figure 6: The $\ell_{1}$ distance from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ (dashed path, total [length](linear-algebra-orthogonality.llms.md#def-euclidean-norm) $2$) and the [Euclidean distance](linear-algebra-orthogonality.llms.md#def-euclidean-distance) (solid diagonal, length $\sqrt{2}$), for the [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ of [Example 26](#exm-norm-metric-l1).

> **NOTE:**
>
> **Corollary 1 (Euclidean distance is a metric)** The [Euclidean distance](linear-algebra-orthogonality.llms.md#def-euclidean-distance) $d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = \mathopen{}\left\lVert\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\right\rVert\mathclose{}$ is a [metric](linear-algebra-orthogonality.llms.md#def-distance-metric) on $\mathbb{R}^p$. That is, [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ in $\mathbb{R}^p$:
>
> $$\begin{gathered}
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 0 \iff \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}},
> \\
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}),
> \\
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}) \le d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}).
> \end{gathered}
> \tag{49}$$

> **NOTE:**
>
> *Proof*. The [Euclidean norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm) is a [norm](#def-norm) on $\mathbb{R}^p$, by [Example 14](#exm-norm-euclidean). The [Euclidean distance](linear-algebra-orthogonality.llms.md#def-euclidean-distance) is the distance that this norm induces, by [Equation 11 in Orthogonality, Length, and Distance](linear-algebra-orthogonality.llms.md#eq-euclidean-distance). So [Theorem 12](#thm-norm-metric) applies.

> **NOTE:**
>
> **Example 27 (Checking the metric conditions at three points)** Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (0, 0)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}= (1, 1)$ in $\mathbb{R}^2$. The [Euclidean distances](linear-algebra-orthogonality.llms.md#def-euclidean-distance) between them are
>
> $$\begin{aligned}
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) &= \mathopen{}\left\lVert(-1, 0)\right\rVert\mathclose{} = 1,
> && \text{(}\href{linear-algebra-orthogonality.html#eq-euclidean-distance}{\text{Equation~11 in Orthogonality, Length, and Distance}}\text{)}
> \\
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}) &= \mathopen{}\left\lVert(0, -1)\right\rVert\mathclose{} = 1,
> && \text{(}\href{linear-algebra-orthogonality.html#eq-euclidean-distance}{\text{Equation~11 in Orthogonality, Length, and Distance}}\text{)}
> \\
> d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}) &= \mathopen{}\left\lVert(-1, -1)\right\rVert\mathclose{} = \sqrt{2}.
> && \text{(}\href{linear-algebra-orthogonality.html#eq-euclidean-distance}{\text{Equation~11 in Orthogonality, Length, and Distance}}\text{)}
> \end{aligned}
> \tag{50}$$
>
> Swapping the [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) changes the sign of each difference and not its [norm](linear-algebra-orthogonality.llms.md#def-euclidean-norm), so $d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 1$, as [Corollary 1](#cor-euclidean-distance-metric) says. The [triangle inequality](#thm-triangle-inequality) holds strictly: $d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}) = \sqrt{2} \approx 1.41$, which is less than $d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) + d(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}) = 2$. Going from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ through $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ is longer than going straight. [Figure 7](#fig-euclidean-distance-metric) draws the three points and the [lengths](linear-algebra-orthogonality.llms.md#def-euclidean-norm) of the three sides between them.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > corners <- tibble::tribble(
> >   ~x1, ~x2, ~label,
> >   0, 0, "x = (0, 0)",
> >   1, 0, "y = (1, 0)",
> >   1, 1, "z = (1, 1)"
> > ) |>
> >   labelled::set_variable_labels(
> >     x1 = "first coordinate",
> >     x2 = "second coordinate"
> >   )
> > sides <- tibble::tribble(
> >   ~start1, ~start2, ~end1, ~end2, ~mid1, ~mid2, ~length,
> >   0, 0, 1, 0, 0.5, -0.08, "1",
> >   1, 0, 1, 1, 1.1, 0.5, "1",
> >   0, 0, 1, 1, 0.4, 0.55, "sqrt(2) = 1.41"
> > )
> >
> > corners |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2) +
> >   ggplot2::geom_point(size = 3) +
> >   ggplot2::geom_segment(
> >     data = sides,
> >     mapping = ggplot2::aes(x = start1, y = start2, xend = end1, yend = end2)
> >   ) +
> >   ggplot2::geom_label(
> >     mapping = ggplot2::aes(label = label),
> >     nudge_y = 0.14
> >   ) +
> >   ggplot2::geom_label(
> >     data = sides,
> >     mapping = ggplot2::aes(x = mid1, y = mid2, label = length)
> >   ) +
> >   ggplot2::coord_fixed(clip = "off")
> > ```
> >
> > [![A right triangle on equal axes with corners x at (0, 0), y at (1, 0) and z at (1, 1). The side from x to y and the side from y to z are labeled 1. The diagonal side from x to z is labeled square root of 2, about 1.41, which is shorter than the two other sides together.](linear-algebra-inner-products_files/figure-html/euclidean-distance-metric-plot-1.png)](linear-algebra-inner-products_files/figure-html/euclidean-distance-metric-plot-1.png "Figure 7: The Euclidean distances between the points \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} and \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} of Example 27. The straight side from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} to \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} is shorter than the side from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} to \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} and the side from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}} to \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} together.")
> >
> > Figure 7: The [Euclidean distances](linear-algebra-orthogonality.llms.md#def-euclidean-distance) between the [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ of [Example 27](#exm-euclidean-distance-metric). The straight side from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ is shorter than the side from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ and the side from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ together.

# Definitions on this page

- [Definition 1 (Positivity)](#def-inner-product-positivity)
- [Definition 2 (Definiteness)](#def-inner-product-definiteness)
- [Definition 3 (Linearity in the first slot)](#def-inner-product-linearity)
- [Definition 4 (Symmetry)](#def-inner-product-symmetry)
- [Definition 5 (Inner product)](#def-inner-product)
- [Definition 6 (Inner product space)](#def-inner-product-space)
- [Definition 7 (Orthogonality in an inner product space)](#def-orthogonal-inner-product)
- [Definition 8 (Positivity, nonnegativity)](#def-norm-positivity)
- [Definition 9 (Definiteness, point-separating property)](#def-norm-definiteness)
- [Definition 10 (Absolute homogeneity)](#def-norm-absolute-homogeneity)
- [Definition 11 (Subadditivity, triangle inequality)](#def-norm-subadditivity)
- [Definition 12 (Norm)](#def-norm)
- [Definition 13 (Normed vector space, normed space)](#def-normed-vector-space)
- [Definition 14 (Induced norm (norm induced by an inner product))](#def-induced-norm)
- [Definition 15 (Vector](#def-vector-p-norm) $p$-norm ($\ell_p$ norm, $\ell_1$ norm, taxicab norm, Manhattan norm, $\ell_2$ norm, infinity norm))
- [Definition 16 (Infinity norm (](#def-infinity-norm)$\ell_\infty$ norm, maximum norm, Chebyshev norm))
- [Definition 17 (City-block distance, Manhattan distance, taxicab distance,](#def-city-block-distance) $\ell_{1}$ distance)
- [Definition 18 (Minkowski distance)](#def-minkowski-distance)

Back to top

## References

\[1\]

Wikipedia contributors, “Inner product space — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Inner_product_space>

\[2\]

S. Axler, *Linear algebra done right*, 4th ed. in Undergraduate texts in mathematics. Springer, 2024. doi: [10.1007/978-3-031-41026-0](https://doi.org/10.1007/978-3-031-41026-0).

\[3\]

S. Banerjee and A. Roy, *Linear algebra and matrix analysis for statistics*, vol. 181. Crc Press Boca Raton, 2014. Available: <https://www.routledge.com/Linear-Algebra-and-Matrix-Analysis-for-Statistics/Banerjee-Roy/p/book/9781420095388>

\[4\]

H. Zhou, “Vectors.” Lecture notes for Biostat 216, Mathematical Methods for Biostatistics, University of California, Los Angeles, 2024. Accessed: Oct. 05, 2026. \[Online\]. Available: <https://ucla-biostat-216.github.io/2024fall/slides/02-vector/02-vector.html>

\[5\]

Wikipedia contributors, “Pythagorean theorem — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Pythagorean_theorem>

\[6\]

Wikipedia contributors, “Cauchy–schwarz inequality — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Cauchy%E2%80%93Schwarz_inequality>

\[7\]

Wikipedia contributors, “Triangle inequality — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Triangle_inequality>

\[8\]

Wikipedia contributors, “Norm (mathematics) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Norm_(mathematics)>

\[9\]

Wiktionary contributors, “Norm — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/norm>

\[10\]

Wikipedia contributors, “Normed vector space — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Normed_vector_space>

\[11\]

Wiktionary contributors, “Normed vector space — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/normed_vector_space>

\[12\]

Wikipedia contributors, “Lp space — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Lp_space>

\[13\]

Wikipedia contributors, “Uniform norm — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Uniform_norm>

\[14\]

Wikipedia contributors, “Taxicab geometry — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Taxicab_geometry>

\[15\]

Wiktionary contributors, “Manhattan distance — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/Manhattan_distance>

\[16\]

Wiktionary contributors, “Taxicab distance — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/taxicab_distance>

\[17\]

K. B. Gorman, T. D. Williams, and W. R. Fraser, “Ecological sexual dimorphism and environmental variability within a community of Antarctic penguins (genus Pygoscelis),” *PLoS ONE*, vol. 9, no. 3, p. e90081, 2014, doi: [10.1371/journal.pone.0090081](https://doi.org/10.1371/journal.pone.0090081).

\[18\]

Wikipedia contributors, “Minkowski distance — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Minkowski_distance>
