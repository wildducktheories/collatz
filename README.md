# Collatz

Jon Seymour \<a\_beautiful\_k\@wildducktheories.com\>

Research notes and papers on the Collatz conjecture.

> *"Mathematics is not yet ready for such problems."* — Paul Erdős

---

## Papers

### Paper 77 — Mediants and Collatz: Constructing Generalised Collatz Trajectories via Rational Approximation *(working paper)*
[PDF](https://wildducktheories.github.io/collatz/papers/77-mediants-and-collatz/77-mediants-and-collatz.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/77-mediants-and-collatz/77-mediants-and-collatz.tex)

Applies the mediant tree of Paper 76 to generalised Collatz systems $(g, h)$ with odd
step $x \mapsto gx + q$ and even step $x \mapsto x/h$. A mediant word over
$\{\mathsf{O}, \mathsf{E}\}$ realising a good rational approximant to $\log_h g$ is
converted into a concrete starting integer $x_0$ via a modular-arithmetic pipeline.
Shows that the canonical greedy parity-sequence algorithm produces exactly the Sturmian
word for slope $1/(1+\log_h g)$, and compares with Eliahou's continued-fraction approach
to Collatz cycle bounds.

---

### Paper 76 — Rational Approximations via the Mediant Tree *(working paper)*
[PDF](https://wildducktheories.github.io/collatz/papers/76-rational-approximations/76-rational-approximations.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/76-rational-approximations/76-rational-approximations.tex)

Given an oracle for a real number $\theta > 1$, constructs a mediant tree of increasingly
precise rational approximants via weighted mediants, with the optimal integer weight given
by a closed-form formula. Proves that the mediant word encoding the approximation path is
identical to the Sturmian word with slope $1/(1+\theta)$ at all interior positions, with
the terminal symbol of each finite prefix fully characterised by the sign of $\Delta$.
Also establishes two structural invariants (universal $\mathsf{EE}$-prefix and palindrome
interior), and extends the construction to all real $\theta \notin \{0, 1\}$.

Companion visualisation: [Mediant Parity app](https://wildducktheories.github.io/collatz/apps/mediant-parity/dist/).

---

### Paper 60 — A Deterministic Strengthening of the Relaxed Collatz Conjecture *(working paper)*
[PDF](https://wildducktheories.github.io/collatz/papers/60-12-mod-16/60-12-mod-16.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/60-12-mod-16/60-12-mod-16.tex)

Introduces a deterministic map $\mathcal{M}$ that coincides with the standard Collatz map except on
the residue class $n \equiv 12 \pmod{16}$, where it applies $n \mapsto 3n+1$ in place of $n \mapsto n/2$.
Conjectures that every positive integer eventually reaches $1$ under $\mathcal{M}$.

The conjecture is strictly stronger than the Alekseyev relaxed Collatz conjecture and the result of
Price (2026) with respect to the target value $1$: those results guarantee the existence of *some*
path to $1$ under a non-deterministic relaxation, whereas this conjecture asserts convergence of a
single fixed deterministic map.

The structural mechanism is identified: forcing $n \equiv 12 \pmod{16}$ upward routes all such values
through $5 \pmod{8}$, which guarantees at least four consecutive halvings, replacing the weak
$3 \pmod{4}$ halving attractor (one guaranteed halving) of the standard map. This eliminates the
$1 \pmod{8} \to 3 \pmod{4}$ transition — the weakest link in the standard contraction chain — and
increases the D/U ratio by approximately 16% across tested orbits. Verified for all $n \leq 10^6$.
The certificate-based proof strategy of Price (2026) is identified as the natural candidate for
extension to a proof.

---

### Paper 61 — Permanent Non-Rigidity of the 5 mod 8 Syracuse Class Across All Scales *(working paper)*
[PDF](https://wildducktheories.github.io/collatz/papers/61-5mod8-scale-rigidity/61-5mod8-scale-rigidity.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/61-5mod8-scale-rigidity/61-5mod8-scale-rigidity.tex)

Defines a *scale-difference function* $D_k$ that compares, for each $n \equiv 5 \pmod 8$,
the target class $\pmod 8$ of $S(8n+5)$ with that of $S(8(n+4^k)+5)$: positions at which
the two differ. Empirical observation and 2-adic analysis show that $|D_k| = 4$ for every
$k \geq 1$ — the number of discrepancies is exactly four regardless of scale.

The four exceptional positions at scale $k$ are $r_{k-1} + i \cdot 4^{k-1}$ for $i = 0,1,2,3$,
where $r_{k-1} = 2(4^{k-1}-1)/3$. This sequence converges 2-adically to $-2/3$, the companion
of the exceptional residue sequence of Paper 64 converging to $-1/3$.

The result implies that the $5 \pmod 8$ class is *permanently non-rigid*: no finite modular
resolution ever stabilises its transition behaviour, in contrast to the rigid classes
$1, 3, 7 \pmod 8$ (rigid at $\pmod{32}$, $\pmod 8$, and $\pmod{16}$ respectively).
This is the local 2-adic signature of why finite-resolution congruence arguments cannot close
the Collatz conjecture: the $5 \pmod 8$ class retains infinite memory at every scale.

---

### Paper 64 — Rigidity of the Syracuse Transition Matrix *(working paper)*
[PDF](https://wildducktheories.github.io/collatz/papers/64-transitions/64-transitions.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/64-transitions/64-transitions.tex)

Proves that the Syracuse transition matrix $T[M]$ — whose $(r,j)$ entry is the
probability that $S(n) \equiv j \pmod{M}$ given $n \equiv r \pmod{M}$ — is
*almost entirely rigid*: for each odd residue $r$ with $v_2(3r+1) = v$, row $r$
is an exact arithmetic identity (independent of any measure or corpus) whenever
$2^{v+1} \mid M$ (ordinary integer divisibility). In that case every odd
$n \equiv r \pmod{M}$ has $v_2(3n+1) = v$ exactly, and the reachable targets
form an arithmetic progression of length $2^v$, each hit with probability
exactly $1/2^v$.

The only non-rigid rows are the *exceptional* residues — those for which $2^{v+1} \nmid M$.
At $M = 2^k$ there is exactly one such residue class, represented by
$r_k = (4^k-1)/3$. The sequence $r_1, r_2, \ldots = 1, 5, 21, 85, \ldots$
converges 2-adically to $-1/3$ — the singularity of the Syracuse map where
$3n+1 = 0$ and $v_2(3n+1) = +\infty$. All main claims machine-verified in
Lean 4/Mathlib by the Aristotle automated proof assistant.

---

### Paper 71 — The Structural Polynomial of a Parity Sequence and Its Applications *(working paper)*
[PDF](https://wildducktheories.github.io/collatz/papers/71-structural-polynomial/71-structural-polynomial.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/71-structural-polynomial/71-structural-polynomial.tex)

Develops a polynomial representation for parity sequences of generalised Collatz-type maps
$(g,h,q)$, working in the ring $\mathbb{Z}[g,h]$ rather than specialising immediately to
numerical values. The central object is the *structural polynomial* $k_w(g,h)$, which encodes
the accumulated additive contribution of the odd steps independently of the parameter $q$.

The main results are: (1) a *path identity* $h^e b = g^o a + q\,k_w(g,h)$; (2) a *geometric
polynomial theorem* showing that Steiner words $\mathrm{St}(\alpha,\beta)$ have
$k(g,h) = (g^\alpha - h^\alpha)/(g-h)$, independent of $\beta$; (3) a *composition rule*
$k_{Q\circ P} = g^{o_Q} k_P + h^{e_P} k_Q$; and (4) a *cycle element identity*
$a = q\,k_w/(h^e - g^o)$ giving the fixed point as a rational function of $(g,h,q)$.

Beyond these core results, the paper develops a system of five equivalent representations of
any parity sequence — its bits (the $p$-value), the structural polynomial $k_w(g,h)$, its
specialisation $k_w(3,2)$, the $\sigma$-polynomial $\sigma_w(u,v)$, and the Collatz orbit
$\phi_w$ — connected by explicitly invertible transformations, and unifies them in a single
diagram. A key illustration is the $5x+1$ cycle at $17$: the cycle element emerges as
$a = 1 \cdot 51/3 = 17$, where the near-miss $2^7 - 5^3 = 3$ is the arithmetic accident
that makes the cycle possible, visible as a polynomial phenomenon.

---

### Paper 67 — First-Principles Derivation of the Steiner Sentence Length Distribution *(working paper)*
[PDF](https://wildducktheories.github.io/collatz/papers/67-branch-length-distribution/67-branch-length-distribution.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/67-branch-length-distribution/67-branch-length-distribution.tex)

Proves that Steiner sentences in the Syracuse graph have length distribution
$P(\text{sentence length} = k) = 3^{k-1}/4^k$ for all $k \geq 1$.
A Steiner sentence is the maximal sequence of Steiner circuits between consecutive
nodes $\equiv 5 \pmod{8}$; each circuit in the sentence is a Steiner word.

The proof requires no ergodic theory and no appeal to the Collatz conjecture.
It rests on two classical arithmetic facts: the exact Syracuse transition matrix
mod 8 (rows 1 and 5 are uniform via $\gcd(3,2^j)=1$; rows 3 and 7 have forbidden
transitions forced by mod-16 arithmetic), and a structural invariant $d_3 = d_7$
(equal weight on residue classes 3 and 7 in the surviving distribution) that is
preserved unconditionally by the matrix. Given $d_3 = d_7$, the surviving mass
decays by exactly $3/4$ per step, yielding the formula.

Appendix A provides complete empirical validation: $10^5$ sentences sampled uniformly
over $[1, 10^{15}]$, chi-squared tests (naive $(1/2)^k$: $\chi^2 \approx 10^6$,
rejected; theory: $\chi^2 = 12.9$, $p = 0.61$, consistent), and figures on both
linear and log scales. Supersedes Paper 65.

---

### Paper 66 — 2-adic Valuations of $3n+1$ by Residue Class mod 8 *(working paper)*
[PDF](https://wildducktheories.github.io/collatz/papers/66-syracuse-geometric-means/66-syracuse-geometric-means.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/66-syracuse-geometric-means/66-syracuse-geometric-means.tex)

Proves that the 2-adic valuation $v_2(3n+1)$ under the Syracuse map is exactly
determined — or has an exactly determined expectation — by $n \bmod 8$:
classes 1, 3, 7 have constant valuations 2, 1, 1 (pointwise, for every $n$);
class 5 has exact expected valuation 4 (under natural density),
proved via $\gcd(3, 2^j) = 1$ and the tail-sum formula.

A corollary is the balance identity $c_1 + c_3 + c_5 + c_7 = 8$, whose
multiplicative form $3^4/2^8 = (3/4)^4$ shows the geometric mean of the four
asymptotic contraction ratios $3/2^{c_r}$ equals $3/4$ — the same $3/4$ that
governs the sentence length distribution of Paper 67.

Also proved: the full distribution $P(v_2(3n+1) = j \mid n \equiv 5 \pmod{8}) = 1/2^{j-2}$
for $j \geq 3$ (Proposition 4.1). All results machine-verified in Lean 4/Mathlib
by the Aristotle automated proof assistant.

---

### Paper 33 — A Regular Expression Language for the Collatz Graph *(working paper)*
[PDF](https://wildducktheories.github.io/collatz/papers/33-architecture/33-architecture.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/33-architecture/33-architecture.tex)

The architectural foundation of the programme. Constructs the mod-8 step taxonomy
from first principles, defines Steiner circuits, proves the 7-run length theorem and the
mod-24 parity-prefix completeness result, and states the regular-expression conjecture
`((7*3)?(1|5))*` characterising all odd Collatz paths. Proved results are clearly
distinguished from conjectures and material deferred to later papers.

---

### Paper 65 — The $3^{k-1}/4^k$ Distribution of Steiner Sentence Lengths *(superseded)*
[PDF](https://wildducktheories.github.io/collatz/papers/65-branch-distribution/65-branch-distribution.pdf) | [Source](https://wildducktheories.github.io/collatz/papers/65-branch-distribution/65-branch-distribution.tex)

The first attempt: an empirical discovery that Steiner sentence lengths follow
$P(k) = 3^{k-1}/4^k$ rather than the naive $(1/2)^k$. Samples $10^5$ random
entry points, confirms uniform sentence-start distribution, and reports chi-squared
tests decisively rejecting the naive model. Both conjectures stated here are proved
in Paper 67, which supersedes this paper and incorporates its experimental record.

---

### Paper 27 — A Regular-Language and Tree Representation of Odd Collatz Dynamics
[PDF](https://wildducktheories.github.io/collatz/papers/27-5mod8-regex/27-5mon8-regex.pdf)

Introduces the mod-8 step taxonomy and the regular expression `((7*3)?(1|5))*`
characterising odd Collatz paths. *Superseded by the four-paper campaign
(Papers 1, 5, 8, 0 — in preparation). Retained for reference.*

---

### Paper 21 — Extract Parameters
[PDF](https://wildducktheories.github.io/collatz/papers/21-extract-parameters/extract-parameters.pdf)

---

### Paper 14 — UV Polynomial
[PDF](https://wildducktheories.github.io/collatz/papers/14-uv-polynomial/uv-polynomial.pdf)

---

### Paper 1 (2023) — A Terminating, Non-Cyclic Path Towards the Collatz Conjecture
[PDF](https://wildducktheories.github.io/collatz/papers/01-terminating-non-cyclic/paper.pdf) | [Notebook](https://wildducktheories.github.io/collatz/papers/01-terminating-non-cyclic/paper.ipynb)

Derives the path identity $2^e x_n - 3^o x_0 = k$ and a recurrence relation for $k$.

---

## Apps

### Rational Approximants — Mediant Tree Visualiser
[Launch](https://wildducktheories.github.io/collatz/apps/rational-approximants/dist/) | [Source](apps/rational-approximants/)

Interactive 3D visualisation of the mediant tree of rational approximants for quadratic irrationals
θ = √(n² + k). Each approximant e/o at depth d is plotted in polar coordinates: angle = (k/n)π,
radius = log₂(o), height = log₂(e). Points are coloured by type (r0/r1) and depth parity, revealing
the norm pattern (1, −k, 1, −k, …) for the k|2n family. Controls for n and k ranges, depth, and
an optional norm z-axis (signed norm e² − o²θ²). Companion to Paper 76.

---

### Mediant Parity Sequences
[Launch](https://wildducktheories.github.io/collatz/apps/mediant-parity/dist/) | [Source](apps/mediant-parity/)

3D visualisation of mediant tree parity sequences alongside the Sturmian sequence.
Polar coordinates: angle = outer mediant index, radius = mediant shell, height = sequence position.
For each outer mediant, chains of nodes walk inward through ancestor shells to the Sturmian core (r=0).
Red = O (odd), green = E (even); the core uses lighter shades so mismatches with the innermost shell
are immediately visible. Select mode (S key) picks a node and highlights its full chain to the core;
H dims all other planes for an unobstructed view; info panel shows running E/O ratios vs z and
Sturmian agreement at the selected point. Companion to Paper 76.

---

### Syracuse Stack
[Launch](https://wildducktheories.github.io/collatz/apps/syracuse-stack/dist/) | [Source](apps/syracuse-stack/)

Interactive 3D visualisation of the mod-2^k Syracuse FSM with stacked window-index layers.
Odd residues mod M = 2^k are arranged in a funnel layout across four horizontal rings (one per mod-8 class),
stacked along the z-axis by window index t. Features: t=∞ pruned single-layer view (Ω-admitted residues only);
window stack mode (t = 1–8, nodes (t,r) with n = Mt+r); collapse animation (layers flatten and merge downward);
path mode (?a=n) tracing the exact Syracuse path n→1 as sparse (t,r) pairs; log-scale layer spacing;
curved arc edges; draggable HUD panels; camera state in URL.

---

### Collatz FSM — mod 2^k
[Launch](https://wildducktheories.github.io/collatz/apps/collatz-fsm-k/dist/) | [Source](apps/collatz-fsm-k/)

Interactive 3D visualisation of the unreduced mod-M Collatz FSM at arbitrary M = 2^k (k = 3–12).
Nodes are odd residues mod M arranged on four latitudinal circles of a torus, one per mod-8 class.
Edges show all valid transitions r → s (every n ≡ r mod M with S(n) ≡ s mod M). Features:
slider to vary k; arc/straight-line toggle; pruned-graph toggle (G_M* — deletes high 3/7 mod 8
nodes and propagates); hover tooltips; arrowheads on selected edges (bidirectional pairs shown together).

---

### Collatz FSM
[Launch](https://wildducktheories.github.io/collatz/apps/collatz-fsm/dist/) | [Source](apps/collatz-fsm/)

Interactive 3D visualisation of the mod-8 finite state machine underlying the odd Collatz map.
Nodes sit on a sphere with great-circle arc edges; a pulse token traces each step coloured by
mod-24 residue; edge brightness accumulates to leave a visual record of the full orbit.

---

### Collatz Force Graph
[Launch](https://wildducktheories.github.io/collatz/apps/collatz-graph/dist/)

Interactive force-directed visualisation of the Collatz graph.

---

### Collatz (a, b, k) Surface
[Launch](https://wildducktheories.github.io/collatz/apps/collatz-a-b-k/dist/)

3D surface visualisation of the path metric $k = 2^e b - 3^o a$ along a Collatz path.
Given a starting odd integer, all sub-path pairs $(a_i, a_j)$ with $i < j$ are plotted
as points at coordinates $(a_i,\, a_j,\, \log_2 k)$. Colour encodes $a_i \bmod 8$.
Drag to rotate, scroll to zoom; hover over a point to see $a$, $b$, $k$, and the
sub-path type $(o, e)$.

---

## Contact

Please message [@a\_beautiful\_k](https://twitter.com/a\_beautiful\_k) on Twitter/X
or email a\_beautiful\_k@wildducktheories.com.
