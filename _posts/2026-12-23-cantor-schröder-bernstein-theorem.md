---
layout: post
title: "Cantor-Schröder-Bernstein Theorem"
comments: false
description: ""
keywords: ""
math: true
---

# Fixed Points on Complete Lattices

> **Theorem 1 (Knaster–Tarski).** Let $$(X, \le)$$ be a complete lattice. If $$\psi : X \to X$$ is order-preserving, then $$\psi$$ has a fixed point.

*Proof.* Define the subset

$$
A := \{a \in X : a \le \psi(a)\}.
$$

First, we show that $$A$$ is nonempty. Because $$(X, \le)$$ is a complete lattice, every subset of $$X$$ (including $$X$$ itself) has a greatest lower bound. In particular, $$\inf(X) \in X$$ exists and satisfies $$\inf(X) \le x$$ for every $$x \in X$$. Applying this to $$x = \psi(\inf(X))$$ gives $$\inf(X) \le \psi(\inf(X))$$, so $$\inf(X) \in A$$.

Since $$A$$ is nonempty and $$(X, \le)$$ is a complete lattice, its least upper bound $$s := \sup(A)$$ exists in $$X$$. We establish $$s = \psi(s)$$ by proving both inequalities.

To show $$s \le \psi(s)$$, take any $$a \in A$$. By definition of $$A$$, we have $$a \le \psi(a)$$, and because $$s$$ is an upper bound of $$A$$, we also have $$a \le s$$. Since $$\psi$$ is order-preserving, $$a \le s$$ implies $$\psi(a) \le \psi(s)$$, so $$a \le \psi(a) \le \psi(s)$$. Hence $$\psi(s)$$ is an upper bound of $$A$$. Because $$s$$ is the *least* upper bound of $$A$$, it follows that $$s \le \psi(s)$$.

To show $$\psi(s) \le s$$, apply the order-preserving map $$\psi$$ to the inequality $$s \le \psi(s)$$. This yields $$\psi(s) \le \psi(\psi(s))$$, which means $$\psi(s) \in A$$. Since $$s$$ is an upper bound of $$A$$, we must have $$\psi(s) \le s$$.

By antisymmetry of $$\le$$, we conclude that $$s = \psi(s)$$.

# The Cantor–Bernstein–Schröder Theorem

> **Theorem 2.** Suppose there exist injective functions $$f : A \to B$$ and $$g : B \to A$$. Then there exists a bijection $$h : A \to B$$.

*Proof.* Let $$X = \mathcal{P}(A)$$ ordered by set inclusion $$\subseteq$$.

For any $$\mathcal{F} \subseteq \mathcal{P}(A)$$, let $$\bigcup \mathcal{F}$$ and $$\bigcap \mathcal{F}$$ denote the union and intersection of its members, with $$\bigcup \emptyset = \emptyset$$ and $$\bigcap \emptyset = A$$.

Every $$S \in \mathcal{F}$$ satisfies $$S \subseteq \bigcup \mathcal{F}$$, so $$\bigcup \mathcal{F}$$ is an upper bound of $$\mathcal{F}$$. If $$U$$ is any other upper bound of $$\mathcal{F}$$, then every $$S \in \mathcal{F}$$ satisfies $$S \subseteq U$$, so $$\bigcup \mathcal{F} \subseteq U$$; thus $$\sup(\mathcal{F}) = \bigcup \mathcal{F}$$.

Symmetrically, $$\bigcap \mathcal{F} \subseteq S$$ for all $$S \in \mathcal{F}$$, so $$\bigcap \mathcal{F}$$ is a lower bound of $$\mathcal{F}$$. Any lower bound $$L$$ of $$\mathcal{F}$$ satisfies $$L \subseteq S$$ for every $$S \in \mathcal{F}$$, hence $$L \subseteq \bigcap \mathcal{F}$$; thus $$\inf(\mathcal{F}) = \bigcap \mathcal{F}$$.

Now, define $$\psi : \mathcal{P}(A) \to \mathcal{P}(A)$$ by

$$
\psi(S) := A \setminus g\big[B \setminus f[S]\big].
$$

Direct images preserve inclusion, so $$S_1 \subseteq S_2$$ implies $$f[S_1] \subseteq f[S_2]$$ and $$U_1 \subseteq U_2$$ implies $$g[U_1] \subseteq g[U_2]$$, whereas complementation reverses inclusion, so $$T_1 \subseteq T_2$$ implies $$B \setminus T_2 \subseteq B \setminus T_1$$. Composing two order-preserving maps with two order-reversing maps yields an order-preserving map:

$$
S_1 \subseteq S_2 \implies f[S_1] \subseteq f[S_2] \implies B \setminus f[S_2] \subseteq B \setminus f[S_1] \implies g\big[B \setminus f[S_2]\big] \subseteq g\big[B \setminus f[S_1]\big] \implies \psi(S_1) \subseteq \psi(S_2).
$$

By Theorem 1, $$\psi$$ has a fixed point $$S \subseteq A$$ satisfying

$$
S = A \setminus g\big[B \setminus f[S]\big].
$$

Taking complements in $$A$$ gives

$$
A \setminus S = g\big[B \setminus f[S]\big].
$$

In particular, $$A \setminus S \subseteq g[B]$$, so every $$a \in A \setminus S$$ lies in the image of $$g$$ and has at least one preimage in $$B \setminus f[S]$$. Because $$g$$ is injective, that preimage is unique, so $$g^{-1}(a) \in B \setminus f[S]$$ is well-defined. Define $$h : A \to B$$ by

$$
h(a) := \begin{cases}
f(a) & \text{if } a \in S, \\
g^{-1}(a) & \text{if } a \in A \setminus S.
\end{cases}
$$

To prove injectivity, suppose $$h(x) = h(y)$$ for $$x, y \in A$$. If $$x, y \in S$$, then $$f(x) = f(y)$$, which implies $$x = y$$ by injectivity of $$f$$. If $$x, y \in A \setminus S$$, then $$g^{-1}(x) = g^{-1}(y)$$, so applying $$g$$ to both sides gives $$x = y$$. If $$x \in S$$ and $$y \in A \setminus S$$ (the symmetric case is identical), then $$f(x) = g^{-1}(y) \in B \setminus f[S]$$, contradicting $$f(x) \in f[S]$$.

To prove surjectivity, let $$y \in B$$. If $$y \in f[S]$$, then $$y = f(a)$$ for some $$a \in S$$, so $$h(a) = y$$. If $$y \in B \setminus f[S]$$, set $$a := g(y)$$; then $$a \in g\big[B \setminus f[S]\big] = A \setminus S$$, so $$h(a) = g^{-1}(g(y)) = y$$.

Thus $$h$$ is a bijection.