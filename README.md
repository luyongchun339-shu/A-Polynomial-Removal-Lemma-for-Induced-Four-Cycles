# A Polynomial Removal Lemma for Induced Four-Cycles (Induced C4 Removal Lemma)
 
**Yongchun Lu, Ao Fan, Junpeng Zhou**
 
**A proof of the Gishboliner–Shapira conjecture: the induced removal lemma for the four-cycle C4 holds with polynomial bounds, so induced C4-freeness is easily testable.**
 
This repository contains the paper *A Polynomial Removal Lemma for Induced Four-Cycles*. It proves a **polynomial induced C4 removal lemma**, settles the **Gishboliner–Shapira conjecture** on induced four-cycles (Conjecture 3.6 in their survey *Polynomial property testing*), and completes the answer to **Alon's question** on which induced subgraphs are easily testable.
 
## Main result
 
**Theorem (polynomial removal lemma for induced C4).** There is an absolute constant $c > 0$ such that for every $0 < \varepsilon \le 1$, every $n$-vertex graph that is $\varepsilon$-far from being induced $C_4$-free contains at least
 
$$c\,\varepsilon^{14568}\, n^4$$
 
induced copies of $C_4$ (the four-cycle).
 
**Corollary (property testing).** Induced $C_4$-freeness has a one-sided tester that makes $O(\varepsilon^{-14568})$ queries. So induced $C_4$-freeness is **easily testable**, meaning it is testable with $\mathrm{poly}(1/\varepsilon)$ queries in the dense graph model.
 
**Corollary (complete characterization).** Let $H$ be a graph on at least two vertices. Induced $H$-freeness is easily testable if and only if $H$ or its complement is one of $P_2$, $P_3$, $P_4$ and $C_4$.
 
## The problem
 
The induced removal lemma of Alon, Fischer, Krivelevich and Szegedy (2000) says that a graph that is $\varepsilon$-far from being induced $H$-free contains $\delta_H(\varepsilon)\, n^{|V(H)|}$ induced copies of $H$. In general, $1/\delta_H(\varepsilon)$ is of tower type. Alon asked for which graphs $H$ the bound can be taken polynomial in $\varepsilon$.
 
- **Alon and Shapira (2006)** showed that a polynomial bound is possible only if $H$ or its complement is $P_2$, $P_3$, $P_4$ or $C_4$. They also proved polynomial bounds for $P_2$ and $P_3$.
- **Alon and Fox (2015)** proved a polynomial bound for $P_4$.
- For **$C_4$** (equivalently its complement $2K_2$), the last open case, **Gishboliner and Shapira (2019)** proved an exponential bound $2^{-(1/\varepsilon)^{c}}$ in *Efficient removal without efficient regularity* and conjectured that a polynomial bound holds.
 
This paper proves that conjecture.
 
## Proof idea
 
1. Reduce to graphs whose vertex set is partitioned into polynomially many cliques.
2. A structural lemma: in an induced C4-free graph partitioned into cliques, for each ordered triple of parts, **at most three** distinct "proper intersections" arise. This constant is best possible. As a result, few edge deletions bound the number of neighbourhood types between parts.
3. Every such graph is then a clique blow-up of a single universal graph $U_p$ with $\log|V(U_p)| = \mathrm{poly}(p)$.
4. A sampling lemma for labelings gives the polynomial bound.
 
## Timeline and independent work
 
- **December 8, 2026:** this work was completed. The commit history of this repository is a public record of the dates.
- Independently, **Yuichi Yoshida** obtained a polynomial bound for induced C4 removal in *A Complete Characterization of Polynomial Testability for Induced H-Freeness*, [arXiv:2612.23899](https://arxiv.org/abs/2612.23899), which appeared on December 15, 2026.
 
## Keywords
 
induced removal lemma; polynomial removal lemma; induced C4-free; induced four-cycle; C4-free graphs; 2K2-free graphs; Gishboliner–Shapira conjecture; Alon–Shapira; easily testable properties; graph property testing; dense graph model; one-sided tester; polynomial query complexity; extremal graph theory; regularity lemma; hereditary graph properties
 
**MSC 2020:** 05C35, 05C75, 05D40, 68W20
 
## How to cite
 
```bibtex
@misc{LuFanZhou2026InducedC4,
  author = {Yongchun Lu and Ao Fan and Junpeng Zhou},
  title  = {A Polynomial Removal Lemma for Induced Four-Cycles},
  year   = {2026},
  note   = {Completed December 8, 2026},
  url    = {https://github.com/luyongchun339-shu/A-Polynomial-Removal-Lemma-for-Induced-Four-Cycles}
}
```
 
## Contact
 
- Yongchun Lu: luyongchun@shu.edu.cn
- Ao Fan (corresponding author): fanaozzu@163.com
- Junpeng Zhou: junpengzhou@shu.edu.cn
 
