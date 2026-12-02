# Agentic commerce failure modes

Dated, public evidence on three ways agentic commerce can fail the people it serves, checked eighteen months after they were first described.

On 10 June 2025, the article [Please, Don't Terminate Your Customers!](https://www.linkedin.com/pulse/please-dont-terminate-your-customers-francesco-marinoni-moretto-2ypgf/) described how one ambiguous instruction to an AI agent could cascade across connected systems, and named three ways current safeguards fall short:

1. **Coordination Gap**: individual AI systems may be well guarded, but there is no universal standard for how they communicate with each other, so nuance is lost when one system hands an instruction to another.
2. **Context Collapse**: each agent in a chain may reason well on its own, but lacks the broader context, such as where an instruction or alert came from and why.
3. **Speed Trap**: under operational pressure, verification loops become bottlenecks, and bottlenecks get bypassed.

Working thesis, December 2026: the standards arrived, but the failures did not close. They moved.

## What is here

- [evidence/coordination.md](evidence/coordination.md)
- [evidence/context.md](evidence/context.md)
- [evidence/speed.md](evidence/speed.md)
- [closed.md](closed.md): where a failure mode has actually been addressed
- [CHANGELOG.md](CHANGELOG.md)

Each row links a public source and gives the date of the event. Only public material is used: specifications, Internet-Drafts, public repositories, mailing list archives, published documents. People are not quoted; their public contributions are paraphrased and linked. Normative text from specifications is quoted where the exact wording matters.

Status values: **open** (the issue, draft or discussion is still open), **merged** or **adopted** (the text is in force in that venue), **published** (a final document).

Last checked: 2026-12-02.

## Related work

- The original article: [Please, Don't Terminate Your Customers!](https://www.linkedin.com/pulse/please-dont-terminate-your-customers-francesco-marinoni-moretto-2ypgf/) (LinkedIn, 10 June 2025).
- The [Agentic Standards Map](https://frmoretto.github.io/agentic-standards-map/), an open, dated map of who is standardising agentic commerce (concept DOI [10.5281/zenodo.23357361](https://doi.org/10.5281/zenodo.23357361)), from which several rows in this repository start.
- The Agentic AI Foundation's weekly newsletter of 30 November 2026 states that its Protocols and Standards section is built using the AAIF's internal framework together with the Agentic Standards Map ([online version](https://app.lfx.dev/newsletters/agentic-ai-foundation/06425c69-7cbd-4707-a592-700e58e1adf9), may require an LFX sign-in).

## Disclosure

The author takes part, in a personal capacity, in several of the venues cited here (IETF, W3C, AAIF, UCP) and maintains the [Agentic Standards Map](https://frmoretto.github.io/agentic-standards-map/). His own public comments are not used as evidence.

## Licence

Text: [CC BY 4.0](LICENSE). Francesco Marinoni Moretto, [ORCID 0009-0004-0096-4712](https://orcid.org/0009-0004-0096-4712).
