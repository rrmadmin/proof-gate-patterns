# Contributing

Thank you for your interest in proof gates.

This repository is the reference implementation that accompanies the research paper *"Proof Gates: Sycophancy-Resistant Self-Verification via Agent-Authored Postconditions"* ([arXiv:XXXX.XXXXX](https://arxiv.org/abs/XXXX.XXXXX)). The canonical version of the artifact is the frozen v1.0.0 tag the paper cites. The main branch evolves with community contributions; cite v1.0.0 for reproducibility.

## What we welcome

- **Typos and clarity improvements** to pattern docs, examples, and background docs.
- **Additional worked examples** demonstrating proof gates in new domains, agent configurations, or workflows not currently represented.
- **Cross-stack adaptations.** Examples in this repo are drawn from a Cloudflare Workers / D1 / Astro / TypeScript ecosystem; we welcome examples that show the same pattern in other stacks.
- **Failure-mode contributions.** If you have observed a failure mode not currently in `docs/failure-modes.md`, please open a PR documenting it with the observable surface and any mitigation you found.
- **Bug fixes** to documentation that misrepresents the patterns or examples.

Please open a PR with a clear description of the change.

## What we discuss elsewhere

**Methodological disagreements** with the paper's framing, claims, or the proof-gate concept itself are scholarly conversations best conducted in:

- This repo's **Discussions** tab (for community dialogue)
- A citing publication (academic convention for scholarly disagreement that becomes part of the citable record)
- Comments on the paper's arXiv listing

We take methodological criticism seriously and ask only that substantive disagreement appear in venues where it becomes part of the durable scholarly record.

## Style notes

- Examples should be self-contained enough for a stranger to understand without our deployment context. If your example draws on a specific stack, name it explicitly in the first paragraph and link out for stack-specific setup.
- Pattern docs should follow the existing structure: "When to use" / "Skill specification" / "Proof artifact format" / "What this gate does NOT do" / "Worked example" pointer.
- Background docs should reference the paper's section number when extracting from it (e.g. "the four-step process from §2.3").

## Code of conduct

We operate under standard academic norms: cite prior work, engage with disagreement in good faith, assume best intent. The primary enforcer of these norms is the scholarly record.

## Questions

Open a Discussion for design questions, vignette ideas, or "would this pattern work for my case?" conversations. Open an Issue for documentation bugs, broken links, or implementation errors.
