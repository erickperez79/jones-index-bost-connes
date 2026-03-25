# Jones index of prime endomorphisms in the Bost–Connes system

**Author:** E. F. Perez-Eugenio  
**ORCID:** [0009-0006-3228-4847](https://orcid.org/0009-0006-3228-4847)  
**Date:** March 2026  
**Status:** Preprint — submitted to arXiv

---

## Abstract

We compute the Jones index of the inclusion ρ_p(R) ⊂ e_p R e_p in the Bost–Connes system, where R is the hyperfinite type III₁ factor arising from the unique KMS state at inverse temperature β < 1, and ρ_p(x) = μ_p x μ_p* is the endomorphism associated to a prime p. The index is [e_p R e_p : ρ_p(R)] = p. This yields an operator-algebraic interpretation of the Euler product: ζ(β) = ∏_p (1 − [e_p R e_p : ρ_p(R)]^{−β})^{−1}. We show that the partially ordered set of subfactors {ρ_n(R)}_{n∈ℕ} is isomorphic to the divisibility lattice of ℕ with the reverse order, with subfactors for distinct primes mutually perpendicular in the sense of Pimsner–Popa. The entropy bound of Longo–Witten gives ΔS ≤ log p per prime. These results, while derivable from known ingredients, do not appear as explicit statements in the published literature.

---

## Key results

| Result | Statement |
|--------|-----------|
| Jones index | [e_p R e_p : ρ_p(R)] = p for each prime p |
| Euler product | ζ(β) = ∏_p (1 − p^{−β})^{−1} as product of Jones indices |
| Lattice structure | {ρ_n(R)} ≅ divisibility lattice of ℕ (reverse order) |
| Perpendicularity | ρ_p(R) ⊥ ρ_q(R) for distinct primes p ≠ q |
| Entropy bound | ΔS ≤ log p per prime (Longo–Witten) |
| Additive decomposition | ΔS ≤ log n = Σ a_i log p_i for n = ∏ p_i^{a_i} |

The primes are irreducible inclusions. The composites are their meets. The zeta function is the partition function over independent inclusion sectors.

---

## Why the Cuntz analogy fails

The Cuntz algebra O_p uses p isometries with Σ S_i S_i* = 1 and gives index p². The BC endomorphism ρ_p uses a **single** isometry μ_p with μ_p μ_p* = e_p ≠ 1 (Toeplitz type, not Cuntz type). The index for a single isometry is τ(e_p)^{−1} = p, not p².

---

## Derivation strategy

1. **Crossed product:** R ⋊_σ ℝ is type II_∞ with canonical trace τ
2. **Trace of projection:** τ(e_p) = 1/p from σ_t(μ_p) = p^{it} μ_p
3. **Index in type II_∞:** [ẽ_p R̃ ẽ_p : ρ̃_p(R̃)] = τ(e_p)^{−1} = p
4. **Preservation:** ρ_p commutes with modular flow → crossed product preserves the index

All steps supported by published results: Laca–Neshveyev (J. Funct. Anal. 211, 2004), Longo (Commun. Math. Phys. 126, 1989), Kosaki (J. Funct. Anal. 66, 1986).

---

## Repository contents

```
paper4_jones_index_bost_connes.tex                          — LaTeX source (RevTeX 4-2)
Jones_index_of_prime_endomorphisms_in_the_Bost_Connes_system.pdf  — Compiled PDF
```

No scripts or figures — the results are purely analytical.

---

## Verification

Mathematical content verified by four independent instances of DeepSeek without project context (DS#32, DS#33, DS#34). All references verified against published sources.

---

## Related work

- **Verlinde & van der Heijden (JHEP 2025):** Jones basic construction for black hole information — "translation = teleportation." The BC system provides a concrete arithmetic model.
- **Naaijkens (Contemp. Math. 717, 2018):** Jones index as capacity of wiretap channel. Primes as independent wiretap channels of capacity log p.
- **Chandrasekaran–Longo–Penington–Witten (JHEP 2023):** Type II₁ algebra for de Sitter space. BC system as number-theoretic counterpart.

---

## Citation

```
E. F. Perez-Eugenio, "Jones index of prime endomorphisms in the Bost–Connes system," (2026).
DOI: [assigned by Zenodo upon release]
```

---

## License

This work is licensed under [CC BY 4.0](LICENSE).
