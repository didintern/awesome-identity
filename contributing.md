# Contribution Guidelines

Thanks for helping keep this list accurate and useful. Please read these guidelines before opening a pull request.

## What belongs here

Projects, standards, research, and resources about identity that use or are anchored to a blockchain or other decentralized ledger, including:

- Decentralized identifiers (DIDs), verifiable credentials, and the networks and tooling around them
- Zero-knowledge identity, anonymous credentials, and private document or web proofs
- Proof of personhood and Sybil resistance
- Naming services, attestations, and onchain reputation
- Compliance and KYC systems built on blockchains
- Identity for AI agents
- Standards that these systems depend on, even when the standard itself is ledger-agnostic

Out of scope: general-purpose wallets or exchanges with no identity features, token price or trading content, paid promotions, and projects without a public product, codebase, or specification.

## Adding an entry

- Search the list first to avoid duplicates.
- Put the entry in the most specific section that fits, in alphabetical order.
- Use this format:

  ```markdown
  - [Project Name](https://link) - Short description.
  ```

- Link to the official website, repository, or specification. Avoid tracking parameters and shortened URLs.
- Keep the description to one sentence, start it with a capital letter, and end it with a period.
- Write neutrally. Describe what the project does, not how great it is: no "leading", "revolutionary", or "best".
- If a project was renamed, mention the former name (for example, "formerly Polygon ID").

## Updating or archiving an entry

Projects change. When one shuts down, merges, is acquired, or stops being maintained:

1. Remove it from its current section.
2. Add a row to the [Archive](README.md#archive) table with the years it was active, what it was, and what happened.
3. Link the project name to a source for the change, such as an announcement, a news article, or the archived repository.

If a project was renamed or spun out but is still active, update its entry in place and note the old name.

## Pull requests

- One project or one focused change per pull request is easiest to review.
- Use a clear title, such as `Add Example Protocol` or `Archive Example Network`.
- Check your changes with [awesome-lint](https://github.com/sindresorhus/awesome-lint) before submitting:

  ```sh
  npx awesome-lint
  ```

By contributing, you agree to follow the [Code of Conduct](code-of-conduct.md) and to release your contribution under the [CC0 1.0](LICENSE) public domain dedication.
