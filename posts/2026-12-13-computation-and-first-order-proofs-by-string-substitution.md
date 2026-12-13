---
layout : post
title : Computation and First-Order Proofs by String Substitution
---

This is a summary of a 30-page expository draft, [Computation and First-Order Proofs by String Substitution](/img/computation-and-first-order-proofs-by-string-substitution.pdf) (PDF). It builds on the [substitution model of computation](/posts/2023-05-12-a-substitution-model-of-computation) from an earlier post. The new step is to use the same kind of string rewriting to write down first-order deductions, not only to compute.

### The model

A program starts from a finite input string, runs a fixed list of instructions in order, and outputs the final string. The basic instruction is `chg A B`. It scans from left to right, selects each occurrence of A it meets (resuming the scan just after each one), and replaces all the selected occurrences with B at once. If there is no match, the string is unchanged.

A leading ^ requires a match at the start of the string, and a trailing $ requires a match at the end. These signs consume no symbols. A `repeat till no change` block runs its body once, and repeats it if the string changed during that pass.

Two results come first. The first is a program that turns x ones into 2^x ones. It prepends one dot, and then each pass consumes one input symbol and doubles the number of dots. When the input runs out, an inner block turns the dots into S symbols so that the doubling instruction no longer touches them, and a final instruction turns the S symbols into ones. For x = 2 the input 11 produces 1111.

The second is a simulation of a Turing machine. The tape is stored as a finite interval, and each transition of the machine is encoded as a symbol that records the state, the bit read, and a phase bit. Each pass applies one pending transition and flips the phase, so the string changes on every pass until no transition applies. This makes the model Turing complete.

### First-order proofs as substitution sequences

Fix a finite list of permitted instructions and start from the single symbol @. A proof is a finite sequence of these instructions, and each completed line is a bracketed formula that sits before the final @. Formulas are written in prefix notation, so P(x) becomes `Px`, and P(x) → Q(x) becomes `→PxQx`. Because every symbol has a fixed number of arguments, the end of a formula can be found without any punctuation.

Building a formula happens in stages. A request symbol asks for a formula, and a term request asks for a variable or constant. Each instruction fills in one request, and a marker tracks what is still pending. For an axiom such as A → A, the construction starts with two identical requests and fills them by global substitution, so the two copies always agree.

Modus ponens is a string comparison. Given a line C and a line A → B, the instructions cancel the characters of C against the front of the antecedent A, and they finish only when C is used up. Since a complete formula in prefix notation cannot be the beginning of a longer formula, a successful cancellation means C is exactly A, and what remains is B.

### Quantifiers and variable capture

Instantiating a quantifier is harder, because substituting one variable for another can cause capture. The formula $\forall x\, \neg \forall y\, R(x,y)$ is true when R is equality on a two-element domain, but replacing x by y naively gives $\neg \forall y\, R(y,y)$, which is false. To prevent this, each pending request records whether an inner quantifier would bind the incoming variable, and the construction refuses substitutions where it would. The paper also gives a finite set of short variable names, and neighbouring exchanges of these names, so that any chosen variables can be moved into the short positions, handled, and moved back.

As a worked example, the paper derives $\forall y\, Q(y)$ from the assumptions $\forall x\, P(x)$ and $\forall x\, (P(x) \to Q(x))$ in 223 instructions. The full list is included in the PDF.

### Soundness

Soundness says every completed line follows from the assumptions. The argument is an induction on the number of times the final @ is restored. Only two operations can change a completed string: starting a new line, or working on an existing one. The paper checks each way the marker can be restored and shows that each completed formula remains valid in every interpretation that satisfies the assumptions. The argument assumes classical logic, a nonempty domain, and equality read as identity. It says nothing about whether a particular sequence of instructions ever terminates.

### Completeness

Completeness says every consequence of the assumptions has such a sequence. The paper does not search for proofs. It translates each axiom and inference rule of a complete proof system (the one in Sam Buss's *Introduction to Mathematical Logic*) into permitted instructions, and then replays a reference proof in that system. For a finite vocabulary and finitely many closed assumptions, this gives a finite sequence of instructions for any formula that follows from the assumptions. The paper is explicit that this may be very long: replaying a shared derivation can increase its length, and no bound on the translation cost is claimed.

Equality is handled by changing one argument at a time, using reflexivity, symmetry and transitivity. For example, from $a = b$ and $P(f(a))$, the construction derives $P(f(b))$ in 181 instructions chosen from a list of 925.

### Peano arithmetic

The paper extends the construction with the axioms of Peano arithmetic and derives $\forall x\, (0 + x = x)$ by induction, using 2,014 instructions. Here the soundness claim is relative to Peano arithmetic: every completed arithmetic line holds in every model of PA. The arithmetic laws and the induction instances used are all axioms of PA. The paper does not claim that every true statement about the natural numbers has a PA proof. That is a separate and much stronger statement.

### A remark on Curry–Howard

The paper includes two derivations of $A \to (A \to A)$. One uses the K axiom directly, with 16 literal steps. The other builds $A \to A$ first and then uses K and modus ponens, with 102 steps. Under the Curry–Howard reading, the first corresponds to a function that returns its first argument. The second applies K to the identity, so the corresponding function returns its second argument. The paper is careful to say that the final string records only the conclusion, and that it establishes a correspondence between derivability and the existence of a substitution sequence. It does not establish a correspondence between simplifying proofs and evaluating programs.

### Status

The PDF is a working draft. The paper's own closing note says it was developed with AI assistance and that its mathematical arguments await independent review. The paper also refers to accompanying Python programs that reproduce the worked examples and run bounded tests. Those programs are not part of the PDF.
