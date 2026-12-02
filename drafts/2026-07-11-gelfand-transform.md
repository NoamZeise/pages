---
layout: maths
title: The Gelfand Representation for C*-Algebras
category: Maths
---

The Gelfand Representation is a foundational idea in the study of C\*-algebras. 
This text collects and orders important properties, 
explaining the character space / spectrum of a C\*-algebra, and introducing the topology on this space. We show the link between the character space as the spectrum of an element, the Gelfand Theorem, which tells us that commutative unital C\*-algebras are isomorphic to the continuous functions on a compact space, and finally the continuous functional calculus. 

# The Character Space

Let $$A$$ be a C*-algebra, and consider the set of characters 

$$ \Omega(A) = \{ \chi : A \to \mathbb{C} \; | \;\chi\; \text{is a non-zero homomorphism} \}. $$

This is called the *character space* of $$A$$ (also called the spectrum and written $$\text{Spec}\: A$$). Given an element $$a \in A$$, we define the Gelfand transform of $$a$$ as the evaluation map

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

<div class="maths-highlight">
	$$ \sigma(a) = \{ \chi(a) \; : \; \chi \in \Omega(A)\}. $$
</div>

### The Non-Unital Case

When $$A$$ is non-unital, we define the spectrum of an element $$a \in A$$ by the spectrum in the
unitisation $$\tilde{A} = A \oplus \mathbb{C}$$ of $$A$$. Then the character space on $$\tilde{A}$$ is 

$$\Omega(\tilde{A}) = \{ \tilde{\chi} \; : \; \chi \in \Omega(A) \} \cup \{\tau\}. $$

Where $$\tilde{\chi}(a, \lambda) = \chi(a) + \lambda$$ and $$\tau(a, \lambda) = \lambda$$. Hence we have

$$ \sigma(a) = \{ \chi(a) \; : \; \chi \in \Omega(A)\} \cup \{0\} $$

## The Character Space is Locally Compact

Let $$A$$ be a C\*-algebra. 
Given a character $$\chi \in \Omega(A)$$, it is an exercise to show that $$\lVert \chi \rVert \leq 1$$. Importantly, this means the character space $$\Omega(A)$$ is contained within the closed unit ball of $$A^*$$. By [Banach-Alaoglu](https://en.wikipedia.org/wiki/Banach%E2%80%93Alaoglu_theorem#Statement), 
the closed unit ball in the weak* topology is compact. 
Thus, every element of the character space has a compact neighbourhood, and so $$\Omega(A)$$ is locally compact.

If we assume $$A$$ is unital, then let $$\chi \in \Omega(A)$$, we have $$\chi(1a) = \chi(1)\chi(a)$$, so $$\chi(1) = 1$$ for every non-zero character. Thus, any convergent net of characters $$(\chi_\lambda)_{\lambda\in\Lambda}$$ in $$\Omega(A)$$ must converge to a functional $$\chi \in A^*$$ with $$\chi(1) = 1$$. 

To show this is a character, let $$a, b \in A$$, then 

$$ \chi(ab) = \lim_\lambda \chi_\lambda(ab)= \lim_\lambda \chi_\lambda(a)\chi_\lambda(b) = \lim_\lambda \chi_\lambda(a)\lim_\lambda\chi_\lambda(b) = \chi(a)\chi(b), $$

as weak* convergence means $$\chi(a) = lim_\lambda \chi_\lambda(a)$$ for all $$a \in A$$.
Thus, if $$A$$ is a commutative unital C\*-algebra the spectrum $$\Omega(A)$$ is weak*-closed and hence compact

Thus the space $$C(\Omega(A))$$ is itself a C\*-algebra.

For $$A$$ non-unital we instead get $$C_0(\Omega(A))$$, that is, the continuous functions on $$\Omega(A)$$ which vanish as they go to infinity. This is also a C\*-algebra. 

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

This is Gelfand's theorem; $$\phi$$ is an isometric *-isomorphism, so every commutative unital C\*-algebra is isometrically \*-isomorphic to $$C(X)$$ for some compact space $$X$$. 

<div class="maths-highlight">
$$ A \cong C(\Omega(A)). $$ 
</div>

### The Non-Unital Case

In the non-unital case $$\Omega(A)$$ is only locally compact. 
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

# Continous Functional Calculus 

Consider a unital C\*-algebra $$A$$, then we call an element $$a \in A$$ normal if it commutes with its adjoint, that is
$$a^*a = aa^*$$. Then the C\*-algebra generated by this element and the unit will be commutative.

$$ C^*(a, 1) $$

is the smallest sub-C\*-algebra containing $$a$$ and $$1$$. 
Now define a map 

$$ \Sigma : \Omega(C^*(a, 1)) \to \sigma(a),  \;\;\chi \mapsto \chi(a). $$

When we consider the character space of $$ C^*(a, 1) $$, we know that 

$$ \sigma(a) = \{ \chi(a) \; : \; \chi \in \Omega(C^*(a, 1))\}. $$

so $$\Sigma$$ is surjective. 

Assume $$\chi(a) = \gamma(a)$$, then for basic element $$\lambda a^n (a^*)^m \in C^*(a, 1)$$, then 

$$ \chi(\lambda a^n (a^*)^m) = \lambda \chi(a)^n \overline{\chi(a)}^m = \lambda \gamma(a)^n \overline{\gamma(a)}^m = \gamma(\lambda a^n (a^*)^m) $$

so $$\chi = \gamma$$, thus our map is injective, so $$\Sigma$$ is a homeomorphism. We have 

<div class="maths-highlight">
$$ \sigma(a) \cong \Omega(C^*(a, 1)) $$
</div>

In the non-unital case we get similarly that $$ \sigma(a) \setminus \{0\} \cong \Omega(C^*(a)) $$.

## Functional Calculus 

Now, we have for $$a \in A$$ normal, $$C^*(a, 1)$$ is commutative and unital, so it is \*-isomorphic to $$C(\Omega(C^*(a, 1)))$$ via the Gelfand transform.
Thus we have a \*-isomorphism and a homeomorphism:

$$ \begin{align*} \phi &: C^*(a, 1) \to C(\Omega(C^*(a, 1))), \\
    \Sigma &: \Omega(C^*(a, 1)) \to \sigma(a). 
	\end{align*} $$

So take a continous function $$f : \sigma(a) \to \mathbb{C}$$ in $$C(\sigma(a))$$, then $$f \circ \Sigma : \Omega(C^*(a, 1)) \to \mathbb{C}$$ is continous, so $$f \in C(\Omega(C^*(a, 1)))$$. 
Finally we take the inverse under the Gelfand transform, $$\phi^{-1}(f \circ \Sigma) \in C^*(a, 1) \subset A$$.

Thus for $$f \in C(\sigma(a))$$ we write

$$ f(a) := \phi^{-1}(f \circ \Sigma) $$

as the element in $$A$$, which we consider the result of applying the function $$f$$ to $$a$$. 
So we have

<div class="maths-highlight">
$$ C(\sigma(a)) \cong C^*(a, 1) $$
</div>

## Properties of Functional Calculus

Because $$\phi$$ is a \*-isomorphism, we inherit the algebraic properties 

$$ \begin{align*}
	(\lambda f + g)(a) &= \lambda f(a) + g(a) \\
	(f g)(a) &= f(a) g(a) \\
	\overline{f}(a) &= f(a)^*.
\end{align*} $$

Take $$a \in A$$ normal, then $$\hat{a} \in C(\Omega(C^*(a, 1)))$$, for $$\lambda \in \sigma(a)$$, 
$$\Sigma^{-1}(\lambda)$$ is the unique character $$\chi$$ such that $$\chi(a) = \lambda$$. Thus

$$ \hat{a}(\Sigma^{-1}(\lambda)) = \hat{a}(\chi) = \chi(a) = \lambda $$

meaning $$a \mapsto \text{id}_{\sigma(a)}$$ under the identification of $$C^*(a, 1)$$ with $$C(\sigma(a))$$. 

We will now just write $$a$$ for the identity function on $$\sigma(a)$$. We can construct polynomials 
