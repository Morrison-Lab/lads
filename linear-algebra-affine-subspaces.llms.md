# Affine Subspaces and Half-Spaces

Code

- [Show All Code](javascript:void(0))

- [Hide All Code](javascript:void(0))

- 

  ------------------------------------------------------------------------

- [View Source](javascript:void(0))

Published

Last modified: 2026-12-20 17:22:34 (PST)

# 1 Affine subspaces and half-spaces

> **NOTE:**
>
> **Definition 1 (Affine subspace)** An **affine subspace** [\[1\]](#ref-wikipedia_affine_space) of $\mathbb{R}^p$ is a set of the form
>
> $$\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} \in \mathcal{S}\right\}\mathclose{}$$
>
> for some vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathbb{R}^p$ and some subspace $\mathcal{S}$ of $\mathbb{R}^p$ ([Definition 5 in Subspaces and Rank](linear-algebra-subspaces.llms.md#def-subspace)): the [image](https://morrison-lab.github.io/mcs/functions.html#def-image) of $\mathcal{S}$ under the translation by $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0$ ([Definition 8 in Linear and Affine Maps](linear-algebra-linear-maps.llms.md#def-translation)).

> **NOTE:**
>
> **Example 1 (A line that misses the origin is an affine subspace)** The line $\mathcal{T} = \mathopen{}\left\{(x, 1) : x \in \mathbb{R}\right\}\mathclose{}$ of [Example 6 in Subspaces and Rank](linear-algebra-subspaces.llms.md#exm-not-subspace) is not a subspace, but it is an affine subspace, with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (0, 1)$ and $\mathcal{S} = \operatorname{span}\mathopen{}\left\{(1, 0)\right\}\mathclose{}$ ([Definition 6 in Subspaces and Rank](linear-algebra-subspaces.llms.md#def-span)):
>
> $$\begin{aligned}
> (0, 1) + c\,(1, 0)
> &= (0 + c,\; 1 + 0)
> && \text{(}\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{, }\href{linear-algebra-vectors.html#def-vector-addition}{\text{Definition~9 in Vectors}}\text{)}
> \\
> &= (c, 1),
> && \text{(add)}
> \end{aligned}$$
>
> and as $c$ ranges over $\mathbb{R}$, $(c, 1)$ ranges over all of $\mathcal{T}$. Every subspace $\mathcal{S}$ is also an affine subspace, with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.

> **NOTE:**
>
> **Exercise 1 (Writing a line as an affine subspace)** A line such as $y = 2x + 3$ in $\mathbb{R}^2$ misses the origin, so it is not a [subspace](linear-algebra-subspaces.llms.md#def-subspace), but it is an [affine subspace](#def-affine-subspace). Let $\mathcal{T} = \mathopen{}\left\{(x, 2x + 3) : x \in \mathbb{R}\right\}\mathclose{}$.
>
> Find a vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0$ and a subspace $\mathcal{S}$ with $\mathcal{T} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} \in \mathcal{S}\right\}\mathclose{}$.
>
> > **TIP:**
> >
> > Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0$ to be the point of $\mathcal{T}$ with $x = 0$, and see what is left of $(x, 2x + 3)$ once you subtract it.

> **NOTE:**
>
> *Solution 1*. Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (0, 3)$, and let $\mathcal{S} = \operatorname{span}\mathopen{}\left\{(1, 2)\right\}\mathclose{}$ be the [span](linear-algebra-subspaces.llms.md#def-span) of $(1, 2)$. For any $c \in \mathbb{R}$,
>
> $$(0, 3) + c\,(1, 2) = (c, 2c + 3),$$
>
> so every $c \in \mathbb{R}$ gives a point $(c, 2c + 3)$ of $\mathcal{T}$, and every point of $\mathcal{T}$ arises this way.

> **NOTE:**
>
> **Theorem 1 (A hyperplane is a translated subspace of dimension** $p - 1$) Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \in \mathbb{R}^p$ be nonzero, let $b \in \mathbb{R}$, let $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ b = 0\right\}\mathclose{}$ be the hyperplane with normal vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ and offset $b$ ([Definition 13 in Linear and Affine Maps](linear-algebra-linear-maps.llms.md#def-hyperplane)), and let $\mathcal{H}_0 = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= 0\right\}\mathclose{}$ be the hyperplane with the same normal vector and offset $0$.
>
> 1.  $\mathcal{H}_0$ is a subspace of $\mathbb{R}^p$ ([Definition 5 in Subspaces and Rank](linear-algebra-subspaces.llms.md#def-subspace)) of dimension $p - 1$ ([Definition 4 in Bases and Dimension](linear-algebra-bases.llms.md#def-dimension)).
> 2.  $\mathcal{H}$ is not empty, and for any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H}$, $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} \in \mathcal{H}_0\right\}\mathclose{}$, so $\mathcal{H}$ is an affine subspace ([Definition 1](#def-affine-subspace)).
> 3.  For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathcal{H}$, the normal vector is orthogonal to their difference: $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \perp (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})$ ([Definition 22 in Vectors](linear-algebra-vectors.llms.md#def-orthogonal-vectors)).

> **NOTE:**
>
> *Proof*. Here $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top}$ is a $1 \times p$ matrix, and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ ([Example 3 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#exm-dot-product-matmul)).
>
> **Part 1.** $\mathcal{H}_0$ is the null space $\mathcal{N}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top})$ ([Definition 3 in Column Space and Null Space](linear-algebra-column-null-space.llms.md#def-null-space)), so it is a subspace ([Theorem 2 in Column Space and Null Space](linear-algebra-column-null-space.llms.md#thm-null-space-subspace)). The $p$ columns of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top}$ are the numbers $w_1, \ldots, w_p$. Some $w_j \ne 0$, because $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$, and that column on its own is linearly independent ($c\,w_j = 0$ forces $c = 0$), so $\operatorname{rank}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top}) \ge 1$ ([Definition 2 in Subspaces and Rank](linear-algebra-subspaces.llms.md#def-rank)); and $\operatorname{rank}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top}) \le \min\mathopen{}\left\{1, p\right\}\mathclose{} = 1$ ([Corollary 1 in Rank-Nullity and Rank Factorization](linear-algebra-rank-nullity.llms.md#cor-rank-bound)). So
>
> $$\begin{aligned}
> \dim(\mathcal{H}_0)
> &= \operatorname{nullity}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top})
> && \text{(}\href{linear-algebra-rank-nullity.html#def-nullity}{\text{Definition~1 in Rank-Nullity and Rank Factorization}}\text{)}
> \\
> &= p - \operatorname{rank}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top})
> && \text{(}\href{linear-algebra-rank-nullity.html#thm-rank-nullity}{\text{Theorem~2 in Rank-Nullity and Rank Factorization}}\text{, for the } p \text{ columns of } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \text{)}
> \\
> &= p - 1.
> && \text{(the rank is } 1 \text{)}
> \end{aligned}$$
>
> **Part 2.** $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = w_1^2 + \cdots + w_p^2 > 0$, because some $w_j \ne 0$. So $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}^* \stackrel{\text{def}}{=}-\frac{b}{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ is defined, and
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}^* + b
> &= -\frac{b}{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}}\,(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}) + b
> && \text{(homogeneity of } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\mapsto \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\text{, }\href{linear-algebra-linear-maps.html#thm-matrix-map-linear}{\text{Theorem~2 in Linear and Affine Maps}}\text{)}
> \\
> &= -b + b
> && \text{(} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \text{)}
> \\
> &= 0,
> && \text{(arithmetic)}
> \end{aligned}$$
>
> so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}^* \in \mathcal{H}$, and $\mathcal{H}$ is not empty. Now take any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H}$, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = -b$. For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$,
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0)
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0
> && \text{(}\href{linear-algebra-subspaces.html#thm-matvec-linear}{\text{Theorem~4 in Subspaces and Rank}}\text{, with coefficients } 1 \text{ and } -1 \text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- (-b)
> && \text{(} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H} \text{)}
> \\
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ b,
> && \text{(arithmetic)}
> \end{aligned}$$
>
> so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathcal{H}$ exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H}_0$, that is, exactly when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H}_0$. $\mathcal{H}_0$ is a subspace (part 1), so $\mathcal{H}$ has the form in [Definition 1](#def-affine-subspace).
>
> **Part 3.** For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathcal{H}$, both $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ equal $-b$, so
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> &= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}
> && \text{(}\href{linear-algebra-subspaces.html#thm-matvec-linear}{\text{Theorem~4 in Subspaces and Rank}}\text{, with coefficients } 1 \text{ and } -1 \text{)}
> \\
> &= (-b) - (-b)
> && \text{(} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathcal{H} \text{)}
> \\
> &= 0.
> && \text{(arithmetic)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 2 (The plane** $x_1 + x_2 + x_3 = 1$ in $\mathbb{R}^3$) Take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (1, 1, 1)$ and $b = -1$, so $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}: x_1 + x_2 + x_3 - 1 = 0\right\}\mathclose{}$, the plane that [Example 7 in Subspaces and Rank](linear-algebra-subspaces.llms.md#exm-subspace-zero) showed is not a subspace. By part 1, $\mathcal{H}_0 = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}: x_1 + x_2 + x_3 = 0\right\}\mathclose{}$ is a subspace of dimension $3 - 1 = 2$.
>
> - $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (1, 0, 0)$ is in $\mathcal{H}$, since $1 + 0 + 0 - 1 = 0$, and so is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (0, 1, 0)$.
>
> - Their difference $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (-1, 1, 0)$ has entries summing to $-1 + 1 + 0 = 0$, so it is in $\mathcal{H}_0$, and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + (-1, 1, 0)$, as part 2 says.
>
> - $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot (-1, 1, 0) &= -1 + 1 + 0 \\
>   &= 0,
>   \end{aligned}$$
>
>   as part 3 says.
>
> - The point built in the proof is
>
>   $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}^* &= -\frac{-1}{3}\,(1, 1, 1) \\
>   &= \mathopen{}\left(\tfrac{1}{3}, \tfrac{1}{3}, \tfrac{1}{3}\right)\mathclose{},
>   \end{aligned}$$
>
>   and $\tfrac{1}{3} + \tfrac{1}{3} + \tfrac{1}{3} - 1 = 0$.

> **NOTE:**
>
> **Exercise 2 (Checking that a normal vector is orthogonal to a hyperplane)** Part 3 of [Theorem 1](#thm-hyperplane-subspace) says that, for a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane), its [normal vector](linear-algebra-linear-maps.llms.md#def-normal-vector) is [orthogonal](linear-algebra-vectors.llms.md#def-orthogonal-vectors) to the difference of any two of its points. Let $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^3 : 2 x_1 - x_2 + x_3 - 4 = 0\right\}\mathclose{}$, with normal vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (2, -1, 1)$. The points $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (2, 0, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (0, 0, 4)$ are both in $\mathcal{H}$.
>
> Check that $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 0$.
>
> > **TIP:**
> >
> > Compute $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ first.

> **NOTE:**
>
> *Solution 2*. Here $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (2, 0, -4)$, and
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 2 \cdot 2 + (-1) \cdot 0 + 1 \cdot(-4) = 0,$$
>
> as part 3 of [Theorem 1](#thm-hyperplane-subspace) says.

> **NOTE:**
>
> **Theorem 2 (Where a hyperplane passes, and its shape in** $\mathbb{R}^2$ and $\mathbb{R}^3$) Let $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b = 0\right\}\mathclose{}$ be a hyperplane ([Definition 13 in Linear and Affine Maps](linear-algebra-linear-maps.llms.md#def-hyperplane)).
>
> 1.  $\mathcal{H}$ contains the origin $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ exactly when $b = 0$.
> 2.  If $p = 2$, then $\mathcal{H}$ is a line: $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} : t \in \mathbb{R}\right\}\mathclose{}$ for some $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathbb{R}^2$ and some nonzero $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in \mathbb{R}^2$.
> 3.  If $p = 3$, then $\mathcal{H}$ is a plane: $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + s\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2 : s, t \in \mathbb{R}\right\}\mathclose{}$ for some $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathbb{R}^3$ and some linearly independent $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2 \in \mathbb{R}^3$.

> **NOTE:**
>
> *Proof*. **Part 1.** Since $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}} = 0$,
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}} + b
> &= 0 + b
> && \text{(the dot product with } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\text{ is } 0 \text{)}
> \\
> &= b,
> && \text{(additive identity)}
> \end{aligned}$$
>
> so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\in \mathcal{H}$ exactly when $b = 0$. The second step uses the [additive identity](https://morrison-lab.github.io/mds/algebra-sums.html#thm-add-ident).
>
> **Parts 2 and 3.** By [Theorem 1](#thm-hyperplane-subspace), $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} \in \mathcal{H}_0\right\}\mathclose{}$ for any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H}$, where $\mathcal{H}_0$ is a subspace of $\mathbb{R}^p$ of dimension $p - 1$.
>
> For $p = 2$, $\mathcal{H}_0$ has dimension $1$, so it has a basis ([Definition 1 in Bases and Dimension](linear-algebra-bases.llms.md#def-basis)) with one vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$. That vector is nonzero, and $\mathcal{H}_0 = \mathopen{}\left\{t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} : t \in \mathbb{R}\right\}\mathclose{}$.
>
> For $p = 3$, $\mathcal{H}_0$ has dimension $2$, so it has a basis with two vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2$. They are linearly independent, and $\mathcal{H}_0 = \mathopen{}\left\{s\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2 : s, t \in \mathbb{R}\right\}\mathclose{}$.

> **NOTE:**
>
> **Example 3 (A line in** $\mathbb{R}^2$ and a plane in $\mathbb{R}^3$, checked on a grid of points) In $\mathbb{R}^2$, take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (1, 1)$ and $b = -1$, the line of [Example 18 in Linear and Affine Maps](linear-algebra-linear-maps.llms.md#exm-hyperplane). The point $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = -\frac{b}{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}}\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ is on it, and the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (-w_2, w_1)$ is nonzero with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = 0$, so it spans the subspace $\mathcal{H}_0$ of [Theorem 1](#thm-hyperplane-subspace). In $\mathbb{R}^3$, take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (1, 1, 1)$ and $b = -1$, the plane of [Example 2](#exm-hyperplane-subspace), with the independent vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1 = (1, -1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2 = (0, 1, -1)$ in $\mathcal{H}_0$. The code evaluates $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ at the origin and at points $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + s\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2$.
>
> ``` downlit
> level <- function(w, b, x) sum(w * x) + b
>
> w2 <- c(1, 1)
> b2 <- -1
> point_line <- -b2 / sum(w2 * w2) * w2
> v <- c(-w2[2], w2[1])
> line_levels <- sapply(-2:2, function(t) level(w2, b2, point_line + t * v))
>
> w3 <- c(1, 1, 1)
> b3 <- -1
> point_plane <- -b3 / sum(w3 * w3) * w3
> v1 <- c(1, -1, 0)
> v2 <- c(0, 1, -1)
> grid <- expand.grid(s = -2:2, t = -2:2)
> plane_levels <- mapply(
>   function(s, t) level(w3, b3, point_plane + s * v1 + t * v2),
>   grid$s, grid$t
> )
>
> c(
>   origin_in_R2 = level(w2, b2, c(0, 0)),
>   origin_in_R3 = level(w3, b3, c(0, 0, 0)),
>   origin_with_b0 = level(w3, 0, c(0, 0, 0))
> )
> #>   origin_in_R2   origin_in_R3 origin_with_b0 
> #>             -1             -1              0
> ```
>
> At the origin the left side equals the offset, so the origin is on the line only if $b$ is $0$: it gives -1 for the line and -1 for the plane, and 0 once the offset is changed to $0$. All 5 points $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ on the line and all 25 points $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + s\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2$ on the plane satisfy the equation up to rounding error: 30 of the 30 points have $\mathopen{}\left|\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b\right|\mathclose{} < 10^{-10}$.

> **NOTE:**
>
> **Exercise 3 (Describing a line in** $\mathbb{R}^2$ by a point and a vector) Part 2 of [Theorem 2](#thm-hyperplane-origin) says that a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) in $\mathbb{R}^2$ is a line $\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} : t \in \mathbb{R}\right\}\mathclose{}$ for a point $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0$ and a nonzero vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$. Let $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2 : 2 x_1 + x_2 - 4 = 0\right\}\mathclose{}$.
>
> Find a point $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0$ and a nonzero vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ with $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} : t \in \mathbb{R}\right\}\mathclose{}$.
>
> > **TIP:**
> >
> > Find one point of $\mathcal{H}$ by setting $x_2 = 0$, and take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (-w_2, w_1)$ as in [Example 3](#exm-hyperplane-origin).

> **NOTE:**
>
> *Solution 3*. Setting $x_2 = 0$ gives $x_1 = 2$, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (2, 0)$ is in $\mathcal{H}$. With $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (2, 1)$, take $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (-1, 2)$. Then $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} = (2 - t, 2t)$, and
>
> $$2\,(2 - t) + 2t - 4 = 0$$
>
> for every $t$. Conversely, a point $(x_1, x_2)$ of $\mathcal{H}$ has $x_2 = 4 - 2 x_1$, so it is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ with $t = 2 - x_1$.

> **NOTE:**
>
> **Theorem 3 (A hyperplane is a point plus all combinations of independent directions)**  
>
> Let $\mathcal{H}$ be the [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) of [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^{p}$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}= 0$, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0$ be any point of $\mathcal{H}$. Then some $p\times (p- 1)$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{D}$ with [linearly independent](linear-algebra-subspaces.llms.md#def-linearly-independent) [columns](linear-algebra-matrices.llms.md#def-matrix-column) gives
>
> $$\mathcal{H}= {\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}: \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}\in \mathbb{R}^{p- 1}\right\}\mathclose{}}. \tag{1}$$

> **NOTE:**
>
> *Proof*. Let $\mathcal{H}_0$ be the [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) with the same $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ and [offset](linear-algebra-linear-maps.llms.md#def-affine-offset) $0$. By [Theorem 1](#thm-hyperplane-subspace), $\mathcal{H}_0$ is a [subspace](linear-algebra-subspaces.llms.md#def-subspace) of $\mathbb{R}^{p}$, its [dimension](linear-algebra-bases.llms.md#def-dimension) is $p- 1$, and
>
> $$\mathcal{H}= {\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}: \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}\in \mathcal{H}_0\right\}\mathclose{}}. \tag{2}$$
>
> So $\mathcal{H}_0$ has a [basis](linear-algebra-bases.llms.md#def-basis) of $p- 1$ [vectors](linear-algebra-vectors.llms.md#def-column-vector). Let $\mathbf{D}$ be the [matrix](linear-algebra-matrices.llms.md#def-matrix) with those vectors as its [columns](linear-algebra-matrices.llms.md#def-matrix-column). They are a basis, so they are [linearly independent](linear-algebra-subspaces.llms.md#def-linearly-independent), and their [span](linear-algebra-subspaces.llms.md#def-span) is $\mathcal{H}_0$.
>
> By [Theorem 3 in Subspaces and Rank](linear-algebra-subspaces.llms.md#thm-matvec-columns), each [product](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) $\mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}$ is the [linear combination](linear-algebra-vectors.llms.md#def-linear-combination) of the [columns of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{D}$ whose [weights](linear-algebra-vectors.llms.md#def-weight) are the entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}$, and each linear combination of the columns is $\mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}$ for the $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}$ that lists its weights. So the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of all products $\mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}$ is the span of the columns, which is $\mathcal{H}_0$, and
>
> $$\begin{aligned}
> \mathcal{H}
> &= {\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}: \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}\in \mathcal{H}_0\right\}\mathclose{}}
> && \text{(}\href{#eq-hyperplane-parametric-translate}{\text{Equation~2}}\text{)}
> \\
> &= {\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}: \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}\in \mathbb{R}^{p- 1}\right\}\mathclose{}}.
> && \text{(the set of all } \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}\text{ is } \mathcal{H}_0 \text{)}
> \end{aligned}
> \tag{3}$$

> **NOTE:**
>
> **Theorem 4 (A point plus all combinations of independent directions is a hyperplane)** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathbb{R}^{p}$, and let $\mathbf{D}$ be a $p\times (p- 1)$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with [linearly independent](linear-algebra-subspaces.llms.md#def-linearly-independent) [columns](linear-algebra-matrices.llms.md#def-matrix-column). Then the [set](https://morrison-lab.github.io/mcs/sets.html#def-set)
>
> $${\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}: \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}\in \mathbb{R}^{p- 1}\right\}\mathclose{}} \tag{4}$$
>
> is a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane), and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0$ is one of its [points](linear-algebra-vectors.llms.md#def-real-coordinate-space).

> **NOTE:**
>
> *Proof*. All $p- 1$ [columns of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{D}$ are [linearly independent](linear-algebra-subspaces.llms.md#def-linearly-independent), so the [rank](linear-algebra-subspaces.llms.md#def-rank) of $\mathbf{D}$ is $p- 1$. By [Theorem 4 in Rank-Nullity and Rank Factorization](linear-algebra-rank-nullity.llms.md#thm-rank-transpose), the rank of its [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) is also $p- 1$. The transpose has one [column](linear-algebra-matrices.llms.md#def-matrix-column) for each of the $p$ entries of a [vector](linear-algebra-vectors.llms.md#def-column-vector) in $\mathbb{R}^{p}$, so
>
> $$\begin{aligned}
> {\operatorname{nullity}\mathopen{}\left({\mathbf{D}}^{\top}\right)\mathclose{}}
> &= p- {\operatorname{rank}\mathopen{}\left({\mathbf{D}}^{\top}\right)\mathclose{}}
> && \text{(}\href{linear-algebra-rank-nullity.html#thm-rank-nullity}{\text{Theorem~2 in Rank-Nullity and Rank Factorization}}\text{)}
> \\
> &= p- (p- 1)
> && \text{(}\href{linear-algebra-rank-nullity.html#thm-rank-transpose}{\text{Theorem~4 in Rank-Nullity and Rank Factorization}}\text{)}
> \\
> &= 1.
> && \text{(arithmetic)}
> \end{aligned}
> \tag{5}$$
>
> So the [null space](linear-algebra-column-null-space.llms.md#def-null-space) of the transpose has a [basis](linear-algebra-bases.llms.md#def-basis) of one vector, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$. The vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ is nonzero, because it is linearly independent.
>
> Let $\beta_{0}= -\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0$, let $\mathcal{H}$ be the [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) of [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}= 0$, and let $\mathcal{H}_0$ be the hyperplane with the same $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ and [offset](linear-algebra-linear-maps.llms.md#def-affine-offset) $0$. Then $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H}$, since $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \beta_{0}= 0$.
>
> Each entry of the [product](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult) of the transpose with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ is the [dot product](linear-algebra-vectors.llms.md#def-dot-product) of one [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{D}$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ ([Example 3 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#exm-dot-product-matmul)). That product is the [zero vector](linear-algebra-vectors.llms.md#def-zero-vector), because $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ is in the null space of the transpose. So every column of $\mathbf{D}$ is in $\mathcal{H}_0$. By [Theorem 1](#thm-hyperplane-subspace), $\mathcal{H}_0$ is a [subspace](linear-algebra-subspaces.llms.md#def-subspace), so it holds every [linear combination](linear-algebra-vectors.llms.md#def-linear-combination) of the columns. By [Theorem 3 in Subspaces and Rank](linear-algebra-subspaces.llms.md#thm-matvec-columns), those combinations make up the [column space](linear-algebra-column-null-space.llms.md#def-column-space) ${\mathcal{C}\mathopen{}\left(\mathbf{D}\right)\mathclose{}}$, so
>
> $${\mathcal{C}\mathopen{}\left(\mathbf{D}\right)\mathclose{}} \subseteq \mathcal{H}_0. \tag{6}$$
>
> By [Theorem 1 in Rank-Nullity and Rank Factorization](linear-algebra-rank-nullity.llms.md#thm-rank-dim), the [dimension](linear-algebra-bases.llms.md#def-dimension) of ${\mathcal{C}\mathopen{}\left(\mathbf{D}\right)\mathclose{}}$ is the rank of $\mathbf{D}$, $p- 1$. By [Theorem 1](#thm-hyperplane-subspace), the dimension of $\mathcal{H}_0$ is $p- 1$ too. So [Theorem 6 in Bases and Dimension](linear-algebra-bases.llms.md#thm-subspace-equal-dim) gives
>
> $${\mathcal{C}\mathopen{}\left(\mathbf{D}\right)\mathclose{}} = \mathcal{H}_0. \tag{7}$$
>
> Then
>
> $$\begin{aligned}
> \mathcal{H}
> &= {\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}: \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}\in \mathcal{H}_0\right\}\mathclose{}}
> && \text{(}\href{#thm-hyperplane-subspace}{\text{Theorem~1}}\text{, with } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H}\text{)}
> \\
> &= {\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}: \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}\in \mathbb{R}^{p- 1}\right\}\mathclose{}}.
> && \text{(}\href{#eq-parametric-hyperplane-equal}{\text{Equation~7}}\text{ and }\href{linear-algebra-column-null-space.html#def-column-space}{\text{Definition~1 in Column Space and Null Space}}\text{)}
> \end{aligned}
> \tag{8}$$

> **NOTE:**
>
> **Example 4 (The line through** $(1, 0)$ and $(0, 1)$, written with a direction) With $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}= (1, 1)$ and $\beta_{0}= -1$, the [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) $\mathcal{H}$ in $\mathbb{R}^2$ is the line of [Example 18 in Linear and Affine Maps](linear-algebra-linear-maps.llms.md#exm-hyperplane).
>
> - The [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (1, 0)$ is on it, since $1 + 0 - 1 = 0$.
>
> - Here $p- 1 = 1$, so $\mathbf{D}$ has one [column](linear-algebra-matrices.llms.md#def-matrix-column). The difference $(0, 1) - (1, 0) = (-1, 1)$ of two points of the line is nonzero, so it is [linearly independent](linear-algebra-subspaces.llms.md#def-linearly-independent) on its own. Take $\mathbf{D}$ to be the $2 \times 1$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with that column.
>
> - For each $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}= (t) \in \mathbb{R}^1$, [Equation 1](#eq-hyperplane-parametric) gives the point $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}= (1 - t, t)$, and
>
>   $$\begin{aligned}
>   \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot (1 - t, t) + \beta_{0}
>   &= (1 - t) + t- 1
>   && \text{(}\href{linear-algebra-vectors.html#def-dot-product}{\text{Definition~10 in Vectors}}\text{)}
>   \\
>   &= 0,
>   && \text{(arithmetic)}
>   \end{aligned}
>   \tag{9}$$
>
>   so each such point is on the line, as [Theorem 3](#thm-hyperplane-parametric) says.
>
> [Figure 1](#fig-hyperplane-parametric) marks the points that the parameter values $t= -1, 0, 1, 2$ give: $(2, -1)$, $(1, 0)$, $(0, 1)$, and $(-1, 2)$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > hpp_line_hpp <- tibble::tribble(
> >   ~x1, ~x2,
> >   -1.5, 2.5,
> >   2.5, -1.5
> > )
> > hpp_params_hpp <- c(-1, 0, 1, 2)
> > hpp_points_hpp <- tibble::tibble(
> >   x1 = 1 - hpp_params_hpp,
> >   x2 = hpp_params_hpp,
> >   label = sprintf("t = %d", hpp_params_hpp)
> > )
> > hpp_dir_hpp <- tibble::tibble(x = 1, y = 0, xend = 0, yend = 1)
> > hpp_head_hpp <- grid::unit(0.15, "inches")
> > hpp_arrow_hpp <- grid::arrow(length = hpp_head_hpp)
> > hpp_aes_hpp <- ggplot2::aes(x = x1, y = x2)
> > hpp_label_aes_hpp <- ggplot2::aes(label = label)
> > hpp_seg_aes_hpp <- ggplot2::aes(x = x, y = y, xend = xend, yend = yend)
> > hpp_line_hpp |>
> >   ggplot2::ggplot() +
> >   hpp_aes_hpp +
> >   ggplot2::geom_line(colour = "#0072B2") +
> >   ggplot2::geom_segment(
> >     hpp_seg_aes_hpp,
> >     data = hpp_dir_hpp,
> >     colour = "#D55E00",
> >     arrow = hpp_arrow_hpp
> >   ) +
> >   ggplot2::geom_point(data = hpp_points_hpp, size = 2) +
> >   ggplot2::geom_text(
> >     hpp_label_aes_hpp,
> >     data = hpp_points_hpp,
> >     nudge_x = 0.5
> >   ) +
> >   ggplot2::labs(x = "First coordinate", y = "Second coordinate") +
> >   ggplot2::coord_fixed()
> > ```
> >
> > Show code
> >
> > ``` python
> > import matplotlib.pyplot as plt
> >
> > fig, ax = plt.subplots(figsize=(4, 3.5), layout="constrained")
> > ax.plot([-1.5, 2.5], [2.5, -1.5], color="#0072B2")
> > ax.annotate("", xy=(0, 1), xytext=(1, 0),
> >             arrowprops={"arrowstyle": "->", "color": "#D55E00"})
> > for t in [-1, 0, 1, 2]:
> >     ax.plot(1 - t, t, "ko")
> >     ax.annotate(f"t = {t}", xy=(1 - t, t), xytext=(1.2 - t, t))
> > ax.set_aspect("equal")
> > ax.set_xlabel("First coordinate")
> > ax.set_ylabel("Second coordinate")
> > plt.show();
> > ```
> >
> > ## R
> >
> > [![The line x1 + x2 - 1 = 0 in the plane, drawn in blue for x1 from -1.5 to 2.5. A vermilion arrow from the point (1, 0) to (0, 1) shows the direction (-1, 1). Four points on the line are marked and labeled with the parameter value that builds them: -1 at (2, -1), 0 at (1, 0), 1 at (0, 1), and 2 at (-1, 2).](linear-algebra-affine-subspaces_files/figure-html/hyperplane-parametric-fig-r-1.png)](linear-algebra-affine-subspaces_files/figure-html/hyperplane-parametric-fig-r-1.png "Figure 1: The hyperplane of Example 4 is the blue line. The vermilion arrow is the column of \mathbf{D}, (-1, 1), drawn from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (1, 0). Each black point is \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}} for the parameter value t it is labeled with, where \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}= (t).")
> >
> > ## Python
> >
> > [![The line x1 + x2 - 1 = 0 in the plane, drawn in blue for x1 from -1.5 to 2.5. A vermilion arrow from the point (1, 0) to (0, 1) shows the direction (-1, 1). Four points on the line are marked and labeled with the parameter value that builds them: -1 at (2, -1), 0 at (1, 0), 1 at (0, 1), and 2 at (-1, 2).](linear-algebra-affine-subspaces_files/figure-html/hyperplane-parametric-fig-python-1.png)](linear-algebra-affine-subspaces_files/figure-html/hyperplane-parametric-fig-python-1.png "Figure 1: The hyperplane of Example 4 is the blue line. The vermilion arrow is the column of \mathbf{D}, (-1, 1), drawn from \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (1, 0). Each black point is \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}} for the parameter value t it is labeled with, where \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}= (t).")
> >
> > Figure 1: The [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) of [Example 4](#exm-hyperplane-parametric) is the blue line. The vermilion arrow is the [column of](linear-algebra-matrices.llms.md#def-matrix-column) $\mathbf{D}$, $(-1, 1)$, drawn from $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (1, 0)$. Each black [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}$ for the parameter value $t$ it is labeled with, where $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}= (t)$.

> **NOTE:**
>
> **Exercise 4 (Recover a normal vector from a direction)**  
>
> Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = (0, 1)$, and let $\mathbf{D}$ be the $2 \times 1$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with the single [column](linear-algebra-matrices.llms.md#def-matrix-column) $(1, -1)$. By [Theorem 4](#thm-parametric-hyperplane), the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) ${\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathbf{D}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}: \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{t}}\vphantom{t}}\in \mathbb{R}^1\right\}\mathclose{}}$ is a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane).
>
> Find a nonzero $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}\in \mathbb{R}^2$ and a number $\beta_{0}$ for which this hyperplane is the set of [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + \beta_{0}= 0$.

> **NOTE:**
>
> *Solution 4*.
>
> Follow the proof of [Theorem 4](#thm-parametric-hyperplane). $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}$ must be a nonzero [vector](linear-algebra-vectors.llms.md#def-column-vector) in the [null space](linear-algebra-column-null-space.llms.md#def-null-space) of the [transpose](linear-algebra-matrices.llms.md#def-matrix-transpose) of $\mathbf{D}$, the $1 \times 2$ [matrix](linear-algebra-matrices.llms.md#def-matrix) with entries $1$ and $-1$. So $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}= (1, 1)$ works, since
>
> $$\begin{aligned}
> {\mathbf{D}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}
> &= 1 \cdot 1 + (-1) \cdot 1
> && \text{(}\href{linear-algebra-matrix-multiplication.html#exm-dot-product-matmul}{\text{Example~3 in Matrix Multiplication}}\text{)}
> \\
> &= 0.
> && \text{(arithmetic)}
> \end{aligned}
> \tag{10}$$
>
> Then
>
> $$\begin{aligned}
> \beta_{0}
> &= -\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0
> && \text{(as in the proof of }\href{#thm-parametric-hyperplane}{\text{Theorem~4}}\text{)}
> \\
> &= -(1 \cdot 0 + 1 \cdot 1)
> && \text{(}\href{linear-algebra-vectors.html#def-dot-product}{\text{Definition~10 in Vectors}}\text{)}
> \\
> &= -1.
> && \text{(arithmetic)}
> \end{aligned}
> \tag{11}$$
>
> So the [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) has $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{\beta}}\vphantom{\beta}}= (1, 1)$ and $\beta_{0}= -1$. It is the line of [Example 4](#exm-hyperplane-parametric), written with a different [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) and the opposite direction.

> **NOTE:**
>
> **Theorem 5 (The graph of an affine function is a hyperplane)** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\in \mathbb{R}^p$, $b \in \mathbb{R}$. The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of the [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\mapsto \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set)
>
> $$\mathopen{}\left\{\begin{bmatrix}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\\ y\end{bmatrix} \in \mathbb{R}^{p+1} : y = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b\right\}\mathclose{}.$$
>
> This set is a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) in $\mathbb{R}^{p+1}$, with [normal vector](linear-algebra-linear-maps.llms.md#def-normal-vector) $\begin{bmatrix}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\\ -1\end{bmatrix}$.

> **NOTE:**
>
> *Proof*. For $\begin{bmatrix}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\\ y\end{bmatrix} \in \mathbb{R}^{p+1}$,
>
> $$\begin{aligned}
> y = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b
> &\iff \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} - y + b = 0
> && \text{(subtract } y \text{ from both sides)}
> \\
> &\iff \begin{bmatrix}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\\ -1\end{bmatrix} \cdot \begin{bmatrix}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\\ y\end{bmatrix} + b = 0.
> && \text{(dot product of stacked vectors)}
> \end{aligned}$$
>
> So the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) is the solution set of the equation of a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane), with [normal vector](linear-algebra-linear-maps.llms.md#def-normal-vector) $\begin{bmatrix}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\\ -1\end{bmatrix}$. That vector is nonzero, because its last entry is $-1$.

> **NOTE:**
>
> **Example 5 (Graphs of affine functions of one and two inputs)** With one input, take $p = 1$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}= 2$, $b = 1$. The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of the [affine function](https://morrison-lab.github.io/mds/algebra-polynomials.html#def-affine-function) $x \mapsto 2x + 1$ is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) $(x, y)$ in $\mathbb{R}^2$ with $2x - y + 1 = 0$. By [Theorem 5](#thm-hyperplane-graph), this set is a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) in $\mathbb{R}^2$, a line, with [normal vector](linear-algebra-linear-maps.llms.md#def-normal-vector) $(2, -1)$. The point $(0, 1)$ is on it, since $2 \cdot 0 - 1 + 1 = 0$. The point $(0, 0)$ is off it, since $2 \cdot 0 - 0 + 1 = 1 \ne 0$. [Figure 2](#fig-hyperplane-graph) shows the line, the two points, and the normal vector drawn from $(0, 1)$.
>
> Show code
>
> ``` downlit
> arrow_length <- grid::unit(0.15, "inches")
> normal_arrow <- grid::arrow(length = arrow_length)
> point_x <- c(0, 0)
> point_y <- c(1, 0)
> point_label <- c("on the line", "off the line")
> points <- tibble::tibble(x = point_x, y = point_y, label = point_label)
> normal <- tibble::tibble(x = 0, y = 1, xend = 2, yend = 0)
> normal_aes <- ggplot2::aes(x = x, y = y, xend = xend, yend = yend)
> x_limits <- c(-2, 3)
> y_limits <- c(-2, 4)
> ggplot2::ggplot(points) +
>   ggplot2::aes(x = x, y = y, colour = label) +
>   ggplot2::geom_abline(intercept = 1, slope = 2) +
>   ggplot2::geom_segment(
>     mapping = normal_aes,
>     data = normal,
>     arrow = normal_arrow,
>     inherit.aes = FALSE
>   ) +
>   ggplot2::geom_point(size = 3) +
>   ggplot2::coord_fixed(xlim = x_limits, ylim = y_limits) +
>   ggplot2::labs(x = "x", y = "y", colour = NULL)
> ```
>
> > **NOTE:**
> >
> > [![A straight line rising to the right through the point (0, 1). An arrow from (0, 1) points right and down, perpendicular to the line. A second point at the origin lies below the line.](linear-algebra-affine-subspaces_files/figure-html/fig-hyperplane-graph-3.png)](linear-algebra-affine-subspaces_files/figure-html/fig-hyperplane-graph-3.png "Figure 2: The graph of y = 2x + 1, a line in the plane, with its normal vector (2, -1) drawn from the point (0, 1) on it and the point (0, 0) off it")
> >
> > Figure 2: The graph of $y = 2x + 1$, a line in the plane, with its normal vector $(2, -1)$ drawn from the point $(0, 1)$ on it and the point $(0, 0)$ off it
>
> With two inputs, take $p = 2$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}= (1, 1)$, $b = 1$. The graph of the affine function $(x_1, x_2) \mapsto x_1 + x_2 + 1$ is the set of points $(x_1, x_2, y)$ in $\mathbb{R}^3$ with $x_1 + x_2 - y + 1 = 0$. By [Theorem 5](#thm-hyperplane-graph), this set is a hyperplane in $\mathbb{R}^3$, a plane, with normal vector $(1, 1, -1)$. The point $(0, 0, 1)$ is on it, since $0 + 0 - 1 + 1 = 0$. The point $(0, 0, 0)$ is off it, since $0 + 0 - 0 + 1 = 1 \ne 0$. [Figure 3](#fig-hyperplane-graph-plane) shows the plane, the two points, and the normal vector drawn from $(0, 0, 1)$.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > plane_x <- seq(-1.5, 1.5, length.out = 2)
> > plane_sum <- outer(plane_x, plane_x, "+")
> > plane_y <- plane_sum + 1
> > plane_stops <- c(0, 1)
> > plane_colours <- c("#56B4E9", "#56B4E9")
> > plane_scale <- list(plane_stops, plane_colours)
> > on_point <- tibble::tibble(x1 = 0, x2 = 0, y = 1)
> > off_point <- tibble::tibble(x1 = 0, x2 = 0, y = 0)
> > plane_normal <- tibble::tribble(
> >   ~x1, ~x2, ~y,
> >   0, 0, 1,
> >   1, 1, 0
> > )
> > normal_line <- list(color = "#000000", width = 6)
> > on_marker <- list(size = 5, color = "#D55E00")
> > off_marker <- list(size = 5, color = "#009E73")
> > x1_axis <- list(title = "x<sub>1</sub>")
> > x2_axis <- list(title = "x<sub>2</sub>")
> > y_axis <- list(title = "y")
> > plane_eye <- list(x = 2.2, y = 1.2, z = 0.6)
> > plane_camera <- list(eye = plane_eye)
> > plane_scene <- list(
> >   xaxis = x1_axis,
> >   yaxis = x2_axis,
> >   zaxis = y_axis,
> >   aspectmode = "data",
> >   camera = plane_camera
> > )
> > plotly::plot_ly() |>
> >   plotly::add_surface(
> >     x = plane_x,
> >     y = plane_x,
> >     z = plane_y,
> >     colorscale = plane_scale,
> >     showscale = FALSE,
> >     opacity = 0.7,
> >     name = "graph"
> >   ) |>
> >   plotly::add_trace(
> >     data = plane_normal,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~y,
> >     type = "scatter3d",
> >     mode = "lines",
> >     line = normal_line,
> >     name = "normal vector"
> >   ) |>
> >   plotly::add_trace(
> >     data = on_point,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~y,
> >     type = "scatter3d",
> >     mode = "markers",
> >     marker = on_marker,
> >     name = "on the plane"
> >   ) |>
> >   plotly::add_trace(
> >     data = off_point,
> >     x = ~x1,
> >     y = ~x2,
> >     z = ~y,
> >     type = "scatter3d",
> >     mode = "markers",
> >     marker = off_marker,
> >     name = "off the plane"
> >   ) |>
> >   plotly::layout(scene = plane_scene)
> > ```
> >
> > Figure 3: The [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $y = x_1 + x_2 + 1$, a plane in $\mathbb{R}^3$, with its [normal vector](linear-algebra-linear-maps.llms.md#def-normal-vector) $(1, 1, -1)$ drawn from the [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) $(0, 0, 1)$ on it and the point $(0, 0, 0)$ off it.

> **NOTE:**
>
> **Exercise 5 (Finding the normal vector of the graph of a regression surface)** [Theorem 5](#thm-hyperplane-graph) says that the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\mapsto \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ is a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) in $\mathbb{R}^{p+1}$. Let $f(x_1, x_2) = 3 x_1 - x_2 + 2$, a regression surface with two features.
>
> Find a [normal vector](linear-algebra-linear-maps.llms.md#def-normal-vector) for the graph of $f$ in $\mathbb{R}^3$.
>
> > **TIP:**
> >
> > Read off $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ and use the [normal vector](linear-algebra-linear-maps.llms.md#def-normal-vector) $\begin{bmatrix}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\\ -1\end{bmatrix}$ from [Theorem 5](#thm-hyperplane-graph).

> **NOTE:**
>
> *Solution 5*. Here $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}= (3, -1)$ and $b = 2$. By [Theorem 5](#thm-hyperplane-graph), the [graph](https://morrison-lab.github.io/mcs/functions.html#def-graph) of $f$ is a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) in $\mathbb{R}^3$ with [normal vector](linear-algebra-linear-maps.llms.md#def-normal-vector) $(3, -1, -1)$: it holds the points $(x_1, x_2, y)$ with $3 x_1 - x_2 - y + 2 = 0$.

> **NOTE:**
>
> **Definition 2 (Open half-space)** Let $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b = 0\right\}\mathclose{}$ be a hyperplane ([Definition 13 in Linear and Affine Maps](linear-algebra-linear-maps.llms.md#def-hyperplane)). The two **open half-spaces** [\[2\]](#ref-wikipedia_half_space_geometry) of $\mathcal{H}$ are
>
> $$\mathcal{H}^+ \stackrel{\text{def}}{=}\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b > 0\right\}\mathclose{}
> \quad \text{and} \quad
> \mathcal{H}^- \stackrel{\text{def}}{=}\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b < 0\right\}\mathclose{}.
> \tag{12}$$

> **NOTE:**
>
> **Definition 3 (Closed half-space)** The **closed half-spaces** of the hyperplane $\mathcal{H}$ of [Definition 2](#def-half-space) also include $\mathcal{H}$ itself: $\mathcal{H}^+ \cup \mathcal{H}$ and $\mathcal{H}^- \cup \mathcal{H}$.

> **NOTE:**
>
> *Remark*. Replacing $(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}, b)$ by $(-\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}, -b)$ describes the same hyperplane but swaps the names $\mathcal{H}^+$ and $\mathcal{H}^-$. The sign of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ tells you which side of the hyperplane $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is on. A linear classifier uses this sign to assign one of two labels.

> **NOTE:**
>
> **Example 6 (Half-spaces of a line in the plane)** Let $\mathcal{H}$ be the line in $\mathbb{R}^2$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (1, 2)$ and $b = -2$ ([Definition 13 in Linear and Affine Maps](linear-algebra-linear-maps.llms.md#def-hyperplane)), so $\mathcal{H} = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}: x_1 + 2 x_2 - 2 = 0\right\}\mathclose{}$. Evaluate $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ at three points ([Definition 2](#def-half-space)):
>
> - At $(0, 0)$ it equals $0 + 0 - 2 = -2 < 0$, so $(0, 0) \in \mathcal{H}^-$.
> - At $(2, 0)$ it equals $2 + 0 - 2 = 0$, so $(2, 0) \in \mathcal{H}$.
> - At $(2, 1)$ it equals $2 + 2 - 2 = 2 > 0$, so $(2, 1) \in \mathcal{H}^+$.
>
> Moving from $(2, 0)$ in the direction $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (1, 2)$ gives $(3, 2)$, where the value is $3 + 4 - 2 = 5 > 0$. So the direction $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ leads into $\mathcal{H}^+$.

> **NOTE:**
>
> **Exercise 6 (Finding which open half-space holds a point)** The sign of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ tells which [open half-space](#def-half-space) of a [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) a [point](linear-algebra-vectors.llms.md#def-real-coordinate-space) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ lies in. Let $\mathcal{H}$ be the line in $\mathbb{R}^2$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (2, -1)$ and $b = -1$.
>
> Decide whether $(0, 0)$ is in $\mathcal{H}^+$ or in $\mathcal{H}^-$.
>
> > **TIP:**
> >
> > Evaluate $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ at $(0, 0)$.

> **NOTE:**
>
> *Solution 6*. At $(0, 0)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b = 0 + 0 - 1 = -1 < 0$, so $(0, 0)$ is in the [open half-space](#def-half-space) $\mathcal{H}^-$.

> **NOTE:**
>
> **Exercise 7 (Testing whether a point is in a closed half-space)** A [closed half-space](#def-closed-half-space) adds the [hyperplane](linear-algebra-linear-maps.llms.md#def-hyperplane) itself to an [open half-space](#def-half-space). Let $\mathcal{H}$ be the line in $\mathbb{R}^2$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (2, -1)$ and $b = -3$.
>
> Decide whether the point $(2, 1)$ is in the closed half-space $\mathcal{H}^+ \cup \mathcal{H}$.
>
> > **TIP:**
> >
> > Evaluate $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ at $(2, 1)$.

> **NOTE:**
>
> *Solution 7*. At $(2, 1)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b = 4 - 1 - 3 = 0$, so $(2, 1) \in \mathcal{H}$. It is therefore in the [closed half-space](#def-closed-half-space) $\mathcal{H}^+ \cup \mathcal{H}$, though not in the [open half-space](#def-half-space) $\mathcal{H}^+$.

> **NOTE:**
>
> *Remark 1* (The two sides of a hyperplane). Every point of $\mathbb{R}^p$ is in exactly one of $\mathcal{H}^+$, $\mathcal{H}$ and $\mathcal{H}^-$, because the number $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ is positive, zero or negative. The vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ points into $\mathcal{H}^+$: the number $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b$ goes up when $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ moves in the direction $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$.

> **NOTE:**
>
> **Theorem 6 (Differences of points in a hyperplane and in a half-space)** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \in \mathbb{R}^p$ be nonzero, let $b \in \mathbb{R}$, and let $\mathcal{H}$, $\mathcal{H}^+$ be the hyperplane and open half-space of [Definition 2](#def-half-space). For a set $S \subseteq \mathbb{R}^p$, let $D(S) \stackrel{\text{def}}{=}\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}: \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in S\right\}\mathclose{}$ be the set of differences of its points.
>
> 1.  $D(\mathcal{H}) = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} = 0\right\}\mathclose{}$, a subspace of dimension $p - 1$.
> 2.  $D(\mathcal{H}^+) = \mathbb{R}^p$, a subspace of dimension $p$.
>
> The same holds for $\mathcal{H}^-$.

> **NOTE:**
>
> *Proof*. **Part 1.** Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathcal{H}$. By [Theorem 1](#thm-hyperplane-subspace) part 3, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 0$, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}- \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathcal{H}_0 = \mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} : \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} = 0\right\}\mathclose{}$. Conversely, take any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H}$ ([Theorem 1](#thm-hyperplane-subspace) part 2 gives such a point). For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} \in \mathcal{H}_0$, the point $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}$ is in $\mathcal{H}$ by the same part, and $(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}) - \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}}$. So $D(\mathcal{H}) = \mathcal{H}_0$, which has dimension $p - 1$ by [Theorem 1](#thm-hyperplane-subspace) part 1.
>
> **Part 2.** Every difference is in $\mathbb{R}^p$, so $D(\mathcal{H}^+) \subseteq \mathbb{R}^p$. For the reverse inclusion, take any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H}$. Take any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in \mathbb{R}^p$. For a number $t > 0$ to be chosen, let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_t \stackrel{\text{def}}{=}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$. Then
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_t + b
> &= \mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 + b\right)\mathclose{} + t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}
> && \text{(linearity of } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\mapsto \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \text{)}
> \\
> &= t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}},
> && \text{(} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_0 \in \mathcal{H} \text{)}
> \end{aligned}$$
>
> which is positive, so $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_t \in \mathcal{H}^+$. Next,
>
> $$\begin{aligned}
> \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_t + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}) + b
> &= \mathopen{}\left(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_t + b\right)\mathclose{} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}
> && \text{(linearity of } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\mapsto \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \text{)}
> \\
> &= t\,\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}.
> && \text{(the display above)}
> \end{aligned}$$
>
> Because $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} > 0$, this is positive once $t > -\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} / \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$. Choose such a $t > 0$. Then $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_t$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_t + \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$ are both in $\mathcal{H}^+$, and their difference is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}$. So $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}} \in D(\mathcal{H}^+)$. The whole space $\mathbb{R}^p$ is a subspace of dimension $p$ ([Definition 4 in Bases and Dimension](linear-algebra-bases.llms.md#def-dimension)).
>
> The proof for $\mathcal{H}^-$ is the same with $-\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ and $-b$ in place of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ and $b$.

> **NOTE:**
>
> **Example 7 (Two iris species on either side of a line)** The `iris` data set in R has the petal length and petal width, in centimeters, of 150 irises. Take the 100 flowers of the species versicolor and virginica, and let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (x_1, x_2)$ be the petal length and petal width of one flower. A logistic regression of the species on $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ gives a coefficient vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ and an intercept $b$. The line $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b = 0$ is a hyperplane in $\mathbb{R}^2$ ([Definition 13 in Linear and Affine Maps](linear-algebra-linear-maps.llms.md#def-hyperplane)), and the two species mostly fall in its two open half-spaces ([Definition 2](#def-half-space)). [Figure 4](#fig-half-space-iris) shows the line and the flowers.
>
> Show code
>
> ``` downlit
> two_species <- dplyr::filter(iris, Species != "setosa") |> droplevels()
> fit <- glm(
>   Species ~ Petal.Length + Petal.Width,
>   family = binomial,
>   data = two_species
> )
> w <- coef(fit)[c("Petal.Length", "Petal.Width")]
> b <- coef(fit)[["(Intercept)"]]
> two_species$score <- as.vector(
>   as.matrix(two_species[c("Petal.Length", "Petal.Width")]) %*% w + b
> )
> two_species$side <- ifelse(two_species$score > 0, "positive", "negative")
> ggplot2::ggplot(two_species) +
>   ggplot2::aes(x = Petal.Length, y = Petal.Width, colour = Species) +
>   ggplot2::geom_point() +
>   ggplot2::geom_abline(intercept = -b / w[[2]], slope = -w[[1]] / w[[2]]) +
>   ggplot2::labs(x = "Petal length (cm)", y = "Petal width (cm)")
> ```
>
> > **NOTE:**
> >
> > [![Scatter plot of petal width against petal length for 100 irises. Versicolor points, in one color, are mostly to the lower left. Virginica points, in another color, are mostly to the upper right. A straight line runs between the two groups and separates most of them.](linear-algebra-affine-subspaces_files/figure-html/fig-half-space-iris-1.png)](linear-algebra-affine-subspaces_files/figure-html/fig-half-space-iris-1.png "Figure 4: Petal length and width of versicolor and virginica irises, with the line where a logistic regression is indifferent between the two species")
> >
> > Figure 4: Petal length and width of versicolor and virginica irises, with the line where a logistic regression is indifferent between the two species
>
> ``` downlit
> table(two_species$Species, two_species$side)
> #>             
> #>              negative positive
> #>   versicolor       47        3
> #>   virginica         3       47
> ```
>
> The vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ points toward the virginica side, so the positive half-space $\mathcal{H}^+$ holds 50 of the 100 flowers, and 47 of them are virginica. The line is a set of dimension $p - 1 = 1$, and each side is a region of the plane of dimension $p = 2$ ([Theorem 6](#thm-half-space-dimension)).

> **NOTE:**
>
> **Exercise 8 (Which side of the plane?)** Let $\mathcal{H}$ be the plane in $\mathbb{R}^3$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (1, 1, 1)$ and $b = -1$ ([Example 2](#exm-hyperplane-subspace)).
>
> 1.  For each point, say whether it is in $\mathcal{H}^+$, $\mathcal{H}$ or $\mathcal{H}^-$ ([Definition 2](#def-half-space)): $(0, 0, 0)$, $(1, 0, 0)$ and $(1, 1, 1)$.
> 2.  Write the plane and its half-spaces using $-\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ and $-b$. Which points from part 1 change sides?
> 3.  State the dimension of $D(\mathcal{H})$ and of $D(\mathcal{H}^+)$ ([Theorem 6](#thm-half-space-dimension)).

> **NOTE:**
>
> *Solution 8*.
>
> 1.  Compute $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} + b = x_1 + x_2 + x_3 - 1$ at each point.
>
>     - At $(0, 0, 0)$ it equals $0 + 0 + 0 - 1 = -1 < 0$, so the point is in $\mathcal{H}^-$.
>     - At $(1, 0, 0)$ it equals $1 + 0 + 0 - 1 = 0$, so the point is in $\mathcal{H}$.
>     - At $(1, 1, 1)$ it equals $1 + 1 + 1 - 1 = 2 > 0$, so the point is in $\mathcal{H}^+$.
>
> 2.  With $-\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} = (-1, -1, -1)$ and $-b = 1$, the equation is $-x_1 - x_2 - x_3 + 1 = 0$. Multiplying both sides by $-1$ gives the original equation, so it is the same plane. The new expression is the negative of the old one at every point, so the new positive half-space is the old $\mathcal{H}^-$ and the new negative half-space is the old $\mathcal{H}^+$. The origin $(0, 0, 0)$ is now in the positive half-space, and $(1, 1, 1)$ is now in the negative half-space. The point $(1, 0, 0)$ stays on the plane. So the origin and $(1, 1, 1)$ both change names, and the point on the plane does not.
>
> 3.  Here $p = 3$. $D(\mathcal{H})$ is the subspace $\mathopen{}\left\{\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{s}}\vphantom{s}} : s_1 + s_2 + s_3 = 0\right\}\mathclose{}$, which has dimension $p - 1 = 2$. $D(\mathcal{H}^+) = \mathbb{R}^3$ has dimension $p = 3$.

# Definitions on this page

- [Definition 1 (Affine subspace)](#def-affine-subspace)
- [Definition 2 (Open half-space)](#def-half-space)
- [Definition 3 (Closed half-space)](#def-closed-half-space)

Back to top

## References

\[1\]

Wikipedia contributors, “Affine space — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Affine_space>

\[2\]

Wikipedia contributors, “Half-space (geometry) — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Half-space_(geometry)>
