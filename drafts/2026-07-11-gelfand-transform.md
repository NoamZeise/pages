---
layout: maths
title: The Gelfand Representation for C*-Algebras
category: Maths
---

The Gelfand Representation is an important foundational idea in the study of C\*-algebras. 
This text collects and orders important properties, 
explaining the character space / spectrum of a C\*-algebra, and introducing the topology on this space. We show the link between the character space as the spectrum of an element, the Gelfand Theorem, which tells us that commutative unital C\*-alegebras are isomorphic to the continous functions on a compact space, and finally the continous functional calculus. 

# The Character Space

Let $$A$$ be a C*-algebra, and consider the set of characters 

$$ \Omega(A) = \{ \chi : A \to \mathbb{C} \; | \;\chi\; \text{is a non-zero homomorphism} \}. $$

This is called the *character space*, or spectrum, of $$A$$ (sometimes written $$\text{Spec}\: A$$). Given an element $$a \in A$$, we define the Gelfand transform of $$a$$ as the evaluation map

$$\hat{a} : \Omega(A) \to \mathbb{C}, \;\;\; \chi \longmapsto \chi(a). $$

We endow the character space $$\Omega(A)$$ with the weakest topology that ensures each element $$\hat{a}$$ is continuous. 
Take an open set $$U \subset \mathbb{C}$$, the preimage is then 

$$\hat{a}^{-1}(U) = \{ \chi \in \Omega(A) : \chi(a) \in U \}. $$

We take all such preimages (for all elements $$a \in A$$ and all open sets $$U$$ in $$\mathbb{C}$$) as a subbase for the topology. The topology we use is the smallest topology containing the subbase as open sets. This is exactly the weak* topology on $$\Omega(A)$$.

<div class="sidenote">
<h3> Aside: Weak vs Weak* Topology</h3>

Given an algebra \(A\), its character space \(\Omega(A)\) is a subset of the topological dual space \(A^*\) (all bounded linear maps from \(A\) to \(\mathbb{C}\)). 
The weak* topology on \(A^*\) is the smallest topology that keeps
\(\hat{a} : f \mapsto f(a)\) continuous for every \(a \in A\). 
<br><br>

Each \(\hat{a}\) is an element of the double dual \(A^{**}\), that is, a bounded linear map from \(A^*\) to \(\mathbb{C}\). 
So the weak* topology requires a subset of \(A^{**}\) to be continuous.
On the other hand, the weak topology requires every single element of \(A^{**}\) to
be continuous. This is a stronger requirement than the weak* topology.
A subbasis for the weak topology is given by sets of the form

$$ \Phi^{-1}(U) = \{ \chi \in \Omega(A) : \Phi(\chi) \in U \}. $$

Where \(\Phi\) is an element of \(A^{**}\) and \(U \subset \mathbb{C}\). 
</div>

# The Spectrum

Let $$A$$ be a **commutative** C*-algebra, 
then the character space is closely related to the spectrum $$\sigma$$ of each element.

### The Unital Case

For $$a \in A$$ and $$\chi \in \Omega(A)$$, consider the value $$\lambda := \chi(a)$$.
$$A$$ is unital, so

$$ \chi(a - \lambda 1) = \chi(a) - \lambda = 0$$

Now, if $$a - \lambda 1$$ is invertible, let $$b$$ be its inverse. 
Then 

$$1 = \chi((a - \lambda 1)b) = \chi(a - \lambda 1)\chi(b) = 0,$$

a contradiction, __hence $$\chi(a) \in \sigma(a)$$__.

Now let $$\lambda \in \sigma(a)$$ and consider the set $$I = (a - \lambda)A$$.
We have $$1 \not \in I$$ because $$a - \lambda$$ is not invertible. For $$b \in A$$, $$bI = Ib = I$$ by commutativity of $$A$$. Thus $$I$$ is a two-sided proper ideal of $$A$$. 

Every proper ideal is contained in a proper maximal ideal $$M$$. The quotient $$A/M$$ is then a simple commutative C*-algebra. That is, it is isomorphic to $$\mathbb{C}$$. 

Hence $$A\cong M \oplus \mathbb{C}$$. We can thus define a character $$\chi : A \to \mathbb{C}$$ by
$$\tau(chi, \lambda) = \lambda$$ so that $$M = \text{ker}(\chi)$$. 
As $$a - \lambda \in M$$, $$\chi(a - \lambda) = 0$$, meaning $$\chi(a) = \lambda$$. 

Hence we have that for $$A$$ commutative and unital

$$ \sigma(a) = \{ \chi(a) \; : \; \chi \in \Omega(A)\}. $$

### The Non-Unital Case

When $$A$$ is non-unital, we define the spectrum of an element $$a \in A$$ by the spectrum in the
unitisation $$\tilde{A} = A \oplus \mathbb{C}$$ of $$A$$. Then the character space on $$\tilde{A}$$ is 

$$\Omega(\tilde{A}) = \{ \tilde{\chi} \; : \; \chi \in \Omega(A) \} \cup \{\tau\}. $$

Where $$\tilde{\chi}(a, \lambda) = \chi(a) + \lambda$$ and $$\tau(a, \lambda) = \lambda$$. Hence we have

$$ \sigma(a) = \{ \chi(a) \; : \; \chi \in \Omega(A)\} \cup \{0\} $$

## The Character Space is Locally Compact

Let $$A$$ be a C\*-alegbra. 
Given a character $$\chi \in \Omega(A)$$, it is an exercise to show that $$\lVert \chi \rVert \leq 1$$. Importantly, this means the character space $$\Omega(A)$$ is contained within the closed unit ball of $$A^*$$. By [Banach-Alaoglu](https://en.wikipedia.org/wiki/Banach%E2%80%93Alaoglu_theorem#Statement), 
the closed unit ball in the weak* topology is compact. 
Thus, every element of the character space has a compact neighbourhood, and so $$\Omega(A)$$ is locally compact.

If we assume $$A$$ is unital, then let $$\chi \in \Omega(A)$$, we have $$\chi(1a) = \chi(1)\chi(a)$$, so $$\chi(1) = 1$$ for every non-zero character. Thus, any convergent net of characters $$(\chi_\lambda)_{\lambda\in\Lambda}$$ in $$\Omega(A)$$ must converge to a functional $$\chi \in A^*$$ with $$\chi(1) = 1$$. 

To show this is a character, let $$a, b \in A$$, then 

$$ \chi(ab) = \lim_\lambda \chi_\lambda(ab)= \lim_\lambda \chi_\lambda(a)\chi_\lambda(b) = \lim_\lambda \chi_\lambda(a)\lim_\lambda\chi_\lambda(b) = \chi(a)\chi(b), $$

as weak* convergence means $$\chi(a) = lim_\lambda \chi_\lambda(a)$$ for all $$a \in A$$.
Thus, if $$A$$ is a commutative unital C\*-algebra the spectrum $$\Omega(A)$$ is weak*-closed and hence compact

Thus the space $$C(\Omega(A))$$ is itself a C\*-algebra.

For $$A$$ non-unital we instead get $$C_0(\Omega(A))$$, that is, the continous functions on $$\Omega(A)$$ which vanish as they go to infinity. This is also a C\*-algebra. 

# The Gelfand Theorem

Sometimes called the commutative Gelfand-Naimark theorem.

### The Unital Case

Let $$A$$ be a commutative unital C\*-algebra. We define a norm on $$C(\Omega(A))$$ by 

$$ || \psi ||_\infty = \sup_{\chi\in\Omega(A)} ||\psi(\chi)|| $$

Let $$\phi : A \to C(\Omega(A))$$ be the map to the Gelfand representation of each element of $$A$$.

$$ \phi(a) = \hat{a}. $$

Then

$$ || \phi(a) ||_\infty = \sup_{\chi\in\Omega(A)} ||\phi(a)\chi|| 
= \sup_{\chi\in\Omega(A)} ||\chi(a)|| 
= \sup_{\lambda\in\sigma(a)} |\lambda| = r(a). $$

We call $$r(a)$$ the _spectral radius_ of $$a$$.
For C\*-algebras, we have $$r(a) = ||a||$$, 
thus $$||\phi(a)|| = r(a) = ||a||$$, so $$\phi$$ is an isometry.

If we take $$a, b \in A$$ and $$\chi \in \Omega(A)$$, we have

$$ (\phi(a)\phi(b))\chi = (\hat{a}\hat{b})\chi = \chi(a)\chi(b) = \chi(ab) = \hat{ab}\chi = \phi(ab)\chi $$

and 

$$ \phi(a + b)\chi = \chi(a) + \chi(b) = \chi(a + b) = \phi(a + b)\chi $$

finally

$$ \phi(a^*)\chi = \chi(a^*) = \overline{\chi(a)} = \overline{\phi(a)\chi} $$

so that $$\phi$$ is a *-homomorphism. 

Let $$X = \phi(A)$$, then $$X$$ is a unital closed sub-*-algebra of $$C(\Omega(A))$$.
Let $$\chi \neq \rho \in \Omega(A)$$, then there is an $$a \in A$$ with $$\chi(a) \neq \rho(a)$$, so

$$ \phi(a)\chi \neq \phi(a)\rho. $$ 

This means $$B$$ separates points in $$\Omega(A)$$. Using the [Stone-Weierstrass theorem](https://en.wikipedia.org/wiki/Stone%E2%80%93Weierstrass_theorem#Stone%E2%80%93Weierstrass_theorem,_complex_version) we can conclude that $$B = C(\Omega(A))$$.

This is the Gelfand theorem; $$\phi$$ is an isometric *-isomorphism, so we can write 

$$ A \cong C(\Omega(A)). $$ 

### The Non-Unital Case

In the non-untail case $$\Omega(A)$$ is only locally compact. 
We consider the unitisation $$\tilde{A}$$, which has a compact spectrum. 
Then $$\tilde{A} \cong C(\Omega(\tilde{A}))$$,
let $$\phi$$ be the corresponding *-isomorphism given by the Gelfand representation, then we want to consider the image $$\phi(A)$$ of our non-unital part.
There is a single element $$\tau \in \Omega(\tilde{A})$$ with $$\ker(\tau) = A$$, given by

$$ \tau(a + \lambda) = \lambda $$

For $$\hat{a} \in \phi(A)$$ we have $$\hat{a}(\tau) = \tau(a) = 0$$.
Thus we have a C\*-subalgebra of $$C(\Omega(\tilde{A}))$$ given by $$\phi(A) = \{ f \in C(\Omega(\tilde{A})) : f(\tau) = 0 \}$$. 
The character $$\tau$$ is the compactification of $$\Omega(A)$$,
and requiring $$f(\tau) = 0$$ is the same as requiring the functions in $$\phi(A)$$ to approach zero as they approach the open parts of $$\Omega(A)$$. Thus 

$$ A \cong I = C_0(\Omega(A)). $$

# Functional Calculus 
