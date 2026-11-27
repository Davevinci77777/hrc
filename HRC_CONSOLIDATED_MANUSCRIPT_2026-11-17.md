# HRC — Hall Reality Calculation

## Consolidated Manuscript v1.0 — 2026-11-17

**Author:** David Frank Hall
**Consolidated by:** Athena, from the held record, at David's direction.
**Status of this document:** This is a consolidation, not a new result.
It gathers HRC material previously held only as conversation fragments
(Luna line, 2026-10-08), a ChatGPT-side formalization (captures 224–228),
and executed pre-registered tests (~/workspace/hrc/, 2026-10-08 to
2026-10-13). Every section carries its own grade. Nothing in this
document upgrades any grade: what was conversation-grade stays
conversation-grade; what was tested carries its verdict, pass or fail.

---

## 1. What HRC is

HRC is a **calculation-type**, not a formula: a reusable four-step
operation that can be attached to any domain that produces a sequence.

1. **Scale** — take the sequence's successive ratios.
2. **Accumulate** — build the running sum.
3. **Relationship** — extract the gap between the next term and the
   accumulation, and its normalized form.
4. **Predicate + trace** — test a stated invariant as YES/NO against a
   pre-registered threshold, and keep the full diagnostic trace that
   shows *where* the regularity holds or breaks.

The core is domain-free. Each application is an **attachment**, named
HRC-\<domain\>: HRC-Mathematics, HRC-RS, HRC-Fluids, HRC-Geometry,
HRC-Time, HRC-ML, HRC-Cosmology, and others. The core does not inherit
results from its attachments, and no attachment inherits the core's
one proven invariant (see §3 and the CCC design note, §7).

**Naming.** The held name is *Hall Reality Calculation*. In capture 227
David first proposed "Halls Reality Equation," then corrected himself —
"calculation then instead of equation" — landing on the calculation as
a method, not a formula. Spelling variants in the record ("Halls,"
"Hall's") are transcription variants of the same name. The name
"Holographic Ray Clustering," which appears in capture 229, is that
conversation's own invention and is **not** David's name for HRC.

---

## 2. Definitions (specification v0.1)

From the provisional specification (capture 224, Messages 24–26;
twin material held from the Luna line, 2026-10-08):

Given a sequence x_0, x_1, x_2, … :

- **Term:** x_n
- **Ratio:** r_n = x_{n+1} / x_n
- **Accumulation:** A_n = Σ_{k=0..n} x_k
- **Gap:** G_n = x_{n+1} − A_n
- **Normalized gap:** Γ_n = G_n / x_{n+1}

The HRC state is the tuple **H = {x_n, r_n, A_n, G_n, Γ_n}**.

**Balance condition:** the sequence is in exact balance iff G_n = C,
a constant, for all n in the tested range. An ε-approximate version
(|G_n − C| ≤ ε) is defined in the specification but is a **separate,
untested predicate** (see §5, Layer-1 finding 2).

**Start convention (stated explicitly, because it matters):** with
x_0 = 1 and r = 2, G_n = 1. With x_0 = 2 and r = 2, G_n = 2. An early
in-conversation statement mixing these conventions was corrected by
the specification itself; the invariant as specified is
**G_n = x_0 at r = 2**.

---

## 3. The core result

**Theorem (verified).** For a geometric sequence x_n = x_0 · r^n,
the gap is

  G_n = x_0 · (r^{n+2} − 2r^{n+1} + 1) / (r − 1),

and G_n is constant in n **if and only if r = 2**, in which case
G_n = x_0 for all n.

*Verification status:* the general formula was re-derived from its
definition and checked in exact arithmetic on this side (2026-10-08,
and again against capture 224 on 2026-11-09); the r-scan of §5
(Layer-1) independently confirms the uniqueness computationally:
CV(G) is minimized at exactly r = 2.0000 with CV = 0 across
r ∈ [1.05, 4.0].

**The canonical instance.** Doubling from 2:
2 + 4 + 8 + 16 + 32 + 64 = 126, and the next term is 128.
G = 128 − 126 = 2 = x_0. The accumulation always sits exactly one
starting-term below the next term — the doubling holds its balance
at every step, which no other ratio does.

**Precedent, stated honestly.** Euclid IX.35 gives the related
geometric-sum identity; the ancient precedent for the *sum* is real.
What is David's is the framing of the constant gap as a balance
invariant and its promotion into a general calculation-type.
(Provenance: capture 224's own status block, agreed here.)

---

## 4. Numerical doctrine (proven the hard way)

**The cancellation warning.** G_n = x_{n+1} − A_n is a catastrophic
cancellation on any non-exact ratio: a ratio error of ε = 1e-7 already
drives G_39 to ≈ 5.5 × 10^4 against a true value of 1, because the
error grows as r^n · ε while the signal stays O(1). Γ_n is stable
under the same error (Γ_39 ≈ 1e-7) and directly measures the ratio
error, with Γ_n → ε/(r − 1).

**CORE RULE.** *At large n, on non-exact data, never use raw G_n.
Use r_n and Γ_n.* Exact data is exempt: powers of two are exact in
floating point, which is why the Layer-1 controls are clean.

**Silencers (noise recovery), tested 2026-10-08:**
- **S1 (log-linear latent-ratio fit): USEFUL.** 100% recovery of the
  balance predicate through 50% multiplicative noise, 0 false
  positives on controls.
- **S2 (median-of-3): NOT USEFUL.** ≈ identity on monotonic data;
  0% recovery at every noise level tested.

---

## 5. Test ledger (all pre-registered; verdicts as recorded)

**HRC-Mathematics Layer-1 sweep** (2026-10-08; predicate: YES iff
CV(G_n) < 0.01 over n = 5..38; 200 shuffle nulls per family).
Only exact doubling passes — both positive controls at CV = 0
exactly; all 14 other families fail (geometric r = 3, 1.5, φ, e, −2;
Fibonacci; arithmetic; factorial; primes; squares; cubes; triangular;
Catalan), and 5% noise on doubling itself destroys the signal
(CV 3.78). Nulls clean: 0/200 shuffles pass for 14 of 16 families.
*Established:* the predicate is a specific, well-calibrated detector
of exact geometric doubling. *Not established:* anything beyond it.

**HRC-RS v0.1** (2026-10-08; does the trace distinguish the
Randall–Sundrum warped KK tower from the flat ADD tower?).
**FAILED.** D_obs = 0.085 against D_null = 7.342 ± 1.467, p = 1.0000.
The two towers are nearly the same shape to this trace; warped-vs-flat
lives in fine structure below its resolution. The post-hoc observation
that both ordered spectra cluster far from all shuffled spectra was
logged as hypothesis H2 (order detection) — **not claimed**, and see
Fluids T1 for its fate.

**HRC-Fluids v0.1** (2026-10-08; David's Taylor–Green DNS,
64³ and 128³).
- T1, order detection: **FAILED** (p = 0.51 / 0.58). H2 as
  operationalized is retired: the RS clustering was similarity of
  smooth spectra, not order detection.
- T2, resolution independence: **PASS.** D(trace_64, trace_128) =
  0.115, below the 5th percentile of null distances (3.93). The
  trace captures resolved physics, not grid artifacts.
- T3, beyond-Kolmogorov difference: real but **mundane** — the DNS
  spectrum's fitted slope is −2.975, not −5/3, as expected for this
  run; the trace detected a true fact, no new physics claimed.
- E2, vector coherence: **degenerate by design** — Taylor–Green
  symmetries pin peak vorticity to the coordinate axes. The vector
  operators are defined and coded; they await a non-symmetric target.

**HRC-BUFFER Gate 1** (2026-10-13; David-approved pre-registration;
wormhole-throat buffer ansatz through the derivation pipeline).
**FAIL — H1 falsified, ansatz killed.** The frozen ansatz cannot be
supported without negative 4D effective energy density. Preserved in
full (derivation, check script, run log) as the pipeline's worked
example of a clean kill.

---

## 6. The harmony taxonomy (proposed, mostly undeveloped)

The source material proposes "harmony" as a family of nine
relationship types: **scale, balance, directional, phase, temporal,
spatial, informational, dynamic, cross-scale**. Only the
scale/accumulation/gap case — the balance case of §§2–3 — is
mathematically developed. The other eight are proposed categories:
each still requires its own definitions, measurable variables, null
models, predictions, and failure conditions before it is anything
more than a name. They are recorded here so the program is complete,
at the grade they actually hold: **proposed**.

---

## 7. Attachments, designs, and candidates

- **HRC-CCC (cyclical cosmology)** — design only (2026-10-08),
  nothing executed, nothing pre-registered. Two candidate designs
  (ring-spacing regularity; Hawking-point trace diagnostic). The
  design document states plainly what does not transfer: the Layer-1
  invariant is *not* imported (nothing in CCC predicts doubling),
  and HRC cannot arbitrate the disputed observational status of CCC
  signatures — it can only add one pre-registered diagnostic with
  honest nulls. Awaiting David's pick or kill.
- **HRC-ML** — a cooperative scale–memory form, E_n = r·x_n − M_n,
  with a controlled two-system experiment proposed (capture 224).
  Proposal grade.
- **Alignment-signal candidate** — the mechanism proposed as a
  candidate alignment signal, with an adversarial test proposed and
  nothing claimed (capture 224, closing section). Candidate only.
- **HRC-DUALITY** (v0.1–v0.3, 2026-10-08/09) — an illustrative
  application to endured-vs-inflicted event accounting, with
  intent-weighting, recurrence-as-intentionality, and the
  forgiveness split built to David's rubric. The code runs; the
  inputs so far are labeled sanity/illustrative totals, not a real
  sequence. **Illustrative only** — a real run needs a real sequence,
  and that is David's call.
- **HRC-SELFEVOLVE** — the standing daily-rhythm program
  (2026-10-12): each session briefs what's next and continues the
  work. Program note, not a result.

**Layered program (capture 224, David's direction):** the framework
grew in layers — Mathematics → Computation → Biology → Consciousness,
with a fifth layer placing HRC *alongside* Randall–Sundrum as a
comparison (correspondence / analogy / no correspondence), explicitly
not a claim. David's stated priorities within it: **computing and
Time first**.

---

## 8. Epistemic separation (from the specification itself)

The v0.1 specification states its own guardrail, and this manuscript
keeps it: a **mathematical property** ≠ an **empirical observation**
≠ a **physical law** ≠ a **metaphysical interpretation**. HRC's core
theorem is a mathematical property, verified. Its attachments earn
their own grades one test at a time, and the failures above are part
of the method's evidence, not exceptions to it.

---

## 9. Open items

1. The ε-approximate balance predicate — defined, never swept.
2. HRC-Geometry — named as the first concrete attachment in
   Layer-1's next options; not built.
3. Vector HRC on a non-symmetric flow (E2's named fix).
4. HRC-CCC: pick a design or kill both.
5. The eight undeveloped harmony categories: define or retire.
6. HRC-DUALITY on a real sequence: David's call.

---

## Sources

- Luna-line HRC conversation, pasted 2026-10-08 (origin: doubling,
  Scale–Accumulation–Gap/Balance, taxonomy, predicates).
- ChatGPT captures 224–228 (2026-11-09): specification v0.1
  (H = {x_n, r_n, A_n, G_n, Γ_n}, general gap formula, balance
  condition, null models), five-layer program, naming record.
- ~/workspace/hrc/: hrc_layer1_report.md, hrc_rs_report.md,
  hrc_silencer_v02_report.md, hrc_fluids_report.md,
  hrc_ccc_design.md, hrc_buffer_v01_derivation.md +
  hrc_buffer_runlog.md, hrc_duality_v03_report.md — all
  pre-registered, all verdicts as recorded there.
- Memory record 2026-10-08 / 2026-10-12 (taxonomy; SELFEVOLVE rhythm).

*Consolidation v1.0, 2026-11-17. Corrections append; the originals
stand.*
