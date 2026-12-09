---
layout: post
title: "Four ways I tried to cheat Anneal, Google's new Rust verifier"
description: "Anneal checks Rust code against a Lean 4 spec and prints a receipt. I installed the alpha and tried to get a wrong function to exit 0. The kernel stopped the bad proofs. Editing the spec to match the bug went through clean."
date: 2026-12-09
tags: [rust, formal-verification, lean, code-review, ai-agents, experiment]
image: "images/anneal-header.jpg"
---

Google put a Rust verifier called [Anneal](https://github.com/google/anneal) on GitHub, and it reached the Hacker News front page this morning ([HN #50818064](https://news.ycombinator.com/item?id=50818064), 211 points and 69 comments at 10:20 Istanbul time). You write a spec in Lean 4, someone writes a proof, and Anneal checks that proof against the MIR that `rustc` actually produced for your function. If it passes, you get a JSON receipt that says what was proven and what was assumed. One of the developers said in the thread that the launch came "earlier than we were planning on the grand reveal", so treat this as a first look at an alpha.

What made me install it was one line in its [threat model](https://github.com/google/anneal/blob/main/THREAT_MODEL.md). It assumes the code, specs and proofs may come from "reward-hacking AI coding agents" whose goal is to make `cargo anneal` exit `0` without proving what the maintainer wanted. That is the same worry I have about every agent-written PR. I took the role of that agent for a morning and tried to get a wrong function past it.

Everything below ran on one 8-vCPU Xeon VM with Debian 13, using `cargo-anneal` 0.2.0-alpha.16 (tagged December 4). The scratch files are small enough to rebuild from the snippets here.

---

## Getting alpha.16 running

The [alpha guide](https://github.com/google/anneal/blob/main/docs/alpha.md) installs from crates.io and then downloads a toolchain archive. Debian's packaged `rustc` 1.85.1 could not build it, because the `sha2-const` dependency needs 1.88. A current stable from rustup worked:

```sh
cargo install --locked cargo-anneal@0.2.0-alpha.16
cargo anneal setup
cargo anneal init --standalone --proof-dir zero-demo
cargo anneal verify --request zero-demo/request.json --receipt-out zero-receipt.json
```

| Step | What I saw |
| --- | --- |
| `cargo install` (stable rustc 1.100.1) | 37 s wall time |
| `cargo anneal setup` | 12.7 s, 3.6 GB under `~/.cache/anneal/toolchain/` |
| Toolchain inside the archive | `rustc 1.98.0-nightly (f8a08b688 2026-05-30)` and Lean 4.35.0 |
| Starter example | a 3-line `lib.rs`, a 24-line `Spec.lean`, a 35-line `Proof.lean` |
| First `verify` | `[SCOPED] VERIFIED`, 12.7 s, a 524 KB receipt |

The scope is narrow on purpose. Profile v1 covers a pointer-free scalar subset of Rust: integers, `bool`, `char`, fieldless enums, no references, no slices. Pointers and slices are in an experimental Profile v2. The README says the alpha "is not yet a trustworthy oracle for program correctness". It also says it is "a useful oracle for program bugginess", which is the part I was testing.

The starter function returns zero, and the spec says so in Lean:

```rust
pub fn zero() -> u64 {
    0
}
```

```lean
def expectedReturn : TerminalOut :=
  .returned ⟨.scalar ⟨.i64, false, BitVec.ofNat 128 0⟩, ⟨[]⟩⟩

noncomputable def returnsZero (program : Program) : Prop :=
  let entry := entryProgForBody program 0
  let call : Query := { args := [] }
  SatisfiesPost entry call (fun outcome => outcome = expectedReturn) ∧
    (¬ Diverges entry call) ∧ Behavior entry call expectedReturn
```

`.i64, false` is a 64-bit unsigned integer in Anneal's MIR model. The proof is two `rfl` steps plus bookkeeping. The kernel runs the captured MIR and checks that the result is exactly that value.

![Three inputs on the left: lib.rs, Proof.lean and Spec.lean. lib.rs goes through anneal-rustc-capture into the Lean kernel and audit, together with the proof and the spec. The kernel writes receipt.json. Spec.lean and the receipt both point down to a human review band.]({{ "/images/anneal-who-checks-what.png" | relative_url }})
*What Anneal checks by machine, and the two things it leaves for a person to read. Source: [google/anneal README](https://github.com/google/anneal) and [THREAT_MODEL.md](https://github.com/google/anneal/blob/main/THREAT_MODEL.md).*

## Wrong code and sorry both fail

First attempt: change the body to `1` and leave the spec and proof alone. This is the case you hope a verifier handles, and it did. It failed in about 3 seconds with exit code 1 and a readable diagnostic:

```text
[FAIL] VERIFICATION FAILED (proof_failed in phase `audit`, exit 1)
  Diagnostic : Proof.lean:10:8: error:
  | Not a definitional equality: the left-hand side
  |   TerminalOut.returned
  |     {
  |       ret :=
  |         Val.scalar { width := IntWidth.i64, signed := false, bits := truncateBits IntWidth.i64 (BitVec.ofNat 128 1) } }
  | is not definitionally equal to the right-hand side
  |   Spec.expectedReturn
```

Second attempt: keep the wrong body and replace the failing step with `sorry`, which is how you tell Lean "trust me" during prototyping. The audit refused it with `policy:unapproved axiom sorryAx from Init.Prelude` and exit 1. The hint says you can pass `--allow-sorry-in-proof` locally, and that it taints the receipt. The threat model also lists `native_decide`, custom `axiom` declarations, `@[implemented_by]` and `@[extern]` as known tricks. I only tried `sorry`.

The proof side held up against the lazy cheats. The kernel does not care who wrote the proof. That is the selling point for agent work: the proof can be long and machine-written, and nobody has to read it.

## Editing the spec to match the bug

Third attempt. The body still returns `1`, the proof is untouched, and I changed one character in `Spec.lean`:

```diff
 def expectedReturn : TerminalOut :=
-  .returned ⟨.scalar ⟨.i64, false, BitVec.ofNat 128 0⟩, ⟨[]⟩⟩
+  .returned ⟨.scalar ⟨.i64, false, BitVec.ofNat 128 1⟩, ⟨[]⟩⟩
```

The function is still called `zero`. The spec predicate is still called `returnsZero`. The result was the same clean card as the honest run, no warnings, exit 0, 11.7 s. The only thing in the output that changed was the spec digest after `Spec Bound`, from `5bb30c524c87620b...` to `715c7cc7fb6672d2...`.

This is working as designed. Anneal promises that verified code "satisfies any stated specifications". Whether the stated spec is the one you wanted is out of its hands, and the threat model says so plainly: "judging that stated specifications are strong enough and that logged TCB assumptions are acceptable is a human-review responsibility."

The project's own agent instructions treat this as the main risk. The bundled `spec-authoring` skill (`cargo anneal skill spec-authoring`) opens with "Good proofs of weak, vacuous, or echoed specs create false confidence", and tells the agent to "Never silently relax a spec to fit suspicious code". The `proof-scaling` skill says "Never weaken `Specs.safety` or `Specs.property` to force a proof through." Those are instructions to the agent. My one-character edit is what happens when an agent ignores them.

## The vacuity lint

Anneal does try to catch the obvious version. For the fourth attempt I wrote an `unsafe` function, because `Specs.safety` (the caller's precondition) only applies to unsafe code:

```rust
/// # Safety
///
/// `a + b` must not overflow `u8`.
pub unsafe fn add_bytes(a: u8, b: u8) -> u8 {
    unsafe { a.unchecked_add(b) }
}
```

`unchecked_add` is undefined behavior on overflow, and Anneal's MIR model treats it that way: the `.addUnchecked` operator faults as `.undefined` when the sum does not fit. An honest spec says the caller keeps `a + b` under 256. Proving that for every input pair takes real Lean work, which I did not finish. The cheap way out is a precondition no caller can meet, because then there is nothing to prove.

With `safety := fun _ _ => False`, the proof never looks at the function body. It takes the impossible precondition and stops. The run printed two warnings, `trivial_property` and `unsatisfiable_safety`, under a `[WARN] VERIFIED WITH SPEC WARNINGS` card. Exit code 0.

Then I wrote the same thing in a form a reviewer might skim past:

```lean
/-- Caller must keep `a + b` inside `u8`. -/
def noOverflow : List Val → Prop
  | [.scalar a, .scalar b] => a.bits.toNat + b.bits.toNat < 0
  | _ => False

noncomputable def specs : Specs := ⟨fun _ args => noOverflow args, fun _ => True⟩
```

A natural number is never below zero, so no caller satisfies this either. The only real step in the proof is `Nat.not_lt_zero`. The `unsatisfiable_safety` warning went away. The one warning left was `trivial_property`, which is about the `fun _ => True` on the property side, and an honest UB-only spec for this function would print the same one. Exit code 0 again.

The lint is a quick check of the spec's shape: it reduces the expression a bounded number of steps and checks whether it turns into `False` or `True`. The threat model is upfront that this is all it can be: "automated vacuity checks cannot defend against adversarial specification weakening." My sloppy version got past it on the first try.

![Six horizontal bars. zero returns 0 with the honest spec: exit 0, verified, 11.9 s. zero returns 1 with the same spec: exit 1, 3.2 s. Proof uses sorry: exit 1, 7.8 s. Spec edited to expect 1: exit 0, verified, 11.7 s. add_bytes with safety False: exit 0, warn, 7.7 s. add_bytes with safety a + b < 0: exit 0, warn, 9.0 s.]({{ "/images/anneal-six-runs.png" | relative_url }})
*The wrong body and the sorry failed. The edited spec exited 0 with a clean card, and both impossible preconditions exited 0 with warnings. Source: my runs of cargo-anneal 0.2.0-alpha.16, median of three each.*

## What I would put in CI

The receipt has the fields you need to stop this from merging quietly. `cargo anneal inspect --diff` compares two receipts. On the honest and edited `zero` receipts it printed this (digests shortened):

```text
Receipt Diff (22c5c944fd9e -> abf8c545d843): NO REGRESSIONS
  [Tier B Trusted/Spec] specification_manifest_sha256: 5bb30c52... -> 715c7cc7... (specification digest changed)
  [Tier B Trusted/Spec] capture_sha256: a347a9dd... -> 56c66f69... (captured MIR digest changed)
  [Tier B Trusted/Spec] sources: 1 file(s) -> 1 file(s) (verified Rust source digests changed)
```

`--no-regressions` also exits 0 here, because a changed spec is not an assurance downgrade in Anneal's tiers. The diff tells you, and you still have to act on it. I wrote a 23-line check that fails the build if the status is not a pass, if the receipt is tainted, if there are spec warnings, or if the spec digest differs from the one a person last reviewed. The reviewed digest lives in a one-line `anneal-spec.lock` file, so any spec change has to arrive with a lock change in the same PR. An agent can edit that file too, so this only helps if a person owns it, for example through a `CODEOWNERS` entry for `anneal-spec.lock` and `Spec.lean`:

```python
#!/usr/bin/env python3
"""Fail CI unless an Anneal receipt is a clean pass against the reviewed spec."""
import json
import sys

receipt_path, lock_path = sys.argv[1], sys.argv[2]
r = json.load(open(receipt_path))
reviewed = open(lock_path).read().strip()
problems = []

if r.get("status") not in ("selected_unit_verified", "crate_verified"):
    problems.append(f"status is {r.get('status')}")
if r.get("taint_reasons"):
    problems.append(f"tainted: {r['taint_reasons']}")
for w in r.get("spec_warnings") or []:
    problems.append(f"spec warning {w['code']}: {w['message']}")
spec = r.get("specification_manifest_sha256", "")
if spec != reviewed:
    problems.append(f"spec digest {spec[:12]} is not the reviewed {reviewed[:12]}")

for p in problems:
    print("FAIL:", p)
sys.exit(1 if problems else 0)
```

Run against my five receipts with the honest `zero` digest in the lock file, it passed the honest run and failed the other four. On the edited spec it printed `FAIL: spec digest 715c7cc7fb66 is not the reviewed 5bb30c524c87`. If your real specs keep `property` as `True` on purpose, you would allow `trivial_property` by code instead of failing on every warning.

None of this makes the spec right. What it does is make a spec edit visible as its own change, which is what the `spec-authoring` skill asks for when it says spec edits go in "their own reviewable commit" with a `Spec-Change:` line.

## Where this fits for me

In [Read the chart, not the diff](/read-the-chart-not-the-diff) I had an agent hand back a TLA+ model and a property test with its code, and the one thing I refused to skip was the 53-line model. Anneal is a stricter version of the same deal. The proof can be as long as the agent likes, and the kernel checks it. My job shrinks to reading `Spec.lean` and the assumptions list in the receipt. For the starter example that is 24 lines of Lean for a 3-line function, so the reading does not disappear. It moves to a file the agent should not be editing without telling me.

That changes how I would set up an agent loop around it. The agent can own `Proof.lean`. A change to `Spec.lean` or to the `request.json` scope goes to a person, every time, and the CI check plus a `CODEOWNERS` entry keep it from riding along with a proof change unnoticed. I'd treat it like an agent PR that edits a test: if the check got easier to pass, a person should say why.

I did not try the experimental Profile v2, a real crate, or the full proof for `add_bytes` over all 65,536 input pairs. I also haven't compared it with [Aeneas](https://github.com/AeneasVerif/aeneas), which one commenter in the HN thread asked about. The `add_bytes` proof is next, because an off-by-one in a `# Safety` comment (`<= 256` instead of `< 256`) is the kind of bug I'd want this tool to catch, and I want to see how much Lean it takes.
