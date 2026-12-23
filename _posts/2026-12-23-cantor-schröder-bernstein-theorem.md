---
layout: post
title: "Cantor-Schröder-Bernstein Theorem"
comments: false
description: ""
keywords: ""
math: true
---

The following lemma is nothing more than the weaker version of Tarski's Fixed Point Theorem.

> **Lemma 1:** Let $$(X, \leqslant)$$ be a complete lattice. If $$\psi : X \to X$$ is order-preserving, then $$\psi$$ has a fixed point.

*Proof.* Define $$A := \{a \in X : a \leqslant \psi(a)\}$$. Clearly $$\inf(X) \in A$$, so $$A$$ is nonempty, and therefore $$s := \sup(A)$$ exists.

Because $$\psi$$ is order-preserving, we have $$a \leqslant \psi(a) \leqslant \psi(s)$$ for all $$a \in A$$. Thus $$\psi(s)$$ is an upper bound of $$A$$, which gives $$s \leqslant \psi(s)$$. Applying $$\psi$$ once more yields $$\psi(s) \leqslant \psi(\psi(s))$$, so $$\psi(s) \in A$$, and hence $$\psi(s) \leqslant s$$. Antisymmetry gives $$s = \psi(s)$$, completing the proof.

# The Cantor–Bernstein–Schröder Theorem

> **Theorem:** Suppose there exist injective functions $$f : A \to B$$ and $$g : B \to A$$. Then there exists a bijection $$h : A \to B$$.

*Proof.* Consider the power set $$X = \mathcal{P}(A)$$ ordered by inclusion $$\subseteq$$. Then $$(X, \subseteq)$$ is a complete lattice with $$\inf(\mathcal{F}) = \bigcap \mathcal{F}$$ and $$\sup(\mathcal{F}) = \bigcup \mathcal{F}$$ for every $$\mathcal{F} \subseteq \mathcal{P}(A)$$.

Define $$\psi : \mathcal{P}(A) \to \mathcal{P}(A)$$ by

$$
\psi(S) = A \setminus g\big[B \setminus f[S]\big].
$$

Because $$f$$ and $$g$$ preserve inclusion (and taking complements reverses it), composing these operations makes $$\psi$$ order-preserving. By Lemma 1, $$\psi$$ has a fixed point $$S \subseteq A$$ such that

$$
S = \psi(S) = A \setminus g\big[B \setminus f[S]\big].
$$

Taking complements in $$A$$ gives

$$
A \setminus S = g\big[B \setminus f[S]\big].
$$

Since $$g$$ is injective, every $$a \in A \setminus S$$ has a unique preimage $$g^{-1}(a) \in B \setminus f[S]$$. Define $$h : A \to B$$ piecewise by

$$
h(a) := \begin{cases} f(a) & \text{if } a \in S, \\ g^{-1}(a) & \text{if } a \in A \setminus S. \end{cases}
$$

We verify that $$h$$ is a bijection:

- **Injectivity:** Suppose $$h(x) = h(y)$$ for $$x, y \in A$$. If $$x, y \in S$$, then $$f(x) = f(y)$$, so $$x = y$$ by injectivity of $$f$$. If $$x, y \in A \setminus S$$, then $$g^{-1}(x) = g^{-1}(y)$$, so $$x = y$$ by injectivity of $$g$$. Without loss of generality, suppose $$x \in S$$ and $$y \in A \setminus S$$; then $$f(x) = g^{-1}(y) \in B \setminus f[S]$$, contradicting $$f(x) \in f[S]$$.
- **Surjectivity:** Let $$y \in B$$. If $$y \in f[S]$$, then $$y = f(a)$$ for some $$a \in S$$, so $$h(a) = y$$. If $$y \in B \setminus f[S]$$, let $$a = g(y)$$. Then $$a \in g[B \setminus f[S]] = A \setminus S$$, so $$h(a) = g^{-1}(a) = y$$.

Since $$h$$ is both injective and surjective, it is a bijection, which was to be shown.