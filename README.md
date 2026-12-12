# Directed triangles at minimum outdegree 0.33793n

Peiwei Wu and Qian Peng · December 12, 2026  
Correspondence to [Qian Peng](mailto:qianpeng@student.unimelb.edu.au)

[Manuscript source](main.tex) · [Standalone verifier](verify.py) · [Citation](CITATION.cff) · [Repository](https://github.com/zxcipo753/caccetta-haggkvist-farkas-bound-033793)

## Results

**Theorem 1.** Let $c_*$ be the supremum of $\delta^+(G)/|G|$ over nonempty finite oriented graphs without a directed triangle. Then

$$
\frac13\le c_*<q=\frac{33793}{100000}=0.33793.
$$

Every such graph on $n>1$ vertices satisfies $\delta^+(G)<q(n-1)$. Minimum outdegree at least $qn$ forces a directed triangle in an oriented graph and a cycle of length two or three in a loopless simple digraph. The bound gives the one-third threshold through order 74, through 217 for $n\equiv1\pmod3$, and through 146 for $n\equiv2\pmod3$. The general one-third conjecture remains open.

**Lemma 2.** For positive weights $w$, let $k=\min_i w(N^+(i))$ and let $B$ indicate ordered pairs of distinct nonadjacent vertices. A Farkas multiplier supported on tight outdegree constraints converts any bound $c_*\le b<1$ into

$$
w^{\mathsf T}Bw\ge\frac{1-b}{b}k^2,\qquad
33793\,w^{\mathsf T}Bw\ge66207\,k^2\quad\text{when }b=q.
$$

At $b=0.33827$ the local coefficient $b/(1-b)$ falls below $64/125$. The proof uses no feedback arc set theorem.

**Proposition 4.** A counterexample at one third exists exactly when some triangle-free oriented graph admits $x>0$ with $(3A+I-J)x>0$. For fixed $a,b>0$, a minimal feasible graph for $M=aA+bI-bJ$ has $P=M^{-1}\ge0$ entrywise. Each arc $i\to j$ satisfies $aP_{ji}\ge1$, and contraction gives column inequalities for closed out-balls of radius two.

**Proposition 5.** At order $n=4^j=3k+1$, $j\ge2$, the lexicographic power $B_j$ of the directed four-cycle and the interval circulant $D_k$ with steps $1,\ldots,k$ both have outdegree $k$. The graph $B_j$ is itself a circulant whose steps have least significant nonzero base-four digit $1$. With $s=n/4$, every relabelling leaves at least $ns(s-1)/(6(n-2))\sim n^2/96$ unordered pairs in different arc states.

## Certificate provenance

Nakamoto Umaru ([hhmm-umr](https://github.com/hhmm-umr)) developed the six-position system and supplied the original certificates for Stages 1–3, reaching 0.3445, 0.3416 and 0.33827. The data come from [hhmm-umr/caccetta-haggkvist-triangle-bounds](https://github.com/hhmm-umr/caccetta-haggkvist-triangle-bounds), [commit `b6c3ac94aafaadfe1aec2898c916d9cb6597b32f`](https://github.com/hhmm-umr/caccetta-haggkvist-triangle-bounds/tree/b6c3ac94aafaadfe1aec2898c916d9cb6597b32f), archived on [Zenodo](https://doi.org/10.5281/zenodo.24853002) under Apache-2.0. Umaru's final certificate has exact endpoint $491353450461462518/1452728700789264675$.

Umaru's final feedback arc set coefficient is $1037/1250=0.8296$. The inherited Stage 3 uses $83/100$. In Stages 4–6, $64/125$ relates squared minimum outdegree to the number of ordered missing pairs. These stages start from Umaru's 0.33823 factors and use the new local inequality with reoptimized factors and multipliers to reach 0.338, 0.33795 and 0.33793.

`verify.py` re-encodes the first three certificates and independently reconstructs their products from the flags. The verifier includes the attribution and Apache-2.0 license text.

## Reproduction

Run either command from the repository root with Python 3.8 or newer. All certificate data are embedded. Only the standard library is required.

```sh
OMP_NUM_THREADS=1 python3 -W error -I -B verify.py
OMP_NUM_THREADS=1 python3 -O -W error -I -B verify.py
```

Both runs exit successfully and produce byte-identical stdout ending in `PASS`. The stdout SHA-256 is `a636f9ba690387046ae5e2c111b31b764048866591dd27b66b7641fd98e1a5a4`. The line `AST 0/0/0/0` counts assertion statements, direct calls to `eval`, `exec` or `compile`, floating-point literals, and exception handlers, in that order.

Run `python3 -I -B verify.py --extract` to write the exact uncompressed certificate JSON to stdout. Its SHA-256 is `9cdf64504f339c755896d3290f14693bf6c87a6d5aa38f53c5deecb6212e856b`.

The verifier reconstructs every flag product and checks both endpoints over all 317 five-position and 6,583 six-position isomorphism classes, including every permutation. It rejects 11 negative controls with the expected errors, including a Stage 1 induction rule with equal endpoints written as $689/2000$ and $1378/4000$. It also checks 472 weighted examples, four substitution levels, the stationary distribution and two small inverses. The weighted minimization, the sampling reduction, the interval argument and the general structural proofs are analytic.

## Author contributions and use of AI

Peiwei Wu and Qian Peng conceived the research program, shaped the mathematical framework and proof strategy, and take responsibility for the content of the paper. An AI assistant (Antigravity) contributed to proof exploration, verification scripting, and manuscript drafting.
