# Linear Maps

Code

Published

Last modified: 2027-01-01 15:21:00 (PST)

# 1 Maps that preserve an operation

> **NOTE:**
>
> **Definition 1 (Preserving an operation)** Let $f: \mathbb{R}^p \to \mathbb{R}^m$ be a [function](https://morrison-lab.github.io/mcs/chapters/functional-programming.html#def-function), let $g$ be an [operation](https://morrison-lab.github.io/mcs/chapters/relations.html#def-operation) on $\mathbb{R}^p$ with $k \in {\mathbb{Z}_{> 0}}$ [inputs](https://morrison-lab.github.io/mcs/chapters/functional-programming.html#def-argument), and let $h$ be an operation on $\mathbb{R}^m$ with $k$ inputs. So $g$ turns $k$ [vectors](linear-algebra-vectors.llms.md#def-column-vector) in $\mathbb{R}^p$ into a vector in $\mathbb{R}^p$, and $h$ turns $k$ vectors in $\mathbb{R}^m$ into a vector in $\mathbb{R}^m$. The function $f$ **preserves** $g$ as $h$ if applying $g$ and then $f$ gives the same result as applying $f$ and then $h$: [for all](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k \in \mathbb{R}^p$,
>
> $$f(g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k)) = h(f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1), \ldots, f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k)) \tag{1}$$
>
> When $g$ on $\mathbb{R}^p$ and $h$ on $\mathbb{R}^m$ follow the same rule, such as [vector addition](linear-algebra-vectors.llms.md#def-vector-addition) ($k = 2$) or [multiplying by a fixed scalar](linear-algebra-matrices.llms.md#def-scalar-mult) ($k = 1$), we say simply that $f$ preserves that operation.

> **NOTE:**
>
> **Example 1 (Cubing preserves multiplication but not addition)** The function $f(x) = x^3$ on $\mathbb{R}$ (so $p = m = 1$) [preserves](#def-preserves-operation) multiplication, the [operation](https://morrison-lab.github.io/mcs/chapters/relations.html#def-operation) $g(x, y) = x y$ with $k = 2$ inputs, taken as both $g$ and $h$. For $x, y \in \mathbb{R}$:
>
> $$\begin{aligned}
> f(x y) &= (x y)^3 \\
> &= x^3 y^3 \\
> &= f(x) f(y)
> \end{aligned}
> \tag{2}$$
>
> The same $f$ does not preserve addition, since $f(1 + 1) = 8$ but $f(1) + f(1) = 2$.

> **NOTE:**
>
> **Example 2 (The exponential function preserves addition as multiplication)** The function $f(x) = {\operatorname{exp}\mathopen{}\left\{x\right\}\mathclose{}}$ on $\mathbb{R}$ (so $p = m = 1$) [preserves](#def-preserves-operation) addition as multiplication: take $g(x, y) = x + y$ and $h(u, v) = u v$, each an [operation](https://morrison-lab.github.io/mcs/chapters/relations.html#def-operation) on $\mathbb{R}$ with $k = 2$ inputs. For $x, y \in \mathbb{R}$:
>
> $$\begin{aligned}
> f(x + y) &= {\operatorname{exp}\mathopen{}\left\{x + y\right\}\mathclose{}} \\
> &= {\operatorname{exp}\mathopen{}\left\{x\right\}\mathclose{}} {\operatorname{exp}\mathopen{}\left\{y\right\}\mathclose{}} \\
> &= f(x) f(y)
> \end{aligned}
> \tag{3}$$

> **NOTE:**
>
> **Definition 2 (Homomorphism)** Let $f: \mathbb{R}^p \to \mathbb{R}^m$ be a [function](https://morrison-lab.github.io/mcs/chapters/functional-programming.html#def-function), let $g$ be an [operation](https://morrison-lab.github.io/mcs/chapters/relations.html#def-operation) on $\mathbb{R}^p$ with $k \in {\mathbb{Z}_{> 0}}$ [inputs](https://morrison-lab.github.io/mcs/chapters/functional-programming.html#def-argument), and let $h$ be an operation on $\mathbb{R}^m$ with $k$ inputs. The function $f$ is a **homomorphism** from $(\mathbb{R}^p, g)$ to $(\mathbb{R}^m, h)$ if $f$ [preserves](#def-preserves-operation) $g$ as $h$, that is, if [Equation 1](#eq-preserves-operation) holds [for all](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) inputs $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k \in \mathbb{R}^p$.

> **NOTE:**
>
> **Example 3 (Absolute value is a homomorphism for multiplication)** Let $f(x) = \mathopen{}\left|x\right|\mathclose{}$ on $\mathbb{R}$ (so $p = m = 1$). Then $f$ is a [homomorphism](#def-homomorphism) from $(\mathbb{R}, g)$ to $(\mathbb{R}, g)$, where $g(x, y) = x y$ is multiplication, an [operation](https://morrison-lab.github.io/mcs/chapters/relations.html#def-operation) on $\mathbb{R}$ with $k = 2$ inputs. For $x, y \in \mathbb{R}$:
>
> $$\begin{aligned}
> f(x y) &= \mathopen{}\left|x y\right|\mathclose{} \\
> &= \mathopen{}\left|x\right|\mathclose{} \mathopen{}\left|y\right|\mathclose{} \\
> &= f(x) f(y)
> \end{aligned}
> \tag{4}$$
>
> The same $f$ is not a homomorphism from $(\mathbb{R}, +)$ to $(\mathbb{R}, +)$, since $f(1 + (-1)) = 0$ but $f(1) + f(-1) = 2$.

> **NOTE:**
>
> *Remark 1* (“Morphism” is a more general word than “homomorphism”). Category theory uses “morphism” for a more general idea than a [homomorphism](#def-homomorphism): a morphism need not be a [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) [\[1\]](#ref-wikipedia_morphism). These notes use only “homomorphism”.

> **NOTE:**
>
> **Definition 3 (Endomorphism)** Let $g$ be an [operation](https://morrison-lab.github.io/mcs/chapters/functions.html#def-operation) on $\mathbb{R}^p$ with $k \in {\mathbb{Z}_{> 0}}$ [inputs](https://morrison-lab.github.io/mcs/chapters/functions.html#def-argument). An **endomorphism** of $(\mathbb{R}^p, g)$ is a [homomorphism](#def-homomorphism) $f$ from $(\mathbb{R}^p, g)$ to itself [\[2\]](#ref-wikipedia_endomorphism), [\[3\]](#ref-wiktionary_endomorphism): [for all](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k \in \mathbb{R}^p$,
>
> $$f(g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k)) = g(f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1), \ldots, f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k)).
> \tag{5}$$

> **NOTE:**
>
> **Example 4 (Cubing is an endomorphism for multiplication, and the exponential function is not one)** Cubing, $f(x) = x^3$ on $\mathbb{R}$, [preserves](#def-preserves-operation) multiplication as multiplication ([Example 1](#exm-preserves-operation)). The [operation](https://morrison-lab.github.io/mcs/chapters/functions.html#def-operation) is the same before and after $f$, so cubing is an [endomorphism](#def-endomorphism) of $(\mathbb{R}, \cdot)$.
>
> The exponential [function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) also goes from $\mathbb{R}$ to $\mathbb{R}$, but it turns addition into multiplication ([Example 2](#exm-preserves-operation-exp)). It is not an endomorphism of $(\mathbb{R}, +)$: ${\operatorname{exp}\mathopen{}\left\{0 + 0\right\}\mathclose{}} = 1$ but ${\operatorname{exp}\mathopen{}\left\{0\right\}\mathclose{}} + {\operatorname{exp}\mathopen{}\left\{0\right\}\mathclose{}} = 2$.

> **NOTE:**
>
> **Definition 4 (Isomorphism)** Let $f: \mathbb{R}^p \to \mathbb{R}^m$ be a [homomorphism](#def-homomorphism) from $(\mathbb{R}^p, g)$ to $(\mathbb{R}^m, h)$, where the [operations](https://morrison-lab.github.io/mcs/chapters/functions.html#def-operation) $g$ and $h$ have $k \in {\mathbb{Z}_{> 0}}$ [inputs](https://morrison-lab.github.io/mcs/chapters/functions.html#def-argument) each. The function $f$ is an **isomorphism** if it has an [inverse function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-inverse-function) ${f^{-1}}: \mathbb{R}^m \to \mathbb{R}^p$ [\[4\]](#ref-wikipedia_isomorphism), [\[5\]](#ref-wiktionary_isomorphism).

> **NOTE:**
>
> **Example 5 (Cubing is an isomorphism for multiplication, and the absolute value is not one)** Cubing and the [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) are both [homomorphisms](#def-homomorphism) from $(\mathbb{R}, \cdot)$ to itself ([Example 4](#exm-endomorphism) and [Example 3](#exm-homomorphism)).
>
> - Cubing is an [isomorphism](#def-isomorphism): every [real number](https://morrison-lab.github.io/mcs/chapters/sets.html#def-real-numbers) is the cube of exactly one real number, so the [cube root](https://en.wikipedia.org/wiki/Cube_root) is its [inverse function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-inverse-function).
> - The absolute value is not an isomorphism: $-1$ and $1$ have the same absolute value, $1$, so no function can recover the input from the output $1$.
>
> In [Figure 1](#fig-isomorphism), the dashed line at height $1$ meets the cubing curve once and the absolute-value [graph](https://morrison-lab.github.io/mcs/chapters/functions.html#def-graph) twice.
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > iso_input <- seq(-1.5, 1.5, by = 0.01)
> > iso_kinds <- c("Cubing", "Absolute value")
> > iso_kind_factor <- factor(iso_kinds, levels = iso_kinds)
> > iso_curves <- tidyr::expand_grid(
> >   kind = iso_kind_factor,
> >   input = iso_input
> > ) |>
> >   dplyr::mutate(
> >     output = dplyr::if_else(kind == "Cubing", input^3, abs(input))
> >   )
> > iso_meets <- iso_curves |>
> >   dplyr::filter(dplyr::near(output, 1))
> > iso_limits <- c(-2, 2)
> > iso_input_label <- "Input"
> > iso_output_label <- "Output"
> > iso_curves |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(
> >     x = input,
> >     y = output
> >   ) +
> >   ggplot2::geom_hline(
> >     yintercept = 1,
> >     linetype = "dashed"
> >   ) +
> >   ggplot2::geom_line(colour = "#0072B2") +
> >   ggplot2::geom_point(
> >     data = iso_meets,
> >     colour = "#0072B2",
> >     size = 2.5
> >   ) +
> >   ggplot2::facet_wrap("kind") +
> >   ggplot2::coord_cartesian(ylim = iso_limits) +
> >   ggplot2::labs(
> >     x = iso_input_label,
> >     y = iso_output_label
> >   )
> > ```
> >
> > [![Two line graphs for inputs from minus 1.5 to 1.5, with a dashed horizontal line at output 1. The cubing curve rises from left to right and meets the dashed line once, at input 1. The absolute-value graph is a V that meets the dashed line twice, at inputs minus 1 and 1.](linear-algebra-linear-maps_files/figure-html/isomorphism-two-functions-fig-1.png)](linear-algebra-linear-maps_files/figure-html/isomorphism-two-functions-fig-1.png "Figure 1: Cubing and the absolute value as functions from \mathbb{R} to \mathbb{R}. The dots mark the inputs whose output is 1: one for cubing, two for the absolute value.")
> >
> > Figure 1: Cubing and the [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value) as [functions](https://morrison-lab.github.io/mcs/chapters/functions.html#def-function) from $\mathbb{R}$ to $\mathbb{R}$. The dots mark the inputs whose output is $1$: one for cubing, two for the absolute value.

> **NOTE:**
>
> **Theorem 1 (The inverse of an isomorphism is an isomorphism)** Let $f$ be an [isomorphism](#def-isomorphism) from $(\mathbb{R}^p, g)$ to $(\mathbb{R}^m, h)$, where the [operations](https://morrison-lab.github.io/mcs/chapters/functions.html#def-operation) $g$ and $h$ have $k \in {\mathbb{Z}_{> 0}}$ [inputs](https://morrison-lab.github.io/mcs/chapters/functions.html#def-argument) each. Then its [inverse function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-inverse-function) is an isomorphism from $(\mathbb{R}^m, h)$ to $(\mathbb{R}^p, g)$: [for all](https://morrison-lab.github.io/mcs/chapters/predicates-quantifiers.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_k \in \mathbb{R}^m$,
>
> $${f^{-1}}(h(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_k)) = g({f^{-1}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_1), \ldots, {f^{-1}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_k)).
> \tag{6}$$

> **NOTE:**
>
> *Proof*. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_i = {f^{-1}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_i)$ for $i = 1, \ldots, k$. Applying $f$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_i$ gives back $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_i$, so
>
> $$\begin{aligned}
> {f^{-1}}(h(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_k))
> &= {f^{-1}}(h(f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1), \ldots, f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k)))
> && \text{(substitute } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_i = f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_i) \text{)}
> \\
> &= {f^{-1}}(f(g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k)))
> && \text{(} f \text{ is a homomorphism)}
> \\
> &= g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_k)
> && \text{(} {f^{-1}} \text{ undoes } f \text{)}
> \\
> &= g({f^{-1}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_1), \ldots, {f^{-1}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_k)).
> && \text{(substitute } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}_i = {f^{-1}}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}_i) \text{)}
> \end{aligned}
> \tag{7}$$
>
> So ${f^{-1}}$ is a [homomorphism](#def-homomorphism). It has an [inverse function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-inverse-function), namely $f$, so it is an [isomorphism](#def-isomorphism).

> **NOTE:**
>
> **Example 6 (The cube root preserves multiplication)** The [cube root](https://en.wikipedia.org/wiki/Cube_root) is the [inverse function](https://morrison-lab.github.io/mcs/chapters/functions.html#def-inverse-function) of cubing, an [isomorphism](#def-isomorphism) for multiplication ([Example 5](#exm-isomorphism)). So the cube root also [preserves](#def-preserves-operation) multiplication, as [Theorem 1](#thm-inverse-isomorphism) states. For instance, $8 \cdot 27 = 216$ has cube root $6$, and the cube roots of $8$ and $27$ are $2$ and $3$, whose product is $6$.

> **NOTE:**
>
> **Definition 5 (Additive function)** A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f: \mathbb{R}^p \to \mathbb{R}^m$ is **additive** [\[6\]](#ref-wikipedia_linear_map) if it [preserves](#def-preserves-operation) [vector addition](linear-algebra-vectors.llms.md#def-vector-addition): [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^p$,
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) + f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) \tag{8}$$

> **NOTE:**
>
> **Example 7 (An additive function)** The function $f(x) = 2x$ on $\mathbb{R}$ is [additive](#def-additive-function). For $x, y \in \mathbb{R}$:
>
> $$\begin{aligned}
> f(x + y) &= 2(x + y) \\
> &= 2x + 2y \\
> &= f(x) + f(y)
> \end{aligned}
> \tag{9}$$

> **NOTE:**
>
> **Example 8 (A function that is not additive)** The function $g(x) = x + 1$ on $\mathbb{R}$ is not [additive](#def-additive-function), since $g(0 + 0) = 1$ but $g(0) + g(0) = 2$.

> **NOTE:**
>
> **Exercise 1 (Testing whether** $x_1 x_2$ is additive) An [additive function](#def-additive-function) can be evaluated at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ by evaluating it at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and at $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}$ separately, so additivity is worth checking before splitting a computation that way. Let $f: \mathbb{R}^2 \to \mathbb{R}$ be $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = x_1 x_2$.
>
> Is $f$ [additive](#def-additive-function)?
>
> > **TIP:**
> >
> > Try $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (0, 1)$ in [Definition 5](#def-additive-function).

> **NOTE:**
>
> *Solution 1*. No. For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= (1, 0)$ and $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (0, 1)$, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}= (1, 1)$, so
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 1 \cdot 1 = 1,
> \qquad
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) + f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) = 1 \cdot 0 + 0 \cdot 1 = 0.$$
>
> These differ, so $f$ does not satisfy [Definition 5](#def-additive-function) for this pair of inputs, and $f$ is not [additive](#def-additive-function).

> **NOTE:**
>
> **Definition 6 (Homogeneous function)** A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f: \mathbb{R}^p \to \mathbb{R}^m$ is **homogeneous** [\[6\]](#ref-wikipedia_linear_map) if it [preserves](#def-preserves-operation) [multiplication by each scalar](linear-algebra-matrices.llms.md#def-scalar-mult): [for all](https://morrison-lab.github.io/mcs/proof-writing.html#def-universal-quantifier) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$ and $c \in \mathbb{R}$,
>
> $$f(c\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = c f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) \tag{10}$$

> **NOTE:**
>
> **Example 9 (Homogeneous functions, and one that is not)**  
>
> - $f(x) = 2x$ on $\mathbb{R}$ is [homogeneous](#def-homogeneous-function). For $x, c \in \mathbb{R}$:
>
>   $$\begin{aligned}
>   f(c x) &= 2 c x \\
>   &= c (2x) \\
>   &= c f(x)
>   \end{aligned}$$
>
> - $h(x) = x^2$ on $\mathbb{R}$ is not homogeneous, since $h(2 \cdot 1) = 4$ but $2\,h(1) = 2$.
>
> - $k(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathopen{}\left(x_1^3 + x_2^3\right)\mathclose{}^{1/3}$ on $\mathbb{R}^2$ is homogeneous but not [additive](#def-additive-function). For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2$ and $c \in \mathbb{R}$:
>
>   $$\begin{aligned}
>   k(c \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= \mathopen{}\left(c^3 x_1^3 + c^3 x_2^3\right)\mathclose{}^{1/3} \\
>   &= \mathopen{}\left(c^3 \mathopen{}\left(x_1^3 + x_2^3\right)\mathclose{}\right)\mathclose{}^{1/3} \\
>   &= c \mathopen{}\left(x_1^3 + x_2^3\right)\mathclose{}^{1/3} \\
>   &= c\, k(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
>   \end{aligned}$$
>
>   but $k((1, 0) + (0, 1)) = k((1, 1)) = 2^{1/3}$, while $k((1, 0)) + k((0, 1)) = 2$.

> **NOTE:**
>
> **Exercise 2 (Testing whether the absolute value is homogeneous)** A [homogeneous function](#def-homogeneous-function) turns a rescaled input into the same rescaling of its output, including a rescaling by a negative number. Let $f: \mathbb{R}\to \mathbb{R}$ be the [absolute value](https://morrison-lab.github.io/mds/algebra-basics.html#def-absolute-value), $f(x) = \mathopen{}\left|x\right|\mathclose{}$.
>
> Is $f$ [homogeneous](#def-homogeneous-function)?
>
> > **TIP:**
> >
> > Try a negative $c$ in [Definition 6](#def-homogeneous-function).

> **NOTE:**
>
> *Solution 2*. No. Take $c = -1$ and $x = 1$. Then
>
> $$f(c x) = \mathopen{}\left|-1\right|\mathclose{} = 1,
> \qquad
> c f(x) = -1 \cdot\mathopen{}\left|1\right|\mathclose{} = -1.$$
>
> These differ, so $f$ is not [homogeneous](#def-homogeneous-function). It does satisfy $f(c x) = c f(x)$ for every $c \ge 0$, since then $\mathopen{}\left|c x\right|\mathclose{} = c \mathopen{}\left|x\right|\mathclose{}$.

# 2 Linear maps and linear operators

> **NOTE:**
>
> **Definition 7 (Linear map, linear transformation, linear function)** A [function](https://morrison-lab.github.io/mcs/functions.html#def-function) $f: \mathbb{R}^p \to \mathbb{R}^m$ is a **linear map** [\[6\]](#ref-wikipedia_linear_map) (also called a **linear transformation** or **linear function**) if it is both [additive](#def-additive-function) and [homogeneous](#def-homogeneous-function).

> **NOTE:**
>
> **Example 10 (A linear map, and two functions that are not)**  
>
> - $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (2 x_1,\ x_1 + x_2)$ on $\mathbb{R}^2$ is linear. For $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^2$ and $c \in \mathbb{R}$:
>
>   $$\begin{aligned}
>   f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}) &= (2 (x_1 + y_1),\ (x_1 + y_1) + (x_2 + y_2)) \\
>   &= f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) + f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
>   \end{aligned}$$
>
>   and
>
>   $$\begin{aligned}
>   f(c \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) &= (2 c x_1,\ c x_1 + c x_2) \\
>   &= c f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}).
>   \end{aligned}$$
>
> - $g(x) = x + 1$ on $\mathbb{R}$ is not linear: additivity fails, since $g(0 + 0) = 1$ but $g(0) + g(0) = 2$.
>
> - $h(x) = x^2$ on $\mathbb{R}$ is not linear: $h(2 \cdot 1) = 4$ but $2\,h(1) = 2$, so $h(c x) \ne c\,h(x)$ for $c = 2$, $x = 1$.

> **NOTE:**
>
> **Exercise 3 (Testing whether a difference of scaled measurements is a linear map)** A score that scales two measurements and takes their difference, such as $3 x_1 - x_2$, is a common building block of a model. Let $f: \mathbb{R}^2 \to \mathbb{R}$ be $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 3 x_1 - x_2$.
>
> Is $f$ a [linear map](#def-linear-map)?
>
> > **TIP:**
> >
> > Check the two conditions in [Definition 7](#def-linear-map) one at a time, for any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^2$ and $c \in \mathbb{R}$.

> **NOTE:**
>
> *Solution 3*. Yes. For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}\in \mathbb{R}^2$, $f$ is [additive](#def-additive-function):
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})
> &= 3 (x_1 + y_1) - (x_2 + y_2)
> && \text{(}\href{linear-algebra-vectors.html#def-vector-addition}{\text{Definition~11 in Vectors}}\text{)}
> \\&= (3 x_1 - x_2) + (3 y_1 - y_2)
> && \text{(rearranging the terms)}
> \\&= f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) + f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}}).
> \end{aligned}$$
>
> For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^2$ and $c \in \mathbb{R}$, $f$ is [homogeneous](#def-homogeneous-function):
>
> $$\begin{aligned}
> f(c \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> &= 3 c x_1 - c x_2
> && \text{(}\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{)}
> \\&= c (3 x_1 - x_2)
> && \text{(factoring out } c \text{)}
> \\&= c f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}).
> \end{aligned}$$
>
> Since $f$ is both, it is a [linear map](#def-linear-map).

> **NOTE:**
>
> **Definition 8 (Linear operator)** A **linear operator** on $\mathbb{R}^p$ is a linear map ([Definition 7](#def-linear-map)) from $\mathbb{R}^p$ to itself, that is, a linear map $f : \mathbb{R}^p \to \mathbb{R}^p$ whose input and output have the same length. Some authors use “operator” more loosely, for any linear map.

> **NOTE:**
>
> **Example 11 (A linear operator, and a linear map that is not one)** The map $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (2 x_1,\ x_1 + x_2)$ from [Example 10](#exm-linear-map) sends $\mathbb{R}^2$ to $\mathbb{R}^2$, so it is a linear operator on $\mathbb{R}^2$. The linear map $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = x_1 + x_2$ sends $\mathbb{R}^2$ to $\mathbb{R}$, so it is linear but not an operator: its outputs have length $1$, not $2$.

> **NOTE:**
>
> **Exercise 4 (Testing whether a projection is a linear operator)** Dropping the last coordinate of a point in $\mathbb{R}^3$ projects it onto a plane, as a shadow does. Let $f: \mathbb{R}^3 \to \mathbb{R}^2$ be $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (x_1, x_2)$. This $f$ is a [linear map](#def-linear-map).
>
> Is $f$ a [linear operator](#def-linear-operator) on $\mathbb{R}^3$?
>
> > **TIP:**
> >
> > Write $f$ as $f: \mathbb{R}^p \to \mathbb{R}^m$, and compare $p$ with $m$ as in [Definition 8](#def-linear-operator).

> **NOTE:**
>
> *Solution 4*. No. A [linear operator](#def-linear-operator) on $\mathbb{R}^3$ sends $\mathbb{R}^3$ to $\mathbb{R}^3$. The outputs of $f$ lie in $\mathbb{R}^2$, not $\mathbb{R}^3$, so $f$ is a [linear map](#def-linear-map) but not a linear operator.

# 3 Properties of linear maps

> **NOTE:**
>
> **Theorem 2 (A linear map sends zero to zero)** If $f: \mathbb{R}^p \to \mathbb{R}^m$ is a linear map ([Definition 7](#def-linear-map)), then $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$.

> **NOTE:**
>
> *Proof*. On the left, $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is the zero vector of length $p$; on the right, it is the zero vector of length $m$.
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})
> &= f(0 \cdot\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})
> && \text{(every entry of } 0 \cdot\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\text{ is } 0 \cdot 0 = 0 \text{; }\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{)}
> \\&= 0 \cdot f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})
> && \text{(homogeneity, with } c = 0 \text{ and } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}\text{)}
> \\&= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}
> && \text{(every entry of } 0 \cdot f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) \text{ is } 0 \text{; }\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{)}
> \end{aligned}$$

> **NOTE:**
>
> **Example 12 (Ruling out linearity at zero)** In [Example 10](#exm-linear-map), $g(x) = x + 1$ has $g(0) = 1 \neq 0$, so by [Theorem 2](#thm-linear-map-zero) it is not linear, without checking additivity or homogeneity.
>
> Sending $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ is necessary but not sufficient: $h(x) = x^2$ in the same example has $h(0) = 0$ and is still not linear.

> **NOTE:**
>
> **Exercise 5 (Ruling out a linear map from its value at zero)** [Theorem 2](#thm-linear-map-zero) gives a quick test: a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) that does not send $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ cannot be a [linear map](#def-linear-map). Let $g: \mathbb{R}^2 \to \mathbb{R}^2$ be
>
> $$g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (x_1 + x_2,\ x_2 - 1).$$
>
> Is $g$ a [linear map](#def-linear-map)?
>
> > **TIP:**
> >
> > Compute $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}})$.

> **NOTE:**
>
> *Solution 5*. No.
>
> $$g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = (0 + 0,\ 0 - 1) = (0, -1) \ne \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}.$$
>
> Every [linear map](#def-linear-map) sends $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ to $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}$ by [Theorem 2](#thm-linear-map-zero), so $g$ is not one.

> **NOTE:**
>
> **Theorem 3 (Multiplying by a matrix is a linear map)** For any $m \times p$ matrix $\mathbf{A}$, the function $f: \mathbb{R}^p \to \mathbb{R}^m$ defined by $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ is a linear map ([Definition 7](#def-linear-map)).

> **NOTE:**
>
> *Proof*. Both conditions are checked one entry at a time. For each $i \in \{1, \ldots, m\}$, additivity:
>
> $$\begin{aligned}
> \mathopen{}\left(\mathbf{A}(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})\right)\mathclose{}_i
> &= \sum_{j=1}^pa_{ij} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})_j
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~4 in Matrix Multiplication}}\text{)}
> \\&= \sum_{j=1}^pa_{ij} (x_j + y_j)
> && \text{(}\href{linear-algebra-vectors.html#def-vector-addition}{\text{Definition~11 in Vectors}}\text{)}
> \\&= \sum_{j=1}^p(a_{ij} x_j + a_{ij} y_j)
> && \text{(multiplication distributes over addition)}
> \\&= \sum_{j=1}^pa_{ij} x_j + \sum_{j=1}^pa_{ij} y_j
> && \text{(a sum of sums splits)}
> \\&= (\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})_i + (\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})_i
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~4 in Matrix Multiplication}}\text{)}
> \\&= (\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}+ \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{y}}\vphantom{y}})_i
> && \text{(}\href{linear-algebra-vectors.html#def-vector-addition}{\text{Definition~11 in Vectors}}\text{)}
> \end{aligned}$$
>
> and homogeneity:
>
> $$\begin{aligned}
> \mathopen{}\left(\mathbf{A}(c\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})\right)\mathclose{}_i
> &= \sum_{j=1}^pa_{ij} (c\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})_j
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~4 in Matrix Multiplication}}\text{)}
> \\&= \sum_{j=1}^pa_{ij}\, c\, x_j
> && \text{(}\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{)}
> \\&= \sum_{j=1}^pc\, a_{ij} x_j
> && \text{(products are symmetric)}
> \\&= c \sum_{j=1}^pa_{ij} x_j
> && \text{(a constant factor comes out of a sum)}
> \\&= c\, (\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})_i
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~4 in Matrix Multiplication}}\text{)}
> \\&= (c\, \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})_i
> && \text{(}\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{)}
> \end{aligned}$$
>
> The four algebra rules cited here are on the [algebra page](https://morrison-lab.github.io/mds/algebra.html): [distributivity](https://morrison-lab.github.io/mds/algebra-sums.html#thm-mult-distr), [a sum of sums](https://morrison-lab.github.io/mds/algebra-sums.html#thm-sum-of-sums), [symmetry of products](https://morrison-lab.github.io/mds/algebra-sums.html#thm-prod-symmetric), and [a constant factor](https://morrison-lab.github.io/mds/algebra-sums.html#thm-sum-constant-factor).

> **NOTE:**
>
> **Exercise 6 (Recognizing a linear map as multiplication by a matrix)** [Theorem 3](#thm-matrix-map-linear) saves checking additivity and homogeneity by hand: a [function](https://morrison-lab.github.io/mcs/functions.html#def-function) that multiplies its input by a fixed [matrix](linear-algebra-matrices.llms.md#def-matrix) is a [linear map](#def-linear-map). Let $f: \mathbb{R}^2 \to \mathbb{R}^2$ be
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (x_1 + 2 x_2,\ 3 x_1 - x_2).$$
>
> Is $f$ a [linear map](#def-linear-map)?
>
> > **TIP:**
> >
> > Find a $2 \times 2$ [matrix](linear-algebra-matrices.llms.md#def-matrix) $\mathbf{A}$ with $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, using [Definition 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult).

> **NOTE:**
>
> *Solution 6*. Yes. Let
>
> $$\mathbf{A} = \begin{bmatrix} 1 & 2 \\ 3 & -1 \end{bmatrix}.$$
>
> By [Definition 4 in Matrix Multiplication](linear-algebra-matrix-multiplication.llms.md#def-matvec-mult),
>
> $$\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \begin{bmatrix} 1 \cdot x_1 + 2 \cdot x_2 \\ 3 \cdot x_1 + (-1) \cdot x_2 \end{bmatrix}
> = \begin{bmatrix} x_1 + 2 x_2 \\ 3 x_1 - x_2 \end{bmatrix}
> = f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}).$$
>
> So $f$ multiplies its input by $\mathbf{A}$, and $f$ is a [linear map](#def-linear-map) by [Theorem 3](#thm-matrix-map-linear).

> **NOTE:**
>
> **Theorem 4 (A linear map preserves linear combinations)** If $f: \mathbb{R}^p \to \mathbb{R}^m$ is a linear map ([Definition 7](#def-linear-map)), then for any vectors $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1, \ldots, \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_k \in \mathbb{R}^p$ and any coefficients $c_1, \ldots, c_k \in \mathbb{R}$:
>
> $$f\mathopen{}\left(\sum_{j=1}^{k} c_j \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_j\right)\mathclose{} = \sum_{j=1}^{k} c_j f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_j)$$

> **NOTE:**
>
> *Proof*. By [induction](https://morrison-lab.github.io/mcs/proof-writing.html#def-proof-by-induction) on $k$. For $k = 1$, the claim $f(c_1 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1) = c_1 f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1)$ is homogeneity.
>
> Suppose the claim holds for $k$ vectors. Then for $k + 1$:
>
> $$\begin{aligned}
> f\mathopen{}\left(\sum_{j=1}^{k+1} c_j \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_j\right)\mathclose{}
> &= f\mathopen{}\left(\sum_{j=1}^{k} c_j \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_j + c_{k+1} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_{k+1}\right)\mathclose{}
> && \text{(split off the last term)}
> \\&= f\mathopen{}\left(\sum_{j=1}^{k} c_j \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_j\right)\mathclose{} + f(c_{k+1} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_{k+1})
> && \text{(additivity)}
> \\&= \sum_{j=1}^{k} c_j f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_j) + f(c_{k+1} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_{k+1})
> && \text{(induction hypothesis)}
> \\&= \sum_{j=1}^{k} c_j f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_j) + c_{k+1} f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_{k+1})
> && \text{(homogeneity)}
> \\&= \sum_{j=1}^{k+1} c_j f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_j)
> && \text{(join the last term back on)}
> \end{aligned}$$

> **NOTE:**
>
> **Exercise 7 (Evaluating a linear map on a linear combination)** A [linear map](#def-linear-map) is determined on a [linear combination](linear-algebra-vectors.llms.md#def-linear-combination) of vectors by its values on those vectors alone. Let $f: \mathbb{R}^2 \to \mathbb{R}^2$ be a linear map with
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1) = \begin{bmatrix} 1 \\ 2 \end{bmatrix},
> \qquad
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2) = \begin{bmatrix} 0 \\ -1 \end{bmatrix}.$$
>
> Find $f(3 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1 - 2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2)$.
>
> > **TIP:**
> >
> > Apply [Theorem 4](#thm-linear-map-lincom) with $c_1 = 3$ and $c_2 = -2$.

> **NOTE:**
>
> *Solution 7*. $$\begin{aligned}
> f(3 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1 - 2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2)
> &= 3 f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_1) - 2 f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{v}}\vphantom{v}}_2)
> && \text{(}\href{#thm-linear-map-lincom}{\text{Theorem~4}}\text{)}
> \\&= 3 \begin{bmatrix} 1 \\ 2 \end{bmatrix} - 2 \begin{bmatrix} 0 \\ -1 \end{bmatrix}
> && \text{(the given values)}
> \\&= \begin{bmatrix} 3 \\ 6 \end{bmatrix} - \begin{bmatrix} 0 \\ -2 \end{bmatrix}
> && \text{(}\href{linear-algebra-matrices.html#def-scalar-mult}{\text{Definition~9 in Matrices}}\text{)}
> \\&= \begin{bmatrix} 3 \\ 8 \end{bmatrix}
> && \text{(subtracting entry by entry)}
> \end{aligned}$$

# 4 The matrix of a linear map

> **NOTE:**
>
> **Theorem 5 (Every linear map is multiplication by a matrix)** If $f: \mathbb{R}^p \to \mathbb{R}^m$ is a linear map ([Definition 7](#def-linear-map)), then there is exactly one $m \times p$ matrix $\mathbf{A}$ such that
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\quad \text{for all } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$$
>
> [Column](linear-algebra-matrices.llms.md#def-matrix-column) $j$ of $\mathbf{A}$ is $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)$, the value of $f$ at the $j$th [indicator vector](linear-algebra-vectors.llms.md#def-indicator-vector). The entries of $\mathbf{A}$ are ${a_{i j}} = \mathopen{}\left(f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)\right)\mathclose{}_i$.

> **NOTE:**
>
> *Proof*. **Existence.** Let $\mathbf{A}$ be the $m \times p$ matrix with ${a_{i j}} = \mathopen{}\left(f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)\right)\mathclose{}_i$. For any $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p$,
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> &= f\mathopen{}\left(\sum_{j=1}^px_j \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j\right)\mathclose{}
> && \text{(}\href{linear-algebra-vectors.html#thm-standard-basis-expansion}{\text{Theorem~4 in Vectors}}\text{)}
> \\&= \sum_{j=1}^px_j f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)
> && \text{(}\href{#thm-linear-map-lincom}{\text{Theorem~4}}\text{)}
> \end{aligned}
> \tag{11}$$
>
> and entry $i$ of that sum is
>
> $$\begin{aligned}
> \mathopen{}\left(\sum_{j=1}^px_j f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)\right)\mathclose{}_i
> &= \sum_{j=1}^px_j \mathopen{}\left(f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)\right)\mathclose{}_i
> && \text{(}\href{linear-algebra-vectors.html#def-linear-combination}{\text{Definition~13 in Vectors}}\text{, entry by entry)}
> \\&= \sum_{j=1}^px_j {a_{i j}}
> && \text{(definition of } \mathbf{A} \text{)}
> \\&= \sum_{j=1}^p{a_{i j}} x_j
> && \text{(products are symmetric)}
> \\&= (\mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})_i
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~4 in Matrix Multiplication}}\text{)}
> \end{aligned}
> \tag{12}$$
>
> **Uniqueness.** Suppose $\mathbf{B}$ is any $m \times p$ matrix with $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{B}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ for all $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$. Taking $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j$, for each $i$:
>
> $$\begin{aligned}
> \mathopen{}\left(f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)\right)\mathclose{}_i
> &= (\mathbf{B}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)_i
> && \text{(assumption on } \mathbf{B} \text{)}
> \\&= \sum_{k=1}^{p} {b_{i k}} (\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)_k
> && \text{(}\href{linear-algebra-matrix-multiplication.html#def-matvec-mult}{\text{Definition~4 in Matrix Multiplication}}\text{)}
> \\&= {b_{i j}} \cdot 1 + \sum_{k \neq j} {b_{i k}} \cdot 0
> && \text{(}\href{linear-algebra-vectors.html#def-indicator-vector}{\text{Definition~23 in Vectors}}\text{, splitting off the } k = j \text{ term)}
> \\&= {b_{i j}} + 0
> && \text{(times } 1 \text{ changes nothing; times } 0 \text{ gives } 0 \text{)}
> \\&= {b_{i j}}
> && \text{(adding } 0 \text{ changes nothing)}
> \end{aligned}
> \tag{13}$$
>
> So
>
> $$\begin{aligned}
> {b_{i j}} &= \mathopen{}\left(f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)\right)\mathclose{}_i \\
> &= {a_{i j}}
> \end{aligned}
> \tag{14}$$
>
> for every $i$ and $j$, and $\mathbf{B} = \mathbf{A}$.

> **NOTE:**
>
> **Definition 9 (Matrix of a linear map)** The **matrix of** a linear map $f: \mathbb{R}^p \to \mathbb{R}^m$ is the unique $m \times p$ matrix $\mathbf{A}$ with $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ for all $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ ([Theorem 5](#thm-linear-map-matrix)). Its [columns](linear-algebra-matrices.llms.md#def-matrix-column) are the values of $f$ at the [indicator vectors](linear-algebra-vectors.llms.md#def-indicator-vector):
>
> $$\mathbf{A} = \begin{bmatrix} f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) & \cdots & f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_p) \end{bmatrix}
> \tag{15}$$

> **NOTE:**
>
> **Example 13 (Finding the matrix of a linear map)** For $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (2 x_1,\ x_1 + x_2)$ from [Example 10](#exm-linear-map), the values of $f$ at the indicator vectors are
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) &= \begin{bmatrix}2 \cdot 1 \\ 1 + 0\end{bmatrix} \\
> &= \begin{bmatrix}2 \\ 1\end{bmatrix}
> \end{aligned}
> \tag{16}$$
>
> and
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2) &= \begin{bmatrix}2 \cdot 0 \\ 0 + 1\end{bmatrix} \\
> &= \begin{bmatrix}0 \\ 1\end{bmatrix}.
> \end{aligned}
> \tag{17}$$
>
> These two [vectors](linear-algebra-vectors.llms.md#def-column-vector) are the [columns of](linear-algebra-matrices.llms.md#def-matrix-column) the [matrix of](#def-matrix-of-linear-map) $f$:
>
> $$\mathbf{A} = \begin{bmatrix}2 & 0 \\ 1 & 1\end{bmatrix}
> \tag{18}$$

> **NOTE:**
>
> **Exercise 8 (Evaluating a linear map from its values on the indicator vectors)** By [Theorem 5](#thm-linear-map-matrix), the values of a [linear map](#def-linear-map) at the [indicator vectors](linear-algebra-vectors.llms.md#def-indicator-vector) determine it everywhere. Let $f: \mathbb{R}^2 \to \mathbb{R}^2$ be a linear map with
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) = \begin{bmatrix} 1 \\ 3 \end{bmatrix},
> \qquad
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2) = \begin{bmatrix} -2 \\ 0 \end{bmatrix}.
> \tag{19}$$
>
> Find $f\mathopen{}\left(\begin{bmatrix} 4 \\ 1 \end{bmatrix}\right)\mathclose{}$.
>
> > **TIP:**
> >
> > Build the [matrix of](#def-matrix-of-linear-map) $f$ from the two given values, then multiply.

> **NOTE:**
>
> *Solution 8*. By [Theorem 5](#thm-linear-map-matrix), $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$, where [column](linear-algebra-matrices.llms.md#def-matrix-column) $j$ of $\mathbf{A}$ is $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)$:
>
> $$\mathbf{A} = \begin{bmatrix} 1 & -2 \\ 3 & 0 \end{bmatrix}.$$
>
> So
>
> $$f\mathopen{}\left(\begin{bmatrix} 4 \\ 1 \end{bmatrix}\right)\mathclose{}
> = \begin{bmatrix} 1 \cdot 4 + (-2) \cdot 1 \\ 3 \cdot 4 + 0 \cdot 1 \end{bmatrix}
> = \begin{bmatrix} 2 \\ 12 \end{bmatrix}.$$

> **NOTE:**
>
> **Exercise 9 (Finding the matrix of a linear map into** $\mathbb{R}^3$) The [matrix of a linear map](#def-matrix-of-linear-map) turns the map into a table of numbers that software can store and multiply. Let $f: \mathbb{R}^2 \to \mathbb{R}^3$ be the [linear map](#def-linear-map)
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (x_2,\ x_1,\ x_1 - x_2).$$
>
> Find the [matrix of](#def-matrix-of-linear-map) $f$.
>
> > **TIP:**
> >
> > [Column](linear-algebra-matrices.llms.md#def-matrix-column) $j$ of the matrix is $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)$.

> **NOTE:**
>
> *Solution 9*. The values of $f$ at the [indicator vectors](linear-algebra-vectors.llms.md#def-indicator-vector) are
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) &= \begin{bmatrix}0 \\ 1 \\ 1\end{bmatrix} \\
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2) &= \begin{bmatrix}1 \\ 0 \\ -1\end{bmatrix}.
> \end{aligned}
> \tag{20}$$
>
> The [matrix of](#def-matrix-of-linear-map) $f$ has these values as its [columns](linear-algebra-matrices.llms.md#def-matrix-column):
>
> $$\mathbf{A} = \begin{bmatrix} 0 & 1 \\ 1 & 0 \\ 1 & -1 \end{bmatrix}.$$
>
> It is $3 \times 2$, since $f$ sends $\mathbb{R}^2$ to $\mathbb{R}^3$.

> **NOTE:**
>
> **Example 14 (The image of the unit square under a linear map)**  
>
> Take the [linear map](#def-linear-map) $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (2 x_1,\ x_1 + x_2)$ of [Example 10](#exm-linear-map). The unit square is the [set](https://morrison-lab.github.io/mcs/sets.html#def-set) of [points](linear-algebra-vectors.llms.md#def-real-coordinate-space) whose two entries are between $0$ and $1$. Each of its points is $x_1 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1 + x_2 \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2$. [Theorem 4](#thm-linear-map-lincom) shows that $f$ sends it to $x_1 f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) + x_2 f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2)$, where $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) = (2, 1)$ and $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2) = (0, 1)$ ([Example 13](#exm-linear-map-matrix)). So the two arrows in [Figure 2](#fig-linear-map-unit-square), drawn from the [matrix of](#def-matrix-of-linear-map) $f$ one [column](linear-algebra-matrices.llms.md#def-matrix-column) at a time, fix the whole [image](https://morrison-lab.github.io/mcs/functions.html#def-image).
>
> > **NOTE:**
> >
> > Show code
> >
> > ``` downlit
> > panels <- c("input, x", "output, f(x)")
> > square <- tibble::tibble(x1 = c(0, 1, 1, 0), x2 = c(0, 0, 1, 1))
> > image <- dplyr::transmute(square, new_x1 = 2 * x1, new_x2 = x1 + x2)
> > corners <- dplyr::bind_rows(
> >   dplyr::mutate(square, panel = panels[1]),
> >   dplyr::transmute(image, x1 = new_x1, x2 = new_x2, panel = panels[2])
> > )
> > arrows <- tibble::tribble(
> >   ~panel, ~x1, ~x2, ~label_height, ~label,
> >   panels[1], 1, 0, 0.13, "e1 = (1, 0)",
> >   panels[1], 0, 1, 1.13, "e2 = (0, 1)",
> >   panels[2], 2, 1, 1.13, "f(e1) = (2, 1)",
> >   panels[2], 0, 1, 0.9, "f(e2) = (0, 1)"
> > )
> >
> > corners |>
> >   ggplot2::ggplot() +
> >   ggplot2::aes(x = x1, y = x2) +
> >   ggplot2::geom_polygon(fill = "#56B4E9", alpha = 0.35) +
> >   ggplot2::geom_segment(
> >     data = arrows,
> >     mapping = ggplot2::aes(x = 0, y = 0, xend = x1, yend = x2),
> >     arrow = ggplot2::arrow(length = grid::unit(0.1, "inches")),
> >     linewidth = 0.9
> >   ) +
> >   ggplot2::geom_text(
> >     data = arrows,
> >     mapping = ggplot2::aes(y = label_height, label = label),
> >     hjust = 0,
> >     nudge_x = 0.06
> >   ) +
> >   ggplot2::facet_wrap(ggplot2::vars(panel)) +
> >   ggplot2::coord_fixed(xlim = c(0, 3.1), ylim = c(0, 2.2)) +
> >   ggplot2::labs(x = "first coordinate", y = "second coordinate") +
> >   ggplot2::theme_bw()
> > ```
> >
> > [![Two panels on the same scale. The left panel, labeled input, shows the unit square with an arrow from the origin to (1, 0) and one to (0, 1). The right panel, labeled output, shows the parallelogram with corners (0, 0), (2, 1), (2, 2), and (0, 1), with an arrow from the origin to (2, 1) and one to (0, 1).](linear-algebra-linear-maps_files/figure-html/linear-map-unit-square-plot-1.png)](linear-algebra-linear-maps_files/figure-html/linear-map-unit-square-plot-1.png "Figure 2: The unit square (left) and its image under f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (2 x_1,\ x_1 + x_2) (right).  The image is the parallelogram whose sides from the origin are f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) and f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2). The origin stays where it is.")
> >
> > Figure 2: The unit square (left) and its [image](https://morrison-lab.github.io/mcs/functions.html#def-image) under $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = (2 x_1,\ x_1 + x_2)$ (right). The image is the parallelogram whose sides from the origin are $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1)$ and $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2)$. The origin stays where it is.

> **NOTE:**
>
> **Corollary 1 (Linear functions from vectors to numbers)** A function $f: \mathbb{R}^p \to \mathbb{R}$ is linear ([Definition 7](#def-linear-map)) [if and only if](https://morrison-lab.github.io/mcs/chapters/propositional-logic.html#def-iff) there is a [vector](linear-algebra-vectors.llms.md#def-column-vector) $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}\in \mathbb{R}^p$ such that
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}} \quad \text{for all } \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^p \tag{21}$$
>
> and then $w_j = f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)$ for each $j$. Every [linear function](#def-linear-map) from vectors to numbers is a [dot product](linear-algebra-vectors.llms.md#def-dot-product) with one fixed vector.

> **NOTE:**
>
> *Proof*. **If** $f$ is linear. [Theorem 5](#thm-linear-map-matrix) with $m = 1$ gives a $1 \times p$ matrix $\mathbf{A}$ with $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ and ${a_{1 j}} = f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)$. Let $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ be the [vector](linear-algebra-vectors.llms.md#def-column-vector) with $w_j = {a_{1 j}}$, so that $\mathbf{A} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}}^{\top}$. Then
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}})
> &= \mathbf{A}\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && \text{(}\href{#thm-linear-map-matrix}{\text{Theorem~5}}\text{)}
> \\&= \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}
> && (\mathbf{A} = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}}^{\top})
> \end{aligned}
> \tag{22}$$
>
> and
>
> $$\begin{aligned}
> w_j &= {a_{1 j}} \\
> &= f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j).
> \end{aligned}
> \tag{23}$$
>
> **If** $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = {\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}}^{\top} \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$. Here ${\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}}^{\top}$ is a $1 \times p$ matrix, so $f$ is linear by [Theorem 3](#thm-matrix-map-linear).

> **NOTE:**
>
> **Example 15 (A linear function from** $\mathbb{R}^2$ to $\mathbb{R}$) $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 3 x_1 + 5 x_2$ is $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ with $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}= {(3, 5)}^{\top}$, so it is linear by [Corollary 1](#cor-linear-scalar). The entries of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ are the values at the [indicator vectors](linear-algebra-vectors.llms.md#def-indicator-vector):
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) &= 3 \cdot 1 + 5 \cdot 0 \\
> &= 3
> \end{aligned}
> \tag{24}$$
>
> and
>
> $$\begin{aligned}
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2) &= 3 \cdot 0 + 5 \cdot 1 \\
> &= 5.
> \end{aligned}
> \tag{25}$$
>
> $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 3 x_1 + 5 x_2 + 1$ is not linear, because $g(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{0}}\vphantom{0}}) = 1 \neq 0$ ([Theorem 2](#thm-linear-map-zero)).

> **NOTE:**
>
> **Exercise 10 (Finding the weight vector of a linear function)** [Corollary 1](#cor-linear-scalar) says that a [linear function](#def-linear-map) from [vectors](linear-algebra-vectors.llms.md#def-column-vector) to numbers is a [dot product](linear-algebra-vectors.llms.md#def-dot-product) with a vector of [weights](linear-algebra-vectors.llms.md#def-weight). Let $f: \mathbb{R}^3 \to \mathbb{R}$ be a [linear map](#def-linear-map) with
>
> $$f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_1) = 2,
> \qquad
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_2) = 0,
> \qquad
> f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_3) = -1.
> \tag{26}$$
>
> Find the vector $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$ with $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}} \cdot \mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}$ for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^3$.
>
> > **TIP:**
> >
> > [Corollary 1](#cor-linear-scalar) gives each entry $w_j$ of $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}$.

> **NOTE:**
>
> *Solution 10*. By [Corollary 1](#cor-linear-scalar), $w_j = f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{e}}\vphantom{e}}_j)$ for each $j$, so
>
> $$\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{w}}\vphantom{w}}= \begin{bmatrix} 2 \\ 0 \\ -1 \end{bmatrix}.
> \tag{27}$$
>
> Then $f(\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}) = 2 x_1 - x_3$ for every $\mathord{\smash[b]{\underset{\raise.3ex\hbox{$\scriptstyle\sim$}}{x}}\vphantom{x}}\in \mathbb{R}^3$.

> **TIP:**
>
> Two chapters of the [*Essence of linear algebra*](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) series by 3Blue1Brown show the results above geometrically:
>
> - [Linear transformations and matrices](https://www.youtube.com/watch?v=kYB8IZa5AuE) (Chapter 3) shows why a linear map is fixed by where it sends the indicator vectors, which become the columns of its matrix ([Definition 9](#def-matrix-of-linear-map)).
> - [Dot products and duality](https://www.youtube.com/watch?v=LyGKycYT2v0) (Chapter 9) shows why every linear map from $\mathbb{R}^p$ to $\mathbb{R}$ is a dot product with a fixed vector ([Corollary 1](#cor-linear-scalar)).

# Definitions on this page

- [Definition 1 (Preserving an operation)](#def-preserves-operation)
- [Definition 2 (Homomorphism)](#def-homomorphism)
- [Definition 3 (Endomorphism)](#def-endomorphism)
- [Definition 4 (Isomorphism)](#def-isomorphism)
- [Definition 5 (Additive function)](#def-additive-function)
- [Definition 6 (Homogeneous function)](#def-homogeneous-function)
- [Definition 7 (Linear map, linear transformation, linear function)](#def-linear-map)
- [Definition 8 (Linear operator)](#def-linear-operator)
- [Definition 9 (Matrix of a linear map)](#def-matrix-of-linear-map)

Back to top

## References

\[1\]

Wikipedia contributors, “Morphism — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Morphism>

\[2\]

Wikipedia contributors, “Endomorphism — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Endomorphism>

\[3\]

Wiktionary contributors, “Endomorphism — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/endomorphism>

\[4\]

Wikipedia contributors, “Isomorphism — Wikipedia, the free encyclopedia.” 2027. Available: <https://en.wikipedia.org/wiki/Isomorphism>

\[5\]

Wiktionary contributors, “Isomorphism — Wiktionary, the free dictionary.” 2027. Available: <https://en.wiktionary.org/wiki/isomorphism>

\[6\]

Wikipedia contributors, “Linear map — Wikipedia, the free encyclopedia.” 2026. Available: <https://en.wikipedia.org/wiki/Linear_map>
