# Complex Vectors and Matrices

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-23 06:02:41 (PST)

> **NOTE:**
>
> **Definition 1 (Complex vector)** A **complex vector** of length $p$ is a column vector whose entries are [complex numbers](https://morrison-lab.github.io/mds/algebra-complex.html#def-complex-number); the set of all of them is denoted $\mathbb{C}^p$.

> **NOTE:**
>
> **Definition 2 (Complex matrix)** A **complex matrix** of size $m \times n$ is a matrix with complex entries; the set of all of them is denoted $\mathbb{C}^{m \times n}$.

> **NOTE:**
>
> **Example 1 (A complex vector and its conjugate)** $$\underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}}_{3 \times 1} = \begin{bmatrix} 1 + i \\ 2 \\ -3\,i \end{bmatrix} \in \mathbb{C}^3,
> \qquad
> \underbrace{\overline{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}}}_{3 \times 1} = \begin{bmatrix} 1 - i \\ 2 \\ 3\,i \end{bmatrix}.$$
>
> The real entry $2$ is its own conjugate. Every real vector is also a complex vector, since each real number $a$ is the complex number $a + 0\,i$, so $\mathbb{R}^p$ is a subset of $\mathbb{C}^p$.

> **NOTE:**
>
> **Definition 3 (Complex conjugate of a complex vector or matrix)** The **complex conjugate** of a complex vector or matrix takes the [complex conjugate](https://morrison-lab.github.io/mds/algebra-complex.html#def-complex-conjugate) of each entry: $(\overline{\mathbf{A}})_{jk} \stackrel{\text{def}}{=}\overline{a_{jk}}$.

> **NOTE:**
>
> **Definition 4 (Conjugate transpose, Hermitian adjoint, Hermitian conjugate, transjugate)** The **conjugate transpose** [\[1\]](#ref-wikipedia_conjugate_transpose) (also called the **Hermitian adjoint**, **Hermitian conjugate**, or **transjugate**) of an $m \times n$ complex matrix $\mathbf{A}$ is the $n \times m$ matrix $\mathbf{A}^{\mathsf{H}}$ obtained by transposing $\mathbf{A}$ and then taking the complex conjugate of each entry:
>
> $$(\mathbf{A}^{\mathsf{H}})_{jk} \stackrel{\text{def}}{=}\overline{a_{kj}}
> \quad \text{for } j \in \{1, \ldots, n\},\ k \in \{1, \ldots, m\}.$$

> **NOTE:**
>
> *Remark 1* (Notation for the conjugate transpose). The operation is denoted variously across mathematics and physics: $\mathbf{A}^*$ in pure mathematics (Axler [\[2\]](#ref-axler2024linear), Definition 7.7, p. 231), $\mathbf{A}^{\dagger}$ (“$A$-dagger”) in physics and quantum mechanics, and $\mathbf{A}^{\mathsf{H}}$ in engineering, numerical linear algebra, and statistics. These notes write $\mathbf{A}^{\mathsf{H}}$ because $^*$ is reserved for optimal points (as in $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}^*$) and $^{\dagger}$ frequently denotes the Moore-Penrose pseudoinverse in the broader literature.
>
> The Hermitian adjoint matrix should not be confused with the classical *adjugate matrix* (the transpose of the matrix of cofactors), which older texts occasionally referred to as the “adjoint.”

> **NOTE:**
>
> **Example 2 (The conjugate transpose of a** $2 \times 3$ matrix) For
>
> $$\underbrace{\mathbf{A}}_{2 \times 3} =
> \begin{bmatrix}
> 1 + i & 2 & 0 \\
> -i & 3 - 2\,i & 4
> \end{bmatrix},$$
>
> transposing gives a $3 \times 2$ matrix, and conjugating each of its entries gives
>
> $$\underbrace{\mathbf{A}^{\mathsf{H}}}_{3 \times 2} =
> \begin{bmatrix}
> 1 - i & i \\
> 2 & 3 + 2\,i \\
> 0 & 4
> \end{bmatrix}.$$
>
> For instance,
>
> $$\begin{aligned}
> (\mathbf{A}^{\mathsf{H}})_{12} &= \overline{a_{21}} \\
> &= \overline{-i} \\
> &= i.
> \end{aligned}$$
>
> The transpose alone would have $-i$ in that position, so for a matrix with an entry that is not real, $\mathbf{A}^{\mathsf{H}}$ and ${\mathbf{A}}^{\top}$ differ. For a real matrix, conjugating changes nothing, so $\mathbf{A}^{\mathsf{H}} = {\mathbf{A}}^{\top}$.

> **NOTE:**
>
> *Remark 2* (Conjugate transpose of a complex vector). The conjugate transpose of a column vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} \in \mathbb{C}^p$ is the $1 \times p$ row vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}^{\mathsf{H}} = [\overline{z_1},\; \ldots,\; \overline{z_p}]$.

> **NOTE:**
>
> **Theorem 1 (Properties of the Hermitian adjoint)** Let $\mathbf{A}$ and $\mathbf{B}$ be complex matrices of compatible dimensions, and let $c \in \mathbb{C}$ be a scalar. The Hermitian adjoint ([Definition 4](#def-conjugate-transpose)) satisfies:
>
> 1.  **Involution**: $$(\mathbf{A}^{\mathsf{H}})^{\mathsf{H}} = \mathbf{A}$$
> 2.  **Additivity**: $$(\mathbf{A} + \mathbf{B})^{\mathsf{H}} = \mathbf{A}^{\mathsf{H}} + \mathbf{B}^{\mathsf{H}}$$
> 3.  **Conjugate-homogeneity**: $$(c\,\mathbf{A})^{\mathsf{H}} = \overline{c}\,\mathbf{A}^{\mathsf{H}}$$
> 4.  **Reversal of products**: $$(\mathbf{A}\mathbf{B})^{\mathsf{H}} = \mathbf{B}^{\mathsf{H}}\mathbf{A}^{\mathsf{H}}$$
>
> If $\mathbf{A}$ is invertible, then $\mathbf{A}^{\mathsf{H}}$ is also invertible, and
>
> $$(\mathbf{A}^{\mathsf{H}})^{-1} = (\mathbf{A}^{-1})^{\mathsf{H}}.$$

> **NOTE:**
>
> *Proof*. Properties 1-3 follow directly from entrywise conjugation and transposition:
>
> - For involution:
>
>   $$\begin{aligned}
>   [(\mathbf{A}^{\mathsf{H}})^{\mathsf{H}}]_{jk} &= \overline{(\mathbf{A}^{\mathsf{H}})_{kj}} \\
>   &= \overline{\overline{a_{jk}}} \\
>   &= a_{jk}.
>   \end{aligned}$$
>
> - For additivity:
>
>   $$\begin{aligned}
>   [(\mathbf{A} + \mathbf{B})^{\mathsf{H}}]_{jk} &= \overline{(\mathbf{A} + \mathbf{B})_{kj}} \\
>   &= \overline{a_{kj} + b_{kj}} \\
>   &= \overline{a_{kj}} + \overline{b_{kj}} \\
>   &= (\mathbf{A}^{\mathsf{H}})_{jk} + (\mathbf{B}^{\mathsf{H}})_{jk}.
>   \end{aligned}$$
>
> - For conjugate-homogeneity:
>
>   $$\begin{aligned}
>   [(c\,\mathbf{A})^{\mathsf{H}}]_{jk} &= \overline{(c\,\mathbf{A})_{kj}} \\
>   &= \overline{c\,a_{kj}} \\
>   &= \overline{c}\,\overline{a_{kj}} \\
>   &= \overline{c}\,(\mathbf{A}^{\mathsf{H}})_{jk}.
>   \end{aligned}$$
>
>   Unlike the real transpose where ${(c\,\mathbf{A})}^{\top} = c\,{\mathbf{A}}^{\top}$, scaling conjugates the scalar.
>
> For property 4 (reversal of products), let $\mathbf{A}$ be an $m \times k$ matrix and $\mathbf{B}$ a $k \times n$ matrix. Entry $(i, j)$ of the product’s Hermitian adjoint (for $i \in \{1, \ldots, n\}$ and $j \in \{1, \ldots, m\}$) is:
>
> $$\begin{aligned}
> [(\mathbf{A}\mathbf{B})^{\mathsf{H}}]_{ij}
> &= \overline{(\mathbf{A}\mathbf{B})_{ji}}
> && \text{(}\href{#def-conjugate-transpose}{\text{Definition~4}}\text{)}
> \\
> &= \overline{\sum_{s=1}^{k} a_{js}\,b_{si}}
> && \text{(definition of matrix multiplication)}
> \\
> &= \sum_{s=1}^{k} \overline{a_{js}}\,\overline{b_{si}}
> && \text{(conjugate of sums and products)}
> \\
> &= \sum_{s=1}^{k} \overline{b_{si}}\,\overline{a_{js}}
> && \text{(complex multiplication is commutative)}
> \\
> &= \sum_{s=1}^{k} (\mathbf{B}^{\mathsf{H}})_{is}\,(\mathbf{A}^{\mathsf{H}})_{sj}
> && \text{(}\href{#def-conjugate-transpose}{\text{Definition~4}}\text{)}
> \\
> &= (\mathbf{B}^{\mathsf{H}}\mathbf{A}^{\mathsf{H}})_{ij}
> && \text{(definition of matrix multiplication)}.
> \end{aligned}$$
>
> For the inverse, applying property 4 to $\mathbf{A}\mathbf{A}^{-1} = \mathbf{I}$ gives:
>
> $$\begin{aligned}
> (\mathbf{A}^{-1})^{\mathsf{H}}\mathbf{A}^{\mathsf{H}}
> &= (\mathbf{A}\mathbf{A}^{-1})^{\mathsf{H}} \\
> &= \mathbf{I}^{\mathsf{H}} \\
> &= \mathbf{I},
> \end{aligned}$$
>
> so $(\mathbf{A}^{\mathsf{H}})^{-1} = (\mathbf{A}^{-1})^{\mathsf{H}}$.

> **NOTE:**
>
> **Theorem 2 (The adjoint property for inner products)** Let $\mathbf{A}$ be an $m \times n$ complex matrix. Under the standard inner product on complex Euclidean space, ${\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}} \stackrel{\text{def}}{=}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}^{\mathsf{H}}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$,
>
> $${\mathopen{}\left\langle \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathbf{A}^{\mathsf{H}}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}}
> \quad \text{for all } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}} \in \mathbb{C}^n \text{ and } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in \mathbb{C}^m.$$

> **NOTE:**
>
> *Proof*. By the definition of the standard complex inner product and the product rule for the Hermitian adjoint ([Theorem 1](#thm-hermitian-adjoint-properties)):
>
> $$\begin{aligned}
> {\mathopen{}\left\langle \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}}
> &= (\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}})^{\mathsf{H}}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
> && \text{(definition of standard inner product)}
> \\
> &= (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}^{\mathsf{H}}\mathbf{A}^{\mathsf{H}})\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
> && \text{(}\href{#thm-hermitian-adjoint-properties}{\text{Theorem~1}}\text{, reversal of products)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}^{\mathsf{H}}(\mathbf{A}^{\mathsf{H}}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}})
> && \text{(associativity of matrix multiplication)}
> \\
> &= {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathbf{A}^{\mathsf{H}}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}}
> && \text{(definition of standard inner product)}.
> \end{aligned}$$

> **NOTE:**
>
> *Remark 3* (Where the name “adjoint” comes from). This identity is the origin of the name **adjoint**: in functional analysis and operator theory, the *adjoint* of a linear map $T: V \to W$ between inner product spaces is defined as the unique operator $T^*: W \to V$ satisfying ${\mathopen{}\left\langle T\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, T^*\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}}$ (Axler [\[2\]](#ref-axler2024linear), Definition 7.1, p. 226). When $V$ and $W$ are finite-dimensional spaces equipped with their standard orthonormal bases, the matrix representing the adjoint operator $T^*$ is precisely the Hermitian adjoint matrix $\mathbf{A}^{\mathsf{H}}$ (Axler [\[2\]](#ref-axler2024linear), Proposition 7.9, p. 231).

> **NOTE:**
>
> **Theorem 3 (**$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}^{\mathsf{H}}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$ is a sum of squared absolute values) For every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} \in \mathbb{C}^p$,
>
> $$\underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}^{\mathsf{H}}}_{1 \times p}\,\underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}}_{p \times 1} = \sum_{j=1}^p\mathopen{}\left|z_j\right|\mathclose{}^2,$$
>
> which is a nonnegative real number, and is $0$ only when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_{p \times 1}$.

> **NOTE:**
>
> *Proof*. The last step uses the [identity for a complex number times its conjugate](https://morrison-lab.github.io/mds/algebra-complex.html#thm-conj-product).
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}^{\mathsf{H}}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}
> &= \sum_{j=1}^p\overline{z_j}\,z_j
> && \text{(}\href{#def-conjugate-transpose}{\text{Definition~4}}\text{, and the row-times-column product)}
> \\
> &= \sum_{j=1}^pz_j\,\overline{z_j}
> && \text{(complex multiplication is commutative)}
> \\
> &= \sum_{j=1}^p\mathopen{}\left|z_j\right|\mathclose{}^2
> && \text{(a number times its conjugate)}
> \end{aligned}$$
>
> By the definition of the [absolute value](https://morrison-lab.github.io/mds/algebra-complex.html#def-complex-modulus), each $\mathopen{}\left|z_j\right|\mathclose{}^2 = (\operatorname{Re} z_j)^2 + (\operatorname{Im} z_j)^2$ is a nonnegative real number, so their sum is too. A sum of nonnegative numbers is $0$ only when every term is $0$, and $\mathopen{}\left|z_j\right|\mathclose{}^2 = 0$ only when
>
> $$\begin{aligned}
> \operatorname{Re} z_j &= \operatorname{Im} z_j \\
> &= 0,
> \end{aligned}$$
>
> that is, when $z_j = 0$.

> **NOTE:**
>
> **Example 3 (Computing** $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}^{\mathsf{H}}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}$) Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} = {(1 + i, 2)}^{\top}$. By [Theorem 3](#thm-zhz-sum-squares),
>
> $$\begin{aligned}
> \underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}^{\mathsf{H}}}_{1 \times 2}\,\underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}}_{2 \times 1}
> &= \mathopen{}\left|1 + i\right|\mathclose{}^2 + \mathopen{}\left|2\right|\mathclose{}^2
> && \text{(}\href{#thm-zhz-sum-squares}{\text{Theorem~3}}\text{)}
> \\
> &= (1^2 + 1^2) + (2^2 + 0^2)
> && \text{(definition of the absolute value, squared)}
> \\
> &= 2 + 4
> && \text{(add inside each group)}
> \\
> &= 6
> && \text{(add)}
> \end{aligned}$$
>
> Multiplying out directly gives the same number: $\overline{2} \cdot 2 = 4$, and
>
> $$\begin{aligned}
> \overline{(1 + i)}\,(1 + i)
> &= (1 - i)(1 + i)
> && \text{(conjugate)}
> \\
> &= 1 + i - i - i^2
> && \text{(distribute)}
> \\
> &= 1 - i^2
> && \text{(cancel } i \text{)}
> \\
> &= 2
> && \text{(} i^2 = -1 \text{)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 4 (Why complex vectors use the conjugate transpose)** For a real vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}}^{\top}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \sum_{j=1}^px_j^2$ is $0$ only when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is the zero vector. The same formula fails for complex vectors. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} = {(1, i)}^{\top}$. Then
>
> $$\begin{aligned}
> \underbrace{{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}}^{\top}}_{1 \times 2}\,\underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}}_{2 \times 1}
> &= 1 \cdot 1 + i \cdot i
> && \text{(multiply entry by entry and add)}
> \\
> &= 1 + i^2
> && \text{(multiply)}
> \\
> &= 0
> && \text{(} i^2 = -1 \text{)}
> \end{aligned}$$
>
> although $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}} \neq \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}_{2 \times 1}$. Using the conjugate transpose instead,
>
> $$\begin{aligned}
> \underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}^{\mathsf{H}}}_{1 \times 2}\,\underbrace{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{z}}\vphantom{z}}}_{2 \times 1}
> &= \overline{1} \cdot 1 + \overline{i} \cdot i
> && \text{(}\href{#def-conjugate-transpose}{\text{Definition~4}}\text{)}
> \\
> &= 1 + (-i) \cdot i
> && \text{(conjugate each entry)}
> \\
> &= 1 - i^2
> && \text{(multiply)}
> \\
> &= 2
> && \text{(} i^2 = -1 \text{)}
> \end{aligned}$$
>
> which is positive, as [Theorem 3](#thm-zhz-sum-squares) guarantees.

> **NOTE:**
>
> **Definition 5 (Hermitian matrix, self-adjoint matrix)** A [square](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) [complex matrix](#def-complex-matrix) $\mathbf{A} \in \mathbb{C}^{n \times n}$ is **Hermitian** [\[3\]](#ref-wikipedia_hermitian_matrix) (or **self-adjoint**) if it equals its conjugate transpose ([Definition 4](#def-conjugate-transpose)):
>
> $$\mathbf{A}^{\mathsf{H}} = \mathbf{A}.$$

> **NOTE:**
>
> *Remark 4* (Why “self-adjoint”). The term *self-adjoint* comes directly from [Theorem 2](#thm-adjoint-inner-product): when $\mathbf{A}$ is Hermitian, ${\mathopen{}\left\langle \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}} = {\mathopen{}\left\langle \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\right\rangle\mathclose{}}$ for all $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{u}}\vphantom{u}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in \mathbb{C}^n$. The linear operator moves across the inner product without change.

> **NOTE:**
>
> **Example 5 (A Hermitian matrix)** $$\underbrace{\mathbf{A}}_{2 \times 2} =
> \begin{bmatrix}
> 2 & 1 - i \\
> 1 + i & 3
> \end{bmatrix}$$
>
> is Hermitian: transposing swaps the off-diagonal entries, and conjugating turns $1 + i$ back into $1 - i$ and $1 - i$ back into $1 + i$, so $\mathbf{A}^{\mathsf{H}} = \mathbf{A}$. The diagonal entries of a Hermitian matrix must be real, because $a_{jj} = \overline{a_{jj}}$, and only a real number is its own conjugate: if $a + b\,i = a - b\,i$, then the imaginary parts give $b = -b$, so $b = 0$.
>
> Every real symmetric matrix is Hermitian, because for a real matrix $\mathbf{A}^{\mathsf{H}} = {\mathbf{A}}^{\top}$.

> **NOTE:**
>
> **Example 6 (A symmetric complex matrix that is not Hermitian)** $$\underbrace{\mathbf{B}}_{2 \times 2} =
> \begin{bmatrix}
> 0 & i \\
> i & 0
> \end{bmatrix}$$
>
> is symmetric, ${\mathbf{B}}^{\top} = \mathbf{B}$, but it is not Hermitian:
>
> $$\underbrace{\mathbf{B}^{\mathsf{H}}}_{2 \times 2} =
> \begin{bmatrix}
> 0 & -i \\
> -i & 0
> \end{bmatrix}
> \neq \mathbf{B}.$$

> **NOTE:**
>
> **Definition 6 (Skew-Hermitian matrix, anti-Hermitian matrix)** A [square](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) [complex matrix](#def-complex-matrix) $\mathbf{A} \in \mathbb{C}^{n \times n}$ is **skew-Hermitian** [\[4\]](#ref-wikipedia_skew_hermitian_matrix) (or **anti-Hermitian**) if it equals the negative of its conjugate transpose ([Definition 4](#def-conjugate-transpose)):
>
> $$\mathbf{A}^{\mathsf{H}} = -\mathbf{A}.$$

> **NOTE:**
>
> *Remark 5* (The diagonal of a skew-Hermitian matrix).
>
> Every entry of a skew-Hermitian matrix satisfies $a_{jk} = -\overline{a_{kj}}$. In particular, its diagonal entries satisfy $a_{jj} = -\overline{a_{jj}}$, which means
>
> $$\begin{aligned}
> a_{jj} + \overline{a_{jj}} &= 2\operatorname{Re}(a_{jj}) \\
> &= 0.
> \end{aligned}$$
>
> Therefore, every diagonal entry of a skew-Hermitian matrix must be purely imaginary (or zero). For example, $a_{jj} = 3\,i$ works, since
>
> $$\begin{aligned}
> -\overline{3\,i} &= -(-3\,i) \\
> &= 3\,i,
> \end{aligned}$$
>
> but $a_{jj} = 3$ does not, since $-\overline{3} = -3$.

> **NOTE:**
>
> **Example 7 (A skew-Hermitian matrix)** The matrix
>
> $$\mathbf{A} =
> \begin{bmatrix}
> 2\,i & 1 + i \\
> -1 + i & 0
> \end{bmatrix}$$
>
> is skew-Hermitian: transposing and conjugating gives
>
> $$\begin{aligned}
> \mathbf{A}^{\mathsf{H}}
> &=
> \begin{bmatrix}
> \overline{2\,i} & \overline{-1 + i} \\
> \overline{1 + i} & \overline{0}
> \end{bmatrix} \\
> &=
> \begin{bmatrix}
> -2\,i & -1 - i \\
> 1 - i & 0
> \end{bmatrix} \\
> &= -\mathbf{A}.
> \end{aligned}$$
>
> Its diagonal entries $2\,i$ and $0$ are purely imaginary.

> **NOTE:**
>
> **Theorem 4 (Hermitian and skew-Hermitian decomposition)** Every square complex matrix $\mathbf{A} \in \mathbb{C}^{n \times n}$ can be uniquely expressed as the sum of a Hermitian matrix $\mathbf{H}$ ([Definition 5](#def-hermitian-matrix)) and a skew-Hermitian matrix $\mathbf{S}$ ([Definition 6](#def-skew-hermitian-matrix)):
>
> $$\mathbf{A} = \mathbf{H} + \mathbf{S},$$
>
> where
>
> $$\mathbf{H} = \frac{\mathbf{A} + \mathbf{A}^{\mathsf{H}}}{2}
> \quad \text{and} \quad
> \mathbf{S} = \frac{\mathbf{A} - \mathbf{A}^{\mathsf{H}}}{2}.$$

> **NOTE:**
>
> *Proof*. **Existence**: Define $\mathbf{H} = \frac{1}{2}(\mathbf{A} + \mathbf{A}^{\mathsf{H}})$ and $\mathbf{S} = \frac{1}{2}(\mathbf{A} - \mathbf{A}^{\mathsf{H}})$. Their sum is:
>
> $$\begin{aligned}
> \mathbf{H} + \mathbf{S}
> &= \frac{\mathbf{A} + \mathbf{A}^{\mathsf{H}}}{2} + \frac{\mathbf{A} - \mathbf{A}^{\mathsf{H}}}{2} \\
> &= \frac{2\mathbf{A}}{2} \\
> &= \mathbf{A}.
> \end{aligned}$$
>
> Applying the properties of the Hermitian adjoint ([Theorem 1](#thm-hermitian-adjoint-properties)):
>
> $$\begin{aligned}
> \mathbf{H}^{\mathsf{H}}
> &= \mathopen{}\left(\frac{\mathbf{A} + \mathbf{A}^{\mathsf{H}}}{2}\right)\mathclose{}^{\mathsf{H}} \\
> &= \frac{\mathbf{A}^{\mathsf{H}} + (\mathbf{A}^{\mathsf{H}})^{\mathsf{H}}}{2} \\
> &= \frac{\mathbf{A}^{\mathsf{H}} + \mathbf{A}}{2} \\
> &= \mathbf{H},
> \\
> \mathbf{S}^{\mathsf{H}}
> &= \mathopen{}\left(\frac{\mathbf{A} - \mathbf{A}^{\mathsf{H}}}{2}\right)\mathclose{}^{\mathsf{H}} \\
> &= \frac{\mathbf{A}^{\mathsf{H}} - (\mathbf{A}^{\mathsf{H}})^{\mathsf{H}}}{2} \\
> &= \frac{\mathbf{A}^{\mathsf{H}} - \mathbf{A}}{2} \\
> &= -\mathbf{S}.
> \end{aligned}$$
>
> Thus $\mathbf{H}$ is Hermitian and $\mathbf{S}$ is skew-Hermitian.
>
> **Uniqueness**: Suppose $\mathbf{A} = \mathbf{H}' + \mathbf{S}'$ with $(\mathbf{H}')^{\mathsf{H}} = \mathbf{H}'$ and $(\mathbf{S}')^{\mathsf{H}} = -\mathbf{S}'$. Taking the Hermitian adjoint of both sides yields:
>
> $$\begin{aligned}
> \mathbf{A}^{\mathsf{H}}
> &= (\mathbf{H}' + \mathbf{S}')^{\mathsf{H}} \\
> &= (\mathbf{H}')^{\mathsf{H}} + (\mathbf{S}')^{\mathsf{H}} \\
> &= \mathbf{H}' - \mathbf{S}'.
> \end{aligned}$$
>
> Adding $\mathbf{A} = \mathbf{H}' + \mathbf{S}'$ and $\mathbf{A}^{\mathsf{H}} = \mathbf{H}' - \mathbf{S}'$ gives $\mathbf{A} + \mathbf{A}^{\mathsf{H}} = 2\mathbf{H}'$, so
>
> $$\begin{aligned}
> \mathbf{H}' &= \frac{1}{2}(\mathbf{A} + \mathbf{A}^{\mathsf{H}}) \\
> &= \mathbf{H}.
> \end{aligned}$$
>
> Subtracting the two equations gives $\mathbf{A} - \mathbf{A}^{\mathsf{H}} = 2\mathbf{S}'$, so
>
> $$\begin{aligned}
> \mathbf{S}' &= \frac{1}{2}(\mathbf{A} - \mathbf{A}^{\mathsf{H}}) \\
> &= \mathbf{S}.
> \end{aligned}$$

> **NOTE:**
>
> **Definition 7 (Complex eigenvalue)** A **complex eigenvalue** of a [square matrix](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) is a [complex number](https://morrison-lab.github.io/mds/algebra-complex.html#def-complex-number) for which some nonzero [complex vector](#def-complex-vector) gives the same result whether it is multiplied by the number or by the [matrix](linear-algebra-matrices.llms.md#def-matrix) [\[2\]](#ref-axler2024linear), Definition 5.5, p. 134, [\[5\]](#ref-wiktionary_complex), [\[6\]](#ref-wiktionary_eigenvalue). In symbols, $\lambda\in \mathbb{C}$ is a complex eigenvalue of the $p\times p$ matrix $\mathbf{A}$ when
>
> $$\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}= \lambda\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
> \quad \text{for some } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\in \mathbb{C}^{p} \text{ with } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}\ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}.
> \tag{1}$$
>
> The entries of $\mathbf{A}$ can be [real numbers](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) or complex numbers.

> **NOTE:**
>
> **Definition 8 (Complex eigenvector)** Each nonzero [complex vector](#def-complex-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ that satisfies [Equation 1](#eq-complex-eigenvalue) is a **complex eigenvector** of $\mathbf{A}$ for the [complex eigenvalue](#def-complex-eigenvalue) $\lambda$ [\[2\]](#ref-axler2024linear), Definition 5.8, p. 135, [\[5\]](#ref-wiktionary_complex), [\[7\]](#ref-wiktionary_eigenvector).

> **NOTE:**
>
> **Example 8 (A rotation with two complex eigenvalues and no real one)** Let $\mathbf{R}$ be the [matrix](linear-algebra-matrices.llms.md#def-matrix)
>
> $$\mathbf{R}= \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}
> \tag{2}$$
>
> [Multiplying](linear-algebra-matrix-multiplication.llms.md#def-matrix-mult) by $\mathbf{R}$ turns each [vector](linear-algebra-vectors.llms.md#def-real-coordinate-space) of the plane counterclockwise by a right [angle](linear-algebra-angles.llms.md#def-angle). [Figure 1](#fig-rotation-eigenvalues) shows three vectors and their [images](https://morrison-lab.github.io/mcs/chapters/functions.html#def-image). No image lies on the line through its own vector, so $\mathbf{R}$ has [no real eigenvalue](linear-algebra-decompositions.llms.md#rem-real-eigenvalues).
>
> Over the [complex numbers](https://morrison-lab.github.io/mds/algebra-complex.html#def-complex-number), $i$ is an eigenvalue of $\mathbf{R}$, with the [complex eigenvector](#def-complex-eigenvector) ${(1, -i)}^{\top}$:
>
> $$\begin{aligned}
> \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}
> \begin{bmatrix} 1 \\ -i\end{bmatrix}
> &= \begin{bmatrix} i\\ 1 \end{bmatrix}
> && \text{(multiply)}
> \\
> &= \begin{bmatrix} i\cdot 1 \\ i\cdot\mathopen{}\left(-i\right)\mathclose{} \end{bmatrix}
> && \text{(} i\cdot\mathopen{}\left(-i\right)\mathclose{} = -i^2 = 1 \text{)}
> \\
> &= i\begin{bmatrix} 1 \\ -i\end{bmatrix}
> && \text{(factor out } i\text{)}
> \end{aligned}
> \tag{3}$$
>
> And $-i$ is an eigenvalue of $\mathbf{R}$, with the complex eigenvector ${(1, i)}^{\top}$:
>
> $$\begin{aligned}
> \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}
> \begin{bmatrix} 1 \\ i\end{bmatrix}
> &= \begin{bmatrix} -i\\ 1 \end{bmatrix}
> && \text{(multiply)}
> \\
> &= \begin{bmatrix} -i\cdot 1 \\ -i\cdot i\end{bmatrix}
> && \text{(} -i\cdot i= -i^2 = 1 \text{)}
> \\
> &= -i\begin{bmatrix} 1 \\ i\end{bmatrix}
> && \text{(factor out } -i\text{)}
> \end{aligned}
> \tag{4}$$
>
> Show code
>
> ``` downlit
> rotation <- matrix(c(0, 1, -1, 0), nrow = 2)
> first <- c(2, 1, -1)
> second <- c(0, 1.5, 1)
> images <- rotation %*% rbind(first, second)
> vector_names <- c("(2, 0)", "(1, 1.5)", "(-1, 1)")
>
> rotation_arrows <- tibble::tibble(
>   vector = rep(vector_names, times = 2),
>   arrow_type = rep(c("vector", "image"), each = 3),
>   x_end = c(first, images[1, ]),
>   y_end = c(second, images[2, ])
> )
> arrow_lines <- c(vector = "dashed", image = "solid")
> arrow_head <- grid::arrow(length = grid::unit(0.1, "inches"))
>
> rotation_arrows |>
>   ggplot2::ggplot() +
>   ggplot2::aes(
>     x = 0, y = 0, xend = x_end, yend = y_end,
>     colour = vector, linetype = arrow_type
>   ) +
>   ggplot2::geom_hline(yintercept = 0, colour = "grey60") +
>   ggplot2::geom_vline(xintercept = 0, colour = "grey60") +
>   ggplot2::geom_segment(arrow = arrow_head, linewidth = 0.8) +
>   ggplot2::scale_linetype_manual(values = arrow_lines) +
>   ggplot2::scale_colour_viridis_d(end = 0.8) +
>   ggplot2::coord_fixed(xlim = c(-2, 2.2), ylim = c(-1.2, 2.2)) +
>   ggplot2::labs(
>     x = "First coordinate", y = "Second coordinate",
>     colour = "Vector", linetype = NULL
>   ) +
>   ggplot2::theme(legend.position = "bottom", legend.box = "vertical")
> ```
>
> > **NOTE:**
> >
> > [![Six arrows from the origin of a plane, in three colors. In each color a dashed arrow marks a vector and a solid arrow of the same length marks its image, turned counterclockwise by a right angle. No solid arrow lies on the line through the dashed arrow of its color.](linear-algebra-complex_files/figure-html/fig-rotation-eigenvalues-1.png)](linear-algebra-complex_files/figure-html/fig-rotation-eigenvalues-1.png "Figure 1: Three vectors and their images under a rotation by a right angle")
> >
> > Figure 1: Three vectors and their images under a rotation by a right angle

> **NOTE:**
>
> **Definition 9 (Characteristic polynomial)** The **characteristic polynomial** of a [square matrix](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) is the [determinant](linear-algebra-determinants.llms.md#def-determinant) of a variable times the [identity matrix](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix), minus the [matrix](linear-algebra-matrices.llms.md#def-matrix), as a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) of that variable [\[2\]](#ref-axler2024linear), Definition 9.63, p. 363, [\[8\]](#ref-wiktionary_characteristic_polynomial). In symbols, for an $p\times p$ matrix $\mathbf{A}$ and $z\in \mathbb{C}$,
>
> $${{\chi_{\mathbf{A}}}\mathopen{}\left(z\right)\mathclose{}} \stackrel{\text{def}}{=}{\det\mathopen{}\left(z\, \mathbb{I}_{p} - \mathbf{A}\right)\mathclose{}}.
> \tag{5}$$

> **NOTE:**
>
> **Example 9 (The characteristic polynomial of the rotation)** For $\mathbf{R}$ of [Equation 2](#eq-rotation-matrix), the [characteristic polynomial](#def-characteristic-polynomial) is
>
> $$\begin{aligned}
> {{\chi_{\mathbf{R}}}\mathopen{}\left(z\right)\mathclose{}}
> &= {\det\mathopen{}\left(z\begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix} - \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}\right)\mathclose{}}
> && \text{(definition)}
> \\
> &= {\det\mathopen{}\left(\begin{bmatrix} z& 1 \\ -1 & z\end{bmatrix}\right)\mathclose{}}
> && \text{(subtract entry by entry)}
> \\
> &= z\cdot z- 1 \cdot\mathopen{}\left(-1\right)\mathclose{}
> && \text{(determinant of a } 2 \times 2 \text{ matrix)}
> \\
> &= z^2 + 1.
> && \text{(multiply)}
> \end{aligned}
> \tag{6}$$
>
> Its [roots](https://morrison-lab.github.io/mds/algebra-complex.html#def-polynomial-root) [are](https://morrison-lab.github.io/mds/algebra-complex.html#exm-polynomial-root) $i$ and $-i$, the two [complex eigenvalues](#def-complex-eigenvalue) that [Example 8](#exm-rotation-eigenvalues) found.

> **NOTE:**
>
> **Theorem 5 (The complex eigenvalues of a matrix are the roots of its characteristic polynomial)** A [complex number](https://morrison-lab.github.io/mds/algebra-complex.html#def-complex-number) is a [complex eigenvalue](#def-complex-eigenvalue) of a [square matrix](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) exactly when it is a [root](https://morrison-lab.github.io/mds/algebra-complex.html#def-polynomial-root) of the [characteristic polynomial](#def-characteristic-polynomial) of the [matrix](linear-algebra-matrices.llms.md#def-matrix) [\[2\]](#ref-axler2024linear), Result 9.51, p. 358. In symbols, for an $p\times p$ matrix $\mathbf{A}$ and $\lambda\in \mathbb{C}$,
>
> $$\lambda\text{ is a complex eigenvalue of } \mathbf{A}
> \quad \text{exactly when} \quad
> {{\chi_{\mathbf{A}}}\mathopen{}\left(\lambda\right)\mathclose{}} = 0.
> \tag{7}$$

> **NOTE:**
>
> **Example 10 (Finding complex eigenvalues from the characteristic polynomial)** Let $\mathbf{A}$ be the [matrix](linear-algebra-matrices.llms.md#def-matrix)
>
> $$\mathbf{A}= \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}
> \tag{8}$$
>
> Its [characteristic polynomial](#def-characteristic-polynomial) is
>
> $$\begin{aligned}
> {{\chi_{\mathbf{A}}}\mathopen{}\left(z\right)\mathclose{}}
> &= {\det\mathopen{}\left(\begin{bmatrix} z- 1 & 1 \\ -1 & z- 1 \end{bmatrix}\right)\mathclose{}}
> && \text{(definition)}
> \\
> &= {\mathopen{}\left(z- 1\right)\mathclose{}}^{2} - 1 \cdot\mathopen{}\left(-1\right)\mathclose{}
> && \text{(determinant of a } 2 \times 2 \text{ matrix)}
> \\
> &= {\mathopen{}\left(z- 1\right)\mathclose{}}^{2} + 1.
> && \text{(multiply)}
> \end{aligned}
> \tag{9}$$
>
> It is $0$ when ${\mathopen{}\left(z- 1\right)\mathclose{}}^{2} = -1$, so when $z- 1$ is $i$ or $-i$. Its [roots](https://morrison-lab.github.io/mds/algebra-complex.html#def-polynomial-root) are therefore $1 + i$ and $1 - i$, and by [Theorem 5](#thm-characteristic-roots) they are the [complex eigenvalues](#def-complex-eigenvalue) of $\mathbf{A}$. The definition agrees for $1 + i$, with the [complex eigenvector](#def-complex-eigenvector) ${(1, -i)}^{\top}$:
>
> $$\begin{aligned}
> \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix}
> \begin{bmatrix} 1 \\ -i\end{bmatrix}
> &= \begin{bmatrix} 1 + i\\ 1 - i\end{bmatrix}
> && \text{(multiply)}
> \\
> &= \begin{bmatrix} \mathopen{}\left(1 + i\right)\mathclose{} \cdot 1 \\ \mathopen{}\left(1 + i\right)\mathclose{} \cdot\mathopen{}\left(-i\right)\mathclose{} \end{bmatrix}
> && \text{(} \mathopen{}\left(1 + i\right)\mathclose{} \cdot\mathopen{}\left(-i\right)\mathclose{} = -i- i^2 = 1 - i\text{)}
> \\
> &= \mathopen{}\left(1 + i\right)\mathclose{} \begin{bmatrix} 1 \\ -i\end{bmatrix}
> && \text{(factor out } 1 + i\text{)}
> \end{aligned}
> \tag{10}$$

> **NOTE:**
>
> *Remark 6* (These notes do not prove that the roots are the eigenvalues). Axler [\[2\]](#ref-axler2024linear), Result 9.51, p. 358 proves [Theorem 5](#thm-characteristic-roots). The proof uses a fact that these notes do not cover: a [square matrix](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) is [invertible](linear-algebra-special-matrices.llms.md#def-invertible-matrix) exactly when its [determinant](linear-algebra-determinants.llms.md#def-determinant) is not zero.

> **NOTE:**
>
> **Theorem 6 (The degree of a characteristic polynomial is the number of columns of its matrix)** The [characteristic polynomial](#def-characteristic-polynomial) of an $p\times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) is a [complex polynomial](https://morrison-lab.github.io/mds/algebra-complex.html#def-complex-polynomial) of [degree](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-polynomial-degree) $p$ with [leading coefficient](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-polynomial-leading-coefficient) $1$ [\[2\]](#ref-axler2024linear), text after Definition 9.63, p. 363. In symbols, there are [complex numbers](https://morrison-lab.github.io/mds/algebra-complex.html#def-complex-number) ${a_{0}}, \ldots, {a_{p- 1}}$ with
>
> $${{\chi_{\mathbf{A}}}\mathopen{}\left(z\right)\mathclose{}} = z^{p} + {a_{p- 1}} z^{p- 1} + \cdots + {a_{1}} z+ {a_{0}}
> \quad \text{for every } z\in \mathbb{C}.
> \tag{11}$$

> **NOTE:**
>
> **Example 11 (The coefficients of a characteristic polynomial)** By [Equation 8](#eq-turn-and-stretch-matrix), the [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ has $p= 2$ [columns](linear-algebra-matrices.llms.md#def-matrix-column). Expanding its [characteristic polynomial](#def-characteristic-polynomial) gives
>
> $$\begin{aligned}
> {{\chi_{\mathbf{A}}}\mathopen{}\left(z\right)\mathclose{}}
> &= {\mathopen{}\left(z- 1\right)\mathclose{}}^{2} + 1
> && \text{(from the previous example)}
> \\
> &= z^2 - 2 z+ 1 + 1
> && \text{(square of a difference)}
> \\
> &= z^2 - 2 z+ 2.
> && \text{(add)}
> \end{aligned}
> \tag{12}$$
>
> Its [degree](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-polynomial-degree) is $2$ and its [leading coefficient](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-polynomial-leading-coefficient) is $1$, as [Theorem 6](#thm-characteristic-degree) says, with ${a_{1}} = -2$ and ${a_{0}} = 2$.

> **NOTE:**
>
> **Definition 10 (Algebraic multiplicity)** The **algebraic multiplicity** of a [complex eigenvalue](#def-complex-eigenvalue) of a [matrix](linear-algebra-matrices.llms.md#def-matrix) is its [multiplicity](https://morrison-lab.github.io/mds/algebra-complex.html#def-root-multiplicity) as a [root](https://morrison-lab.github.io/mds/algebra-complex.html#def-polynomial-root) of the [characteristic polynomial](#def-characteristic-polynomial) of the matrix [\[2, Sec. 8B\]](#ref-axler2024linear), p. 311, [\[9\]](#ref-wikipedia_algebraic_multiplicity).

> **NOTE:**
>
> **Example 12 (An eigenvalue of algebraic multiplicity two)** The [characteristic polynomial](#def-characteristic-polynomial) of the $2 \times 2$ [identity matrix](linear-algebra-matrix-multiplication.llms.md#def-identity-matrix) is
>
> $$\begin{aligned}
> {\det\mathopen{}\left(\begin{bmatrix} z- 1 & 0 \\ 0 & z- 1 \end{bmatrix}\right)\mathclose{}}
> &= {\mathopen{}\left(z - 1\right)\mathclose{}} {\mathopen{}\left(z - 1\right)\mathclose{}} - 0 \cdot 0
> && \text{(determinant of a } 2 \times 2 \text{ matrix)}
> \\
> &= {\mathopen{}\left(z - 1\right)\mathclose{}} {\mathopen{}\left(z - 1\right)\mathclose{}}.
> && \text{(subtract zero)}
> \end{aligned}
> \tag{13}$$
>
> Its only [root](https://morrison-lab.github.io/mds/algebra-complex.html#def-polynomial-root) is $1$, which appears in two factors. So $1$ is the only [complex eigenvalue](#def-complex-eigenvalue) of the identity matrix, and its [algebraic multiplicity](#def-algebraic-multiplicity) is $2$.

> **NOTE:**
>
> **Corollary 1 (The algebraic multiplicities of the complex eigenvalues of a matrix add up to its number of columns)** Every [square matrix](linear-algebra-matrix-multiplication.llms.md#def-square-matrix) has at least one [complex eigenvalue](#def-complex-eigenvalue), and by [Theorem 6](#thm-characteristic-degree) the [algebraic multiplicities](#def-algebraic-multiplicity) of its different complex eigenvalues add up to its number of [columns](linear-algebra-matrices.llms.md#def-matrix-column). In symbols, for an $p\times p$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$,
>
> $$\sum_{\lambda\in \mathbb{C}: \, {{\chi_{\mathbf{A}}}\mathopen{}\left(\lambda\right)\mathclose{}} = 0} \mathopen{}\left(\text{algebraic multiplicity of } \lambda\right)\mathclose{} = p.
> \tag{14}$$

> **NOTE:**
>
> *Proof*. By [Theorem 6](#thm-characteristic-degree), the [characteristic polynomial](#def-characteristic-polynomial) of $\mathbf{A}$ is a [complex polynomial](https://morrison-lab.github.io/mds/algebra-complex.html#def-complex-polynomial) of [degree](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-polynomial-degree) $p$. A [matrix](linear-algebra-matrices.llms.md#def-matrix) has at least one [column](linear-algebra-matrices.llms.md#def-matrix-column), so this degree is at least one. By the [fundamental theorem of algebra](https://morrison-lab.github.io/mds/algebra-complex.html#thm-fundamental-algebra), it has a [root](https://morrison-lab.github.io/mds/algebra-complex.html#def-polynomial-root), and by [Theorem 5](#thm-characteristic-roots) that root is a [complex eigenvalue](#def-complex-eigenvalue) of $\mathbf{A}$.
>
> The [multiplicities of the roots of a complex polynomial add up to its degree](https://morrison-lab.github.io/mds/algebra-complex.html#cor-count-roots), which is $p$ here. The [algebraic multiplicity](#def-algebraic-multiplicity) of each complex eigenvalue is its multiplicity as a root, so the algebraic multiplicities add up to $p$.

> **NOTE:**
>
> **Example 13 (Counting the complex eigenvalues of two matrices)** The rotation $\mathbf{R}$ of [Equation 2](#eq-rotation-matrix) has the two [complex eigenvalues](#def-complex-eigenvalue) $i$ and $-i$. Each has [algebraic multiplicity](#def-algebraic-multiplicity) $1$, because
>
> $${{\chi_{\mathbf{R}}}\mathopen{}\left(z\right)\mathclose{}} = {\mathopen{}\left(z - i\right)\mathclose{}} \mathopen{}\left(z+ i\right)\mathclose{}.
> \tag{15}$$
>
> The algebraic multiplicities add up to $1 + 1 = 2$, the number of [columns](linear-algebra-matrices.llms.md#def-matrix-column).
>
> For a second example, let $\mathbf{A}$ be the [matrix](linear-algebra-matrices.llms.md#def-matrix)
>
> $$\mathbf{A}= \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}
> \tag{16}$$
>
> Its [characteristic polynomial](#def-characteristic-polynomial) is
>
> $$\begin{aligned}
> {{\chi_{\mathbf{A}}}\mathopen{}\left(z\right)\mathclose{}}
> &= {\det\mathopen{}\left(\begin{bmatrix} z- 2 & -1 \\ 0 & z- 2 \end{bmatrix}\right)\mathclose{}}
> && \text{(definition)}
> \\
> &= {\mathopen{}\left(z- 2\right)\mathclose{}}^{2} - \mathopen{}\left(-1\right)\mathclose{} \cdot 0
> && \text{(determinant of a } 2 \times 2 \text{ matrix)}
> \\
> &= {\mathopen{}\left(z- 2\right)\mathclose{}}^{2}.
> && \text{(multiply)}
> \end{aligned}
> \tag{17}$$
>
> So $2$ is its only complex eigenvalue, and its algebraic multiplicity is $2$, again the number of columns. Its [geometric multiplicity](linear-algebra-diagonalization.llms.md#def-geometric-multiplicity) is only $1$: the equation $\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}= 2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ requires the second entry of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ to be $0$, so every [eigenvector](linear-algebra-decompositions.llms.md#def-eigenvector) is a multiple of ${(1, 0)}^{\top}$.

# Definitions on this page

- [Definition 1 (Complex vector)](#def-complex-vector)
- [Definition 2 (Complex matrix)](#def-complex-matrix)
- [Definition 3 (Complex conjugate of a complex vector or matrix)](#def-complex-conjugate-matrix)
- [Definition 4 (Conjugate transpose, Hermitian adjoint, Hermitian conjugate, transjugate)](#def-conjugate-transpose)
- [Definition 5 (Hermitian matrix, self-adjoint matrix)](#def-hermitian-matrix)
- [Definition 6 (Skew-Hermitian matrix, anti-Hermitian matrix)](#def-skew-hermitian-matrix)
- [Definition 7 (Complex eigenvalue)](#def-complex-eigenvalue)
- [Definition 8 (Complex eigenvector)](#def-complex-eigenvector)
- [Definition 9 (Characteristic polynomial)](#def-characteristic-polynomial)
- [Definition 10 (Algebraic multiplicity)](#def-algebraic-multiplicity)

Back to top

## References

\[1\]

Wikipedia contributors, “Conjugate transpose — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Conjugate_transpose>

\[2\]

S. Axler, *Linear algebra done right*, 4th ed. in Undergraduate texts in mathematics. Springer, 2024. doi: [10.1007/978-3-031-41026-0](https://doi.org/10.1007/978-3-031-41026-0).

\[3\]

Wikipedia contributors, “Hermitian matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Hermitian_matrix>

\[4\]

Wikipedia contributors, “Skew-hermitian matrix — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Skew-Hermitian_matrix>

\[5\]

Wiktionary contributors, “Complex — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/complex>

\[6\]

Wiktionary contributors, “Eigenvalue — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/eigenvalue>

\[7\]

Wiktionary contributors, “Eigenvector — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/eigenvector>

\[8\]

Wiktionary contributors, “Characteristic polynomial — Wiktionary, the free dictionary.” 2026. Available: <https://en.wiktionary.org/wiki/characteristic_polynomial>

\[9\]

Wikipedia contributors, “Algebraic multiplicity — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Algebraic_multiplicity>
