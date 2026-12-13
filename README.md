# The abc conjecture: a reading guide to OpenAI's two proof arguments

[`ABC_Conjecture.pdf`](ABC_Conjecture.pdf) is a 10-page expository guide to the claimed proof of the abc conjecture that OpenAI released on 12 December 2026 (the 11 December manuscript edition, family 383 in the [openai/math](https://github.com/openai/math/) repository).

The guide is a proof outline, not a proof. It explains the statement, sketches how each of the two arguments works, and keeps the manuscript's own estimates separate from the statements that were independently checked in Lean. For the technical lemmas, go to the source papers listed below.

## The statement

For coprime positive integers with $a + b = c$, write $\mathrm{rad}(abc)$ for the product of the distinct primes dividing $abc$. The abc conjecture (Masser–Oesterlé) says that for every $\varepsilon > 0$ there is a constant $K_\varepsilon$ with

$$c \le K_\varepsilon \, \mathrm{rad}(abc)^{1+\varepsilon}.$$

## What the guide covers

| Part | Sections | Pages | Contents |
| --- | --- | --- | --- |
| Foundations and main theorem | 01–05 | 1–3 | Summary, the conjecture and its two equivalent forms, an exhaustive search up to $c = 10{,}000$, the explicit six-level tower bound, and how the two arguments compare |
| I. Direct proof | 06–15 | 4–6 | Reduction to widely separated exceptional heights, the motivating "hypothetical integer" argument, integral matrices, Witt-vector interpolation, and the tensor-geometry contradiction that bounds the number of exceptional height ranges |
| II. Effective proof | 16–19 | 7–8 | abc as a rational point on the projective line with three marked points, the truncated Vojta inequality, the explicit cutoff, and why the optimal multiplier is computable for rational $\varepsilon$ |
| III. Lean verification | 20–21 | 9 | Andrew Sutherland's independent check at MIT and how the formal statements relate to the paper's cutoff |
| IV. Consequences | 22–25 | 10 | Fermat's equation at large exponents, marked curves and number fields, why the exponent cannot be exactly 1, and an assessment |

The two arguments answer different questions. The **direct proof** shows that only finitely many height ranges contain exceptions, which gives finiteness but no bound on the largest exception. The **effective proof** gives an explicit (tower-type) ceiling on every exception, which makes the best constant computable in principle but not in practice.

## Verification status

As summarized in Section 20 of the guide, Sutherland's report checks four Lean challenges from the openai/math repository (revision `0a7d702ba75d`, Lean 4.34.1):

| Challenge | Reported outcome |
| --- | --- |
| ClassicalABC | All checks passed |
| EffectiveABC | All checks passed |
| SharpHigherABC | All checks passed |
| MinimalFourTermException | Two Comparator checks failed (an auxiliary instance whose proof term differs between the challenge and solution files) |

These checks cover the formal statements. They do not certify every intermediate step of the manuscript, and the formal cutoff in EffectiveABC is a different explicit formula from the six-level bound on page 3 of the guide. The guide relies on the published reports and is not a fresh rebuild.

## Sources

1. [The abc conjecture](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf), main manuscript (11 December 2026 edition)
2. [Vojta's conjecture and strong Bombieri–Lang](https://github.com/openai/math/blob/main/preprints/Vojtas-conjecture-and-strong-Bombieri-Lang-December-11-2026/paper.pdf), companion paper whose Appendix A carries the effective argument
3. [Arithmetic tensor geometry](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/paper.pdf), companion paper on the tensor geometry used in the direct proof
4. [MIT verification report](https://math.mit.edu/~drew/abc/) by Andrew Sutherland
5. [EffectiveABC formal statements](https://math.mit.edu/~drew/abc/logs/EffectiveABC.lean)
6. [OpenAI mathematics repository](https://github.com/openai/math/)

## License

MIT. Copyright (c) 2026 Josiah Park. See [LICENSE](LICENSE).
