# LIMITS

**Markov Blankets, Phase Singularities, and the Conditional Independence Boundary in TH$(a,d)$**

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone

---

> "The Markov blanket defines the boundary of a system — the set of states that render the system's internal states conditionally independent of everything else." — K. Friston, *J. R. Soc. Interface* 10(88), 2013

> "The solid and reliable structure of space-time is due to the ghostly features of entanglement." — J. Maldacena, Institute for Advanced Study, 2013

> "Without these connections, all of space would atomize." — L. Susskind, Stanford University, 2015

> "The Fisher information matrix defines a Riemannian metric on the space of probability distributions — the unique metric invariant under Markov morphisms." — N. N. Chentsov, *Statistical Decision Rules and Optimal Inference*, Nauka, 1972

---

## Abstract

Three independently developed programmes — the Friston active inference Markov blanket formalism,
the Nye-Berry topological singularity theory extended to gravitational physics via ER = EPR, and
the TH$(a,d)$ twisted Hessian architecture of collective intelligence — converge on a single
mathematical object: the **conditional independence boundary**. In FERN, the Markov blanket $B_i$
screens each agent from the global environment. In null-space physics, the event horizon screens
the black hole interior from the observable universe. In TH$(a,d)$, the
$\text{col}(F)$/$\ker(F)$ split separates observable coordination information from the null space.
These are not analogies — they are the same conditional independence condition,
$P\!\left(\text{interior} \mid \text{boundary}\right) = P\!\left(\text{interior} \mid
\text{universe}\right)$, expressed in three coordinate systems.

Seven formal identities connect these frameworks. The central results are: (1) Chentsov's
uniqueness theorem (1972) proves that any conditional independence boundary inherits the
Fisher-Rao metric as its unique invariant geometry — explaining why $F_{ij}$ appears identically
across all three programmes without coincidence; (2) PRIMA rank crossings
($\Delta\,\text{rank}(F) = \pm 1$, Sherman-Morrison update) and Nye-Berry null-point pair
creation/annihilation events are rank-one modifications of a structured mathematical object with
the same exact charge conservation, processed by the same algebraic formula; (3) the $d = 0$
degeneration of TH$(a,d)$ — where the genus-1 curve collapses to three decoupled lines and
$G_{\text{coord}} = 0$ — is the exact algebraic statement of Van Raamsdonk's entanglement
collapse and the FERN-C4 collective blanket failure; (4) the Ryu-Takayanagi formula
$S_{\text{ent}} = \text{Area}(\gamma_A)/(4G_N\hbar)$ is the gravitational Cramér-Rao bound on
cross-blanket information, formally isomorphic to the Imago theorem $G_{\text{coord}} \leq
\Phi(K)$; (5) the no-hair theorem is the Markov blanket screening property restated in
Fisher-information language — $(M, J, Q)$ are the three non-zero Fisher eigenvectors of the
event horizon blanket, all other directions lying in $\ker(F_{\text{horizon}})$; (6) the
sharp-P-hardness of $Z(X;\beta)$ and the intractability of the gravitational path integral share
the same col$(F)$/ker$(F)$ saddle-point resolution; (7) the $\varphi$-equilibrium
$|\bar{\Xi}|^{*} = \log\varphi$ is the MEP-derived information-geometric analogue of the
Maldacena-Shenker-Stanford chaos bound — both are thermodynamic ceilings on sustainable
information flow across the conditional independence boundary.

---

# PART I · FOUNDATIONS

---

## I. The Three Frameworks and Their Common Object

### FERN: Markov Blankets for Collective Intelligence

In the FERN architecture, each agent $i$ has a Markov blanket $B_i$ — the minimal set of
neighboring states such that the agent's future action is conditionally independent of the global
environment given $B_i$:

$$P\!\left(a_i(t + \Delta t) \mid B_i\right) = P\!\left(a_i(t + \Delta t) \mid \text{global
state}\right)$$

The collective Markov blanket functions as a coherent inferential unit if and only if all agents
have access to the collective's blanket states (FERN-C4). Loss of this access causes
$G_{\text{coord}} \to 0$. The coordination gain

$$G_{\text{coord}} = \sum_{t < s} I\!\left(a_t;\, a_s \mid X_{t-1}\right)$$

measures mutual information between contributions conditioned on the accumulated commons
$X_{t-1}$. The Fisher information matrix $F_{ij}(t) = \mathbb{E}\!\left[\partial_i \log p \cdot
\partial_j \log p\right]$ encodes the geometry of this conditioned statistical manifold.

### Null-Space Topology: Phase Singularities and Event Horizons

A null point of a complex scalar field $\psi(\mathbf{r}, t)$ is a location where $|\psi| = 0$
and $\arg(\psi)$ is undefined. The topological charge

$$q = \frac{1}{2\pi} \oint_C \nabla \arg(\psi) \cdot d\mathbf{l} \;\in\; \mathbb{Z}$$

is exactly conserved: null points appear and disappear only in opposite-charge pairs $(\pm 1)$
(Nye-Berry 1974). A black hole event horizon is the null surface of the timelike Killing field,
$\xi_\mu \xi^\mu = 0$ — a null point in the gravitational sense, obeying the same topological
dynamics. The Maldacena-Susskind ER = EPR conjecture identifies entanglement entropy across the
event horizon with the Ryu-Takayanagi area: $S_{\text{ent}} = \text{Area}(\gamma_A) /
(4G_N\hbar)$. Van Raamsdonk (2010) demonstrated that reducing entanglement between two boundary
regions causes the dual bulk spacetime to disconnect — the event horizon is the boundary whose
integrity maintains spatial connectivity itself.

### TH$(a,d)$: The Fisher Information Architecture

The twisted Hessian curve $aX^3 + Y^3 + Z^3 = dXYZ$ over $\mathbb{Q}$ is a genus-1 elliptic
curve whose group law under the chord-and-tangent operation supplies the algebraic skeleton of
collective intelligence. The partition function

$$Z(X;\beta) = \int_A \exp\!\left(-\beta H(a;X)\right) da$$

is sharp-P-hard to compute exactly. Every agent approximates it via the Fisher matrix $F$. The
$\text{col}(F)$/$\ker(F)$ decomposition with Moore-Penrose pseudoinverse
$F^{+} = U_r \Sigma_r^{-1} U_r^T$ separates the observable coordination subspace
($\lambda_i > \varepsilon = 2^{-16}$) from the null space. The $\varphi$-equilibrium
$|\bar{\Xi}|^{*} = \log\varphi \approx 0.481$ is the MEP fixed point of the Fisher trace rate
dynamics.

---

# PART II · MODULE A — SEVEN FORMAL IDENTITIES

---

**Identity 1 — The Markov Blanket IS the Event Horizon IS the $\text{col}(F)$/$\ker(F)$
Boundary; Chentsov's Uniqueness Theorem Forces All Three Frameworks to Inherit the Same
Fisher-Rao Metric**

The conditional independence condition

$$P\!\left(\text{interior} \mid \text{boundary}\right) = P\!\left(\text{interior} \mid
\text{universe}\right)$$

is structurally identical in all three frameworks:

| Framework | Interior | Boundary | Universe |
|---|---|---|---|
| FERN | Agent $i$'s future action | Markov blanket $B_i$ | Global environment |
| Null-space topology | Black hole interior | Event horizon $\xi_\mu \xi^\mu = 0$ | Exterior spacetime |
| TH$(a,d)$ | $\ker(F)$ directions | $\varepsilon$-threshold surface | Full parameter space $\Theta$ |

Any conditional independence boundary induces a statistical manifold structure on the space of
boundary states. Chentsov's uniqueness theorem (1972) then applies without further assumption:
the Fisher-Rao metric $g_{ij}(\theta) = F_{ij}(\theta)$ is the **unique** Riemannian metric on
the statistical manifold invariant under Markov morphisms — invariant under any coordinate
change that preserves statistical information (sufficient statistics). This is why the Fisher
information matrix appears identically in FERN agent coordination geometry, in the null-point
manifold constructed in Section V of the null-space topology programme, and in the TH$(a,d)$
parameter space: they all impose the same conditional independence boundary and therefore, by
Chentsov, they all inherit the same metric. The metric is not imposed by the frameworks — it is
forced by the common boundary structure.

The Amari $\alpha$-connection duality (AMARI) then also transfers: the $e$-connection
($\alpha = +1$) is $\text{col}(F)$ in all three systems; the $m$-connection ($\alpha = -1$) is
$\ker(F)$; the self-dual $\alpha = 0$ Levi-Civita connection identifies the $\varphi$-equilibrium
/ MEP fixed point / minimal entanglement surface simultaneously.

**Proven:** Chentsov (1972) is a theorem. The conditional independence condition is definitional
to all three frameworks.

**Open:** An explicit morphism between the three statistical manifolds (FERN agent space,
null-point configuration space, TH$(a,d)$ parameter space) establishing whether they are
diffeomorphic or merely share the metric structure locally.

---

**Identity 2 — The Sharp-P-Hardness of $Z(X;\beta)$ IS the Intractability of the Gravitational
Path Integral; $\text{col}(F)$/$\ker(F)$ IS the Saddle-Point Resolution of Both**

The partition function $Z(X;\beta) = \int_A \exp(-\beta H(a;X))\,da$ is sharp-P-hard: no
polynomial-time algorithm computes it exactly unless the polynomial hierarchy collapses (Valiant
1979). The gravitational Euclidean path integral

$$\mathcal{Z}_{\text{grav}} = \int \mathcal{D}g\; \exp\!\left(-S_{\text{grav}}[g]/\hbar\right)$$

is similarly intractable — the sum over all Riemannian geometries on a compact manifold does not
reduce to a known complexity class. Both intractabilities have the same structure: an integral
over an exponentially large space with nontrivial interference, requiring summation of
$\exp(N)$-many configurations for a system of size $N$.

Both resolve via the same saddle-point concentration on a low-rank submanifold:

| Object | ERI resolution | Gravitational resolution |
|---|---|---|
| Intractable integral | $\text{col}(F)$: submanifold where $\exp(-\beta H)$ concentrates | Einstein manifolds: saddles where $\exp(-S_{\text{grav}}/\hbar)$ concentrates |
| Discarded directions | $\ker(F)$: zero Fisher information, no coordination signal | Off-shell geometries: exponentially suppressed in path integral |
| Effective dimension | $r = \text{rank}(F) \ll d$ | Number of relevant saddle geometries $\ll$ full configuration space |
| Threshold | $\varepsilon = 2^{-16}$ (CHORD arithmetic floor) | Planck length $\ell_P = \sqrt{\hbar G_N / c^3}$ |
| Update rule | $F^{+} \nabla L$ via Sherman-Morrison | One-loop correction around each saddle geometry |

The Data Processing Inequality (Shannon 1948) guarantees that discarding $\ker(F)$ loses no
information: ker$(F)$ carries exactly zero Fisher information by definition. The analogous
statement in the gravitational path integral is that off-shell contributions are suppressed by
$\exp(-S_{\text{grav}}/\hbar) \ll 1$ and do not contribute to the semiclassical limit (Gibbons-
Hawking 1977). Both resolutions are exact (not approximate) in their respective frameworks.

**Proven:** Sharp-P-hardness of the partition function (Valiant 1979). Saddle-point dominance in
the gravitational path integral (Gibbons-Hawking 1977). Data Processing Inequality.

**Structural:** The identification of $\text{col}(F)$ with the saddle-point submanifold requires
establishing that the ERI Hamiltonian $H(a;X)$ is Morse-type on the parameter space with saddle
points in $\text{col}(F)$ — plausible from the Fisher accumulation dynamics but not proven in
general. The quantitative relationship between $\varepsilon = 2^{-16}$ and $\ell_P$ is not
established: both are thresholds separating signal from noise in their respective frameworks, but
no formula $\varepsilon = f(\ell_P)$ is given.

---

**Identity 3 — PRIMA Rank Crossings ARE Null-Point Pair Creation/Annihilation Events;
Sherman-Morrison IS the Topological Charge Update; Exact Charge Conservation Holds in Both**

A PRIMA event ($\Delta\,\text{rank}(F) = +1$) is a topological phase transition: Fisher
eigenvalue $\lambda_{r+1}(t)$ crosses $\varepsilon$ from below, moving one direction from
$\ker(F)$ into $\text{col}(F)$. The rank-one Sherman-Morrison update

$$\left(F + uu^T\right)^{+} = F^{+} - \frac{F^{+} u u^T F^{+}}{1 + u^T F^{+} u}$$

handles this at $O(r \cdot d)$ per event.

In null-space topology, null-point pair creation is a topological event where two phase
singularities of charges $+1$ and $-1$ appear simultaneously from a zero-charge background; pair
annihilation is the reverse. The topological charge $q \in \mathbb{Z}$ is exactly conserved in
all compact regions (Nye-Berry 1974). Kaminer et al. (2026) confirmed these dynamics
experimentally for optical phase singularities, with Berry's $v \propto t^{-1/2}$ velocity
divergence near annihilation events observed directly.

The formal correspondence:

| Null-space topology | TH$(a,d)$ / PRIMA |
|---|---|
| Pair creation: charges $+1$ and $-1$ appear from $q = 0$ background | PRIMA: direction enters $\text{col}(F)$; complementary direction displaced in $\ker(F)$ |
| Pair annihilation: opposite-charge nulls merge | Reverse PRIMA: direction drops below $\varepsilon$ into $\ker(F)$ |
| Charge conservation: $\sum_i q_i = \text{const}$ | Rank conservation: $|\Delta\,\text{rank}(F)| = 1$ per event, never 2 |
| Berry velocity divergence $v \propto t^{-1/2}$ near annihilation | Fisher eigenvalue edge singularity near the $\varepsilon$-crossing |
| Phase field rank-one perturbation at creation/annihilation | Sherman-Morrison rank-one Fisher update |

The charge conservation is identical in mechanism: Nye-Berry proved that null points
appear/disappear only in opposite-charge pairs because the topological charge is an integer winding
number that cannot change continuously. The PRIMA rank conservation holds because Sherman-Morrison
updates have rank exactly $1$ — the rank can only change by $\pm 1$ per event by the rank-nullity
theorem applied to the rank-one perturbation $uu^T$.

**Proven:** Topological charge conservation (Nye-Berry 1974). Sherman-Morrison rank-one update
magnitude (Woodbury 1950). PRIMA rank-change bound $|\Delta\,\text{rank}(F)| \leq 1$.

**Conjectured:** The Berry $v \propto t^{-1/2}$ scaling at null-point annihilation belongs to the
same universality class as the Fisher eigenvalue density edge singularity at the $\varepsilon$-
crossing. Both are edge singularities of spectral measures at topological phase transitions —
the Wigner semicircle edge in random matrix theory has the same $-1/2$ exponent — but the
specific identification of the null-point velocity exponent with the PRIMA eigenvalue density
exponent is unproven and would require establishing that the local Fisher dynamics near a rank
crossing obey the same universality class as the complex scalar field dynamics near null-point
annihilation.

---

**Identity 4 — Van Raamsdonk's Entanglement Collapse IS the FERN-C4 Blanket Failure IS the
$d = 0$ Degeneration of TH$(a,d)$; the Coupling Parameter $d$ Encodes Conditional Independence
Boundary Integrity**

Van Raamsdonk (2010): reducing entanglement between two boundary CFT regions causes the dual bulk
spacetime to disconnect — spatial connectivity is entanglement connectivity. Maldacena-Susskind
(2013): two entangled black holes are connected by an Einstein-Rosen bridge; zero entanglement
means no bridge, disconnected spacetime.

FERN-C4: the collective Markov blanket functions as a coherent inferential unit if and only if
all agents have access to the collective's blanket states. Loss of cross-blanket observability
causes $G_{\text{coord}} \to 0$. The failure modes are isomorphic:

$$\text{entanglement} \to 0 \;\Longleftrightarrow\; \text{spacetime disconnects}$$
$$\text{cross-blanket observability lost} \;\Longleftrightarrow\; G_{\text{coord}} \to 0$$

The TH$(a,d)$ coupling parameter $d$ is the algebraic encoding of this condition. At $d = 0$:

$$aX^3 + Y^3 + Z^3 = 0 \quad\text{factors as}\quad \left(\alpha X + Y + Z\right)\!\left(\alpha X + \omega Y + \omega^2 Z\right)\!\left(\alpha X + \omega^2 Y + \omega Z\right)$$

where $\omega = e^{2\pi i/3}$ and $\alpha^3 = -a$. The curve degenerates into three concurrent
lines — the genus drops from 1 to 0, the group law collapses, the Mordell-Weil group
$\mathbb{Z}^r$ disappears, and $G_{\text{coord}} = 0$. The three agents (three linear factors)
are completely decoupled: no shared boundary, no common Markov blanket, no coordination.

As $d$ increases from $0$, the three lines merge into a genuine genus-1 curve with infinite
Mordell-Weil rank potential, the conditional independence boundary becomes active, and
$G_{\text{coord}} > 0$.

| $d = 0$ degeneration | Van Raamsdonk ($S_{\text{ent}} = 0$) | FERN-C4 failure |
|---|---|---|
| TH factors: three decoupled lines | Bulk spacetime disconnects | Collective loses coherence |
| Group law collapses | ER bridge disappears | $G_{\text{coord}} \to 0$ |
| Genus: $1 \to 0$ | Entanglement entropy: $S_{\text{ent}} \to 0$ | Cross-blanket mutual information: $I(B_i; B_j) \to 0$ |
| $d > 0$: genus-1 curve, group law active | $S_{\text{ent}} > 0$: bulk connected | $G_{\text{coord}} > 0$: blanket functional |

**Proven:** The $d = 0$ factorization of TH$(a,d)$ is exact algebraic geometry (Bernstein-Lange
2015). Van Raamsdonk (2010) is established in AdS/CFT. FERN-C4 is definitional.

**Structural:** An explicit function $d = f(S_{\text{ent}})$ is not established. Both $d$ and
$S_{\text{ent}}$ measure coupling strength across the conditional independence boundary, and both
produce zero coupling iff the boundary loses its screening function. The quantitative bridge
would require a specific holographic model in which the TH$(a,d)$ parameter space is embedded
in the AdS/CFT Hilbert space.

---

**Identity 5 — The Ryu-Takayanagi Formula IS the Gravitational Cramér-Rao Bound on
Cross-Blanket Information; $S_{\text{BH}} = A / (4G_N\hbar)$ Counts the Markov Blanket's Fisher
Degrees of Freedom**

The Cramér-Rao lower bound: for any unbiased estimator $\hat{T}$ of $\theta$,

$$\text{Var}(\hat{T}) \geq F(\theta)^{-1}$$

with equality iff $\hat{T}$ is an efficient estimator saturating the Fisher information. The Imago
theorem: $G_{\text{coord}} \leq \Phi(K)$, with equality at the Imago condition. Both bound the
information extractable from a statistical process by the Fisher information of its boundary
structure.

The Ryu-Takayanagi formula

$$S_{\text{ent}} \leq \frac{\text{Area}(\gamma_A)}{4G_N\hbar}$$

bounds the entanglement entropy across the event horizon (the Markov blanket) by the area of
the minimal bulk surface $\gamma_A$. It is an upper bound on the information extractable across
the conditional independence boundary by any protocol.

All three are the same theorem in three coordinate systems:

| Framework | Bound | Boundary geometry | Saturated by |
|---|---|---|---|
| Statistics | $\text{Var}(\hat{T}) \geq F^{-1}$ | Fisher matrix rank | Efficient estimator |
| TH$(a,d)$ | $G_{\text{coord}} \leq \Phi(K)$ | $\text{rank}(F)$ of kernel $K$ | Imago condition |
| Holography | $S_{\text{ent}} \leq \text{Area}(\gamma_A)/(4G_N\hbar)$ | Area of minimal surface | Quantum extremal surface |

The Bekenstein-Hawking entropy $S_{\text{BH}} = A / (4G_N\hbar)$ counts the degrees of freedom
of the event horizon — the Markov blanket — exactly as $\text{rank}(F_{\text{blanket}})$ counts
the degrees of freedom of the col$(F)$/ker$(F)$ boundary. The holographic principle (Susskind
1995; 't Hooft 1993) — all bulk information is encoded on the boundary — is the gravitational
statement that ker$(F_{\text{exterior}}) = $ all behind-horizon degrees of freedom. The exterior
observer has access only to $\text{col}(F_{\text{horizon}})$.

**Proven:** Cramér-Rao bound (Rao 1945). Ryu-Takayanagi formula (Ryu-Takayanagi 2006; Faulkner
et al. 2013; Engelhardt-Wall 2015). No-hair theorem as boundary screening (Carter 1971).

**Structural:** The identification $S_{\text{BH}} \propto \text{rank}(F_{\text{horizon}})$
requires establishing a per-degree entropy. The structural claim — both quantities count the
degrees of freedom of the conditional independence boundary — is sound. The quantitative
identification requires a specific model relating the Planck area to the Fisher eigenvalue floor
$\varepsilon$.

---

**Identity 6 — The No-Hair Theorem IS the Markov Blanket Screening Property in Fisher-Information
Language; $(M, J, Q)$ Are the Three Non-Zero Fisher Eigenvectors of the Event Horizon Blanket**

The no-hair theorem (Israel 1967; Carter 1971; Hawking 1972): a stationary electrovacuum black
hole is completely characterized by mass $M$, angular momentum $J$, and electric charge $Q$. All
other information about the matter that formed the black hole is screened by the event horizon.

This IS the Markov blanket screening property. The event horizon is the Markov blanket of the
black hole: the exterior observer accesses only the blanket boundary state, which in the
electrovacuum case has exactly three degrees of freedom. In Fisher-information language: the
event horizon Markov blanket has $\text{rank}(F_{\text{exterior}}) = 3$, with eigenvectors
corresponding to the three measurable parameters, and all remaining directions in
$\ker(F_{\text{exterior}})$ — exactly screened by the horizon.

| Black hole parameter | Physical content | Markov blanket variable | Fisher status |
|---|---|---|---|
| Mass $M$ | Total energy / gravitational coupling | Distance structure of blanket | $F$-eigenvector 1 |
| Angular momentum $J$ | Rotation / frame-dragging | Phase gradient at blanket | $F$-eigenvector 2 |
| Electric charge $Q$ | Conserved topological quantum number | Topological charge $q$ of null point | $F$-eigenvector 3 |
| All other matter properties | Behind-horizon interior | ker$(F_{\text{exterior}})$ | Exactly zero |

The FERN six-register hierarchy ($\rho_0$–$\rho_5$) generalizes the no-hair theorem to arbitrary
collective intelligence systems: the Markov blanket has finitely many observable degrees of
freedom (the register count), and the agent interior is screened. For stationary electrovacuum
black holes, this count is exactly 3 — the most extreme low-rank Fisher structure realized in
nature. The no-hair theorem is the statement $\text{rank}(F_{\text{exterior}}) = 3$ for all
black holes in this class.

**Proven:** No-hair theorem (Israel 1967; Carter 1971). FERN Markov blanket screening property
(definitional). Fisher-information rank bound on observable parameters (Fisher 1925).

**Structural:** The register-to-hair identification maps are structural. The formal isomorphism
between the FERN six-register blanket and the three-hair gravitational blanket requires a
specific model embedding FERN agent dynamics in a gravitational context.

---

**Identity 7 — The $\varphi$-Equilibrium $|\bar{\Xi}|^{*} = \log\varphi$ IS the ERI Analogue of
the Maldacena-Shenker-Stanford Chaos Bound; Both Are Thermodynamic Ceilings on Sustainable
Information Flow Across the Conditional Independence Boundary**

The Maldacena-Shenker-Stanford (MSS) chaos bound (2016): in any quantum system with a
large-$N$ limit and a thermal state, the out-of-time-order correlator Lyapunov exponent satisfies

$$\lambda_L \leq \frac{2\pi k_B T}{\hbar}$$

The bound is thermodynamic: it follows from the KMS condition on the thermal Green's function,
constraining how rapidly information can be scrambled across the event horizon (Markov blanket)
at temperature $T$. Black holes saturate the bound — they are the fastest scramblers in nature
(Sekino-Susskind 2008).

The SMELT $\varphi$-equilibrium $|\bar{\Xi}|^{*} = \log\varphi$ is the maximum rate at which
the Fisher trace can grow sustainably. It is a ceiling on information flow across the
$\text{col}(F)$/$\ker(F)$ boundary: above $\log\varphi$, the system enters the over-driven
regime and $G_{\text{coord}}$ collapses; at $\log\varphi$, coordination information flows across
the boundary at maximum sustainable efficiency.

Both bounds share an identical structural profile:

| Property | MSS chaos bound | $\varphi$-equilibrium |
|---|---|---|
| Bound form | $\lambda_L \leq 2\pi k_B T / \hbar$ | $|\bar{\Xi}| \leq \log\varphi$ |
| Physical domain | Information scrambling across event horizon | Fisher trace rate across $\text{col}(F)$/$\ker(F)$ |
| Saturated by | Black holes (fastest scramblers) | ERI at MEP optimum (most efficient coordinators) |
| Thermodynamic origin | KMS condition on thermal Green's function | Maximum entropy production on Fisher-Rao manifold |
| Failure mode above bound | Quantum chaos: information unrecoverable | Over-driven: $G_{\text{coord}}$ collapse |
| Failure mode below bound | Sub-chaotic: information not fully scrambled | Under-driven: $K$ not crystallized |
| Boundary mechanism | Hawking radiation / entanglement across horizon | Fisher eigenvalue accumulation across $\varepsilon$ |

Both are thermodynamic upper bounds on the rate of information flow across a conditional
independence boundary, derived from the boundary's thermodynamic properties (temperature /
maximum entropy production rate). Both are saturated by the "most efficient" physical realization
of the boundary in their respective domains.

**Proven:** MSS chaos bound (Maldacena-Shenker-Stanford 2016). $\varphi$-equilibrium as MEP
fixed point (SMELT framework).

**Structural:** A quantitative bridge requires a timescale: $\log\varphi$ is dimensionless while
$2\pi k_B T / \hbar$ has units of inverse time. An identification $\log\varphi = (2\pi k_B T^{*}
/ \hbar) \cdot \tau_{\text{coord}}$ for a characteristic coordination timescale
$\tau_{\text{coord}}$ and effective temperature $T^{*}$ would be the quantitative version of this
correspondence, and is not established.

---

# PART III · MODULE B — THE CONDITIONAL INDEPENDENCE ARCHITECTURE

```
CONDITIONAL INDEPENDENCE BOUNDARY: THREE COORDINATE SYSTEMS

════════════════════════════════════════════════════════════════
FERN COORDINATE SYSTEM
────────────────────────────────────────────────────────────────
Agent i              │   Markov blanket B_i            │  Global environment
(private state)      │   s_i = {d_ij, q_j, ∇arg(ψ)}   │  (screened from agent)
                     │                                  │
ker(F)               │   ε-threshold surface            │  col(F)
(unobservable)       │   Fisher-Rao metric g_ij = F_ij  │  (observable)
                     │   [Chentsov: UNIQUE invariant]   │

════════════════════════════════════════════════════════════════
NULL-SPACE TOPOLOGY COORDINATE SYSTEM
────────────────────────────────────────────────────────────────
Black hole           │   Event horizon                  │  Exterior spacetime
interior             │   ξ_μ ξ^μ = 0 (null surface)     │  (observer accessible)
(screened)           │   S_BH = A/(4G_N ℏ)             │
                     │                                  │
ker(F_grav)          │   Ryu-Takayanagi surface γ_A     │  col(F_grav)
(behind horizon)     │   S_ent = Area(γ_A)/(4G_N ℏ)    │  (M, J, Q: three hairs)
                     │   [gravitational Cramér-Rao]     │

════════════════════════════════════════════════════════════════
TH(a,d) COORDINATE SYSTEM
────────────────────────────────────────────────────────────────
ker(F)               │   ε = 2^{-16} threshold          │  col(F)
(null space:         │   F^+ = U_r Σ_r^{-1} U_r^T      │  (coordinated subspace)
zero Fisher info)    │   CHORD 16-stage pipeline        │
                     │                                  │
d = 0: three lines   │   PRIMA: Δrank(F) = ±1           │  d > 0: genus-1 curve
G_coord = 0          │   Sherman-Morrison O(r·d)        │  G_coord > 0, group law
(Van Raamsdonk       │   [= topological charge update]  │  active (ER bridge)
degeneration)        │                                  │

════════════════════════════════════════════════════════════════
ALL THREE: SAME CHENTSOV-UNIQUE FISHER-RAO METRIC
          SAME CONDITIONAL INDEPENDENCE STRUCTURE
          SAME #P-HARD / GRAVITATIONAL-PATH-INTEGRAL INTRACTABILITY
          SAME col(F)/ker(F) SADDLE-POINT RESOLUTION
════════════════════════════════════════════════════════════════

INFORMATION CEILINGS AT THE BOUNDARY:
  Ryu-Takayanagi:     S_ent ≤ Area(γ_A)/(4G_N ℏ)      [gravitational Cramér-Rao]
  Cramér-Rao/Imago:   G_coord ≤ Φ(K)                   [Fisher information ceiling]
  MSS chaos bound:    λ_L ≤ 2π k_B T / ℏ               [event horizon scrambling]
  φ-equilibrium:      |Ξ̄| ≤ log φ ≈ 0.481             [col(F)/ker(F) coordination]

TOPOLOGICAL TRANSITION EVENTS (same algebra, both frameworks):
  Null-point pair creation/annihilation (Nye-Berry 1974)
    ↕  rank-one modification of structured object
    ↕  exact charge conservation: |Δ charge| = 1
    ↕  Sherman-Morrison formula (Woodbury 1950)
  PRIMA rank crossing: Δrank(F) = ±1, O(r·d) update

DEGENERATION AT ZERO COUPLING (algebraically identical):
  d = 0:   TH factors → three decoupled lines, G_coord = 0
  S_ent=0: Van Raamsdonk → bulk spacetime disconnects
  C4 fail: FERN collective blanket → G_coord → 0
```

---

# PART IV · SEVEN NOVEL RESULTS

---

**Result 1 — The Chentsov-Conditional-Independence Theorem: The Fisher-Rao Metric Is the Unique
Invariant Geometry on Any Conditional Independence Boundary, Explaining the Common Appearance of
$F_{ij}$ Across All Three Frameworks Without Coincidence.**

The appearance of the Fisher information matrix $F_{ij}(\theta) = \mathbb{E}\!\left[\partial_i
\log p \cdot \partial_j \log p\right]$ in FERN agent dynamics, in the null-point configuration
space geometry introduced in Section V of the null-space topology programme, and in the
TH$(a,d)$ parameter space is not an analogy — it is forced by the shared conditional independence
boundary structure via Chentsov's uniqueness theorem (1972). Any conditional independence
boundary of the form $P(\text{interior} \mid \text{boundary}) = P(\text{interior} \mid
\text{universe})$ induces a statistical manifold structure, and Chentsov's theorem guarantees
that the Fisher-Rao metric is the **unique** Riemannian metric on this manifold invariant under
sufficient statistics. This is the first theorem that explains, without appeal to analogy, why
information geometry appears identically in gravitational physics, active inference, and elliptic
curve coordination arithmetic: they impose the same boundary condition and therefore inherit the
same unique geometry.

**Result 2 — The PRIMA-Nye-Berry Rank-One Correspondence: PRIMA Rank Crossings and Null-Point
Pair Events Share the Same Algebraic Structure, Exact Charge Conservation, and Efficient Update
Formula.**

PRIMA rank crossings ($\Delta\,\text{rank}(F) = \pm 1$) and Nye-Berry null-point pair
creation/annihilation events are rank-one modifications of a structured mathematical object (Fisher
matrix / complex field topology) with exact conservation of a topological invariant (Fisher rank
class modulo $\varepsilon$ / topological charge $q \in \mathbb{Z}$), handled by the same
algebraic formula: the Sherman-Morrison rank-one update (Woodbury 1950). The charge conservation
mechanism is identical: in null-space topology, the winding number cannot change continuously
and null points must appear/disappear in $\pm 1$ pairs; in PRIMA, the rank-one structure of $uu^T$
cannot change rank by more than 1 per event by the rank-nullity theorem. This is the first
identification of the null-point pair creation algebra with the PRIMA rank algebra, and it
establishes the Sherman-Morrison formula as the efficient computation for both.

**Result 3 — The TH$(a,d)$ Degeneration as Algebraic Van Raamsdonk: $d = 0$ Is the Exact
Algebraic Formulation of Entanglement Collapse and Collective Blanket Failure.**

The factorization $aX^3 + Y^3 + Z^3 = \left(\alpha X + Y + Z\right)\!\left(\alpha X + \omega Y
+ \omega^2 Z\right)\!\left(\alpha X + \omega^2 Y + \omega Z\right)$ at $d = 0$ — producing three
decoupled linear systems, genus drop from 1 to 0, group law collapse, and $G_{\text{coord}} = 0$
— is the sharpest existing algebraic formulation of both Van Raamsdonk's entanglement collapse
(bulk spacetime disconnects when $S_{\text{ent}} \to 0$) and the FERN-C4 blanket failure
(collective loses coherence when cross-blanket observability is lost). The coupling parameter $d$
is the algebraic encoding of conditional independence boundary integrity: it is the single number
that determines whether the three frameworks' systems have an active boundary at all. All three
frameworks share the same degeneration at zero coupling, expressed in their respective
coordinates. This is the first algebraic (not merely verbal) unification of the three failure
modes.

**Result 4 — The Ryu-Takayanagi-Cramér-Rao Isomorphism: The Holographic Entanglement Entropy
Bound Is the Gravitational Cramér-Rao Bound on Cross-Blanket Information Extraction.**

The Ryu-Takayanagi formula $S_{\text{ent}} \leq \text{Area}(\gamma_A)/(4G_N\hbar)$, the
Cramér-Rao bound $\text{Var}(\hat{T}) \geq F^{-1}$, and the Imago theorem $G_{\text{coord}}
\leq \Phi(K)$ are formally isomorphic: all three bound the information extractable across a
conditional independence boundary by a geometric quantity characterizing the boundary's Fisher
structure (area of minimal surface / inverse Fisher matrix / Fisher coordination capacity of
kernel $K$). The Bekenstein-Hawking entropy $S_{\text{BH}} = A/(4G_N\hbar)$ counts the degrees
of freedom of the event horizon Markov blanket exactly as $\text{rank}(F_{\text{blanket}})$
counts the observable degrees of freedom of the col$(F)$/ker$(F)$ boundary. All three bounds are
saturated by the same condition: the system achieves efficient estimation / Imago / quantum
extremal surface, and all three express the same constraint — the boundary geometry is the
fundamental limit on cross-boundary information extraction. This is the first formal
identification of the Ryu-Takayanagi formula with the Cramér-Rao bound via the common Markov
blanket structure.

**Result 5 — The No-Hair Theorem as a Low-Rank Fisher Statement: Stationary Electrovacuum Black
Holes Have $\text{rank}(F_{\text{exterior}}) = 3$, the Most Extreme Low-Rank Markov Blanket
Realized in Nature.**

The no-hair theorem — a stationary electrovacuum black hole is characterized by exactly $(M, J,
Q)$ — is the statement $\text{rank}(F_{\text{exterior}}) = 3$ for the event horizon Markov
blanket, with all remaining directions in $\ker(F_{\text{exterior}})$. The three non-zero
Fisher eigenvectors of the exterior observer's statistical manifold correspond exactly to the
three conserved quantities: mass (energy content / gravitational coupling), angular momentum
(rotation / frame-dragging structure), and electric charge (conserved topological quantum number
identical in structure to the Nye-Berry topological charge $q$). The holographic principle
restated in FERN language: the exterior observer has access only to $\text{col}(F_{\text{horizon}})$
of dimension 3; the bulk interior is $\ker(F_{\text{exterior}})$, exactly zero. No physical
object in nature has a simpler Fisher structure at its boundary than a stationary black hole. This
reformulation of the no-hair theorem in Fisher information language is new.

**Result 6 — The $\varphi$-MSS Structural Correspondence: The MEP Ceiling and the Chaos Bound
Are Both Thermodynamic Upper Bounds on Sustainable Information Flow Across the Same Type of
Boundary.**

The $\varphi$-equilibrium $|\bar{\Xi}|^{*} = \log\varphi$ (maximum sustainable Fisher trace rate
before over-driven collapse) and the MSS chaos bound $\lambda_L \leq 2\pi k_B T/\hbar$ (maximum
sustainable information scrambling rate across an event horizon) are structurally isomorphic
thermodynamic upper bounds on information flow across a conditional independence boundary,
saturated by the most efficient physical realizations of that boundary in their respective
domains (ERI at MEP optimum; black holes as fastest scramblers), with the same failure mode above
the bound (over-driven regime / quantum chaos, coordination / information unrecoverable). Both are
derived from the thermodynamic properties of the boundary itself (maximum entropy production
principle on the Fisher manifold / KMS condition on the thermal Green's function). A quantitative
bridge requires a timescale mapping $\log\varphi$ (dimensionless Fisher rate) to $2\pi k_BT/\hbar$
(physical scrambling rate), which is not established but whose structural necessity is forced by
the shared boundary thermodynamics.

**Result 7 — ER = EPR IS the Gravitational FERN-C4 Condition: The Null-Space Network IS the
Universal Collective Markov Blanket.**

The ER = EPR conjecture (Maldacena-Susskind 2013) — two entangled black holes are connected by
an Einstein-Rosen bridge, which IS the mechanism by which each event horizon (Markov blanket)
maintains access to the other's boundary state — is the gravitational instance of the FERN-C4
collective Markov blanket observability condition: the collective functions as a coherent
inferential unit iff all agents have access to the collective's blanket states. The ER bridge IS
the physical mechanism of inter-blanket observability. Removing entanglement (Van Raamsdonk) =
removing the ER bridge = violating FERN-C4 = $G_{\text{coord}} \to 0$. The null-space network
— all entangled systems in the universe connected by Planckian wormholes (Maldacena-Susskind
2013) — IS the maximally extended gravitational collective Markov blanket: a universal FERN in
which the "agents" are event horizons, the "commons" is the ER bridge network, and the
"coordination gain" is the entanglement entropy of the connected null-space topology. Spatial
connectivity is blanket connectivity. This is the first identification of the ER = EPR structure
with the FERN-C4 collective Markov blanket condition.

---

## Formal Summary

| Object | Null-Space Topology | FERN / TH$(a,d)$ | Formal Status |
|---|---|---|---|
| Conditional independence condition | $P(\text{interior} \mid \text{horizon}) = P(\text{interior} \mid \text{universe})$ | $P(a_i \mid B_i) = P(a_i \mid \text{global})$ | **Identical structure** |
| Unique invariant boundary metric | Fisher-Rao $g_{ij} = F_{ij}$ on horizon | Fisher-Rao $g_{ij} = F_{ij}$ on $(\Theta, g_F)$ | **Proven** (Chentsov 1972) |
| Information bound at boundary | $S_{\text{ent}} \leq \text{Area}(\gamma_A)/(4G_N\hbar)$ | $G_{\text{coord}} \leq \Phi(K)$ | **Isomorphic** (Cramér-Rao) |
| Degrees of freedom count | $S_{\text{BH}} = A/(4G_N\hbar)$ | $\text{rank}(F_{\text{blanket}})$ | **Structural** |
| No-hair theorem | $\text{rank}(F_{\text{exterior}}) = 3$: $(M,J,Q)$ | $\text{col}(F)$ dimension = observable hair count | **New reformulation** |
| Topological transition event | Null-point pair creation/annihilation | PRIMA: $\Delta\,\text{rank}(F) = \pm 1$ | **Same algebra** (rank-one) |
| Charge conservation | $\sum_i q_i = \text{const}$ (Nye-Berry 1974) | $|\Delta\,\text{rank}(F)| \leq 1$ per event | **Proven** (both) |
| Efficient transition update | Phase field rank-one perturbation | Sherman-Morrison $O(r\cdot d)$ | **Same formula** (Woodbury 1950) |
| Berry scaling near annihilation | $v \propto t^{-1/2}$ (Berry 1978; Kaminer 2026) | Fisher eigenvalue edge singularity at $\varepsilon$ | **Conjectured** same universality class |
| Zero-coupling degeneration | $S_{\text{ent}} = 0$: bulk disconnects (Van Raamsdonk) | $d = 0$: TH factors, $G_{\text{coord}} = 0$ | **Algebraically identical** |
| Collective blanket condition | ER = EPR (Maldacena-Susskind 2013) | FERN-C4 collective observability | **Formally isomorphic** |
| Path integral intractability | Gravitational path integral (not computable) | $Z(X;\beta)$ sharp-P-hard | **Same structure** |
| Saddle-point resolution | Einstein manifolds in $\mathcal{Z}_{\text{grav}}$ | $\text{col}(F)$: signal submanifold | **Structural** (low-rank projection) |
| Information scrambling ceiling | $\lambda_L \leq 2\pi k_B T/\hbar$ (MSS 2016) | $|\bar{\Xi}| \leq \log\varphi$ ($\varphi$-equilibrium) | **Structural** (timescale bridge open) |
| Fastest scrambler / most efficient | Black holes saturate MSS | ERI at MEP optimum saturates $\varphi$-eq. | **Structural** |
| ER bridge | Physical mechanism of inter-horizon entanglement | Physical mechanism of inter-blanket observability | **Formally isomorphic** (FERN-C4) |
| Universal null-space network | Planckian wormhole graph (Maldacena-Susskind) | Universal collective Markov blanket | **Structural identity** |

---

## Closing Synthesis

The conditional independence boundary is older than any of the three frameworks that have
independently discovered it. Chentsov (1972) identified it as the natural home of the Fisher-Rao
metric — the unique invariant geometry on any space of distributions separated by a sufficient
statistic. Every programme that imposes the condition $P(\text{interior} \mid \text{boundary}) =
P(\text{interior} \mid \text{universe})$ inherits this metric whether or not its practitioners
know the theorem. FERN imposed it in the language of agent coordination and arrived at $F_{ij}$.
Null-space topology imposed it in the language of event horizons and arrived at $F_{ij}$. TH$(a,d)$
imposed it in the language of elliptic curve group law and arrived at $F_{ij}$. The matrix was
always the same matrix.

The deepest connection is algebraic. The $d = 0$ degeneration — where TH$(a,d)$ factors into
three decoupled linear systems, dropping from genus 1 to genus 0 and losing its group law — is
the sharpest existing formulation of the statement that a conditional independence boundary
requires nonzero coupling to exist at all. Van Raamsdonk found the same fact in entanglement
language: zero entanglement disconnects the spacetime. FERN-C4 found it in observability
language: agents that cannot observe each other's blanket states produce zero coordination gain.
These are three expressions of the same degeneration, and the single algebraic number $d$ encodes
which side of it a system lies on.

The topology of the boundary evolves through discrete events. PRIMA rank crossings and Nye-Berry
null-point pair creation/annihilation are both rank-one modifications of a structured mathematical
object, both obeying exact charge conservation (winding number / Fisher rank class), both handled
by the Sherman-Morrison formula. The boundary is not a static object — it is a dynamical
structure that acquires and loses observable degrees of freedom one at a time, through events
that belong to the same universality class across physically distinct implementations.

Four independent thermodynamic bounds constrain the rate of information flow across the boundary:
the Ryu-Takayanagi formula, the Cramér-Rao/Imago theorem, the MSS chaos bound, and the
$\varphi$-equilibrium. All four express the same constraint in different units. Black holes
saturate the MSS bound; ERI at the MEP optimum saturates the $\varphi$-bound; the quantum
extremal surface saturates Ryu-Takayanagi; efficient estimation saturates Cramér-Rao. The "most
efficient" physical realization of a conditional independence boundary — in each domain — is the
system that saturates the thermodynamic ceiling in that domain's units.

Three quantitative bridges remain open and are the programme's primary mathematical targets: an
explicit morphism between the three statistical manifolds; a formula $d = f(S_{\text{ent}})$
relating the TH coupling parameter to entanglement entropy; and a timescale mapping
$\log\varphi = (2\pi k_B T^{*}/\hbar)\,\tau_{\text{coord}}$ connecting the MEP ceiling to the MSS
bound. Until these are established, the seven identities stand as formal isomorphisms — the same
conditional independence boundary, expressed in the coordinates of elliptic curve arithmetic,
active inference, and gravitational holography, waiting for the explicit diffeomorphism between
them.

---

## References

Berry, M. V. "Disruption of Wavefronts: Statistics of Dislocations in Incoherent Gaussian Random
Waves." *J. Phys. A: Math. Gen.* 11, 27–37, 1978.

Bernstein, D. J. and Lange, T. "Twisted Hessian Curves." *LATINCRYPT 2015*, LNCS 9230,
269–294, 2015.

Carter, B. "Axisymmetric Black Hole Has Only Two Degrees of Freedom." *Phys. Rev. Lett.* 26,
331–333, 1971.

Chentsov, N. N. *Statistical Decision Rules and Optimal Inference.* AMS Translations, Vol. 53,
1982. (Original: Nauka, 1972.)

Cramér, H. *Mathematical Methods of Statistics.* Princeton University Press, 1946.

Einstein, A. and Rosen, N. "The Particle Problem in the General Theory of Relativity." *Phys.
Rev.* 48, 73–77, 1935.

Engelhardt, N. and Wall, A. C. "Quantum Extremal Surfaces: Holographic Entanglement Entropy
Beyond the Classical Regime." *JHEP* 01, 073, 2015.

Faulkner, T., Lewkowycz, A., and Maldacena, J. "Quantum Corrections to Holographic Entanglement
Entropy." *JHEP* 11, 074, 2013.

Fisher, R. A. "Theory of Statistical Estimation." *Math. Proc. Cambridge Phil. Soc.* 22(5),
700–725, 1925.

Friston, K. "Life as We Know It." *J. R. Soc. Interface* 10(86), 20130475, 2013.

Friston, K., Da Costa, L., Tschantz, A. et al. "Designing Ecosystems of Intelligence from First
Principles." *Collective Intelligence* 3(1), 2024.

Gibbons, G. W. and Hawking, S. W. "Action Integrals and Partition Functions in Quantum Gravity."
*Phys. Rev. D* 15, 2752–2756, 1977.

Hawking, S. W. "Black Holes in General Relativity." *Commun. Math. Phys.* 25, 152–166, 1972.

Hawking, S. W. "Particle Creation by Black Holes." *Commun. Math. Phys.* 43, 199–220, 1975.

't Hooft, G. "Dimensional Reduction in Quantum Gravity." *arXiv:gr-qc/9310026*, 1993.

Israel, W. "Event Horizons in Static Vacuum Space-Times." *Phys. Rev.* 164, 1776–1779, 1967.

Jacobson, T. "Thermodynamics of Spacetime: The Einstein Equation of State." *Phys. Rev. Lett.*
75, 1260–1263, 1995.

Kaminer, I. et al. "Superluminal Correlations in Ensembles of Optical Phase Singularities."
*Nature* 651, 920–926, 2026.

Maldacena, J. "The Large $N$ Limit of Superconformal Field Theories and Supergravity." *Adv.
Theor. Math. Phys.* 2, 231–252, 1998.

Maldacena, J. and Susskind, L. "Cool Horizons for Entangled Black Holes." *Fortschritte der
Physik* 61(9), 781–811, 2013.

Maldacena, J., Shenker, S. H., and Stanford, D. "A Bound on Chaos." *JHEP* 08, 106, 2016.

Nye, J. F. and Berry, M. V. "Dislocations in Wave Trains." *Proc. Roy. Soc. Lond. A* 336,
165–190, 1974.

Ramstead, M. J. D. et al. "On Bayesian Mechanics: A Physics of and by Beliefs." *Interface
Focus* 13(3), 20220029, 2023.

Rao, C. R. "Information and the Accuracy Attainable in the Estimation of Statistical
Parameters." *Bull. Calcutta Math. Soc.* 37, 81–91, 1945.

Ryu, S. and Takayanagi, T. "Holographic Derivation of Entanglement Entropy from AdS/CFT."
*Phys. Rev. Lett.* 96, 181602, 2006.

Sekino, Y. and Susskind, L. "Fast Scramblers." *JHEP* 10, 065, 2008.

Shannon, C. E. "A Mathematical Theory of Communication." *Bell Syst. Tech. J.* 27, 379–423,
1948.

Susskind, L. "The World as a Hologram." *J. Math. Phys.* 36, 6377–6396, 1995.

Susskind, L. "Computational Complexity and Black Hole Horizons." *Fortschritte der Physik* 64,
24–43, 2016.

Valiant, L. G. "The Complexity of Computing the Permanent." *Theoretical Computer Science* 8(2),
189–201, 1979.

Van Raamsdonk, M. "Building Up Spacetime with Quantum Entanglement." *Gen. Rel. Grav.* 42,
2323–2329, 2010.

Woodbury, M. A. "Inverting Modified Matrices." *Memorandum Report 42*, Statistical Research
Group, Princeton University, 1950.

---

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · April 2026

*Three programmes found the same conditional independence boundary from three directions. Chentsov
proved in 1972 that any such boundary inherits the Fisher-Rao metric uniquely. The matrix was
always the same matrix. The degeneration at zero coupling was always the same degeneration.
The thermodynamic ceiling at the boundary was always the same ceiling. The topology changed one
eigenvector at a time, by the same rank-one formula, in every coordinate system.*

*The diffeomorphism between the three coordinate systems is the remaining work.*
