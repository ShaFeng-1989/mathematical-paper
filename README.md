[README.md](https://github.com/user-attachments/files/36714346/README.md)
# What can finite observations recover?

**Sha Feng**  
22 December 2026

[The four papers](#the-four-papers) / [Cross-references](#cross-references) / [Open questions](#open-questions)

## The common question

Imagine two instruments with three channels each. Pick any two channels. A permutation of the five columns makes the corresponding weight tables agree. Use all three channels together and one instrument identifies every labelled position from nine numbers. The other cannot distinguish two labels even if it reports all three distributions in full. Each pair can use a different permutation. No single permutation works for all three. See [Paper IV](#iv-labelled-recovery-from-joint-moments-v14).

Each paper specifies what is known and what a query can return. Which inputs could then produce the same record? If two compatible targets are a distance $d$ apart, any estimate errs by at least $d/2$ on one of them. A measurement and recovery procedure attaining the lower bound establishes the optimal precision.

## The four papers

### I. Curvature zeros of Levinger’s function (V37)

For a cyclic weighted shift of order $n \ge 3$ with positive, nonconstant weights, Levinger’s function has at most $2\lfloor n/2 \rfloor - 2$ sign-changing inflections on $(0,1)$. This bound is attained. Can the same weights realize two prescribed inflections? The pair $1/5$ and $1/4$ is impossible in order six but possible in order seven. See Theorem 1, Section 9 and p. 189.

### II. Walk counts between vertex sets (V37)

Suppose every component induced by either marked set contains a cycle. A Chebyshev coefficient test describes all universal homogeneous linear inequalities for the walk counts. The list (1, 2, 4, 8) passes every test. Neither the list nor its double can occur, yet a triangle realizes three times the list. Paper II determines when an integer list actually comes from a graph. See Theorems 1 and 6 and the example on p. 11.

### III. Residual laws in optimal integer sampling (V22)

What arithmetic information survives optimization? In the polynomial model, one irrational slope produces a continuum of subsequential laws for the normalized residual. For a finite spectrum with positive masses, the outer width on any open interval of positive levels determines the spectrum up to translation and reflection. See Theorems 133 and 155.

### IV. Labelled recovery from joint moments (V14)

The companion paper asks how channels jointly identify labels. Take $m$ free sites and channels of rank $r$ with $1 \le r < m$. Read the first $n$ moments per channel, with $n \ge 2$. Almost every channel kernel identifies all inputs if and only if $nr > 2m - 2$. With three positive rows, the opening example needs at least five columns. The successful instrument reads three orders per channel. Its worst error scales as the cube root of the noise level. See Theorems 2E, 80 and 86.

## Cross-references

Theorem numbers and page references follow the manuscript versions listed [above](#the-four-papers). The last three rows trace the three sites in the joint experiment of Paper IV.

| Papers | First passage | Second passage | Connection |
| --- | --- | --- | --- |
| I and II | **I**, after Thm. 84, p. 215 | **II**, Thm. 10, p. 12 | Under the cycle condition, two disjoint edges as the intersection allow the first three counts (4, 8, 16). With a three-vertex path and an isolated vertex, the same first two counts force the third to be at least 17. |
| I and III | **I**, Thm. 83, p. 213 | **III**, Sec. 3.1, pp. 12–13 | For a symmetric matrix of known trace, finitely many block moments determine the rest. Paper III uses degree-class indicators as probes. Its infinite sequence of supplied graph moments therefore has a finite description. |
| II and III | **II**, Thm. 109K, p. 249 | **III**, Thm. 2, Eq. (4), p. 11 | To count nonbacktracking walks of length nine, one tree homomorphism count suffices if the tree can depend on the host order. Restricting queries to the polynomial readings in (4) requires exactly four noiseless readings under the conditions below. |
| I and IV | **I**, Eq. (2), p. 6 | **IV**, Sec. 12.5, pp. 165–166 | In a specified family of four-cycles, one midpoint spectral radius gives $x = c^2$. Here $c$ is a positive critical point of the matching polynomial, distinct in meaning from an inflection of the radius curve. |
| II and IV | **II**, Thm. 27A, pp. 45–47 | **IV**, Sec. 12.5, p. 166 | Paper II uses moments to recover star multiplicities. Paper IV takes a single star with $j+2$ leaves. Its length-zero walk count is $j+3$. Subtracting three and dividing by a known integer $L$ gives the grid site $j/L$. |
| III and IV | **III**, Thms. 129, 162, pp. 297, 358 | **IV**, Thm. 57A, pp. 162–163 | Take two consecutive gaps in the logarithms of continued fraction denominators. In the ideal model, readings at normalized times $1/2$ and $2/3$ estimate twice the longer gap’s share as accurately as the full profile. |

### What does a single reading buy?

The comparison between Papers II and III assumes sufficiently large hosts, a fixed maximum-degree bound of at least four, known labelled degrees and all mixed degree-mask moments. One tree count can encode several quantities. Restricting what a query may return changes the minimum cost.

In Paper IV the instrument reports one optimized value combining three sites with weights 1:2:4. One site lies on a known fine grid and two are free. Without faults, exact recovery takes five fixed visits or three sequential visits. Uniformly vanishing error across fine grids takes four sequential visits as noise tends to zero. See Eq. (1) and Theorem 25.

## Open questions

### I. Is the symmetric nine-reading design globally optimal?

On the complete graph with five vertices, take nine first derivatives at zero drive and bound each lift vector’s norm by one. The best symmetric design is a strict local minimum even under perturbations that break symmetry. Can any admissible list lower the error coefficient? See Theorem 54P on p. 158 and the discussion on p. 189.

### II. How long a prefix identifies a star forest?

Suppose the intersection is a star forest on $h$ vertices. Isolated vertices and isolated edges are allowed. Read the lexicographically least walk sequence from length zero. Let $L(h)$ be the shortest prefix length that determines the forest up to isomorphism. For large $h$, Theorem 27A on p. 45 gives the following bounds with absolute positive constants $c$ and $C$.

$$
\frac{c h^{1/4}}{\sqrt{\log h}} \le L(h) \le C h^{1/3}(\log h)^{2/3}.
$$

What is the true growth rate of $L(h)$? Which pair of distinct forests shares the longest prefix?

### III. Can more rounds save one reading when both cuts are unknown?

For rank at most $M$, with $M \ge 3$, one certified middle level gives an exact cost of $2M$ evaluations for the full normalized law. When both cuts are unknown, the optimal deterministic worst-case count is either $2M+2$ or $2M+3$. Three rounds rule out the smaller count. Can a strategy with unrestricted rounds attain it? See Theorems 186, 201G and 201L.

A separate stability question concerns the symmetric twelve-atom base. The sixth-root error law is sharp near the constructed directions. Whether it extends to a full neighborhood is open. See Section 68.3.

### IV. Is the global exponent three on aligned grids?

Use weights 1:2:4, two sites on aligned grids of mesh $h$ and a third free site. Let $\varepsilon(h)$ denote the noise threshold for identifying both grid labels. As $h=1/N$ tends to zero through reciprocal integers, write $p_{-}$ and $p_{+}$ for the lower and upper limits of $\log \varepsilon(h)/\log h$. Theorem 35A gives

$$
3 \le p_{-} \le p_{+} \le \frac{229}{71}.
$$

Corollary 71 proves a threshold comparable to $h^3$ on any fixed finite family of curves of degree at most five. The constants may depend on that family. How can one control integer directions escaping every fixed family? Even if both exponents equal three, global comparability to $h^3$ would need a stronger estimate. See pp. 3, 89, 204 and 233.

The same weights on a graph lift with two components require at least nine sheets and, at that minimum, eleven moment orders. The integers count sheets here and constrain positions on the grids. The grid question remains open. See Corollaries 91A and 91B.
