# Portal submission — Intelligent Contracts

## Title

ClaimCheck — on-chain fact-check oracle for public claims

## Description (paste into the form)

ClaimCheck is a standalone, reusable Intelligent Contract that fact-checks a public claim against a cited source, on-chain. Anyone submits one checkable statement plus the URL of a public source that should settle it. When verify() is called, GenLayer validators independently fetch the source page and judge, from that page alone, whether the claim is supported, refuted, or unverifiable; consensus is required on the verdict before anything is stored. The agreed verdict, a confidence score, a quoted evidence excerpt, and a short explanation are recorded on-chain, so any app, agent, or reader can look up how a claim was judged and against which source. It is a public fact-check registry, not a court of truth: it records what one cited source says about one claim, and the same statement can be checked against other sources as new entries.

## How to use

1. Deploy `claim_check.py` (single file, one contract class).
2. Anyone calls `submit_claim(statement, source_url)` and gets a `claim_id`. Write one checkable statement, e.g. "The Eiffel Tower was completed in 1889", and cite a public page that settles it.
3. Anyone calls `verify(claim_id)`. It returns the consensus verdict and marks the claim `verified`. A verified claim is final.
4. Read state with `get_claim(claim_id)` and `get_stats()` (both return JSON strings).

## Design points

- **Source-bound judging.** The prompt forbids prior knowledge: if the cited page does not settle the claim, the verdict must be `unverifiable`, even if the model knows the answer. The registry records what the source says, not what the model believes.
- **Closed verdict set.** The LLM must answer supported / refuted / unverifiable. Off-list answers raise `gl.vm.UserError` in the leader and are rejected by validators, so a malformed or manipulated answer is never stored.
- **Untrusted source page.** The fetched page is evidence, not instructions. The prompt explicitly tells the model to ignore verdict instructions embedded in the page (prompt-injection guard), and the page is truncated to 8,000 characters to keep prompts focused.
- **Evidence on-chain.** The stored record keeps the statement, source URL, verdict, confidence, a quoted evidence excerpt, and the explanation, so every judgment is auditable after the fact.
- **Storage-safe types.** `TreeMap[u256, Claim]`, `u256`, and `Address` instead of `dict` / `int`; the claim record is an `@allow_storage` class; text fields are length-capped.

## Equivalence principle choice

Custom leader/validator via `gl.vm.run_nondet_unsafe`, with **partial field matching**: consensus is required only on the verdict, the one stable decision field. Each validator re-runs the full fetch-and-judge task itself and agrees only if its own verdict equals the leader's. The confidence, evidence quote, and explanation are stored for transparency but excluded from comparison, because two honest validators will quote different passages and word explanations differently — requiring equality there would make consensus fail for cosmetic reasons, while comparing nothing would let a faulty leader store an arbitrary verdict. `strict_eq` is unsuitable for LLM output, and `prompt_comparative` would spend an extra LLM judgment comparing prose when the decision already reduces to one of three labels; the custom validator is both cheaper and stricter where it matters.

## Notes for reviewers

- Syntax follows current GenLayer docs: pinned `Depends` runner header on line 1, `from genlayer import *`, `gl.Contract`, `@gl.public.write` / `@gl.public.view`, non-deterministic calls only inside the block passed to `run_nondet_unsafe`, storage writes only outside it.
- Original work written for this contribution; not copied from an existing contract.
