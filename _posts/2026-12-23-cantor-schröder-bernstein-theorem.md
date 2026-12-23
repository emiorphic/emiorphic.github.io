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

First, we show that $$A$$ is nonempty. Because $$(X, \le)$$ is a complete lattice, every subset of $$X$$—including $$X$$ itself—has a greatest lower bound. In particular, $$\inf(X) \in X$$ exists and satisfies $$\inf(X) \le x$$ for every $$x \in X$$. Applying this to $$x = \psi(\inf(X))$$ gives $$\inf(X) \le \psi(\inf(X))$$, so $$\inf(X) \in A$$.

Since $$A$$ is nonempty and $$(X, \le)$$ is a complete lattice, its least upper bound $$s := \sup(A)$$ exists in $$X$$. We establish $$s = \psi(s)$$ by proving both inequalities.

To show $$s \le \psi(s)$$, take any $$a \in A$$. By definition of $$A$$, we have $$a \le \psi(a)$$, and because $$s$$ is an upper bound of $$A$$, we also have $$a \le s$$. Since $$\psi$$ is order-preserving, $$a \le s$$ implies $$\psi(a) \le \psi(s)$$, so $$a \le \psi(a) \le \psi(s)$$. Hence $$\psi(s)$$ is an upper bound of $$A$$. Because $$s$$ is the *least* upper bound of $$A$$, it follows that $$s \le \psi(s)$$.

To show $$\psi(s) \le s$$, apply the order-preserving map $$\psi$$ to the inequality $$s \le \psi(s)$$. This yields $$\psi(s) \le \psi(\psi(s))$$, which means $$\psi(s) \in A$$. Since $$s$$ is an upper bound of $$A$$, we must have $$\psi(s) \le s$$.

By antisymmetry of $$\le$$, we conclude $$s = \psi(s)$$.