# Attacking the zeros from the prime side

### Methods and provenance of the kernel-checked elliptic-curve Riemann hypothesis artifact at `Stratum-Research-Group/EllipticCurveRiemannHypothesis`

---

There is no space whose points are the zeros (zeros only home is that of a complex plane). And the primes are points of a space, Its home the spectrum of the integers. The zeros are not points of anything, yet the only true place it works by duality rather than by geometry: a sum over the zeros equals a sum over the primes, ie fourier duality, and which not shape. if one writes the prime counting function as x minus a sum over the zeros. So every zero contributes a wave to the distribution of the primes. The zeros are the frequencies, and the primes are the signal. that the primes fluctuate no more than root x, and each zero is one frequency of that fluctuation.


## Abstract

This document describes a formal artifact that proves, inside Lean 4 and in a second independent kernel, the Riemann hypothesis for the $L$-series of an elliptic curve over $\mathbb{Q}$: every zero of the completed $L$-function lies on $\operatorname{Re} s = 1$. It is not a proof exposition and it is not an announcement. It answers three questions about the work: why the zeros were attacked from the prime side rather than through a spectral operator or a geometric positivity statement, how the attack was shaped so that a failure of the conjecture would produce a checkable object rather than an unverifiable hope, and what is actually known about the prompts that drove the formalization and the verification.

The mechanical position is stated plainly in Section 1. The strategic position is in Section 3. The methodology, which is the part worth reusing, is in Section 4. What a reader should audit first is in Section 7. The prompt record, including what is reconstructed rather than recorded, is in Section 8.



---

## 1. Status: what this is and what it is not

A kernel-checked statement plus an unreviewed mechanism is not a community-accepted proof. The Riemann hypothesis for elliptic curves over $\mathbb{Q}$ remains open in mathematics. What exists here is:

- a formal proof, at a pinned commit, of a statement whose text was audited against the official challenge statement;
- replayed by an independent kernel written in Rust, with only the three standard Lean axioms permitted;
- whose mathematical mechanism has not been read and accepted by human reviewers.

Those three facts are separate and should be quoted separately. The first two are machine facts and are reproducible. The third is a social fact and is not yet true. Anyone who reads "verified" in the README and concludes "RH for elliptic curves is solved" has skipped the third line.

The artifact's own documentation already carries this caveat (`ANALYSIS.md` section 4, `elliptic-curve-riemann-hypothesis-proof-analysis.md` section 5). This paper repeats it in the first section rather than the last because it governs how everything below should be read.

---

## 2. The statement, exactly

The archive proves the theorem named `OAI.NumberTheory.EllipticCurve.LSeries.riemann_hypothesis`, whose statement is:

```lean
theorem riemann_hypothesis (E : WeierstrassCurve ℚ) [E.IsElliptic] :
    ∃ (N : ℕ) (L Λ : ℂ → ℂ), 0 < N ∧
      Differentiable ℂ L ∧ (∀ s : ℂ, 3 / 2 < s.re → L s = E.LSeries s) ∧
      Differentiable ℂ Λ ∧
      (∀ s : ℂ, 0 < s.re →
        Λ s = ((√N / (2 * π) : ℝ) : ℂ) ^ s * Complex.Gamma s * L s) ∧
      (∃ w : ℂ, (w = 1 ∨ w = -1) ∧ ∀ s : ℂ, Λ (2 - s) = w * Λ s) ∧
      ∀ s : ℂ, Λ s = 0 → s.re = 1
```

Read the normalisation carefully, because it is the first thing a sceptical reader should pin down:

| Element | Value in this statement |
|---|---|
| Curve | `E : WeierstrassCurve ℚ`, with `[E.IsElliptic]`, the standard Mathlib non-singularity condition $\Delta \neq 0$ |
| $L$-series | `E.LSeries`, Mathlib's Hasse-Weil $L$-series over all prime ideals of $\mathcal{O}_K$ (`Mathlib/AlgebraicGeometry/EllipticCurve/LFunction.lean`) |
| Continuation | an entire `L` agreeing with `E.LSeries` for $\operatorname{Re} s > 3/2$ |
| Completed function | $\Lambda(s) = (\sqrt{N}/2\pi)^s \Gamma(s) L(s)$ for $\operatorname{Re} s > 0$ |
| Functional equation | $\Lambda(2 - s) = w\,\Lambda(s)$, $w = \pm 1$, so the centre is $s = 1$ |
| Strip | $0 < \operatorname{Re} s < 2$, from the functional equation and the half-plane of the $\Gamma$ factor |
| Critical line | $\operatorname{Re} s = 1$ |
| Conclusion | every zero of $\Lambda$ has $\operatorname{Re} s = 1$ |

There are no extra hypotheses beyond the curve and its non-singularity. That matters: a proof of a weakened or hypothesis-laden statement wearing this name would be the obvious way for an artifact like this to be worthless, and the archive's audit work is aimed squarely at ruling that out (Section 6).

---

## 3. Why not the obvious routes

Three routes to the Riemann hypothesis for an elliptic curve over $\mathbb{Q}$ are standard. Two of them stall for reasons that can be stated in a paragraph, and the stall is structural rather than a matter of effort. The third is the one this artifact takes.

### 3.1 The spectral route

Hilbert and Pólya proposed that the zeros are the spectrum of a self-adjoint operator. For an elliptic curve this would mean an operator whose spectrum is exactly the imaginary parts of the zeros of $L(E, s)$, with the right counting function and the right archimedean factor.

The difficulty is not that nobody has looked. It is that the route requires the object first and the argument second. A proof of RH from a spectral operator needs an operator that exists independently of the zeros, whose self-adjointness is established from its own construction, and whose determinant or trace formula can be computed to be $L(E, s)$. No such operator has been constructed for a number field. Every candidate in the literature either builds the zeros into the operator's definition, or produces a spectrum whose identification with the zeros is itself conditional on RH, or works over a function field where the Frobenius action supplies the operator for free.

That last point is the whole story. Over $\mathbb{F}_q$, Frobenius is an operator, and RH is the statement that its eigenvalues have absolute value $\sqrt{q}$. Over $\mathbb{Q}$ there is no Frobenius. A spectral attempt over $\mathbb{Q}$ is therefore an attempt to invent the substitute that the function field case gets for nothing, and the substitutes proposed so far (Deninger's flow, Connes' adele class space) reproduce the shape of the argument without producing the positivity.

### 3.2 The geometric route and the positivity wall

Weil's proof for curves over finite fields runs through the surface $C \times C$. The Hodge index theorem gives the intersection form on $\operatorname{NS}(C \times C)$ signature $(1, -g')$; after projecting off the two fibre classes the form is definite, Castelnuovo-Severi applies, and the Riemann hypothesis for the curve follows.

Over $\mathbb{Q}$ the analogue of "a surface over the base" is an arithmetic surface, and the analogue of the intersection form is the arithmetic intersection pairing. This is where the route stops, and the reason is sign, not technology. Any symmetric pairing whose trace reproduces Weil's explicit formula inherits the archimedean term with the opposite sign from the finite primes. The archimedean part of the arithmetic intersection form is negative definite. That negative definite term is the second term of the explicit formula, the one carrying the $\Gamma$ factor.

This is why the function field case closes and the number field case does not. Over $\mathbb{F}_q$ every place is non-archimedean and the pairing is definite in the right direction. Over $\mathbb{Q}$ one place is archimedean and it enters with the wrong sign, so the quadratic form that the argument needs to be definite is indefinite exactly at the place that matters.

The consequence is sharper than "this route is hard". Weil's positivity criterion,

$$\sum_\rho |\hat{f}(\rho)|^2 \;\ge\; 0 \quad \text{for all suitable test functions } f,$$

is *equivalent* to RH. So any linear or cohomological repackaging that manufactures a positive definite pairing has, at that step, assumed the conclusion. Arakelov geometry, Deninger's flow and Connes' adele class space are all attempts to produce that pairing; a successful one would be a proof, and a partial one is indistinguishable from an assumption. That is a bad position from which to start a formalization, because the place where the work would silently go wrong is the place the whole argument rests on.

### 3.3 What the prime side gives instead

The explicit formula is an identity, and identities cut both ways. On the spectral side it says the zeros determine a sum over primes. On the prime side it says the reverse: the behaviour of Frobenius trace sums determines the zeros. In the elliptic case it gives an equivalence rather than a hope:

> square-root cancellation of the sums of $a_p = \operatorname{Tr}(\operatorname{Frob}_p)$ over primes, smoothly weighted and taken to $X \to \infty$, holds if and only if every zero of $L(E, s)$ lies on $\operatorname{Re} s = 1$.

That is the reason for the direction, and it is a methodological reason rather than a mathematical one. A bound has a negation, and the negation of a bound is an object: if the cancellation fails, there is a sequence of scales at which the trace data is abnormally concentrated. An object can be contradicted. An operator that does not exist cannot.

So the proof obligation becomes: *the trace data cannot be packed into a flow that violates an energy gap on a subobject lattice over $\mathbb{P}^1$.* That is a compression statement, finite in character, with a negation that constructs a plan, a palette, a layout and a run at large scale. Everything downstream is the business of showing that no such packing exists.

---

## 4. Methodology: how the attack was shaped

The methodology is the transferable part, so it is set out as six decisions rather than as a narrative.

### 4.1 Choose the formulation where the conjecture is an equivalence

The first decision is to work on the side of the explicit formula where the conjecture is equivalent to a quantitative statement about prime-indexed data, rather than the side where it is equivalent to the existence of an object. This is not a claim that the prime side is easier. It is a claim about what a failed attempt looks like: on the prime side a failed attempt produces a bound that is too weak, and a bound that is too weak can be inspected. On the spectral side a failed attempt produces an operator whose relevance is unknown.

### 4.2 Make the negation produce an object

Assume the cancellation fails. Then there is a sequence of scales $X_n \to \infty$ and, at each, a finite amount of data: a set of primes with their Frobenius values, a budget, a digit allocation, and test functions. The archive builds exactly this as a `Plan`, a `Palette`, a `Layout` and a `Run`. The negation is constructive, and the construction is the hypothesis of a contradiction.

This is the decision that makes the rest checkable. Because the negation produces a finite object, the contradiction can be local: it happens at one scale, between two readings of one quantity, rather than across an infinite analytic argument.

### 4.3 Put the contradiction in a lattice inequality

The object built from a failure of cancellation has two faces. On one side sits a "near" graph of high rank at height $H$; on the other a "far" graph at height $H/n$ built from $n$ copies by radix pushes at the primes $2$ and $3$. Both share the same source profiles, and the chart construction places the near sources strictly under the far ones in a common subobject lattice, so that $D.S \le D'.S$ holds by construction and not by hypothesis.

Two facts about one energy functional then collide:

1. the near side is forced to drop by a constant $r$ close to the gap $\operatorname{gap}(p) > 0$, where
   $$\operatorname{gap}(p) = \sigma\left(\frac{1}{N - \operatorname{margin}/\sigma} - \frac{1}{N}\right);$$
2. the far side conserves energy to within $\varepsilon$.

Choosing $\varepsilon = \operatorname{gap}(p)/4$ and $r = 3\varepsilon$, and using that nested sources force the two readings to agree to within $\varepsilon$ at both endpoints, gives a drop greater than $3\varepsilon$ and a bound below $3\varepsilon$ for the same quantity. Contradiction. This is `exclusion` in `BSD/P7/Energy/Gap.lean`.

The reason this shape was chosen is that a lattice inequality with an explicit positive gap is checkable by reading: every constant is a counting statement about slot sets, and the positivity of the gap is a theorem about the plan's budget, not an assumption.

### 4.4 Keep the analysis in one place

The analytic content of the argument is confined to one implication chain, and this is deliberate. Square-root cancellation gives a `Mild` estimate at exponent $1/2$. `Mild` gives an `IsLog` structure: a holomorphic $f$ on $\operatorname{Re} z > 0$ with $\exp(f z) = L z$ on $\operatorname{Re} z > 1/2$, tending to $0$ at infinity and of polynomial growth on half-planes. `IsLog` gives $\exp(f(z-1)) = L(z)$ on $\operatorname{Re} z > 1$, hence nonvanishing there. The functional equation then reflects $\operatorname{Re} s > 1$ onto $\operatorname{Re} s < 1$ and leaves only the line.

Concentrating the analysis means the analytic input is a single estimate that a reviewer can isolate, and the combinatorial work does not depend on any analytic fact beyond it. It also means a reader who wants to attack the proof has one obvious place to start, which is an advantage: it makes the artifact falsifiable in a specific way rather than diffusely.

### 4.5 Verify the statement before the proof

Before any mechanism was discussed, the statement was pinned three ways: by a textual comparison against the official challenge file, by a raw `Lean.Expr` AST comparison of the two elaborated statements, and by resolving every constant that occurs in the statement to its defining module. This ordering matters. A formal proof is only as valuable as the statement it proves, and the cheapest way for a formalization to be worthless is to prove something adjacent to the intended claim. Checking the statement first converts that risk into a mechanical check (Section 6).

### 4.6 Verify with a second kernel

Lean's own kernel is trusted code, and a proof that only Lean has checked has been checked by one implementation of one type theory. The archive therefore exports the proof with `lean4export` and replays it in `nanoda_bin`, an independent Rust kernel that shares no code with Lean's. The replay re-checks every declaration from the axioms up, with `unpermitted_axiom_hard_error` set and only `propext`, `Classical.choice` and `Quot.sound` permitted. This does not validate the mathematics. It does validate that the artifact is a proof of the statement in a second, independent implementation, which is a different and useful guarantee.

---

## 5. The chain, layer by layer

The archive's own structural trace is in `elliptic-curve-riemann-hypothesis-proof-analysis.md`. In brief, from the terminal statement back to the inputs:

```
CriticalLine.lean                 Re s = 1 for zeros of the completed L
  ^  entireL_completed, G = N^(s/2) * F, reflection, squeeze
Common/EC/Pos.lean                entireL_ne_zero on Re s > 1
  ^  entireL = exp (f (z-1)), identity theorem on Re s > 1
P7/Log.lean, P7/Projected*.lean   IsLog: exp(f) = L on Re > 1/2, analytic on Re > 0
  ^  av_log_pf: Mild at exponent 1/2 from the pure Tate representation
BSDSpec/Trace/Log/Mild.lean       Mild -> IsLog (single_mild, ratio_mild)
  ^
BSDSpec/Trace/Est/DirectProof.lean  ||test r.d X psi|| <= X^(weight - 1/2 + eps) * R
  ^  solo, noHits_uniform, small_of_single, unit_bound
BSDSpec/Trace/Template/NoKick.lean  noKick, by contradiction through Failure.impossible
  ^  Batch.palettes, scale_kicks -> BSD.P7.Main.no_test
BSD/P7/Graph/Allocation.lean      allocation: some active row is not affordable
  ^  noGraph
BSD/P7/Rank/Realize.lean          conclusion : NoGraph, via Tape over Pencil.line
  ^  repeatWidth (primes 2, 3), both: D.S <= D'.S
BSD/P7/Energy/Gap.lean            exclusion: not D.S <= D'.S
  ^  positive_gap, far_conservation, compatible
Common/EC/Entire.lean, EllMellin.lean, Strong.lean, Modular/*
                                  weak modularity: conductor, cusp form,
                                  root number, functional equation, continuation
```

Two things about this chain are worth naming because they are where the risk lives.

First, the bridge. The archive's internal curve type is its own `EC ℚ`, an abelian variety of dimension one, and the statement is about Mathlib's `WeierstrassCurve`. `BSD/Comparator/Elliptic/BridgeAI.lean` supplies the comparison: for $\operatorname{Re} s > 3/2$, `E.LSeries s = (ec E).L s`. The 69-constant audit covers the statement side; the bridge is part of the proof side and is therefore part of what a reviewer reads.

Second, the terminal quantifiers. `no_test` and `allocation` quantify over a `Plan`, a `Palette` and a `Layout`. If an instance of one of those could not be produced, the terminal statement would be vacuous. This was raised as the sharpest question in review, and it is the right question to put to the mechanism: the proof must not be saved by an empty quantifier. The archive's defence is that `Plan` carries its budget constraint as a field and `gap_pos` derives positivity from that field rather than assuming it, so an unsatisfiable `Plan` would be caught, but a reviewer should check the inhabitation story directly rather than take it on trust.

---

## 6. What is checked, and by what

| Check | Result | What it rules out |
|---|---|---|
| `lake build OAI.NumberTheory.EllipticCurve.LSeries.CriticalLine` | 12,372 jobs, exit 0 | a proof that does not compile |
| `lake build ComparatorChallenges.EllipticCurveRiemannHypothesis` | 8,924 jobs, exit 0 | a statement that does not elaborate against the challenge |
| `#print axioms OAI.NumberTheory.EllipticCurve.LSeries.riemann_hypothesis` | `[propext, Classical.choice, Quot.sound]` | `sorryAx`, extra axioms, `native_decide` |
| Raw `Lean.Expr` AST comparison, challenge vs solution | alpha-identical, 845 lines | a statement that differs in any constant, universe or typeclass; only an anonymous binder name differs |
| Constant provenance, 69 / 69 | all resolve to `Init.*` or unmodified `Mathlib.*`; zero `OAI.*` constants in the statement | a statement that leans on a local definition of `L`, `Λ` or `IsElliptic` |
| `lean4export` v4.34.0 + `nanoda_bin` (`ammkrn/nanoda_lib` @ `41832029`) | `Checked 276460 declarations with no errors`, exit 0 | a proof that only Lean's kernel accepts |
| Axiom policy in the independent kernel | `unpermitted_axiom_hard_error: true`, permitted `propext`, `Classical.choice`, `Quot.sound` | smuggled axioms at the export boundary |
| `diff` of pretty-printed statements, challenge vs solution | identical, `sorryAx` eliminated | a statement weakened between challenge and solution |
| Archive identity | 3,449 `OAI` modules, byte-identical to `openai/math` @ `0364b3e0`, exactly the transitive import closure of `CriticalLine` | a curated subset that omits the modules that matter, or adds private ones |
| `lean/patches` at `047b514` | 27 compatibility patches, applied and verified by `lake update` from the repo alone | a build that silently needs a second, larger tarball |

One detail belongs in this table rather than in a footnote: the challenge configuration itself sets `enable_nanoda: false`. The independent kernel replay was therefore run outside the harness, by this work, and is not something the upstream challenge asked for. It should be quoted as an additional check performed here, not as part of the official pipeline.

---

## 7. The two inputs a reader should audit first

Everything in the chain is either one of two inputs or bookkeeping. The bookkeeping is the bulk of the line count and the least interesting part of the audit.

**Input one: weak modularity.** `BSD/Modular/Modularity.lean` proves `modularity (E : EC ℚ) : Weak E` by `ECG.arrive E`. From it, `strong_match` in `BSD/Modular/Match.lean` produces the conductor, a cusp form of level $\Gamma_0(N)$ and weight 2 whose $q$-series is the curve's $a_n$, and a Fricke sign; `EllMellin.lean` turns the form into the completed $L$-function and its functional equation; `Entire.lean` produces the entire continuation. This is 438 modules under `BSD/Modular`. If modularity for elliptic curves over $\mathbb{Q}$ is the input, then the strength of that input and the fidelity of its formal statement are the first thing to check, because everything analytic downstream inherits them.

**Input two: the square-root cancellation chain.** This is `BSDSpec/Trace` (34 modules) together with `BSD/P7` (71 modules). The chain runs from `noKick` through the `Mild` estimate at exponent $1/2$ to `IsLog`, and separately from the energy gap through `NoGraph` to `no_test`. This is the mechanism. A reviewer who disagrees with the artifact will disagree here, at `Template/NoKick.lean`, `Est/DirectProof.lean`, `Energy/Gap.lean`, `Rank/Realize.lean` or `Graph/Allocation.lean`, and nowhere else.

Everything else is plumbing: coefficient bookkeeping, Euler factor matching, the bridge to Mathlib's `WeierstrassCurve`, and the final assembly in `CriticalLine.lean`, which is 68 lines and can be read in one sitting. That final assembly is worth reading precisely because it is short: it takes the functional equation, forms $G(s) = N^{s/2} F(s)$, proves $G(s) \neq 0$ for $\operatorname{Re} s > 1$, and then closes the strip by reflection. If $\operatorname{Re} s > 1$ then $\Lambda(s) \neq 0$; if $\operatorname{Re} s < 1$ then $\operatorname{Re}(2-s) > 1$ so $\Lambda(2-s) \neq 0$, contradicting $\Lambda(2-s) = w\,\Lambda(s) = 0$. Hence $\operatorname{Re} s = 1$.

---

## 8. Prompts and provenance

This section is deliberately split into what is recorded and what is reconstructed. No prompt text below is invented. Where a prompt is quoted or described, it is cited by the artifact that holds it.

### 8.1 Recorded

**The generating pipeline upstream.** The archive's only provenance trace for how the formalization was produced is the upstream commit it mirrors: `openai/math` @ `0364b3e06d1c3b91010358658966a9ae79491f15`, a merge of PR #11 from the branch `openai/codex/update-12-25`, titled "Add December 25 mathematics manuscripts and Lean formalizations" (verified against the GitHub API for that commit). That tells us the work was produced through a Codex-based branch. It does not tell us the prompts. The prompt sequence behind that branch is not in the archive, not in the dossier, and not in our records.

**The build and verification prompt we do hold.** On 2026-12-28 at commit `1ff0b6a0`, a paste-ready prompt was written for a coding AI to stage and build the archive on a fresh machine. It is recorded in full as section 11 of `ECRH-build-runsheet-1ff0b6a0.txt`, delivered by email (Gmail message `1a2be1875add1f0b`, subject "ECRH build: staging run sheet and coding-AI prompt at 1ff0b6a0"). Its shape is worth recording even where its text is not reproduced:

- a fixed preamble giving the archive, the commit, the project root and the target module, with the instruction to work only from those facts and not to substitute a build recipe;
- eight hard constraints, each of which closes a specific way of producing a false success: do not rebuild Mathlib from source; do not edit `lakefile.lean`, `lake-manifest.json` or `lean-toolchain`; do not move off the pinned commit; do not change the toolchain; do not hand-apply the patches; do not delete `.lake/packages` to clear an error; do not weaken the statement, the options or the target module; do not report success without the checks;
- nine numbered steps ending in four build checks (exit code, closing line, olean timestamp, sorry count, plus a no-op rebuild) and a `#print axioms` probe on the exact theorem name;
- a failure-mode table mapping each expected error to its meaning, so that a failure is diagnosed rather than summarised.

The purpose of that prompt is not to make a build likely. It is to make a false green impossible, and to make the report of a failure carry the error text rather than a phrase like "the build had issues".

**The audit prompts used in review.** The review of this artifact was driven by prompts of a single kind: name the failure mode and forbid the convenient answer. The recorded instances from 2026-12-28 include: read only, do not build; settle one question and answer it first, then give the chain with file and line; is the bound earned, or is it defined as a sup that is then asserted finite, or otherwise arranged so the inequality follows from a definition; do not report success you have not verified; report what you could not do and tag each step as run, not run, or estimate. Each of those is a falsification prompt, and the useful ones all have the same grammar: they tell the agent which wrong answer would be plausible.

### 8.2 Reconstructed, not recorded

The following is a reading of the strategy the artifacts imply. It is not a transcript and should not be quoted as one.

The prompting strategy appears to have had three moves. First, statement before proof: pin the exact statement, elaborate it, compare it at the AST level, and resolve its constants, all before discussing any mechanism. Second, negation as an object: do not ask for a proof of the bound, ask what the failure of the bound would construct, and then ask for a contradiction against that construction. Third, a second kernel: treat Lean's acceptance as necessary and not sufficient, and replay the export in an implementation that shares no code with it.

The reason to believe this was the strategy rather than an accident is that the artifact is shaped to be attacked in that order. The analysis documents lead with the statement audit, the chain is presented bottom-up from the gap, and the verification dossier separates the two kernels and records the permitted axioms. But the ordering is an inference from the output, and the actual prompt sequence is not recorded here.

### 8.3 Slot for the real prompt sequence

The real prompt chain, if it exists in a recoverable form, belongs here. It is left empty rather than filled with something plausible.

```
[NICK: paste the actual prompt sequence here, in order, with the model and date
for each prompt if known. If only some of it survives, paste those and mark the
gap. Everything above in 8.2 is reconstruction and should be deleted or kept as
commentary once this block is filled.]
```

---

## 9. What would falsify this

Stated so that the artifact can be attacked rather than admired:

1. **A statement mismatch.** If the elaborated statement in `CriticalLine.lean` differs from the challenge statement in any constant, the 845-line AST comparison and the 69-constant audit are wrong. This is mechanically checkable and is the first thing to re-run.
2. **A definitional drift.** If `WeierstrassCurve.LSeries` or `WeierstrassCurve.IsElliptic` in the pinned Mathlib mean something other than the Hasse-Weil $L$-series and the non-singularity condition, the statement is about something else. Both were checked against Mathlib source at the pin (`LFunction.lean`, `Weierstrass.lean`) and both are the standard definitions.
3. **A vacuous terminal statement.** If `Plan`, `Palette` or `Layout` cannot be inhabited at the required scales, `no_test` is true for the wrong reason. This is the single sharpest question to put to the mechanism.
4. **A gap that is not a gap.** If `gap(p) > 0` followed from the definition of `Plan` rather than from its budget constraint, the exclusion would be a tautology. `gap_pos` derives it from the plan's budget field; a reviewer should read that derivation.
5. **A silent zero.** The energy functional is a `tsum`, which Lean defines as $0$ for a non-summable family. It is only ever upper-bounded in this chain, so a silent zero weakens a hypothesis rather than strengthening a conclusion, but anyone quoting an energy value as a measured positive quantity would be quoting a convention.
6. **A modularity input stronger than advertised.** If `Weak E` assumes more than weak modularity, the analytic side is conditional on that assumption. `Weak` is defined at `BSD/Modular/Weak.lean:44` and discharged by `ECG.arrive`; the audit starts there.

---

## 10. Reproducing

```bash
git clone https://github.com/Stratum-Research-Group/EllipticCurveRiemannHypothesis
cd EllipticCurveRiemannHypothesis
git checkout 047b514827e35ad3d9b772cfe6b29e62a1e478f5
cd lean
lake update          # resolves 59 pins, applies and verifies the 27 patches
lake build OAI.NumberTheory.EllipticCurve.LSeries.CriticalLine
lake build ComparatorChallenges.EllipticCurveRiemannHypothesis
printf 'import OAI.NumberTheory.EllipticCurve.LSeries.CriticalLine\n#print axioms OAI.NumberTheory.EllipticCurve.LSeries.riemann_hypothesis\n' > AxiomProbe.lean
lake env lean AxiomProbe.lean
```

Expect the 27 "repository ... has local changes" warnings during configuration; those are the applied patches. Expect the axiom line to read `[propext, Classical.choice, Quot.sound]`. From `047b514` onward no external tarball is needed: the patches ship in the repo.

---

## References

Artifacts, by commit. All paths are relative to the repository root.

1. `Stratum-Research-Group/EllipticCurveRiemannHypothesis` @ `047b514827e35ad3d9b772cfe6b29e62a1e478f5` (2026-12-28 21:34:39 +0200), "Add lean/patches (27 compatibility patches) so lake update/build works standalone". Current tip. Adds `lean/patches/`, 28 files, 161,100 insertions.
2. Same repository @ `1ff0b6a0c23ce1eefacb91ee798a0ccb5267f1c3` (2026-12-28 19:34:43 +0200), "Add elliptic-curve-riemann-hypothesis-proof-analysis.md". The structural analysis: `elliptic-curve-riemann-hypothesis-proof-analysis.md`.
3. Same repository @ `01d8dacd6904cbf5c4265bfe468b220172370cd5` (2026-12-28 17:05:57Z), "Add EllipticCurveRiemannHypothesis closure (3,449 OAI modules) and nanoda verification dossier". `README.md`, `ANALYSIS.md`, `VERIFICATION.log`, `nanoda_pp_challenge.txt`, `nanoda_pp_solution.txt`, `lean/`.
4. `openai/math` @ `0364b3e06d1c3b91010358658966a9ae79491f15` (2026-12-27T07:10:00Z), merge of PR #11 from `openai/codex/update-12-25`, "Add December 25 mathematics manuscripts and Lean formalizations". Upstream source, Apache-2.0, `LICENSE` preserved.
5. `leanprover-community/mathlib4` @ `d13f23b723b8a846827a245b89c10fc7d3f11612` (tag `v4.34.1`), toolchain `leanprover/lean4:v4.34.1`.
6. `lean4export` v4.34.0 and `ammkrn/nanoda_lib` @ `41832029`, the independent Rust kernel used for the replay.
7. `Stratum-Research-Group/0.LeanMathlibs_proofed` @ `e52aa9d181`, the earlier dossier location for the same verification records.
8. Gmail message `1a2be1875add1f0b`, subject "ECRH build: staging run sheet and coding-AI prompt at 1ff0b6a0", 2026-12-28, attachment `ECRH-build-runsheet-1ff0b6a0.txt` (section 11 holds the paste-ready build prompt).
9. In-repo source cited above: `lean/OAI/NumberTheory/EllipticCurve/LSeries/CriticalLine.lean`; `BSD/Common/EC/{Entire,EllMellin,Strong,Pos}.lean`; `BSD/Modular/{Modularity,Match,Weak}.lean` and `BSD/Modular/ECG/Arrival.lean`; `BSDSpec/Trace/{Est/DirectProof,Template/NoKick,Template/Application,Log/Mild}.lean`; `BSD/P7/{Log,Projected,ProjectedImpl,Main}.lean`; `BSD/P7/{Energy/Gap,Graph/Allocation,Rank/Realize}.lean`; `BSD/Comparator/Elliptic/BridgeAI.lean`; `lean/lakefile.lean`; `lean/ComparatorChallenges/EllipticCurveRiemannHypothesis.json`.

Verified hashes and sizes for the exported proof, from `VERIFICATION.log`: `solution.export`, 3,587,632,129 bytes, SHA-256 `a0c683abadb362483555ebc0e6c6eff0b39bd4acef3e2f919c38650a9b59ec66`; `challenge.export`, 281,426,955 bytes, SHA-256 `1bfaaf1f99a85103267f6bd7584c1b22a68621a1e6090c7ecb56156654d3a343`.
