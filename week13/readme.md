# From a Mathematical Claim to a Checked Lean Proof

## Purpose

This README records my understanding of what it means to prove a statement in Lean, how a proof becomes complete, and where AI and MiniLib fit into the process.

## 1. The Basic Idea: A Proof Is Something Lean Can Check

Lean is not simply a calculator that tests whether a mathematical answer looks right. It is an interactive theorem prover. A user gives Lean a proposition and then supplies a formal derivation of that proposition.

Consider the following small example:

```lean
example (P Q : Prop) (h : P ∧ Q) : Q ∧ P := by
  exact And.intro h.right h.left
```

Read it as follows:

| Lean expression | Meaning |
| --- | --- |
| `P Q : Prop` | `P` and `Q` are propositions. |
| `h : P ∧ Q` | The proof is allowed to assume that both propositions hold. |
| `: Q ∧ P` | This is the result that must be established. |
| `And.intro h.right h.left` | Build a proof of the conclusion using the two parts of the assumption. |

The key point is that Lean checks whether the expression supplied as the proof has the type required by the theorem. A proof is not accepted just because its explanation sounds reasonable.

## 2. The Proof Lifecycle

I think of formal proof construction as a sequence of checks:

1. **State the claim.** Write the theorem with its variables, assumptions, and conclusion.
2. **Break down the goal.** Use introductions, cases, lemmas, or tactics to expose the smaller obligations.
3. **Construct the derivation.** Provide terms or tactics that solve those obligations.
4. **Close every goal.** No part of the theorem can remain unproved.
5. **Run Lean's checks.** Lean verifies the resulting proof against the theorem's required type.

The last step is essential. A proof script is an instruction for constructing a proof; the trusted kernel checks the resulting formal object. Tactics are useful tools, but they do not replace verification.

## 3. What “Complete” Means

For me, “complete” has a precise meaning: the theorem has a valid proof for every case covered by its statement, under the assumptions that are explicitly available.

A proof should not be treated as complete when:

- Lean still displays an unsolved goal.
- The code relies on an unfinished placeholder such as `sorry`.
- The theorem was changed so that it proves an easier claim than the intended one.
- A required assumption is missing or the proof uses an assumption that was never established.

A successful check confirms the formal derivation relative to Lean's logical foundations and the axioms or assumptions used by the development. It does not automatically prove that the theorem was stated correctly in the first place. The mathematical meaning of the statement still needs to be reviewed by a person.

## 4. AI: Assistant, Not Final Judge

AI can be useful during the proof process. It can suggest a tactic, search for a relevant lemma, explain an error message, or propose a different proof structure. This can reduce the time spent searching for Lean syntax and possible approaches.

However, AI output can contain incorrect assumptions, invalid syntax, or a proof of a different statement. Therefore, I would use the following workflow:

```text
Mathematical idea
      |
      v
AI suggests a Lean proof
      |
      v
Review the theorem and assumptions
      |
      v
Run the code in Lean
      |
      +---- error / open goal ----> revise the proof
      |
      v
Lean accepts the completed declaration
```

The distinction is important: AI generates a candidate; Lean verifies whether it is acceptable. An AI response by itself is not evidence that a theorem has been proved.

## 5. Why Use MiniLib?

The `ccc-lean/lean-minilib` repository presents MiniLib as a small mathematical library for Lean 4. Its stated goal is to provide a broad collection of mathematical foundations and results without depending on Mathlib. The repository lists modules for subjects such as logic, number theory, algebra, matrices, real analysis, topology, measure theory, and probability.

This gives a learner access to reusable definitions and theorems while keeping the library relatively compact. It also makes the library's foundations relevant to the assignment: its README highlights a transparent axiom policy and automated checks intended to detect unfinished proofs or unexpected axioms.

When using a library theorem, I still need to understand what it states and what assumptions it requires. Importing an existing theorem is legitimate proof development, but it does not remove the need to make sure that the theorem applies to the current goal.

## 6. My Main Takeaway

Lean separates two activities that are easy to confuse:

- **Finding a proof:** a creative process that can involve mathematical insight, a human, AI, and tactics.
- **Checking a proof:** a formal process in which Lean verifies that the derivation has the required type.

A Lean proof is complete when the intended theorem has been formalized correctly, every obligation has been discharged, and Lean accepts the declaration. The checker provides confidence in the formal reasoning; it does not replace the human responsibility to understand the theorem being proved.

## References

- MiniLib source repository: https://github.com/ccc-lean/lean-minilib/
- MiniLib, Logic chapter: https://ccc-lean.github.io/lean-minilib-books/book/html/Logic.html
- Lean learning resources: https://leanprover-community.github.io/lean3/learn.html
- Mathematics in Lean: https://leanprover-community.github.io/mathematics_in_lean/
